---
title: "Splitting command-repository.ts and page.tsx without changing any moved code"
date: 2026-11-22
category: developer-experience
module: command-repository-and-dashboard
problem_type: maintainability
component: worker_command_repository_web_dashboard
symptoms:
  - "worker/voice-notes/command-repository.ts was 11,226 lines; app/page.tsx was 5,296 lines"
  - "Reviews and edits touched one very large file for unrelated domains"
root_cause: single_file_growth
resolution_type: refactor
severity: low
related_components:
  - worker
  - frontend
  - tests
tags:
  - refactor
  - typescript-language-service
  - import-cycles
---

# Splitting command-repository.ts and page.tsx without changing any moved code

## Result

| File | Before | After |
|---|---|---|
| `worker/voice-notes/command-repository.ts` | 11,226 lines | 7,812 lines: the `PostgresCommandRepository` class only |
| `app/page.tsx` | 5,296 lines | 564 lines: `Home`, navigation, profile card, Calendar panel |

New modules in `worker/voice-notes/command-store/`:

| Module | Contents |
|---|---|
| `shared.ts` | status sets (`TERMINAL_STATUSES`, ...), shared types and constants |
| `values.ts` | row value converters (`isoOrNull`, `jsonObject`, ...) |
| `audit.ts` | `ensureSession`, `insertAudit`, `insertInstructionEdit` |
| `ai-report-store.ts` | the session-scoped activity boundary, AI report projection and context, Suggested-task decisions |
| `choices.ts` | photo re-tag choices, the designation picker, routing corrections |
| `dashboard-answers.ts` | evidence and recordings from the web conversation |
| `intents.ts` | reply, photo, and report intents; leader copies of exchanges |
| `task-delivery.ts` | reminder slots and rows, `markInstructionCompleted`, digests, co-owners |
| `report-rows.ts` | submission, Team Update, General update, and glossary rows |
| `instruction-rows.ts` | instruction, series, calendar, digest, and outbox rows and checks |

New modules in `app/components/`: `dashboard-types.ts`, `task-format.ts`, `dashboard-data.ts`,
`dashboard-ui.tsx`, `DirectoryForms.tsx`, `TaskDetail.tsx`, `ReportFeeds.tsx`, `PeopleView.tsx`,
`TeamsView.tsx`, `ManageView.tsx`.

The class was not split. That needs mixins or delegation, which changes its structure and gives no
runtime benefit.

## Method

1. **Move with the compiler.** A script drives the TypeScript language service refactor
   "Move to file" (`getEditsForRefactor(..., "Move to file", ..., { targetFile })`) for a list of
   top-level names. The refactor moves the code, exports what the source still uses, and updates
   every importer, tests included.
2. **Move leaf groups first.** Shared types, constants, and pure helpers move before the code that
   uses them. Otherwise the refactor makes the new module import back from the old file, which is a
   cycle. After each move, check: `grep 'from "../command-repository"' command-store/*.ts` and
   `grep 'from "../page"' app/components/*` must return nothing.
3. **Put back the original text.** The refactor's printer reformats what it moves: it drops trailing
   commas and numeric separators (`230_000` became `230000`) and splits comments around new imports.
   So a second script parses the original file and each new file and replaces every moved
   declaration with its original text and its original leading comment, adding only `export`.
4. **Format only the new imports.** Rewrap generated imports and mark type-only names with `type`.
   Put back the original text of any import the move did not change, so unrelated lines show no
   diff.
5. **Verify.**
   - Parse both versions and compare each declaration with whitespace removed: 0 changed.
   - Compare comment lines and numeric literals across all files: none missing.
   - `tsc --noEmit --noUnusedLocals`: 0 errors.
   - Full gate: typecheck, lint, unit, build + rendered, Postgres integration, worker integration.

## Pitfalls met

- **Overlapping edits.** Two refactor edits at one position in one importer were applied in the
  wrong order and broke an import block. Apply edits by start position, descending, and for equal
  starts in reverse original order. The compiler catches the break, so typecheck after every move.
- **A component in a type group.** `LiveReportSummary` looked like a type name but is a component,
  and its JSX landed in a `.ts` file. Undo with `git checkout` on the changed files, remove the new
  file, and move again without it.
- **View cycles.** Teams ↔ Manage (`ManageFormDialog`) and Teams ↔ People (`EmployeeSummaryRow`).
  The shared directory forms moved to the leaf module `DirectoryForms.tsx`.
- **Source-text tests.** `tests/rendered-html.test.mjs` checks the dashboard's source text. It now
  reads `page.tsx` plus the new modules as one source (`DASHBOARD_SOURCES`). Add a new dashboard
  module to that list.
- **Docs that name a file.** CLAUDE.md and AGENTS.md named `command-repository.ts` as the home of
  the advisory boundary and `TERMINAL_STATUSES`. Search the docs for the old file name after a move.

## Rules to keep

- A `command-store` module never imports `command-repository.ts`.
- Shared dashboard modules (`dashboard-*`, `task-format.ts`, `DirectoryForms.tsx`) import no view.
- New component files start with `"use client"`, like the existing components.
