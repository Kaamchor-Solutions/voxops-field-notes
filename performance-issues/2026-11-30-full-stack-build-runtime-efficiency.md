---
title: "Full-stack build speed, runtime performance, and codebase efficiency optimizations"
date: 2026-11-30
category: performance-issues
module: full-stack
problem_type: performance
component: build_ci_postgres_worker_frontend
symptoms:
  - "Worker idle bus-linker pulse loaded all fleet buses/aliases and ran 2N correlated string_agg + md5 subqueries every 10 seconds"
  - "db/index.ts eagerly bundled 292 KB of dead drizzle-orm and db/schema.ts into dist/worker.mjs and server traces; worker bundle was unminified at 4.69 MB"
  - "CI workflow serialized all PRs under a single concurrency group, ran verify gates sequentially without Next.js/Docker caching, and copied non-runtime artifacts into Docker builds"
  - "fitAiReportContextToBudget ran O(N^2) full-payload JSON.stringify loops while holding the session-wide AI report advisory lock"
  - "listTeamUpdates executed 4 sequential DB round-trips and 4x correlated EXISTS subqueries per row"
  - "Dashboard views fired 5 redundant /api/voice-notes/access DB lookups, duplicated team-update fetches while drilled in, polled collapsed VoiceNoteFeed, and ran unmemoized O(E x I) render scans"
  - "Missing PostgreSQL indexes on instructions(demo_session_id, ...) and voice_notes(reply_instruction_id); split web/webhook DB pools"
  - "Four of five views and TaskDetail were eagerly bundled into a 184 KB initial client chunk; Tailwind scanned the entire repo"
  - "Uncached Intl.DateTimeFormat allocations, 10x duplicated abortableSleep helpers, duplicated paginated hooks, tracked 1.42 MB git bundle, and lockfile duplicates"
root_cause: unbatched_io_dead_runtime_deps_eager_bundling_and_missing_indexes
resolution_type: code_fix
severity: medium
related_components:
  - build
  - ci
  - postgres
  - worker
  - frontend
tags:
  - performance
  - build-speed
  - bundle-size
  - postgres
  - worker-polling
  - react
  - nextjs
---

# Full-stack build speed, runtime performance, and codebase efficiency optimizations

> Live implementation log for the three-tier optimization plan (P1–P12).

## Baseline Measurements (Before)

Measured against commit `3cfb11a` before any edits:

| Metric | Baseline |
| --- | --- |
| `dist/worker.mjs` size | `4,694,398` bytes (`4.48 MiB` / `4.58 MB` SI) |
| `.next/static/chunks` JS total | `857,097` bytes (`9` JS files; largest app chunk `00q132-q3piu~.js` = `183,959` bytes) |
| `.next/static/chunks` CSS total | `138,326` bytes (`135,061` + `3,265`) |
| `package-lock.json` duplicate package names | `64` (including `4` production duplicates) |
| `bench:reads` — `listTeamUpdates (default page)` [indexed] | `15.00 ms` median (`10.69`–`18.61 ms`, `rows=25`) |
| `bench:reads` — `listInstructions (no filter)` | `105.69 ms` median (`94.09`–`108.29 ms`, `rows=3600`) |
| `bench:reads` — `listInstructions (status=pending)` | `24.73 ms` median (`23.29`–`33.52 ms`, `rows=800`) |
| `bench:reads` — `listInstructions (status=unassigned,send_failed)` | `21.76 ms` median (`20.91`–`31.13 ms`, `rows=800`) |
| `bench:reads` — `listCalendarEntries (30 days)` | `21.92 ms` median (`19.63`–`33.70 ms`, `rows=1600`) |
| `bench:reads` — `getInstructionTimeline (single task)` | `9.09 ms` median (`4.41`–`14.93 ms`, `rows=1`) |

---

## Tier 1 — High Impact, Low Regression Risk (P1–P6)

### Changes Implemented

1. **P1 — Bus-linker idle fast-path, CTE aggregation & backoff (`worker/voice-notes/bus-linker.ts`, `worker/voice-notes/bus-repository.ts`, `tests/bus-linker.test.ts`)**
   - Added `getFleetRegistryVersion()` (`SELECT registry_version FROM fleet_sync_state WHERE id = 'network'`) and checked it before calling `loadFleetRegistryInput()`, skipping full `fleet_buses` + `fleet_bus_aliases` table loads on every idle pulse when the fleet version is unchanged.
   - Replaced the two correlated `string_agg` subqueries per instruction inside `listBusScanCandidates` with session-scoped `reply_agg` and `followup_agg` CTEs while preserving exact `md5(...)` text-digest detection.
   - Added bounded exponential idle backoff in `runBusLinkLoop` (`10s` → `30s` max, resetting on `"processed"`).
2. **P2 — Remove dead runtime `drizzle-orm` + `db/schema.ts` and minify worker (`db/index.ts`, `tests/helpers/postgres-test-database.ts`, `tests/postgres-test-database.test.ts`, `package.json`)**
   - Removed `drizzle-orm` and `db/schema.ts` imports from `db/index.ts` (moved `drizzle(...)` into `tests/helpers/postgres-test-database.ts` where `migrate()` uses it; moved `drizzle-orm` to `devDependencies`).
   - Added `--minify --keep-names` to `build:worker`.
   - **Measured gain:** `dist/worker.mjs` dropped from **`4,694,398` bytes to `2,237,447` bytes (-52.3%)** with `0` `drizzle` references in the bundle.
3. **P3 — CI concurrency, parallel verify jobs, BuildKit cache & `.dockerignore` (`.github/workflows/deploy-production.yml`, `.dockerignore`, `Dockerfile`, `infra/azure/publish.sh`, `scripts/build-all.mjs`, `package.json`)**
   - Moved `production-deployment` lock off the workflow root onto `deploy` only; added per-ref cancelable concurrency on parallel `verify`, `verify-postgres`, and `verify-worker` jobs.
   - Added `--mount=type=cache,target=/root/.npm` in `Dockerfile`, `DOCKER_BUILDX_CACHE_REF` GHCR build-cache support in `infra/azure/publish.sh` + `deploy`, expanded `.dockerignore` (excluding `*.bundle*`, `infra`, `scripts`, `screenshots`, `graphify-out`, `.worktrees`, `.codex`, `.claude`, `.gstack`, `*.md`, `tsconfig.tsbuildinfo`, `redesign`), and parallelized `npm run build` (`build:web` + `build:worker`) via `scripts/build-all.mjs`.
4. **P4 — Eliminate $O(N^2)$ `fitAiReportContextToBudget` & optimize AI report projection (`worker/voice-notes/dashboard.ts`, `worker/voice-notes/command-store/ai-report-store.ts`)**
   - Replaced the repeated full-object `JSON.stringify` + `findLastIndex` + `splice` loop with single-pass precomputed per-item byte costs and removal stacks ($O(N^2) \to O(N)$).
   - Parallelized independent queries in `loadAiReportProjection` and `loadAiReportContext` over `tx`, and pre-indexed `linkRows` / `coOwnerRows` into `Map`s instead of per-task `.filter()` scans.
5. **P5 — Parallelize `listTeamUpdates` & collapse 4× correlated `EXISTS` (`worker/voice-notes/command-store/report-rows.ts`, `worker/voice-notes/command-repository.ts`)**
   - Extracted `teamUpdateAudioStateLateral` (single `LEFT JOIN LATERAL` with `bool_or(...)` over `voice_notes`) shared by `projectTeamUpdate` and `listTeamUpdates`.
   - Scoped `listTeamUpdates` into a `page_parents` CTE (`ORDER BY ... LIMIT N+1`) before joining `teamUpdateAudioStateLateral`, and parallelized `(parents, filed)` and `(members, segments)` (`4` sequential round-trips → `2`).
   - **Measured gain:** `bench:reads` `[indexed] listTeamUpdates (default page)` improved from **`15.00 ms` to `11.22 ms` (-25.2%)**.
6. **P6 — Eliminate redundant `useOperatorAccess()` lookups, memoize $O(E \times I)$ views, and gate hidden polling (`app/components/dashboard-ui.tsx`, `app/components/dashboard-data.ts`, `app/page.tsx`, `app/components/PeopleView.tsx`, `app/components/TeamsView.tsx`, `app/components/VoiceNoteFeed.tsx`)**
   - Provided `OperatorAccessContext` from `Home` (`canOperate` derived from `/api/me`), skipping redundant `/api/voice-notes/access` fetches across 5 mount points while preserving the fallback for isolated component renders.
   - Added `enabled` gating to `useTeamUpdates` and `usePhotoReports`, skipping duplicate unfiltered `/api/reports/team-updates` fetches while `TeamsView` is drilled into a detail panel.
   - Replaced unmemoized $O(E \times I)$ scans in `PeopleView` and `TeamsView` with single-pass $O(I)$ `useMemo` maps and stable empty fallback arrays.
   - Added `collapsed` polling throttle (`30_000 ms` vs `2_000`/`10_000 ms`) to `VoiceNoteFeed` when folded in `PeopleView`.

### Tier 1 Verification

- `npx vitest run tests/bus-linker.test.ts tests/bus-links.integration.test.ts`: **36/36 passed**
- `npx vitest run tests/ai-report-schema.test.ts tests/ai-report-history.test.ts tests/ai-report-service.test.ts tests/ai-report-context.integration.test.ts tests/ai-suggestion-decisions.integration.test.ts`: **168/168 passed**
- `npx vitest run tests/azure-infra.test.ts && npm run infra:azure:source`: **58/58 passed**
- `npm test` (`typecheck` + `test:unit` + `test:rendered`): **84/84 unit files (1,945 tests) + 4/4 rendered checks passed**
- `npm run lint`: **0 errors, 0 warnings**
- `npm run bench:reads`: **11/11 passed** (`listTeamUpdates [indexed]` = `11.22 ms`, `listInstructions (no filter)` = `96.53 ms`)

---

## Tier 2 — High Impact, Moderate Risk (P7–P9)

### Changes Implemented

1. **P7 — Hot-path PostgreSQL indexes (`db/schema.ts`, `drizzle/postgres/0044_eminent_vermin.sql`)**
   - Added 5 indexes in `db/schema.ts` and generated migration `0044_eminent_vermin.sql`:
     - `idx_instructions_session_created` on `instructions (demo_session_id, created_at)`
     - `idx_instructions_session_status_created` on `instructions (demo_session_id, status, created_at)`
     - `idx_voice_notes_reply_instruction` on `voice_notes (reply_instruction_id) WHERE reply_instruction_id IS NOT NULL`
     - `idx_instruction_replies_voice_note` on `instruction_replies (voice_note_id) WHERE voice_note_id IS NOT NULL`
     - `idx_instruction_followups_voice_note` on `instruction_followups (voice_note_id) WHERE voice_note_id IS NOT NULL`
   - > [!NOTE]
     > **Applied to Azure Production PostgreSQL (`2026-11-30`):** `infra/azure/migrate.sh --apply` applied `drizzle/postgres/0044_eminent_vermin.sql` to the production PostgreSQL server, verified all `5` new indexes in `pg_indexes`, and advanced `infra/azure/production-schema.json` to `0044_eminent_vermin`. Include the updated `infra/azure/production-schema.json` in the PR commit before merging to `main`.
2. **P8 — Unified web/webhook pool, worker pool sizing & timeline query consolidation (`worker/voice-notes/node-runtime.ts`, `worker/voice-notes/config.ts`, `worker/voice-notes/command-repository.ts`, `tests/voice-note-config.test.ts`)**
   - Unified `getWebVoiceDemoDependencies()` and `createTelegramWebhookDependencies()` onto one shared `DatabaseHandle` on `globalThis` (`Symbol.for("voxops.voice-demo.shared-db")`), halving web-container DB pools.
   - Raised worker `poolDefault` from `3` to `5` (`DATABASE_POOL_MAX` override unchanged) so 11 concurrent polling loops + Service Bus do not starve on 3 slots.
   - Consolidated `getInstructionTimeline`: folded the `voice_notes` lookup into the initial `instructions` `LEFT JOIN` and merged `instruction_not_done_marks` + `instruction_progress_marks` into a single `UNION ALL` query (reducing `Promise.all` concurrent queries from `11` to `9`).
3. **P9 — View & `TaskDetail` code-splitting + Tailwind scanner scope (`app/globals.css`, `app/page.tsx`, `app/components/task-format.ts`, `app/components/dashboard-data.ts`, `app/components/dashboard-ui.tsx`, `app/components/CalendarView.tsx`, `app/components/ManageView.tsx`, `app/components/TaskDetail.tsx`, `app/components/AiReportsView.tsx`, `app/components/DriverTickets.tsx`, `app/components/AnswerMedia.tsx`, `app/components/PeopleView.tsx`, `app/components/TeamsView.tsx`, `tests/dashboard-ui.test.tsx`)**
   - Scoped Tailwind v4 scanning in `app/globals.css` (`@import "tailwindcss" source("./");`) so it scans only `app/` instead of `11+ MB` of docs/tests/worker/bundles.
   - Extracted lightweight calendar/dictation helpers and `dueForUrgency` into `app/components/task-format.ts` (and `useCalendarState` into `dashboard-data.ts`) while re-exporting from `CalendarView.tsx` and `AiReportsView.tsx`.
   - Moved `IntakePausedBanner`, `AssignCard`, `AssignControls`, `PrefilledTaskDialog`, and `TaskDetailLoader` into `app/components/dashboard-ui.tsx` (re-exported from `ManageView.tsx` and `TaskDetail.tsx`) and lazy-loaded `TeamsView`, `ManageView`, `AdminManageView`, `CalendarView`, `TaskComposer`, `AiReportsView`, and `TaskDetail` via `next/dynamic`.
   - **Measured gain:**
     - Initial app JS chunk (`PeopleView` + `VoiceNoteFeed`): **`183,959` B → `67,300` B (`-116,659` B / `-63.4%`)**.
     - Deferred into separate on-demand chunks: `TaskDetail` (`36,515` B), `CalendarView` (`16,462` B), `AiReportsView` (`27,211` B), `TeamsView` (`10,101` B), `ManageView` (`30,944` B), `ManageView + BusesView` (`36,539` B).
     - Main CSS chunk: **`135,061` B → `129,567` B (`-5,494` B)**.

### Tier 2 Verification

- `npx vitest run tests/voice-note-schema.test.ts tests/azure-infra.test.ts tests/schema-migration.integration.test.ts`: **80/80 passed** (including `0044_eminent_vermin.sql` migrate-twice check)
- `npx vitest run tests/voice-note-config.test.ts tests/voice-note-worker.test.ts tests/task-reply-notes.integration.test.ts`: **131/131 passed**
- `npm test` (`typecheck` + `test:unit` + `test:rendered`): **84/84 unit files (1,945 tests) + 4/4 rendered checks passed**
- `npm run lint`: **0 errors** (3 unused-import warnings in `TaskDetail.tsx` cleaned up after run)
- `npm run bench:reads`: **11/11 passed** (`listInstructions (no filter)` = `94.62 ms`, `getInstructionTimeline` = `9.04 ms` after P7)

---

## Tier 3 — Medium Impact, Low Risk (P10–P12)

### Changes Implemented

1. **P10 — Cache `Intl.DateTimeFormat` and `TextEncoder` instances on hot paths (`worker/voice-notes/recurrence.ts`, `worker/voice-notes/message-outbox-dispatcher.ts`, `worker/voice-notes/dictation-service.ts`, `app/api/calendar-link/[token]/route.ts`)**
   - Replaced per-call `new Intl.DateTimeFormat(...)` instantiations inside recurrence date-part extraction, Telegram formatting, dictation prompt formatting, and calendar-link HTML rendering with zone/locale-keyed `Map` caches.
   - Reused a module-level `CALLBACK_BUDGET_ENCODER` (`TextEncoder`) in `message-outbox-dispatcher.ts` instead of allocating per callback payload check.
2. **P11 — Structural deduplication, artifact cleanup & export pruning**
   - Removed the tracked `voxops-telegram-demo-linux.bundle` and `voxops-telegram-demo-linux.bundle.sha256` git bundle artifacts from the repository (already excluded from Docker context via `.dockerignore`).
   - Extracted `worker/voice-notes/abortable-sleep.ts` and replaced `10` duplicate `abortableSleep` copies across `outbox-dispatcher.ts`, `instruction-processor.ts`, `attachment-brief-processor.ts`, `eod.ts`, `worker.ts`, `series-materializer.ts`, `fleet-sync.ts` (keeping `export { abortableSleep }` for `ticket-sync.ts`), `message-outbox-dispatcher.ts`, `bus-linker.ts`, and `attachment-downloader.ts`.
   - Unified `usePhotoReports` and `useTeamUpdates` in `app/components/dashboard-data.ts` onto a shared `useCursorPaginatedFeed` hook driven by static `PHOTO_FEED_ADAPTER` and `TEAM_UPDATES_FEED_ADAPTER` descriptors (preserving stale-while-revalidate across `revision` refreshes).
   - Unexported `10` module-internal symbols across `app/components/{AnswerMedia.tsx,CalendarView.tsx,ManageView.tsx,PeopleView.tsx,TaskDetail.tsx,dashboard-ui.tsx,dashboard-data.ts}`.
3. **P12 — Lockfile dedupe (`package-lock.json`)**
   - Ran `npm dedupe` (`node_modules` size `882M` → `873M`; production duplicate package names in `package-lock.json` reduced from `4` to `3`, while total lockfile duplicate package names changed `64` → `65` due to a nested `@rolldown/binding-wasm32-wasi` peer dependency).

---

## Final Summary & Verification Gate

### Before vs. After Metrics

| Metric | Baseline (Before) | Final (After Tiers 1–3) |
| --- | --- | --- |
| `dist/worker.mjs` size | `4,694,398` bytes | **`2,239,136` bytes (`-52.3%`, `0` `drizzle-orm` refs)** |
| Initial app JS chunk (`PeopleView` + `VoiceNoteFeed`) | `183,959` bytes (`00q132-q3piu~.js`) | **`66,087` bytes (`0m_iq-5pkx6me.js`, `-64.1%`)** |
| `.next/static/chunks` JS breakdown | `857,097` B (`9` files) | `867,564` B (`14` files total; `746,524` B in `9` initial `<script>` tags, with lazy view chunks `TaskDetail` `36,479` B, `ManageView` `30,854` B, `AiReportsView` `27,211` B, `CalendarView` `16,395` B, `TeamsView` `10,101` B) |
| `.next/static/chunks` CSS total | `138,326` bytes (`135,061` + `3,265`) | **`132,832` bytes (`129,567` + `3,265`)** |
| `package-lock.json` production duplicates / `node_modules` | `4` prod (`64` total) / `882M` | **`3` prod (`65` total) / `873M`** |
| Runtime import circular dependency SCCs (`app/`, `worker/`, `db/`, `lib/`) | — | **`0`** |
| `bench:reads` — `getInstructionTimeline (single task)` | `9.09 ms` median | **`8.16 ms` median** |
| `bench:reads` — `listTeamUpdates (default page)` [indexed] | `15.00 ms` median | **`13.08 ms` median** (final run; `11.22 ms` after Tier 1) |
| `bench:reads` — `listInstructions (no filter)` | `105.69 ms` median | **`100.04 ms` median** (`[after]` micro-bench `56.68 ms`) |
| `bench:reads` — `listCalendarEntries (30 days)` | `21.92 ms` median | **`21.32 ms` median** |

### Final Verification Gate (Post-Tier 3)

All checks ran cleanly after the final code and `npm dedupe` edits:

- `npm test` (`tsc --noEmit` + `test:unit` + `test:rendered`): **Passed** — `0` TS errors, **`84/84` unit test files (`1,945/1,945` tests)** in `16.54s`, parallel `build` (`dist/worker.mjs` in `238ms`, Next.js compiled in `7.2s`), **`4/4` rendered HTML checks** (`1166ms`).
- `npm run lint`: **Passed** — `0` errors, `0` warnings.
- `npm run infra:azure:source`: **Passed** (`Azure source checks passed`).
- `npm run test:integration:postgres`: **Passed** — **`36/36` files (`634/634` tests)** in `74.48s`.
- `npm run test:integration:worker`: **Passed** — **`2/2` files (`12/12` tests)** in `5.40s`.
- `npm run bench:reads`: **Passed** — **`11/11` benchmarks** in `25.70s`.
- `npx vitest run tests/azure-infra.test.ts` (post-watermark update): **Passed** (`58/58` tests) + `npm run infra:azure:source`: **Passed**.

### Operational & Configuration Notes

- **CI / Docker build cache:** `DOCKER_BUILDX_CACHE_REF` is an optional environment variable supported by `infra/azure/publish.sh` and set in `.github/workflows/deploy-production.yml` (`build` / `deploy` jobs) to reuse GHCR layer caches via `--cache-from` / `--cache-to`.
- **Parallel local & CI builds:** `npm run build` invokes `scripts/build-all.mjs`, running `build:web` and `build:worker` concurrently and forwarding failure exit codes.
- **Database connection pooling:** Web requests and the Telegram webhook handler now share a single process-wide `DatabaseHandle` on `globalThis` (`Symbol.for("voxops.voice-demo.shared-db")`), and the worker runtime's `DATABASE_POOL_MAX` default increased from `3` to `5` (`DATABASE_POOL_MAX` env overrides still take precedence).
- **2026-11-30 Azure production migration record:** `drizzle/postgres/0044_eminent_vermin.sql` was applied to the production PostgreSQL server via `infra/azure/migrate.sh --apply`, all `5` indexes were verified directly in `pg_indexes`, the temporary migration firewall rule was removed, and `infra/azure/production-schema.json` was advanced from `0043_routing_name_rules` to `0044_eminent_vermin`.

> [!NOTE]
> **Production Migration Status:** `drizzle/postgres/0044_eminent_vermin.sql` has been applied to the production PostgreSQL server, all `5` indexes were confirmed in `pg_indexes`, `infra/azure/production-schema.json` is updated to `0044_eminent_vermin`, and `bash infra/azure/assert-schema-current.sh` passes. Stage and commit `infra/azure/production-schema.json` alongside your PR changes.
