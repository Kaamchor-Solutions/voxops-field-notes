---
title: "A Telegram Done left the dashboard's task list reading pending"
date: 2026-12-02
category: ui-bugs
module: command-dashboard
problem_type: ui_bug
component: frontend_stimulus
severity: medium
symptoms:
  - "An employee taps Done in Telegram, but the CEO's dashboard still shows the task as pending"
  - "The open conversation shows the Done, while the status chip beside it still reads pending"
  - "Pressing Refresh, or saving anything in the dashboard, makes the task read completed"
root_cause: logic_error
resolution_type: code_fix
tags:
  - polling
  - stale-while-revalidate
  - telegram
  - task-status
---

# A Telegram Done left the dashboard's task list reading pending

## Problem

When an owner tapped Done in Telegram, the CEO's dashboard kept the task as pending: its status
chip, "Pending today", the per-person counts, and the Calendar. The database was right.
`completeInstruction` runs `markInstructionCompleted`, the one status writer, which closes the
single row for everyone on it, co-owners included.

## Cause

`useResource` refetches only when its `revision` changes, and `/api/instructions` used
`revisions.instructions`, which only a dashboard save (`invalidationTargetsForMutation`) or the
Refresh button bumps. A Telegram tap is neither, so the list was never fetched again. The open
conversation looked live because `TaskDetailLoader` adds `useConversationPoll()` (15 s) to its
timeline's revision, but the task's `status` comes from the list, so the conversation showed the
Done beside a pending chip.

## Fix

- `useConversationPoll(intervalMs)` takes an interval; `TASK_LIST_POLL_MS` is 30 s, half the
  conversation's rate, because `listInstructions` has no row bound.
- `Home` fetches `/api/instructions` at `revisions.instructions + taskListPoll`. Both counters only
  grow, so the sum changes whenever either ticks, and stale-while-revalidate keeps the list on
  screen during each refetch.
- `CalendarPanel` adds its own poll to the calendar range only. Its `revision` prop also feeds an
  open task's conversation, which already polls; adding the poll to the prop would fetch it twice.
- The live report does not poll: a summary refresh can spend a paid collation call.

`tests/dashboard-task-list-poll.test.tsx` renders `Home` under fake timers and checks the list
refetches after 30 s with no save, and that a hidden tab does not poll until it is shown again.

## Lesson

Any dashboard read whose data Telegram can change needs its own refresh trigger; a revision that
only dashboard saves bump is silent about everything the bot does. AI Reports are the exception
by design: they are a frozen snapshot, read as of their last Update.
