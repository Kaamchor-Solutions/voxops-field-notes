---
title: A revived demo ran always-on at full size, and CI does not apply container size changes
date: 2026-10-12
category: workflow-issues
module: azure-deployment
problem_type: workflow_issue
component: infrastructure
severity: medium
applies_when:
  - "The Azure bill rises after a paused demo is revived"
  - "Changing a Container App's CPU or memory in infra/azure/modules/apps.bicep"
  - "Deciding whether a merged bicep change has reached the running apps"
symptoms:
  - "Azure cost alert after the 9 Oct revival. The voxops resource group billed about INR 70 a day on 9 and 10 Oct, against zero while paused."
  - "The merged bicep size change (PR #65) did not change the running apps, because the CI deploy only sets the image."
root_cause: config_error
resolution_type: config_change
tags:
  - azure
  - cost
  - container-apps
  - bicep
  - rightsizing
  - cost-management
  - always-on
  - min-replicas
---

# A revived demo ran always-on at full size, and CI does not apply container size changes

## Context

The voxops demo was paused on 22 Sep and revived on 9 Oct. Both container apps came back at the template size, 0.5 vCPU and 1 GiB each, with `minReplicas: 1` and `maxReplicas: 1`. That is an always-on replica for each app.

Cost Management data for the demo's resource group (INR per day):

| Period | Daily cost |
|---|---|
| 10–21 Sep (running, before the pause) | about 141 |
| 23 Sep–7 Oct (paused) | 0 |
| 9 and 10 Oct (revived) | about 70–73 |

Container App charges for 9 and 10 Oct had not yet posted when the data was read. The 9–10 Oct breakdown showed PostgreSQL compute at about 87 per two days, PostgreSQL storage at about 25, and Container Registry at about 32. These are measured values.

Resource metrics from 9 Oct to 12 Oct showed the apps were far below their allocation:

| App | Peak CPU | Peak memory | Allocated |
|---|---|---|---|
| web | about 0.008 vCPU | 312 MiB | 0.5 vCPU, 1 GiB |
| worker | about 0.010 vCPU | 181 MiB | 0.5 vCPU, 1 GiB |

## Guidance

**1. Read the cost by resource and meter before changing anything.** Query the Cost Management `ActualCost` API for the date range, grouped by `ResourceGroupName`, `ResourceId`, and `Meter`:

```bash
az rest --method post \
  --url "https://management.azure.com/subscriptions/$SUB/providers/Microsoft.CostManagement/query?api-version=2023-11-01" \
  --body @query.json
```

The API returns HTTP 429 when queries are sent close together. Wait 30 seconds and retry. Meter names separate idle from active usage (for example `Standard vCPU Idle Usage`), so an always-on replica shows up as idle cost.

**2. Size the apps from measured use, then change the template.** `infra/azure/modules/apps.bicep` now sets both apps to `cpu: json('0.25')`, `memory: '0.5Gi'` (lines 104 and 187). `minReplicas` and `maxReplicas` stay at 1 (lines 115 and 190).

**3. Apply the change to the running apps.** The CI deploy does not do this. `infra/azure/deploy-image.sh` only runs `az containerapp update --image` (lines 151 and 155), so the bicep size reaches the live apps only when `deploy.sh --apply --apps` runs, or the apps are updated by hand. A plain `deploy.sh --apply` leaves the apps alone:

```bash
az containerapp update -g "$AZURE_RESOURCE_GROUP" -n "$WORKER_APP" --cpu 0.25 --memory 0.5Gi
az containerapp update -g "$AZURE_RESOURCE_GROUP" -n "$WEB_APP" --cpu 0.25 --memory 0.5Gi
```

Update the worker first. Each update creates a new revision, and both were healthy after the update. The preflight database check (`checks.bindings.postgres.ok`) still passed.

**4. Confirm the live size, not the repo.** After any deploy, read the running template:

```bash
az containerapp show -g "$AZURE_RESOURCE_GROUP" -n "$WEB_APP" \
  --query "properties.template.containers[0].resources"
```

After PR #65 merged and deployed, both apps still showed `0.25` and `0.5Gi`. The deploy did not change the size back.

## Why This Matters

A merged bicep change looks like a finished fix, but nothing changed in the running environment until the apps were updated. Without a live check, the cost stays high while the repo says it is fixed. The bill has separate idle-usage meters, so an always-on replica keeps billing when it is not doing work. Here the measured peak use was about 2% of the allocated CPU or less.

## When to Apply

- A cost alert follows a revival, a reactivation, or a scale change.
- Any change to CPU, memory, or replica counts in `apps.bicep`, before and after merge.
- A decision about whether to keep an app always-on. `minReplicas: 1` is the reason these apps bill while idle. Scaling the web app to zero would save more, at the cost of a delay on the first request after an idle period. This was not done.

## Examples

**Attribution before action:** the per-resource breakdown for 9–10 Oct (measured) showed PostgreSQL compute as the largest item (the PostgreSQL server), not the container apps. Container App charges were not yet visible, so any split that includes them is an estimate until they post.

**Estimates versus measurements:** the monthly figures quoted during this work (for example about INR 2,000 a month for the two container apps, and about INR 1,000 a month saved by the resize) were estimates from list prices, not Azure data. Treat them as estimates until the next billing cycle confirms them.

## Related

- `docs/solutions/workflow-issues/manual-deploys-report-success-when-nothing-changed.md`: a green manual deploy does not prove that the running state changed. This doc applies the same check to size.
- `docs/solutions/workflow-issues/min-replicas-zero-does-not-stop-a-container-app-without-scale-rules.md`: why `minReplicas: 0` does not stop an app without a scale rule.
- PR #65 (size change, merged). The live apps were updated with the commands above on 12 Oct.
- The subscription also held another project's resource group, which is not part of this repo. It was the largest cost item in the subscription. Its owner should decide whether to keep it running.
