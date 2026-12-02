---
title: A self-editable dashboard profile whose reads fail open must join the deploy preflight
date: 2026-10-10
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: authentication
severity: medium
related_components:
  - persistence
  - frontend_stimulus
  - api_layer
applies_when:
  - Adding a dashboard-user setting that each signed-in user edits for themselves
  - A read path falls back silently when its table or row is missing
  - Shipping a Drizzle migration whose only readers fail open
  - Building a reusable dialog or trigger whose class names the design-system test inventories
tags: [operator-profile, entra-id, session-identity, fail-open, preflight, migration, design-system, dialog]
---

# A self-editable dashboard profile whose reads fail open must join the deploy preflight

## Context

The sidebar profile card was hardcoded ("Arjun Kapoor", "CEO / operator"), and the People greeting said "Good morning, Arjun." in all three languages. The server knew only the signed-in email: `requireVoiceDemoRole` returns `displayName: email`. There was no "who am I" API and no table for dashboard users. Dashboard users are not Employees, so the `employees` directory was the wrong place for them.

The user also wanted to add, edit, and remove team members from Teams → team detail. Before this change, that was possible only in Manage.

This work is on branch `feat/operator-profile-and-team-members`; it ships in the PR opened with this doc, unmerged as of this writing.

## Guidance

### 1. Key the profile by the session email, never by the request body

A new table, `operator_profiles`, is keyed by the lower-cased email that the Entra auth gate asserts (`db/schema.ts:250-262`, migration `drizzle/postgres/0020_thick_eddie_brock.sql`). Two CHECK constraints guard it at the database level: the email must be lower case, and the trimmed name must be 1–80 characters (`db/schema.ts:259-260`).

`PATCH /api/me` takes the row key from the session user. The body supplies only `displayName` (`app/api/me/route.ts:26`, `:41`):

```ts
// Each user edits only their own name: the row key is the session email, never the body.
await getWebVoiceDemoDependencies().directory.upsertOperatorProfile(user.email, displayName);
```

Because the key comes from the session, a viewer can safely edit their own name. Only the `viewer` role is required, plus the same-origin JSON guard (`app/api/me/route.ts:31`). The local bypass user has no real identity, so it gets a 400 (`:33`). The upsert uses `ON CONFLICT (email) DO UPDATE` (`worker/voice-notes/directory-repository.ts:197-205`).

### 2. Name precedence: saved name, then Entra name, then email

`resolveOperatorDisplayName` (`app/operator-profile.ts:7-16`) returns the saved profile name first, then the Entra `name` claim, then the email:

```ts
try {
  const profile = await getWebVoiceDemoDependencies().directory.getOperatorProfile(email);
  if (profile?.displayName) return profile.displayName;
} catch {
  // fall through
}
const identity = await getVerifiedEntraIdentity().catch(() => null);
return identity?.name || email;
```

The deletion log uses this same resolver. It now records the full name, not the email (`app/api/instructions/[id]/route.ts:32`).

### 3. A fail-open reader needs a deploy probe

The resolver fails open on purpose: a profile read error must never block the sidebar or a task delete. The cost is that if migration 0020 is not applied, every read still succeeds. Each one quietly falls back to the email, and nothing reports the missing table.

So the table must be added to the preflight gate. A count, not a list, runs even when no one has saved a name yet (`worker/voice-notes/command-repository.ts:2251-2256`). It is wired into the `Promise.all` (`app/api/voice-notes/preflight/route.ts:101`), named in `surfaces` (`:137`), and reported in `dashboard` (`:153`):

```ts
// The dashboard sidebar and the deletion log read the signed-in user's saved name.
// Both fail open, so without this probe a missing table would ship silently.
deps.commands.countOperatorProfiles(),
```

Deploy also needs `infra/azure/migrate.sh --apply`, run from Linux, and a committed `infra/azure/production-schema.json` watermark. The deploy gate fails closed until both are done.

### 4. Keep the shared resolver out of route files

The resolver and `MAX_DISPLAY_NAME_LENGTH` live in `app/operator-profile.ts`, not in `app/api/me/route.ts`. Both `/api/me` and `/api/instructions/[id]` import them (`app/api/me/route.ts:7`, `app/api/instructions/[id]/route.ts:1`). A plain module keeps route files to handlers and route config, and lets both routes import one resolver without one route importing the other.

### 5. Add an optional identity field only when it has a value

`VerifiedEntraIdentity.name` is optional (`lib/azure-auth/server.ts:6-7`). It is added to the result only when it is non-empty (`:49-52`):

```ts
return name
  ? { email, emailVerified: !explicitlyUnverified, name }
  : { email, emailVerified: !explicitlyUnverified };
```

Existing tests assert `toEqual({ email, emailVerified })`. With `name: ""` always present, those tests would fail, and many test mocks typed as `{ email; emailVerified }` would need edits.

### 6. Reuse the Manage editors in Team detail; "delete" means deactivate

Team detail does not copy the Manage forms. It wraps the existing components in `ManageFormDialog`:
- **Add person** is `EmployeeCreateForm` with a new `initialDepartmentId` prop, so the current team is pre-selected (`app/page.tsx:2584`).
- **Edit** on each member opens the existing `EmployeeRow` (`app/page.tsx:2596-2604`).

`EmployeeRow` already has Save and the Deactivate/Reactivate toggle (`app/page.tsx:2675`). The user chose deactivate as the meaning of "delete", so no hard-delete API was added. Old tasks, photos, and reports stay valid.

### 7. The design-system test needs literal class names

`tests/design-system.test.ts:140` fails for any CSS class that has no literal string in TSX. `literalClasses` (`:36`) reads string literals and template text from the TypeScript AST. A `className={triggerClassName}` prop fed by a default parameter does not count as a literal.

So `ManageFormDialog` takes `variant?: "add" | "edit"` and picks the class with a ternary of literals (`app/page.tsx:2711`):

```tsx
<button className={variant === "edit" ? "team-member-edit" : "manage-form-trigger"} ...>
```

## Why This Matters

- **Fail-open plus no probe means a silent outage.** Without the preflight count, a release ahead of its migration looks healthy. The sidebar shows emails, saved names never stick (each PATCH fails with a 400), and the deletion log records emails. No gate catches it, because `/api/health` is static.
- **A body-supplied key would let anyone rename anyone.** Tying the key to the session email is what makes viewer-level write access safe.
- **Copied forms drift.** One `EmployeeRow` means Manage and Teams always offer the same fields and the same validation.
- **A hard delete would break history.** Tasks, voice notes, and photos point at `employees.id`.

## When to Apply

- When you add any read that falls back silently (fails open) to a new table or column: add a count to `/api/voice-notes/preflight` in the same change.
- When you add per-user, self-editable data for dashboard users: take the key from `requireVoiceDemoRole(...).email`, never from the request.
- When you add an optional field to a type that tests compare with `toEqual`: leave the field out when it is empty.
- When you add a configurable trigger or variant to a shared component: express class choices as literal strings, for example a ternary, not a free `className` prop.
- When a second view needs directory editing: reuse `EmployeeRow`, `EmployeeCreateForm`, and `ManageFormDialog`.

## Examples

**Before (sidebar, hardcoded):**
```tsx
<a className="profile" href="/.auth/logout"><span>AK</span><b>Arjun Kapoor<small>CEO / operator</small></b></a>
```

**After:** `ProfileCard` (`app/page.tsx:619`) reads `/api/me`. It shows initials, the resolved name, and the role. A click opens a dialog to edit the full name, and the dialog also holds Sign out. The greeting uses `copy.greeting(firstName(currentUser))` (`app/page.tsx:781`). `firstName` (`:614`) returns an empty string when the display name is an email fallback, so the greeting never reads "Good morning, ceo@example.com."

**Tests added in this work:**
- `tests/me-api.test.ts`: name precedence, fail-open on a read error, session-email keying (a body `email` is ignored), validation, and cross-origin refusal.
- `tests/operator-profile.integration.test.ts`: lower-cased key, upsert overwrite, and the database CHECK constraints. It is registered in `test:integration:postgres`.
- `tests/voice-note-preflight-route.test.ts`: `operator_profiles` appears in `surfaces`.
- `tests/dashboard-ui.test.tsx`: profile card, the name save, and Team detail Add person / Edit / Deactivate.

## Related

- `docs/solutions/workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md` — the same class of failure: silence that a gate must turn red.
- `docs/solutions/architecture-patterns/people-teams-command-dashboard.md` — the Teams/Manage split that Team detail member editing extends.
- `docs/solutions/architecture-patterns/macos-design-system-mobile-first.md` — owner of the design-system contract and its selector inventory test.
- `docs/solutions/workflow-issues/psql-tls-failure-on-windows-leaves-a-partial-migration.md` — why migration 0020 is applied from Linux.
