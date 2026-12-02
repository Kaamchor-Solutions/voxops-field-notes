---
title: "A refresh with no visible change reads as a broken button"
date: 2026-11-07
category: ui-bugs
module: command-dashboard
problem_type: ui_bug
component: frontend_stimulus
severity: medium
symptoms:
  - "The live report's Refresh button seems to work only sometimes"
  - "Nothing on the page shows that a refresh is running"
  - "The report words change with no new reports, or stay the same after a new Team Update"
root_cause: logic_error
resolution_type: code_fix
related_components:
  - assistant
tags:
  - live-report
  - stale-while-revalidate
  - cache-key
  - collation-cap
  - user-feedback
---

# A refresh with no visible change reads as a broken button

## Problem

Users said the live report's Refresh worked only sometimes. The button worked every time. The
page gave no sign of what it did, and the rule behind it was not the one people expected.

## Symptoms and causes

- `useResource` keeps the last good data during a refetch, so a refresh looked like nothing. Teams
  are summarized one at a time, with up to 20 seconds each.
- It also keeps the last good data after a failed refetch, so a failure looked the same.
- The stamp showed the summary's minute in UTC, so it often did not move.
- The summary had a 30-second life. Past that, each Refresh made a new paid call on the same
  inputs, spent the shared collation budget, and could change the words with nothing new.
- Team Updates and new tasks are not inputs to this report, by design, so they never change it.

## Solution

- `LiveReportService` keeps a summary while its inputs are the same. A Refresh with nothing new
  makes no paid call.
- `useResource` adds `refreshing` and `refreshError` beside the kept data. The data still stays,
  so no drill unmounts.
- The buttons show "Refreshing…" and are disabled, because a second press would only abort the
  running read. The stamp gives "Up to date, checked at …", with the viewer's local time.
- The response carries `checkedAt`, because `generatedAt` now stays still while nothing is new.

## Traps

- **The time alone is not a valid key.** `latestActivityAt` does not move when an older photo
  report is removed or a Team goes inactive. The 30-second life hid this. The key must hold the
  inputs themselves.
- **A capped report must still expire.** With no expiry, "Report unavailable: daily collation cap
  reached." would stay after the cap lifts. `capped` sets a short retry, and it also stops the
  stamp from saying "Up to date".

## Prevention

- When data stays on screen during a background read, give the user a sign that the read ran.
- Before you remove a cache's expiry, list what the expiry was hiding. Check that the key changes
  for each of those cases.
