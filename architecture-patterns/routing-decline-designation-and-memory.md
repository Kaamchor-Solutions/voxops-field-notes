---
title: "Asking the assigner when routing declines, and remembering the answer"
date: 2026-10-17
last_updated: 2026-10-31
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: ai_pipeline
severity: high
applies_when:
  - "Letting a person fix an AI routing decision from Telegram rather than the dashboard"
  - "Driving a dashboard mutation from a Telegram callback"
  - "Feeding human assignment choices back into the routing prompt"
  - "Deciding which human actions count as corrections of an AI step"
  - "Replying in Telegram from a worker checkpoint that has no audit secret"
  - "Writing a regex or backslash escape inside a postgres.js sql template"
related_components:
  - messaging
  - background_job
  - frontend_stimulus
tags:
  - routing
  - learning-loop
  - telegram
  - inline-keyboard
  - callback-data
  - dashboard-mutation
  - lock-order
  - fail-open
  - postgres
---

# Asking the assigner when routing declines, and remembering the answer

## Context

When routing could not tell who a voice instruction was for, it parked the task as `unassigned`.
Nobody in Telegram heard about it: the person who spoke it got only the early "Received" reply, and
the task waited for someone to notice it on the dashboard. Worse, the same phrasing ("tell Bablu…",
for a nickname the directory does not hold) declined the same way every time.

The fix has two halves that share one path. First, a **designation prompt** replies to the original
voice note with a button per employee, and only the assigner may answer it. Second, **routing
memory** keeps each human fix of a routing miss and shows the newest ones to later routing calls as
examples. It is the routing sibling of `translation-correction-learning-loop.md`, and keeps that
doc's contract: the read fails open, the examples are bounded, and with no lessons the provider
payload is byte-identical.

Five decisions are not obvious from the code. A sixth came later: what a lesson may justify, and
why routing must be named rather than confident (see Decision 6).

## Decision 1: a Telegram tap goes through the dashboard's own mutation, inside the caller's transaction

A second "assign from Telegram" implementation would drift on the delivery budget, the
`schedule_generation` bump, scheduled reminders, the employee DM key, or the `task_audio` companion
(see `superseding-outbox-rows-on-reassignment.md` and
`enqueue-dependent-rows-in-the-dispatch-transaction.md`). So `mutateInstruction` became a thin
`serializable` wrapper around `applyInstructionMutation(tx, input, correctionSource)`
(`worker/voice-notes/command-repository.ts:4163`, `:4178`). `designateInstruction` (`:5752`) runs
its authorization and choice checks and then calls that same body in the same transaction (`:5823`).
A `DashboardConflictError` thrown inside rolls everything back, and the caller maps it to an answer
for the assigner. The delivery-budget case got its own subclass, `DeliveryBudgetExhaustedError`,
because "someone already assigned this" and "today's sends are spent" deserve different replies.

Splitting the body out was a mechanical dedent and nothing else. Nothing in the dashboard path
changed behaviour, which the unchanged dashboard tests confirm.

## Decision 2: take locks in the order every assign takes them

The dashboard assign locks `instructions … FOR UPDATE` and, through the shared helper, the
designation prompt after it. The first draft of the tap did the reverse: it locked the prompt by
token, then the instruction. A tap racing a dashboard assign on the same task could deadlock.
`withTransactionRetry` retries `40P01` and would have recovered, but the cheaper fix is ordering. The
tap now resolves the token to an `instruction_id` without a lock, locks the instruction, then
re-reads the prompt `FOR UPDATE` constrained to that instruction.

## Decision 3: only fixes to an AI miss teach

The two writers are a designation tap, and a dashboard assign of a routing decline: an `unassigned`
voice task with `assignment_source IS NULL` (`command-repository.ts:4328`). A brief task
(`brief_id` set) is never routed, so assigning it teaches nothing either. **Reassignment never
writes a lesson.** Work moves between people for load, leave, or priority far more often than
because the router guessed wrong, and teaching those moves would make routing chase yesterday's
staffing. A deliberate Team Pool row (`assignment_source = 'manual'`) is also not a decline, so a
dashboard assign out of the pool does not teach. The tap still does, because its prompt only ever
exists for a decline.

The read in `listRoutingMemory` (`:5689`) keeps lessons useful as the directory changes:

- it keeps only active lessons whose person and Team are still active;
- it keeps one lesson per normalized phrasing, the newest winning, so a corrected correction
  replaces the old one rather than arguing with it;
- it returns them oldest first, so the newest example sits closest to the instruction in the prompt.

`loadRoutingMemory` (`worker/voice-notes/instruction-processor.ts:163`) then drops any example whose
person is no longer a routing candidate. The router may only answer with a supplied id, and an
example naming someone who left would teach it to reach for an id the validity check refuses.

## Decision 4: join the reply target; do not seal it

The precedent for messaging a chat the directory does not hold is a sealed outbox payload
(`onboarding_echo`, the CEO `upcoming_digest`). That does not work here, because the prompt is
enqueued from the routing checkpoint (`withInstructionFence`), which has no audit secret to seal
with. The first schema draft had a `sealed_target` column. It was dropped before the migration
shipped.

Instead the claim joins `voice_notes.telegram_chat_id` / `telegram_message_id` through the
instruction at dispatch time. The prompt stores no Telegram identifier of its own, and a purged
voice note, whose ids `markPurged` nulls, simply withdraws the prompt. The dispatcher still re-checks
the target. A CEO prompt may reach only the allowlisted group, and an employee's only their own DM
or that group. A moved group or a reused Telegram account cancels the row
(`designation_chat_revoked`) rather than sending the directory to whoever holds the old chat.

## Decision 5: resolve from every assign, keep the token, owe the edit

Any assign that names an owner resolves an open prompt, whether it came from Telegram or the
dashboard (`resolveDesignationPrompt`, `:7118`). A prompt already on screen gets a
`designation_resolved` edit ("Designated to … ✓", keyboard removed). A queued one is cancelled.

- The token is kept on resolve, so a late tap on the old keyboard is answered "Already designated"
  rather than "no longer available".
- A prompt can be dispatched after it was resolved: the dashboard won while the send was in flight.
  The resolve could not edit a message that did not exist yet, so `markMessageDispatched` enqueues
  the edit when it records the prompt's message id on an already-resolved row.
- `claimMessages` re-pins choices on every claim (`pinDesignationChoices`, `:6967`), as the photo
  re-tag keyboard does. A prompt whose task already has an owner at claim time is withdrawn instead
  of sent.

## Decision 6: a lesson carries a name, never a kind of work

The memory instruction first told the router to prefer an example's employee when a new
instruction shared its "name, nickname, place, or kind of task". In production that turned every
designation tap into a rule for similar unnamed work: answered prompts made prompts rarer, until
the feature looked switched off. The model's self-reported confidence (0.9–1.0 on guesses and
real picks alike) could not tell the two apart.

Since #97 the router returns `mention`, the words that name its pick, and `namesEmployee`
(`instruction-processor.ts:129`) verifies them. The words must appear in the English and either
match the chosen employee's directory name, or appear in **that employee's own** lesson. A pick
that fails declines as `unnamed` and gets this prompt. So a lesson still teaches a nickname
("the new boy"), but no longer a kind of work. The diagnosis, the dead ends, and a known limit of
the nickname path are in `routing-confidence-could-not-stop-unnamed-assignments.md`.

## Gotcha: backslashes in a postgres.js template are cooked

The phrasing dedupe uses `regexp_replace(…, '\s+', ' ', 'g')`. Written that way inside a
`` sql`…` `` template, it silently becomes `'s+'`. postgres.js builds the query from the template's
**cooked** strings (`q.strings` in `node_modules/postgres/src/types.js`), and JavaScript cooks the
unknown escape `\s` to a bare `s`:

```
node -e 'const t=(s)=>s[0]; console.log(t`a\s+b`, t`a\\s+b`)'
# as+b a\s+b
```

The query still parses and runs, and the regex now collapses runs of the letter "s". Write `'\\s+'`
in TypeScript so Postgres receives `\s+`. The integration test that dedupes
`"  tell bablu   to restock RICE "` against `"Tell Bablu to restock rice"` is what pins it.

## Why this matters

- The prompt turns a silent dashboard-only exception into a one-tap answer from the person who knows
  what they meant.
- Teaching only misses keeps the memory a record of the router's errors, not of staffing churn.
- Reusing the dashboard body keeps every delivery invariant in one place.
- Joining the reply target means the feature adds no new store of Telegram identifiers.

## Examples

Test coverage that pins these decisions:

- `tests/designation-prompt.integration.test.ts`: one prompt per instruction; no prompt on a
  retryable failure; team-first pinned choices; an assignment that keeps `assigned_by_kind`; tap
  authorization; a deactivated choice; the budget refusal writing nothing; the dashboard resolving
  and withdrawing prompts; reassign not teaching; phrasing dedupe.
- `tests/instruction-router.test.ts`: an empty memory produces a byte-identical request body;
  `mention` is parsed, blank or missing reads as null, and a non-string is `invalid_response`.
- `tests/instruction-processor.test.ts`: examples are filtered to current candidates, and a failing
  lookup still routes; an unnamed pick declines as `unnamed` with its Team kept, spoken name
  variants assign, and a nickname counts only through the chosen employee's own lesson.
- `tests/message-outbox-dispatcher.test.ts`: the exact prompt text, two buttons per row, the 64-byte
  `callback_data` budget, chat revocation, and a refused edit counting as done.
