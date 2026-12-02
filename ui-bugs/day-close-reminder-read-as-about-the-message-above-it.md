---
title: "A day-close reminder that names no task reads as being about the message above it"
date: 2026-10-25
category: ui-bugs
module: voice-notes-worker
problem_type: ui_bug
component: messaging
severity: medium
symptoms:
  - "Two \"Reminder: this instruction is still pending.\" DMs arrive at 19:00 right under a \"This has been reported as done\" relay"
  - "The recipient reads them as repeat reminders about the task that was just closed"
  - "Neither reminder is a reply, so Telegram shows no quote of which task it means"
root_cause: logic_error
resolution_type: code_fix
related_components:
  - background_job
tags:
  - telegram
  - reminder
  - day-close
  - outbox
  - reply-threading
  - assigner-feedback
  - relay
---

# A day-close reminder that names no task reads as being about the message above it

## Problem

The day-close `reminder` outbox kind sent every recipient the same frozen line, unthreaded. In a DM that also carries
relays about *other* people's tasks, that line was read as being about whatever message sat directly above it, so a
correct reminder looked like the bot contradicting itself.

## Symptoms

- A user reported, with a screenshot of an employee's DM: a "✅ This has been reported as done. <owner> · <Team>"
  relay with its Follow up button at 18:47, then two "Reminder: this instruction is still pending." messages at 19:00.
- The reading was "after <owner> closed the task, it is getting two repeat reminders that it is still pending."
- Neither reminder had a reply quote, so nothing in Telegram tied it to any task.

## What Didn't Work

The obvious reading — a reminder fired for the completed task, twice — is wrong on three counts, and checking them is
the fastest way to triage the next report like this:

- **Recipient.** Reminder rows are addressed to the task's *owner* (`enqueueReminderRows`,
  `worker/voice-notes/command-repository.ts:7010`, enqueued by `finalizeEod` at `:5087`). The relayed task was owned by
  another employee; the DM belonged to the person who *assigned* it. A reminder for that task could never land there.
- **Status.** The claim pre-cancel withdraws reminder rows whose task is completed, deleted, or a general update
  (`command-repository.ts:5382`), so a closed task's pending reminder is canceled before it can send.
- **"Repeat".** The message key is `reminder:{instructionId}:{slot}`, so one task gets at most one row per slot, and
  the scheduled slots (`eod` at cutoff, `morning` at 09:00) are hours apart; a single `catchup` replaces both
  only when both have already passed. Two reminders at the same minute are two
  different tasks — here, two of the recipient's own open tasks, one of which (with its buttons) was a few messages
  higher in the same chat.
- The 19:00 timestamp is simply the cutoff: `eodHour` defaults to 19 (`worker/voice-notes/config.ts:264`).

So the reminders were correct. The defect was that the message gave the reader nothing to place it by.

## Solution

Join the task at claim time and let the dispatcher thread the reminder under its own task DM and quote the task
(branch `fix/eod-reminder-names-task`).

Claim (`command-repository.ts:5624`, `:5634`) — the existing instruction join now covers the `reminder` kind and
selects the task message id:

```sql
-- before
LEFT JOIN instructions i
  ON i.id = o.instruction_id AND o.kind IN ('instruction', 'scheduled_reminder')
-- after
SELECT ..., i.telegram_message_id AS task_telegram_message_id, ...
LEFT JOIN instructions i
  ON i.id = o.instruction_id AND o.kind IN ('instruction', 'scheduled_reminder', 'reminder')
```

Dispatch (`worker/voice-notes/message-outbox-dispatcher.ts:1128`, `composeDayCloseReminder` at `:1188`):

```text
before:  Reminder: this instruction is still pending.            (new message, no reply)

after:   ↳ reply to the task DM
         Reminder: this task is still pending.

         “Check the van's fan belt and ask the supplier about spare parts.”
```

- The English is whitespace-collapsed and cut with `fitSection` to 160 characters, the same excerpt shape the
  assigner-feedback relay uses.
- With no English (a purged task) it falls back to the row's frozen `payload.text`, still threaded when the message
  id survives.
- `replyToMessageId` is used only when the joined id is a safe integer, and always with
  `allowSendingWithoutReply: true`. That flag is opt-in (`worker/voice-notes/telegram.ts:103`): without it the
  client sends a bare `reply_to_message_id`, and a deleted task message, or a Telegram ID changed in Manage, turns the
  reminder into a 400 instead of an unthreaded send. The first version of this fix missed the flag; its tests
  pinned `{ replyToMessageId }` and passed, so the test now pins the flag too.
- No keyboard: the threaded task DM already carries every answer button, and the product prefers fewer buttons.

## Why This Works

Telegram has no notion of what a bot message is "about" except the reply quote. An unthreaded message is read in
chat order, and since the feedback relays landed in the same DMs as the owner's own task traffic, chat order stopped
being a safe proxy for subject. Threading restores the link mechanically; the quoted English covers the case where the
task DM is far up the chat or gone.

Because the message is composed from a live join rather than from the payload, rows enqueued *before* the fix — the
`morning` reminders already queued in production — send in the new form with no migration or backfill. The
`scheduled_reminder` kind never had this problem: it already re-sends the full bilingual task with its buttons
(the dispatcher comment at `message-outbox-dispatcher.ts:1087` says why).

## Prevention

- Any bot message that refers to a specific task must identify it on its own: reply under the task DM, quote the
  task, or both. Chat position is not identity, especially in a DM that also receives relays.
- Prefer joining reply targets and task text at claim time over freezing them into the payload. Frozen text can't be
  improved for rows already queued; a join fixes them on the next claim.
- Triage for "duplicate reminder" reports: check the recipient against the task owner, the task status against the
  claim pre-cancel, and the slot keys before assuming a duplicate send.
- Tests: `tests/message-outbox-dispatcher.test.ts` ("day-close reminder") pins the reply target, the quote, the
  cut, the purged-task fallback, and the unthreaded case; `tests/command-domain-schema.integration.test.ts` ("joins a
  day-close reminder's task message id and English at claim time") fails against the old join.

## Related Issues

- [Relay must land where the sender reads it](../architecture-patterns/relay-must-land-where-the-sender-reads-and-answer-back.md)
  — the relay this reminder landed under; also guards the same `Number(null)` threading trap.
- [Relay owner feedback to the task sender](../architecture-patterns/relay-owner-feedback-to-the-task-sender.md)
  — the "ids in the row, compose at dispatch" rule this fix extends to reminders.
- [Superseding outbox rows on reassignment](../architecture-patterns/superseding-outbox-rows-on-reassignment.md)
  — the reminder row's key, slots, and owner addressing.
- [Digest Play number rides the callback into the voice caption](../architecture-patterns/digest-play-number-rides-the-callback-into-the-voice-caption.md)
  — the same shape of fix: a message that lost its meaning gains a label read live at dispatch.
