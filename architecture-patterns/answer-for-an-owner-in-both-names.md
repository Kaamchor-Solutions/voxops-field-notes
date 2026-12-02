---
title: "Let an operator answer for a task's owner without losing who spoke"
date: 2026-11-03
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: service_object
severity: high
applies_when:
  - "One person acts through writers that attribute the row to another person"
  - "Adding a new name to messages that are composed at dispatch from row ids"
  - "Adding a table with a foreign key into a table the reset script deletes early"
  - "Adding a query to the preflight route's Promise.all"
  - "Adding an outbox kind that must survive its task closing"
related_components:
  - persistence
  - messaging
tags:
  - dashboard
  - telegram
  - web-answers
  - attribution
  - audit
  - outbox
  - reset
  - preflight
---

# Let an operator answer for a task's owner without losing who spoke

## Context

The web conversation answered a task only as the linked directory person, so an admin reading
someone else's task saw no buttons. The fix had to reuse the owner's writers, because a second
implementation of the status flip and its reminders would drift. But those writers attribute every
row to `employee_id`, so reusing them unchanged would have put words in the owner's mouth.

## Guidance

**Keep the subject on the rows; add the speaker beside them.** The work stays the owner's, so rows
keep `employee_id` and reports need no change. One `instruction_proxy_answers` row per answer links
to what it wrote. Existing tables gain no operator columns, and only one read per surface changes.

**Pass an id through the relay, and resolve the name in the reader.** Relays are composed at dispatch
from row ids. `proxyAnswerId` in the payload is one more id, and `proxyAuthorName` in the two readers
changes every template at once. Leader copies inherit it by copying the payload. Fail closed: a relay
naming a row that cannot be read is canceled, because the safe default of a missing join here is a
false statement in someone else's name.

**Do not spend what belongs to the owner.** The web lane deletes a standing `task_reply_intents` row
because the promised note has arrived. An operator's note is not that note, so the delete is skipped.

**Write the record only when something changed.** A plain Done on completed work writes nothing, and
notes on completed work are a `reply`, not a `done`. Otherwise the owner is told about an answer that
did nothing.

**Choose an outbox kind's pre-cancel on purpose.** `task_updated` is withdrawn once a task closes. A
notice that an operator closed it must not be, so `owner_answer_notice` copies the frozen-text send
and stays out of that list.

## Why this matters

Two traps here passed review of the plan and were caught only by reading the code they touch:

- `reset-demo-data.sql` deletes `instruction_replies` near the top. A new table with a `reply_id`
  foreign key therefore had to be deleted before it, not beside `instruction_edits` where audit
  tables usually sit. Seeding the new row in the reset test is what proves the order.
- The preflight route destructures `Promise.all` by position. A query added to the array without a
  matching name shifts every later result into the wrong variable, silently.

## When to apply

Any time a person acts for another through existing writers. Ask what each surface would say with
the new row missing, and make that case cancel rather than fall back to the subject's name.

## Related

- `docs/solutions/architecture-patterns/answer-telegram-tasks-from-the-web.md`
- `docs/solutions/architecture-patterns/relay-owner-feedback-to-the-task-sender.md`
- `docs/solutions/architecture-patterns/copy-an-exchange-to-an-observer-from-the-dispatch-transaction.md`
- `docs/plans/2026-11-03-004-feat-answer-for-owner-plan.md`
