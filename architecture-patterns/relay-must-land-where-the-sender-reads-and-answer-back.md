---
title: "A relay must land where the sender reads it, and the sender must be able to answer back"
date: 2026-10-24
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: medium
applies_when:
  - "Choosing which chat a Telegram relay to the CEO or another sender goes to"
  - "Adding a button that arms a sender's next DM message (not the owner's)"
  - "Letting a later message reach work that is already completed"
  - "Adding a second voice-note lane that carries reply_instruction_id"
related_components:
  - messaging
  - database
tags:
  - telegram
  - assigner
  - feedback
  - follow-up
  - intent
  - ceo-dm
---

# A relay must land where the sender reads it, and the sender must be able to answer back

## Context

Assigner feedback (`relay-owner-feedback-to-the-task-sender.md`) relayed every owner answer to
the task's sender. For a CEO task, `feedbackTarget` sent it **only** to the command group, under
the CEO's voice, because CEO voice is only accepted there. The CEO looked in their own DM with the
bot and reported "the reply is not showing up". The code worked; the message went to a chat the
reader was not watching. Nothing in the code or the logs looked like a failure.

The fix had two parts: a DM copy for the CEO, and a "↩️ Follow up" button so the sender can answer
the owner back. The owner then answers with the usual task buttons, which relay back. The loop is
closed.

## Guidance

**1. Address a private copy from data that names the speaker, read live.** The CEO is not in the
directory. The only durable link to the CEO's chat is `voice_notes.telegram_user_id` on the task's
voice note. `enqueueAssignerFeedback` queues a second row with `payload.target = "ceo_dm"` (key
`{key}:ceo-dm`) and stores no id. `feedbackTarget` resolves the chat at dispatch and only while the
account is still in `allowedUserIds` (`worker/voice-notes/message-outbox-dispatcher.ts`,
`feedbackTarget`). Purge nulls the speaker, so the copy is withdrawn without special code.
A designated driver ticket has no speaker: see `a-ticket-task-reads-its-sender-from-the-ticket.md`.

**2. Never write a placeholder outbox row.** A first draft inserted a "group-seen" row so the group
still paid the per-task cap when only the DM copy went out. Every outbox row is dispatched as a
real message. Instead, count each channel on its own:
`count(*) FILTER (WHERE payload_json->>'target' IS NULL)` versus `= 'ceo_dm'`.

**3. Put an answer-back button only in a private chat.** "Follow up" (`fu:`) rides a relay only
when the target is private and the live status is open or completed. Anyone in the group could tap
it there. The tap re-checks that the tapper is the task's assigner, as the designation tap does.

**4. Key a sender's intent without a Telegram id.** `assigner_followup_intents.assigner_key` is
`employee:{id}` or `ceo:{pseudonymizeAuditActor("telegram:"+userId)}`. The session-salted HMAC is
stable, so the next message finds the row, and it is one-way, so nothing raw is stored. For an
employee sender, the intent joins the last-tap-wins set: `lockEmployeeIntents` locks it with the
notes and photo intents, and each arm clears the others (`one-writer-for-notes-taps-with-last-tap-wins.md`).

**5. A new CEO DM path must fall through when nothing is armed.** A CEO account can also be in the
directory and assign by DM voice. `handleCeoPrivateVoice` returns `null` when no follow-up is
armed, so the old path still runs. An early return would have silently broken that.

**6. An answer to finished work must stay on that work.** A follow-up may question a Done task.
`explicitTaskReplyTarget` (`worker/voice-notes/task-reply-target.ts`) matches a reply to a
follow-up DM (`instruction_followups.telegram_message_id`) while the task is open **or completed**.
If it matched open work only, the reply would fall back to the owner's most recent open task and be
filed on the wrong task. In the same way, `startTaskNote` reopens completed work for `ip:`/`rn:`
only when a follow-up came after `completed_at`.

**7. A second purpose on `reply_instruction_id` widens the CHECK.** The follow-up voice is
`purpose = 'assigner_followup'`, and `chk_voice_notes_reply_instruction` became
`purpose IN ('task_reply','assigner_followup')`. The reset deletes both kinds before
`instructions`. Every other site follows
`adding-a-voice-note-purpose-means-splitting-every-assignment-default.md`.

## Why This Matters

A relay that reaches a chat nobody reads is the same as no relay, and it gives no error. A one-way
relay also leaves the sender with no way to answer except opening the dashboard. The owner's
buttons already define every answer, so sending them again on the follow-up costs nothing and
needs no new reply vocabulary.

## When to Apply

- Before you choose a relay destination, ask where the recipient will actually look. Do not ask
  only where the conversation started.
- When a button arms a message from someone who is not the task owner.

## Examples

`Number(null)` is `0`, which is a safe integer. A follow-up whose task DM never went out would
have threaded under message 0. A dispatcher unit test caught this:

```ts
// before
const replyTo = Number(source.taskMessageId);
// after
const replyTo = source.taskMessageId === null ? Number.NaN : Number(source.taskMessageId);
```

Test pitfalls from this work:

- A hex HMAC can contain the digits of the Telegram id. `not.toContain(id)` is therefore a flawed
  privacy check. Assert the format instead: `/^ceo:[0-9a-f]{32,}$/`.
- A fixture's own seeded voice note counts toward the assignment day cap. Leave room for it when
  you prove that a new lane does not spend that cap.
