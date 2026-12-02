---
title: macOS-inspired semantic design system and mobile-first dashboard
date: 2026-07-28
last_updated: 2026-11-03
category: architecture-patterns
module: command-dashboard
problem_type: architecture_pattern
component: frontend_stimulus
severity: high
applies_when:
  - "Adding or restyling a command-dashboard component in app/globals.css"
  - "Changing light or dark theme colors"
  - "Adding a compact-screen drill-down, modal editor, or navigation behavior"
  - "Adding a persisted Team accent value"
  - "Changing typography, radii, motion, or responsive breakpoints"
tags: [command-dashboard, design-system, dark-mode, mobile-first, responsive-css]
---

# macOS-inspired semantic design system and mobile-first dashboard

## Context

The five-view dashboard previously mixed visual role and literal color identity.
Tokens such as the old lime and violet aliases sometimes meant a background and
sometimes meant foreground emphasis, while the old ink alias meant both text
and an inverse surface. Dark mode consequently depended on component-specific
patches and could leave the main workspace light or make controls unreadable.
The desktop-first layout also made compact drill-down and editing behavior
inconsistent.

The current system makes visual role, not historical color name, the contract.
Its implementation is centralized in `app/globals.css`, while the existing
React view state remains authoritative across compact and expanded
presentations.

## Guidance

### Use semantic color roles

Reference colors at the top of `app/globals.css` feed theme-dependent semantic
tokens. Component rules use only the semantic layer:

- surfaces: `--bg`, `--surface`, `--surface-raised`, `--surface-sunken`,
  `--surface-control`, and `--surface-inverse`
- content: `--text`, `--text-muted`, `--text-inverse`, and `--border`
- interaction: `--accent`, `--accent-foreground`, `--accent-soft`, and
  `--accent-text`
- state: `--danger`, `--warning`, `--success`, their text counterparts, and
  `--status-neutral`

Every theme-dependent semantic token is defined in both `:root` and `.dark`.
Do not add a component-level `.dark .component` rule. Do not use a color
literal or a reference token such as `--blue-600` outside the token-definition
blocks.

Foreground and fill roles are intentionally separate. During migration, the
old lime fill mapped to `--accent-soft`, not `--accent`, because it carried dark
text. The old violet fill mapped to `--accent` with
`--accent-foreground`. Likewise, the old ink role split into `--text` for
ordinary content, `--surface-inverse` for dark/light inverse controls, and
`--text-inverse` for content on those controls. Preserve those pairings instead
of choosing a token by visual similarity.

### Treat persisted Team accents as data

`departments.accent` is stored as text and defaults to `blue` in
`db/schema.ts`; Team creation currently writes `violet`. The rendered class is
derived from that stored value in `app/page.tsx`, so each sanctioned persisted
value must be included in the dynamic-class inventory and have a defined
`.department-mark.<value>` treatment. The base `.department-mark` rule is the
safe fallback for historical or unexpected values, but it does not replace an
explicit rule and test when a new value becomes supported.

### Keep one interaction state across layout tiers

Author base rules for screens below 640px, enhance at `min-width: 640px`, and
expand at `min-width: 1024px`. Do not introduce another width or a max-width
query. Compact screens use bottom navigation, push-stack drill-downs, and
sheet/dialog editing. Expanded screens reveal the sidebar and inline detail.

The compact push-stack and expanded inline drill-down are two CSS
presentations of the same React component tree and state. Do not render a
second mobile-only detail component: doing so forks mutations, loading state,
stale-selection handling, and the top-level remount contract. Switching among
People, Teams, Calendar, AI Reports, and Manage must still reset that view to
its root.

Keep readable and touch-safe floors:

- no text smaller than 12px;
- text inputs, selects, and textareas at least 16px;
- primary compact touch targets at least 44px;
- safe-area padding on fixed bottom chrome and sheets;
- reduced-motion rules for drill and sheet transitions.

Safe-area padding only works with `viewport-fit=cover`, which `app/layout.tsx`
sets through `export const viewport`. Without it, every `env(safe-area-inset-*)`
resolves to 0 on iOS and the bottom bar sits under the home indicator.

### Keep the compact drill usable for repeated actions

A later review on real phone and tablet widths (2026-11-03) found five ways the
compact drill stack went wrong:

1. **Every save emptied the drill.** `useResource` reported `loading` on each
   new revision, and People and Teams gate on readiness before they check the
   drill. A Close or Re-send therefore unmounted the open conversation and
   threw away its scroll, drafts, and open panels. The hook is now
   stale-while-revalidate: once a path has loaded, newer revisions and failed
   refetches keep the last good data.
2. **Errors were hidden.** The page alert rendered in page flow, beneath the
   fixed drill stack. Errors and the success notice now share the fixed
   `.toast-layer` above every surface.
3. **Sheets were trapped.** The fixed drill stack (z-index 55) is a stacking
   context, so a sheet rendered inside it painted under the bottom bar
   (z-index 80) whatever its own z-index. Div sheets use `OverlayPortal`. The
   portal host lives inside `.command-app`, not `document.body`, so the
   `.dark` tokens still apply.
4. **Back left the app.** There was no history integration, so Android's Back
   gesture closed the dashboard from three levels deep. `useDrillHistory`
   pushes one entry per level and pops one level per browser Back.
5. **A class lost to a structural selector.** `.task-detail-header` declared
   `display: grid`, but `.panel > header` (one element more specific) made it
   flex. The task title was squeezed beside the chips on a phone. If a
   component sits inside `.panel`, check that its display is actually applied.

A `title` tooltip never shows on a touch screen. When a chip's explanation
carries information found nowhere else, render it as visible text.

### Extend the executable guardrail

`tests/design-system.test.ts` parses the stylesheet and component sources. It
guards the live selector inventory, defined and theme-symmetric tokens, retired
aliases, font and size floors, semantic color literals, symmetric radii,
tokenized motion, and the two-breakpoint ladder. Update that test deliberately
when changing the contract; do not weaken it merely to admit a one-off rule.
Component and rendered tests separately protect state reuse and the five-view
shell.

## Why This Matters

A role-aware token system makes the whole dashboard change theme together and
keeps contrast decisions local to a small set of pairings. Mobile-first layout
rules prevent later components from reintroducing horizontal overflow or
desktop-only interactions. Sharing React state across presentations preserves
the operational behavior already tested in People, Teams, and Calendar rather
than creating a second mobile application hidden inside the first.

Persisted accent strings and dynamic class names cross the database/CSS
boundary. Treating them as an explicit allowlist prevents a valid Team record
from silently losing its intended visual treatment.

## When to Apply

- Before adding a new panel, chip, action, navigation item, or status treatment.
- Before changing theme values or introducing a new semantic visual role.
- When a compact workflow needs drill-down, dismissal, editing, or fixed
  controls.
- When accepting or writing a new `departments.accent` value.
- When a design request appears to require a new breakpoint or color literal.

## Examples

Use the role pair that matches the content carried by the fill:

```css
.primary-action {
  background: var(--accent);
  color: var(--accent-foreground);
}

.selected-row {
  background: var(--accent-soft);
  color: var(--text);
}

.inverse-action {
  background: var(--surface-inverse);
  color: var(--text-inverse);
}
```

Add responsive behavior from compact to expanded:

```css
.new-panel { display: grid; grid-template-columns: 1fr; }

@media (min-width: 640px) {
  .new-panel { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}

@media (min-width: 1024px) {
  .new-panel { grid-template-columns: 2fr 1fr; }
}
```

## Completed Implementation

The 2026-07-28 implementation completed all nine units in the accompanying
plan as one consolidated branch:

1. Removed dead selectors and pinned the remaining dynamic class inventory.
2. Replaced the legacy cream/lime/violet/coral aliases with reference
   primitives and theme-dependent semantic roles. Self-hosted Geist, Noto Sans
   Bengali, and Noto Sans Devanagari cover the dashboard's Latin and Indic
   scripts without a font CDN.
3. Rebased typography onto one breakpoint-independent scale with a 12px
   rendered-text floor and 16px compact form controls.
4. Standardized symmetric radii, elevation, inline SVG controls, focus
   treatment, state surfaces, and tokenized motion.
5. Rebuilt the cascade mobile-first around only the 640px and 1024px
   enhancement breakpoints, including safe-area-aware fixed chrome.
6. Added shared compact interaction primitives: bottom navigation,
   push-stack drill-downs, day and context sheets, and native dialog-backed
   Manage forms.
7. Adapted People, Teams, Calendar, AI Reports, and Manage without changing
   their data-loading or mutation contracts.
8. Derived dark mode entirely from semantic tokens, retired component-level
   dark overrides and legacy aliases, and audited both themes for contrast.
9. Updated the repository contract, project documentation, plan/handoff
   records, durable solution guidance, and executable design-system tests.

The implementation review also closed three follow-up defects:

- Photo-context saving, error, and revision-conflict feedback now renders
  inside the active editing sheet; completion and cancellation feedback remains
  visible on the card after the sheet closes.
- The color-literal guard rejects modern functions such as `oklch()`, `hsl()`,
  `lab()`, `lch()`, and `color()` outside token-definition blocks.
- Stale comments describing the retired palette and component-specific dark
  fixes were removed or rewritten in semantic-role terms.

## Verification Record

At completion on 2026-07-28:

- The stakeholder visually accepted the desktop direction, complete dark
  theme, and compact mobile presentation.
- `npm test` passed 627 unit tests and all three rendered-output checks.
- TypeScript and the production Next.js and worker builds passed.
- ESLint reported zero errors; four pre-existing unused-import warnings remain
  in `worker/voice-notes/repository.ts`.
- PostgreSQL integration coverage passed 150 tests and worker/storage
  integration coverage passed 12 tests.
- Automated contrast checks covered all five views in both themes without an
  accessibility violation.

Real-device-only checks remain explicitly unverified: iOS safe-area reporting,
iOS Safari zoom-on-focus behavior, and Android system glyph rendering. Browser
emulation was used for layout, overflow, touch sizing, and theme validation but
is not recorded as proof of those hardware-specific behaviors.

## Related

- `CLAUDE.md`
- `docs/PROJECT_DOCUMENTATION.md`
- `docs/solutions/architecture-patterns/people-teams-command-dashboard.md`
- `docs/plans/2026-07-28-001-refactor-macos-design-system-mobile-plan.md`
