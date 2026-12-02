---
title: "A psql TLS failure on Windows leaves a partially applied migration"
date: 2026-08-16
category: workflow-issues
module: azure-deployment
problem_type: workflow_issue
component: development_workflow
severity: high
root_cause: config_error
resolution_type: tooling_addition
applies_when:
  - "Running infra/azure/migrate.sh --apply from a machine whose psql is not the Linux or CI build"
  - "Adding an infra/azure script that builds a psql conninfo with sslmode=verify-full sslrootcert=system"
  - "Deciding whether a script that failed partway through left the database unchanged"
  - "Pointing libpq at a CA bundle whose path contains spaces"
  - "Adding a step to migrate.sh, and choosing whether it belongs before or after drizzle-kit"
symptoms:
  - "`psql: error: ... failed: SSL error: certificate verify failed` from migrate.sh --apply, with the identical conninfo working on Linux and in CI"
  - "The failure lands on the role-grant psql call, *after* `drizzle-kit migrate` has already printed success"
  - "The schema has moved while the voxops_app grants, the Key Vault databaseUrl, the post-check, and the production-schema.json watermark have not"
  - "Nothing in the output distinguishes that half-applied state from a run that changed nothing"
tags:
  - windows-dev
  - psql
  - libpq
  - sslrootcert
  - verify-full
  - partial-migration
  - azure-postgres
  - idempotency
related_components:
  - tooling
  - persistence
---

# A psql TLS failure on Windows leaves a partially applied migration

## Context

`bash infra/azure/migrate.sh --apply`, run from Git Bash on Windows against the demo PostgreSQL
server. `npx drizzle-kit migrate` succeeded and the schema migration was applied. The very next
step — the `psql` call that creates and grants the restricted `voxops_app` role — died:

```
psql: error: connection to server at "<server>.postgres.database.azure.com" ... failed:
SSL error: certificate verify failed
```

The script runs under `set -Eeuo pipefail`, so it aborted there. What survived the run was the
dangerous half: the schema had moved, while the `voxops_app` grants and password, the Key Vault
`databaseUrl` write, `assert_postgres_migrated`, and `record_schema_watermark` were all skipped.

**The failure mode is a partial success that reads as a total failure.** An operator seeing a red
exit and a TLS error has every reason to conclude nothing happened — the error is about
*connecting*, which sounds like a precondition, not a mutation. The database disagrees.

The cause is one conninfo token. Both `migrate.sh` and `assert_postgres_migrated` in
`infra/azure/lib.sh` built their connection with `sslmode=verify-full sslrootcert=system`.
`sslrootcert=system` asks libpq to resolve the operating system trust store, which the native
Windows PostgreSQL build (`C:\Program Files\PostgreSQL\17\bin\psql`) does not do here. On Linux and
in CI the same string is correct, which is exactly why it survived review.

## Guidance

**Make the trust root configurable; never make the verification weaker.** The fix is
`resolve_postgres_tls` in `infra/azure/lib.sh`. With `POSTGRES_SSL_ROOT_CERT` unset it emits
`sslmode=verify-full sslrootcert=system`, byte-identical to the previous behaviour, so Linux and CI
are untouched. With it set, it exports `PGSSLROOTCERT` and emits bare `sslmode=verify-full`. Both
branches verify the peer. The override moves *where* trust comes from, and nothing else — the
temptation when a TLS handshake blocks a deploy is to drop to `sslmode=require`, which silently
turns off peer verification (see below for why that is not hypothetical in this repo).

```bash
# .env.azure.local, on Windows only. load_environment sources this file, so the value is
# parsed by bash and has to be quoted -- see the third trap below.
POSTGRES_SSL_ROOT_CERT="$(cygpath -w /usr/ssl/certs/ca-bundle.crt)"
```

**A native binary needs a native path.** Two traps sit between "I have a CA bundle" and a working
connection, and both cost a round of diagnosis:

- Passing the msys path `/usr/ssl/certs/ca-bundle.crt` fails. `psql` here is a native Windows
  executable, not an msys one, so it never sees the msys mount table. The path must be converted:
  `$(cygpath -w /usr/ssl/certs/ca-bundle.crt)`.
- Putting the *converted* path inline in the conninfo string fails too, with
  `missing "=" after "Files\Git\..."`. Windows paths contain spaces, and libpq's keyword/value
  syntax splits on whitespace with no way to quote past it. This is why the helper exports
  `PGSSLROOTCERT` instead of interpolating `sslrootcert=<path>` — the environment variable is the
  only channel that carries a spaced path intact.
- Setting it **unquoted** in `.env.azure.local` fails a third way, and silently. `load_environment`
  sources that file under `set -a`, so bash parses the value: an unquoted `D:\Program Files\...`
  consumes every backslash as an escape and then splits on the space, so the assignment takes only
  `D:Program` and bash tries to run `Files\Git\...` as a command. The variable ends up empty, empty
  is indistinguishable from unset, `resolve_postgres_tls` takes the default branch, and the run
  fails with the original `certificate verify failed` — the exact error the variable was set to
  prevent. Quote it, and prefer the command-substitution form so the value follows the Git install
  rather than hard-coding a drive letter.

**On Windows there is an earlier wall, and it looks nothing like this one.** Before any of the TLS
code is reached, the script has to parse at all. `core.autocrlf=true` with no `.gitattributes` gives
a CRLF working tree, and the index staying clean hides it — `git status` is empty while the file on
disk is unrunnable. It then fails *asymmetrically*: Git for Windows' bash tolerates a trailing CR,
so `bash -n` and the whole test suite pass, while WSL bash does not — and a bare `bash` typed at
PowerShell resolves to the WSL stub in `System32` before Git's `usr/bin/bash.exe`. The result is
`set: pipefail\r: invalid option name`, printed through a carriage return that overwrites the front
of its own message, so what reaches the terminal is the garbled `: invalid option nameh: line 2:`.
`.gitattributes` now pins `*.sh`, `.env.azure.example`, and `Dockerfile` to `eol=lf`. Diagnose this
one first: it presents at line 2, before anything in this note applies.

**Validate the override before anything mutates, not at first use.** `resolve_postgres_tls` checks
`[[ -r "$POSTGRES_SSL_ROOT_CERT" ]]` and dies with the `cygpath` hint. That check has to live in the
helper rather than at the psql call, because in `migrate.sh` the first call that exercises the TLS
setting runs *after* `drizzle-kit`. A mistyped bundle path would otherwise reproduce the exact
partial application the override exists to prevent — with a friendlier error message.

**Order steps so the fragile check happens before the irreversible one.** The deeper defect was
never the conninfo. It was that every psql step in `migrate.sh` — role grants, post-check — ran
*after* the schema mutation, so the entire class of connection-level problems (unverifiable TLS
chain, stale `AZURE_MIGRATION_CLIENT_IP`, rotated ISP address) could only be discovered once the
database had already moved. `migrate.sh` now runs a `select 1;` over the resolved conninfo
immediately after opening the firewall rule and before `drizzle-kit`. It costs one round trip and
converts that whole class from partial application into a clean no-op abort.

**A partial-state warning must track progress, not a single boolean.** The first version of the
`EXIT` trap flipped one `schema_migrated` flag and then listed all four remaining steps as
outstanding. That is a lie for any failure after the role block: `ALTER ROLE voxops_app PASSWORD` has
already rotated a live credential by then. Telling an operator the password was *not* rotated points
them away from the reason their apps are failing to authenticate. The trap now carries a
`migrate_stage` marker (`preflight` → `schema` → `role` → `secret` → `done`) and reports only what
that stage actually proves.

### What didn't work

- **Trusting `/api/health` or the script's exit code to characterise the damage.** Neither says
  anything about how far the run got. Only the script itself knows, which is why the knowledge had
  to be encoded in the trap.
- **Reaching for `sslmode=require` to get unblocked.** It connects, which makes it look like a fix.
  It also disables peer verification, converting an operator-privileged administrative connection
  into an unauthenticated-peer one to dodge a client configuration problem.

## Why This Matters

**Cross-platform TLS defaults fail asymmetrically, and the asymmetry favours the reviewer.**
`sslrootcert=system` is correct on Linux, correct in CI, and correct in every test this repo runs.
Nothing in the test suite could have caught it, because the suite never opens a real TLS connection
— it drives the scripts through `spawnSync` with fake `az`/`git`/`curl` binaries on `PATH`. The
failure is reachable only from a developer machine whose libpq differs from CI's, which is precisely
the population least likely to be represented in a green board.

**"Idempotent" and "safe to have failed halfway" are different claims.** Every step in `migrate.sh`
is genuinely idempotent, so a re-run does complete the remainder correctly. But idempotence is a
property of the *recovery*, not of the *interrupted state*, and nothing in the script said so. The
operator's question at 2am is not "can I re-run this?" — it is "what is true about the database
right now?" A script that mutates in stages owes an answer to the second question.

**The TLS posture here is asymmetric on purpose, and the runbook overstated it.** Auditing this
surfaced that `infra/azure/README.md` claimed P7 "applies the checked-in Drizzle migrations over
verified TLS." It does not. `drizzle-kit` connects through `postgres_url`, which uses
`sslmode=require`; postgres.js maps `require`/`allow`/`prefer` to `rejectUnauthorized: false` and
only verifies on `verify-full` (`node_modules/postgres/src/connection.js`, in the `tls.connect`
options). So the one step that sentence named was the one step not running verified TLS — the psql
steps around it were. The sentence was corrected rather than the connection string: hardening the
runtime `DATABASE_URL` is a real production behaviour change, unrelated to this bug, and does not
belong in a Windows compatibility fix.

**What this does and does not generalize to.** It generalizes to any shared shell library whose
connection strings are written once against the CI platform and then inherited by every script. It
does not generalize to the application's own database connections: postgres.js runs TLS on Node's
bundled CA set, which is identical on both platforms, and it reads no `PGSSL*` variables at all
(so the exported `PGSSLROOTCERT` is inert for the `drizzle-kit` child, which is what makes the early
call site safe). `POSTGRES_SSL_ROOT_CERT` is deliberately scoped to psql/libpq.

## When to Apply

- **Any script that mutates state and then verifies it over a separate client.** Ask which
  connection is more likely to break, and whether it can be exercised before the mutation. If the
  verifying client only ever runs afterwards, its failures are silently upgraded to partial-state
  failures.
- **Any conninfo, URL, or path assembled in a shell script that will run on more than one OS.** The
  space-in-path and native-vs-msys-path traps here are generic to every Windows/Git Bash tool that
  shells out to a native binary.
- **Any `EXIT`/`finally` handler that reports what did or did not happen.** Check that each claim is
  actually implied by the flags it reads. A single boolean can only ever describe one boundary.
- **Whenever an infrastructure doc asserts a security property in passing** ("over verified TLS",
  "authenticated", "encrypted at rest"). Trace it to the code path it names. This one had been wrong
  since the sentence was written.

## Examples

Reproducing the diagnosis, and the two traps in order:

```bash
# 1. Fails: libpq cannot resolve the OS trust store in this build.
psql "host=$h port=5432 dbname=voxops user=$u sslmode=verify-full sslrootcert=system"
# psql: error: ... SSL error: certificate verify failed

# 2. Still fails: psql is a native Windows binary and cannot read an msys path.
PGSSLROOTCERT=/usr/ssl/certs/ca-bundle.crt psql "host=$h ... sslmode=verify-full"

# 3. Still fails: the converted path has a space, and conninfo cannot quote past it.
psql "host=$h ... sslmode=verify-full sslrootcert=$(cygpath -w /usr/ssl/certs/ca-bundle.crt)"
# missing "=" after "Files\Git\usr\ssl\certs\ca-bundle.crt" in connection info string

# 4. Works. The env var carries the spaced native path intact; verification stays verify-full.
export PGSSLROOTCERT="$(cygpath -w /usr/ssl/certs/ca-bundle.crt)"
psql "host=$h port=5432 dbname=voxops user=$u sslmode=verify-full"
```

Establishing what a failed run actually left behind, before re-running anything. Do this while the
firewall rule is still open, or re-open it — and note that `assert_postgres_migrated` only proves
`voice_notes` exists, so it cannot answer this:

```bash
# Did the schema move? Compare against the journal's newest tag.
jq -r '.entries | sort_by(.idx) | last | .tag' drizzle/postgres/meta/_journal.json
psql "$conninfo" -tAc "select count(*) from information_schema.columns
  where table_name = '<table the migration touched>' and column_name = '<new column>';"

# Was the credential rotated? A successful login on the new password says yes.
PGPASSWORD="$POSTGRES_RUNTIME_PASSWORD" psql "host=$h ... user=voxops_app" -tAc 'select 1;'

# Does Key Vault still publish the previous one?
az keyvault secret show --vault-name "$vault" --name database-url --query attributes.updated -o tsv
```

Verification of the change itself: `npx vitest run tests/azure-infra.test.ts` (38 passing, including
three new cases covering the default branch, the spaced-path override, and the unreadable-bundle
refusal), plus `npm run lint`, `npm run typecheck`, and `bash -n` over all three edited scripts. The
production migration path was not re-run as part of this work.

## Related

- [manual-deploys-report-success-when-nothing-changed](./manual-deploys-report-success-when-nothing-changed.md)
  — the same script, and the entry this one extends. Its "Secondary: `migrate.sh --apply` is not only
  a migration runner" section already documented the credential rotation and the weak post-check;
  this entry adds what happens when the run stops *between* those steps.
- [which-bash-you-spawn-decides-which-tools-the-script-finds](../test-failures/which-bash-you-spawn-decides-which-tools-the-script-finds.md)
  — the other Windows-versus-infra-scripts learning, and the reason `tests/azure-infra.test.ts` can
  source `lib.sh` at all. Same class of defect: a tool that resolves differently off-CI.
- `infra/azure/lib.sh` — `resolve_postgres_tls` (the override and its readability guard) and
  `assert_postgres_migrated` (one of the three converted call sites).
- `infra/azure/migrate.sh` — the connectivity check before `drizzle-kit`, the `migrate_stage` marker,
  and the `EXIT` trap that reports partial application.
- `infra/azure/README.md` — P0 prerequisites (Windows support), the P2 environment table
  (`POSTGRES_SSL_ROOT_CERT`), P7 (the corrected TLS-posture paragraph and the partial-application
  warning), and the troubleshooting table.
- `.env.azure.example` — the tracked template operators copy. The variable is documented there
  because `load_environment` sources `.env.azure.local`, which is the only route by which it reaches
  the scripts short of a manual export.

Merge state: this note lands together with the change it describes; unmerged as of this writing.
