---
title: "A section that hides when empty reads as a missing feature"
date: 2026-11-04
category: architecture-patterns
module: ai-reports
problem_type: architecture_pattern
component: frontend
severity: medium
applies_when:
  - "A report section renders only when its list has items"
  - "A success path logs nothing, so a report's contents cannot be read from the logs"
  - "One paid model call must write one entry for each item of a list that can grow"
tags:
  - ai-reports
  - buses
  - empty-states
  - provider-deadline
  - observability
---

# A section that hides when empty reads as a missing feature

## Context

AI Reports shipped a Buses panel in PR #103. A day later the request was "we also need one per
vehicle": the CEO saw only Teams and People. The panel existed, but it rendered only when
`document.buses` had items, so a report that predated the feature and a report with no linked
bus both looked exactly like a product with no such feature.

The cause stayed unconfirmed. Fleet sync was healthy and no generation had failed, but a good
run logged nothing, so nothing outside the database could say what the last report held.

## Decision 1: render the section, and say why it is empty

`BusReport` always renders. It tells the three cases apart, and each has its own wording:

- `buses` absent: the snapshot predates bus history, and the fix is to update the report.
- `buses` empty: no bus is linked to work in the window, and the fix is in bus recognition.
- A search with no match: the data is fine, and the words are wrong.

Absent and empty are different facts here for the same reason as in
[optional-field-on-a-versioned-stored-document.md](optional-field-on-a-versioned-stored-document.md).

## Decision 2: log what a good run held

`ai_report_generated` records counts only: buses, tasks, Team Updates. Before it, a report with no
buses could not be told from no report at all. It stays free of content, like every other
AI report log line.

## Decision 3: rank at the source, not at the view

The display order must put urgent buses first, but `historyMatchesFrozenManifest` compares
`document.buses` with the frozen list in order. Sorting in the view or the generator would have
meant weakening that guard. `orderAiReportBuses` sorts `context.buses` before it is frozen, so
the guard stays exact, the model sees the same order, and the PDF needs no sort of its own.

## Decision 4: bound model output per item, not per report

The call has one deadline, and the fleet has 134 buses. Each bus adds a summary and a headline
to the output, so a limit on input does nothing here. The model writes for the first
`busModelSummaries` buses, and attention order decides which those are. The others get counted
wording, which is not a fallback: `fallbackCount` must keep meaning "the model failed", or the
`ai_report_entities_fell_back` log turns into noise on every report.

Keep this rule when a list grows: the deterministic lists and counts carry every item, and the
model's prose is the part that may stop.

## Decision 5: keep bus work under both caps

Tasks are capped twice, by `LIMIT` in SQL and by `fitAiReportContextToBudget`. Changing only one
looks correct until the other cuts the same rows. Bus-linked work now sorts ahead of other work
in the SQL order and is cut after it in the budget step. Open work still leads both.

## Also worth knowing

- `AI_REPORT_PROVIDER_TIMEOUT_MS` (150 s) must stay below `AI_REPORT_CLAIM_LEASE_MS` (200 s), and
  both must stay below the 240-second Azure Container Apps request limit, because a browser
  request owns the call. That limit is from Azure documentation and was not measured here.
- Counts on a bus are floors once `context.omitted` is above zero, so the bus section repeats the
  omitted note from the overview.
- `updateTotal` now counts General updates too. They are neither Done nor Pending, and a task
  closed as news was otherwise invisible on its bus.

## See also

- `docs/AI_REPORTS_IMPLEMENTATION.md`: the Per-vehicle report section.
- `docs/plans/2026-11-04-003-feat-ai-reports-per-vehicle-plan.md`
