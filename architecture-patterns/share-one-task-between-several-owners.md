---
title: "Share one task between several people without changing who owns it"
date: 2026-11-04
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: service_object
severity: high
applies_when:
  - "A row with one owner column must serve several people"
  - "One person's delivery failure must not change the status of a row other people share"
  - "A path rebuilds outbox rows by a parent id and re-queues them for one recipient"
  - "A Telegram keyboard takes several taps before it is submitted"
  - "One outbox key must be sent more than once for the same message"
related_components:
  - persistence
  - messaging
tags:
  - telegram
  - outbox
  - ownership
  - designation
  - keyboards
  - reminders
---

# Share one task between several people without changing who owns it

## Context

A task had one owner, `instructions.employee_id`, and about 40 reads used it. A sender had to be able
to give one task to several people, in the dashboard and in Telegram. The first Done closes the task
for all of them. Telegram has no multi-select list, so the choice is made with buttons that act as
tick boxes.

## Guidance

**Keep the owner column; add the others beside it.** `employee_id` stays the lead, so every read that
asks "who owns this?" keeps one answer. `instruction_co_owners` holds the others. A second question,
"is this person on the task?", goes through one module, `task-owners.ts`. Do not write a new
`employee_id` comparison.

**Split what is shared from what is personal.** The row is shared: status, due time, and the close.
Delivery is personal: each person has their own DM, reminders, and message id. The first shared write
wins, and the others get a notice.

**Give the extra recipients their own outbox kind.** The `instruction` kind sets the task's status and
parks it as `send_failed`. If a co-owner used that kind, one blocked chat would fail the task for
everyone. `co_owner_task` uses the same composer and is charged the same way, but it changes nothing on
the task.

**Find every path that rebuilds rows by parent id.** Reassign and schedule changes clear reminders by
`instruction_id`, then queue them again for the lead. Each of these paths must also queue the co-owners,
or their reminders stop with no error. This failure shows no symptom in a test that reads the lead only.

**Keep a close's notice out of the claim pre-cancel.** Otherwise the close withdraws its own notice.
`task_closed_notice` copies `task_updated` and stays out of that list, like `owner_answer_notice`.

**Delete when a re-add can mint the same key.** Removing a person deletes their reminder rows and does
not cancel them. A re-add in the same schedule generation mints the same key, and a canceled row holds
that key against `ON CONFLICT DO NOTHING`.

**Keep the callback token through a tick.** The re-render normally mints a new token. On a tick keyboard,
the sender taps again before the edit lands, and that second tap must still work. A tick keeps the token
and the pinned list, and changes only the labels. A Team or Back tap changes the list, so it still re-pins.

**Scope a repeated edit's key by its revision.** `designation_resolved` had a fixed key. A second "Add
people" round hit the first row's key, so the message never changed. The key now carries
`render_revision`.

**Key an observer's copy by the message, not by the delivery.** A Team leader's copy was keyed by the
outbox row it copied. That was correct while one message was one row. On a shared task, one message is
one row per person, so a leader got one alert per person, each with the recording and files. The copy now
uses a key that all the rows share: the lead send's key for a task, and the first row's id for a
follow-up. `ON CONFLICT DO NOTHING` then allows one copy, in any dispatch order, and needs no check of
what was sent before. A key on the lead's row does not change a solo task. Read the names at dispatch, so
the one copy names everyone on the task, and not only the person whose DM went first.

That key did not end the repeats. A leader's phone showed three messages for one voice note, for two
other reasons. The copy and its recording were two rows, so one message was two Telegram messages: a
spoken message is now one voice row with the words as its caption. And the "leader is on the task" check
ran only at enqueue, while the copy went out in seconds: the sender then tapped "➕ Add people", so the
leader got the task DM as well. An assignment copy now waits two minutes, and the check runs again at
dispatch. Judge an observer's copy by what the person's chat shows, not by how many rows have one key.

## Why this matters

Two faults passed the plan and were found only by tests:

- A stale tap on index 0 of an old keyboard opened "Add people", because the add button took the first
  free index. It now has a fixed index above any list. A fixed index brought a second fault: the same
  index on an open prompt answered `closed`, not `missing`. The index counts only when the prompt is
  `resolved`.
- The follow-up cap counted `distinct received_at`. This under-counted when two follow-ups had the same
  time. One follow-up writes one row per owner, keyed `{sourceKey}:{employeeId}` after the first, so the
  cap now tests the key and counts what was said, not who heard it.

## When to apply

Use this when a row with one owner must serve several people. Keep the old column if most reads ask for
one answer. Before adding the new table, list every writer that clears child rows by parent id. Each of
them is a place where the extra people can be dropped with no error. Also list every observer of the old
single delivery, such as a copy or a relay. Each of them is a place where one event can become several.

## Related

- `docs/solutions/architecture-patterns/answer-for-an-owner-in-both-names.md`
- `docs/solutions/architecture-patterns/relay-owner-feedback-to-the-task-sender.md`
- `docs/solutions/architecture-patterns/copy-an-exchange-to-an-observer-from-the-dispatch-transaction.md`
- `docs/plans/2026-11-04-001-feat-shared-tasks-plan.md`
