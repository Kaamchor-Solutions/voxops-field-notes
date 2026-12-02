---
title: "Enqueue the dependent row inside the transaction that marks its prerequisite dispatched"
date: 2026-08-15
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: high
last_updated: 2026-10-31
applies_when:
  - "Delivering two queued messages that must arrive in a fixed order"
  - "Adding a message_outbox row whose eligibility depends on state another path already reads"
  - "Deciding where in the pipeline a dependent durable row should be created"
  - "Sharing one delivery mechanism between a solicited and an unsolicited caller"
tags:
  - message-outbox
  - durable-queue
  - ordering
  - transaction-boundary
  - message-key
  - telegram
  - task-audio
---

# Enqueue the dependent row inside the transaction that marks its prerequisite dispatched

## Context

A task assignment that carries a recording (a Telegram voice task, or since PR #79 a
Calendar-dictated one) must deliver two Telegram messages to the same employee: the text DM, then a
copy of the original recording. The recording exists for employees who
cannot comfortably read — for them the text is not a fallback, so an audio message arriving *before*
its text is not merely untidy, it is the only message they can act on arriving without context.

The obvious implementation enqueues both rows when the assignment is created and relies on the
queue to deliver them in order. That is wrong here, and the reason generalizes: `claimMessages`
selects a bounded batch ordered by `available_at, created_at`, and `dispatchMessageOutboxBatch`
guarantees text-before-audio only *within one batch* (it runs text rows through
`Promise.allSettled` first, then audio rows serially). Two rows created in the same millisecond can
land in different batches, and nothing orders those. The ordering would hold in every test and fail
under load — the worst available failure shape.

Adding an explicit dependency column, a state machine, or a "wait for sibling" predicate would all
work. All are more machinery than the problem deserves.

## Guidance

### Create the dependent row where the prerequisite completes

`markMessageDispatched` already runs one serializable transaction that flips a row to `dispatched`
and, for the `instruction` kind, re-reads the instruction and enqueues its EOD reminder rows. That
transaction is the exact moment "the text DM reached Telegram" becomes true. Insert the companion
`task_audio` row there.

The ordering stops being a convention that a future refactor can break and becomes a property of
when the row exists: the audio row is not late-scheduled or de-prioritized, it is *uncreatable*
until the text has dispatched. No batch boundary, retry, or claim-expiry path can invert it,
because there is nothing to invert.

Three further properties fall out at no cost, which is the signal that the siting is right rather
than merely convenient:

- **Eligibility gating is free.** The branch already reads the instruction row under `FOR UPDATE`.
  Adding `voice_note_id` to that existing `SELECT` excludes typed and series-generated tasks
  without a second query. A Calendar-dictated task links the recording its dictation stored, so it
  passes the same test and gets the push with no extra branch (see
  `dictated-tasks-keep-their-recording-as-a-voice-note.md`).
- **Failure independence is free.** The text row's lifecycle is complete before the audio row
  exists, so no audio failure — storage timeout, Telegram rejection, park on exhausted attempts —
  can touch it. This matters specifically because parking an `instruction` row flips the
  instruction to `send_failed`; a companion row enqueued *beside* the text row would have needed
  that side effect suppressed by hand.
- **Supersession becomes unnecessary.** Derive the key from the prerequisite's own key
  (`task-audio:{that row's message_key}`). Instruction send keys already carry the bumped
  `processing_generation` in their suffix, so reassign and resend mint a fresh audio key, while a
  claim-lost replay of the same send hits `ON CONFLICT (message_key) DO NOTHING`. No reassign,
  delete, or resend branch needs to learn about the new kind.

That last point is a deliberate inversion of the usual advice, and worth stating plainly because it
looks like a violation of it: the sibling guidance in
`superseding-outbox-rows-on-reassignment.md` says to scope an outbox key to a generation counter.
This row does not own a generation — it *inherits* one. Inheriting is safe; having no generation
anywhere in the key is what is fatal. Deriving the key from the instruction id alone would have
inverted the answer and quietly required delete-on-reassign.

### Do not check at enqueue what the dispatcher must re-check anyway

Resist validating the recording's playability in the enqueue transaction. It can change in either
direction between enqueue and dispatch, so an enqueue-time check buys nothing and costs a second
source of truth. Gate only on the fact that cannot change — the instruction has a linked voice note
— and let the dispatcher's existing full predicate (`purge_status`, object key present, unexpired
`audio_expires_at`) decide at send time. Retention and playability are different questions; see
`translation-correction-learning-loop.md`.

The same reasoning covers the recipient. The companion row pins an `employee_id` at insert, and
`resolveTaskAudioDispatch` re-reads current ownership before disclosure, refusing a row whose owner
moved on. (A group digest replay row has no `employee_id`; it re-checks the command chat and whether
the all-teams digest can still show the task. See
`split-oversize-digest-into-chained-outbox-rows.md`.) That late-bound check — not any supersession sweep — is what stands between a
reassignment and delivering the assigner's voice to someone who no longer owns the work.

### Let shared delivery diverge on the reply, not the mechanism

Several callers now drive the same `task_audio` machinery: a replay tap (from `/tasks` or an
employee digest's Play button), a Play tap on the all-teams digest in the command group, and this
unsolicited push. The group tap differs from the private replay in who is authorized and where the
voice goes, not in the reply rule below. Compare the private replay with the push: They share the kind, the one-row-per-lease-batch bound, the storage deadline, the purge
reconciliation, and the authorization re-read. They differ in exactly one place, and the split is
decided by who asked rather than by what failed:

- A **replay** is a question, so unavailable audio owes an answer: `Audio is no longer available.`
- A **push** is unsolicited, so unavailable audio cancels silently (`assignment_audio_unavailable`).
  The employee already has the text DM and never requested the recording; a message explaining the
  absence of something they did not ask for is noise, and for a non-reader it is noise they cannot
  read.

Carry that distinction in the row's payload (`{origin: "assignment"}`, and `"command_chat"` for the
group tap), not in its key shape or kind. A key-shape test would couple the reply policy to a naming convention; a separate kind would
duplicate the CTE, the serial handling, and the lease discipline to change one branch.

## Why This Matters

Expressing an ordering dependency as data-that-does-not-exist-yet, rather than as scheduling, is
what makes it survive contact with a concurrent queue. The alternative designs all remain correct
only as long as everyone touching the dispatcher remembers the invariant.

It also keeps the blast radius at zero. The change adds one insert and one payload branch; no
existing path was modified to accommodate it, no migration was needed, and the delivery budget is
untouched because `assertDeliveryBudget` counts only `kind = 'instruction'` rows — the text row
that produced the audio already paid for it.

The cost is a real one and should be stated: pushing audio on every assignment that carries a recording
raises `task_audio` volume well above what on-demand replay produced, and the outbox admits one
audio row per claim batch. That bounds delivery latency on voice-heavy days. It is a throughput
tradeoff, not a failure mode, but it is the thing to watch first if audio starts arriving late.

## When to Apply

Apply this when a durable-queue row must not become eligible until another row has *actually
reached its destination*, and the completion of that first row is already marked in a transaction
you control.

Do not reach for it when:

- the dependency is temporal rather than causal — use `available_at`, the way the digest's first
  row and scheduled reminder rows do (the digest's later parts are causal, and use this pattern);
- the prerequisite's completion is not transactionally recorded, leaving nowhere sound to hook;
- the dependent row must exist even if the prerequisite never dispatches. This pattern deliberately
  makes the dependent row *unreachable* in that case, which is the point for a companion message
  and disqualifying for anything owed unconditionally.

## Examples

### Delivery flow

```text
routing / operator assign → instruction row enqueued (key carries the generation)
Worker → text DM sent → markMessageDispatched (one transaction):
           mark row dispatched
           update instruction (telegram_message_id, assigned → sent/pending)
           enqueue EOD reminders if it crossed cutoff
           voice_note_id present ? enqueue task_audio companion (key = task-audio:<text key>)
           brief_id present ? one task_attachment row per file (task-attachment:<text key>:<file>)
           manager/member task ? leader_copy per Team leader (leader:<text key>:<leader>)
Worker → later batch → resolveTaskAudioDispatch re-reads owner + retention
           ready        → private Blob read → sendVoice
           unauthorized → cancel (owner changed / employee deactivated)
           unavailable  → cancel silently for a push; fallback DM for a /tasks replay
```

The same transaction serves other kinds as they dispatch: an `upcoming_digest` part chains the next
part, a `general_update_broadcast` text chains its recording, and a dispatched relay
(`assigner_feedback*`) or follow-up (`task_followup*`) chains its Team leader copies, whose own text
then chains their recording and files.

### Prove the guard, not just the feature

The origin discriminator is one boolean, easy to write a test that passes whether or not it is
read. Mutation-prove it: forcing `assignmentPush` to `false` must fail exactly the silent-cancel
assertions and nothing else. When that mutation left the suite green, the tests were describing the
pull path twice rather than covering the new branch. See
`green-test-gates-do-not-prove-a-feature-is-reachable.md` for the general form of this failure.

Integration coverage lives in `tests/command-domain-schema.integration.test.ts` ("pushes an audio
copy only for voice-originated sends, once per dispatched text DM"): companion-row shape, a
claim-lost replay still producing exactly one row, budget non-consumption, reassignment flipping
`ready` to `unauthorized`, and audio that expired while `purge_status` is still `active`. Dispatcher
branch coverage is in `tests/message-outbox-dispatcher.test.ts` under `describe("assignment-push
task audio")`, including a regression assertion that the `/tasks` path still sends its fallback.

### Cite symbols, not line numbers

`command-repository.ts` is past four thousand lines and every line-number reference in the older
docs of this directory now points at unrelated code. Name functions and test titles instead; they
survive.

## Related

- `docs/solutions/architecture-patterns/dictated-tasks-keep-their-recording-as-a-voice-note.md` —
  how a Calendar-dictated task comes to carry the `voice_note_id` this push is gated on.

- `docs/solutions/architecture-patterns/split-oversize-digest-into-chained-outbox-rows.md` — another
  use of this pattern in `markMessageDispatched`: each part of an upcoming digest too long
  for one Telegram message is enqueued in the transaction that marks the previous part dispatched.
- `docs/solutions/architecture-patterns/fan-out-a-task-event-to-every-member-of-its-team.md` — the
  General update broadcast chains each teammate's recording (`general_update_broadcast_voice`, key
  `{textKey}:voice`) here, with the same silent cancel as the assignment push.
- `docs/solutions/architecture-patterns/copy-an-exchange-to-an-observer-from-the-dispatch-transaction.md`
  — Team leader copies use this transaction for a second reason beyond ordering: queuing the copy
  where the original is recorded as sent inherits every enqueue-time gate the original passed,
  from one site instead of eleven, and the copy can never describe an undelivered message.
- `docs/solutions/architecture-patterns/late-bound-telegram-task-audio-recall.md` — the pull-path
  sibling that owns disclosure, retention lifecycle, and lease bounds for this same machinery. It
  answers "how do you release a private artifact safely"; this document answers "when should the
  row exist at all".
- `docs/solutions/architecture-patterns/superseding-outbox-rows-on-reassignment.md` — owns the
  cancel-versus-delete decision. Its worked example of a key that needs no supersession is this
  pattern seen from the key's end.
- `docs/solutions/architecture-patterns/signature-as-ownership-check.md` — the same
  do-not-outlive-your-authorization rule expressed for a link that carries no identity; it is what
  makes the recipient re-read here cheap to reason about.
- `docs/solutions/architecture-patterns/translation-correction-learning-loop.md` — source of the
  retention-is-not-playability rule, and of the assert-the-sibling-path-is-untouched test shape.
  Note one apparent tension: its guidance to write a new `mutateInstruction` branch fresh rather
  than adapt a sibling still holds — this pattern adds a second enqueue to an existing branch in a
  *different* function, where no generation-bumping siblings exist to copy by accident.
- `docs/plans/2026-08-15-002-feat-assignment-audio-copy-plan.md` — records the rejected
  enqueue-both-at-assignment alternative and why cross-batch ordering killed it.
- Commit `085d911` — implementation and verification.
