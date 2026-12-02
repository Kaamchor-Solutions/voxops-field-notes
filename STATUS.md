# VoxOps status

> **DRAFT — owner to confirm.** This page was drafted from the project's own description.
> Nothing here is final until the owner has reviewed it. Remove this notice once confirmed.

Last updated: _owner to fill in_

## What is built

VoxOps runs today as a rehearsal-grade system: a Node and PostgreSQL service on Azure, a
Telegram bot, and a web dashboard. It is used with real staff but is not sold with production
guarantees.

**Voice to task, in Telegram**

- The owner, or any active employee in the directory, sends a voice note in Assamese, Hindi,
  or English. It is transcribed, translated into English, and routed to the person it names.
- The task reaches that person as a Telegram message, followed by the original recording.
- When the voice names no one clearly, the bot asks the speaker to pick the person from
  buttons, and remembers the answer for later routing.
- One task can go to several people; the first Done closes it for everyone.
- Due times, reminders, a daily "upcoming tasks" digest, and recurring tasks.

**Answering a task**

- Employees answer with Done, Done with notes, In progress, Not done, or General update
  (news for the rest of their team), by text, voice, photo, or a PDF, Excel, or Word file.
- Each answer is relayed to whoever asked for the work, who can reply with a follow-up.
- Team leaders get a copy of the exchanges between employees in their team.
- Photos and files arrive as evidence on the task, or as general photo reports.

**Web dashboard**

- Five views: People, Teams, Calendar, AI Reports, and Manage.
- Calendar authoring, including dictation in any language that is turned into an English
  task for the operator to approve.
- AI Reports: an on-demand snapshot of the last fourteen business days, per team, per person,
  and per vehicle, with up to eight suggested tasks that an operator can create, mark done, or
  delete. Exports to PDF.
- Operators can correct translations, change a task's plan, pin glossary terms, and add name
  rules for routing; each correction feeds later runs.
- Linked dashboard users can answer their own tasks from the web, and an operator can answer
  for a task's owner, with both names recorded.
- Recognition of vehicle numbers in tasks and team updates against a read-only fleet list,
  with a per-vehicle work log.
- Three dashboard roles (viewer, operator, admin) with Microsoft sign-in.

**Not in scope**

Inventory, customers, invoices, accounting, multi-tenancy, and production operational
guarantees.

## In progress

_Owner to fill in. Suggested shape:_

- [ ] _Item — one line on what it is and who it helps_
- [ ] _Item_
- [ ] _Item_

## Recently shipped

_Owner to fill in, or remove this section._
