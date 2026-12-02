# VoxOps field notes

Seventy-three engineering notes written while building VoxOps, a voice-first operations tool
that runs on Telegram. Each note records one problem we hit, what we tried, what fixed it, and
when the same lesson applies elsewhere.

## What VoxOps is

VoxOps lets a business owner run day-to-day operations by voice. The owner, or any employee in
the directory, sends a voice note to a Telegram bot in Assamese, Hindi, or English. VoxOps
transcribes it, translates it into English, works out who the instruction is for, and sends it
to that person as a task in Telegram, with the original recording attached for people who find
reading hard. When the speech does not name anyone clearly, the bot asks the speaker to pick a
person, and remembers the answer.

Employees answer from the same chat: Done, Done with notes, In progress, Not done, or a General
update for the rest of their team, by text, voice, photo, or file. Every answer is relayed back
to whoever asked for the work. A web dashboard shows the same work by person, by team, and on a
calendar, and produces an AI situational report each day with suggested follow-up tasks. A
person stays in charge throughout: the model proposes, and an operator can correct routing,
translations, and suggestions, with each correction feeding back into later runs.

## About these notes

- The VoxOps application source is private. When a note mentions a path such as
  `worker/voice-notes/command-repository.ts`, `app/page.tsx`, `infra/azure/...`, or
  `docs/plans/...`, that path is in the private app repository, not in this one. Paths under
  `docs/solutions/` refer to the notes in this repository (the same folders, at the top level).
- The notes are written as they were at the time. PR numbers, dates, and measurements are kept
  as recorded. Identifiers of real deployments, machines, and people have been removed or
  replaced with placeholders such as `<tailnet-ip>` or invented names.
- The stack is Node and TypeScript, Next.js, PostgreSQL with Drizzle, Azure Container Apps,
  Azure Blob Storage and Service Bus, the Telegram Bot API, a speech-to-text provider, and the
  OpenAI Responses API.
- What is built and what is in progress: see [STATUS.md](STATUS.md).

## Start here

Ten notes that are useful well beyond this project:

1. [Keep a failed outbox mark out of the send's error path](architecture-patterns/keep-a-failed-outbox-mark-out-of-the-send-error-path.md) — If marking a message sent fails after Telegram accepted it, retry the mark only; treating it as a failed send delivers the message twice.
2. [Enqueue the dependent row inside the transaction that marks its prerequisite dispatched](architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md) — A follow-on message (the recording after the text) is enqueued in the same transaction that marks the first one sent, so order is structural.
3. [Superseding durable outbox rows: cancel generation-scoped keys, delete reused ones](architecture-patterns/superseding-outbox-rows-on-reassignment.md) — On reassignment, queued messages for the previous owner are cancelled by generation-scoped keys, and reused keys are deleted.
4. [One entity's model slip rejected the whole AI report, so every generation failed](architecture-patterns/all-or-nothing-model-output-validation-failed-every-ai-report.md) — Validating a model's reply as one unit meant one bad entity discarded the whole report; validating per entity with fallbacks fixed it.
5. [The Not designated prompt seemed to stop because routing confidently assigned work that named no one](architecture-patterns/routing-confidence-could-not-stop-unnamed-assignments.md) — Model confidence did not stop routing from assigning work that named no one; a local check that the named words exist did.
6. [Closing a human-correction loop around an unsupervised AI step](architecture-patterns/translation-correction-learning-loop.md) — Operator corrections to machine translations are recorded and fed back as examples into later translation prompts.
7. [Widening a versioned stored document without stranding its stored rows](architecture-patterns/optional-field-on-a-versioned-stored-document.md) — New fields on a stored, versioned JSON document are added as optional so old snapshots still open without a version bump.
8. [Green test gates do not prove a feature is reachable in production](workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md) — Every test passed for a public route that production would never let through; deployment gates need their own check.
9. [Manual Azure deploys report success even when they change nothing](workflow-issues/manual-deploys-report-success-when-nothing-changed.md) — Manual deploy scripts printed success when nothing changed, so a green run does not prove the running state.
10. [Media capture needs an HTTPS dev origin, not a plain-HTTP tailnet IP](developer-experience/media-capture-needs-https-dev-origin.md) — `getUserMedia` exists only in a secure context, so a dev server on a private IP over plain HTTP silently hides the microphone.

## Index

### Architecture patterns (40)

How the system is shaped and why: outboxes, intents, routing, reports, and the Telegram loop.

- [A section that hides when empty reads as a missing feature](architecture-patterns/a-section-that-hides-when-empty-reads-as-a-missing-feature.md) — A report panel that rendered only when it had data looked like a missing feature, so it now always renders and says why it is empty.
- [A shared call budget can lock out the on-demand path](architecture-patterns/a-shared-call-budget-can-lock-out-the-on-demand-path.md) — Three report features shared one daily model-call budget, and the automatic one spent it before an operator could ask for the on-demand one.
- [A ticket task reads its sender from the ticket, not from a stamp on the task](architecture-patterns/a-ticket-task-reads-its-sender-from-the-ticket.md) — A task created from an external ticket learns who sent it from the ticket row, not from a stamp copied onto the task.
- [Adding a second terminal status means widening every negative `deleted` check](architecture-patterns/adding-a-terminal-status-means-widening-every-deleted-check.md) — Adding a second final task status meant finding every check that treated only `deleted` as final, or late taps would resurrect closed work.
- [Adding a voice-note purpose means splitting it out of every assignment default](architecture-patterns/adding-a-voice-note-purpose-means-splitting-every-assignment-default.md) — Each new voice-note purpose had to be split out of every code path that assumed a voice note was an assignment.
- [One entity's model slip rejected the whole AI report, so every generation failed](architecture-patterns/all-or-nothing-model-output-validation-failed-every-ai-report.md) — Validating a model's reply as one unit meant one bad entity discarded the whole report; validating per entity with fallbacks fixed it.
- [Let an operator answer for a task's owner without losing who spoke](architecture-patterns/answer-for-an-owner-in-both-names.md) — An operator can answer a task for its owner through the owner's own writers, with a separate record that names both people.
- [Answer Telegram tasks from the web through the taps' own writers](architecture-patterns/answer-telegram-tasks-from-the-web.md) — The Telegram task buttons were brought to the web dashboard by reusing the taps' writers, with a client request key for replay safety.
- [Bounded group-origin Telegram reporting through explicit intent and revisioned projections](architecture-patterns/bounded-group-origin-telegram-reporting.md) — Group photo and voice reports are classified by explicit intent and kept bounded, with revisioned projections instead of guesses.
- [Copy an exchange to an observer from the dispatch transaction, not its enqueue sites](architecture-patterns/copy-an-exchange-to-an-observer-from-the-dispatch-transaction.md) — Copying employee-to-employee messages to a Team leader is done once, where the message is marked sent, instead of at every enqueue site.
- [Dictated tasks keep their recording as a born-ready voice note, rewrapped to Ogg for Telegram](architecture-patterns/dictated-tasks-keep-their-recording-as-a-voice-note.md) — A task dictated in the browser keeps its recording as a ready voice note, rewrapped from WebM to Ogg so Telegram can play it.
- [Digest Play numbers ride the callback so replayed voices carry a caption](architecture-patterns/digest-play-number-rides-the-callback-into-the-voice-caption.md) — The position number of a digest's Play button travels in the callback data so the replayed voice can be captioned with it.
- [Enqueue the dependent row inside the transaction that marks its prerequisite dispatched](architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md) — A follow-on message (the recording after the text) is enqueued in the same transaction that marks the first one sent, so order is structural.
- [Dashboard roles take the higher of a deployment-config floor and a stored row, and fail closed with 503](architecture-patterns/fail-closed-role-with-a-config-floor.md) — Dashboard roles are the higher of a config allowlist and a stored row, and a failed lookup returns 503 rather than silently granting or denying.
- [A self-editable dashboard profile whose reads fail open must join the deploy preflight](architecture-patterns/fail-open-profile-reads-need-a-preflight-probe.md) — A profile read that fails open hides a missing table in production, so the deploy preflight must query it directly.
- [Fan a task event out to every member of its Team](architecture-patterns/fan-out-a-task-event-to-every-member-of-its-team.md) — A task event is sent to every other active member of the Team as one outbox row each, with the recipient re-checked at send time.
- [Keep a failed outbox mark out of the send's error path](architecture-patterns/keep-a-failed-outbox-mark-out-of-the-send-error-path.md) — If marking a message sent fails after Telegram accepted it, retry the mark only; treating it as a failed send delivers the message twice.
- [Late-bound Telegram task-audio recall through the durable outbox](architecture-patterns/late-bound-telegram-task-audio-recall.md) — A `/tasks` command lets employees replay the voice behind any open task, resolved at send time through the durable outbox.
- [Live report bullets take their bus and person labels from the data, not the model](architecture-patterns/live-report-points-take-labels-from-the-data.md) — Live report bullets take bus and person labels from the data and let the model write only the sentence.
- [Reconciling locally instead of paying a provider to bias](architecture-patterns/local-reconciliation-instead-of-provider-biasing.md) — Mis-heard glossary terms are found locally and passed as hints, instead of paying a speech-to-text provider to bias every transcription.
- [macOS-inspired semantic design system and mobile-first dashboard](architecture-patterns/macos-design-system-mobile-first.md) — The dashboard moved to semantic colour tokens and a mobile-first layout with three breakpoints.
- [One writer for the task-DM notes taps, with last-tap-wins intents and replay before status](architecture-patterns/one-writer-for-notes-taps-with-last-tap-wins.md) — The three notes buttons share one writer, and the employee's last tap decides what their next message means.
- [Widening a versioned stored document without stranding its stored rows](architecture-patterns/optional-field-on-a-versioned-stored-document.md) — New fields on a stored, versioned JSON document are added as optional so old snapshots still open without a version bump.
- [People and Teams command dashboard architecture](architecture-patterns/people-teams-command-dashboard.md) — The overall architecture of the People and Teams dashboard: drill-downs, shared task detail, and the views' boundaries.
- [Pairing a durable pinned set with a recency-bounded memory](architecture-patterns/pinned-glossary-beside-recency-memory.md) — A small pinned glossary sits beside a recency-bounded correction memory, because the terms people care about most are the ones that age out.
- [Read expiring audio beside a frozen report](architecture-patterns/read-expiring-audio-beside-a-frozen-report.md) — A frozen report stores which sources it cited and looks up their audio live, because audio expires while the report does not.
- [A relay must land where the sender reads it, and the sender must be able to answer back](architecture-patterns/relay-must-land-where-the-sender-reads-and-answer-back.md) — A reply relayed to the task's sender must land in the chat they read and carry a button to answer back.
- [Relaying an owner's task feedback back to whoever asked for the work](architecture-patterns/relay-owner-feedback-to-the-task-sender.md) — Every answer an owner gives on a task is relayed to whoever asked for the work, so the loop runs entirely in Telegram.
- [The Not designated prompt seemed to stop because routing confidently assigned work that named no one](architecture-patterns/routing-confidence-could-not-stop-unnamed-assignments.md) — Model confidence did not stop routing from assigning work that named no one; a local check that the named words exist did.
- [Asking the assigner when routing declines, and remembering the answer](architecture-patterns/routing-decline-designation-and-memory.md) — When routing cannot pick an owner, the bot asks the speaker with person buttons and remembers the answer for later routing.
- [Send a calendar file in the chat instead of a public link](architecture-patterns/send-a-calendar-file-in-the-chat-instead-of-a-public-link.md) — An "Add to calendar" button now sends an `.ics` file in the chat instead of opening a public link that kept hitting a login wall.
- [Settle a suggestion in a frozen report without changing the report](architecture-patterns/settle-a-frozen-report-suggestion-outside-the-snapshot.md) — What happened to a suggestion in a frozen report is stored in a side table, so the report document never changes.
- [Share one task between several people without changing who owns it](architecture-patterns/share-one-task-between-several-owners.md) — Several people share one task row: the lead stays the owner for most reads, and delivery is per person.
- [Show another app's work queue without turning it into tasks](architecture-patterns/show-another-apps-queue-without-making-tasks.md) — Another app's work queue is shown in its own table and becomes a task only when a person designates it.
- [Signature-as-ownership check: read live state before verifying a public link](architecture-patterns/signature-as-ownership-check.md) — A signed public link is verified against the task's current owner, so reassigning the task revokes links already sent.
- [Split an oversize Telegram message into chained outbox rows, one row per message](architecture-patterns/split-oversize-digest-into-chained-outbox-rows.md) — A digest longer than Telegram's 4096-character limit is split into chained outbox rows, one per message, sent in order.
- [Superseding durable outbox rows: cancel generation-scoped keys, delete reused ones](architecture-patterns/superseding-outbox-rows-on-reassignment.md) — On reassignment, queued messages for the previous owner are cancelled by generation-scoped keys, and reused keys are deleted.
- [Telegram report command menus need worker-owned synchronization and rollout verification](architecture-patterns/telegram-command-menu-registration-drift.md) — The bot's command menu is registered by the worker and verified during rollout, so it cannot drift from what the webhook handles.
- [Closing a human-correction loop around an unsupervised AI step](architecture-patterns/translation-correction-learning-loop.md) — Operator corrections to machine translations are recorded and fed back as examples into later translation prompts.
- [Undated voice tasks get their own digest scan](architecture-patterns/undated-voice-tasks-get-their-own-digest-scan.md) — Voice tasks with no due date get their own digest query, so they cannot crowd scheduled work out of a bounded scan.

### Developer experience (3)

Local development and tooling.

- [Building the graphify knowledge graph for this repo](developer-experience/building-the-graphify-knowledge-graph.md) — Notes from building a code knowledge graph of the repo, and the repo-specific facts it surfaced.
- [Media capture needs an HTTPS dev origin, not a plain-HTTP tailnet IP](developer-experience/media-capture-needs-https-dev-origin.md) — `getUserMedia` exists only in a secure context, so a dev server on a private IP over plain HTTP silently hides the microphone.
- [Splitting command-repository.ts and page.tsx without changing any moved code](developer-experience/splitting-large-files-without-reprinting-code.md) — Two very large files were split into modules with the TypeScript "Move to file" refactor, so no moved code was retyped.

### Performance issues (3)

Where time and database connections went, and what fixed it.

- [Full-stack build speed, runtime performance, and codebase efficiency optimizations](performance-issues/2026-11-30-full-stack-build-runtime-efficiency.md) — A batch of build, query, pooling, and worker optimisations, with before and after measurements.
- [Eliminate dashboard fetch storms, sequential Postgres reads, worker idle polling, and redundant Blob HEAD requests](performance-issues/dashboard-postgres-worker-media-efficiency.md) — Removing dashboard fetch storms, sequential database reads, idle worker polling, and redundant blob HEAD requests.
- [Live report re-summarized every Team when any one Team changed](performance-issues/live-report-resummarized-every-team.md) — The live report cached on report-wide state, so one Team's activity re-summarised every Team; caching per Team fixed it.

### Test failures (3)

Tests that failed for reasons outside the code under test.

- [A readiness probe on the shared pool stalled parallel queries in integration tests](test-failures/postgres-pool-backoff-stalled-parallel-test-queries.md) — A readiness probe sharing the connection pool stalled parallel queries in integration tests after reads were parallelised.
- [PostgreSQL test containers leaked anonymous Docker volumes](test-failures/postgres-test-containers-leaked-anonymous-volumes.md) — PostgreSQL test containers left anonymous Docker volumes behind until the disk filled.
- [Which bash you spawn on Windows decides which tools the script finds](test-failures/which-bash-you-spawn-decides-which-tools-the-script-finds.md) — On Windows, which `bash.exe` a test spawns decides which `sed`, `grep`, and `env` its scripts find.

### UI bugs (10)

Dashboard and Telegram behaviour that confused real users.

- [A refresh with no visible change reads as a broken button](ui-bugs/a-refresh-with-no-visible-change-reads-as-a-broken-button.md) — A Refresh button that changed nothing visible was reported as broken; it now shows that it is refreshing and when the data was last checked.
- [AI report bus lines were cut at two limits on the server](ui-bugs/ai-report-bus-lines-were-cut-at-two-limits-on-the-server.md) — Report lines that looked clamped by CSS were actually cut at two separate server-side text limits.
- [AI report bus work printed raw transcripts](ui-bugs/ai-report-bus-work-printed-raw-transcripts.md) — Removing a text clip made the report print whole transcripts, so rows now show a short model-written work note with the full text in a fold.
- [AI report "+N more" was text, and the snapshot held nothing behind it](ui-bugs/ai-report-more-was-text-not-a-button.md) — "+N more" was plain text and the snapshot did not even store the hidden items; both had to change.
- [AI report row summary described another row](ui-bugs/ai-report-row-summary-described-another-row.md) — A row's model-written summary described a different row, so each summary is now checked against its own row's text.
- [A day-close reminder that names no task reads as being about the message above it](ui-bugs/day-close-reminder-read-as-about-the-message-above-it.md) — An unthreaded reminder that named no task was read as being about whatever message sat above it in the chat.
- [A page-level mutation error is invisible while a modal dialog is open](ui-bugs/mutation-error-hidden-behind-modal-dialog.md) — An error shown in the page flow was hidden behind an open modal dialog, so the dialog now repeats the error inside itself.
- [A mounted-flag ref that is never re-armed is permanently false under Strict Mode](ui-bugs/strict-mode-leaves-mounted-ref-permanently-false.md) — A mounted-flag ref cleared in effect cleanup stays false forever under React Strict Mode unless the effect re-arms it.
- [A Telegram Done left the dashboard's task list reading pending](ui-bugs/telegram-done-left-the-dashboard-task-list-pending.md) — A task closed in Telegram stayed pending on the dashboard because nothing refreshed the list; a visible-page poll fixed it.
- [Unstyled schedule controls read as plain text, and a bare "Close" read as closing the panel](ui-bugs/unstyled-schedule-controls-read-as-plain-text.md) — Unstyled schedule controls looked like plain text, and a bare "Close" button was read as closing the panel.

### Workflow issues (14)

Deployment, migration, and operations lessons.

- [A Container App revision gate must accept RunningAtMaxScale, not only Running](workflow-issues/container-app-revision-gate-rejects-running-at-max-scale.md) — A rollout gate that waited only for `Running` failed on a healthy revision reporting `RunningAtMaxScale`.
- [The day-close loop retried forever because production had no session row](workflow-issues/day-close-retried-forever-without-a-session-row.md) — The end-of-day job retried forever in production because a required session row did not exist after a revival.
- [Green test gates do not prove a feature is reachable in production](workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md) — Every test passed for a public route that production would never let through; deployment gates need their own check.
- [Dashboard invitations need a Graph grant on the web app's managed identity, and the token can lag the grant](workflow-issues/guest-invites-need-a-graph-grant-on-the-web-identity.md) — Sending Microsoft guest invitations needs a Graph permission on the web app's managed identity, and the token can lag the grant.
- [A manual app deploy reads a local env file that drifts from the live stack](workflow-issues/manual-app-deploy-reads-a-local-env-file-that-drifts.md) — A manual deploy read a local env file that had drifted from the live stack's region, address, and image.
- [Manual Azure deploys report success even when they change nothing](workflow-issues/manual-deploys-report-success-when-nothing-changed.md) — Manual deploy scripts printed success when nothing changed, so a green run does not prove the running state.
- [minReplicas 0 does not stop a Container App that has no ingress and no scale rules](workflow-issues/min-replicas-zero-does-not-stop-a-container-app-without-scale-rules.md) — Setting min replicas to zero does not stop a Container App that has no ingress and no scale rule; the stop command does.
- [A psql TLS failure on Windows leaves a partially applied migration](workflow-issues/psql-tls-failure-on-windows-leaves-a-partial-migration.md) — A psql TLS failure on Windows landed after the schema migration had applied, leaving a partial migration.
- [A reset script written against an older schema fails on the tables that arrived later](workflow-issues/reset-script-drifted-from-the-schema-it-empties.md) — A data reset script written against an older schema failed on tables that later migrations added.
- [A revived demo ran always-on at full size, and CI does not apply container size changes](workflow-issues/revived-demo-ran-at-production-size-and-ci-does-not-resize.md) — A revived demo ran always-on at full size because CI updates only the image, never the container size.
- [Silent voice drops hid a paused intake and a directory ID miss](workflow-issues/silent-voice-drops-hid-a-paused-intake-and-a-directory-miss.md) — Voice notes were dropped without a trace by a paused intake switch and a directory ID mismatch.
- [Test containers leave Docker volumes behind until the disk fills](workflow-issues/test-containers-leave-docker-volumes-until-the-disk-fills.md) — `docker rm` without `--volumes` left a volume per test database until the disk filled.
- [Turbopack bundled PDFKit into a /ROOT font path, so every PDF export failed in production](workflow-issues/turbopack-bundling-broke-pdfkit-font-reads.md) — Bundling PDFKit rewrote its font paths to `/ROOT/...`, so every PDF export failed in production until it was left unbundled.
- [Two open branches can claim one Drizzle migration number, and a rename can lose a migration](workflow-issues/two-branches-one-drizzle-migration-number.md) — Two open branches can claim the same Drizzle migration number, and renaming one to resolve it can lose a migration.

## Licence

The notes are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
You may share and adapt them for any purpose, including commercially, as long as you give
credit (for example "VoxOps field notes, Kaamchor Solutions") and link to the licence. Code
snippets inside the notes are covered by the same licence.

## Who builds this

Built by [Kaamchor](https://bekaamchor.com/?utm_source=github&utm_medium=readme&utm_campaign=voxops-field-notes),
a small team that connects the tools a business already uses to AI, with a person keeping the
final say. If this looks like a problem you have,
[book a free 30-minute call](https://bekaamchor.com/contact?utm_source=github&utm_medium=readme&utm_campaign=voxops-field-notes)
or write to [hello@bekaamchor.com](mailto:hello@bekaamchor.com).
More: [demos](https://github.com/Kaamchor-Solutions/demos) ·
[all Kaamchor repos](https://github.com/Kaamchor-Solutions).
