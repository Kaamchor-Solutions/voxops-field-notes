---
title: "Settle a suggestion in a frozen report without changing the report"
date: 2026-11-06
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: database
severity: medium
applies_when:
  - "A stored, versioned document proposes something and people must act on each proposal"
  - "The result must be shared by all users and must reach the next generated document"
  - "A proposal can become a finished record without going through the delivery path"
related_components:
  - frontend_stimulus
  - persistence
tags:
  - ai-reports
  - suggested-tasks
  - snapshot
  - frozen-input
  - task-composer
---

# Settle a suggestion in a frozen report without changing the report

## Context

A Suggested task is text inside `display_document_json`. It has no row, and its id (`s1`) is unique
only inside one snapshot. "Task created" was in one browser's sessionStorage, so a second operator
saw the same buttons, and every Update Report could propose the same work again. Team leaders needed
Done and Delete to clear the list, so the result had to be shared and had to reach the next report.

## Guidance

**Keep the result beside the document.** `ai_report_suggestion_decisions` has one row per
`(snapshot_id, suggestion_id)`. The reads add `suggestionDecisions` next to `document`. The stored
JSON does not change, so the PDF stays version-pinned and `AI_REPORT_SCHEMA_VERSION` stays 1.

**Read the words from the snapshot, never from the request.** The title goes back into the paid
prompt, so a client names a suggestion and never supplies its text. An operator's edit in the
composer does not change the title, because the model must not repeat its own words.

**Use two layers against repeats, and be honest about the second.** `buildSuggestions` drops an exact
title in code. A reworded repeat depends on a prompt rule, which allows the repeat when a newer source
reports the problem again. The field is absent when nothing is settled, so the paid payload keeps its
earlier shape. The frozen input version went to 5, because a claim in flight never read the rows.

**Let the save settle the proposal in its own transaction.** `createInstruction` writes `created` as
it links a driver ticket, so a second save is 409 and makes no task. Done and Delete write through
the same two helpers.

**A finished record skips delivery, not the rules.** Done inserts a `completed` row with no owner and
no outbox row. `assignment_source = 'manual'` is what credits the Team, because a Team with a NULL
source reads as a routing proposal. It still takes `lockAiReportActivityWriter`, like every writer of
`completed_at`, so it cannot fall between two snapshots. It names no person, because the model picked
that person without seeing who did the work.

## Why this matters

A task with no owner, no bus, and no due time is on no list an operator can open, so a wrong Done has
no undo. That is why both buttons confirm inline. `sameLoadedState` compared only the report id, so
a reload after a decision was ignored until it also compared the results. Reload after a refusal too:
a 409 means another operator got there first, and the reload shows what they did.

## Related

- `docs/solutions/architecture-patterns/show-another-apps-queue-without-making-tasks.md`
