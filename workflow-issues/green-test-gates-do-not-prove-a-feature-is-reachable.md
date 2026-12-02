---
title: Green test gates do not prove a feature is reachable in production
date: 2026-08-14
category: workflow-issues
module: azure-deployment
problem_type: workflow_issue
component: development_workflow
severity: high
applies_when:
  - "Shipping a route, link, or button whose reachability lives in infra/azure or .github/workflows"
  - "Adding an optional config value whose absence silently disables a feature instead of failing at boot"
  - "Changing excludedPaths, container env vars, or any exact-set assertion validate.sh hard-codes"
  - "Reading a green npm test run as evidence that the deployed environment will serve the feature"
  - "Adding a guard to tests/azure-infra.test.ts and needing to know it guards anything"
tags:
  - deployment-reachability
  - azure
  - container-apps
  - entra-easy-auth
  - environment-variables
  - infrastructure-tests
  - mutation-testing
  - graceful-degradation
---
# Green test gates do not prove a feature is reachable in production

> **Correction, 2026-11-04.** The link in this document never worked in production. A real tap on a
> task DM reached the Microsoft login. There were two more gaps:
>
> 1. An `excludedPaths` entry matches its exact path. `/api/calendar-link` let the bare prefix through
>    and redirected every `/api/calendar-link/<token>`. The entry must be `/api/calendar-link/*`. The
>    source assertions below stayed green, because they check the literal this document recommended.
> 2. `proxy.ts` is a further gate. `isPublicVoiceDemoPath` did not list the route, so a request past
>    Entra got 401 `Authentication required`.
>
> Both were found with a request against the live app: a browser user agent and a fake token. Reachability
> needs that request. A source assertion only proves the intended input is still in the file, and here
> the intended input was wrong. The "Add to calendar" button now sends a file in the chat, and the route
> serves only DMs sent before that change. `tests/azure-infra.test.ts` and `validate.sh` now hold the
> wildcard form.

## Context

The "Add to calendar" work on branch `feat/telegram-add-to-calendar` (not merged, no PR) added an
employee-facing Telegram URL button and a public route behind it. Every application-level gate passed:
`npm run typecheck`, `npm run test:unit`, the rendered build, both integration suites, lint. Three
separate things still stood between that green board and an employee seeing a button, and none of them
lives in application code.

1. **The platform gate.** The deployed Container App fronts every path with Entra Easy Auth and lets
   through only the paths named in `excludedPaths` (`infra/azure/modules/apps.bicep:134`). Employees
   hold no Entra identity, so without `/api/calendar-link` on that list every tap gets a sign-in
   redirect. The route's own guard posture is irrelevant — the platform rejects the request before
   Next.js runs.
2. **The environment variable.** `worker/voice-notes/config.ts:227` parses `VOXOPS_PUBLIC_URL` into
   `publicBaseUrl`, and the dispatcher omits the button when it is null
   (`worker/voice-notes/message-outbox-dispatcher.ts:340`). Nothing in `infra/azure/` or
   `.github/workflows/` supplied that variable to the deployed containers, so in production
   `publicBaseUrl` would be null and the button would never render.
3. **The post-deploy assertion.** `infra/azure/validate.sh:121` hard-asserts the *exact* sorted
   `excludedPaths` set. Fixing (1) in the bicep without fixing the validator would make P10 fail after
   a successful rollout with `web Entra ID authentication gate is not enforced`
   (`infra/azure/validate.sh:122`) — a message that names the gate rather than the edit that moved.

**Only the first was caught by planning.** The plan elevated it to a Key Technical Decision —
"Platform reachability is part of this work, not a given"
(`docs/plans/2026-08-14-001-feat-telegram-add-to-calendar-plan.md:74`) — repeated it in the U4 step
(`:177`), and put it in the Definition of Done (`:243`). Grep that plan for `infra/azure` and every hit
is about `excludedPaths`. Nothing in it mentions supplying that variable to the deployed worker
container — `:79` names `VOXOPS_PUBLIC_URL` only as a config field to parse — nor `validate.sh`, nor
`tests/azure-infra.test.ts`. Instance 2 was found by an adversarial completeness review run *after* all
gates were green; instance 3 is a consequence of instance 1's fix, and the same review found the test
fixture that was hiding it. Both fixes were committed alongside the feature.

## Guidance

**When a feature's reachability depends on platform or deploy configuration, that configuration is
part of the feature. Wire it in the same change, and guard it with a test that asserts the
configuration *source text* — because no application test can observe the deployed topology.**

### Enumerate the deployed-topology preconditions before writing code

For a new surface, three questions have concrete answers in this repo, each a file you must open:

| Question | Where the answer lives |
| --- | --- |
| Who fronts this path, and will it let the caller through? | `infra/azure/modules/apps.bicep:134` |
| Which container needs which environment variable? | `infra/azure/modules/apps.bicep:46` (shared), `:95` (web), `:173` (worker) |
| What asserts this after rollout, and does it still agree? | `infra/azure/validate.sh:121`, `infra/azure/deploy-image.sh:112-122` |

The plan answered the first question well and never asked the other two.

### Treat *optional* config as a reachability risk, not a convenience

`parsePublicBaseUrl` returns null on an empty value and pushes no issue
(`worker/voice-notes/config.ts:255-258`); the field is documented as optional on purpose
(`worker/voice-notes/config.ts:106-111`), and the dispatcher's three-way guard degrades the DM to a due
line with a Done button (`worker/voice-notes/message-outbox-dispatcher.ts:340-349`).

That design is correct — a misconfigured deployment loses the button rather than emitting a link that
cannot be trusted — and it is exactly what made the gap invisible. A **required** config field fails at
the first container start, loudly, with a boot error naming the variable. An **optional** one fails
silently and forever. Choosing graceful degradation means accepting that production will never tell you
the config is missing, so the compensating control has to be a test on the deploy config. Make that
trade consciously, in the same commit that makes the field optional.

`.env.azure.example` had said of this variable: "Not consumed by the deployment itself." That stayed
literally true — the fix derives the value in bicep rather than sourcing it from the env file — but it
was incomplete, and an incomplete reassurance is worse than no comment: it answers "does the deploy
read my env file?" correctly while the question the reader actually had was "does the deploy set this
variable at all, somewhere else?". It now reads: "The deployment does not read this value: apps.bicep
sets `VOXOPS_PUBLIC_URL` on the worker container from the web app FQDN directly."

### Derive deploy config from resources already in the template

The fix needed no new bicep parameter, no `deploy.sh` change, no GitHub repo `vars` entry, and no
operator step. `workerApp` is declared at `infra/azure/modules/apps.bicep:151`, after `webApp` at
`:69`, in the same module, so it can read the web app's own ingress FQDN directly:

```bicep
// The worker signs employee-facing calendar links that must resolve back to
// the web app, and that FQDN is only knowable at deploy time.
{ name: 'VOXOPS_PUBLIC_URL', value: 'https://${webApp.properties.configuration.ingress.fqdn}' }
```

(`infra/azure/modules/apps.bicep:179-181`.) That is the identical FQDN reference the module already exports
as `webFqdn` at `:193`, with the `https://` scheme prefixed — the config parser requires an absolute
HTTPS origin. A parameter would have added a value someone must supply correctly on every
environment; a derived value cannot drift from the app it points at.

Scope it to the container that needs it. Only the worker composes DMs, so the entry goes in the
worker's `concat` list and *not* in `commonEnvironment` (`:46`), which both apps share. Putting
employee-facing link configuration on the web app would be inert config that a later reader would have
to reason about.

### An exact-set assertion is the right posture, and it is now a second place that must change

`validate.sh` sorts the deployed array and compares it whole:

```bash
and (($auth.globalValidation.excludedPaths // []) | sort == ["/api/calendar-link", "/api/health", "/api/telegram/webhook", "/api/voice-notes/preflight"])' <<<"$web_auth" >/dev/null \
  || die "web Entra ID authentication gate is not enforced"
```

(`infra/azure/validate.sh:121-122`.) Keep it exact — a subset check would pass while an extra path
silently escaped the gate, which is the failure that actually matters here. The cost is that adding one
path is a three-file edit — the bicep, the validator, and `tests/azure-infra.test.ts` (both the fake
`az` payload at `:55` and the source assertion at `:355`) — and the validator fails post-deploy with a
message about the gate rather than about your diff. Before committing a change to any exact-set literal, grep the literal across
`infra/` and `tests/`.

### Guard deploy wiring with source-asserting unit tests

`tests/azure-infra.test.ts` reads the bicep file with `readFileSync` and asserts against its raw text
(`tests/azure-infra.test.ts:347` and `:361`). That is the entire
mechanism by which `npm run test:unit` can say anything about deployment wiring — nothing in the suite
deploys, and nothing constructs the deployed topology. A source assertion is cheap, fast, runs on every
push, and catches the one failure mode that dominates: somebody deleted or never added the line.

### Mutation-prove every new guard

A new assertion is a claim about what breaks. Verify the claim by breaking it. Delete the
`excludedPaths` entry and `tests/azure-infra.test.ts:355` fails; delete the `VOXOPS_PUBLIC_URL` line
and `:364` fails. Both were run.

This matters because the *previous* assertion looked like coverage of the whole set and guarded only
the three paths it named. It was a
substring match on the three old paths, which is still a substring of the new four-element line — so it
would have passed identically whether or not `/api/calendar-link` was there. It asserted that three
paths were excluded, never that a fourth was.

### Two fixtures can agree with each other while both disagree with the source of truth

`tests/azure-infra.test.ts:317-331` runs the real `validate.sh --account` against a hand-written fake
`az` whose `containerapp auth show` payload is at `:55`. That payload is authored to satisfy the jq
expression at `validate.sh:121`. Before the follow-up edit, the payload listed the old three paths and
the validator expected the old three paths — they agreed, so `npm test` was green — while
`apps.bicep:134` listed four. The bicep is the source of truth for what Azure will actually return;
neither test artifact was derived from it.

A test that runs a script against a fixture you wrote proves the script accepts what you typed. It
never proves the script accepts what the platform emits. When the source of truth changes, update every
artifact derived from it in the same commit, and treat "the fake and the checker agree" as no evidence
at all.

## Why This Matters

**The failure has no error surface anywhere.** Instance 2 in production would have produced: green unit
tests, green integration tests, a green build, a successful CI rollout, a passing health check, a
passing preflight — and employees receiving task DMs with a due line and a Done button, exactly as
before, forever. Nothing logs. Nothing 500s. No user reports a broken button, because there is no
button to break. The feature would be discovered dead only by someone who read the DM expecting
something that was never there.

**The existing post-deploy verification would not have caught it, and could not have.**
`deploy-image.sh` gates on `.checks.bindings.postgres` from the preflight route
(`infra/azure/deploy-image.sh:122`) — real schema-dependent queries against the web app's database.
That check is well designed for what it covers and covers nothing here: a missing worker environment
variable is not a schema fact, and an Entra gate in front of a route is not a query. `/api/health` is
static and stays green through anything (`CLAUDE.md`, `## Safety`).

**CLAUDE.md already records two instances of this same blind spot, stated as separate facts.** That
`/api/health` "is static and stays green through that failure, so it cannot be used to confirm a
release", and that "CI does not migrate. A commit that adds a Drizzle migration is not deployable
until `infra/azure/migrate.sh --apply` has run" (`CLAUDE.md`, `## Safety`). Both are the same shape: a green
signal that is structurally incapable of observing the thing you want confirmed. This feature produced
two more of them — instances 1 and 2 — which is what makes it worth naming as a class rather than as
more isolated facts. Instance 3 belongs here only through the green `npm test` that the agreeing fake
`az` fixture produced, not through `validate.sh`, which does observe and does go red.

**Instance 3 is the good failure, and it is worth wanting.** A post-deploy validator that fails is
noisy, lands late, and names the wrong cause — and it is enormously better than the alternative,
because *something goes red*. The design goal is not to eliminate instance-3-shaped failures; it is to
convert instance-1 and instance-2-shaped silence into them, and then to pull them earlier with a source
assertion so they fail in CI instead of after a rollout.

### What this does and does not generalize to

The honest scope: **reachability that lives in platform or deploy configuration is structurally
invisible to application-level test gates**, because no test in this repo constructs the deployed
topology. The only leverage a unit test has is to assert the configuration source text.

That leverage is narrow. A source assertion catches a deleted line, a missing line, and a typo in a
literal. It does not catch a bicep that deploys successfully but behaves differently than you expected,
a platform default that changed, an Azure API version whose semantics moved, or a Container App that
resolved the FQDN to something other than what the button needs. Those still require
`validate.sh --account` against a real deployment and a real tap from a real Telegram client. Do not
mistake a green source assertion for proof that the deployed system behaves — it is proof that the
input you intended is still in the file.

## When to Apply

- **Adding any route reached by someone who holds no Entra identity** — employees, Telegram, an
  external webhook, a CLI. Check `excludedPaths` first, before designing the route's own guard.
- **Adding any configuration a deployed container reads.** Decide explicitly: web, worker, or
  `commonEnvironment`. Prefer deriving the value from a resource already in the module over adding a
  parameter someone must supply.
- **Making any configuration field optional.** Ask what "absent" looks like in production and what
  would report it. If the answer is "nothing", you owe the change a test on the deploy config.
- **Editing any exact-set assertion in `validate.sh`.** Find every fixture that mirrors the literal
  before you commit; the fake `az` payloads in `tests/azure-infra.test.ts` are the ones in this repo.
- **Any time a plan's Definition of Done would still pass with the feature dead.** That is the tell.
  This plan's checklist (`docs/plans/2026-08-14-001-feat-telegram-add-to-calendar-plan.md:238-245`)
  named the exclusion and the tests and the docs, all of which were satisfied while the button would
  not have rendered.

## Examples

### The guard that looked like coverage

```ts
// BEFORE — passes with or without '/api/calendar-link', because it is a
// substring of the four-element line too.
expect(apps).toContain("'/api/health', '/api/telegram/webhook', '/api/voice-notes/preflight'");
```

```ts
// AFTER (tests/azure-infra.test.ts:353-357) — the whole array literal, brackets included.
// Asserting the whole array, not a prefix: dropping '/api/calendar-link' puts the
// Entra gate in front of employee taps and silently kills the calendar link.
expect(apps).toContain(
  "excludedPaths: [ '/api/health', '/api/telegram/webhook', '/api/voice-notes/preflight', '/api/calendar-link' ]",
);
```

### The guard for config that has no runtime failure mode

```ts
// tests/azure-infra.test.ts:360-369
it("gives the worker a public base URL derived from the web app FQDN", () => {
  const apps = readFileSync(`${infra}/modules/apps.bicep`, "utf8");
  // Only the worker composes DMs, so the variable belongs on the worker container
  // and not in commonEnvironment; without it the "Add to calendar" button never renders.
  expect(apps).toContain(
    "{ name: 'VOXOPS_PUBLIC_URL', value: 'https://${webApp.properties.configuration.ingress.fqdn}' }",
  );
  const workerEnv = apps.slice(apps.indexOf("name: 'worker'"));
  expect(workerEnv).toContain("VOXOPS_PUBLIC_URL");
});
```

The second assertion is the load-bearing one for placement: slicing from `name: 'worker'`
(`infra/azure/modules/apps.bicep:170`) is what distinguishes "the variable is somewhere in this file"
from "the worker container gets it".

### Mutation-proving both guards

```bash
# Delete the excludedPaths entry, then:
npx vitest run tests/azure-infra.test.ts -t "example parameters"   # fails at :355
# Delete the VOXOPS_PUBLIC_URL line, then:
npx vitest run tests/azure-infra.test.ts -t "public base URL"      # fails at :364
git checkout -- infra/azure/modules/apps.bicep
```

Run this once per new guard. A guard that survives the deletion it claims to catch is a comment with a
test framework wrapped around it.

### The three-line change that had to accompany the feature

```bicep
excludedPaths: [ '/api/health', '/api/telegram/webhook', '/api/voice-notes/preflight', '/api/calendar-link' ]
```
```bicep
{ name: 'VOXOPS_PUBLIC_URL', value: 'https://${webApp.properties.configuration.ingress.fqdn}' }
```
```bash
| sort == ["/api/calendar-link", "/api/health", "/api/telegram/webhook", "/api/voice-notes/preflight"])
```

`infra/azure/modules/apps.bicep:134`, `:181`, and `infra/azure/validate.sh:121`. Three lines across two
files, none of them TypeScript, and without any one of them the feature is either invisible or P10
fails after a successful rollout.

## Related

- `docs/solutions/workflow-issues/manual-deploys-report-success-when-nothing-changed.md` — the closest
  sibling, and a genuinely different failure. That one is a **false positive on a signal that exists**:
  a command prints an identical success line whether or not it changed anything, so the operator reads
  a real message wrongly. This one is a **missing signal**: nothing is printed, nothing is checked, and
  the absence of an error is the only evidence available. The shared lesson is to verify the effect you
  care about rather than a proxy; the divergent lesson is that here there was no proxy to misread, so
  the fix is to manufacture a signal in CI rather than to read an existing one more carefully.
- `CLAUDE.md`, `## Frontend`, the `/api/calendar-link/[token]` paragraph — the ownership statement
  this learning produced: `/api/calendar-link` "stays
  reachable only while `/api/calendar-link` is listed in `excludedPaths` in
  `infra/azure/modules/apps.bicep`; drop that entry and the Entra gate answers every tap with a
  sign-in redirect while every test gate stays green."
- `CLAUDE.md`, `## Safety` — the two prior instances of the same class, recorded as prose: the static
  `/api/health` that cannot confirm a release, and the migration watermark that makes a commit
  undeployable. This doc generalizes both.
- `docs/solutions/architecture-patterns/signature-as-ownership-check.md` — the authorization design of
  the same route. It documents why the route needs no session; this documents why the route is
  reachable at all.
- `infra/azure/README.md` — P10 "Validate the deployed state", which owns the live checks a source
  assertion cannot replace.
- `docs/plans/2026-08-14-001-feat-telegram-add-to-calendar-plan.md:74` — the Key Technical Decision
  that caught instance 1, and `:238-245`, the Definition of Done that would have passed with the
  feature dead.
