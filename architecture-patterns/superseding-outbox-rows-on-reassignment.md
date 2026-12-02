---
title: "Superseding durable outbox rows: cancel generation-scoped keys, delete reused ones"
date: 2026-07-25
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: high
applies_when:
  - "Superseding, canceling, or redirecting undelivered rows in an idempotent outbox"
  - "Adding a message_outbox kind or changing a message_key format"
  - "Reusing the close action's cancel-the-rows pattern for a different outbox kind"
  - "Changing reassignment, re-send, or reminder enqueue logic"
  - "Investigating why a new assignee silently receives no reminders"
tags:
  - message-outbox
  - idempotency
  - message-key
  - durable-queue
  - reminders
  - reassignment
  - postgres
---

# Superseding durable outbox rows: cancel generation-scoped keys, delete reused ones

## Context

Operator reassignment of a routed instruction (shipped in PR #13) had to answer a question the
dashboard had never faced before: what happens to durable work already queued for the *previous*
assignee?

The queue is `message_outbox`. Rows pin the recipient at enqueue time — `employee_id` is written
into the row (`db/schema.ts:278`) and the dispatcher resolves the Telegram identity by joining that
column, not by re-reading the instruction:

```sql
SELECT o.*, e.telegram_user_id, i.original_transcript, i.english_translation
FROM message_outbox o
LEFT JOIN employees e ON e.id = o.employee_id
LEFT JOIN instructions i ON i.id = o.instruction_id
```

(`worker/voice-notes/command-repository.ts:791-798`). So an undelivered row that survives a
reassignment will DM the wrong person. Superseding the old assignee's pending rows is mandatory.

The obvious move — the one the codebase already models — is to mark them canceled. The `close`
action does exactly that for reminder rows (`command-repository.ts:461-464`), and `claimMessages`
opens with the same tombstone sweep for reminders whose instruction has been completed
(`command-repository.ts:767-772`). Copying that pattern wholesale into `reassign` is correct for one
row kind and silently wrong for the other.

## Guidance

**Before superseding rows in an idempotent queue, ask whether the row's unique key will be minted
again. If it will, delete the row; a tombstone left sitting in a reusable key slot silently
suppresses its own replacement.**

`message_outbox.message_key` carries a unique index (`db/schema.ts:291`,
`uq_message_outbox_message_key`) and every writer inserts with `ON CONFLICT (message_key) DO
NOTHING`. That combination is what makes re-enqueue safe under retry — and it is also what makes a
stale row lethal, because a canceled row still occupies its key and still wins the conflict.

The two kinds in this outbox scope their keys differently:

- **Instruction sends are generation-scoped.** `enqueueDashboardSend` builds
  `instruction:{instructionId}:{suffix}` (`command-repository.ts:914`) and every caller passes a
  suffix containing the freshly bumped `processing_generation`: `assign:${generation}` (`:374`),
  `reassign:${generation}` (`:420`), `resend:${generation}` (`:450`). The auto-routing path uses the
  one-shot `instruction:{id}:initial` (`command-repository.ts:721`). Each new send therefore mints a
  key no prior row can hold. A canceled row is inert — it can never collide with a future insert.
- **Reminders are not generation-scoped.** `enqueueReminderRows` builds
  `reminder:{instructionId}:{slot.key}` where the slot is one of `eod`, `morning`, or `catchup`
  (`command-repository.ts:933-945`), and inserts with `ON CONFLICT (message_key) DO NOTHING`
  (`:949`). Nothing in that key varies per generation, per assignee, or per attempt. There are
  exactly three keys per instruction, forever.

So the `reassign` branch splits its supersede by kind (`command-repository.ts:396-406`):

```sql
UPDATE message_outbox SET status = 'canceled', updated_at = ...
WHERE instruction_id = ... AND kind = 'instruction'
  AND status IN ('pending', 'parked')
```

```sql
DELETE FROM message_outbox
WHERE instruction_id = ... AND kind = 'reminder' AND status = 'pending'
```

Cancel the instruction rows — the timeline history is worth keeping and the keys are unique per
generation. Delete the reminder rows — the key must be free for the next writer.

The re-enqueue then needs no change at all. `markMessageDispatched` re-reads the assignee straight
from the instructions row inside the same transaction before calling `enqueueReminderRows`:

```sql
SELECT employee_id, demo_session_id, pending_since, next_reminder_at, reminder_count
FROM instructions WHERE id = ... FOR UPDATE
```

(`command-repository.ts:824-825`), and passes `instruction.employee_id` through (`:837`). Because
reassign already wrote the new `employee_id` onto the instruction (`:410`), the reminders target the
new owner automatically. The freed key is the only thing the dispatcher needed.

## Why This Matters

If you cancel the reminder rows instead of deleting them, nothing anywhere reports a problem.

The reassign transaction commits. The new instruction send is enqueued under a fresh
generation-scoped key and dispatches normally. Then `markMessageDispatched` calls
`enqueueReminderRows` for the new assignee, the `INSERT ... ON CONFLICT (message_key) DO NOTHING` at
`command-repository.ts:949` matches the canceled `reminder:{id}:eod` row, and no-ops. No exception,
no `parked` row, no `last_error_code`, no audit event. The dispatcher believes it enqueued
reminders. The outbox contains a canceled row addressed to the person who no longer owns the work.
The new assignee is never reminded, and the instruction quietly rots in `pending` until someone
notices by hand.

That is the worst failure shape for a durable queue: a silent drop with a plausible-looking row in
the table to explain it away. Compare the correct behavior asserted in
`tests/command-domain-schema.integration.test.ts:706-715` — the old assignee's `instruction:*:initial`
rows are `canceled` while a fresh `instruction:*:reassign:1` row is `pending` for the new owner — and
`:742-747`, which asserts every reminder row for the reassigned instruction belongs to `reassign-to`
after dispatch.

One accuracy note about provenance: the cancel-versus-delete split was a deliberate design decision
made while writing the `reassign` branch, not something a failing test uncovered. The reminder
assertion at `:746` *did* fail once during implementation with `expected 0 to be greater than 0` —
but that failure traced to a test-fixture gap, not to the tombstone bug. The seed left
`next_reminder_at` NULL, and `markMessageDispatched` only re-enqueues when `pending_since` **and**
`next_reminder_at` are both set (`command-repository.ts:835`). The fixture now seeds both columns
(`tests/command-domain-schema.integration.test.ts:634`, `:641-642`). Do not credit the test with
catching the key-occupancy trap; the value of writing this down is precisely that the trap produces
no failing signal.

## When to Apply

This generalizes to any durable outbox or job queue that combines a **unique message key** with
**idempotent re-enqueue** (`ON CONFLICT DO NOTHING`, `INSERT IGNORE`, a dedup-key TTL, an
idempotency token). Whenever you supersede, invalidate, or redirect existing rows, run the check:

1. What is the key format for this row kind, and what varies inside it?
2. Will a future writer ever mint that exact key again?
3. If yes → **delete**. If no → **cancel/tombstone** and keep the history.

Within this repo the check applies to every `message_outbox` writer. Count them with
`grep -n "ON CONFLICT (message_key)" worker/voice-notes/command-repository.ts` rather than
trusting a number written here — an earlier revision of this document hard-coded the count and
it silently drifted by more than half as the file grew. Adding another kind means deciding its
key scoping deliberately, because that decision — not the insert — determines how the row may
later be superseded.

That grep also surfaces the one writer this document's two-way check does not cover. The
photo-acknowledgement path inserts `ON CONFLICT (message_key) DO UPDATE SET`, deliberately
reviving a superseded row instead of no-oping, because a desired acknowledgement revision must
overwrite the applied one. So "cancel or delete" is not exhaustive: a `DO UPDATE` writer is a
third case where a tombstone in the key slot is neither inert nor fatal but *reanimated*. Check
the conflict action, not just the key format.

The newest site is a worked example of the check returning "cancel, and in fact supersede
nothing". The assignment-audio companion row (enqueued inside `markMessageDispatched`'s
instruction branch) derives its key from the text row it follows — `task-audio:{that row's
message_key}` — and instruction send keys are already generation-scoped. So question 2 answers
"only if that exact send is replayed", which is precisely the case `ON CONFLICT` should absorb.
A reassign mints a new instruction key, hence a new audio key, hence no collision; the stale
audio row needs no cancellation because `resolveTaskAudioDispatch` refuses it at dispatch on the
ownership check. Deriving the key from the instruction id alone would have inverted that answer
and quietly required delete-on-reassign.

Two amplifying conditions make it more likely you get this wrong:

- The queue mixes row kinds under one unique index, and the kinds scope their keys differently — as
  `message_outbox` does with generation-scoped `instruction:*` versus slot-scoped `reminder:*`.
- A neighbouring code path already cancels the same rows for a *different* reason. In `close`
  (`command-repository.ts:461-464`) and in the `claimMessages` sweep (`:767-772`), canceling
  reminders is right because the instruction is completed and those keys are intentionally never
  reused. Copying that shape into a path where the work *continues* under a new owner inverts the
  assumption.

Related invariants worth preserving whenever you reroute in-flight durable work — all present in the
same `reassign` branch:

- **Bump the generation fence.** `processing_generation` is incremented (`:412`) so any stale lease
  holder writing through `withInstructionFence` (`:880-885`) is rejected.
- **Clear the delivery handle.** `telegram_message_id = NULL` (`:414`), so employee replies threaded
  to the old DM can no longer link back (`storeEmployeeReply` matches on that column at `:80`).
- **Reject the no-op as a conflict.** Reassigning to the current assignee throws
  `DashboardConflictError` (`:380-382`), which makes duplicate operator submits idempotent and keeps
  `reassign` disjoint from `resend`.
- **Accept that already-dispatched slots stay consumed.** An `eod` reminder already delivered to the
  old assignee keeps its key and blocks a second `eod`. The `catchup` slot (`:934`) covers the case
  where both earlier occasions have already passed by the time delivery happens. This matches the
  pre-existing resend-from-pending behavior, so reassign inherits rather than invents it.

### Enumerate every status that can hold the key

The first version of this supersede scoped the reminder delete to `status = 'pending'` while the
instruction cancel immediately above it already covered `IN ('pending', 'parked')`. That asymmetry
was a live defect, found by validating this document against the tree rather than by any test.

A reminder row *can* be parked. `releaseMessageClaim` writes `parked` for **any** kind
(`command-repository.ts:857`) — the `kind === "instruction"` guard at `:865` gates only the separate
`send_failed` update on the instruction — and the dispatcher parks on a non-retryable Telegram error
or attempt exhaustion (`message-outbox-dispatcher.ts:60-78`). So an employee who blocks the bot left
`reminder:{id}:eod` sitting in `parked`, still occupying the key. Reassignment did not remove it, the
re-enqueue no-opped against it, and the new assignee silently lost that slot — the precise failure
this document exists to prevent, reached through a status the delete did not name.

The delete now covers `IN ('pending', 'parked')` (`command-repository.ts:405-407`), and
`tests/command-domain-schema.integration.test.ts:652` seeds a parked reminder so the exact-equality
outbox assertion fails if either status is ever dropped again.

The generalizable lesson is narrower than "delete instead of cancel": the rule was applied to the
status the author happened to be thinking about rather than to every status in which a row can hold
its key. **When you supersede by key occupancy, enumerate all the statuses a row can occupy** —
including the ones written by failure paths you are not currently looking at.

### Known limitation

A reassignment racing an outbox row already in `dispatching` cannot cancel or delete it, so the
previous assignee may still receive that one DM. Bounded and self-healing — their Done tap is denied
by the ownership check, and the new dispatch overwrites `telegram_message_id` — but closing it fully
would require generation-scoping `markMessageDispatched`. Recorded as a known limitation on PR #13.

## Examples

The wrong version — the one that looks right because it mirrors `close`:

```sql
-- WRONG for reassign: uniform cancel across kinds
UPDATE message_outbox SET status = 'canceled', updated_at = $now
WHERE instruction_id = $id AND status IN ('pending', 'parked')
```

Outcome: `reminder:{id}:eod` is still row-resident under its unique key. When
`markMessageDispatched` → `enqueueReminderRows` runs for the new assignee, the insert at
`command-repository.ts:949` no-ops. Reminders vanish with no error.

The shipped version (`command-repository.ts:394-406`), comments included, because the comments are
the load-bearing part:

```ts
// Outbox rows pin the employee chosen at enqueue time, so undelivered work for the
// previous assignee must be superseded before the new send is queued.
await tx`
  UPDATE message_outbox SET status = 'canceled', updated_at = ${input.now.toISOString()}
  WHERE instruction_id = ${input.id} AND kind = 'instruction'
    AND status IN ('pending', 'parked')
`;
// Reminder keys are not generation-scoped and re-enqueue with ON CONFLICT DO NOTHING,
// so a canceled row would permanently block reminders for the new assignee.
await tx`
  DELETE FROM message_outbox
  WHERE instruction_id = ${input.id} AND kind = 'reminder' AND status = 'pending'
`;
```

The assertion that pins the resulting shape (`tests/command-domain-schema.integration.test.ts:706-715`)
enumerates the full outbox after three reassignments and contains **no**
`reminder:reassign-pending:eod` row — the seeded reminder at `:650` is gone rather than canceled —
while every `instruction:*:initial` row that was `pending` or `parked` survives as `canceled`. The
follow-up at `:736-747` claims and dispatches the new send, then asserts reminder rows exist and all
belong to `reassign-to`, proving the freed key was re-taken by the new owner without any
dispatcher-side change.

## Related

- `docs/solutions/architecture-patterns/people-teams-command-dashboard.md` — the UI surface that
  initiates reassignment; see "Share task detail across both hierarchies" for the reassign panel and
  the status-to-action mapping. That doc is the caller, not competing guidance.
- `docs/PROJECT_DOCUMENTATION.md` section 5.5 — the authoritative product statement of the reassign
  contract. It asserts the cancel/delete asymmetry as fact; this doc supplies the rationale, so the
  asymmetry is not "normalized" away by a later consistency pass.
- `docs/demo/telegram-voice-demo.md` — the Reassignment rehearsal; its step about reassigning work
  that already crossed cutoff is the manual check that would surface a silent reminder loss.
- `docs/plans/2026-07-21-001-refactor-azure-supabase-telegram-demo-plan.md` (KTD-10, R8) — where the
  deterministic-message-key and generation-fence conventions originate. The generation assumption
  holds for the voice-stage outbox but not for every `message_outbox` kind, which is the gap this
  learning closes.
- `CLAUDE.md` — "Use unique message keys for idempotent outbox writes." This doc is the sharp edge of
  that convention: it prescribes uniqueness but is silent on supersede semantics.
- PR #13 — the originating change, including the `dispatching`-race known limitation.
