---
title: Bounded group-origin Telegram reporting through explicit intent and revisioned projections
date: 2026-08-18
last_updated: 2026-08-18
category: architecture-patterns
module: team-updates
problem_type: architecture_pattern
component: messaging
root_cause: missing_validation
resolution_type: code_fix
severity: high
applies_when:
  - "Adding authorized voice replies that caption group, private-DM, General Photo Report, or task Evidence submissions"
  - "Projecting multiple voice receipts onto one durable Photo Submission parent while completion order may differ from receipt order"
  - "Preserving human-authored Context and receipt-pinned Team attribution across voice completion, correction, purge, or retag"
  - "Adding bounded report-voice caps, terminal capped receipts, or cross-interface reads of one committed parent projection"
  - "Adding provenance columns or a migration whose backfill must be audited and released behind a write freeze"
related_components:
  - background_job
  - database
  - frontend
  - infrastructure
tags:
  - team-updates
  - telegram
  - photo-submissions
  - voice-reports
  - context-provenance
  - receipt-order
  - privacy-purge
  - migration-gate
---

# Safe, reversible Telegram voice captions across Photo Submission lanes

## Context

PR #61 widens the Telegram voice path so an authorized Employee can reply by voice to an owned
Photo Submission. The same reply shape has three different meanings: it can upgrade an eligible
bare group photo into a Team Update, add Context to a private General Photo Report, or annotate
task Evidence without changing its Instruction. The implementation is on open PR #61 as of
2026-08-18; the production schema watermark is recorded on that branch in
`infra/azure/production-schema.json:1-3`.

The friction was not transcription itself. Telegram message numbers are local to a chat, provider
checkpoints can complete out of receipt order, a displayed parent Context can be either human or
voice-owned, and a purged source must not leave stale derived text or Team attribution behind. A
cap also has to reject paid processing without falsely acknowledging audio that was never queued.
Finally, old Photo Submissions did not carry enough provenance to infer ownership safely from the
displayed text alone. The durable solution is to make admission, provenance, projection, purge,
correction, and release gating explicit boundaries rather than letting each consumer reinterpret
the same rows.

## Guidance

### 1. Admit the voice reply in two independent, cheap gates

The webhook gate must reject invalid chat and media before directory or parent lookup. The private
Employee chat predicate is exactly `chatType === "private" && chatId === userId`
(`worker/voice-notes/webhook.ts:463-465`); report voice is otherwise restricted to the configured
group (`worker/voice-notes/webhook.ts:166-171`). The webhook checks the directory result's Telegram
identity before calling the report-preparation path (`worker/voice-notes/webhook.ts:173-192`), and
the existing duration, byte-size, and declared-MIME limits are checked by
`voiceMediaCapReason` (`worker/voice-notes/webhook.ts:504-508`). This ordering means an oversized,
over-duration, or disallowed-MIME reply does not spend a lookup, receipt, reaction, outbox row, or
provider attempt.

The command boundary repeats the important predicates because the repository is also callable by
internal paths and tests. `prepareTeamReportVoice` verifies update/Employee identity, allows only
the configured group or private self-chat, and applies the media cap before resolving a parent
(`worker/voice-notes/command-repository.ts:395-416`). It resolves only a parent in the same session,
Employee, origin, and Telegram reference: classification message, acknowledgement message, or an
attachment message (`worker/voice-notes/command-repository.ts:417-461`). A bare private-DM voice has
no reply target, so it is never report voice (the webhook then treats it as an assignment, PR #70);
a bare group voice is the separate report-intent/member lane (`worker/voice-notes/command-repository.ts:464-530`).

Preparation is deliberately read-only. The receipt transaction revalidates the context rather than
trusting a forged internal caller, checks that the supplied report origin matches the Telegram
update, and rejects an Employee identity mismatch (`worker/voice-notes/postgres-repository.ts:40-69`,
`worker/voice-notes/postgres-repository.ts:106-121`). This is defense in depth, not duplicated
product policy: the first gate avoids work, while the second protects the durable mutation boundary.

Preserve classification precedence while adding a new lane. In a private chat, a reply to an open
task message is checked first and prevents the same message from becoming report voice
(`worker/voice-notes/command-repository.ts:417-429`). The group text path makes the same precedence
explicit: task reply first, then the employee's own report/photo lane, and no recency fallback for
an unknown group reply (`worker/voice-notes/webhook.ts:304-333`). The integration test pins this
with a member voice reply to an open task, which creates no Team Update
(`tests/team-update-voice.integration.test.ts:630-650`).

### 2. Store provenance instead of guessing it from text

`photo_submissions` now separates the value from who owns it. `context_authority` is nullable for
uninitialized Context, `human` for a caption or operator value (including an intentional clear),
and `voice` for a nonblank rebuilt voice projection. The same row stores the non-voice Team Update
base text, the receipt-pinned base Team, and an operator retag boundary
(`db/schema.ts:387-395`). Database checks reject a voice authority without nonblank Context and
require `report_text_base_original` to belong to a Team Update, while a
`base_department_id` may exist on any non-Team-Update only when it
equals the current `department_id` (`db/schema.ts:457-471`).

Every writer must set the authority at the point where it owns the value. A captioned Team Update
initializes human Context and its durable base (`worker/voice-notes/command-repository.ts:683-705`);
an album upgrade applies the same rule (`worker/voice-notes/command-repository.ts:763-785`); an
operator edit, including clear, writes `context_authority = 'human'`
(`worker/voice-notes/command-repository.ts:2129-2159`). Voice is never allowed to infer that a
matching string was human-authored.

### 3. Rebuild one canonical parent projection from ordered sources

Use a leaf projector shared by checkpoint, correction, and purge rather than three append/update
implementations. `projectPhotoSubmissionVoice` locks the Photo Submission, selects only active,
ready `team_report` Voice Notes, and orders them by `(received_at, id)`
(`worker/voice-notes/photo-submission-voice-projection.ts:24-71`). Its Context decision preserves
human authority; otherwise it folds the English translations and marks the result `voice`, or
returns to uninitialized when no voice source survives (`worker/voice-notes/photo-submission-voice-projection.ts:73-82`).

The projector is lane-aware. For a Team Update it starts from the durable non-voice base text and
base Team, appends original and English voice segments in receipt order, and evaluates each later
voice alias only after the operator reset boundary (`worker/voice-notes/photo-submission-voice-projection.ts:97-110`).
For a General Photo Report or task Evidence it updates only Context; it does not retag the
receipt-pinned Team or change the Instruction/classification (`worker/voice-notes/photo-submission-voice-projection.ts:84-95`).
Alias matching is normalized and chooses the longest matching leading name or hashtag before
falling back (`worker/voice-notes/photo-submission-voice-projection.ts:130-173`).

Checkpoint code calls this projector after a ready translation. Assignment voice still follows its
existing Instruction path, and `task_reply` voice (added in PR #74) is filed as an
`instruction_replies` row on the task it answers instead
(`worker/voice-notes/postgres-repository.ts:516-558`; see
`docs/solutions/architecture-patterns/adding-a-voice-note-purpose-means-splitting-every-assignment-default.md`). Reads use the
same receipt key: Team Update segments are selected with a window ordered by `(received_at, id)`
and exclude purged sources (`worker/voice-notes/command-repository.ts:5329-5365`). The Team Update
list reads the committed parent fields and those segments, while representing a terminal capped
source separately from pending, ready, or failed processing
(`worker/voice-notes/command-repository.ts:1883-1975`).

### 4. Make correction and purge source-first and convergent

Translation correction must identify one active, ready report Voice Note belonging to the requested
parent. It rewrites that source's English translation, invokes the shared projector, and records a
correction row; it does not create an outbox message, move a Team, or change delivery state
(`worker/voice-notes/command-repository.ts:2000-2022`,
`worker/voice-notes/command-repository.ts:2070-2109`). A correction therefore changes the canonical
projection and correction history without inventing a second delivery path.

Retagging writes the new base Team and `team_alias_reset_at`, which makes the operator decision a
boundary: aliases received before the retag cannot move the Team back, while later aliases can
(`worker/voice-notes/command-repository.ts:2112-2125`). The integration test covers both the old
corrected segment and a later alias (`tests/team-update-voice.integration.test.ts:290-350`).

Purge is two-phase and source-first. `beginPurgeCandidates` locks the source and marks it
`purging`, making it projection-ineligible before finalization
(`worker/voice-notes/postgres-repository.ts:754-770`). `markPurged` then locks that source, nulls
its transcript, translation, audio and provider identifiers, and only after the source is excluded
rebuilds the parent from the durable base and surviving siblings
(`worker/voice-notes/postgres-repository.ts:773-812`). A missing or removed parent is not recreated:
the projector returns without writing when the parent is absent or tombstoned
(`worker/voice-notes/photo-submission-voice-projection.ts:31-51`). Failed finalization remains
`purging` and retryable, which is tested alongside reverse-order sibling purges
(`tests/team-update-voice.integration.test.ts:487-513`).

### 5. Treat cap, receipt, and parent mutation as one serializable decision

The receipt transaction locks the session row before cap decisions, so concurrent report voices
cannot both spend the final paid slot (`worker/voice-notes/postgres-repository.ts:79-104`). It
checks duplicate hashes before ordinary quota rejection (`worker/voice-notes/postgres-repository.ts:123-151`),
then counts report voices for the business day (`worker/voice-notes/postgres-repository.ts:154-163`).
For a processable receipt it revalidates and locks the parent before upgrading or attaching it;
that branch is skipped when the report cap is exhausted (`worker/voice-notes/postgres-repository.ts:165-176`).

A capped voice still gets an auditable Voice Note row, but it is terminal `failed` with
`report_voice_capped`, increments accepted rather than pending work, and creates no download
outbox row (`worker/voice-notes/postgres-repository.ts:357-408`). The webhook reacts to a capped
report with the nudge reaction and schedules only processable receipts
(`worker/voice-notes/webhook.ts:214-249`). The integration test asserts the capped parent is byte-for-
byte unchanged, the capped row is terminal and retains the supplied parent reference for audit, no
outbox exists, retry is refused, and redelivery is idempotent
(`tests/team-update-voice.integration.test.ts:372-415`). A capped bare capture may have no parent
reference; it remains an auditable receipt without creating a new parent.

### 6. Roll out the additive provenance migration as a release protocol

Migration `0019_context_provenance.sql` adds the four nullable/base fields, runs an all-lane
provenance audit, and raises before backfill if any retained parent cannot be reconstructed without
guessing (`drizzle/postgres/0019_context_provenance.sql:1-94`). Only after the guard passes does it
backfill authority, base text, and base Team, then add the foreign key and checks
(`drizzle/postgres/0019_context_provenance.sql:96-168`). The populated migration test proves both
reconstructible states and transactional rollback on an ambiguous row
(`tests/schema-migration.integration.test.ts:457-614`).

The release sequence is: freeze Telegram photo/voice ingress and operator Context mutation, drain
in-flight caption work, run the migration from Linux, verify the provenance-aware schema, deploy
the compatible image, pass database preflight, and only then resume writes. The repository runbook
requires the explicit command below; it first validates PostgreSQL connectivity, then applies all
checked-in Drizzle migrations, updates the restricted runtime role and Key Vault `databaseUrl`,
verifies, records the watermark, and cleans up the temporary firewall rule
(`infra/azure/migrate.sh:6-20`, `infra/azure/migrate.sh:69-121`). The successful run records
`0019_context_provenance` in `infra/azure/production-schema.json:1-3`.

```bash
bash infra/azure/migrate.sh --apply
```

The preflight route deliberately executes the new Team Update, provenance, intent, and report-voice
queries even on an empty rehearsal session (`app/api/voice-notes/preflight/route.ts:33-101`). It
reports the PostgreSQL binding only after every query has run, with the exact surfaces listed in
the response (`app/api/voice-notes/preflight/route.ts:102-149`). Deployment gates on
`checks.bindings.postgres.ok == true` and `executed == true`, not on the broader `.ready` value,
and rolls back if those bindings fail (`infra/azure/deploy-image.sh:172-191`).

### 7. Keep every interface on the same committed contract

General Photo Reports read `photo_submissions.context` from non-Team-Update parents
(`worker/voice-notes/command-repository.ts:1818-1881`); task timelines map task-linked submissions
as Evidence (`worker/voice-notes/command-repository.ts:2499-2531`); and Team Updates read committed
report text, audio state, and receipt-ordered segments (`worker/voice-notes/command-repository.ts:1900-1975`).
The repository contract also keeps audio playability separate from copied text, so audio expiry does
not erase the caption while purge still controls source retention (`CLAUDE.md:334-344`). Cross-
interface tests cover the Team Update list, translation correction, purge, webhook, schema, and
preflight paths; do not add a new consumer that reconstructs Context from raw Voice Notes on its
own.

The implementation verification run passed the seven focused PR61 suites (144/144 tests), the
unit suite (975/975), typecheck, lint, production build, PostgreSQL integration (289/289), worker
integration (12/12), rendered-HTML tests, and the read benchmark (10/10). These are release-run
results, while the durable regression cases remain in the focused files listed in **Related**.

## Why This Matters

The parent is a projection, not a second source of truth. The Voice Note owns the durable transcript
and translation; the Photo Submission owns the current lane-specific projection; explicit human
authority and a durable non-voice base make rebuilds reversible. Receipt ordering means a slow
provider cannot reorder the report. Source-first purge means privacy cleanup removes exactly one
source and then recomputes what remains. The shared projector covers checkpoint, correction, and
purge; read selectors independently consume committed parent fields and retained segments under
the same receipt-order and purge rules, so each lifecycle operation cannot drift into a different
interpretation.

The admission boundaries are equally important. Chat-local Telegram IDs cannot select a parent
without an origin and Employee match, task Evidence cannot silently become a report, and media
caps cannot cause paid work before authorization. A capped row remains useful audit evidence without
pretending that it was processed. These invariants protect both correctness and bounded provider
spend.

The migration protocol protects the old data as well as the new code. A provenance value inferred
from ambiguous legacy text would be irreversible corruption, so 0019 stops instead. The release
watermark prevents code from deploying ahead of schema; the real query preflight catches a lying or
stale watermark, while unrelated Telegram/provider outages do not turn a valid database binding
into a rollback.

## When to Apply

Apply this pattern when:

- adding a voice, text, or media continuation that can update an existing Photo Submission;
- allowing one source to project into several interfaces with different authority or Team rules;
- changing receipt ordering, provider checkpoints, aliases, correction, purge, or retention;
- adding a cap where the rejected result still needs an auditable terminal record;
- widening a Telegram admission predicate or resolving a parent from chat-local identifiers; or
- adding schema columns used by a paid/background path or release-sensitive read.

Before changing a lane, identify the source row, canonical parent projection, authority owner,
classification precedence, origin scope, lock order, and read consumers. Add tests for reverse
completion order, equal timestamps, duplicate delivery, concurrent cap races, operator clear,
retag-after-alias, correction-after-purge, removed-parent completion, and missing-schema preflight.
For production, perform the write freeze and ambiguity audit before 0019, use the Linux Azure
migration script, commit the generated watermark, and resume ingress only after the provenance
binding preflight passes. Do not treat `/api/health` or `.ready` alone as proof of schema
compatibility (`CLAUDE.md:357-361`, `infra/azure/README.md:180-219`).

## Examples

### Owned DM General Photo Report

An Employee sends a photo in their private self-chat and replies to the photo or its DM
acknowledgement with voice. The webhook admits only the self-chat, the command repository resolves
the parent by origin/Employee/reference, and the receipt stores `purpose = 'team_report'` without
changing the General classification. When translation completes, the English translation becomes
voice-owned Context; no Instruction is created. This path is exercised by the private-self routing
tests (`tests/telegram-webhook.test.ts:549-578`) and the PostgreSQL voice pipeline
(`tests/team-update-voice.integration.test.ts:731-760`). A bare Employee voice in DM never becomes a
report: since PR #70 any active Employee's bare DM voice is an assignment.

### Task Evidence reply

If the Employee replies in DM to an open task message, the repository detects the task first and
does not resolve it as report voice (`worker/voice-notes/command-repository.ts:417-429`). Since
PR #74 that voice becomes a `task_reply` note filed as a reply on the task. A valid
voice reply to task Evidence may update Context through the voice projector, but the submission's
Instruction link, classification, and receipt-pinned Team remain unchanged because the non-Team
branch writes only Context (`worker/voice-notes/photo-submission-voice-projection.ts:84-95`).

### Group upgrade and alias boundary

A bare group photo is held as an eligible `automatic_general` candidate. The Employee's own voice
reply can upgrade that same parent to `team_update`; the processable receipt then projects English
Context and folds any Team alias in receipt order. If an operator retags the parent, the reset time
becomes the new boundary: an old alias cannot undo the retag, but a later received alias may move the
Team again (`tests/team-update-voice.integration.test.ts:290-350`).

### Out-of-order completion

Voice A is received before Voice B, but B finishes translation first. The projector selects ready
siblings by `(received_at, id)`, so the parent remains `A\nB` in both original and English fields;
replaying A's checkpoint is a no-op. The integration test covers this exact sequence and the stable
equal-timestamp tie-breaker (`tests/team-update-voice.integration.test.ts:186-248`), while the
shared read selector applies the same order (`worker/voice-notes/command-repository.ts:5329-5365`).

### Human authority through correction and purge

An operator edits or clears Context, which marks it human-owned. Later voice completion cannot
overwrite it, and purging a voice source rebuilds only the voice-owned fields from surviving sources.
For a Team Update, the durable base text and base Team remain the starting point; for General/Evidence,
the Team remains receipt-pinned. The schema authority check, operator mutation, and purge projector
implement this (`db/schema.ts:457-471`, `worker/voice-notes/command-repository.ts:2148-2159`,
`worker/voice-notes/postgres-repository.ts:773-807`).

### Capped voice

With the report-voice business-day cap exhausted, a valid caption voice is inserted as an auditable
terminal `report_voice_capped` Voice Note, receives the nudge reaction, schedules no provider work,
and leaves the parent unchanged. A duplicate delivery returns the same terminal receipt instead of
spending another slot (`worker/voice-notes/postgres-repository.ts:123-163`,
`worker/voice-notes/postgres-repository.ts:357-408`, `worker/voice-notes/webhook.ts:228-249`).
The concurrent-last-slot test proves exactly one processable receipt and one capped receipt
(`tests/team-update-voice.integration.test.ts:417-466`).

### Production migration run

For the PR61 release, intake was disabled, in-flight report voice was drained, and the worker was
quiesced before touching the schema. The first migration attempt timed out because the stored
migration IP was stale; it failed at the script's pre-Drizzle connectivity check, so no migration
write occurred (`infra/azure/migrate.sh:69-89`). Retrying with the current IP succeeded: the checked-
in migration applied, the restricted runtime role and Key Vault secret were updated, the temporary
firewall rule was removed, and the schema watermark was recorded (`infra/azure/migrate.sh:93-121`).
The worker was restored afterward. Database preflight reported
`checks.bindings.postgres.ok = true` and `executed = true`; overall readiness remained false only
because the rehearsal session had unrelated expired-but-unpurged demo notes, a lifecycle counter
reported by `getReadiness` (`worker/voice-notes/postgres-repository.ts:716-732`). The deployment gate
therefore used the PostgreSQL binding fields, as intended, rather than treating that unrelated
readiness warning as a schema failure (`infra/azure/deploy-image.sh:182-187`).


## Verification record

Implementation checks were green before the production rollout: the focused PR61 suites ran 144/144; unit tests ran 975/975; typecheck, lint, build, PostgreSQL integration (289/289), worker integration (12/12), benchmarks (10/10), rendered HTML (3/3), and `git diff --check` passed. The live PostgreSQL binding preflight was green; the full release-check/application-rollout rehearsal remained pending at documentation time, while broader readiness reported unrelated expired demo rows.

## Related

- `docs/plans/2026-08-18-001-feat-voice-caption-updates-plan.md` — requirements, authority decisions, migration protocol, and implementation units.
- `docs/solutions/architecture-patterns/local-reconciliation-instead-of-provider-biasing.md` — related source-derived rebuild and purge principle.
- `CONCEPTS.md:248-303` — Photo Submission, General Photo Report, Team Update, and Context vocabulary.
- `drizzle/postgres/0019_context_provenance.sql:1-168` — additive migration and ambiguity-safe backfill.
- `app/api/voice-notes/preflight/route.ts:33-149` — schema-dependent binding probe.
- Focused verification: `tests/telegram-webhook.test.ts`, `tests/team-update-voice.integration.test.ts`, `tests/team-update-reads.integration.test.ts`, `tests/team-update-translation-correction.integration.test.ts`, `tests/schema-migration.integration.test.ts`, `tests/voice-note-preflight-route.test.ts`, and `tests/voice-note-schema.test.ts`.
