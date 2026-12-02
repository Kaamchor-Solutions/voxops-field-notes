---
title: "AI report bus lines were cut at two limits on the server"
date: 2026-11-04
category: ui-bugs
module: ai-reports
problem_type: ui_bug
component: backend
severity: medium
applies_when:
  - "Text in a report looks clipped, but the CSS has no line clamp"
  - "A stored report shows text that was cut when the report was generated"
  - "A function gains a second parameter while it is passed directly to Array.map"
tags:
  - ai-reports
  - buses
  - truncation
  - stored-documents
---

# AI report bus lines were cut at two limits on the server

> Superseded in part. The bus report now shows a model-written work note in a table, and the
> whole text sits in a "Full message" fold. See
> `docs/plans/2026-11-06-001-feat-ai-reports-vehicle-table-plan.md`. The limits below still bound
> that fold.

## Problem

In AI Reports → Buses, each Pending and Done line stopped after about two lines with "…". The
line looked like a CSS clamp, but `app/globals.css` has none. The text was short when it reached
the browser.

## Root cause

The text was cut twice, and both cuts were on the server:

1. `clipReportText` cut the task to `taskText` (400 characters) when the frozen input was built.
2. `workItemText` cut it again to `AI_REPORT_WORK_LIMITS.textLength` (160 characters) when the
   report was generated.

A fix to only the second limit would have stopped at 400 characters.

## Fix

- `busTaskText` keeps a bus-linked task's whole text in the frozen context. A task with no bus
  stays at 400 characters.
- `busTextLength` bounds the bus Pending and Done lists, both in `busWorkItemText` and in the
  parsers. Team lists and "Working on now" stay at 160 characters.
- The UI and PDF needed no change. The whole text shows directly, with no "show more" click.

The limit is 3,999, not 4,000. `sanitizeReportText` slices silently to 4,000, so a limit of 4,000
would drop the end of a longer text with no "…". At 3,999, the clip still marks the cut.

## Effects

- The model reads the same longer text, so a paid call grows for bus tasks over 400 characters.
  The 200 KB context budget still holds; `fitAiReportContextToBudget` drops older non-bus history
  sooner and counts it in `omitted`.
- A stored report keeps its short text until the next generation. Raising a bound does not
  repair a stored document, but old documents still parse, so `AI_REPORT_SCHEMA_VERSION` and
  `AI_REPORT_FROZEN_INPUT_VERSION` did not change.

## Pitfall: a default parameter under `.map`

The first version gave `workItemText` a `max = ...` default. One caller was
`activity.done.slice(0, limit).map(workItemText)`, so `map` passed the array index as `max`.
The type check accepted it, and the lists came out as "…" and "F…". An existing generator test
caught it. Keep the one-argument function and add a second named function for the other limit.
