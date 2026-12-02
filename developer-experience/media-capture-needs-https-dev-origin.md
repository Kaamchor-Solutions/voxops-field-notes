---
title: "Media capture needs an HTTPS dev origin, not a plain-HTTP tailnet IP"
date: 2026-08-02
category: developer-experience
module: local-dev-server
problem_type: developer_experience
component: development_workflow
severity: medium
root_cause: incomplete_setup
resolution_type: environment_setup
applies_when:
  - "Building or testing a browser feature that touches navigator.mediaDevices, getUserMedia, or MediaRecorder"
  - "Reaching the dev server over a Tailscale or LAN IP rather than localhost"
  - "A capability-gated control renders on localhost but is silently absent on another dev origin"
  - "Writing a feature detect that hides UI when a Web API is missing"
  - "Needing HTTPS locally when tailscale serve and tailscale cert are both unavailable"
symptoms:
  - "Microphone button absent from the Calendar task composer with no error, warning, or console output"
  - "The same build shows the control at http://localhost:3000 but not at http://<tailnet-ip>:3000"
  - "`navigator.mediaDevices` is undefined on the tailnet origin, so the feature detect resolves false"
  - "Every other dashboard surface (Teams, employees, typed task authoring) works on the same origin"
tags:
  - secure-context
  - getusermedia
  - mediarecorder
  - https-dev-server
  - tailscale
  - next-dev
  - feature-detection
  - dictation
related_components:
  - tooling
  - frontend_stimulus
---

# Media capture needs an HTTPS dev origin, not a plain-HTTP tailnet IP

## Context

Calendar task authoring grew a voice dictation path. `DictationControl` in
`app/components/CalendarView.tsx` records with `MediaRecorder` plus
`navigator.mediaDevices.getUserMedia` and hands the blob to its caller, which posts it to
`POST /api/calendar/dictation`; the response pre-fills the composer for the operator to
approve before saving.

The control is deliberately conditional. It computes

```ts
const supported = typeof MediaRecorder !== "undefined"
  && Boolean(navigator.mediaDevices?.getUserMedia);
```

and returns `null` when that is false. The comment above the component states the intent
plainly: rendered only where the browser can record at all, "everywhere else the composer
is unchanged rather than showing a control that cannot work".

The dev server for this repo is `scripts/dev-tailscale.sh`. It resolves the machine's
Tailscale IPv4 and ends with `exec npx next dev -H "$TS_IP" -p "$PORT"` — plain HTTP,
which it also prints as `http://${TS_IP}:${PORT}`. The narrow bind is a security decision,
not an accident; the header says it "binds Next.js to this machine's Tailscale IP only, so
the dashboard is reachable from your other Tailscale devices and from nowhere else", and
the auth note adds that local bypass means "everyone who can reach the tailnet address
gets operator access. Keep this on a private tailnet; never put it behind
`tailscale funnel`".

Opening the dashboard at `http://<tailnet-ip>:3000/` from a second device, the
microphone button was simply not there. Nothing was logged, nothing failed, and every
other surface behaved. Browsers expose `navigator.mediaDevices` only in a secure context —
HTTPS, or the special-cased `localhost` / `127.0.0.1`. A tailnet or LAN IP over plain
`http://` is not one, no matter how private the network is: the criterion is transport
security, not network privacy. So `navigator.mediaDevices` is `undefined`, `supported` is
false, and a feature detect written for old browsers silently absorbs an environment
problem instead.

## Guidance

Serve the dev origin over HTTPS with a self-signed certificate and Next's built-in
`--experimental-https` flags. Next 16.2.6 is the pinned version and accepts
`--experimental-https`, `--experimental-https-key`, and `--experimental-https-cert`.

```bash
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout dev-key.pem -out dev-cert.pem -days 365 \
  -subj "/CN=<magicdns-name>" \
  -addext "subjectAltName=DNS:<magicdns-name>,DNS:localhost,IP:<tailnet-ip>,IP:127.0.0.1"

npx next dev -H <tailnet-ip> -p 3443 --experimental-https \
  --experimental-https-key dev-key.pem --experimental-https-cert dev-cert.pem
```

Substitute your own machine's MagicDNS name and tailnet IP. Three details carry the whole
fix.

The SANs must cover both the MagicDNS hostname and the raw tailnet IP. Either address may
be typed, and `scripts/dev-tailscale.sh` prints both. A certificate carrying only a CN and
no SAN is rejected outright by Chrome, so trimming that flag reproduces the failure in a
new form.

The bind address stays the Tailscale IP. HTTPS is the change; the exposure surface is not.
Keep `-H` on the tailnet address for the same reason the script does.

The browser shows an interstitial for the self-signed certificate. Accept it once
(Advanced → Proceed) on each device. The origin then qualifies as a secure context,
`navigator.mediaDevices` is populated, and the control renders. Verified by reaching the
running server with `curl -sk https://<tailnet-ip>:3443/` returning HTTP 200, and the
same for the MagicDNS hostname.

Key and certificate are per-developer artifacts. `*.pem` is already in `.gitignore`, so
generating them in the repo root cannot commit them by accident.

### What didn't work

**`tailscale serve --bg --https=443 http://127.0.0.1:3000`** — failed with
`Serve is not enabled on your tailnet.` Serve is a tailnet-level admin toggle owned by the
account owner. Being logged in to the tailnet is not sufficient.

**`tailscale cert <magicdns-name>`** — failed with
`Access denied: cert access denied` and the hint `Use 'sudo tailscale cert ...'`. It
requires root, or a one-time `sudo tailscale set --operator=$USER`. No passwordless sudo
was available. Worth knowing before spending time on it: a real tailnet certificate also
depends on the tailnet's HTTPS-certificates feature being enabled, so root alone is not
necessarily enough either — this path has two administrative gates.

**Binding the dev server to `0.0.0.0`** — considered and rejected. It would make the origin
reachable over the LAN, which does not make it a secure context anyway, and it would break
the posture `scripts/dev-tailscale.sh` was written to hold: local auth bypass means
reachability equals operator access. Widening the bind trades a real security property for
nothing.

## Why This Matters

The failure mode is invisible. There is no error, no console warning, and no degraded state
to notice — the feature is just gone, on a dev origin the developer reaches every day. Time
is spent reading component code and API routes that are both correct.

Every browser API behind a secure-context requirement behaves this way: `getUserMedia`,
geolocation, clipboard read, service workers, WebAuthn, and notifications all disappear
over plain HTTP on a non-localhost address. The symptom is always the same shape — "the
feature silently isn't there" — so recognizing the class is worth more than remembering
this one instance.

A silent feature-detect fallback is the right production behavior and the wrong development
behavior. In production it spares a user a control that cannot work. In development it
merges two very different conditions — "this browser cannot record" and "this origin is not
secure" — into one indistinguishable outcome. `window.isSecureContext` is the exact
discriminator, is available in every browser that matters, and is referenced nowhere in
this repository's source. Distinguishing the two cases, even as a development-only
console warning, converts a silent absence into a one-line diagnosis.

There is a test-coverage angle too. `tests/task-composer-ui.test.tsx` installs a
`MediaRecorder` stub and a `navigator.mediaDevices` shim through a per-test helper — opt-in,
precisely so one test can render with neither present — and removes them in a shared
teardown. That one test exercises the unsupported branch only as "renders nothing"; no test
asserts that the absence carries any explanation, because today it carries none.

This is not the only way dictation dies in development, and the two are worth telling apart
before reaching for either fix. A microphone button that never appears points at the feature
detect — most often an insecure origin, since the same gate also hides the control on a
browser without `MediaRecorder`. A button that appears, opens the permission prompt, and then
goes inert is a different problem entirely, described in
[strict-mode-leaves-mounted-ref-permanently-false](../ui-bugs/strict-mode-leaves-mounted-ref-permanently-false.md).

Finally, the dev tooling has drifted behind the product. `scripts/dev-tailscale.sh` was
written before the app had any media-capture surface, and nothing in the repository
currently documents an HTTPS dev path. A developer hitting this has nothing to find. A
committed HTTPS variant of that script — or a documented flag on it — is a reasonable
follow-up; none exists today.

## When to Apply

- Testing dictation, or any future media-capture surface, from a phone or second machine.
- Any time a browser feature detect fails on a non-localhost dev origin and you have not
  yet confirmed `window.isSecureContext` in that tab's console. Check that first; it is a
  one-line answer.
- Adding a new browser API to this dashboard that is secure-context-gated. Confirm the dev
  path can reach it before wiring the UI, and decide up front whether an unsupported origin
  should render nothing or render an explanation.
- Reviewing a change to `scripts/dev-tailscale.sh`. Anything that widens the bind beyond
  the Tailscale IP needs to answer the local-bypass note in its header first.

## Examples

Diagnosing in the browser console, on the failing origin:

```js
window.isSecureContext            // false over http:// on a tailnet IP
navigator.mediaDevices            // undefined
typeof MediaRecorder              // "function" — the browser can record; the origin can't ask
```

That third line is the whole point: `MediaRecorder` is present, so "this browser is too
old" is not the explanation, and the current feature detect cannot say so because it
collapses both terms into one boolean.

The discriminator, if the gate is ever split:

```ts
const canRecord = typeof MediaRecorder !== "undefined";
const secure = typeof window !== "undefined" && window.isSecureContext;
// canRecord && !secure  →  the origin, not the browser. Say so in development.
```

## Related

- `app/components/CalendarView.tsx` — `DictationControl`, its feature detect and render gate.
- `scripts/dev-tailscale.sh` — the plain-HTTP tailnet dev server and its bind/auth rationale.
- `tests/task-composer-ui.test.tsx` — dictation UI coverage; stubs the recording APIs in setup.
- [manual-deploys-report-success-when-nothing-changed](../workflow-issues/manual-deploys-report-success-when-nothing-changed.md) —
  the other documented case in this repo where tooling reports nothing wrong while nothing works.
- [people-teams-command-dashboard](../architecture-patterns/people-teams-command-dashboard.md) —
  the dashboard's explicit loading/empty/error/success-state contract, which a silent
  `return null` sidesteps.

Merge state: this note lands together with the Calendar dictation feature in the same
change; unmerged as of this writing.
