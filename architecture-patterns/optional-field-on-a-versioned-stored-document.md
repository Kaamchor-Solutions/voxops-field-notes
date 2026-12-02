---
title: "Widening a versioned stored document without stranding its stored rows"
date: 2026-08-14
last_updated: 2026-10-25
category: architecture-patterns
module: ai-reports
problem_type: architecture_pattern
component: persistence
severity: medium
applies_when:
  - "Adding a field to a document that is persisted as JSON and re-validated on every read"
  - "Extending a strict provider response schema whose output is stored verbatim"
  - "Deciding whether new report content needs another paid provider call"
tags:
  - ai-reports
  - schema-versioning
  - json-validation
  - provider-schema
  - backward-compatibility
---

# Widening a versioned stored document without stranding its stored rows

## Context

AI Reports stores one immutable display document per snapshot in a single `jsonb` column
(`ai_report_snapshots.display_document_json`). Every read parses that column through
`parseAiReportDisplayDocument` (`worker/voice-notes/dashboard.ts`), and a parse failure is not a
soft degrade: `mapAiReportSnapshot` throws `DashboardConflictError`, so one unreadable row takes
`GET /api/reports/ai` down entirely.

The Quick Snapshot feature needed a second, much shorter line per Team and per Employee — a
one-line "who is doing what work" headline beside the existing paragraph-length summary. That is
new per-entity content on a document type whose validator was deliberately exact-key strict, and
whose version constant carries a comment warning that bumping it makes completed reports
unreadable rather than merely re-derivable.

## Decision 1: optional on read, required from the provider

The field is optional in the stored shape (`headline?: string`) and `AI_REPORT_SCHEMA_VERSION`
stays at 1. Snapshots written before the feature parse unchanged; they simply have no headline and
the UI falls back to the summary it already has.

The same field is **required** in the provider's strict `json_schema`. OpenAI structured outputs
require every declared property to appear in `required`, and there is no reason to accept a
model response missing a field the prompt asked for. Optionality is a storage-compatibility
concern, not a provider-contract concern; conflating the two would have meant either a version
bump or a provider schema that permits silent omission. (The schema still requires it. Since
2026-10-25, a reply that omits it costs only that entity its model headline; see Decision 5.)

## Decision 2: relax the key check by allowlist, not by removing it

`isObjectWithKeys` asserts `Object.keys(value).length === keys.length`. That exact-count check is
what keeps `providerPrompt`, `telegramUserId`, and any other smuggled field out of a stored
document, and two schema tests assert exactly that. Deleting it to make room for `headline` would
have traded a narrow feature for a broad hole.

The replacement is a sibling helper, `isObjectWithKeysAndOptional(value, required, optional)`:
every required key present, and every own key drawn from `required ∪ optional`. Arbitrary extra
keys stay rejected; one named optional key is admitted. The top-level document check keeps the
original exact form, since no new top-level key was added. A later change admitted one optional
top-level key, the day `totals`, and one more per-entity key, the Done/Pending `work` digest,
through the same helper, again without a version bump.

A present-but-invalid headline rejects the whole document rather than being dropped. "Absent" and
"present and wrong" are different facts, and only the first one is backward compatibility.

## Decision 3: re-serialization must not invent the key

`finalizeAiReport` re-parses the document and stores `JSON.stringify` of the *parsed* result. If
the parser had pushed `headline: undefined` onto headline-less entries, `JSON.stringify` would
drop it on write but the in-memory object would still answer `Object.hasOwn(entry, "headline")`
with `true` — a shape that disagrees with itself depending on which side of a round-trip you ask.
Entries are therefore built with a conditional spread, so a headline-less entry has no headline
key at all. A schema test asserts this directly rather than trusting the serializer.

## Decision 4: deterministic replacements must be constant strings

Entities with no owned source never get model text; they get deterministic wording. The existing
summary replacement interpolates the entity name (`${employee.name} has no reportable activity…`),
which is safe against a 500-character summary cap but not against a 140-character headline cap —
entity names are bounded at 200 characters, so a long name alone could overflow the field its own
replacement text is written into.

Headline replacements are therefore constants (`"No reportable activity in this snapshot."`). The
generic lesson: a deterministic fallback that interpolates unbounded-relative-to-the-cap input is
not deterministic, it is conditionally valid. The counted fallback added later for entities whose
model text is unusable follows the same rule: its headline names no entity ("Today: 3 tasks done
and 10 pending (1 overdue)."), and its summary interpolates the name only through the sentence
normalizer, falling back to name-free wording.

## Decision 5: reject, never truncate (superseded)

This decision originally threw `invalid_response` for an over-cap, multiline, or multi-sentence
headline, matching the summary policy of the time. Applied to every summary and headline of every
entity in one reply, that rejected the whole report on any single slip, and every generation failed
on a real directory. Model text is now normalized per entity, and an over-long sentence is cut at a
word with a visible "…". An entity whose text is still unusable gets deterministic counted wording.
Only an unusable reply fails the whole generation. See
[all-or-nothing-model-output-validation-failed-every-ai-report.md](all-or-nothing-model-output-validation-failed-every-ai-report.md).

What still holds: the stored guard is the one single-sentence definition (`isSingleBoundedSentence`,
parameterized by length). The normalizer finds sentence boundaries with the same rules, so the two
cannot drift apart.

## Decision 6: no second provider call for a second view of the same data

The quick snapshot is a different *presentation* of the state the report already collates, so it
rides the existing single bounded generation call rather than adding a path. The Quick Snapshot
refresh button reuses the existing `generate()` flow with its durable claim, frozen-input
validation, collation-cap consumption, and claim fencing — a second POST path would have
duplicated all four.

Deriving the one-liners locally from the stored summaries was the cheaper alternative and was
rejected: truncating a 500-character sentence does not yield a 140-character sentence, and the
model is the only component that knows which clause is the headline.

## Also worth knowing

- Rollback is asymmetric. Old snapshots are readable by the new build, but a headline-bearing
  snapshot is *not* readable by a pre-headline build, whose exact-key parser rejects the extra
  field and fails the whole route. This matches the repository's forward-only rollback stance, but
  it is a real constraint on rolling back after the first new snapshot lands, and is recorded in
  `docs/AI_REPORTS_IMPLEMENTATION.md`. The later `totals` and `work` fields carry the same
  constraint.
- `documentMatchesFrozenManifest` needed no change: it compares identity fields only
  (`id`, `name`, `teamId`, `active`, derived `teamName`) and never inspects summary text. Check it
  before assuming any new per-entity field requires a manifest change.
- The PDF section renders only when the snapshot actually carries headlines, so exporting an old
  snapshot produces byte-identical output to before. The later Today totals and Done/Pending lists
  follow the same rule. An export that silently gains a section the
  stored version never had would break the exact-version guarantee the export exists to provide.
- No migration was involved. The document is one `jsonb` column, so the deploy gate's
  migration watermark is untouched.

## See also

- `docs/AI_REPORTS_IMPLEMENTATION.md` — the shipped AI Reports behavior contract.
- `docs/solutions/architecture-patterns/pinned-glossary-beside-recency-memory.md` — the adjacent
  case of a cap whose truncation must be visible to the operator.
- `docs/solutions/architecture-patterns/all-or-nothing-model-output-validation-failed-every-ai-report.md`
  — why Decision 5 was superseded: per-entity fallback instead of whole-report rejection.
