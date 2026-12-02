---
title: "One writer for the task-DM notes taps, with last-tap-wins intents and replay before status"
date: 2026-10-23
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: messaging
severity: medium
applies_when:
  - "Adding a Telegram button that records a fact and arms the employee's next message in one tap"
  - "Two kinds of armed intent can both claim the same next message (a photo, a text, a voice note)"
  - "A tap both changes task status and must stay idempotent under callback replay"
  - "Widening a CHECK constraint that a plain count probe cannot see"
  - "Changing a prompt's keyboard while older queued rows still need the old buttons"
related_components:
  - background_job
  - persistence
  - frontend_stimulus
tags:
  - telegram
  - intent
  - task-reply
  - photo-completion
  - callback-replay
  - lock-order
  - message-outbox
  - preflight
---

# One writer for the task-DM notes taps, with last-tap-wins intents and replay before status

## Context

A task DM offered Done, "Not done – reply with notes", and "Done with photo". An employee could
not say "done, and here is more", and could not send a progress update or a question while the
work went on. The fix added two taps — "✅ Done with notes" (`dn:`) and "⏳ In progress" (`ip:`) —
beside `rn:` (`worker/voice-notes/message-outbox-dispatcher.ts:978-982`). Product decisions fixed
the shape: done at the tap, one message per tap (an album counts as one), and "Not done" moved to
the same one-tap flow (no Voice / Text step, photo accepted). "Done with photo" stayed.

Three existing mechanisms had to stretch, and each had an invariant that the obvious change would
have broken:

- The reply intent (`task_reply_intents`) only bound **open** work, so a note after "Done with
  notes" would have fallen through to the employee's newest open task.
- DM photos never read the reply intent; only `photo_completion_intents` routed a photo to a task.
- The not-done writer checked status **before** its replay guard, so a replayed `dn:` — whose first
  delivery had already closed the task — would answer "Instruction is no longer available".

Migration 0027 (`drizzle/postgres/0027_task_note_buttons.sql`) carries the schema change. The relay
shape was already set by the assigner feedback work: a notice first ("reported as not done … Their
notes will follow here."), the notes as their own messages after it (session history). The two new
taps keep that shape.

## Guidance

**One writer for every notes tap.** `startTaskNote(employeeId, instructionId, purpose, requestKey,
config, now)` (`worker/voice-notes/command-repository.ts:1363`) takes `purpose` from
`TaskNotePurpose = "not_done" | "done_notes" | "in_progress"`
(`worker/voice-notes/task-reply-target.ts:4`). The webhook maps the prefix to a purpose
(`webhook.ts:575`, regex at `webhook.ts:594`). In one transaction the writer:

1. takes the activity boundary (`command-repository.ts:1374`) — required for `done_notes`, which
   writes `completed_at`, and taken for all three so the lock order never varies;
2. locks both intent rows (`lockEmployeeIntents`, `command-repository.ts:1375`, defined at `:6214`),
   then the instruction row;
3. checks ownership, then **checks the prompt `message_key` before the status**
   (`command-repository.ts:1387-1390`);
4. checks status — open for `not_done`/`in_progress`, open or completed for `done_notes`
   (`command-repository.ts:1391`);
5. applies the hourly cap and returns `limited` with nothing written (`command-repository.ts:1399`);
6. queues the `reply_mode_prompt` with `{ reason: purpose, intentArmed: true }`
   (`command-repository.ts:1407`);
7. deletes the photo completion intent and upserts the reply intent with mode `any`
   (`command-repository.ts:1416-1419`);
8. writes the record: `markInstructionCompleted(..., withNotes: true)` for `done_notes`
   (`command-repository.ts:1430`), else an `instruction_not_done_marks` or
   `instruction_progress_marks` row plus a relay (`command-repository.ts:1445`, `:1457`).

```ts
const messageKey = `reply-prompt:${employeeId}:${requestKey}`;
const [replayed] = await tx<{ id: string }[]>`
  SELECT id FROM message_outbox WHERE message_key = ${messageKey}
`;
if (replayed) return "marked";
const actionable = purpose === "done_notes" ? PHOTO_COMPLETION_BINDABLE_STATUSES : EMPLOYEE_ACTIONABLE_STATUSES;
if (!actionable.has(row.status)) return "missing";
```

**The tap arms the promise; the prompt only asks.** The intent is written by the tap itself, so the
prompt carries no buttons. `dispatchReplyPrompt` branches on `payload.intentArmed`
(`message-outbox-dispatcher.ts:352`): armed rows get a heading per reason
(`NOTE_PROMPT_HEADINGS`, `:324`) plus "Send one message now: a text, a voice note, or a photo."
(`:329`). Rows queued before the release have no flag and keep the Voice / Text keyboard, whose
`rv:`/`rt:` callbacks still arm through `armTaskReply` (`command-repository.ts:1472`).

**The promise binds open or completed work; an explicit reply stays open-only.**
`NOTE_INTENT_BINDABLE_STATUSES` = assigned, sent, pending, completed
(`task-reply-target.ts:13`) gates only the intent branch (`task-reply-target.ts:70`); the
explicit-reply SQL keeps `status IN ('assigned', 'sent', 'pending')` (`task-reply-target.ts:51`).
Text (`storeEmployeeReply`), the voice webhook, and voice receipt
(`worker/voice-notes/postgres-repository.ts:194-206`) all go through `resolveTaskReplyTarget`, so
they inherit the rule with no other edit. The armed prompt must use the same rule, or every
`done_notes` prompt is cancelled: `resolveReplyPromptDispatch` gained `allowCompleted = false`
(`command-repository.ts:2098-2102`), and the dispatcher passes `armed`
(`message-outbox-dispatcher.ts:354`).

**The last tap decides, under one lock order.** Arming either kind of promise clears the other:
`startTaskNote` and `armTaskReply` delete `photo_completion_intents`
(`command-repository.ts:1416`, `:1494`), and `armPhotoCompletion` spends the reply intent
(`command-repository.ts:1337`). Every arm calls `lockEmployeeIntents` — photo intent row, then
reply intent row — before the instruction (`command-repository.ts:1311`, `:1375`, `:1481`). That is
the order the consumers already take (photo receipt, text reply, voice receipt). The clearing
happens after the arm's own checks, so a refused tap leaves a standing promise alone.

**DM photos get a third task route and a new final classification.** In `storeEmployeeAttachment`
the precedence is explicit reply → Done-with-photo intent → note intent → general
(`command-repository.ts:757`). The note route classifies as `note_intent` (`:809`), never completes,
and spends the intent only once a new submission exists (`command-repository.ts:1080`). `note_intent`
joins `FINAL_CLASSIFICATION_AUTHORITIES` (`command-repository.ts:129`) so a later album member's
explicit reply cannot move the album, with its own `note_intent_preserved` audit label (`:944`).
The CHECK requires an instruction (`db/schema.ts:534`), which keeps these photos out of general
reports with no reader filter. Reusing `telegram_explicit` would have needed a fake
`classification_telegram_message_id` that then enters the lowest-message-id-wins rule; reusing
`completion_intent` would have made the acknowledgement say "✅ Marked done." on in-progress notes.

**Progress marks get their own table.** `instruction_progress_marks` (`db/schema.ts:740`) mirrors
`instruction_not_done_marks` instead of adding a `kind` column. An older image rolled back over
0027 would otherwise read in-progress rows as "Not done" chips, and every not-done reader would need
a kind filter. The dashboard reads the current owner's latest mark of each kind on open work
(`command-repository.ts:2264-2273`) and shows whichever is later (`app/page.tsx:2324-2326`). The
cost is the known reset-drift list: reset SQL, `reset-demo-data.sh` counts, reset test seed,
`dropFutureOccurrences` (`command-repository.ts:7043`), and the preflight count
(`command-repository.ts:2756`).

**Relay events are explicit.** `AssignerFeedbackEvent` gained `{ event: "in_progress", markId }` and
`withNotes` on `done` (`worker/voice-notes/assigner-feedback.ts:23-26`); the payload stays ids
plus a boolean (`:133-147`), and `readContent` returns `withNotes` only when stored (`:253-254`).
The dispatcher branches on `in_progress` explicitly (`message-outbox-dispatcher.ts:543-547`) — the
old final `else` is the reply branch, which reads `content.text`, a field an `in_progress` content
does not carry.

**Probe widened CHECKs in the catalog.** `assertTaskNoteSchema` (`command-repository.ts:2887`)
checks `pg_constraint` for `'any'` on `chk_task_reply_intents_mode` and `'note_intent'` on
`chk_photo_submissions_classification_authority`; preflight calls it
(`app/api/voice-notes/preflight/route.ts:138`) and names the surfaces (`:185-187`). A count query
would pass on a 0026 schema while every tap failed on the constraint.

**Migration from a host whose IP changed.** `migrate.sh` opens a temporary firewall rule for
`AZURE_MIGRATION_CLIENT_IP` (`infra/azure/migrate.sh:72-74`), read from the file named by
`AZURE_ENV_FILE`, default `.env.azure.local` (`infra/azure/lib.sh:13`). When the stored IP is stale,
the psql round trip fails before anything moves. A `chmod 600` scratch copy with the current public
IP, passed as `AZURE_ENV_FILE` and deleted afterwards, applies the migration without editing the
operator's file.

## Why This Matters

- **Replay order.** Telegram replays a callback when the first answer probably never landed, so the
  replay's answer is often the only one the employee sees. Checking status first turns a
  successful "Done with notes" into "no longer available" on exactly that path.
- **Binding completed work.** "Done with notes" closes the task before it asks. An open-only intent
  would file the note on whatever open task was newest — a silent misattribution, the failure the
  intents exist to prevent.
- **Last tap wins.** Without clearing, a standing "Done with photo" for task B outranks a later
  "In progress" on task A, and the photo meant as a progress note closes B.
- **Lock order.** The arms previously locked the instruction before the intent row while consumers
  did the reverse. Deadlocks are retried, but each new writer that adds the inversion makes them
  more frequent.
- **Cap refuses the whole tap.** Completing a capped `done_notes` would close the task with no prompt,
  so the employee would never be asked for the notes the button promised.

## When to Apply

- Adding a new answer button to the task DM that records something and expects a follow-up message.
- Letting a standing intent bind a task whose status the same tap changes.
- Adding a second kind of per-employee promise that competes for the same next message.
- Any idempotent callback writer whose own first delivery changes the state its guard checks.
- Widening a CHECK constraint that only a write would hit.

## Examples

Before — the replay guard sat behind the status check, and the prompt armed nothing:

```ts
if (!EMPLOYEE_ACTIONABLE_STATUSES.has(row.status)) return "missing";
// ... cap ...
INSERT INTO message_outbox (...) VALUES (..., ${JSON.stringify({ reason: "not_done" })}::jsonb, ...)
  ON CONFLICT (message_key) DO NOTHING RETURNING id
```

After — replay first, status second, and the tap arms the promise and clears its rival:

```ts
if (replayed) return "marked";
if (!actionable.has(row.status)) return "missing";
// ... cap, prompt with { reason: purpose, intentArmed: true } ...
await tx`DELETE FROM photo_completion_intents WHERE demo_session_id = ${config.sessionId} AND employee_id = ${employeeId}`;
await upsertTaskReplyIntent(tx, { sessionId: config.sessionId, employeeId, instructionId, mode: "any", now });
```

Tests that encoded "completed unbinds the intent" were rewritten to use reassignment, which still
unbinds (`tests/task-reply-notes.integration.test.ts:314`, `:424`), and a new case pins the opposite
(`:326`, "still files the promised note on a task closed between the tap and the message"). The
new `Done with notes`, `In progress`, `the last tap decides`, and `photo notes` blocks in that file
cover replay, cap, clearing in both directions, album convergence, and the general-read exclusion.

## Related

- `docs/solutions/architecture-patterns/adding-a-voice-note-purpose-means-splitting-every-assignment-default.md` —
  introduced `task_reply_intents` and the single `resolveTaskReplyTarget` precedence this work arms at
  the tap and extends to DM photos and completed work.
- `docs/solutions/architecture-patterns/relay-owner-feedback-to-the-task-sender.md` — the assigner
  relay that gains the `in_progress` event and the `withNotes` flag; `markInstructionCompleted` is
  the one status writer "Done with notes" reuses.
- `docs/solutions/architecture-patterns/dictated-tasks-keep-their-recording-as-a-voice-note.md` —
  the precedent catalog probe (`assertDictationRecordingSchema`) that `assertTaskNoteSchema` follows.
- `docs/solutions/architecture-patterns/bounded-group-origin-telegram-reporting.md` — photo
  classification precedence, final authorities, and album convergence that `note_intent` joins.
- `docs/solutions/workflow-issues/reset-script-drifted-from-the-schema-it-empties.md` — why the new
  marks table extends the reset SQL, its counts, and the reset test seed in the same change.
