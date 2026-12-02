---
title: A reset script written against an older schema fails on the tables that arrived later
date: 2026-09-22
category: workflow-issues
module: azure-deployment
problem_type: database_issue
component: persistence
symptoms:
  - "`ERROR: update or delete on table \"instructions\" violates foreign key constraint \"photo_submissions_instruction_id_instructions_id_fk\"` from `infra/azure/reset-demo-data.sh --apply` on the live demo database"
  - "The single serializable transaction rolls back (no rows deleted, no blobs touched) and the Pause runbook that depends on a Reset is blocked"
  - "`tests/reset-demo-data.integration.test.ts` stays green because it seeds only the tables the SQL already deletes, so an uncovered table is invisible to it"
  - "Four tables added after the SQL was written (ai_report_snapshots 0011, photo_submissions 0012, photo_completion_intents 0016, report_intents 0017) carry demo_session_id but had no DELETE in the reset"
  - "Team Update photo blobs under team-updates/<session>/ survived a reset that removed their photo_submissions rows"
root_cause: missing_validation
resolution_type: code_fix
severity: medium
related_components:
  - testing_framework
  - infrastructure
tags:
  - reset-demo-data
  - schema-drift
  - foreign-key
  - reference-cycle
  - azure-postgres
  - integration-test
  - blob-retention
  - idempotency
---

# A reset script written against an older schema fails on the tables that arrived later

## Problem

`bash infra/azure/reset-demo-data.sh --apply` failed against the live demo database. The SQL in `infra/azure/sql/reset-demo-data.sql` predated four tables that later migrations added:

| Table | Migration |
|---|---|
| `ai_report_snapshots` | `drizzle/postgres/0011_woozy_the_professor.sql:1` |
| `photo_submissions` | `drizzle/postgres/0012_long_husk.sql:1` |
| `photo_completion_intents` | `drizzle/postgres/0016_mushy_terrax.sql:1` |
| `report_intents` | `drizzle/postgres/0017_curvy_nightcrawler.sql:1` |

Three of them hold foreign keys into `instructions` or `voice_notes`. The reset deleted those parents without first removing the children, and PostgreSQL refused.

The integration test `tests/reset-demo-data.integration.test.ts` did not catch it. Its header (lines 8-11) says it "proves the statement order", but it only seeds the tables the SQL already listed. Rows that are never seeded cannot block a delete, so the test stayed green while the schema grew.

Fixed in PR #62 (branch `ops/pause-azure-demo`, unmerged at time of writing).

## Symptoms

The psql error, from the live run:

```text
psql:.../reset-demo-data.sql:73: ERROR:  update or delete on table "instructions" violates foreign key constraint "photo_submissions_instruction_id_instructions_id_fk"
DETAIL:  Key (id)=(...) is still referenced from table "photo_submissions".
```

The script then printed its rollback message, `infra/azure/reset-demo-data.sh:259`:

```text
reset transaction failed and was rolled back; no rows were deleted and no blobs were touched
```

That message was accurate. The SQL runs inside one `BEGIN ... COMMIT` block (`reset-demo-data.sql:19`, `:120`) with `\set ON_ERROR_STOP on` (`:17`), so the failure rolled back everything. Blob deletion runs only after the transaction commits (`reset-demo-data.sh:257-273`), so no blobs were touched either.

The test gate was green the whole time. `npm run test:integration:postgres` passed because the test never inserted a `photo_submissions`, `photo_completion_intents`, `report_intents`, or `ai_report_snapshots` row.

## What Didn't Work

Nothing was retried blindly. But the obvious fix is not enough, and it is worth recording why.

The obvious fix is "add `DELETE FROM photo_submissions` before `DELETE FROM instructions`". That clears the constraint named in the error and then fails on the next one. `photo_submissions` sits inside a reference cycle:

| Edge | Column | Definition |
|---|---|---|
| `voice_notes` → `photo_submissions` | `voice_notes.submission_id` | `db/schema.ts:70` |
| `photo_submissions` → `instructions` | `photo_submissions.instruction_id` | `db/schema.ts:377` |
| `instructions` → `voice_notes` | `instructions.voice_note_id` | `db/schema.ts:283` |

Every foreign key in this schema is `ON DELETE NO ACTION` (`reset-demo-data.sql:12-13`). With no cascade, each table in the cycle has a child that must go first, and there is no first table. Deleting `photo_submissions` first fails on `voice_notes.submission_id`. Deleting `voice_notes` first fails on `instructions.voice_note_id`. Deleting `instructions` first fails on `photo_submissions.instruction_id`. No delete order works.

A second reordering trap is `ai_report_snapshots`, which references itself through `predecessor_id` (`db/schema.ts:756-758`). It does not need special handling, but it does need to be in the SQL at all, which it was not.

## Solution

### 1. The SQL: cut the nullable edge, then delete in child-first order

Steps 7-11 of `infra/azure/sql/reset-demo-data.sql` (lines 72-99), as they now read in the tree:

```sql
-- 7. Armed "Done with photo" intents and armed group /report intents. The former references
--    instructions; the latter only employees, but it is per-run state all the same.
DELETE FROM photo_completion_intents WHERE demo_session_id = :'session_id';
DELETE FROM report_intents WHERE demo_session_id = :'session_id';

-- 8. Photo Submissions sit inside a reference cycle: a team_report voice note points at its
--    submission (voice_notes.submission_id), the submission points at its task
--    (photo_submissions.instruction_id), and the task points back at the voice note it came
--    from (instructions.voice_note_id). No delete order satisfies all three, so the nullable
--    edge is cut first; the notes it belonged to are deleted two statements later anyway.
UPDATE voice_notes
SET submission_id = NULL, updated_at = now()
WHERE demo_session_id = :'session_id'
  AND submission_id IS NOT NULL;
DELETE FROM photo_submissions WHERE demo_session_id = :'session_id';

-- 9. Tasks. Covers both voice-derived instructions and materialized series occurrences.
DELETE FROM instructions WHERE demo_session_id = :'session_id';

-- 10. The notes themselves. Deleted outright rather than redacted through markPurged, which
--     leaves the row in place -- a reset wants the row gone, not blanked.
DELETE FROM voice_notes WHERE demo_session_id = :'session_id';

-- 11. End-of-day snapshots (no foreign key; its session column is named session_id rather
--     than demo_session_id) and AI Report snapshots (self-referencing predecessor chain,
--     which one statement over the whole session satisfies).
DELETE FROM report_snapshots WHERE session_id = :'session_id';
DELETE FROM ai_report_snapshots WHERE demo_session_id = :'session_id';
```

Order: `photo_completion_intents`, `report_intents`, the `UPDATE`, `photo_submissions`, `instructions`, `voice_notes`, `report_snapshots`, `ai_report_snapshots`.

### 2. The shell script: counts and blob prefixes

The dry-run and post-reset counts query, `counts_sql` at `infra/azure/reset-demo-data.sh:122-135`, now lists the four tables (lines 128-130 and 134):

```sql
union all select 'photo_completion_intents', count(*) from photo_completion_intents where demo_session_id = '...'
union all select 'report_intents', count(*) from report_intents where demo_session_id = '...'
union all select 'photo_submissions', count(*) from photo_submissions where demo_session_id = '...'
...
union all select 'ai_report_snapshots', count(*) from ai_report_snapshots where demo_session_id = '...';
```

Blob deletion now covers a third prefix. Group-origin Team Update photos are keyed under the `team-updates` blob prefix (then the session id) rather than `evidence`; the worker picks the prefix at `worker/voice-notes/attachment-downloader.ts:55`:

```ts
const prefix = origin === "group" ? "team-updates" : "evidence";
```

The script defines `team_updates_prefix="team-updates/$session_id/"` (`reset-demo-data.sh:163`), counts it in the dry run (`:164-168`), deletes it after commit (`:273`), and reports it (`:285`).

### 3. The test: seed every table the SQL touches, and seed the cycle

`TRANSACTIONAL_TABLES` in `tests/reset-demo-data.integration.test.ts:26-39` now includes `photo_completion_intents`, `report_intents`, `photo_submissions`, and `ai_report_snapshots`.

The `seed()` function (lines 132-163) inserts, per session:

- A task-linked `photo_submissions` row with `classification_authority = 'telegram_explicit'` and a `classification_telegram_message_id`, because `chk_photo_submissions_classification` (`db/schema.ts:447-454`) requires both `instruction_id` and that message id for that authority.
- A group-origin `photo_submissions` row with `classification_authority = 'team_update'`, `origin = 'group'`, and no `instruction_id` (the same CHECK forbids one for `team_update`).
- A `voice_notes` row with `purpose = 'team_report'` and `submission_id` pointing at the Team Update. Together with the instruction that points at the first voice note, this closes the cycle in the test database.
- One `photo_completion_intents` row and one `report_intents` row.
- Two `ai_report_snapshots` rows chained through `predecessor_id`. The first is `complete` with `display_document_json` and `completed_at`; the second is `failed` with `failure_code = 'provider_failed'`. `chk_ai_report_snapshots_lifecycle` (`db/schema.ts:794-821`) and `chk_ai_report_snapshots_failure_code` (`db/schema.ts:783-789`) reject any other shape.

The "other session untouched" assertion no longer hard-codes a count of one per table. It records each table's count for the other session before the reset (`tests/reset-demo-data.integration.test.ts:193-202`) and compares after (`:269-276`):

```ts
const otherSessionBefore = new Map<string, number>();

beforeAll(async () => {
  await seed(SESSION);
  await seed(OTHER_SESSION);
  for (const table of TRANSACTIONAL_TABLES) {
    otherSessionBefore.set(table, await count(table, `${sessionColumn(table)} = '${OTHER_SESSION}'`));
  }
  await runResetFor(SESSION);
}, 120_000);
...
  it("leaves another session's data completely untouched", async () => {
    for (const table of TRANSACTIONAL_TABLES) {
      const before = otherSessionBefore.get(table) ?? 0;
      expect(before).toBeGreaterThan(0);
      expect(await count(table, `${sessionColumn(table)} = '${OTHER_SESSION}'`)).toBe(before);
    }
    // The cycle-cutting UPDATE is scoped too: the other session's segment keeps its parent.
    expect(await count("voice_notes", `demo_session_id = '${OTHER_SESSION}' AND submission_id IS NOT NULL`)).toBe(1);
```

Result at the time of the fix: the file ran 21 tests, all passing; the full `npm run test:integration:postgres` run was 17 files, 293 tests, all passing. The live reset then succeeded: DELETE counts printed per statement, 4 evidence blobs and 10 team-update blobs removed.

## Why This Works

- **NO ACTION everywhere means order is the whole contract.** Nothing cascades, so each DELETE must run after every DELETE of its children. The SQL header says this (`reset-demo-data.sql:12-15`). A new child table that is not in the file is not "handled by default"; it blocks the parent's DELETE.
- **Cutting the nullable edge breaks the cycle.** `voice_notes.submission_id` is nullable (`db/schema.ts:70`). Setting it to NULL removes one edge from the cycle, after which `photo_submissions` → `instructions` → `voice_notes` is a plain chain and deletes in that order. The UPDATE is safe because those `voice_notes` rows are deleted two statements later; nothing reads the nulled column in between. The same technique was already used for `translation_corrections` in step 5 (`reset-demo-data.sql:56-65`), which is why the comment there calls out "the two nullable back-references are cleared rather than followed".
- **A self-reference needs no ordering.** `ai_report_snapshots.predecessor_id` points at rows in the same table. One `DELETE ... WHERE demo_session_id = :'session_id'` removes the whole chain in one statement, and PostgreSQL checks the constraint at statement end, so no row is ever left pointing at a deleted predecessor.
- **The test proves order only for what it seeds.** The test loads the real schema and runs the real SQL file, so a wrong order fails on a real constraint. But a constraint only fires when a referencing row exists. The old test was correct for the tables it knew about and silent about the rest. Adding the seeds made the missing statements fail the test the same way they failed production.
- **Count capture keeps the other-session assertion honest.** The seed now inserts two `photo_submissions` rows and two `ai_report_snapshots` rows per session. A hard-coded `toBe(1)` would have needed hand-editing every time the seed grew, and a wrong number would either fail for the wrong reason or pass by accident. Capturing the before-count and asserting `toBeGreaterThan(0)` plus equality is robust to any seed shape and still proves the reset touched nothing outside its session.

## Prevention

- **A migration that adds a session-scoped or FK-bearing table must update the reset in the same PR.** If a new table has `demo_session_id`, `session_id`, or a foreign key into `instructions`, `voice_notes`, `photo_submissions`, or `employees`, the same PR must: add a DELETE (or, for a nullable back-reference that must survive, an UPDATE) at the right position in `infra/azure/sql/reset-demo-data.sql`; add a line to `counts_sql` in `infra/azure/reset-demo-data.sh`; add the table to `TRANSACTIONAL_TABLES` and a seed row to `seed()` in `tests/reset-demo-data.integration.test.ts`. The bug happened because four migrations (0011, 0012, 0016, 0017) each skipped this.
- **Add a schema-coverage guard to the integration test.** Propose a test that queries `information_schema.columns` for every table in `public` with a column named `demo_session_id` or `session_id`, and asserts each table name appears in either `TRANSACTIONAL_TABLES`, a named `PRESERVED_TABLES` list (`voice_demo_sessions`, `task_series`, `translation_glossary_terms`, `translation_corrections`), or a named `OTHER_SESSION_COLUMN` list (`report_snapshots`). A new table then fails this test on the day its migration lands, before anyone runs the reset against production. Today `db/schema.ts` declares 19 tables, and 15 of them carry `demo_session_id`; the guard turns that list from something a reviewer must remember into something the test enforces.
- **Check the cycle before choosing an order.** When adding a FK-bearing table, grep `db/schema.ts` for `references(() =>` on the new table and on every table that references it. If the graph has a cycle, the fix is an UPDATE on the nullable edge, not a reordering. Reordering cannot solve a cycle under NO ACTION. The exception is a nullable column whose nullness a CHECK ties to another column, such as `voice_notes.reply_instruction_id` under `chk_voice_notes_reply_instruction` (migration 0024): it cannot be nulled, so delete the rows that carry it before their parent (`DELETE FROM voice_notes ... AND purpose = 'task_reply'` ahead of `DELETE FROM instructions`).
- **A new blob key prefix needs two things.** A `delete_blobs "<prefix>"` line plus a dry-run count in `reset-demo-data.sh`, and an Azure lifecycle rule scoped to `<container>/<prefix>` per the README section "Two retention windows in one container" (`infra/azure/README.md:147-162`). The `team-updates/` prefix had the lifecycle rule but not the reset line.
- **Read the CHECK constraints before writing fixtures.** `db/schema.ts` declares `chk_photo_submissions_classification` (`:447`), `chk_ai_report_snapshots_lifecycle` (`:794`), and `chk_ai_report_snapshots_failure_code` (`:783`). A seed that violates one fails at INSERT with a clear name, which is fast, but it is faster still to read the constraint first and write a valid row. A `complete` snapshot needs `display_document_json` and `completed_at` and no claim fields; a `failed` snapshot needs a `failure_code` from the listed set; a `telegram_explicit` submission needs both `instruction_id` and `classification_telegram_message_id`; a `team_update` submission must have no `instruction_id`.

## Related Issues

- PR #62, `ops(azure): pause the demo at zero cost with local backup and revival runbook`, branch `ops/pause-azure-demo`. Carries this fix alongside the pause runbook.
- `docs/solutions/workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md`. The parent pattern: a fixture authored to satisfy the checker instead of derived from the source of truth. This doc is another instance — the test seeded what the SQL listed, so the two agreed while the schema moved on.
- `docs/solutions/workflow-issues/min-replicas-zero-does-not-stop-a-container-app-without-scale-rules.md`. The first learning from the same pause run; the reset script's worker-stopped precondition (`reset-demo-data.sh:187-217`) depends on it.
- `infra/azure/README.md`, section "Resetting between runs" (line 268). Lists the tables and the three blob prefixes the reset now covers.
- `infra/azure/README.md`, section "Two retention windows in one container" (line 147). The lifecycle rule per prefix, including `team-updates/`.
- `CONCEPTS.md`, entry "Reset" (line 363). The domain definition: what a Reset removes and what it keeps.
