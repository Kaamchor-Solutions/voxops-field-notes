---
title: "Eliminate dashboard fetch storms, sequential Postgres reads, worker idle polling, and redundant Blob HEAD requests"
date: 2026-11-21
category: performance-issues
module: dashboard-and-worker
problem_type: performance
component: web_dashboard_postgres_worker_media
symptoms:
  - "Initial People view load and every single dashboard mutation triggered 11 parallel API requests, including Manage-only endpoints"
  - "GET /api/instructions ran 6 sequential PostgreSQL round-trips, and GET /api/instructions/[id]/timeline ran 12+ sequential round-trips"
  - "Concurrent dashboard requests for the same user fired duplicate dashboard_users role lookups against a 5-connection pool"
  - "EOD and recurring series materializer loops polled PostgreSQL every 1 second at idle alongside 5 other 1-second loops"
  - "Every non-Range image, file, and audio download performed a redundant Azure Blob HEAD round-trip before GET"
root_cause: unbatched_io_and_unscoped_invalidation
resolution_type: code_fix
severity: medium
related_components:
  - frontend
  - postgres
  - worker
  - azure_blob_storage
tags:
  - performance
  - react
  - nextjs
  - postgres
  - worker-polling
  - azure-blob
---

# Eliminate dashboard fetch storms, sequential Postgres reads, worker idle polling, and redundant Blob HEAD requests

## Context

Across the Next.js command dashboard, PostgreSQL repository, Node worker, and Azure Blob media routes, several independent sources of avoidable latency and database pressure compounded on a small connection pool (`max: 5` by default in `db/index.ts`):

1. **Frontend request fan-out and eager bundling (`app/page.tsx`)**: `Home` unconditionally mounted 11 `useResource` hooks on initial load—including Manage-only endpoints (`/api/task-series`, `/api/glossary`, `/api/routing-corrections`, `/api/deletions`)—and every `mutate()` call incremented a single global `revision`, refetching all 11 endpoints even after unrelated edits. `AiReportsView` (1,176 lines) was also eagerly bundled into the default People view.
2. **Sequential PostgreSQL round-trips (`worker/voice-notes/command-repository.ts`, `app/dashboard-access.ts`)**: `listInstructions` ran 5 independent follow-up queries sequentially after the main query; `getInstructionTimeline` ran 11 independent queries sequentially after fetching the instruction; `loadReportInputs` ran replies and photo submissions sequentially. Meanwhile, `lookupDashboardRole` and `resolveDashboardEmployee` issued separate concurrent DB queries for each parallel API request in a burst.
3. **Worker idle polling overhead (`worker/voice-notes/worker.ts` and loop modules)**: `runEodLoop` and `runSeriesMaterializerLoop` inherited the 1-second `WORKER_OUTBOX_IDLE_MS` cadence despite operating on day-close and multi-day horizon schedules, and low-frequency queues (`instructionRouting`, `attachmentDownloader`, `attachmentBriefs`) polled at a fixed 1-second interval with no idle backoff.
4. **Redundant Azure Blob `HEAD` requests (`worker/voice-notes/storage.ts`, `app/api/voice-notes/audio-response.ts`, `app/api/attachments/[id]/image/route.ts`)**: Non-Range image, file, and audio downloads called `head()` and then `download()`, doubling storage latency even though `blob.download()` already returns `contentLength`.

## Solution

### 1. View-scoped fetching, domain invalidation, and code splitting (`app/page.tsx`)

- Added an optional `enabled = true` flag to `useResource` and tracked completed `{ path, revision }` fetches in a ref so disabled resources defer fetching until their view is active while retaining stale-while-revalidate state across view switches.
- Scoped non-default resources in `Home`: `series`, `glossary`, `learned`, and `deletions` load only on **Manage**; `live` loads on **People**/**Teams**; `intake` loads on **People**/**Manage**; `networkTickets` loads on **People** (reducing initial load from 11 requests to 7).
- Replaced the single global `revision` counter with per-domain revisions (`ResourceDomain`) and `invalidationTargetsForMutation(path, method)`, so mutations refetch only affected domains while manual **Refresh** still invalidates all domains.
- Code-split `AiReportsView` out of the initial client bundle using `next/dynamic`.

### 2. Parallel PostgreSQL reads and in-flight auth coalescing

- **`worker/voice-notes/command-repository.ts`**:
  - Parallelized the 5 independent follow-up queries in `listInstructions` (`readTaskCoOwners`, `instruction_attachments`, `instruction_not_done_marks`, `instruction_progress_marks`, `instruction_edits`) via `Promise.all` (6 round-trips → 2).
  - Parallelized the 11 independent queries in `getInstructionTimeline` via `Promise.all` (12+ round-trips → 2–3).
  - Parallelized the replies and photo-submissions queries in `loadReportInputs` via `Promise.all` (2 round-trips → 1).
- **`app/dashboard-access.ts`**:
  - Added in-flight request coalescing (`inFlightRoleLookups`, `inFlightEmployeeLookups`) keyed by normalized email and cleared in `.finally()`. Concurrent requests for the same user share one PostgreSQL query while sequential requests remain live and fail-closed (`503` on lookup error), preserving the `CLAUDE.md` access contract.
- **`tests/dashboard-read-performance.bench.integration.test.ts`**:
  - Added a `getInstructionTimeline` timing case alongside the existing `listInstructions` and `listCalendarEntries` benchmarks.

### 3. Worker idle polling reduction

- **`worker/voice-notes/worker.ts` & `worker/voice-notes/series-materializer.ts`**:
  - Decoupled `runEodLoop` and `runSeriesMaterializerLoop` from the 1-second `outboxIdleMs` cadence with a `30_000` ms idle floor (`EOD_IDLE_MS`, `SERIES_MATERIALIZER_IDLE_MS`).
  - Updated `runSeriesMaterializerLoop` to sleep only on `"idle"` so a truncated materialization pulse immediately continues draining.
- **`worker/voice-notes/instruction-processor.ts`, `worker/voice-notes/attachment-downloader.ts`, `worker/voice-notes/attachment-brief-processor.ts`**:
  - Added bounded exponential idle backoff (`idleMs * 2^streak` capped at `5_000` ms, resetting to 0 immediately when work is claimed).

### 4. Single-round-trip non-Range media downloads

- **`worker/voice-notes/storage.ts`**:
  - Extended `AudioObjectStore.download` to return `size: response.contentLength` when available from Azure Blob Storage.
- **`app/api/voice-notes/audio-response.ts` & `app/api/attachments/[id]/image/route.ts`**:
  - On non-Range requests, stream directly from `download()` and skip `head()` whenever `download.size` is returned (falling back to `head()` only if `size` is omitted).
  - Preserved `head()`-first validation on Range requests (`206`/`416`) and preserved `cache-control: private, no-store` so purged, removed, or expired media is never cached on disk.

## Verification

- `tsc --noEmit`: passed with 0 errors.
- `eslint` on all modified files: passed with 0 errors/warnings.
- Unit test suite (`vitest run --exclude "tests/**/*.integration.test.ts"`): **83 test files, 1,928 tests passed**, including new tests in:
  - `tests/mobile-shell.test.tsx` (`useResource` disabled deferral and `invalidationTargetsForMutation` scoping)
  - `tests/dashboard-access.test.ts` (concurrent role lookup coalescing + fresh sequential reads)
  - `tests/voice-note-routes.test.ts` (non-Range attachment download skips `head()` when `download()` returns `size`)
