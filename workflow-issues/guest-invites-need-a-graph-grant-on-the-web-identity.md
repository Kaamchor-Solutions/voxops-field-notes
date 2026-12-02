---
title: Dashboard invitations need a Graph grant on the web app's managed identity, and the token can lag the grant
date: 2026-10-12
category: workflow-issues
module: azure-auth
problem_type: workflow_issue
component: authentication
applies_when:
  - "Adding a feature that calls Microsoft Graph from the web app, such as sending guest invitations."
  - "Granting a Graph application permission to a managed identity, then expecting the running app to use it immediately."
symptoms:
  - "The invitation call fails until the web identity holds User.Invite.All, and the failure is returned as a generic failed invite rather than a permission error."
  - "Right after the grant, the running app can keep using a token issued before it, so invitations still fail for some hours."
root_cause: missing_permission
tags:
  - microsoft-graph
  - managed-identity
  - guest-invitation
  - entra
  - app-role-grant
---

# Dashboard invitations need a Graph grant on the web app's managed identity, and the token can lag the grant

## Context

The admin feature sends a Microsoft guest invitation when an admin adds someone in the dashboard. The call goes to Microsoft Graph `/v1.0/invitations` from the web app, using the user-assigned managed identity (`lib/azure-auth/guest-invite.ts`). It must not use the developer's `az login`, because the production app runs as the managed identity.

A new Graph permission is not active for the app until a Global Administrator grants it, and the app may hold an older token.

## Guidance

Grant the application role once, from a script that is idempotent:

```bash
bash infra/azure/entra-app.sh --grant-invite
```

The mode assigns `User.Invite.All` to the web app's identity and prints the tenant's guest-invite policy (`allowInvitesFrom`). It needs a Global Administrator.

In the invite code, use only the managed identity, with one timeout covering the token request and the Graph call:

```ts
// lib/azure-auth/guest-invite.ts (abridged)
const TIMEOUT_MS = 10_000;
const token = await new ManagedIdentityCredential({ clientId })
  .getToken(GRAPH_SCOPE, { abortSignal: controller.signal });
```

Map every failure to `failed` and never throw into the route, so the admin's row can show "failed" and offer a resend.

## Why This Matters

A grant is a tenant change, not a deploy. The script says the token can lag by some hours, so a successful grant does not prove the running app can invite yet. Test with a real invitation after the grant, not only after the deploy.

The script also prints the tenant's `allowInvitesFrom` setting, so a restrictive policy can be read in the same run. The code path does not distinguish a policy block from a missing grant, so the printed policy is the only place to see it.

Mock tests cover the request shape only. The grant, the token and the policy are checked only against the live tenant.

## When to Apply

- Adding any Graph call from the web app.
- Granting a Graph permission to a managed identity.
- Deciding whether a failed invite is a code bug or a tenant state.

## Examples

```text
granted User.Invite.All to the web app identity; a token the app already holds can lag this by some hours
tenant guest-invite policy (allowInvitesFrom): everyone
```

A row showing "failed" straight after the grant is expected until the token refreshes. The "Resend invitation" button retries the call. A row that still fails after several hours points at the policy or the grant, not the token.

## Related

- [A manual app deploy reads a local env file that drifts](manual-app-deploy-reads-a-local-env-file-that-drifts.md): the same grant runs outside CI, and the env file must be current before a manual deploy.
- `infra/azure/README.md`, P11 and P16: the grant is an extra revival step, because a pause deletes the identity that held it (`docs/plans/2026-09-22-001-ops-pause-and-revive-azure-demo.md`, R9b).
- PR #68 (admin role and dashboard-managed access).
