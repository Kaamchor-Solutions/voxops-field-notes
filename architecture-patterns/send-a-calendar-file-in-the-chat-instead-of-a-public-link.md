---
title: "Send a calendar file in the chat instead of a public link"
date: 2026-11-04
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: telegram
severity: medium
applies_when:
  - "Giving an Employee a file from a Telegram button"
  - "Choosing between a URL button and a callback button for something the bot can send itself"
  - "Changing the Add to calendar button or the `task_calendar_file` outbox kind"
tags:
  - telegram
  - calendar-file
  - calendar-link
  - outbox
  - entra-easy-auth
---
# Send a calendar file in the chat instead of a public link

## Problem

The "Add to calendar" URL button stopped at the Microsoft login on every tap. A signed public link
depends on deployment gates that no application test can see, and on a browser that opens the file.
Telegram's in-app browser handles `.ics` inconsistently. The user wanted only a file to import.

## Decision

The button is a callback (`cal:{instructionId}`). The bot sends `task.ics` in the chat.

```text
tap → webhook checks (private chat, active employee)
  → enqueueTaskCalendarFile (on the task, open, due time, hourly cap)
  → task_calendar_file row, ids and the tapped message id only
  → dispatcher: resolveTaskCalendarDispatch reads the person and the task again
  → buildIcs → sendDocument, threaded under the tapped message
```

A callback button carries the verified Telegram sender, so it needs no signature, no public route,
and no Entra exclusion. Ownership is checked at the tap and again at send.

## Rules to keep

- `buildIcs` is the one file writer, for the chat and for the route. `UID` and `SEQUENCE` must stay
  stable, so a re-import can replace the device event.
- Read the task at send, not at the tap. A file asked for after a reschedule carries the new time.
- A task that closed after the tap is canceled without a message. The tap was already answered.
- Keep the kind out of the media lane: it reads no stored object, and the user waits on the tap.
- Keep the hourly cap. A tap is free to repeat, and each tap sends a file.

## Why the route stays

Sent messages are never edited, so older DMs keep the URL button. The route needs two gates open:
`/api/calendar-link/*` in `excludedPaths`, and the prefix in `isPublicVoiceDemoPath` in `proxy.ts`.
CI's rollout does not apply `excludedPaths`, so that change needs its own step on the live app.

## Limits

- iPhone may not offer Add to Calendar from inside Telegram. The caption gives the Share path through
  Mail or Files. Test this on a real device after any change to the file.
- An imported event is a copy. It does not follow a reschedule or a close.

## Related

- `docs/solutions/workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md`
- `docs/solutions/architecture-patterns/signature-as-ownership-check.md`
- `docs/plans/2026-11-04-004-feat-telegram-calendar-file-plan.md`
