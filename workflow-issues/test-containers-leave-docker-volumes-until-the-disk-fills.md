---
title: Test containers leave Docker volumes behind until the disk fills
date: 2026-11-04
category: workflow-issues
module: testing
problem_type: developer_experience
component: testing_framework
symptoms:
  - "`ENOSPC: no space left on device` during `npm run test:integration:postgres`"
  - "Files that were being written become 0 bytes, including tracked files such as `package.json`"
  - "`docker volume ls -q -f dangling=true` lists more than a thousand volumes"
root_cause: incomplete_setup
resolution_type: code_fix
severity: high
tags:
  - docker
  - disk
  - postgres-tests
---

# Test containers leave Docker volumes behind until the disk fills

## Problem

`tests/helpers/docker.ts` removes each test database with `docker rm --force <name>`. The Postgres
image declares a volume, and `docker rm` without `--volumes` leaves that volume on disk. One full run
of the Postgres suite leaves about 36 volumes. On 2026-11-04 about 1,570 unused volumes held about
75 GB. The disk reached 0 bytes free during a test run, and six files that were being written became
0 bytes.

## Status

The fix is applied: `removeContainer` now explicitly removes anonymous volumes:

```ts
docker(["rm", "--force", "--volumes", name]);
```

Failed PostgreSQL setup also releases owned resources, and cleanup errors are reported.
See [the implementation and validation record](../test-failures/postgres-test-containers-leaked-anonymous-volumes.md).

On current Docker versions, `docker volume prune` removes unused anonymous local volumes
across the host. Confirm that no project needs their data first. Do not add `--all`,
which also includes unused named volumes. The fix does not prune existing volumes.

## If it happens again

1. Run `git status` and look for 0-byte files. `git checkout` restores a tracked file. Rewrite an
   untracked file from the session.
2. Delete only the volumes your own run made. Compare `docker volume ls -q -f dangling=true` before
   and after the run.
3. Write repair edits to a temp file, then `fsync` and rename, so a second failure cannot empty the
   file again.
