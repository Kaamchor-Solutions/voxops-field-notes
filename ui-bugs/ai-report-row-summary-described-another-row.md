---
title: "AI report row summary described another row"
date: 2026-11-06
category: ui-bugs
module: ai-reports
problem_type: ui_bug
component: backend
severity: high
applies_when:
  - "The model must write one item per id, and the text for each id is somewhere else in a large input"
  - "A report publishes model text with only a shape or length check"
tags:
  - ai-reports
  - buses
  - model-output
---

# AI report row summary described another row

## Problem

In AI Reports → Buses, a row's summary could be about different work from its "Full message". A
row about a leaking radiator pipe on one bus showed a summary about rust on another vehicle. The
message and the bus link were correct. Only the summary was wrong.

## Root cause

The code kept each summary with the correct id, so the page was not at fault. There were two
gaps:

- The input held only a list of row ids, after up to 200 KB of context. The model had to find each
  row's text itself, in bus order, while the context is in a different order. A small model does
  not do this reliably.
- `parts` had a check against the row's own words, but `description` had only a length check.

The dropped-part log was the clue: 25 parts in one report were named in no text or note of their
row. A row that names a part with "None named" in its parts column has lost that part to the check.

## Fix

- `vehicleRowSources` sends each row's own text and newest notes beside its id. It is derived at
  the call, so the frozen input does not change.
- `rowDescriptionFits` refuses a description when it holds a number from outside the row, shares
  no word with the task text, or shares under a third of its words with the text and notes. The
  linked bus's registration counts as known, because a message can spell its number in words.
- A refused row shows its own message and loses the model's parts. `mismatchedBusRowCount` counts
  it apart from `busRowFallbackCount`.

## Pitfalls

- **Notes alone must not pass.** A plain DM is saved on the newest open task, so a note can be
  about another job. At least one word must come from the task text.
- **A note must not vouch for a number.** A row can mix its own job with a note about another bus
  and still share words with its task. A note also links its bus to the task, so that bus's
  registration must not count either. A bus that only a note names is not the row's own bus. A
  correct number from a note then refuses the row too, which is safe.
- **Check the report's Generated time first.** A report that looks unchanged after a fix is
  usually the old report. Compare Generated with the deploy time, and read
  `ai_report_generated` in the web logs, before you look for a fault in the fix. The report seen
  after this fix was still the 06:02 UTC report, and 26 of its 45 model-written rows
  failed the check.
- **Model prose can hold a raw source id.** 5 of 35 bus summaries printed "(source: <id>)". The
  two shared text cleaners remove it, so every prose field gets the same rule.
- **The check is only for clear misses.** A summary of similar work with no bus number can pass.
- **A false refusal is safe, a false pass is not.** Tune it toward refusal.
- **A frozen snapshot keeps its wrong words.** The fix reaches only a report made after it.
