---
title: "Copy an exchange to an observer from the dispatch transaction, not its enqueue sites"
date: 2026-10-30
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: medium
applies_when:
  - "A third party (a Team leader, an auditor) must receive a copy of messages already sent between two other people"
  - "The message to copy is enqueued from many call sites, each with its own skip rules and caps"
  - "A dispatch-time read for a copy is tempted to reuse the original kind's whole dispatch read"
  - "Adding a directory field that names one employee per Team"
related_components:
  - messaging
  - database
tags:
  - team-leader
  - leader-copy
  - outbox
  - mark-message-dispatched
  - observer
  - fan-out
  - telegram
---

# Copy an exchange to an observer from the dispatch transaction, not its enqueue sites

## Context

The request was for a Team leader to be "notified of all the internal
comms that are happening inside the group": whenever two employees talk through the bot, the
leader gets "person A has communicated with person B" plus the message. VoxOps cannot see private
Telegram chats between employees, so "communication" means the bot-mediated exchanges:

- a task one employee assigns another: the `instruction` outbox row of a `manager`/`member` task;
- each answer the owner relays back to an employee sender: `assigner_feedback{,_photo,_voice}`;
- each follow-up the sender sends on: `task_followup{,_voice}`.

The obvious first design hooks a copy into every place those rows are enqueued. That means
`enqueueAssignerFeedback`'s seven callers, `enqueueSubmissionPhotoFeedback`'s two, and
`recordFollowup`'s two. The design that shipped instead queues every copy from one place:
`markMessageDispatched`, in the transaction that records the copied message as sent.

## Guidance

### 1. Queue the copy when the original is recorded as sent

`PostgresCommandRepository.markMessageDispatched`
(`worker/voice-notes/command-repository.ts:6151`) ends by calling
`enqueueLeaderCopiesOfExchange` (`:6345`, defined at `:7387`). The `instruction` branch queues the
assignment copy beside the recording push (`:6336`). The copy:

- **inherits every gate of the original for free.** The relay already skips self-assigned work and
  group posts the sender read, caps itself per task-hour, and is withdrawn when a photo moves off
  the task or the sender is deactivated. A relay that never dispatched produces no copy, so none
  of that is re-implemented for leaders.
- **never describes an undelivered message, and never arrives first.** The copy row cannot exist
  until Telegram accepted the original.
- **takes its key from the original's key**: `leader:{copiedKey}:{leaderId}`. Task DM keys are
  generation-scoped (`instruction:{id}:reassign:{gen}`), so a reassign is a new exchange and copies
  again, while a serializable retry or claim-lost replay hits `ON CONFLICT (message_key)`.

This is the same transaction that already orders `task_audio` after its text; see
[enqueue-dependent-rows-in-the-dispatch-transaction](./enqueue-dependent-rows-in-the-dispatch-transaction.md).
The new reason to use it is gate inheritance and a single enqueue site, not only ordering.

One thing does not inherit: the people on a task can change after the original was sent. Whoever is
on the task must be checked at the copy's dispatch as well as at enqueue, and an assignment copy
waits `LEADER_ASSIGNMENT_COPY_HOLD_MS` so that check can see a "➕ Add people" tap. See
[share-one-task-between-several-owners](./share-one-task-between-several-owners.md).

Two exclusions still have to be stated explicitly:

- **The CEO's DM copy of a relay.** It has `payload.target = "ceo_dm"` and is not an
  employee↔employee exchange.
- **A filed General update.** A leader who already has a `general_update_broadcast` row for the
  task is skipped (`worker/voice-notes/leader-copy.ts:78-83`): the Team broadcast reached them, and
  only the other participant's leader still needs a copy. This runs the other way from the
  broadcast's own exclusions in
  [fan-out-a-task-event-to-every-member-of-its-team](./fan-out-a-task-event-to-every-member-of-its-team.md).

### 2. Read the original's content, not its whole dispatch read

`readAssignerFeedbackDispatch` cancels a relay when the *sender* is inactive, and
`readFollowupDispatch` cancels when the owner changed or the task left `FOLLOWUP_STATUSES`
(`worker/voice-notes/assigner-followup.ts:267`). Those checks answer "may this recipient still
receive it?", which is the wrong question for a copy of a message that was already delivered.
`readContent` was therefore exported as `readAssignerFeedbackContent`
(`worker/voice-notes/assigner-feedback.ts:291`), and the copy's own read (`readLeaderCopyDispatch`)
applies only observer checks:

- The recipient must still be `leader_employee_id` of the Team the row was queued for, and that
  leader and Team must be active.
- The task must not be `deleted` (`leader-copy.ts:265`). Do not use `TERMINAL_STATUSES`: a copy of
  a Done or of a General update is about finished work on purpose.

### 3. A per-Team person pointer: validate at write, clear on the person's own write

`departments.leader_employee_id` (migration `0033_team_leaders`) must name an active member of that
Team.

- `updateDepartment` validates the leader with `SELECT … FOR SHARE` on the employee row, and sets
  the column with `CASE WHEN provided` so that `null` can clear it (COALESCE could not).
- `updateEmployee` clears the column in its own transaction when the leader moves Team or is
  deactivated (`worker/voice-notes/directory-repository.ts:163`). Reactivating them does not
  restore it.

Both writers take the employee row before the department, so they cannot deadlock. The enqueue in
`markMessageDispatched` reads the directory without row locks, because taking them there would
invert that order. A leader changed in between is caught by the dispatch-time read.

## Why This Matters

Hooking eleven call sites would have meant eleven places to keep in step with the relay's skips
and caps. A missed one would copy:

- a self-assigned note to the leader;
- a group post the leader may already have seen;
- a photo the employee moved to another task.

Reusing the relay's dispatch read would have silently dropped every copy once the sender left the
company, or once a follow-up's task was reassigned. That is exactly when a leader most wants the
history.

## When to Apply

- Any future "also tell X" requirement over existing outbox traffic, such as a manager CC or a
  compliance copy. Hook `markMessageDispatched` on the copied kinds, key off the copied row's key,
  and give the copy its own content-only read.
- Not for a message that must go out even when the original fails, or before it is delivered. The
  dispatch hook only fires on success.

## Examples

Hooking the source, rejected: repeated at every caller, and drifts.

```ts
await enqueueAssignerFeedback(tx, { ... });
await enqueueLeaderCopies(tx, { ... }); // and again in 10 other places, each re-checking skips
```

Hooking the dispatch, shipped: once, after Telegram accepted the original.

```ts
// markMessageDispatched, after the row is marked 'dispatched'
await enqueueLeaderCopiesOfExchange(tx, row, claimed.payload_json, now);
```

Tests that pin the pattern are in `tests/team-leader-copy.integration.test.ts`: a cross-Team
assignment yields two leader rows, a CEO DM copy yields none, a General update skips the
broadcast-covered leader, and a moved photo or a replaced leader withdraws the copy. They drive
the hook by claiming a row and calling `markMessageDispatched` directly. Re-inserting a pending
leader row under its own key fails on the unique key, so claim the existing row instead.
