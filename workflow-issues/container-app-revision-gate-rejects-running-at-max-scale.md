---
title: A Container App revision gate must accept RunningAtMaxScale, not only Running
date: 2026-08-17
category: workflow-issues
module: deployment
problem_type: integration_issue
component: infrastructure
symptoms:
  - "Deploy production failed three consecutive times at 'error: worker revision did not become healthy', then rolled both apps back to the prior digest."
  - "The rolled-out worker was in fact healthy: it started, synchronized the Telegram command menu, and logged its marker before the gate gave up."
  - "Every deployment test stayed green because the fake az returned a runningState the real resource never reports."
root_cause: incorrect_assumption
resolution_type: code_fix
severity: high
related_components:
  - infrastructure
  - development_workflow
  - background_job
tags:
  - container-apps
  - deployment-verification
  - rollout-gate
  - running-at-max-scale
  - test-fixture-drift
  - jq
---
## Problem

`deploy-image.sh` gained a rollout gate that waits for the worker's new revision to settle before checking for the Telegram command-menu marker. The gate treated `runningState == "Running"` as the only settled state:

```bash
if jq -e '(.health == "Healthy" or .health == "None") and .running == "Running" and .replicas >= 1' ...
```

Azure Container Apps reports `Running` only while a revision still has room to scale out. Both apps here are pinned to `minReplicas == maxReplicas == 1` (`infra/azure/modules/apps.bicep`), so their settled state is `RunningAtMaxScale` and that test can never pass. The gate exhausted its 30 attempts, `die`d with "worker revision did not become healthy", and the `EXIT` trap rolled worker and web back to the previous digest.

The failure was total and deterministic, not flaky: three merge attempts of PR #58 failed identically.

## Symptoms

- `Deploy immutable image` failed ~2 minutes after the `containerapp update` calls returned — the wall time of 30 poll iterations, not of a real startup problem.
- Log Analytics showed the opposite of the gate's verdict. Revisions `--0000067`, `--0000069`, and `--0000071` each logged `{"event":"telegram_command_menu_synchronized"}` within seconds of starting. The worker was healthy every time; only the gate disagreed.
- `az containerapp revision list` reported `"runningState": "RunningAtMaxScale"` with `healthState: "Healthy"` and `replicas: 1` for both the worker and the web app.
- `/api/health` and the preflight gate were never reached, so nothing downstream reported the real state of the release.

## Root cause

`Running` and `RunningAtMaxScale` are distinct values in the revision `runningState` enum, and which one a healthy revision reports depends on its scale configuration, not on its health. A replica-pinned app is always at max scale, so it is never `Running`.

The bug survived review because the test fake taught the wrong contract. `createFakeDeploymentTools` in `tests/azure-infra.test.ts` emitted `"runningState":"Running"` for the healthy case — a value this resource never produces. The suite therefore proved only that the gate accepted a state that does not occur in production, and stayed green through a change that could not work.

## Solution

Match the settled states as a set, and keep the fail-fast set disjoint from it so transient states (`Activating`, `Processing`, `Scaling`, a null replica count) continue to wait rather than resolving either way:

```bash
if jq -e '(.health == "Healthy" or .health == "None")
          and (.running == "Running" or .running == "RunningAtMaxScale")
          and .replicas >= 1' <<<"$revision" >/dev/null; then
```

Write the membership test as explicit comparisons. The tempting `["Running", "RunningAtMaxScale"] | index(.running)` is silently wrong: after the pipe `.` is the array, so `.running` is null and the filter never matches — the same false-negative in a new disguise.

The fixture is the other half of the fix. The fake's healthy branch now defaults to `RunningAtMaxScale`, so every existing happy-path deployment test exercises the value production actually returns, and a parameterized test pins both settled states. Reverting the script alone turns that test red with the exact CI message.

## Prevention

- A fake that stands in for a cloud API must emit values that API really returns for the resource being deployed. A fixture invented from the shape of the code proves the code agrees with itself.
- Prefer an allowlist of accepted states over equality with one state when reading a provider enum, and check the enum's full value set — health and scale are independent axes.
- When a rollout gate fails, confirm the deployed thing's own signal before treating it as a bad release. Here the worker's startup marker in Log Analytics contradicted the gate and identified the gate as the defect within minutes.
- Keep the settled and terminal predicates disjoint and leave everything else transient, so an unmodeled state stalls the deployment loudly instead of being misread as success or failure.
