---
title: "Live report bullets take their bus and person labels from the data, not the model"
date: 2026-11-07
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: reporting
severity: medium
applies_when:
  - "Changing what the live report or End-of-Day collation sends to the model"
  - "Showing a model summary that must name which vehicle or person each part is about"
related_components:
  - frontend_stimulus
  - persistence
tags:
  - live-report
  - eod
  - buses
  - collation
---

## Problem

The People live report showed one paragraph per Team. The model received only the reply texts,
with no person, task, or bus, so the paragraph could not say which update was about which
vehicle or who sent it. Operators could not match a sentence to a task.

## What changed

- `loadReportInputs` (`command-repository.ts`) returns `items` instead of `replies`. Each item
  carries `text` (null for a photo or file with no caption), `person` (the sender's directory
  name), `task` (the task's English), and `buses` (the registration numbers of the task's
  `linked` bus mentions, de-duplicated). `uncaptionedEvidence` is still counted.
- `report-summarizer.ts` sends the model numbered reports (`r1`, `r2`, …) with those fields and a
  strict JSON schema: `{ points: [{ sources, text }] }`. Proof with no words is grouped per
  person and task into `proof_without_notes`.
- `composeReportPoints` labels each point with the union of its cited reports' buses and people.
  The model never writes a label. A point that cites no known report is dropped, and a report no
  point cited gets a point of its own (its clipped text, or a proof sentence), so nothing said
  today goes missing.
- The live report returns `points` beside `summary`. `LiveReportSummary` in `app/page.tsx`
  renders them as a list, bus chips first, then the person, then the text, in People and in the
  Team detail. A Team with no points still shows its single summary line.
- End-of-Day stores `reportPointsText(points)`, one `• BUS · Person: text` line per point, so
  `report_snapshots.summaries_json` stays a string per Team.

## Why labels come from the data

It is the same rule AI Reports follow: anything a reader uses to place a statement (counts, bus
names, owners) comes from the input, and the model writes only prose that cites its sources. A
model asked to put the bus number in its sentence can attach a number to the wrong update, and
nothing could check it.

## Limits

A general report not tied to a task has no linked bus, so its point names only the person. The
prompt tells the model to keep any bus number written in the update's text. Team Updates are still
not collation inputs.
