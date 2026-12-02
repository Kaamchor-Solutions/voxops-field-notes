---
title: Manual Azure deploys report success even when they change nothing
date: 2026-07-25
category: workflow-issues
module: azure-deployment
problem_type: workflow_issue
component: development_workflow
severity: high
applies_when:
  - "Tempted to run infra/azure/deploy-image.sh --apply by hand after a merge"
  - "Confirming whether a specific commit actually reached the deployed environment"
  - "Having to invent AZURE_CONTAINER_REGISTRY, AZURE_WEB_APP, AZURE_WORKER_APP, or AZURE_WEB_FQDN locally"
  - "Running infra/azure/migrate.sh --apply outside first-time bootstrap"
  - "Reading a green success line as evidence that state actually moved"
tags:
  - azure
  - container-apps
  - deployment
  - github-actions
  - idempotency
  - no-op-deploy
  - verification
---

# Manual Azure deploys report success even when they change nothing

## Context

After PR #13 merged, an operator ran `bash infra/azure/deploy-image.sh --apply` to "deploy merged
main to staging." It printed its success line and a passing health check. The environment did end up
running the right code — but not because of that command. CI had run the identical command against
the identical commit minutes earlier, so the run rolled nothing out: no new Container App revision,
no code change. (Not literally inert — the publish step still re-asserts the tag's lock flags — but
nothing that ships code.)

**The ownership fact was already documented.** The runbook's "Automatic deployment after bootstrap"
section in `infra/azure/README.md` says a push to `main`, including a merged pull request, publishes
the commit through ACR and deploys the resolved digest; `README.md:79` repeats it at top level. This
was a documentation-*discovery* failure, not a missing fact — so this learning deliberately does not
restate how CI deployment works. Read the runbook for that. What follows is only what those docs did
not cover.

Two structural things made the mistake easy and kept it invisible:

- The runbook presented its bootstrap phases as bare `bash infra/azure/<script> --apply` commands,
  with the CI-ownership statement *after* them under a separate heading. A reader working top-down
  met the manual commands first, and nothing in that block said they were bootstrap-only. (A warning
  before P0 was added when this learning was written; the discovery gap is what the rest of this doc
  is about.)
- `deploy-image.sh --help` describes an unconditional deploy and never mentions that CI runs it on
  every push to `main`.

## Guidance

**Verify effect, not exit code.** The script computes `worker_changed` and `web_changed`
(`infra/azure/deploy-image.sh:61-62`) and skips `az containerapp update` entirely when the current
image already equals the target (`:86-93`), so no new revision is created. It then prints,
unconditionally (`:106`):

```
web and worker deployed at <repository>@sha256:<digest>; health check passed
```

That line is byte-identical whether the run shipped new code, re-asserted existing state, or found a
healthy app still serving an older build. The health check passes in all three cases. Upstream,
`infra/azure/publish.sh:28-34` short-circuits and returns the existing digest without rebuilding when
the ACR tag already exists — documented as intended under "P6 — Publish the immutable image" in the
runbook, but it means the digest in that success line may be one CI produced.

So the exit code answers "did the command fail?", never "did anything change?" Capture the digest on
both sides, or compare timestamps (see Examples).

**Before deploying by hand, ask what already deploys.** Read the workflow triggers and the deploy
job's `if:`. If CI invokes the same script you were about to run, that script is CI's tool that you
*may* also run — not a manual tool CI happens to reuse. When you still need to intervene, prefer
re-running the workflow (`workflow_dispatch` is available) so there stays one deploy path, one audit
trail, and one set of credentials.

**Treat missing local config as a signal, not drift.** `deploy-image.sh` requires
`AZURE_CONTAINER_REGISTRY`, `AZURE_WEB_APP`, `AZURE_WORKER_APP`, and `AZURE_WEB_FQDN`, none of which
`.env.azure.example` defines — CI injects them from GitHub repo `vars` and sets
`AZURE_ENV_FILE: /does/not/exist` so nothing local can bleed in. Reconstructing those values off live
infrastructure is the moment to stop and ask who else supplies them. Repairing the gap does not make
the manual path correct; it removes the guardrail that was telling you something.

## Why This Matters

**A false green is worse than a red build.** Had CI *not* deployed — failed gate, expired OIDC,
queued run — the same command would still have printed success, because the publish step
short-circuits on any existing tag and the health check probes an app that is already up. The
operator would have had a success message for an environment running old code.

**Idempotence is a safety property, not an observability property.** Making a deploy safely
re-runnable is correct. Reporting a re-run identically to a real change discards the only evidence
that would have corrected the operator's mental model — so the redundant step gets repeated after
every future merge, each time carrying the side effects below.

**Manual runs widen the credential surface.** Running locally meant persisting registry and app names
into a local env file, and the adjacent manual step rotates a live database credential (below). CI
deliberately runs with no local env file at all.

## When to Apply

- **Any repo where the same deploy script runs from both CI and a developer machine.** The script in
  the tree reads as an invitation; the workflow file is what says who owns it. Check the workflow first.
- **Any idempotent deploy/publish step whose success output does not distinguish no-op from change** —
  `terraform apply` with no diff, `kubectl apply` printing `unchanged`, image pushes that dedupe on
  digest, package publishes that skip existing versions. If the output cannot tell you whether state
  moved, do not use it as evidence that it did.
- **Any post-deploy assertion that checks a proxy rather than the thing you changed** — table exists
  rather than migration applied, process running rather than new build serving, health `200` rather
  than new code path reachable. All of these pass on the old state.
- **Right after a merge, when you want to "make sure it went out."** That is exactly when CI is
  mid-flight and a manual run is both most tempting and most likely to be a no-op.

## Examples

Establish ownership and check whether CI already ran, before touching anything:

```bash
rg -n 'deploy-image\.sh' .github/workflows/          # who invokes the script
gh run list --workflow=deploy-production.yml --branch=main --limit=5
```

If you have established that you should be running the deploy by hand at all — the checks above said
CI is not going to do it, and you are not just double-tapping a merge — prove the run changed
something rather than trusting the message:

```bash
before=$(az containerapp show -g "$AZURE_RESOURCE_GROUP" -n "$AZURE_WEB_APP" \
  --query 'properties.template.containers[0].image' -o tsv)

bash infra/azure/deploy-image.sh --apply

after=$(az containerapp show -g "$AZURE_RESOURCE_GROUP" -n "$AZURE_WEB_APP" \
  --query 'properties.template.containers[0].image' -o tsv)

[[ "$before" == "$after" ]] && echo "NO-OP: already at $after" || echo "CHANGED: $before -> $after"
```

This is the same comparison the script already performs internally at `:86-93`; the wrapper only
surfaces the answer it declines to print. Alternatively, compare the ACR manifest `createdTime` and
the Container App revision activation time against the merge commit time — if both land minutes after
the merge and before your command, CI did the work.

## Secondary: `migrate.sh --apply` is not only a migration runner

Read `infra/azure/migrate.sh` end to end before running it. One `--apply` also:

- opens a Postgres firewall rule for `AZURE_MIGRATION_CLIENT_IP`, removed by an `EXIT` trap that
  *warns* rather than fails if removal does not succeed;
- applies **every** pending migration via `drizzle-kit migrate`, not the one you have in mind, and
  does not enumerate what it applied;
- re-asserts the runtime role's grants and **resets its password** from `POSTGRES_RUNTIME_PASSWORD`
  (the `CREATE ROLE` is guarded by `IF NOT EXISTS`; the password reset is not), then writes the
  connection string to Key Vault. A migration run is therefore also a live credential rotation — a
  fact the runbook did not mention where it describes the script, and which was added to P7 alongside
  this learning.

**The post-check is weaker than its failure message implies.** `assert_postgres_migrated`
(`infra/azure/lib.sh:73-84`) asserts only that the long-standing `voice_notes` table exists, then
fails with "PostgreSQL migration is not current." It passes on a database many migrations behind.
Confirming a specific new column landed requires a separate query against `information_schema.columns`
or `drizzle.__drizzle_migrations`.

**A stale prerequisite fails silently.** `AZURE_MIGRATION_CLIENT_IP` is format-validated but not
freshness-validated, so a well-formed address from a previous network opens the firewall for the wrong
host and the connection stalls. The runbook already warns about this under P7 and in its
troubleshooting table; re-derive the value immediately before every run rather than trusting what is
in the env file.

## Related

- `infra/azure/README.md` — the deployment runbook and the authoritative statement of CI ownership
  ("Automatic deployment after bootstrap"), publish idempotence (P6), `workflow_dispatch` recovery,
  and the rotating-IP warning (P7). This learning defers to it rather than restating it. Cited by
  section rather than line number deliberately: that file is edited often enough that line citations
  go stale, as they did while this doc was being written.
- `README.md:79` — the same ownership fact at top level.
- `.github/workflows/deploy-production.yml` — the mechanism: `push: branches: [main]` runs the deploy
  job, which invokes `deploy-image.sh --apply` with the commit SHA as the image tag.
- `infra/azure/deploy-image.sh:61-106` and `infra/azure/publish.sh:28-34` — where the no-op is decided
  and where the indistinguishable success message is printed.
