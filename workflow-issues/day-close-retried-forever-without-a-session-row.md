---
title: The day-close loop retried forever because production had no session row
date: 2026-10-12
category: workflow-issues
module: voice-notes-worker
problem_type: database_issue
component: persistence
symptoms:
  - "Worker logged {\"code\":\"eod_loop_failed\"} every ~2 s from the 9 Oct revival until 12 Oct. The code carried no reason, so nothing pointed at the cause."
  - "After the logging fix, the reason was PostgresError 23503: insert or update on table \"message_outbox\" violates foreign key constraint \"message_outbox_demo_session_id_voice_demo_sessions_id_fk\"."
  - "Preflight reported checks.ledger.sessionExists = false, but the deploy gate passed because it reads checks.bindings.postgres, which only proves the queries run."
root_cause: incomplete_setup
resolution_type: code_fix
severity: high
related_components:
  - background_job
  - database
  - observability
tags:
  - eod
  - day-close
  - foreign-key
  - voice-demo-sessions
  - restore
  - observability
  - preflight
  - worker-loop
---

# The day-close loop retried forever because production had no session row

## Problem

From the 9 Oct revival, the day-close (EOD) loop in the worker never completed. Every pulse failed at an outbox insert in the finalize step, and the claim was released for a retry two seconds later. No day close finished, so the end-of-day snapshot, reminder rows, and morning digests did not run. The loop logged only `eod_loop_failed`, which hid the cause for three days.

## Symptoms

- `{"code":"eod_loop_failed"}` every ~2 s, about 127,000 lines before the first fix. The log had no error name, message, or SQLSTATE.
- After the logging fix (PR #66), each line showed `sqlState` `23503` on `message_outbox_demo_session_id_voice_demo_sessions_id_fk`.
- `GET /api/voice-notes/preflight` returned `checks.ledger.sessionExists = false`, with `cleanupStatus` null. The deploy gate passed because it reads `checks.bindings.postgres`, and that check passed.

## What Didn't Work

- **Restoring the revival backup locally and running one pulse.** The restored database had a `voice_demo_sessions` row for `azure-demo`, and the pulse completed as both the superuser and the restricted `voxops_app` role. The local run hid the bug because the backup had the row that production lacked.
- **Reading the production database directly.** The database firewall did not allow this machine, and the request to open it was denied. Without that access, the only evidence was the worker log.
- **Relying on the bare code in the log.** `runEodLoop` discarded the error in its `catch`. The same pattern exists in the other loops (`outbox_dispatch_loop_failed`, `attachment_download_loop_failed`, and others), so a loop can fail for days with no reason recorded.

## Solution

Two changes, in separate PRs.

**1. Log the reason (PR #66).** `runEodLoop` now records the error the way `voice_note_stage_failed` does: error name, a 300-character message, and the SQLSTATE. The driver's `detail` field is never logged, because it contains row values.

```ts
// worker/voice-notes/eod.ts (describeEodFailure)
return {
  code: "eod_loop_failed",
  errorName: error instanceof Error ? error.name : typeof error,
  errorMessage: error instanceof Error ? error.message.slice(0, 300) : String(error).slice(0, 300),
  ...(sqlState ? { sqlState } : {}),
};
```

**2. Create the session row before the day close writes (PR #67).** `claimEod` now calls the same `ensureSession` helper that the other session-scoped writers call. It runs in the claim transaction and uses `ON CONFLICT (id) DO NOTHING`.

```ts
// worker/voice-notes/command-repository.ts, claimEod
return this.serializable(async (tx) => {
  await ensureSession(tx, config, now);
  const id = crypto.randomUUID();
  // ... report_snapshots insert and claim, unchanged
```

`ensureSession` takes `ingestionEnabled` from config. In production that is `false` (`infra/azure/modules/apps.bicep`), so the day close never opens voice intake. `EodConfig` gained the four session fields `ensureSession` needs; the worker already passes the full config.

## Why This Works

`message_outbox.demo_session_id` references `voice_demo_sessions.id` (`db/schema.ts:850`). `report_snapshots.session_id` has no foreign key (`db/schema.ts:756`). So the claim insert succeeded, and the failure came later, at an insert in `finalizeEod` (`command-repository.ts`, `enqueueUpcomingDigests`). That insert rolled back the whole finalize. The `catch` in `runEodPulse` (`eod.ts:116-119`) released the claim, and `runEodLoop` retried it. Each pulse therefore did the same work and failed at the same write.

Other writers already ensure the parent row before they write to it. The day close was the one path that did not.

## Prevention

- **Test the path on a database with no session row.** `tests/digest-domain.integration.test.ts` now has "day close on a database with no session row". It fails on the pre-fix code with the production error and passes after the fix.
- **Any new FK-bearing write on the day-close path must ensure its parent row first.** Check every table on that path, not just the one that failed.
- **Do not treat a clean deploy gate as proof that a loop can run.** `checks.bindings.postgres` proves that the queries execute. It does not prove that the rows the loops need exist. A missing session already makes preflight report not ready (`session_missing` in `app/api/voice-notes/preflight/checks.ts:11`, HTTP 503), but `infra/azure/deploy-image.sh:186` gates only on `checks.bindings.postgres`, so the deploy was not blocked. Consider gating the deploy on the ledger check too. This is a recommendation; it is not implemented.
- **Log the SQLSTATE and error name in every loop's failure event.** A bare code cost three days here.

## Open questions

- **How the production session row went missing is not established.** The restore step (`infra/azure/restore-data.sh`) checks the restored row counts against `row-counts.txt`, and that file lists one `voice_demo_sessions` row. The local backup has that row. Production did not have it on 12 Oct. The step or action that removed it, or the route that created the revived database, has not been identified.
- **Production state since 9 Oct is inferred, not queried.** No day close can have completed, because each attempt rolled back and the claim was released. The production `report_snapshots` table was not queried, because the database firewall blocked this machine.
- **Days 8 to 10 Oct were not closed.** The loop closes only the day that just ended. Their reminders and digests were not created.

## Related Issues

- `docs/solutions/workflow-issues/reset-script-drifted-from-the-schema-it-empties.md`: restore and reset tooling that does not match the current schema.
- `docs/solutions/workflow-issues/container-app-revision-gate-rejects-running-at-max-scale.md`: the deploy gate and the revision state it reads.
- PRs #66 (logging) and #67 (session row), merged to `main`.
