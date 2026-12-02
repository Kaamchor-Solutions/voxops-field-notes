---
title: "Digest Play numbers ride the callback so replayed voices carry a caption"
date: 2026-10-21
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: messaging
severity: medium
applies_when:
  - "A Telegram button replays media whose meaning depends on a label that exists only in the composed message"
  - "Several replayed voice notes land in the same group chat and must be told apart"
  - "Extending callback_data on a button that older sent messages still carry"
  - "Adding a caption to sendVoice or a prefix to a fallback without changing the call shape for unlabelled rows"
symptoms:
  - "Digest Play buttons replayed the original voice with no text, so replies in the command group were indistinguishable"
related_components:
  - background_job
tags: [upcoming-digest, play-button, task-audio, callback-data, telegram, voice-caption, message-outbox]
---

# Digest Play numbers ride the callback so replayed voices carry a caption

## Context

The upcoming digest prints each task under a numbered header and gives a playable task a "▶ N" button: `dga:` on the all-teams digest, `tsk:a:` on an employee digest. A tap queues a `task_audio` row, and the dispatcher sends the original recording with `sendVoice`.

Before this change the recording went out with no text. In the command group, several taps put several bare voice replies under one "Upcoming tasks — all teams" part. Nobody could tell which voice belonged to which task. The user asked for the task number on the audio.

The difficulty: N is positional. `composeDigest` counts it while it lays out the sections. The database does not store it, and the next digest can give the same task a different number. The dispatcher cannot read N from the task row.

The Play buttons came from PR #78, which added the full-text digest and the `dga:` group replay. That work tested the callback, the enqueue, and the `sendVoice` reply target, but never how a replayed voice reads in the chat; the gap showed only in real use (session history).

## Guidance

1. **Put the number in the button.** The composer is the only place where N exists, so it appends N to the callback data:

   ```ts
   const button = { text: `▶ ${number}`, callbackData: `${audioPrefix}${task.id}:${number}` };
   ```

   With a UUID id, `tsk:a:{uuid}:{NN}` is 45 bytes and `dga:{uuid}:{NN}` is 43 bytes. Both are inside Telegram's 64-byte `callback_data` limit.

2. **Make the suffix optional in the webhook.** Buttons on digests already sent, and the `/tasks` list buttons (`tsk:a:${item.id}` with no number, from `composeTaskListPage`), must keep working:

   ```ts
   /^tsk:a:([A-Za-z0-9._-]{1,56})(?::([1-9]\d?))?$/
   /^dga:([A-Za-z0-9._-]{1,56})(?::([1-9]\d?))?$/
   ```

   When there is no suffix, `digestNumber` returns `null` and the replay has no caption.

3. **Keep the number on the outbox row, and store it where the row already keeps its target.** The group row seals `taskNumber` beside `chatId` and `replyToMessageId`. The employee row has no sealed payload, so it stores plain `{ taskNumber }`, or `{}` when there is no number. A digest position is not sensitive.

4. **Read the owner and team live at dispatch, not at tap time.** `resolveCommandChatTaskAudioDispatch` now LEFT JOINs `employees` and `departments` and returns `ownerName` and `departmentName` on both the `ready` and `unavailable` outcomes. The caption therefore names the current owner.

5. **Use one label helper for the header and the caption.** `digestOwnerLabel` was extracted from `digestBlock`. Team Pool work reads "unassigned":

   ```ts
   const caption = number === null ? undefined : `Task ${number} · ${digestOwnerLabel(source)}`; // group
   const caption = number === null ? undefined : `Task ${number}`;                             // employee DM
   ```

   The employee caption has no owner because the reader is the owner, and the employee digest header shows no owner either.

6. **The unavailable answer names the task too.** `sendUnavailableAudio` sends `"{caption}: audio is no longer available."` when there is a caption, and the old text when there is not.

7. **Keep the old call shapes when there is no number.** `digestTaskNumber` accepts only a positive safe integer. `voiceDelivery` returns `undefined`, not `{}`, when it has neither a reply target nor a caption. The employee path calls `sendVoice` without an options argument in that case. So a replay with no number sends exactly what it sent before. The Telegram client sets the `caption` form field only when it gets one.

No migration is necessary.

## Why This Matters

- A value that exists only in the composed message cannot be found again at dispatch. If you try to derive it again from the database (for example, the task's rank in a new scan), you get a number that can differ from the one the user sees on the screen.
- Telegram buttons stay on messages that are already sent. A strict regex change would make every older digest button answer nothing. The optional suffix lets old buttons work, without a caption.
- If the header and the caption use separate formatting code, the two can drift apart (normalization, length cap, "unassigned" wording). Then the caption no longer matches the header it points to.
- If `voiceDelivery` returned `{}`, the call shapes would change for every existing replay, and the unit tests that assert exact `sendVoice` and `sendMessage` arguments would break.

## When to Apply

- A Telegram message shows a value that only the composer knows (a position, a page index, a display label), and a later callback or outbox send must show that value again.
- You add a field to existing `callback_data`. Make it an optional suffix, check the byte budget against the 64-byte limit, and keep the unsuffixed form working.
- Do not put mutable facts (owner, team, status) in the button. Read them live at dispatch, as this change does for owner and team.

## Examples

Group replay, threaded under the digest part (the names are examples only):

```text
[voice]  Task 3 · Ravi Kumar (General)
[voice]  Task 5 · unassigned (Field)
Task 7 · Meera Sen (Stores): audio is no longer available.
```

Employee digest replay in a DM: `[voice] Task 2`. A `/tasks` list replay (`tsk:a:{id}`, no number) has no caption, the same as before.

New tests: `tests/message-outbox-dispatcher.test.ts` ("captions the recording with its digest number, owner, and Team", "names Team-Pool work unassigned, exactly as its digest header does", "names the task in the group's unavailable answer", "captions an employee digest replay with its number alone", "names the task in an employee digest replay's unavailable answer"), `tests/telegram-client.test.ts` ("captions a voice only when asked"), and changes in `tests/telegram-webhook.test.ts` and `tests/digest-domain.integration.test.ts`.

Status: on branch `feat/digest-audio-caption`; PR pending as of this writing.

Related: `docs/solutions/architecture-patterns/late-bound-telegram-task-audio-recall.md`, `docs/solutions/architecture-patterns/split-oversize-digest-into-chained-outbox-rows.md`.
