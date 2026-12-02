---
title: "AI report bus work printed raw transcripts"
date: 2026-11-06
category: ui-bugs
module: ai-reports
problem_type: ui_bug
component: frontend
severity: medium
applies_when:
  - "A report prints source text because the model writes nothing for that level of detail"
  - "One provider call must gain new output and still fit a fixed deadline"
  - "A table cell becomes a grid on phones and holds more than one child"
tags:
  - ai-reports
  - buses
  - model-output
  - mobile-layout
---

# AI report bus work printed raw transcripts

## Problem

In AI Reports → Buses, the Pending and Done lists printed each task's whole text. Team leaders
read transcripts, not a snapshot. An earlier fix had removed the clipped lines, and that made the
lists show everything.

## Root cause

The model wrote one summary per bus and nothing per task, so the only text a list could print was
the source. No limit change could fix this. The report needed new model output per row.

## Fix

- The model writes a `description` and `parts` for each shown row. The whole message stays in a
  "Full message" fold.
- `selectBusWork` chooses what a bus shows, and `vehicleRowIds` sends those ids to the model. Both
  use one selection, so the model writes for exactly the rows a reader sees.
- `busModelRows` bounds the rows, and the bus summary got shorter. A row past the cap shows
  clipped text.
- Code decides status, date, owner, and counts. A part must share a word with its row's own text
  or notes, or it is dropped and counted.
- Row misses have their own count. `fallbackCount` counts entities, and adding rows to it would
  change what its log line means.

## Pitfalls

- **A cell as a grid.** On phones each `td` is a two-column grid with its label in `::before`. Each
  direct child of the `td` becomes a grid item, so "Full message" fell into the label column.
  Wrap a cell's content in one `div`.
- **Grid items need a bound.** A `tr` or `tbody` grid with no explicit column sizes to its content.
  Use `minmax(0,1fr)`.
- **Headless Chrome has a minimum width.** `--window-size=390` renders near 500px and crops the
  screenshot, so a correct layout reads as overflow. Set a wrapper width and measure.
- **pdfkit types.** `defaultStyle` takes no `font`, but a cell does. The table uses the document's
  current font, so set it before `document.table()`.
