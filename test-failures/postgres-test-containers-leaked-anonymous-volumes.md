---
title: "PostgreSQL test containers leaked anonymous Docker volumes"
date: 2026-11-04
category: test-failures
module: postgres-test-database
problem_type: resource_leak
component: testing_framework
severity: high
root_cause: incomplete_cleanup
resolution_type: code_fix
applies_when:
  - "Integration tests create disposable PostgreSQL Docker containers"
  - "Docker reports many unused anonymous volumes or a development server runs out of disk"
tags: [docker, postgres, integration-tests, disk-space, cleanup]
---

# PostgreSQL test containers leaked anonymous Docker volumes

## Evidence and cause

The development server reached 100% filesystem usage. An administrator scan found
about 100 GiB under Docker and containerd. Docker reported 1,581 volumes occupying
76.07 GB, with 75.09 GB reclaimable. A sampled unused anonymous volume contained a
PostgreSQL data directory. The historical volumes have no project labels, so their
individual origins cannot all be established.

The VoxOps helper launched PostgreSQL with `docker run --rm`, then explicitly
removed the running container using `docker rm --force`. A disposable reproduction
on Docker 29.1.3 confirmed that this sequence removed the container but retained
its anonymous volume. Automatic removal on container exit is not a substitute for
requesting volume removal during explicit teardown.

Additional failure paths left running containers behind: readiness or migration
failure occurred before the caller received a database handle, and a rejected
connection close prevented container removal. The Docker helper also swallowed
all removal failures.

## Fix

- `tests/helpers/docker.ts` explicitly uses `docker rm --force --volumes`. Only
  an already absent container is treated as successful cleanup; other errors propagate.
- `tests/helpers/postgres-test-database.ts` shares initialization cleanup across
  ordinary startup, migration-specific startup, and externally supplied connections.
  Failed readiness, migration, or handle construction releases owned resources.
- Connection shutdown and container removal are both attempted. If both fail,
  an `AggregateError` preserves both errors. Setup and cleanup failures are also
  preserved together.
- `PG_TEST_URL` still uses the supplied database and never removes a Docker
  container. No database schema, application behavior, or deployment configuration changes.
- The PostgreSQL integration command includes a real lifecycle regression test
  that records the anonymous volume and verifies its absence after normal teardown
  and failed setup.

## Validation

The new regression tests failed against the original code for the expected reasons:
normal teardown retained a volume, failed setup retained a container, connection-close
failure skipped container removal, and removal errors were hidden.

After the fix:

- `npm run typecheck` and `npm run lint` passed.
- `npm run test:unit`: 1,596 tests passed.
- `npm run test:integration:postgres -- --maxWorkers=2`: 529 tests passed.
- `npm run test:integration:worker -- --maxWorkers=2`: 12 tests passed.
- Docker volume inventory was 1,583 before and after the integration suites:
  zero new volumes remained. The three pre-existing test containers were untouched.

Two CLI subprocess tests initially failed inside the agent sandbox and passed
outside it; the full unit suite passed outside the sandbox as well.

## Existing storage and interrupted runs

This fix prevents the reproduced leak; it does not prune existing volumes.
`SIGKILL`, host crashes, or forcibly terminated test runners can still bypass teardown
while PostgreSQL continues running. Inspect old test containers and confirm their
owning test runs have ended before removing them with `docker rm --force --volumes`.
Never select development or production containers for this operation.

For a one-time storage audit, use `sudo docker system df -v` and
`sudo docker volume ls --filter dangling=true`. Inspect candidate volumes and retain
or back up any database data that matters. Prefer removing a reviewed list with
`sudo docker volume rm VOLUME_NAME`; Docker refuses volumes still referenced by a container.

On current Docker versions, `sudo docker volume prune` removes all unused anonymous
local volumes, including those from other projects. Use it only after deciding those
databases are disposable. Do not add `--all`: that also includes unused named volumes.
Do not delete files directly from `/var/lib/docker` or `/var/lib/containerd`.

## References

- [Docker container removal](https://docs.docker.com/reference/cli/docker/container/rm/)
- [Docker volume pruning](https://docs.docker.com/reference/cli/docker/volume/prune/)
