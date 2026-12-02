---
title: "Signature-as-ownership check: read live state before verifying a public link"
date: 2026-08-14
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: authentication
severity: high
applies_when:
  - "Adding a public, sessionless URL that exposes work owned by one Employee"
  - "Choosing between a stored token column and a recomputed signature for revocation"
  - "Deciding what a sent link must re-read at request time instead of freezing at send time"
  - "Reusing VOICE_DEMO_AUDIT_HMAC_SECRET where recipients keep valid signature samples"
  - "Changing Reassignment, Team Pool, or due-time semantics a Calendar Link depends on"
tags:
  - calendar-link
  - telegram
  - hmac
  - authorization
  - revocation
  - reassignment
  - team-pool
  - content-minimization
---

# Signature-as-ownership check: read live state before verifying a public link

> **Update, 2026-11-04.** New task DMs no longer use this link: "Add to calendar" sends a file in the
> chat. See `send-a-calendar-file-in-the-chat-instead-of-a-public-link.md`. This route still serves the
> URL button on DMs sent earlier.

## Context

Employee task DMs needed an "Add to calendar" button. The button is a Telegram URL button, so whatever
it opens is reachable by anyone holding the URL — no session, no role, no Entra gate. The requirement
was a link that is unguessable, scoped to one task **and** the one employee it was sent to, and that
stops working the moment the task is reassigned or returned to a Team Pool. The constraint was that no
token column, no migration, and no backfill could ship, so reminder rows already sitting in
`message_outbox` had to gain the behavior at dispatch rather than at enqueue.

The obvious shape — mint a token, store it, revoke it on reassignment — fails the constraint outright:
it needs a column, a migration, and a revocation write on every ownership move. The bare instruction
UUID is not an option either. It is already disclosed to the owner in `done:` callback data
(`worker/voice-notes/message-outbox-dispatcher.ts:336`, parsed at `worker/voice-notes/webhook.ts:189`),
and unsigned it would be forgeable by anyone who ever saw one.

What was built instead carries no server-side state at all. The link path is
`{instructionId}.{signature}`, and the signature is an HMAC over the instruction id **and its owner**.
The owner is not in the URL. The route reads the task's current owner from the database first, then
recomputes the expected signature from that owner and compares. That ordering — live read before
verification — is the entire mechanism, and it is the thing that is easy to get backwards.

This documents the change on branch `feat/telegram-add-to-calendar`; it is not merged.

## Guidance

**When a signed link must express "this principal still owns this thing", sign over the ownership
edge and read the live edge before verifying. Never put the principal in the URL.**

The signed message is built in `worker/voice-notes/calendar-link.ts:42`:

```ts
const message = `${SIGNATURE_DOMAIN}\0${instructionId}\0${employeeId}`;
const signature = await crypto.subtle.sign("HMAC", key, encoder.encode(message));
```

Three details in one line. `SIGNATURE_DOMAIN` is `calendar-link:v1`
(`worker/voice-notes/calendar-link.ts:14`) — domain separation, because the same secret already signs
audit pseudonyms (`worker/voice-notes/auth.ts:21-30`), and a version tag so the message format can
change without silently accepting links minted under the old one. The `\0` separators are not
cosmetic: with plain concatenation `"ab" + "c"` and `"a" + "bc"` sign the same message, so an id pair
could be transposed into a valid signature for a different link. And `employeeId` is an input to the
signature, not an input to the URL.

Verification recomputes rather than parses (`worker/voice-notes/calendar-link.ts:47-55`), comparing
through `constantTimeEqual` (`worker/voice-notes/auth.ts:3-14`). There is nothing to decode, so there
is no claim to trust.

The route then orders its work so the recomputation has a *current* owner to work from
(`app/api/calendar-link/[token]/route.ts:35-51`):

```ts
task = await deps.commands.getCalendarLinkTask(parsed.instructionId, config.sessionId);
// Live state is read before the signature is checked because the owner is the signing
// input, not a URL parameter. That is what revokes a link after a reassignment (R10): ...
if (!task || !task.employeeId) return notFound();
const verified = await verifyCalendarLink(
  config.auditHmacSecret, parsed.instructionId, task.employeeId, parsed.signature,
);
if (!verified) return notFound();
```

Four consequences follow from that ordering, and none of them cost a line of code:

- **Reassignment revokes the previous owner's link.** `getCalendarLinkTask` returns the current
  `employee_id` (`worker/voice-notes/command-repository.ts:551-582`), so the recomputed signature no
  longer matches the one already sitting in the previous owner's chat history. No stored token, no
  revocation list, no migration, no write on the reassign path.
- **Team Pool work has no signable input.** A pooled task's `employee_id` is null, so
  `!task.employeeId` short-circuits before any HMAC is computed. There is no owner to sign for and
  therefore no signature that can be valid.
- **Forged and revoked tokens are indistinguishable.** Both fall to `notFound()`, which renders
  through the same page shell as every other branch
  (`app/api/calendar-link/[token]/route.ts:91-97`, `:170-182`). Same status, same body, same headers,
  no second lookup — so the route is not an oracle for "does this task exist" or "did you used to own
  it".
- **Session scoping rides along for free.** The lookup is `WHERE id = ... AND demo_session_id = ...`
  (`worker/voice-notes/command-repository.ts:569-572`); a foreign session returns no row, which is the
  same not-found branch again.

Keep the read cheap and read-only. `getCalendarLinkTask` selects six columns and takes no advisory
lock, deliberately, because the route is public (`worker/voice-notes/command-repository.ts:551-556`).
Guard the token shape before the query so a probe never reaches the database at all
(`app/api/calendar-link/[token]/route.ts:80-89`; asserted at
`tests/calendar-link-route.test.ts:201-206`).

### The adjacent decisions that make the pattern safe

**Live state, not frozen state.** The row is re-read on every request, and every field the response
depends on comes from that read — owner, `due_at`, `lead_minutes`, `status`, `schedule_generation`. A
completed or unscheduled task serves a 410 closed page rather than an event
(`app/api/calendar-link/[token]/route.ts:53`), and that check sits *above* the `?format=ics` branch at
`:56`, so a stale download URL cannot outlive the task either
(`tests/calendar-link-route.test.ts:177`). This is the same late-binding rule as
`docs/solutions/architecture-patterns/late-bound-telegram-task-audio-recall.md`: queued or sent
content must not outlive the state that authorized it. The button itself is composed at dispatch, not
at enqueue (`worker/voice-notes/message-outbox-dispatcher.ts:340-349`), against the owner already on the claimed outbox row and
the due time joined into the claim (`worker/voice-notes/command-repository.ts:2825-2836`,
`worker/voice-notes/command-repository.ts:4073-4083`) — which is why reminder rows queued before this change
gain the button without a backfill.

**Content minimization.** A public route's disclosure budget is whatever its query selects. This one
returns a truncated English translation and a formatted due time
(`app/api/calendar-link/[token]/route.ts:55`, `:108-120`); the `.ics` adds only the schedule's own
metadata — the reminder offset, the schedule generation as `SEQUENCE`, and the instruction id already
present in the URL (`worker/voice-notes/calendar-link.ts:80-87`). Never the original transcript, never
an employee or CEO name, never a raw Telegram id (`tests/calendar-link-route.test.ts:256`).

**Referrer discipline.** The path segment *is* the bearer token, so it must never ride a `Referer`
header off-platform. Every response sets `Referrer-Policy: no-referrer` alongside
`Cache-Control: private, no-store` (`app/api/calendar-link/[token]/route.ts:10-16`), the page repeats
it as a meta tag because Telegram's in-app browser is the first client and the meta tag survives paths
where headers do not (`:175`), and the Google Calendar link carries `rel="noreferrer"` (`:115`). The
`.ics` link is relative (`href="?format=ics"`), so the token stays in the address bar and out of the
page body.

**A landing page, not a direct `text/calendar` response.** Telegram's in-app browser handles a direct
`.ics` inconsistently, especially on iOS. One button therefore opens a self-contained HTML page
offering both an `.ics` download and a Google quick-add
(`app/api/calendar-link/[token]/route.ts:56-73`, `:108-120`).

**Fail closed on rejection, fail *open* on infrastructure.** A config error, a runtime-dependency
error, or a thrown database read returns 503, never 404
(`app/api/calendar-link/[token]/route.ts:19-27`, `:36-38`; asserted at
`tests/calendar-link-route.test.ts:287`). A database outage must not read to the employee as "your
link was revoked" — those are different facts and they need different pages.

## Why This Matters

Reverse the two statements and everything still compiles, every test that only checks the happy path
still passes, and the security property silently disappears.

If the employee id travels in the URL and the signature is verified before the read, the signature
proves only that this `(task, employee)` pair was signed *once*. It never proves the pairing is still
true. Reassignment then cannot revoke anything: the previous owner's link keeps verifying forever,
because the input it verifies against is the input they hold, not the input the database holds. To get
revocation back you need a stored token, a revocation table, a migration, and a write on every
ownership move — the exact cost this design was built to avoid. And the branch order leaks: a valid
signature over a task that no longer exists takes a different path from an invalid signature, which
turns the route into an existence oracle.

The failure mode is worse than a normal authorization bug because there is no error to notice. A link
that should have died at reassignment simply keeps working. Nothing logs, nothing 500s, no test fails
unless a test specifically asserts that a previous owner's token stops verifying — which is why both
suites assert exactly that: `tests/calendar-link-route.test.ts:208-217` (stale token 404, freshly
minted token 200 for the same task) and `tests/calendar-link.integration.test.ts:162-180`, which does
it against a real reassignment through `mutateInstruction` and comments the point precisely: *nothing
was revoked; the signing input moved, so the old link simply no longer matches.*

The ordering also mirrors an ownership check the system already enforces elsewhere. The Done callback
re-reads `employee_id` inside the transaction and denies a tap from anyone else
(`worker/voice-notes/command-repository.ts:597-605`). The calendar link is the same check expressed
through a signature instead of a session, which is what makes it usable from a URL button that carries
no identity.

### Residual exposure, stated plainly

Within one owner's tenure the link stays valid for anyone the DM was forwarded to, for as long as the
task stays open and scheduled. There is no independent expiry — nothing in the signed message bounds
time, so nothing in verification can. Content minimization is the only thing bounding that exposure,
which is why the disclosure set is as narrow as it is. If a deployment needs a hard lifetime, the
expiry has to become part of the signed message and part of the live check; it cannot be bolted on at
the edge.

### Secret entropy is now a different question

Signing links puts valid HMAC samples over a known message format into employees' chat history. The
audit-pseudonym use of the same secret never did that — pseudonyms stay server-side
(`worker/voice-notes/auth.ts:21-30`). `VOICE_DEMO_AUDIT_HMAC_SECRET` is validated only for length,
16 to 256 characters, and for differing from the webhook secret
(`worker/voice-notes/config.ts:167-172`). Neither check bounds entropy, so the config floor permits a
guessable passphrase. It must now be a high-entropy random value, and rotating it invalidates every
calendar link already sent (`docs/PROJECT_DOCUMENTATION.md:415`). Reusing an existing secret for a new
signing surface is cheap; re-evaluating that secret's threat model is the part that is easy to skip.

## When to Apply

Apply this when a link, token, or QR code must encode a *relationship that can change* rather than a
fixed fact — the current owner of a task, the current member of a group, the current holder of a
seat — and specifically when all of these hold:

- the recipient's identity is knowable server-side at request time from the resource itself;
- a change in that relationship must revoke previously issued links;
- issuing state (a token table, a revocation list) is unaffordable or undesirable; and
- the resource is cheap to read before any cryptographic work.

The check is one question: **is the signed input something I can re-derive from live state, or
something the client tells me?** Re-derived means the signature enforces a live property. Client-told
means it enforces a historical one.

Do not reach for it when:

- **the link must survive the relationship change** — a receipt or an audit export should keep working
  after reassignment, so its signature should cover immutable inputs and the read should not gate it;
- **more than one principal may legitimately hold the link** — there is no single owner to recompute
  from, and widening the message to a set reintroduces exactly the state this avoids;
- **you need a hard expiry or one-time use** — HMAC over live state gives neither. Put an expiry
  inside the signed message and check it after verification, or use a stored token;
- **the read is expensive or contended** — the read now happens for every request including forged
  ones. Here it is a single six-column primary-key lookup taking no lock and writing nothing
  (`worker/voice-notes/command-repository.ts:565-572`); a heavier read would turn the public route
  into a denial-of-service surface.

Within this repo, the same reasoning applies to any future employee-facing URL that Telegram opens
directly. Telegram's inline buttons take either `callback_data` or `url`
(`worker/voice-notes/telegram.ts:30-31`, serialized at `:220-228`); the callback path arrives with a
verified Telegram identity, the URL path arrives with none at all. A URL button therefore needs its
authorization carried in the URL and checked against live state, or it has no authorization.

## Examples

### The wrong version — it looks more careful, because it checks the signature first

```ts
// WRONG: the principal rides in the URL, and the signature is verified before any read.
const { instructionId, employeeId, signature } = parseToken(token);
if (!await verifyCalendarLink(secret, instructionId, employeeId, signature)) return notFound();
const task = await commands.getCalendarLinkTask(instructionId, sessionId);
if (!task) return notFound();
```

Outcome: the signature is self-certifying — it attests the pair was signed once, and nothing re-checks
that the pairing still holds.

### The implemented version (`app/api/calendar-link/[token]/route.ts:29-51`)

```ts
const { token } = await context.params;
const parsed = parseToken(token);
if (!parsed) return notFound();

let task;
try {
  task = await deps.commands.getCalendarLinkTask(parsed.instructionId, config.sessionId);
} catch {
  return page(unavailableBody(), 503);
}
if (!task || !task.employeeId) return notFound();
const verified = await verifyCalendarLink(
  config.auditHmacSecret, parsed.instructionId, task.employeeId, parsed.signature,
);
if (!verified) return notFound();
```

Read the branches as a table of what an attacker learns: malformed token, unknown id, foreign session,
pooled task, previous owner's token, and forged signature all produce one response.
`tests/calendar-link-route.test.ts:188-199` asserts that directly — three of those branches return
identical bodies and identical header lists — and `:219-225` and `:227-234` add the pooled task and a
signature minted for a different instruction.

### The mint side omits the button rather than minting an unverifiable one

```ts
// The calendar link is signed over the recipient, and the route verifies it against the
// task's current owner. Team-Pool work has no owner to sign for, so it gets no button.
if (dueAt && options.publicBaseUrl && row.employeeId) {
  keyboard.push([{
    text: "Add to calendar",
    url: buildCalendarLinkUrl(
      options.publicBaseUrl, row.instructionId,
      await signCalendarLink(options.auditSecret, row.instructionId, row.employeeId),
    ),
  }]);
}
```

(`worker/voice-notes/message-outbox-dispatcher.ts:338-349`.) The three conditions are the three ways
the route would refuse anyway: no due time means the 410 closed page, no owner means no signable
input, and no configured base URL means no absolute URL to build. The DM degrades to a due line with a
Done button — the pre-change body plus the new due line, since the button is the only part this
change adds conditionally (`tests/message-outbox-dispatcher.test.ts:155-166`, `:177-191`). `VOXOPS_PUBLIC_URL` is optional and
must be a credential-free HTTPS origin (`worker/voice-notes/config.ts:106-111`, `:255-270`), so a
misconfigured deployment loses the button rather than emitting a link that cannot be trusted.

## Related

- `docs/solutions/architecture-patterns/late-bound-telegram-task-audio-recall.md` — the same
  late-binding rule for a durable-queue path: authorize at dispatch, not at request. This doc is its
  stateless-URL sibling; there the second check is a re-read before send, here it is a re-read before
  verify.
- `docs/solutions/architecture-patterns/superseding-outbox-rows-on-reassignment.md` — what reassignment
  must do to durable rows. Worth reading beside this one: reassignment supersedes queued outbox rows
  there, and revokes already-delivered links here, with no code in common.
- `docs/solutions/workflow-issues/green-test-gates-do-not-prove-a-feature-is-reachable.md` — the
  deployment side of the same route. This doc explains why it needs no session; that one explains
  why it is reachable at all, and why every application test gate stayed green while it was not.
- `docs/PROJECT_DOCUMENTATION.md` section 5.3b — the authoritative product contract for the calendar
  link, including the uniform not-found branch and the disclosure set; `:415-416` records the secret
  entropy and residual-exposure consequences.
- `CLAUDE.md`, `## Access rules` and `## Frontend` — the signed-public auth class, and the
  `excludedPaths` entry the route depends on to stay reachable at all.
- `docs/plans/2026-08-14-001-feat-telegram-add-to-calendar-plan.md` — R9 (referrer discipline), R10
  (revocation on reassignment), and the recorded trade-offs on link lifetime and secret rotation.
