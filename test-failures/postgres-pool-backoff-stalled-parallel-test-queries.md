---
title: "A readiness probe on the shared pool stalled parallel queries in integration tests"
date: 2026-11-21
category: test-failures
module: postgres-test-database
problem_type: test_timeout
component: testing_framework
severity: high
root_cause: shared_state_leak
resolution_type: code_fix
symptoms:
  - "Seven PostgreSQL integration tests fail with `Test timed out in 5000ms.` on PR #147 and on the main deploy run after its merge"
  - "Every failing test calls `getInstructionTimeline`, which #147 changed to run ten queries in one `Promise.all`"
  - "The same timeline call takes 11–18 s on the shared test client, 60 ms on a fresh client with identical options, and 8 ms on either once warm"
applies_when:
  - "An integration test times out on its first parallel read while single queries stay fast"
  - "Test setup retries a query on a postgres.js pool while the database is still starting"
tags: [postgres, postgres-js, integration-tests, connection-pool, backoff, timeouts]
---

# A readiness probe on the shared pool stalled parallel queries in integration tests

## Evidence and cause

PR #147 (dashboard, Postgres read, and worker efficiency) turned several sequential reads in
`worker/voice-notes/command-repository.ts` into `Promise.all` fan-outs. The largest is
`getInstructionTimeline`, with ten queries. After that change, the seven integration tests that
read a timeline timed out in CI, and the merge to `main` failed the same Verify release gate, so
#147 was not deployed.

The queries were not slow. Measured inside the failing test:

| Call | Time |
| --- | --- |
| Timeline on the shared test client, first call | 11–18 s |
| Timeline on a fresh `postgres()` client, same options | 60 ms |
| Either client, second call | 8 ms |
| Nine `SELECT 1` in parallel on the shared client | 2.6–13 s |
| Nine `SELECT 1` in parallel on a fresh client | 36 ms |
| One new connection, with or without `fetch_types` | 6–10 ms |

So the cost sat in the shared pool's own state. `PostgresTestDatabase.waitUntilReady` retried
`SELECT 1` on the shared pool (`max: 10`) up to 40 times while the container started. In
postgres.js (`src/connection.js`), a failed connect raises `options.shared.retries` and stores
`delay = backoff(retries)` on that connection slot. The default backoff is `3^n / 100` s,
capped at 20 s. A later successful connect resets the shared counter but not the `delay`
already stored on other slots, and a slot waits `closedDate + delay` before its next connect.
Tests used to touch one or two connections and never reached the stalled slots. A ten-way
fan-out opens all of them.

Production is unaffected: its pools do not fail repeatedly at startup, and the fan-out ran in
60 ms on a clean pool.

## Fix

`tests/helpers/postgres-test-database.ts` (PR #148):

- `waitUntilReady` is static and takes the URL. Each attempt makes a throwaway client with
  `max: 1`, runs `SELECT 1`, and always ends it.
- `initialize` builds the shared pool only after the probe succeeds, so the pool never records
  a failed connect. If the probe gives up, the existing cleanup removes the container.
- `tests/postgres-test-database.test.ts` mocks `createDatabase`. Its mock now returns a separate
  probe handle for `max: 1`, so the pool's close assertions still count only the pool. A new
  case checks that readiness never queries the shared pool.

## Validation

- The seven previously failing files passed locally (163 tests), with
  `tests/postgres-test-lifecycle.integration.test.ts` for the setup and cleanup paths.
- The full unit suite (1,929 tests), typecheck, and lint passed.

## Lesson

If a test times out on its first parallel read while single queries stay fast, compare it
against a fresh client before blaming the query or the machine. An earlier local note had put
"5-second timeouts" down to a flaky machine; this was probably the same cause. Never probe a
starting database through a pool that the tests will use afterwards.
