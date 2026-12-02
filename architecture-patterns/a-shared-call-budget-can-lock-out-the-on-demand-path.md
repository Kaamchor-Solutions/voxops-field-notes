---
title: "A shared call budget can lock out the on-demand path"
date: 2026-11-04
category: architecture-patterns
module: ai-reports
problem_type: architecture_pattern
component: capacity
severity: medium
applies_when:
  - "Automatic and on-demand work spend one daily budget"
  - "A failure stores a lock that outlives the condition that caused it"
tags:
  - ai-reports
  - caps
  - collation
---

# A shared call budget can lock out the on-demand path

## Context

AI Reports, the live report, and End-of-Day share `maxCollationCallsPerBusinessDay`. The live
report spends one call per reporting Team after new activity, so it spends the pool with no
operator action. At the old default of 20, Update Report failed with "Daily AI report limit
reached".

## Decision 1: raise the default

The default is now 100, the parser maximum. The pool stays shared. If it runs out again, the next
step is a separate AI Report budget or a higher parser maximum.

## Decision 2: a stored failure must not outlive its cause

A `collation_cap_reached` attempt held the Update button until the Business Day ended, even with
room in the pool, so a raised cap would not have helped that day. `AiReportService.getState` now
compares `countCollationCalls` with the cap and clears the lock when there is room. If the count
fails, the lock stays. `generate()` still enforces the cap on the server.

## Also worth knowing

Production sets no override, so the code default applies. Changing the default needs a deploy.
