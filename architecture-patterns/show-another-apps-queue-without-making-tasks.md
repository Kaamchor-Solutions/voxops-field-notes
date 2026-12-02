---
title: "Show another app's work queue without turning it into tasks"
date: 2026-11-04
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: background_job
severity: medium
applies_when:
  - "Another deployment owns a queue that people triage in VoxOps"
  - "Reading a snapshot feed, where a missing row means something"
  - "A backlog must stay out of a feature on its first day"
  - "A prefilled form must also settle another record when it saves"
related_components:
  - persistence
  - frontend_stimulus
tags:
  - fleet-app
  - driver-tickets
  - feed
  - snapshot
  - dashboard
  - task-composer
---

# Show another app's work queue without turning it into tasks

## Context

Drivers report breakdowns to a separate fleet app, and the owner must give each pending report to a person
in VoxOps. VoxOps has one task model with many readers: task lists, digests, reminders, day close, and
AI Reports. An `instructions` row for each ticket would put an unowned item in all of them, give
`unassigned` a third meaning, and need a tombstone for each ticket the fleet app closed first.

## Guidance

**Keep the foreign item outside the task model until a person decides.** `network_tickets` has its own
table and states, so no task reader changes. A ticket the fleet app closes first leaves the panel with no
cleanup.

**Reuse the one authoring path, and cross into the task model inside its transaction.** Designate
opens the prefilled `TaskComposer`, as a Suggested task does, and the save carries one more id.
`designateNetworkTicket` runs inside `createInstruction`'s serializable transaction. A failed save
leaves the ticket waiting, and this includes a failed co-owner add, which comes later in the same
transaction. A second designate gets 409 and makes no second task.

**Decide what an absent row means, and how a wrong answer heals.** The feed is a snapshot, so a missing
ticket gets `left_pending_at`, and the next snapshot clears it if the ticket returns. The fleet feed
needs a shrink guard because a lost bus changes links on settled work. This feed does not, because a
bad snapshot changes only what the panel shows until the next read, and it never touches a task.

**A capped feed limits what an absence can prove.** With `truncated`, only rows newer than the feed's
oldest row can be marked. An older row is off the page, not gone.

**Let the first good read set the go-live line.** A migration timestamp or a config value would have
to be guessed. `tickets_from_at` is written once, by the first sync that works, and it lives in the
global `network_ticket_sync` row so a demo reset does not bring the backlog in.

**Write only a real change.** The worker reads the feed every two minutes. An upsert that rewrites
every row would take row locks on a quiet feed and could collide with an operator's serializable save.

**Show how sure the source was.** The fleet app can guess a bus from the last digits. The card shows the
heard digits beside a guessed bus. The link is stored as an operator decision because the operator
read that card before saving, not because the fleet app made it.

## Why this matters

- The bus mirror can lag the ticket feed, so `network_tickets.bus_id` has no foreign key. Designate
  checks `fleet_buses` and writes no link for a bus the mirror does not hold yet. The bus-link pulse
  reads the plate from the task text later.
- Feed text is untrusted and reaches Telegram only after an operator reviews it in the composer. It
  is clamped to what `parseManualInstruction` accepts, so a prefilled form always saves.

## When to apply

Any time VoxOps must show work that another system owns. Ask what each task reader would do with the
item, and keep it out of the task model if the answer is "nothing useful" for most of them.

## Related

- `docs/solutions/architecture-patterns/a-ticket-task-reads-its-sender-from-the-ticket.md`
- `docs/solutions/workflow-issues/two-branches-one-drizzle-migration-number.md`
- `docs/plans/2026-11-04-002-feat-network-driver-tickets-plan.md`
