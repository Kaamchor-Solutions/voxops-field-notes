---
title: "A ticket task reads its sender from the ticket, not from a stamp on the task"
date: 2026-11-05
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: telegram
severity: medium
applies_when:
  - "Giving a task a sender that `assigned_by_kind` does not name"
  - "Sending one outbox event to every allowlisted CEO account"
  - "Changing the CEO DM relay, Follow up, or the hourly relay cap"
  - "Adding a `FOR UPDATE` read that needs a fact from an optional row"
related_components:
  - messaging
  - database
tags:
  - telegram
  - driver-tickets
  - assigner
  - follow-up
  - ceo-dm
  - outbox
---

# A ticket task reads its sender from the ticket, not from a stamp on the task

## Problem

An owner answered a designated driver ticket, and the CEO saw the answer only in the group, with no
button. The CEO could not answer in Telegram. A CEO voice task already had this loop. A ticket task
did not, because it has no CEO mark and no voice note:

- `enqueueAssignerFeedback` queued no DM copy.
- `feedbackTarget` had no account to send to.
- `loadFollowupTask` refused the CEO's tap.

## Decision

A task with a `network_tickets` row has the CEO as its sender. Each of the three places reads this
from `network_tickets.instruction_id`.

```text
owner answers a designated ticket
  → one group row (no button, as before)
  → one `ceo_dm` row per slot, 0 to MAX_ALLOWED_USER_IDS - 1, key {key}:ceo-dm:{slot}
  → dispatcher: sorted allowlist[slot] → DM with Follow up
  → CEO tap → loadFollowupTask accepts the ticket → follow-up to the owner with every task button
```

Stamping `assigned_by_kind = 'ceo'` looks simpler and is wrong, for four reasons:

- The column names who spoke the work, and the task DM and the dashboard chip read it.
- Tickets that are already designated would need a backfill.
- Assigning a Team-held ticket later sets the kind to `operator`, which removes the stamp.
- `instruction_followups` needs a kind, so `loadFollowupTask` sets `"ceo"` for a CEO tapper. It does
  not copy the row's NULL.

## Rules to keep

- **A row holds a slot, never a Telegram id.** The writer has no allowlist, so it queues one row per
  possible account. The dispatcher resolves the slot against the sorted allowlist. An empty slot
  cancels as `feedback_chat_revoked`.
- **The cap counts answers, not rows.** It counts slot 0 and rows with no slot. If it counted each
  row, three rows per answer would use the hourly cap of 12 after four answers.
- **A CEO account gets no copy of its own answer.** The dispatcher compares the slot's account with
  the author's `telegram_user_id`, read live.
- **Use `EXISTS` beside `FOR UPDATE`.** `FOR UPDATE` cannot lock the null side of an outer join, so
  `loadFollowupTask` reads the ticket in a sub-select.
- **A parked copy stays local.** Only kind `instruction` sets `send_failed`. An account that did not
  start the bot loses its own copy, and no other account or the task is affected.
- **Voice-task keys do not change.** Only a ticket task uses the `:ceo-dm:{slot}` form.

## Limits

- Telegram refuses a first DM from a bot, so each CEO account must tap Start once.
- A follow-up reads "from CEO", also when another operator designated the ticket.
- Messages already sent do not change. The button comes on the owner's next answer.

## Test pitfall

A partial `as VoiceDemoConfig` in a test failed with `UNDEFINED_VALUE` at `ensureSession`. The
session insert reads more fields than the code under test does. Give the test every field that
`ensureSession` writes.

## Related

- `docs/solutions/architecture-patterns/relay-must-land-where-the-sender-reads-and-answer-back.md`
- `docs/solutions/architecture-patterns/show-another-apps-queue-without-making-tasks.md`
- `docs/plans/2026-11-05-001-feat-driver-ticket-follow-up-plan.md`
