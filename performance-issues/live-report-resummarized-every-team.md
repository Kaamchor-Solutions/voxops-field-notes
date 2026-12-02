---
title: "Live report re-summarized every Team when any one Team changed"
date: 2026-11-22
category: performance-issues
module: dashboard
problem_type: performance
component: live_report_service
symptoms:
  - "One new reply or photo report in one Team caused a new paid summary for every Team with reports"
  - "Each change spent one maxCollationCallsPerBusinessDay unit per Team, so the shared cap ran out early"
  - "Refresh took the sum of all Team summary calls, because they ran one after another"
root_cause: report_wide_cache_key
resolution_type: code_fix
severity: medium
related_components:
  - worker
  - frontend
tags:
  - live-report
  - collation-cap
  - paid-provider-calls
  - caching
---

# Live report re-summarized every Team when any one Team changed

## Problem

`LiveReportService` (`worker/voice-notes/dashboard.ts`) cached the whole report under one key:
business day, `latestActivityAt`, and the JSON of every Team's input. Any new activity changed
that key. The service then called the summarizer again for **every** Team with reports, one at a
time, and each call took one unit from the shared `maxCollationCallsPerBusinessDay` pool (the same
pool AI Reports and End-of-Day use).

With N Teams, one new reply cost N paid calls, N cap units, and N sequential provider round trips.

## Solution

Two cache levels:

1. **Report-wide cache (kept).** Same key as before. A Refresh with nothing new returns the cached
   report and makes no call.
2. **Per-Team cache (new).** `teamSummaries: Map<sessionId, Map<departmentId, TeamSummaryEntry>>`.
   The key is exactly what the summarizer reads for that Team:
   `${businessDay}:${departmentName}:${JSON.stringify(items)}`.

When the report-wide key changes, `collate`:

- reuses a Team's entry when its key is unchanged (no cap unit, no call);
- otherwise takes one cap unit and starts that Team's call at once, without waiting for it, so all
  the needed calls run in parallel;
- keeps no entry for a Team withheld at the cap, so the next collation tries it again (the
  report-wide entry still expires after `cappedRetryMs`, as before);
- removes an entry whose call failed, so a failure is never reused. The removal checks the live map,
  because a later collation may have carried the entry over;
- keeps only the Teams of the latest collation, so the map cannot grow.

The stored value is a promise. Two overlapping collations share one in-flight call for a Team.

## Rule to keep

Do not key a Team's summary on report-wide state such as `latestActivityAt`. If you do, every Team
is summarized again on any change. Key it only on that Team's summarizer input. If the summarizer
starts to read a new field, add that field to the Team key.

## Tests

`tests/instruction-api.test.ts`, `describe("live report cache")`:

- "spends one call when only one Team has new activity": 3 calls for 2 reads of 2 Teams, not 4.
- "runs the needed summaries in parallel and keeps Team order": both calls start before either ends.
- "does not keep a Team summary that failed": the next read calls again and succeeds.
- The context-edit test now changes the item text, as a real edit does. Before, it expected a paid
  call for identical input, which was the waste this fix removes.

The first two tests fail on the old code.

## Effect

One new item in one Team: 1 paid call and 1 cap unit, not N. When several Teams changed, Refresh
waits about as long as the slowest call, not the sum of all calls.
