---
title: "Answer Telegram tasks from the web through the taps' own writers"
date: 2026-11-03
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: frontend_stimulus
severity: high
applies_when:
  - "Adding a dashboard action that a Telegram button already performs"
  - "Letting a dashboard sign-in act as a directory employee"
  - "Writing an instruction_replies, instruction_attachments, or voice_notes row that did not come from Telegram"
  - "Accepting file or audio uploads from the browser"
  - "A count-then-insert budget is hit by parallel requests from one person"
  - "A route receives a body larger than 10 MB"
related_components:
  - persistence
  - messaging
  - background_job
tags:
  - dashboard
  - telegram
  - web-answers
  - idempotency
  - uploads
  - voice-notes
  - serializable
  - next-proxy
---

# Answer Telegram tasks from the web through the taps' own writers

## Context

Heavy users wanted the Telegram task buttons in the dashboard: Done, Done with notes, In progress,
Not done, General update, a reply, and the sender's Follow up. They also wanted to attach photos,
files, and voice. The Telegram versions are spread across many writers, each with its own relays,
copies, locks, and caps. A second implementation for the web would drift from them on the first
change. This note records how the web lane reuses them, and the traps found while building it.

## Guidance

### Identity is a link an admin sets, not an email on the employee

`dashboard_users.employee_id` says which directory person a sign-in acts as. It is set only by an
admin, on the access row, never on an admin's own row. One sign-in maps to one person.

Putting an email on `employees` was rejected. Operators edit employees, so an operator could type
their own email onto someone else's record and sign in as them.

`resolveDashboardEmployee` resolves only an active person in an active Team, read live on every
answer. A deactivated person's link stays on the row and simply stops resolving.

### Call the tap's writers; do not re-implement them

`respondFromDashboard` routes:

- Done to `completeInstruction`;
- General update to `fileGeneralUpdate`;
- Follow up to `loadFollowupTask` and `recordFollowup`.

Done with notes, In progress, Not done, and a reply run in one sibling of `startTaskNote`. It
takes the same locks in the same order (boundary, intents, instruction), applies the same status
rules and reopen, and calls the same `markInstructionCompleted` and `enqueueAssignerFeedback`.

Because the web goes through the same writers, every side effect matches Telegram without being
re-implemented: the sender relay, the CEO DM copy, the leader copy at dispatch, and the teammate
broadcast.

What the web lane drops is the arming. The note arrives with the tap, so no `reply_mode_prompt`
is queued and no intent is armed. A standing Telegram promise for the same task is spent, because
the note it promised has now arrived.

### Give each row type its own replay key from one client key

A phone on a flaky network retries. The client mints a `requestKey` per submit and keeps it until
the submit succeeds or its content changes. Each row is keyed from that one key:

| Row | Replay key |
|---|---|
| mark | `source_key = web:{employeeId}:{requestKey}` (partial unique index, 0035) |
| typed reply | `telegram_message_id = web:{requestKey}` (text, never cast, under the existing `(employee_id, telegram_message_id)` index) |
| follow-up | `source_key = web:{employeeId}:{requestKey}` |
| file album | `photo_submissions.media_group_id = web:{requestKey}` (the album partial unique index) |
| recording | `voice_notes.id`, minted at staging |

The `web:` prefix can never collide with a Telegram message id, which is always an integer.

### A web row still has to satisfy every Telegram-shaped constraint

`instruction_attachments.telegram_message_id` is NOT NULL. It is part of a full unique index, and
a dozen album-order reads cast it with `::numeric`, so a `web:` string would break all of them.
Web files draw `nextval('dashboard_attachment_message_seq') - 9e18` instead. The value is always
numeric, always negative (so it never equals a Telegram id), and increasing (so an album keeps
upload order). The file id columns get `dashboard:{id}`; only the download claim and the CEO
replay check read them, and both skip a row born `stored`.

`voice_notes` needed a marker rather than synthetic Telegram ids. `channel = 'dashboard'`:

- keys the reply in `createReplyForVoice` (`web:{noteId}`), whose guard otherwise filed nothing
  for a note with no message id;
- keeps the note out of the Telegram intake feed.

Before adding a column, check which readers of a NOT NULL Telegram column would break on a
synthetic value.

### Stage uploads, then name them in the answer

Each photo, file, or recording is uploaded on its own request. The route checks the bytes:

- the attachment allow-list, plus image magic bytes, which Telegram's re-encoding had made
  unnecessary before;
- WebM rewrapped to Ogg, so Telegram can play it.

It stores the bytes under an existing prefix (`evidence/` or `voice-demo/`) and returns a token.
The token is signed with the audit secret under its own domain tag, and binds the person, the
task, the kind, and an expiry.

The answer then names the tokens and writes the answer, its evidence, and the recording in one
transaction. Every budget is checked before the first write, so a refusal writes nothing. A
staged blob that nobody answers is linked to nothing and ages out under its prefix's lifecycle
rule.

A recording is born with its audio stored and a transcription outbox row at generation 0. The
claim derives the stage from `audio_object_key`, so the worker picks it up exactly as it would a
Telegram note after download. Paid provider work stays in the worker.

### Count parallel uploads at READ COMMITTED behind an advisory lock

A phone stages a whole album at once. The first version counted the hourly budget and inserted
an audit row inside `serializable()`. Under real parallel uploads, those transactions aborted
each other (`40001`) faster than the three-attempt retry recovered, and one of two simultaneous
uploads returned 500.

Staging now runs at READ COMMITTED with `pg_advisory_xact_lock` on the person. A serializable
snapshot is taken at the first statement, before the lock wait, so an advisory lock alone would
not have helped there. Under READ COMMITTED, each count is a fresh read taken after the previous
staging committed, so parallel uploads queue.

### `proxy.ts` silently truncates large bodies

With a `proxy.ts` matcher covering every path, Next buffers each request body and cuts it at
`proxyClientMaxBodySize` (10 MB by default) with only a log warning. That sat at the 10 MiB
attachment cap and below the 19 MiB dictation cap.

`next.config.ts` sets `experimental.proxyClientMaxBodySize: "21mb"`. Keep it above the highest
`VOICE_DEMO_MAX_AUDIO_BYTES` and `VOICE_DEMO_MAX_ATTACHMENT_BYTES` allow. The routes still enforce
the configured limits themselves.

### A structural selector can beat a component's display rule

`.task-detail-header { display: grid }` had never applied: the header is also a `.panel > header`,
whose flex display has one more element in its specificity. The title was squeezed beside the
chips on phones. If a component sits inside `.panel`, check its computed display, not its rule.

## Why This Matters

The Telegram lanes encode many decisions: lock order, caps, relays, copies, reopen rules, and the
activity boundary. A web feature that calls the same writers inherits all of them, along with
their fixes. One that re-implements them diverges silently.

The stage-then-answer shape keeps two promises: every request body holds one file, and the
answer is all or nothing. Answering in one request with several files would break both.

## Local verification notes

- A production build (`npm run test:rendered`) writes into the same `.next` directory as
  `next dev`. Afterwards, the dev server served the build's stale stylesheet under the same chunk
  name. Stop the dev server before building, and remove `.next` before restarting it.
- `getWebVoiceDemoDependencies` caches its repositories, so a dev server started before a new
  repository method existed answers with the old object until it restarts.
- For the upload route, run Azurite
  (`mcr.microsoft.com/azure-storage/azurite azurite-blob --skipApiVersionCheck`) and quote the
  connection string when sourcing an env file, because it contains `;`.
