---
title: minReplicas 0 does not stop a Container App that has no ingress and no scale rules
date: 2026-09-22
category: workflow-issues
module: azure-deployment
problem_type: integration_issue
component: infrastructure
symptoms:
  - "pause.sh set the worker Container App to --min-replicas 0 --max-replicas 1 and polled az containerapp replica list for 0; after 10+ minutes the active revision still reported RunningAtMaxScale with 1 replica."
  - "The pause never completed, so the demo kept billing for a worker that was supposed to be off."
  - "az containerapp stop is absent from the installed containerapp extension (1.3.0b4), so the obvious command was unavailable."
  - "reset-demo-data.sh describes minReplicas 0 plus a wait as the way to stop the worker, which reads as if minReplicas 0 alone produces that state."
root_cause: incorrect_assumption
resolution_type: code_fix
severity: medium
related_components:
  - infrastructure
  - development_workflow
  - background_job
tags:
  - azure
  - container-apps
  - min-replicas
  - scale-rules
  - stop-operation
  - az-rest
  - pause
  - keda
---

# minReplicas 0 does not stop a Container App that has no ingress and no scale rules

## Problem

`infra/azure/pause.sh` tried to stop the worker Container App by setting `--min-replicas 0` and waiting for zero replicas, but the worker has no ingress and no scale rule, so nothing ever scaled it in and the wait timed out. The fix calls the Container App stop operation through the REST endpoint and waits on `properties.runningStatus == Stopped`.

## Symptoms

- `pause.sh` died with `<worker-app> is <status> with running replicas after five minutes` (the `die` at `infra/azure/pause.sh:163`; the earlier version worded it `still has running replicas after five minutes`).
- A manual watch 10+ minutes later still showed the active revision `RunningAtMaxScale` with `replicas=1`.
- `properties.template.scale.minReplicas` was already `0` at that point. The update had applied; the replica simply never went away.
- `az containerapp stop` was not available: the installed containerapp extension (1.3.0b4) does not have the command. The reset script's precondition comment (`infra/azure/reset-demo-data.sh:192-199`) already recorded this.

## What Didn't Work

- **`az containerapp update --min-replicas 0 --max-replicas 1`, then poll `az containerapp replica list` for 0.** The worker is declared in `infra/azure/modules/apps.bicep:152-187` with `ingress: null` (line 164) and `scale: { minReplicas: 1, maxReplicas: 1 }` (line 187) and no `rules`. With no ingress there is no HTTP scaler, and with no rules there is no KEDA scaler. `minReplicas: 0` only tells the platform that zero is allowed; no scaler exists to decide that zero is the target. The one replica stays scheduled until something else removes it.
- **The convention in `reset-demo-data.sh`.** Its pre-fix precondition comment (rewritten in PR #62; now `infra/azure/reset-demo-data.sh:192-199`) said "a stopped worker is minReplicas=0 with nothing to scale it back up -- this app has neither ingress nor scale rules". That reasoning is inverted: having neither ingress nor scale rules is exactly why nothing scales it *down* either. The hint it printed (`az containerapp update ... --min-replicas 0 --max-replicas 1`, "wait for its replica count to reach zero (it takes a couple of minutes)") described a wait that does not end.
- **`az containerapp stop`.** Missing from extension 1.3.0b4 (`infra/azure/reset-demo-data.sh:192-199`, `infra/azure/pause.sh:148`).
- Background (session history): a cost review one week earlier had already identified the always-on `minReplicas: 1` apps as the largest line item of the demo resource group and asked whether the worker could scale to zero. It found the worker runs a continuous poll loop rather than an event-driven trigger — which is the same fact from the other side: with nothing to trigger on, there is no scaler to drive a scale-in.

## Solution

`stop_app` in `infra/azure/pause.sh:146-166`:

```bash
# minReplicas=0 alone does not stop the worker: it has no ingress and no scale rule, so nothing
# ever scales it down and the replica stays (observed: still running after ten minutes). The
# stop operation does, but `az containerapp stop` is missing from some extension versions
# (reset-demo-data.sh), so it is called through the REST endpoint instead. minReplicas is still
# set to 0 first because reset-demo-data.sh checks it as its precondition.
stop_app() {
  local app="$1" attempt status
  if [[ "$(app_min_replicas "$app")" != "0" ]]; then
    az containerapp update --only-show-errors --resource-group "$AZURE_RESOURCE_GROUP" --name "$app" --min-replicas 0 --max-replicas 1 --output none
  fi
  if [[ "$(app_running_status "$app")" != Stopped ]]; then
    az rest --method post --output none \
      --url "https://management.azure.com/subscriptions/$AZURE_SUBSCRIPTION_ID/resourceGroups/$AZURE_RESOURCE_GROUP/providers/Microsoft.App/containerApps/$app/stop?api-version=2024-03-01"
  fi
  for attempt in {1..30}; do
    status="$(app_running_status "$app")"
    [[ "$status" == Stopped && "$(app_running_replicas "$app")" == "0" ]] && return 0
    ((attempt < 30)) || die "$app is $status with running replicas after five minutes"
    sleep 10
  done
}
```

The helpers it uses: `app_min_replicas` reads `properties.template.scale.minReplicas` (`infra/azure/pause.sh:76-78`), `app_running_replicas` counts replicas on the active revision (`infra/azure/pause.sh:81-86`), and `app_running_status` reads `properties.runningStatus` (`infra/azure/pause.sh:87-89`).

The wait predicate is both conditions together: `runningStatus == Stopped` **and** active-revision replica count `0`. Observed: `Stopped` within about 40 seconds. The function is applied to the worker and then the web app (`infra/azure/pause.sh:167-170`).

`minReplicas` is still set to `0` first because `reset-demo-data.sh` refuses to `--apply` unless `properties.template.scale.minReplicas == 0` and the running replica count is `0` (`infra/azure/reset-demo-data.sh:200-217`). The stop operation alone would leave `minReplicas=1` in the template and the reset precondition would fail even though the app is stopped.

## Why This Works

- Replica count on a Container App is driven by a scaler. The worker has no ingress and no scale rules, so it has no scaler. `minReplicas` and `maxReplicas` are bounds on what a scaler may choose, not a command. With `minReplicas 0` and no scaler, the existing replica has no reason to leave.
- The stop operation is a platform state on the app, not a scale target. It removes the replicas regardless of the template's scale block, and `properties.runningStatus` reports it as `Stopped`.
- `runningStatus` is the signal that the app is stopped; the replica count is the proof that nothing is still draining. The wait requires both, mirroring the reset script's own reasoning that `minReplicas` alone can pass while a replica is still scheduled (`infra/azure/pause.sh:79-80`).
- The REST call works with any CLI version because `az rest` only needs a token and a URL; it does not depend on the containerapp extension exposing a `stop` subcommand.

## Prevention

- Treat `minReplicas` as a floor, not a command. Setting it to 0 permits zero replicas; it does not produce them.
- For an app with no ingress and no scale rules (the worker in `infra/azure/modules/apps.bicep:152-187`), use the stop operation to stop it. If `az containerapp stop` is missing from the installed extension, post to `.../Microsoft.App/containerApps/<app>/stop?api-version=2024-03-01` with `az rest`, as `stop_app` does.
- Check `properties.runningStatus` (expect `Stopped`) together with the active-revision replica count (expect `0`). Do not wait on the replica count alone.
- Keep `minReplicas` at `0` on a stopped app so `reset-demo-data.sh`'s precondition (`infra/azure/reset-demo-data.sh:209`) still passes.
- The reset script's usage text, precondition comment, and operator hint (`infra/azure/reset-demo-data.sh:32-33`, `:192-199`, `:211-215`) once described `--min-replicas 0` plus a wait as the way to stop the worker. PR #62 rewrote all three to name the stop operation, because an operator following the reset script alone would otherwise hit the same open-ended wait. Keep any new "stop the worker" instruction pointing at `stop_app` in `pause.sh`.
- The deploy gate in `infra/azure/deploy-image.sh:90` treats `runningState == Stopped` on the target revision as failure and rolls back. A stopped app cannot be deployed to. `pause.sh` disables the deploy workflow first (`infra/azure/pause.sh:113-119`) for this reason; keep that order, and re-enable the workflow only after both apps are started again.
- When reviving, expect the apps to come back with whatever `minReplicas` the template holds. Restore `minReplicas=1` or redeploy the Bicep so the worker actually runs; a started app with `minReplicas=0` and no scaler will sit at zero replicas for the same reason it would not leave one.

## Related Issues

- `docs/solutions/workflow-issues/container-app-revision-gate-rejects-running-at-max-scale.md`: the same gate, from the other side. That fix taught `wait_for_active_revision` to accept `RunningAtMaxScale` as settled (`infra/azure/deploy-image.sh:79-86`); this one notes the gate also rejects `Stopped` (line 90), so CI must be disabled before an app is stopped.
- PR #62 (`ops(azure): pause the demo at zero cost with local backup and revival runbook`) carries `pause.sh` and the `stop_app` fix. Unmerged as of this writing.
- `infra/azure/README.md`, section P16 (lines 293-318), documents `pause.sh --check` / `--apply` and the two backup directories.
- `docs/plans/2026-09-22-001-ops-pause-and-revive-azure-demo.md` is the step-by-step revival runbook.
- `infra/azure/reset-demo-data.sh:186-217` is the worker-stopped precondition that `stop_app` satisfies by setting `minReplicas` to 0 before the stop call.
