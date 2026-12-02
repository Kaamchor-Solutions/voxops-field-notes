---
title: "Late-bound Telegram task-audio recall through the durable outbox"
date: 2026-07-26
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: high
last_updated: 2026-10-18
applies_when:
  - "Adding a private Telegram action that exposes employee-owned task data or retained audio"
  - "Delivering queued content whose ownership, recipient identity, or retention state can change before dispatch"
  - "Adding an outbox message kind that reads large private objects before sending them"
tags:
  - telegram
  - task-recall
  - message-outbox
  - authorization
  - audio-retention
  - durable-queue
---

# Late-bound Telegram task-audio recall through the durable outbox

## Context

Employees use Telegram as their only VoxOps interface, but finding the voice note behind an older
task by scrolling through chat history does not scale. PR #25 adds a private `/tasks` flow that
lists all currently owned open work plus the employee's ten most recently completed tasks, then
lets the employee replay retained original audio.

This is intentionally not a task-detail or transcript API. The list query selects the task ID,
status, English label, reference time, and voice-note retention fields
(`worker/voice-notes/command-repository.ts:532-557`). The rendered Telegram page contains compact
labels and replay buttons, not transcripts or timelines
(`worker/voice-notes/message-outbox-dispatcher.ts:294-328`). Expanding that boundary would require a
separate authorization and retention decision.

The difficult part is not the list itself. Telegram updates can be duplicated, queued requests can
outlive the ownership state that authorized them, and retained metadata can disagree with private
Blob storage. Task recall therefore follows the durable outbox and resolves sensitive state as late
as possible.

## Guidance

### Authorize twice and persist identifiers, not sensitive renderings

At ingress, accept `/tasks` only when the update is a private chat whose chat ID matches the sender,
then resolve an active Employee from the Telegram identity
(`worker/voice-notes/webhook.ts:141-151`). Apply the same private-chat and active-directory checks
to page and audio callbacks (`worker/voice-notes/webhook.ts:189-219`). The employee upcoming
digest's Play buttons send the same `tsk:a:<instruction-id>` callback, with a `:<N>` digest-number suffix, from the employee's DM, so they
pass the same checks. The one callback that is not private is the all-teams digest's
`dga:<instruction-id>:<N>`, described under **When to Apply**.

Do not send the list or fetch Blob bytes in the webhook. Enqueue `task_list` and `task_audio`
Outbox Messages with request-derived Message Keys
(`worker/voice-notes/command-repository.ts:411-479`). The outbox rows carry only Employee and
Instruction identifiers plus a bounded page value where needed (a group digest replay row carries
no Employee: only the Instruction and a sealed command chat). This keeps webhook acknowledgement
fast and makes duplicate Telegram updates idempotent.

At dispatch, resolve the current Employee, active Team, session, task ownership, eligible status,
and current Telegram recipient again. The list path returns no page for an inactive recipient
(`worker/voice-notes/command-repository.ts:488-565`); the audio path returns `unauthorized` when
current ownership or eligibility no longer matches
(`worker/voice-notes/command-repository.ts:575-609`). The dispatcher cancels that claim without
sending (`worker/voice-notes/message-outbox-dispatcher.ts:168-177`).

This second check is load-bearing. Authorization at callback time proves only that the tap was
valid then; it does not authorize disclosure after reassignment, deactivation, or a session change.

### Bound both the history and the callback surface

Use the canonical open-status set, then append only the ten newest completed tasks
(`worker/voice-notes/command-repository.ts:497-515`). Compose eight-item pages open-first and clamp
a stale requested page to the current last page
(`worker/voice-notes/command-repository.ts:520-565`). The dispatcher tells the employee when that
clamp happened (`worker/voice-notes/message-outbox-dispatcher.ts:308-316`).

Keep Telegram callback data compact and syntactically bounded. Task callbacks use
`tsk:p:<page>` and `tsk:a:<instruction-id>` forms
(`worker/voice-notes/webhook.ts:189-193`), and the renderer drops buttons that exceed Telegram's
64-byte callback budget (`worker/voice-notes/message-outbox-dispatcher.ts:291-310`).

### Treat audio availability as a lifecycle state

The list reports audio as retained only when the task has a linked Voice Note with an active purge
state, object key, and unexpired retention timestamp. No linked note becomes `not_linked`; every
other linked case becomes `purged` (`worker/voice-notes/command-repository.ts:2330-2343`). Both
unavailable cases remain visible as `NO AUDIO` rather than disappearing from task history
(`worker/voice-notes/message-outbox-dispatcher.ts:320-328`).

On selection, read the original bytes from private storage and upload them through Telegram's
`sendVoice` endpoint (`worker/voice-notes/message-outbox-dispatcher.ts:180-201`;
`worker/voice-notes/telegram.ts:97-118`). Never mint a public Blob URL for convenience. That rule is
scoped to private media bytes, not to every public URL: a signed, content-minimized link to task
metadata is a separate disclosure decision
(`docs/solutions/architecture-patterns/signature-as-ownership-check.md`).

Metadata can still say retained after the object has disappeared. A confirmed missing Blob enters
the existing purge transition, clears retained voice-note data, and returns the same generic
unavailable message (`worker/voice-notes/message-outbox-dispatcher.ts:190-213`;
`worker/voice-notes/postgres-repository.ts:372-412`). This reconciles storage with the canonical
lifecycle; it does not create a new retention window.

### Make media work fit inside the outbox lease

Audio delivery buffers bytes for multipart upload, so process `task_audio` rows serially while
ordinary text rows may run concurrently
(`worker/voice-notes/message-outbox-dispatcher.ts:81-93`). Claim at most one audio row in each
lease batch (`worker/voice-notes/command-repository.ts:1704-1725`). Together these bounds prevent a
large batch from holding many complete audio objects in memory or allowing later audio claims to
expire while waiting behind earlier uploads.

The storage read also needs a deadline shorter than the claim lease. Task audio uses a 15-second
`AbortSignal` (`worker/voice-notes/message-outbox-dispatcher.ts:8` and
`worker/voice-notes/message-outbox-dispatcher.ts:180-188`), and the Azure adapter
forwards it to `BlobClient.download` (`worker/voice-notes/storage.ts:45-55`). A timeout releases the
claim through the normal retry path instead of leaving a worker stalled beyond its lease.

## Why This Matters

This pattern gives a Telegram-only employee useful historical context without widening data
exposure:

- the employee sees current open work and a bounded completed history rather than searching old
  chat messages;
- unavailable audio remains honest and actionable instead of producing a dead button or silently
  disappearing;
- queued work cannot become delayed disclosure after directory or ownership changes;
- private media never needs a public URL;
- storage latency and media size cannot monopolize an entire outbox batch.

The durable queue also preserves the system's established retry and parking behavior. A worker
crash may still produce the outbox's documented at-least-once delivery semantics, but it does not
lose the employee's request merely because Blob Storage or Telegram was temporarily unavailable.

## When to Apply

Apply this pattern when a chat user needs to retrieve a previously ingested private artifact that:

- belongs to one currently active principal;
- appears in a bounded historical list;
- can expire independently in private object storage;
- is delivered by a background worker; and
- must be re-authorized immediately before disclosure.

Do not reuse it unchanged for group-chat browsing, transcript search, audit timelines, or permanent
media archives. Those surfaces have different visibility, minimization, and retention contracts.

A second delivery path now shares this machinery: a voice-originated assignment pushes a copy of
the original recording after its text DM, for employees who cannot comfortably read. It reuses the
`task_audio` kind, the one-row-per-lease-batch bound, the storage deadline, and the late-bound
authorization unchanged — everything in this document still applies. The one deliberate divergence
is the unavailable outcome, and it follows from who asked: a replay tap is a question that deserves
an answer, so it keeps `Audio is no longer available.`, while an unsolicited push whose audio has
expired cancels silently rather than sending the employee a message about something they never
requested. That asymmetry is the reason the push path carries an `origin` discriminator in its
payload instead of being told apart by its key shape.

A third path adapts it for the command group rather than reusing it unchanged. The all-teams
upcoming digest gives each task with playable audio a `dga:<instruction-id>:<N>` button.
`handleDigestAudioCallback` accepts the tap only in the configured command chat, from an
allowlisted CEO account or an active directory employee — the people who can already read that
digest. The `task_audio` row has `employee_id` NULL, `origin: "command_chat"`, and a sealed chat plus
the digest message's id. At dispatch, `resolveCommandChatTaskAudioDispatch` re-checks that the task
is still one the all-teams digest can show (open or Team-held) instead of re-checking one owner, the
chat is compared with the configured command chat again, and the voice is posted into the group as
a reply. Being a tap, it owes an answer: unavailable audio sends `Audio is no longer available.` to
the group. See `docs/solutions/architecture-patterns/split-oversize-digest-into-chained-outbox-rows.md`.

It also assumes the delivery channel carries a verified Telegram identity. A `url` inline button
carries none, so the same late-binding rule has to be expressed as a signature checked against live
state rather than as a re-read before send
(`docs/solutions/architecture-patterns/signature-as-ownership-check.md`).

## Examples

### List and replay flow

```text
Employee → /tasks
Webhook  → verify private chat and active Telegram identity
Webhook  → enqueue identifier-only task_list row
Worker   → re-read current identity and render open-first bounded history
Employee → tap tsk:a:<instruction-id>
Webhook  → enqueue identifier-only task_audio row
Worker   → re-check ownership and retention
Worker   → private Blob read → Telegram sendVoice
```

If the task was reassigned before dispatch, the worker cancels the audio claim. If the audio expired
or the Blob is confirmed missing, a `/tasks` replay — and only a replay — sends
`Audio is no longer available.` (`dispatchTaskAudio` in
`worker/voice-notes/message-outbox-dispatcher.ts`). An assignment-origin row cancels as
`assignment_audio_unavailable` without sending anything; see the push variant noted under
**When to Apply** and
`docs/solutions/architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md`.

### Keep lease tests isolated

The PostgreSQL integration suite shares one database across cases. A lease-batch assertion must
neutralize earlier pending outbox rows before seeding its own fixture; otherwise the global claim
query correctly returns unrelated eligible work. The task-audio batch test marks pre-existing
non-dispatched rows as dispatched, seeds two audio rows and one list row, then asserts that only one
audio row is claimed alongside the list row
(`tests/command-domain-schema.integration.test.ts:454-493`).

This is test isolation, not a production filter: `claimMessages` is deliberately global across
sessions.

## Related

- `docs/PROJECT_DOCUMENTATION.md` section 5.4 — authoritative product contract for employee task
  recall and audio replay.
- `docs/plans/2026-07-26-001-feat-telegram-task-audio-recall-plan.md` — originating requirements,
  product decisions, and implementation units.
- `docs/solutions/architecture-patterns/superseding-outbox-rows-on-reassignment.md` — related
  guidance for idempotent Message Keys and superseding durable rows when ownership changes.
- `docs/solutions/architecture-patterns/signature-as-ownership-check.md` — the stateless-URL sibling
  of this pattern: the second check is a re-read before signature verification instead of a re-read
  before send, for a link Telegram opens with no identity attached.
- `docs/solutions/architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md` —
  the push sibling. It reuses everything here and diverges only on the reply owed for unavailable
  audio; it also explains where a dependent outbox row should be created so its ordering is
  structural.
- `docs/solutions/architecture-patterns/split-oversize-digest-into-chained-outbox-rows.md` — the
  upcoming digest's Play buttons: `tsk:a:` in employee DMs, and the command-group `dga:` replay.
- `docs/solutions/architecture-patterns/people-teams-command-dashboard.md` — adjacent manager-facing
  task history and retained-audio presentation.
- PR #25 — implementation and verification of this pattern.
