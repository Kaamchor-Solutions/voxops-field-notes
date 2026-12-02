---
title: Two open branches can claim one Drizzle migration number, and a rename can lose a migration
date: 2026-11-04
category: workflow-issues
module: azure-deployment
problem_type: database_issue
component: persistence
symptoms:
  - "`git rebase origin/main` reports `AA drizzle/postgres/meta/0038_snapshot.json` and a conflict in `meta/_journal.json`"
  - "Two migration files share one number, such as `0038_shared_task_owners.sql` and `0038_network_tickets.sql`"
root_cause: missing_workflow_step
resolution_type: workflow_improvement
severity: high
tags:
  - drizzle
  - migrations
  - rebase
  - parallel-work
---

# Two open branches can claim one Drizzle migration number, and a rename can lose a migration

## Problem

Migration numbers are given per branch. Two branches that start from the same journal both take the
next number, and neither CI run sees the other. PR #111 landed `0038_shared_task_owners` while this
work held `0038_network_tickets`.

## Why a rename is not enough

Drizzle does not compare names. It applies a migration only when its journal `when` is newer than the
newest `created_at` in the database (`drizzle-orm/pg-core/dialect.js`). It gives no warning for a skip.
A file that is renumbered but keeps an older `when` than a migration already applied is skipped. The
watermark check compares tags only, so `migrate.sh` can then record a schema that production does not
have. Preflight is the first thing that fails.

## Solution

The branch that lands second regenerates its migration on top of `main`:

```bash
git checkout --ours -- drizzle/postgres/meta/0038_snapshot.json drizzle/postgres/meta/_journal.json
git rm -f drizzle/postgres/0038_network_tickets.sql
npx drizzle-kit generate --name network_tickets
```

During a rebase, `--ours` is `main`. Generate gives the next number, a snapshot built on the other
branch's tables, and a new `when`. Then diff the new SQL against the old file. It must be identical
unless the two branches touch the same table.

Then fix what the merge did not flag:

- Comments and test names that quote the old number.
- Config fixtures in test files the other branch added. `tsc` finds them.
- Positional reads, such as the preflight route's `Promise.all`.
- Any step the two features now share in one transaction. Add a test for that step.

## Prevention

Before you merge a migration, run `git fetch` and look for the same number on other branches:

```bash
for b in $(git for-each-ref --format='%(refname)' refs/remotes/origin); do
  git ls-tree --name-only "$b" drizzle/postgres/ | grep "/0038" | sed "s|^|$b: |"
done
```

## Related

- `docs/solutions/workflow-issues/psql-tls-failure-on-windows-leaves-a-partial-migration.md`
- `docs/solutions/architecture-patterns/show-another-apps-queue-without-making-tasks.md`
