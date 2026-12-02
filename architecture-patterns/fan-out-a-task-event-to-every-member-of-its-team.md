---
title: "Fan a task event out to every member of its Team"
date: 2026-10-25
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: medium
applies_when:
  - "One Telegram event must reach every member of a Team, not just one owner or sender"
  - "Adding an outbox kind addressed to an employee other than the task's owner"
  - "A per-recipient row should be followed by a recording or other media"
  - "Writing a Postgres integration test that counts the recipients of a fan-out"
related_components:
  - messaging
  - database
  - testing_framework
tags:
  - fan-out
  - general-update
  - team
  - outbox
  - telegram
  - recipient-recheck
  - test-isolation
---

# Fan a task event out to every member of its Team

## Context

A "📣 General update" tap used to tell only the task's sender. The request was for the whole Team
to hear it: "the information should go to all members in the team". So the filing now DMs every
other active member and manager of the Team. Each DM carries the original text and the English,
and then the recording for a spoken task. It is the first outbox write that sends a task's content
to employees who neither own the task nor asked for it. Four things about it are easy to get wrong
and are not obvious from the final code.

## Guidance

**1. Leave out everyone who already has the message.**
`enqueueGeneralUpdateBroadcast` (`worker/voice-notes/general-update-broadcast.ts:29`) selects
active members of active departments in the filing Team. It leaves out two people:

- the filer, who is reading the DM they just tapped;
- an employee sender (`assigned_by_kind` of `manager` or `member`), because `enqueueAssignerFeedback` already queues them a
  relay in the same transaction. That relay lands where they spoke, which is their own DM or the
  command group.

Without the second rule, a sender in the same Team gets two DMs about one tap. The broadcast is
bounded by `MAX_GENERAL_UPDATE_RECIPIENTS` (line 21) and keyed
`general-update:{instructionId}:{employeeId}`. A task is filed at most once, so the key needs no
generation.

**2. The recipient check must be in the kind's own dispatch read, because the claim does not do
it.** `claimMessages` joins `employees e ON e.id = o.employee_id` with no `active` filter
(`worker/voice-notes/command-repository.ts:5666`). Kinds handled by the generic `composeMessage`
only need a non-null `telegram_user_id`, so a deactivated employee still gets them. For a Team
broadcast, "deactivated" is not the only way to stop being a recipient. Someone moved to another
Team since the filing is also no longer an audience. `readGeneralUpdateBroadcastDispatch` therefore
re-reads the recipient against `instruction_general_updates.department_id`. It cancels as
`general_update_recipient_inactive` unless the recipient is active, their Team is active, and it is
the filing Team (`general-update-broadcast.ts:151`). Route the kind ahead of `composeMessage` in
`dispatchMessageRow` so that read always runs.

**3. Chain the recording in `markMessageDispatched`, and cancel it silently.** The voice row
(`general_update_broadcast_voice`, key `{textKey}:voice`) is inserted only in the transaction
that marks the text sent (`command-repository.ts:5786`). That is the
`enqueue-dependent-rows-in-the-dispatch-transaction.md` pattern, here with one voice row per
recipient. Add the kind to **both** media lists, `MEDIA_OUTBOX_KINDS` in `command-repository.ts`
and `MEDIA_KINDS` in the dispatcher. They are kept in sync by hand. Missing `MEDIA_KINDS` sends
recordings in the parallel text lane; missing `MEDIA_OUTBOX_KINDS` lets one claim batch take many
recordings instead of one. The recording is unsolicited, like the assignment audio push,
so gone audio cancels as `general_update_audio_unavailable` and sends no "audio is no longer
available" note (`message-outbox-dispatcher.ts:795`).

**4. Test a fan-out with a Team of its own.** `employees` has no `demo_session_id`. The directory
is global, so a fan-out from one session reaches every active member of the department. The
Postgres integration fixtures all put their people in the seeded `Dispatch` department
(`tests/general-update.integration.test.ts:181`). By the time a later test runs, Dispatch holds
everyone from earlier fixtures, and an exact-recipients assertion fails. The `team()` fixture
(line 344) creates its own department with a filer, a sender, a teammate, a manager, an inactive
member, and an outsider in a second department, so one assertion covers every exclusion. Rows left
queued by earlier tests also mean a single `claimMessages(100)` may not return this session's rows.
Claim in a loop until empty and filter by session.

## Why This Matters

Each of these fails without an error:

- A missing exclusion sends a duplicate DM.
- A missing recipient check sends task content to someone who has left the Team.
- A missing media-list entry either sends recordings in the parallel text lane or lets one claim
  batch take many of them; both load several recordings into memory at once.
- A test on the shared department passes alone and fails in the full suite.

## When to Apply

- A notice to a Team, a manager group, or any set of employees chosen by Team membership.
- Any new outbox kind whose `employee_id` is not the task's owner.
- Per-recipient text followed by media.

## Examples

What a teammate receives (`tests/message-outbox-dispatcher.test.ts`, "general update broadcast
dispatch"):

```text
📣 General update · Dispatch
Shared by Meera
From: CEO

Original:
গাড়ী দহ বজাত আহিল

English:
The truck came at ten
```

That is followed by the recording, captioned `📣 General update · Dispatch`. No buttons are sent.
Typed work prints its English once, because its original is the same text.

## Related

- `docs/solutions/architecture-patterns/adding-a-terminal-status-means-widening-every-deleted-check.md`: the `general_update` status and the `fileGeneralUpdate` writer this extends.
- `docs/solutions/architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md`: the pattern the voice row reuses.
- `docs/solutions/architecture-patterns/relay-owner-feedback-to-the-task-sender.md`: the sender relay that makes excluding the sender safe.
- `docs/solutions/architecture-patterns/split-oversize-digest-into-chained-outbox-rows.md`: the earlier per-employee fan-out (`upcoming_digest`) and its `digest_recipient_inactive` check.
