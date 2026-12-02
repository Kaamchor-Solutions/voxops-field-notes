---
title: Adding a voice-note purpose means splitting it out of every assignment default
date: 2026-10-17
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: messaging
severity: medium
applies_when:
  - "Adding a new voice_notes.purpose (a new lane for employee voice that is not an assignment)"
  - "Letting an armed intent or an explicit reply route a voice note somewhere other than routing"
  - "Changing what a terminal voice checkpoint (English bypass or translation) produces"
  - "Adding a column to voice_notes whose CHECK ties it to the purpose"
related_components:
  - background_job
  - persistence
tags: [voice-notes, purpose, task-reply, receipt, checkpoint, intent, reset-script, telegram-webhook]
---

# Adding a voice-note purpose means splitting it out of every assignment default

## Context

`voice_notes.purpose` started with one value, `assignment`. `team_report` was added later for
Team Update voice. The task notes taps ("Not done – reply with notes", later also "Done with notes" and "In
progress") added a third value, `task_reply`: an employee's spoken notes on one named task. It is transcribed and translated like any voice note,
but it must end as an `instruction_replies` row, not a new routed task.

The pipeline is not built around a list of purposes. It is built around "`team_report`, else
assignment". Every branch tests for `team_report` and treats everything else as an assignment. So a
third purpose has no explicit place to go. Without a split at each branch it runs as an assignment
and nothing fails: the voice note is checked against the assignment cap with no budget of its own,
it becomes a new task routed to someone, the employee gets the assignment acknowledgement, and the
reply never appears on the task it was about. No test catches this unless it checks the outcome of the new purpose.

## Guidance

When adding a purpose, find every assignment default and give the new purpose its own branch.
These are the sites `task_reply` had to touch (line numbers as of the PR that added `task_reply`):

1. **Schema.** Widen `chk_voice_notes_purpose` (`db/schema.ts:156`). A purpose that carries its own
   target needs its own column plus a CHECK tying the column to the purpose:
   `chk_voice_notes_reply_instruction` (`db/schema.ts:157`) makes `reply_instruction_id` set if and
   only if `purpose = 'task_reply'`.
2. **Type unions.** `VoiceNotePurpose` (`worker/voice-notes/repository.ts:61`), and the inline copies
   in `postgres-repository.ts`: `FencedRow` (`:26`), the duplicate-receipt row (`:139`), and
   `markPurged` (`:841`). These are separate literal unions, so TypeScript does not flag the ones you
   missed.
3. **Receipt context.** `receive` defaults a missing context to `assignment`
   (`postgres-repository.ts:51`). It revalidates a `team_report` context and does not trust the
   webhook's. Add the same distrust for the new lane (`:53` onward): the origin, the employee
   matching the assigner, and the target the context names.
4. **Receipt caps.** The cap block is `if (!reportVoice)` (`postgres-repository.ts:163`), so any new
   purpose lands in it. It is then refused once the day's assignments reach
   `maxAssignmentVoiceNotesPerBusinessDay`, and has no day budget of its own. The block now counts
   by `purpose` and picks a per-lane cap (`:181`, `maxReplyVoiceNotesPerBusinessDay`).
5. **Target revalidation and intent spend.** Re-resolve the target under the receipt's quota lock
   (`:192`), refuse with a reason the webhook can explain (`reply_target_closed`), and spend the
   intent in the same transaction as the insert (`:204`). A refused voice then leaves the intent
   standing.
6. **Both terminal checkpoints.** `checkpointEnglishBypass` and `checkpointTranslation` each end in
   `else createInstructionForVoice(...)`. Add the new branch to **both** (`:583` and `:609`). Missing
   the English-bypass branch fails only for English speakers, so a test with non-English speech
   passes.
7. **Webhook acknowledgement and refusal.** `acceptVoice` sends the "capacity" refusal for any
   purpose other than `team_report` (`webhook.ts:384`). It sends the report reaction for
   `team_report` and the assignment "Received" message for everything else. The new lane needs its
   own acknowledgement text (`TASK_REPLY_ACKNOWLEDGEMENT`, `:406`) and its own refusal reason
   (`reply_target_closed`, `:387`).
8. **Reset ordering.** `infra/azure/sql/reset-demo-data.sql` deletes children before parents and
   nulls the nullable back-references it cannot order. A FK tied to a purpose by a CHECK cannot be
   nulled, so the notes that carry it are deleted outright before `instructions`
   (`reset-demo-data.sql:94`). Add those rows to the seed in `tests/reset-demo-data.integration.test.ts`
   too, or the test passes without them. Any new per-run table also needs a count line in
   `infra/azure/reset-demo-data.sh`.
9. **Deploy probe.** Add a query to the preflight route's `Promise.all` that names the new columns
   (`app/api/voice-notes/preflight/route.ts:124`). Otherwise a build that runs ahead of its
   migration passes the deploy gate, then every note in the new lane fails its checkpoint until it
   runs out of retries.
10. **The four prose descriptions of voice routing.** `CLAUDE.md`, `CONCEPTS.md`,
    `docs/PROJECT_DOCUMENTATION.md`, and `docs/demo/telegram-voice-demo.md` each describe which
    lane a voice note takes. After PR #70, the member group-voice rule in `CONCEPTS.md` stayed out
    of date until a follow-up PR (#71) fixed it (session history). Check all four whenever a lane
    changes.

Make the routing decision **once**, in a shared resolver called from every site.
`resolveTaskReplyTarget` (`worker/voice-notes/task-reply-target.ts:34`) holds the single
precedence: an explicit reply to the employee's own open task message, then an armed
`task_reply_intents` row (which may bind open or completed work, see
`one-writer-for-notes-taps-with-last-tap-wins.md`). It is called four ways:

- read-only from the webhook, through `prepareTaskReplyVoice` (`command-repository.ts:1508`);
- with row locks from the voice receipt;
- with row locks from the text writer `storeEmployeeReply` (`command-repository.ts:271`);
- with row locks from the DM photo writer `storeEmployeeAttachment` (`command-repository.ts:757`).

If the webhook, the receipt and the text path each have their own copy of the precedence, a voice
and a text sent at the same moment can be filed against different tasks.

## Why This Matters

Each site defaults to `assignment` for a reason that holds on its own: before `team_report`,
assignment was the only lane. Taken together, those defaults turn every new purpose into an
assignment unless the author splits it out at each one. The failure is quiet. The note is accepted,
transcribed and translated, then routed as new work to someone. The test suite stays green unless a
test asserts the new purpose's outcome: a reply row exists, no instruction was created, and the
assignment cap was not charged.

## When to Apply

- Adding a `voice_notes.purpose` value, or a lane that reuses the voice pipeline for something other
  than creating work.
- Adding any column on `voice_notes` that is meaningful for only one purpose.
- Changing what either terminal checkpoint does for an existing purpose.

## Examples

The checkpoint branch, identical in both checkpoints. Before this change, `else` was the only
alternative to `team_report`:

```ts
if (row.purpose === "team_report") {
  await projectPhotoSubmissionVoice(tx, row.submission_id, row.demo_session_id, input.now);
} else if (row.purpose === "task_reply") {
  await createReplyForVoice(tx, input.id, input.now);
} else {
  await createInstructionForVoice(tx, input.id, input.instructionWindow, input.now);
}
```

The assertions that prove a new lane did not fall through to assignment
(`tests/task-reply-notes.integration.test.ts`):

- the checkpoint writes exactly one `instruction_replies` row, with `voice_note_id` set;
- the session's instruction count stays at the fixture's two tasks;
- the task's status, `schedule_generation`, and `completed_at` are unchanged;
- with `maxReplyVoiceNotesPerBusinessDay: 1` and `maxAssignmentVoiceNotesPerBusinessDay: 1`, one
  reply and one assignment are both accepted, which proves the caps are separate;
- inserting a `task_reply` note with a null `reply_instruction_id`, or an `assignment` note with one
  set, is rejected by `chk_voice_notes_reply_instruction`.

## Related

- `docs/solutions/architecture-patterns/bounded-group-origin-telegram-reporting.md`, which covers
  the `team_report` lane, the first purpose split from assignment, and its receipt-time revalidation
  and terminal capped receipts.
- `docs/solutions/workflow-issues/reset-script-drifted-from-the-schema-it-empties.md`, which covers
  why every new table or FK into `instructions` or `voice_notes` must extend the reset SQL, its
  counts, and its test seed in the same PR.
- `docs/solutions/workflow-issues/silent-voice-drops-hid-a-paused-intake-and-a-directory-miss.md`,
  which covers the rule that every refused employee voice gets a reason reply. That is why a refused
  `task_reply` voice needs its own `reply_target_closed` wording rather than "capacity".
