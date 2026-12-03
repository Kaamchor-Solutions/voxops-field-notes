# VoxOps status

Last updated: 3 December 2026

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

## Recently shipped

**December 2026**

- A "Continue chat" button, so a person can carry on a task conversation without hunting for the message.
- Follow-ups from the team group, not only from private chats.
- A clear close for a task shared by several people: everyone is told who closed it.
- AI Reports store every item in a list, and "+N more" opens the rest.
- On the per-vehicle report, the Done, Pending, and Total cards filter the vehicle's table.
- A follow-up button when a driver's ticket has been turned into a task and sent.
- Dashboard tabs you can click straight to.

**November 2026**

- A faster build and leaner runtime for the dashboard and worker, and lower media costs.
- Model calls can go through Azure OpenAI as well as the OpenAI API.
- Routing trusts a spoken name over a remembered guess, and operators can add name rules.
- Task rows show when work was assigned.
- "My work": a dashboard user linked to a person answers their own tasks from the web.
- Every dashboard change that messages someone names the operator who made it.
- Container images moved to GitHub's registry; model settings tuned for quality within budget.

## What comes next

Work is planned in short pull requests against what the people using it ask for. The notes in
this repository are written as each piece lands, so the newest notes are the best guide to
what is being worked on.
