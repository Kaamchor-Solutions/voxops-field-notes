---
title: "One entity's model slip rejected the whole AI report, so every generation failed"
date: 2026-10-25
last_updated: 2026-10-25
category: architecture-patterns
module: ai-reports
problem_type: logic_error
component: ai_pipeline
symptoms:
  - "AI Reports showed \"The AI report response could not be validated. Try again.\" on every Update Report"
  - "The Quick Snapshot Refresh button failed the same way, leaving a stale snapshot on screen"
  - "Each failed attempt still spent one unit of the Business Day collation cap"
  - "Production logs held no line saying which check rejected the reply"
root_cause: incorrect_assumption
resolution_type: code_fix
severity: high
tags:
  - ai-reports
  - structured-output
  - llm-validation
  - per-entity-fallback
  - provider-schema
  - observability
---

# One entity's model slip rejected the whole AI report, so every generation failed

## Problem

AI Report generation validated the model's reply as one unit. A single Team or Team Member whose
text or citations broke any rule threw `invalid_response`, and the whole snapshot was discarded.
With a real directory of Teams and people, at least one entity probably slipped on most runs. The
logs could not say which check fired. Either way, the feature failed outright for a real directory. Update Report and Quick Snapshot Refresh both failed, since
they run the same generation.

## Symptoms

- The page showed "The AI report response could not be validated. Try again." This is the UI
  string for failure code `invalid_response`, which the route returns as HTTP 422
  (`app/components/AiReportsView.tsx`, `app/api/reports/ai/route.ts`).
- The last good snapshot stayed on screen, so the page looked stale rather than broken.
- Every attempt still consumed a collation-cap unit before the provider call, so retrying spent the
  day's budget.
- When Log Analytics (`ContainerAppConsoleLogs_CL`) was queried on 2026-10-25, it held only
  auth-middleware redirects for the web app and no `invalid_response` detail. The service converted
  the generator's exception into a failure code without logging it, so production could not say
  which check had fired.

## What Didn't Work

- **Reading production logs for the cause.** There was nothing to read. The failure path went
  `generator throws → generationFailureCode → failAiReport` with no log line, so the specific slip
  in the production failures is still unknown. The fix therefore had to make the generator tolerant
  of every plausible slip rather than patch one diagnosed slip.
- **The earlier schema fix.** PR #45 dropped `uniqueItems` from the provider schema. That fixed a
  different all-or-nothing failure: OpenAI strict mode returned 400 before inference. Duplicate
  citations were still refused after parsing, with a throw, so the whole-report rejection stayed;
  only the stage where it happened changed.
- **The documented "reject, never truncate" policy.** The headline design
  ([optional-field-on-a-versioned-stored-document.md](optional-field-on-a-versioned-stored-document.md),
  Decision 5) chose to throw `invalid_response` for an over-length or multi-sentence headline rather
  than truncate it. That is sound for one field on its own. Applied to every summary and headline of
  every entity in one reply, it multiplies into near-certain failure.

## Solution

Judge model output **per entity**. Only reject the whole reply when the reply itself is unusable.

`worker/voice-notes/ai-report-generator.ts`:

- **Match by ID, not position.** Provider entries go into a map keyed by `id` (first occurrence
  wins). A reordered, duplicated, or unknown entry no longer throws, and a missing entity gets
  deterministic wording.
- **Keep the attribution guarantee per entity.** An entity's model text is published only when it
  cites at least one source and every cited source belongs to that entity:

  ```ts
  const attributable = cited.length > 0
    && cited.every((sourceId) => activity.sources.has(sourceId));
  const summary = attributable ? toAiReportSentence(generated?.summary, SUMMARY_MAX) : null;
  ```

  A foreign citation still means "this text may describe someone else's work". It now costs that
  entity its model text, not the whole report.
- **Normalize text instead of rejecting it.** `toAiReportSentence` (`worker/voice-notes/dashboard.ts`)
  collapses whitespace and keeps the first sentence. It finds that sentence with
  `firstSentenceBreak`, the same boundary rules `isSingleBoundedSentence` uses, so decimals and the
  abbreviation allowlist behave identically. An over-long result is cut at a word boundary when one
  falls past the midpoint (otherwise at the limit) and closed with "…". The helper returns `null` unless the result passes the stored-document guard, so anything it
  returns is guaranteed to survive `parseAiReportDisplayDocument` at finalize.
- **Fall back to counted wording.** An entity whose text is unusable gets a sentence built from its
  frozen-input counts: "Asha today: 3 tasks done and 10 pending (1 overdue)." The model cannot make
  this wording wrong.
- **Reject the reply only when the reply is unusable.** Missing output, a refusal,
  `status: "incomplete"`, unparseable JSON, or a document without `teams`/`employees` arrays still
  throws. So does a frozen input whose Employee names a Team the input does not hold: that is a
  broken manifest, not a model slip. It now throws `AiReportResponseError`, which carries a category `reason`.

`worker/voice-notes/ai-report-service.ts` logs every failed generation as one
`ai_report_generation_failed` line: the failure code, the provider error category, and for a refused
reply the `reason`. A report that completes with fallbacks logs `ai_report_entities_fell_back` with
a count. Neither line carries content or identifiers.

## Why This Works

The strict checks protected two real properties: a published summary must describe only its own
entity's work, and a stored summary must be one bounded sentence. Neither needs whole-report
rejection to hold.

- **Attribution** is a per-entity fact. Losing one entity's prose costs only that entity's text.
- **Shape** can be produced rather than demanded. `toAiReportSentence` is built on the stored
  guard's own boundary logic, so normalized output and the guard cannot disagree.

The incorrect assumption was that a model under strict structured output would satisfy every
content constraint for every entity on every call. Those constraints are sentence count, citation
ownership, ordering, and length if the provider does not enforce `maxLength`. Strict mode guarantees
the JSON shape. The schema cannot express the other rules at all. The failure probability grows with
the number of entities, which likely explains why the feature passed tests and small rehearsals and
then failed on a real directory.

## Prevention

- **Validate model output at the smallest unit that can fail on its own.** Ask what one bad element
  should cost. If the answer is "that element", the validator must not throw for the whole document.
  Reserve whole-reply rejection for a reply that cannot be interpreted at all.
- **Pair every per-element fallback with a count in the logs.** A tolerant validator otherwise hides
  quality drift. `ai_report_entities_fell_back` is that count. A rising count means the prompt or
  model needs attention, not that the code is broken.
- **Log the rejection reason at the service boundary, as a category.** A failure the logs cannot
  explain gets fixed by guessing, which is what happened here.
- **Tests pin the main tolerated slips** (`tests/ai-report-generator.test.ts`):
  - reordered, duplicate, and unknown entities, duplicate citations, and a citation by an entity
    that owns no source leave the document unchanged;
  - a foreign citation, a missing citation, or a missing entity produces counted wording and
    `fallbackCount: 1`;
  - a missing or empty headline keeps the model summary and gets a counted headline;
  - multi-sentence and over-long summaries, and an over-long headline, normalize to text that
    `isAiReportSummary` / `isAiReportHeadline` accept;
  - refusal, empty, malformed, incomplete, and array-less replies still reject.
- **The logging is pinned too** (`tests/ai-report-service.test.ts`, "logs why a generation failed as
  categories, never content" and "logs how many entities fell back…").
- **Storability rests on the helper's own final guard check.** `toAiReportSentence` returns `null`
  unless `isSingleBoundedSentence` accepts the result. The schema test "always yields text the
  stored-document guard accepts" (`tests/ai-report-schema.test.ts`) spot-checks adversarial inputs
  against `parseAiReportDisplayDocument`. Keep both whenever the stored guard or the normalizer
  changes.

## Related Issues

- [pinned-glossary-beside-recency-memory.md](pinned-glossary-beside-recency-memory.md): "a cap
  that truncates must say so". The closing ellipsis is what makes the word-boundary cut acceptable
  where silent truncation was not.
- [translation-correction-learning-loop.md](translation-correction-learning-loop.md): the same
  instinct on another paid OpenAI path. An enhancement must fail open rather than consume the paid
  attempt; here, one entity's slip must not discard the whole paid generation and its cap unit.
- [day-close-retried-forever-without-a-session-row.md](../workflow-issues/day-close-retried-forever-without-a-session-row.md):
  the earlier case of a bare failure code with no reason hiding the cause, which the
  `ai_report_generation_failed` reason category answers.
- [optional-field-on-a-versioned-stored-document.md](optional-field-on-a-versioned-stored-document.md)
  covers how the stored document gains optional fields. Its Decision 5 ("reject, never truncate")
  is superseded by this doc for model output. The Done/Pending `work` digest and day `totals` added
  in the same change follow its Decision 1 pattern: optional on read, schema version unchanged.
- The same change moved every report's activity window to the Business Day start instead of the
  previous snapshot's cutoff. It also delayed the PDF export's `URL.revokeObjectURL` because iOS
  Safari cancels a download whose blob URL is revoked synchronously after `click()`. Both are
  recorded where they live: `docs/AI_REPORTS_IMPLEMENTATION.md`, the `claimAiReport` comment in
  `worker/voice-notes/command-repository.ts`, the `AI_REPORT_FROZEN_INPUT_VERSION` comment in
  `worker/voice-notes/dashboard.ts`, and the export comment in `app/components/AiReportsView.tsx`.
  The iOS delay is real behavior, but it did not fix the "PDF export failed" report it was aimed
  at. That was a server-side 500: the production build bundled PDFKit, and its font reads pointed
  at a nonexistent `/ROOT` path. See
  [turbopack-bundling-broke-pdfkit-font-reads.md](../workflow-issues/turbopack-bundling-broke-pdfkit-font-reads.md).
