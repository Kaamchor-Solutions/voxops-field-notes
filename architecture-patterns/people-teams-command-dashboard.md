---
title: People and Teams command dashboard architecture
date: 2026-07-23
last_updated: 2026-10-11
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: frontend_stimulus
severity: high
applies_when:
  - "Changing the command dashboard hierarchy or adding a drill-down level"
  - "Rendering UI derived from several independently loaded dashboard resources"
  - "Removing a dashboard surface while preserving an underlying API or domain capability"
  - "Deciding whether new work counts as current workload pressure"
  - "Changing command-dashboard structure, data readiness, or drill-down behavior; use the macOS design-system solution for visual and responsive rules"
tags:
  - command-dashboard
  - calendar
  - scheduling
  - people
  - teams
  - instruction-timeline
  - resource-states
  - privacy
---

# People and Teams command dashboard architecture

## Context

The current command dashboard organizes command work around the People and
Teams operational hierarchies while preserving the Node/PostgreSQL command
domain, private instruction timelines, shared conversation detail, workload
drill-downs, directory and team management, and explicit state handling.

The implementation is intentionally client-aggregated for the rehearsal-scale
dataset. Instructions, employees, and departments remain independent protected
API resources, while the browser folds them into person and team workload
views.

The People root was later simplified to remove its large command summary and
persisted end-of-day panel. That presentation decision did not retire
end-of-day reporting: the persisted snapshot route, storage, cutoff workflow,
and direct API coverage remain supported. The current People root starts with
the live all-team report and continues into its attention, pending, drill-down,
and voice-intake workflows.

## Guidance

### Keep the top level a small set of resettable peers

`View` has exactly `People | Teams | Calendar | AI Reports | Manage` (`app/page.tsx:8`). Both
desktop and mobile navigation use that same type and remount the selected
hierarchy with a revision key. Remounting is part of the interaction contract:
returning to a top-level view clears any selected team, person, or task instead
of reopening a stale drill-down.

Calendar was added as a peer rather than embedded inside People deliberately.
A calendar nested under People would have to share the person → task drill
state that the remount contract exists to reset, so selecting a calendar entry
would either clobber or inherit an unrelated person selection. Peer navigation
keeps one drill state per hierarchy.

People owns the organization-wide attention workflow:

- pending, unassigned, failed-delivery, and routing visibility
- the root-level live all-team collation, with its own loading, empty, error,
  and ready states
- inactive employees who still own open work
- person -> task -> conversation navigation
- per-person editing inside the person drill-down
- the folded Telegram voice-intake feed

The People browser no longer fetches or renders the persisted end-of-day
snapshot. `/api/reports/eod` remains an authenticated backend/reporting
contract; removing one page-level consumer is not authority to decommission
that capability.

Calendar owns forward planning:

- scheduled work and recurring occurrences positioned by day and time
- a week agenda for execution beside a month grid for orientation
- a persistent overdue rail that does not change with the range in view
- entry → the same shared task detail

Teams owns department pressure:

- every department remains visible, including zero-open teams
- add and rename operations reuse the department APIs
- team detail adds a person to that team and opens each member's edit sheet,
  reusing the Manage person editors rather than copying them; "remove" is
  deactivate or move, never a hard delete
- team -> member -> task -> conversation navigation
- per-team live-report summaries

Manage owns the directory as a flat system of record:

- team create and inline rename across every team at once
- person create with the Telegram `/start` onboarding note
- an inline-editable row per person covering name, contact, Telegram ID, team
  reassignment, language, and deactivate/reactivate
- every person is listed, including inactive people with no open work, so
  nobody becomes unreachable for editing

### Use one explicit open-work taxonomy, scoped to what is actionable now

Open workload is defined once as `assigned`, `sent`, `pending`, and
`send_failed`, further narrowed to work that is actionable now: unscheduled, or
already due (`isOpenTask` in `app/page.tsx`). Routing work is shown as
processing but does not inflate workload. Unassigned work stays in the
attention bucket rather than being attributed to a person or team. Completed
work is counted separately.

Work scheduled for a future date is deliberately **excluded** from workload
pressure and reported as a separate scheduled-ahead figure. A deep clean due in
twelve days is not pressure today, and counting it would make "workload
pressure" grow with every recurring series an operator adds — the same
false-signal failure the resource-readiness rule below guards against, in the
opposite direction. Overdue work still counts as pressure.

Overdue is derived on read (`due_at` in the past on an open status), never
stored. This keeps the seven-value `INSTRUCTION_STATUSES` union and every
existing status consumer untouched.

Failed delivery deliberately overlaps views: an attributed `send_failed`
instruction contributes to its owner and team workload while also appearing in
Needs attention with a re-send action. Do not sum those surfaces into a single
grand total.

The instructions response includes the configured `maxReminders`
(`app/api/instructions/route.ts:30`) so reminder ratios come from runtime
configuration rather than a UI constant.

### Share task detail across both hierarchies

People and Teams converge on the same `TaskDetail` component
(`app/page.tsx:276`). It renders the multilingual conversation record and maps
status to the available action:

- `unassigned` -> assign and send
- `send_failed` -> re-send
- `completed` -> reopen
- other actionable states -> close

Every open status (`assigned`, `sent`, `pending`, `send_failed`) also carries a
collapsed reassign panel next to that primary action. Reassignment is the human
check on directory-backed routing once a task has an owner: it cancels the previous assignee's undelivered
instruction rows, deletes their pending reminder rows so the non-generation-scoped
reminder keys stay free, and queues one fresh send for the new owner. The current
assignee is excluded from the picker, so reassign stays disjoint from re-send.

Reassignment never teaches routing. A routing decline (`unassigned` with no
`assignment_source`) is answered by the assigner in Telegram, through the
"Not designated" prompt, or by an operator's assign. Either answer is recorded as a
routing lesson. See `routing-decline-designation-and-memory.md`.

A provenance chip beside the status chip states whether routing assigned the work
(`auto`, with the persisted confidence) or an operator did (`manual`). Instructions
predating the `assignment_source` column render no chip rather than guessing.

The timeline is read-only. Mutation success increments the dashboard revision,
which refreshes both the instruction record and its timeline.

### Keep timeline data session-scoped and payload-minimal

The repository contract requires both a session ID and instruction ID
(`worker/voice-notes/dashboard.ts:75`). The PostgreSQL implementation loads
voice processing checkpoints, delivery attempts, employee replies, and
completion, then sorts the combined events by timestamp
(`worker/voice-notes/command-repository.ts:223` and
`worker/voice-notes/command-repository.ts:316`).

The timeline exposes a retention discriminator instead of pretending purged
audio is missing data:

- `retained` permits voice receipt, transcription, and translation events
- `purged` preserves later delivery, reply, and completion history without
  returning deleted voice content
- `not_linked` identifies instructions created without a voice note

Timeline responses exclude Telegram chat/user/message identifiers and sealed
outbox payloads. The API requires viewer access and passes the configured
session ID into the repository (`app/api/instructions/[id]/timeline/route.ts:18`).

### Gate dependent resources before deriving workload

Instructions, employees, and departments load independently. Rendering
derived counts as soon as only one resource is ready produces plausible but
false zero/calm states. `resourceReadiness` gives errors priority, then loading,
and reports ready only after every dependent resource is ready
(`app/page.tsx:133`).

People and Teams gate their aggregate surfaces with this helper. Independent
references keep their own state semantics: the People and team live reports
render through `ResourceBody` rather than converting a fetch failure into
“no report.”

Every drill level also has an explicit stale-selection state. If a refresh
removes the selected person, team, or instruction, the UI explains that the
record is no longer available and provides a back action.

### Remove a presentation slice end to end

When a page-level surface is removed but its underlying capability remains,
trace the browser consumer from fetch to rendered output instead of deleting
markup alone:

1. Remove the page-level resource fetch and the prop/type plumbing that carries
   it into the component.
2. Remove transformation helpers used only by the deleted presentation.
3. Collapse wrappers that no longer represent a multi-panel layout.
4. Delete selectors, dark-mode overrides, and breakpoint rules that cannot
   match surviving markup.
5. Replace obsolete positive tests with a boundary test that proves both the
   unwanted surface is absent and the intended neighboring surface survives.
6. Update current product guidance while preserving historical plans as
   historical records.

For the People simplification, `app/page.tsx` no longer requests
`/api/reports/eod`, passes an EOD resource into `PeopleView`, renders
`people-summary` or `people-eod`, or carries the snapshot-only sorting helper.
`app/globals.css` removes the People-summary, two-column-report, snapshot,
dark-mode, and responsive rules owned by those sections. The surviving
live-report card uses `.people-report-panel` only for spacing before the next
People grid.

This boundary is intentionally asymmetric: the client consumer is gone, while
`app/api/reports/eod/route.ts` and the end-of-day domain remain. A request to
remove a panel must not silently broaden into storage, worker, schema, or API
retirement.

### Fold voice intake without losing failure attention

`VoiceNoteFeed` remains independently stateful inside the default-collapsed
Incoming section. It reports only the number of failed notes through
`onFailedCountChange` (`app/components/VoiceNoteFeed.tsx:58`). A failure
auto-expands the section and leaves a badge when it is collapsed; ordinary
processing activity does not force the manager away from the workload view.

### Treat the semantic CSS in `app/globals.css` as a contract, not decoration

The dashboard has no component-library theme layer: `app/globals.css` owns its
visual system. Every custom property must be defined, every theme-dependent
semantic color must exist in both `:root` and `.dark`, and component rules must
use semantic roles rather than literals or reference-palette tokens. Dark mode
therefore changes the token values once; it does not patch individual
components.

`.panel` has no body padding — each body supplies its own. `.panel > header` is
inset, but the panel itself is only a border, background, and radius. Row-level
classes carry horizontal padding so separators can run full-bleed between them.
A new panel body that forgets this renders flush against the card edge.

Responsive and theme implementation details now live in
`macos-design-system-mobile-first.md`. Keep this entry focused on the People and
Teams data hierarchy and use that solution when adding or restyling
`app/globals.css`.

### Keep the verification layers aligned with the real contracts

The implementation is covered at four levels:

- component rendering for task, person, team, loading, error, empty, retention,
  action, and workload-taxonomy behavior
- a People-root regression that keeps the live report while asserting that the
  command summary, persisted EOD panel, and EOD client request are absent
- API tests for viewer gating, session forwarding, error mapping, and the
  additive instructions envelope, alongside EOD domain and repository coverage
- real PostgreSQL tests for ordered timeline assembly, retention states,
  cross-session rejection, and exclusion of private transport data
- production Next.js/worker builds plus source-level rendered-shell checks for
  the exact five-tab shell

For this kind of UI removal, run the focused People component suite, the
rendered-source checks, typecheck, production build, and lint. Source and build
verification do not replace a ready-state browser check against a working
PostgreSQL environment, and neither proves that a hosted deployment contains
the uncommitted change.

## Why This Matters

The two hierarchies are alternative ways to reach the same command records, not
separate products. Sharing task detail and status semantics prevents People and
Teams from drifting. Explicit resource readiness prevents operationally
dangerous false calm states, while the timeline boundary makes the richer UI
possible without leaking Telegram transport identifiers or retained provider
payloads.

Removing a presentation slice end to end also keeps the browser contract
honest. A deleted card should not leave an authenticated request, unused
resource state, stale CSS, or tests that preserve the retired presentation.
Conversely, deleting one consumer should not erase a backend capability that
was not part of the product decision.

## When to Apply

- When adding a new workload count, derive it from the shared open-work
  taxonomy, and decide explicitly whether future-dated work belongs in it.
- When adding a lifecycle state that a reader could compute from existing
  columns, derive it on read instead of widening the status union.
- When a panel depends on multiple API resources, gate aggregation until every
  dependency is ready.
- When removing a panel, trace and remove its client fetch, props, types,
  helpers, layout wrappers, styles, and UI tests while separately deciding
  whether the backend capability remains supported.
- When adding a new conversation event, extend the domain timeline union, the
  repository assembly, the UI renderer, and both API and PostgreSQL tests.
- When adding another entry path to a task, route it through the shared person
  and task detail rather than copying the conversation UI.
- When a resource can disappear after refresh, preserve the selected ID long
  enough to render a stale-selection explanation.
- When adding or restyling a rule in `app/globals.css`, follow
  `macos-design-system-mobile-first.md`; confirm every `var()` is declared and
  give a panel body its own horizontal padding.
- When a CSS edit appears not to take effect, check the served bundle before
  changing the CSS again — see the dev-server note in Examples.
- When adding an outbox message kind whose row can be superseded before it
  dispatches, scope its message key to a generation counter and bump that
  counter on every path that invalidates it. A non-generation-scoped key forces
  `DELETE` instead of `cancel`, because a canceled row blocks re-enqueue
  through `ON CONFLICT (message_key) DO NOTHING` forever. A row may also inherit
  that scoping instead of owning it: the assignment-audio companion derives its
  key from the already-generation-scoped instruction send it follows, and is
  never superseded at all because it is created only once that send has
  dispatched and dies at its own dispatch on the ownership re-read. Inheriting
  is fine; having no generation anywhere in the key is what is fatal. See
  `docs/solutions/architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md`.

## Examples

The People root keeps only the live report resource:

```tsx
const live = useResource<{ report: LiveReport }>("/api/reports/live", revision);

<PeopleView
  instructions={instructions}
  employees={employees}
  departments={departments}
  live={live}
  // ...
/>
```

The regression guard asserts survival and absence together:

```ts
expect(html).toContain("people-report");
expect(html).toContain("Truck 12 departed.");
expect(html).not.toContain("people-summary");
expect(html).not.toContain("people-eod");
expect(html).not.toContain("Persisted end-of-day report.");
```

The aggregate readiness pattern is:

```tsx
const readiness = resourceReadiness([instructions, employees, departments]);
if (readiness.state !== "ready") {
  return <ResourceBody resource={readiness} empty={false} emptyText="No data yet.">
    {null}
  </ResourceBody>;
}
```

The timeline privacy boundary is:

```ts
getInstructionTimeline(sessionId: string, instructionId: string)
```

Callers supply the active session; the returned event union contains business
content and lifecycle timestamps, never Telegram transport identifiers or
outbox payload JSON.

Turbopack's CSS hot reload does not reliably pick up edits to
`app/globals.css`. It can emit a chunk from a snapshot taken mid-edit and then
serve that frozen chunk indefinitely — `touch` produces a byte-identical bundle,
and restarting with the generated Turbopack cache cleared is not enough. Verify what
is actually being served before assuming the CSS is wrong:

```bash
CSS=$(curl -s http://<host>:<port>/ \
  | grep -o '/_next/static/chunks/app_globals[^"]*\.css' | head -1)
curl -s "http://<host>:<port>$CSS" | grep -c 'your-new-class'
```

A `0` means the bundle is stale, not that the rule is broken. The fix is
`rm -rf .next` and a full dev-server restart, then a hard refresh in the browser
to drop the cached stylesheet.

## Related

- `docs/solutions/architecture-patterns/routing-decline-designation-and-memory.md`
- `docs/plans/2026-07-23-001-feat-people-teams-drilldown-plan.md`
- `docs/plans/2026-07-25-001-feat-scheduled-reminders-calendar-plan.md`
- `docs/solutions/architecture-patterns/macos-design-system-mobile-first.md`
- `docs/PROJECT_DOCUMENTATION.md`
- `CLAUDE.md`
