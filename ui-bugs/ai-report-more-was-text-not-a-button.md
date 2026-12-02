---
title: "AI report \"+N more\" was text, and the snapshot held nothing behind it"
date: 2026-12-02
category: ui-bugs
module: ai-reports
problem_type: ui_bug
component: frontend
severity: medium
applies_when:
  - "A report list ends in \"+N more\" and tapping it does nothing"
  - "A stored snapshot caps a list for display rather than for size"
  - "Raising a stored list bound would also raise how much a paid model call writes"
tags:
  - ai-reports
  - stored-documents
  - lists
  - buses
---

# AI report "+N more" was text, and the snapshot held nothing behind it

## Problem

On AI Reports, a Team's Done and Pending lists, the Today tile lists, a person's "Working on
now", and each bus table stopped at a few items and ended in "+59 more". The CEO needs to read
all the work, but "+N more" was an `<em>`, not a button. A button alone would not have helped:
the generator stored only the first 8 items of each list (5 for "Working on now", 8 per bus list),
and the parser refused a document with more. Only the totals carried the rest.

## Fix

- The bounds became storage bounds that keep everything: `AI_REPORT_WORK_LIMITS.items` 300,
  `nowItems` 300, `busOpenItems`/`busDoneItems` 300, `busUpdateItems` 200. The frozen context
  holds at most 300 tasks and 200 Team Updates and is capped at 200 KB serialized, so the stored
  document stays bounded.
- The page shows a preview (`LIST_PREVIEW` 8, 5 for "Working on now", `BUS_ROW_PREVIEW` 10 rows)
  and `MoreList`/`MoreToggle` turn "+N more" into a button that opens the rest, with "Show fewer"
  to close it.
- A snapshot made before this holds fewer items than its total. The page never promises those
  behind the button; it says "+N more not listed in this report. Update the report to list every
  item." The bus table's left-out phrase says the same.
- The PDF prints every stored item.

## The trap: a display bound was also a model bound

`vehicleRowIds` picked the rows the model writes notes for from `selectBusWork`'s shown lists,
in bus attention order, up to `busModelRows` (120). With 8 rows per list that spread the 120
across buses. Storing every row would have let the first few buses take all 120 and left the
rest with clipped text. `busModelItems` (8) keeps the model's share per list as it was; rows past
it show their own text and are not counted as a fallback.

## Prevention

When a list in a frozen document is capped, ask whether the cap is for size or for display. A
display cap belongs in the page, where the reader can open it. Before raising a stored bound,
check whether the same list also feeds a paid call.
