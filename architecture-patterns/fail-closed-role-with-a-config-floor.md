---
title: Dashboard roles take the higher of a deployment-config floor and a stored row, and fail closed with 503
date: 2026-10-12
category: architecture-patterns
module: dashboard-access
problem_type: architecture_pattern
component: authentication
applies_when:
  - "Deciding who can reach dashboard routes when roles can be granted both in deployment config and in a database table that people edit from the dashboard."
  - "Adding a role that an operator can change at runtime without a redeploy."
  - "A route's authorization depends on a database read that can fail."
symptoms:
  - "If the dashboard table could lower a config role, one bad edit could lock out the only admin, with no way back except a redeploy."
  - "If a failed lookup answered 403, the dashboard would read it as 'not approved' and stop polling for a user who is in fact approved."
root_cause: missing_permission
tags:
  - authorization
  - roles
  - fail-closed
  - dashboard-access
  - config-floor
---

# Dashboard roles take the higher of a deployment-config floor and a stored row, and fail closed with 503

## Context

Dashboard access was decided by two environment allowlists (`VOICE_DEMO_VIEWER_EMAILS`, `VOICE_DEMO_OPERATOR_EMAILS`). Changing who could sign in meant editing the env file, re-running the production deploy, and separately inviting the person. The owner wanted to manage access from inside the dashboard, with three roles (viewer, operator, admin).

Moving every grant into a table would have made the table the only source of truth. That creates a lockout path: the one admin could demote themselves, and the only way back would be a database edit or a redeploy.

## Guidance

Resolve the effective role as the higher of two sources, on every authorized request:

- **Config role (floor):** `admin` if the email is in `VOICE_DEMO_ADMIN_EMAILS`, else `operator` or `viewer` from the two existing lists. The dashboard cannot lower it.
- **Stored role:** one row per email in `dashboard_users`. It can raise a user above their floor but never below it.

```ts
// app/voice-demo-auth.ts:62-71 (abridged)
const configRole = configRoleFor(config, email);
let role = configRole;
let lookupFailed = false;
if (configRole !== "admin") {
  const lookup = await lookupDashboardRole(email);
  if (lookup.ok) role = higherRole(configRole, lookup.role);
  else lookupFailed = true;
}
// 503, not 403, when the answer is unknown
if (!role || !roleSatisfies(role, required)) throw new VoiceDemoAuthError(lookupFailed ? 503 : 403);
```

Three rules keep it safe:

1. **Skip the lookup only for a config admin.** The break-glass admin then does not depend on the database at all. Every other user is always looked up, so `user.role` is the true effective role even on viewer routes. `/api/me` and the photo-Context capability checks read it.
2. **Fail closed.** `lookupDashboardRole` returns `{ ok: false }` on any error and logs only the error name, never the email (`app/dashboard-access.ts:35-38`). A user who only has a stored role then gets no access.
3. **Answer 503 when the lookup failed and the floor is not enough.** A 403 means "not approved" to the dashboard, which stops polling. A 503 means "try again". An unrecognized stored role string grants nothing.

## Why This Matters

The floor means a bad dashboard edit can remove access but cannot remove the last admin. The stored row means ordinary changes need no deploy. The lookup-skip and 503 rules mean a database outage degrades the dashboard instead of signing out people who are still approved.

## When to Apply

- A role must be changeable at runtime, but the owner must always have a way back.
- A permission check reads a table that can be unavailable.
- Two sources can grant the same role, and the stronger one should win.

## Examples

Adding the same email to both sources is harmless. The higher role applies, so an admin who is also in the viewer list stays an admin. This is why the viewer list can be set to the admin's own address when it must not be empty.

Covered by `tests/entra-auth.test.ts` (lookup skipped for config admins, higher-of-two, lookup failure answering 503) and `tests/dashboard-users.integration.test.ts`.

## Related

- [Fail-open profile reads need a preflight probe](fail-open-profile-reads-need-a-preflight-probe.md): the same fail-open reasoning for a read that is allowed to fail. The dashboard-access lookup is the opposite case: it fails closed.
- PR #68 (admin role and dashboard-managed access).
