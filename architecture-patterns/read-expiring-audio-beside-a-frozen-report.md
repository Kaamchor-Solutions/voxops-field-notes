---
title: "Read expiring audio beside a frozen report"
date: 2026-11-07
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: database
severity: medium
applies_when:
  - "A stored, frozen document must offer something that can expire or be removed later"
  - "The document's model output cites sources, and a reader must reach those sources later"
related_components:
  - frontend_stimulus
  - persistence
tags:
  - ai-reports
  - suggested-tasks
  - snapshot
  - audio
  - retention
---

# Read expiring audio beside a frozen report

## Context

Suggested tasks showed no audio. The model cited `sourceIds`, and `buildSuggestions` checked them and then discarded them. So the stored report did not say which messages a suggestion came from, and an operator could not listen for a vehicle number that the text does not name.

## Guidance

Store the stable fact in the document. Read the changing fact live.

- **Stable:** which sources a suggestion cites. `sources` is an optional field in the frozen document, so `AI_REPORT_SCHEMA_VERSION` stays 1. Finalize checks it against the frozen input.
- **Changing:** what can be played now. `AiReportService.getState` reads this through `listAiSuggestionRecordings` and returns it beside the document as `suggestionRecordings`. It is never stored.

Follow these rules:

- Read outside the state transaction and fail open. A lookup error logs `ai_report_suggestion_recordings_failed` and costs only the players, not the report.
- Resolve a cited id to its parent first. A reply or evidence id is not a task id.
- Share the read. `listSourceRecordings` serves "Needs a bus" and Suggested tasks, so both use the full `getAudioRecord` predicate.
- Treat a deleted task or a removed Team Update as not playable. A new surface must not offer audio that an operator took away.
- Take one recording per source in turn, so that a task with many replies cannot push out a second source.
- Give each state its own words: playable, expired, typed source, older report, and lookup failed.
- Return the live list whenever the lookup ran, even empty. Its absence is what says the lookup failed.
- A report made before `sources` existed still printed the ids it cited in its prose. Read those ids live and look each one up (`resolveAiReportPrintedSources`) instead of rewriting the stored document.

## Why this matters

Audio expires: it lasts `retentionDays` (30 since November 2026, 7 before), and a later change to that window moves every stored note's expiry. A stored answer would go out of date and offer files that are gone.

`parseAiReportSuggestions` refuses unknown keys and rebuilds each field. A new field needs a change to the key check and a copy step, or the report does not open or the field is lost. The old parser also refuses the new key: after a rollback, a report made with `sources` does not open until a newer report exists.

## Related

- `docs/solutions/architecture-patterns/settle-a-frozen-report-suggestion-outside-the-snapshot.md`
- `docs/plans/2026-11-07-001-feat-suggested-tasks-audio-plan.md`
