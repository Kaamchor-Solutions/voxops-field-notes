---
title: "Relaying an owner's task feedback back to whoever asked for the work"
date: 2026-10-22
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: medium
applies_when:
  - "Sending a Telegram message to a task's sender rather than its owner"
  - "Relaying employee content (text, voice, photo) to a second chat"
  - "Hooking a new side effect onto task completion"
  - "Adding an outbox kind that uploads a stored blob"
related_components:
  - messaging
  - database
tags:
  - message-outbox
  - telegram
  - assigner
  - feedback
  - durable-queue
  - photo-evidence
---

# Relaying an owner's task feedback back to whoever asked for the work

## Context

Done taps, Not done marks, text and voice notes, and task photos landed only on the dashboard.
The sender of the instruction (the CEO, or a directory employee who spoke it) had to open the
dashboard to see them. The goal was to run the whole loop from Telegram: the sender gets each
answer as a reply under the voice note they spoke.

## Guidance

**One outbox family, enqueued in the transaction that records the answer, composed at dispatch.**
Three kinds: `assigner_feedback` (done, in progress, not done, text reply), `assigner_feedback_photo`, and
`assigner_feedback_voice`. `enqueueAssignerFeedback` (`worker/voice-notes/assigner-feedback.ts:40`)
is called from:

- `markInstructionCompleted` (`worker/voice-notes/command-repository.ts:6466`), the one status
  writer. The Done tap, "Done with notes", and the Done-with-photo path all go through it, so all
  relay with no second implementation; "Done with notes" passes `withNotes`, which the relay turns
  into "Their notes will follow here." It runs only on a real status flip, so a replayed Done adds nothing.
- `startTaskNote`, beside the not-done or in-progress mark insert. A replayed callback writes no
  mark, so it queues no relay either.
- `storeEmployeeReply`, after a new reply row that names a task.
- `createReplyForVoice` (`worker/voice-notes/postgres-repository.ts:1081`), at the terminal
  translation checkpoint, so the relay carries the English.
- `markAttachmentStored`, so a photo is relayed only once its bytes are in blob storage. This also
  puts the photo after the "reported as done" text without any ordering logic.
- `enqueueSubmissionPhotoFeedback` (`assigner-feedback.ts:100`), called after a submission moves
  onto a task (explicit reply at receipt, employee retag), for photos that were already stored.

**Rows carry ids only.** The payload is `{ event, authorEmployeeId, replyId | attachmentId |
voiceNoteId }`, plus `withNotes: true` on a done from "Done with notes". `readAssignerFeedbackDispatch` (`assigner-feedback.ts:200`) reads the sender,
their chat, the voice reply target, and the content live. So a purged voice note, a removed photo,
a deleted task, or an inactive sender withdraws the relay, and no Telegram id is copied out of
`employees`/`voice_notes`. No migration is needed: `message_outbox.kind` has no CHECK.

**Message keys name the source row.** `feedback:done:{instructionId}:{completedAtIso}` (so a
reopened task that is done again relays again), `feedback:not-done:{markId}`, `feedback:in-progress:{markId}`,
`feedback:reply:{replyId}`, `feedback:voice:{voiceNoteId}`, and
`feedback:photo:{attachmentId}:{instructionId}`. The photo key names the task, so a photo moved to
a second task relays to that task's sender.

**Recipient rules follow the designation prompt** (`feedbackTarget`,
`worker/voice-notes/message-outbox-dispatcher.ts:537`):

| Sender | Chat | Thread |
|---|---|---|
| CEO | command group | under the CEO voice when it is still in that group |
| manager/member | the chat where they spoke: own DM, or command group | under their voice |
| manager/member, voice purged | own DM | none |
| operator, series, legacy null | command group | none; the text quotes the task |

Any other chat cancels the relay (`feedback_chat_revoked`).

**Two skips at enqueue.** Nothing is queued when the sender is the author (self-assigned work).
Content (reply, photo, voice) posted in the group is not echoed back when the sender reads that
same group (`assigner-feedback.ts:70`). Done, In progress, and Not done always relay, because a tap is
never visible in the group. The relays are capped at `MAX_ASSIGNER_FEEDBACK_PER_TASK_HOUR = 12`
(`assigner-feedback.ts:20`), which is enough for a ten-photo album and its Done.

**Media rides the existing serial lane.** Photo and voice kinds join `task_audio` in
`MEDIA_OUTBOX_KINDS` (`command-repository.ts:222`) and `MEDIA_KINDS` (`message-outbox-dispatcher.ts:206`).
One is claimed per batch and they are sent serially, so a batch never buffers many blobs. Photos
and audio share one container, so the dispatcher's existing `audio.get` reads both.

**Threaded text must survive a deleted target.** `sendMessage` gained `allowSendingWithoutReply`,
which sends `reply_parameters` with `allow_sending_without_reply: true`. Without it, a sender who
deleted their voice note would park the relay on a 400. The new `sendPhoto` and the existing
`sendVoice` always send that way.

## Why This Matters

- Enqueueing beside the write keeps the relay and the fact in one transaction: no answer is lost
  and none is relayed twice on a replay.
- Reading content at dispatch is what keeps retention honest. A copied caption or transcript in the
  payload would outlive the purge of the source.
- Putting the done hook in the shared status writer is the only way the two completion paths stay
  in step. A hook in `completeInstruction` alone would miss Done with photo.

## When to Apply

Use this shape for any message that tells a second person about an employee's action: enqueue in
the writer's transaction, store ids, decide the recipient and the words at dispatch, re-check the
chat against today's allowlist.

## Examples

A photo relay must check the image route's predicate and the task, not just the attachment id:

```sql
SELECT a.object_key, a.stored_mime_type, a.caption FROM instruction_attachments a
LEFT JOIN photo_submissions s ON s.id = a.submission_id
WHERE a.id = $1 AND a.demo_session_id = $2
  AND a.instruction_id = $3            -- moved to another task or to general: not this feedback
  AND a.status = 'stored' AND a.object_key IS NOT NULL
  AND a.expires_at > now()
  AND (a.submission_id IS NULL OR s.removed_at IS NULL)
```

A voice relay uses the full `getAudioRecord` predicate for playback and falls back to the English
alone when the audio has expired. It never cancels on that, because the words are still the
feedback.

Tests: `tests/assigner-feedback.integration.test.ts` (enqueue hooks, skips, cap, re-done, live
reads) and the `assigner feedback dispatch` block in `tests/message-outbox-dispatcher.test.ts`
(chat routing, threading, media, caption limit).

## Related

- `docs/solutions/architecture-patterns/routing-decline-designation-and-memory.md` — the
  designation prompt whose chat rules this reuses.
- `docs/solutions/architecture-patterns/late-bound-telegram-task-audio-recall.md` — the same
  "ids in the row, read at dispatch" rule for task audio.
- `docs/solutions/architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md` —
  ordering by transaction placement; here ordering comes from enqueueing the photo at storage time.
