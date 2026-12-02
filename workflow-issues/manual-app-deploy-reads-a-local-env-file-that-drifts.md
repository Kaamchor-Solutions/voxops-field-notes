---
title: A manual app deploy reads a local env file that drifts from the live stack
date: 2026-10-12
category: workflow-issues
module: deployment
problem_type: workflow_issue
component: infrastructure
applies_when:
  - "Running infra/azure/deploy.sh --what-if or --apply --apps by hand, outside CI, for a config change such as a new app setting."
  - "Any merge to main has been deployed by CI since the local env file was last edited, because CI does not write that file."
symptoms:
  - "deploy.sh --what-if --apps failed with InvalidDeploymentLocation: the deployment already exists in a different location, because the env file still named the region the stack was first built in."
  - "The env file pinned AZURE_IMAGE_REFERENCE to an older digest than the one CI had just deployed, so an app-only deploy from it would have rolled the apps back."
  - "The env file's AZURE_WEB_FQDN still named an address in the old region, so post-deploy checks would have been pointed at a host that does not exist."
root_cause: config_error
tags:
  - deploy-drift
  - env-file
  - manual-deploy
  - ci-owns-deployment
---

# A manual app deploy reads a local env file that drifts from the live stack

## Context

After PR #68 merged, CI deployed the new image. The admin setting still had to be applied with a manual P8 app deploy, because it is a configuration change and not a merge. That deploy reads `.env.azure.local`, which is a local, gitignored file. CI never writes it.

The file had been filled in when the stack was first built. Its region, web address and image digest all described an earlier deployment. Nothing signalled this until the dry run.

## Guidance

Before any manual `deploy.sh` run, bring the env file to the live state. Take the three values from Azure, not from memory:

```bash
az group show -n "$AZURE_RESOURCE_GROUP" --query location -o tsv        # AZURE_LOCATION
az containerapp show -g "$AZURE_RESOURCE_GROUP" -n "$WEB_APP" \
  --query properties.template.containers[0].image -o tsv               # AZURE_IMAGE_REFERENCE (digest)
az containerapp show -g "$AZURE_RESOURCE_GROUP" -n "$WEB_APP" \
  --query properties.configuration.ingress.fqdn -o tsv                 # AZURE_WEB_FQDN
```

Then check that the secrets in the file match Key Vault, which is the same gate `backup.sh --check` enforces:

```bash
bash infra/azure/backup.sh --check   # must print: Key Vault agrees with ... for all 8 secrets
```

Only then run `deploy.sh --what-if --apps` and read the diff.

## Why This Matters

`--what-if` caught the region error before anything changed, which is the cheap failure. A stale digest would not show up as a failure at the what-if step. An app deploy from that file would point the apps back at an older image, and the diff would show it only as one more image change among the others. The deploy script also prints success for an unchanged stack, so a run that did nothing can look like a clean run.

The remaining drift is in the file's Windows-only line (`POSTGRES_SSL_ROOT_CERT`, set with `cygpath`). On Linux, sourcing that file fails, so `backup.sh --check` cannot run until the line is removed. Keep a Linux copy for the infra scripts, and do not treat the NTFS copy as the source of truth.

## When to Apply

- Any manual `deploy.sh` run for a config change, rollback, or re-size.
- Any time the time between the last edit to the env file and now spans a CI deploy.
- Before reading a what-if diff as meaningful. A diff against a stale location or digest mixes real changes with drift.

## Examples

The first what-if after the admin merge failed on region. With the file corrected, the same command ran and listed the intended settings change (the admin variable on the web app), alongside Azure default noise: properties Azure fills in, and identity references that resolve only at deploy time.

The env file holds credentials. Check its secrets with `backup.sh --check` rather than printing or reading them into a session.

## Related

- CLAUDE.md, "CI owns deployment": a push to `main` deploys the commit. A manual run is a no-op against an already-deployed commit and still prints success.
- [Revived demo ran at production size and CI does not resize](revived-demo-ran-at-production-size-and-ci-does-not-resize.md): the same gap, for sizes instead of the image digest.
- PR #68 (admin role and dashboard-managed access) and the P8 rollout in `infra/azure/README.md`.
