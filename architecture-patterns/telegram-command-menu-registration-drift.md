---
title: Telegram report command menus need worker-owned synchronization and rollout verification
date: 2026-08-17
category: architecture-patterns
module: team-updates
problem_type: integration_issue
component: messaging
symptoms:
  - "The requested /update command was not available; the implemented equivalent /report was not visible in Telegram's group command dropdown."
  - "Users could not discover the one-shot Team Update flow even though the webhook already had a /report classification path."
  - "Telegram command registration was previously a manual setup action with no worker-startup readback or exact-revision rollout proof."
root_cause: missing_workflow_step
resolution_type: code_fix
severity: high
related_components:
  - background_job
  - infrastructure
  - development_workflow
tags:
  - telegram
  - command-menu
  - report-command
  - team-updates
  - startup-sync
  - deployment-verification
  - container-apps
  - readback
---
## Problem

The Telegram group requirement was described as an `/update` command, but the implemented report lane is `/report`. `/report` already represents the Team Update flow; the webhook recognizes only that command (`worker/voice-notes/webhook.ts:17-21`), so `/update` was never a supported alias. The more immediate user-visible defect was discoverability: the group could accept a typed `/report`, yet Telegram's command dropdown did not reliably show it because command registration was a manual side effect and the deployment did not verify the registered chat-scoped menu.

This created two kinds of confusion at once: users could not discover the available prompt, and they could not tell whether a group message would become a Team Update or attach to an existing task.

## Symptoms

- `/update` did not appear because there is no `/update` branch or alias; `/report` is the canonical command (`worker/voice-notes/webhook.ts:21`, `worker/voice-notes/webhook.ts:251-277`).
- `/report` could be typed, but it was not guaranteed to be present in Telegram's group command picker. The old manual path registered the webhook and command but did not prove that Telegram read back the expected command for the allowlisted chat.
- A successful deployment or a running worker was not enough evidence: startup could fail or stall while synchronizing the command menu after the Container App revision was already considered running.
- The missing menu did not mean the underlying update classification was absent. A bare group `/report` arms one next Team Update, `/report <text>` stores a text-only Team Update, and a direct task reply remains on the task path (`worker/voice-notes/webhook.ts:251-304`; `worker/voice-notes/command-repository.ts:1266-1288`).

## What Didn't Work

- **A CI-side Key Vault registration step.** The first deployment idea was to have GitHub CI call Telegram after deployment using the bot token and allowlisted chat ID read from Azure Key Vault. That is not available to the deployment identity: the runbook explicitly says the CI identity is not the principal with `Key Vault Secrets Officer` and that granting vault access would expose the bot token, database URL, and provider keys (`infra/azure/README.md:210-217`). The deploy identity is scoped to registry, Container Apps, and read-only resource-group checks, while provider keys and database credentials remain in Key Vault and are not copied to GitHub (`infra/azure/README.md:221-233`). Making CI read those secrets would broaden the credential boundary and create a second registration path.
- **Trusting `setMyCommands` alone.** Telegram returning `result: true` only proves that the request was accepted. It does not prove that the requested chat scope now resolves to the expected command list. The fix therefore performs a scoped `getMyCommands` and compares the returned command and description (`scripts/configure-telegram-webhook.mjs:51-67`; `worker/voice-notes/telegram.ts:356-366`).
- **Trusting provisioning state or a running revision alone.** A Container App can report a target revision as running before the asynchronous startup synchronization has completed. The deployment now first selects the active revision whose image exactly equals the target digest, then waits for a non-secret worker log marker emitted only after synchronization succeeds (`infra/azure/deploy-image.sh:60-109`, `infra/azure/deploy-image.sh:151-157`).

The prior Team Update implementation and user discussion confirmed that `/report` was intentionally an intent/arming gesture, not a task association; the remaining gap was provider-menu reachability and rollout proof (session history).

## Solution

### 1. Make `/report` one canonical, scoped menu entry

The worker keeps a canonical menu constant, while the manual script mirrors that registration shape for first activation and repair:

```ts
export const REPORT_COMMAND_MENU = [
  { command: "report", description: "Report finished work — photo, voice, or text" },
] as const;
```

(`worker/voice-notes/telegram.ts:36-41`.) The client now exposes `setMyCommands` and `getMyCommands` with the same bounded request/deadline handling used by other Telegram calls (`worker/voice-notes/telegram.ts:201-230`). `synchronizeTelegramCommandMenu` sets the allowlisted chat scope, reads that scope back, and fails if the expected command/description is absent (`worker/voice-notes/telegram.ts:356-366`). Scoping matters: `/report` is a group gesture and must not appear as a misleading DM capability.

The manual webhook configuration path now does the same operation and audit: it validates the numeric allowlisted chat ID before making network calls, calls `setMyCommands`, calls `getMyCommands` for that exact scope, and fails closed when the expected entry is missing (`scripts/configure-telegram-webhook.mjs:35-67`). All requests use `AbortSignal.timeout` through `requestTelegram`, so a hung Telegram call cannot leave the operator command waiting indefinitely (`scripts/configure-telegram-webhook.mjs:40-72`). The manual command remains the first-webhook-activation and repair path; the worker owns routine command synchronization after that (`docs/demo/telegram-voice-demo.md:130-138`).

### 2. Synchronize before the worker can process work

The Node worker creates its Telegram client and awaits the chat-scoped synchronization before opening PostgreSQL, constructing transports, installing worker loops, or accepting work. It emits only a non-secret event after the readback resolves (`worker/voice-notes/node-runtime.ts:164-174`):

```ts
const telegram = createTelegramClient(demo.config.telegramBotToken);
await synchronizeTelegramCommandMenu(telegram, demo.config.allowedChatId);
console.warn(JSON.stringify({ event: "telegram_command_menu_synchronized" }));
```

If Telegram rejects registration, returns a malformed command list, times out, or returns a stale menu, worker startup fails before the processing loops run. The worker uses the bot credential already supplied through the deployed runtime's managed-secret reference; CI does not need to read or print it.

**Update — the synchronization retries before it fails closed.** Failing closed on the first error made the worker's availability, and every deployment, depend on Telegram answering one request correctly at startup: a single 5xx or timeout ended the process, and because the rollout gate waits on this marker it also rolled the release back. `synchronizeTelegramCommandMenu` now takes up to three attempts with a 2s/4s backoff, retrying only failures Telegram itself calls retryable (`worker/voice-notes/telegram.ts`). A 400 or a bad token is thrown immediately — it does not become deliverable by asking twice, and spending the budget on one only delays the honest failure. A readback mismatch *is* retried, because `setMyCommands` and `getMyCommands` can disagree briefly where a hard failure would not resolve on its own.

The fail-closed contract above is deliberately unchanged: a sustained outage still ends startup, so the worker never serves a group whose command picker lies. The budget is bounded well under the rollout gate's own wait (worst case ~66s against the gate's ~150s), so a worker that will never succeed still fails while the gate is watching rather than after it gives up. Both the retry and the terminal failure emit named, non-secret events (`telegram_command_menu_sync_retry`, `telegram_command_menu_sync_failed`), because the underlying error message is a generic `Telegram request failed (api)` that an operator cannot tell apart from any other Telegram call.

### 3. Prove the exact revision completed synchronization during rollout

`infra/azure/deploy-image.sh` now queries active revisions and filters by the exact target image digest before accepting a revision. It checks the target revision's health/running state and replica count (`infra/azure/deploy-image.sh:60-89`). It then polls that revision's worker console logs for the marker emitted after the `await` above (`infra/azure/deploy-image.sh:91-109`). Any failure enters the existing exit trap, which restores both prior digest-pinned images (`infra/azure/deploy-image.sh:121-140`). The rollout gate is applied immediately after worker update (`infra/azure/deploy-image.sh:142-159`).

This closes the gap between “the Container App is running” and “this exact code revision successfully registered `/report` in the intended Telegram group.”

### 4. Preserve classification precedence

The command menu is discoverability only; the webhook and repository remain authoritative for classification:

1. **Explicit reply to an open task → Task Response.** In a group, a reply first calls `storeTeamUpdateReply`; the repository checks whether the replied-to Telegram message is an open task before considering a Team Update parent (`worker/voice-notes/webhook.ts:283-295`; `worker/voice-notes/command-repository.ts:271-301`). If it is a task, the established `storeEmployeeReply` path is used.
2. **Bare `/report` → arm one next Team Update.** The command is group-only. With no text, it records an employee-scoped report intent and captures nothing yet (`worker/voice-notes/webhook.ts:251-266`; `worker/voice-notes/command-repository.ts:1237-1263`).
3. **`/report <text>` → immediate Team Update.** Text after the command is stored as a text-only group-origin Team Update and acknowledged with a reaction (`worker/voice-notes/webhook.ts:268-277`; `worker/voice-notes/command-repository.ts:1266-1288`). A DM `/report` is ignored and cannot attach to a recent task (`worker/voice-notes/webhook.ts:253-260`).
4. **Armed group text/photo/voice → Team Update.** A plain group text is admitted only when a live report intent is available; an expired or already-consumed intent causes it to be dropped (`worker/voice-notes/command-repository.ts:1315-1325`). Group photos use the same task-first, completion-intent-first, report-intent-next order (`worker/voice-notes/command-repository.ts:662-703`).
5. **Bare member group voice → Team Update.** `prepareTeamReportVoice` runs before manager assignment, and a member's unarmed group voice directly creates/claims a Team Update parent (`worker/voice-notes/webhook.ts:163-185`; `worker/voice-notes/command-repository.ts:451-472`).
6. **Bare manager group voice → assignment.** When no task/report context applies, a manager's voice falls through to the manager assignment path (`worker/voice-notes/command-repository.ts:459-469`; `worker/voice-notes/webhook.ts:177-185`). An explicit task reply still wins; a member replying to an open task does not become a Team Update.

### 5. Add regression coverage and operator documentation

The Telegram client tests cover successful set/readback, failed or malformed command lists, and stale menus (`tests/telegram-client.test.ts:281-317`). Script tests cover chat scoping, registration refusal, failed readback, timeout behavior, and a missing `/report` entry (`tests/demo-scripts.test.ts:46-126`). Azure tests assert that the synchronization marker follows the awaited sync and that deployment rolls back when the target revision crash-loops or never emits the marker (`tests/azure-infra.test.ts:505-599`). The demo and Azure runbooks now describe `/report`, worker-owned readback, exact-revision rollout verification, manual first activation/repair, and the Team Update rehearsal (`docs/demo/telegram-voice-demo.md:130-138`, `docs/demo/telegram-voice-demo.md:207-232`, `infra/azure/README.md:256-266`).

## Why This Works

The root cause was not the Team Update data model or the webhook's classification logic. It was an integration/release reachability gap: the only discoverability surface was a Telegram server-side command menu, registration was treated as an operator-side one-off, and “successful deploy” did not assert that the deployed worker had synchronized the correct scope.

The worker-owned approach is effective because it uses the secret where the secret already exists, makes synchronization part of every worker boot, and treats a failed readback as a startup failure. The deployment marker is effective because it is emitted only after the awaited set/readback sequence; polling logs on the exact target digest prevents an older healthy revision or an early “running” status from satisfying the gate. The existing rollback trap then restores the last known-good images if the menu cannot be made reachable.

The command remains `/report` rather than introducing an unimplemented `/update` alias. That avoids two command names drifting apart. Users should select `/report` from the group dropdown; if product language must say “update,” change the description or add a deliberately tested alias later, but do not document `/update` as supported until `REPORT_COMMAND` and its tests implement it.

## Prevention

- Keep the worker `REPORT_COMMAND_MENU` constant and the manual script's mirrored registration shape aligned. Any new group command must update both the scoped `setMyCommands` call and the readback assertion; do not rely on a successful HTTP response alone.
- Keep worker startup ordering intact: command synchronization must resolve before database/transport/loop initialization, and the non-secret success marker must remain after the `await` (`worker/voice-notes/node-runtime.ts:164-174`). Add a source-order assertion or a direct startup test whenever that ordering changes.
- Keep deployment verification tied to the target image/revision, not merely app provisioning state. Continue testing both failure classes: a crash-loop/unhealthy revision and a running revision that never emits the post-sync marker (`tests/azure-infra.test.ts:544-599`).
- Do not grant routine GitHub CI Key Vault access merely to configure Telegram. The deployed worker already has the managed secret reference; CI should verify the rollout through the non-secret marker and preserve the existing least-privilege boundary (`infra/azure/README.md:210-233`).
- Keep manual first activation/repair documented and bounded. The script must validate the allowlisted chat ID, apply the chat scope, read it back, and time out Telegram calls (`scripts/configure-telegram-webhook.mjs:35-87`).
- Preserve explicit open-task reply before report classification in text paths, and preserve explicit open-task reply → completion intent → report intent/group-origin Team Update in media and voice repository paths; ordinary unarmed chatter is dropped. Add regression cases before adding a new gesture (`worker/voice-notes/webhook.ts:283-304`; `worker/voice-notes/command-repository.ts:451-472`; `worker/voice-notes/command-repository.ts:662-703`).
- Verify the user-visible Telegram menu after deployment by opening the allowlisted group and selecting the command picker. The automated marker proves the bot API state was synchronized, while this final smoke check confirms the intended human account sees the scoped menu.

## Related Issues

- Group-origin classification, report intents, and task-reply precedence: `docs/solutions/architecture-patterns/bounded-group-origin-telegram-reporting.md`.
- Deployment reachability requires an end-to-end assertion beyond green unit tests: `docs/solutions/workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md`.
- Deployment success must prove state changed/reached the intended target rather than trusting a generic green line: `docs/solutions/workflow-issues/manual-deploys-report-success-when-nothing-changed.md`.
- Operator runbook for first activation, repair, and the live Team Update rehearsal: `docs/demo/telegram-voice-demo.md:130-138`.
