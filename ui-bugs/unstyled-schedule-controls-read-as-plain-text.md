---
title: "Unstyled schedule controls read as plain text, and a bare \"Close\" read as closing the panel"
date: 2026-11-08
category: ui-bugs
module: command-dashboard
problem_type: ui_bug
component: frontend
severity: medium
symptoms:
  - "In an open conversation, the Schedule panel's date and time look like a line of text, not a field"
  - "\"Set due time\" and \"Update due time\" look like a label, so nobody knows to click them to save"
  - "\"Close\" sits next to the Schedule dropdown and reads as closing the dropdown, not the task"
root_cause: incomplete_setup
resolution_type: code_fix
related_components:
  - design_system
tags:
  - task-detail
  - schedule
  - tailwind-preflight
  - affordance
  - datetime-local
  - dark-mode
  - button-label
---

# Unstyled schedule controls read as plain text, and a bare "Close" read as closing the panel

## Problem

The footer of the task detail (People, Teams, and Calendar all open it) has the task's own
buttons and the Schedule panel side by side. An operator could not tell how to reschedule a
task, and could not tell what "Close" closed.

## Causes

- `app/globals.css` starts with `@import "tailwindcss"`. Tailwind's preflight removes the
  border and background from every `button` and `input`. A control with no rule of its own
  shows as bare text.
- `.schedule-panel` had rules for its summary, form, and hint, but none for its controls. The
  only rule for them was the shared touch-target block (`min-height: 44px; font-size:
  var(--text-root)`), which adds size and nothing else. So the datetime field and its buttons
  showed as text.
- A disabled button with no background looks even more like text. "Update due time" is
  disabled until the time changes, so it read as a label.
- Chrome opens the `datetime-local` picker only from its small calendar icon. A click on the
  value starts editing one part of it, so even the field did not act like something to click.
- The panel had no box. "Close" sat right next to its open summary, so it read as the
  panel's own close control.

## Solution

- The task detail's button now says "Close task". The "Pending today" card in People had the
  same button next to "Open conversation", so it says "Close task" too.
- The Schedule panel is a box like "Move this work", with a summary row and a border under it
  when open. Its controls now group apart from the task's own buttons.
- The date field (`.schedule-input`) has a border and a surface. A click anywhere on it calls
  `showPicker()`, inside `try`/`catch` because the call can throw and older Safari lacks it.
  Typing still works.
- "Set due time" / "Update due time" (`.schedule-save`) is a filled button, and "Clear"
  (`.schedule-clear`) is outlined. They use the footer buttons' size and weight.
- `.task-actions` aligns to the top, so the buttons and both panel summaries sit on one line
  while the open panel extends down.

## Traps

- **A single class loses to the touch-target block.** `.schedule-panel button` is (0,1,1) and
  comes later in the file, so `.schedule-save { font-size }` alone left the buttons at 16px.
  The font rule is scoped as `.schedule-panel .schedule-save` (0,2,0). The 16px minimum is for
  inputs, to stop mobile zoom; buttons can use `--text-xs`.
- **Dark mode hid the calendar icon.** The app sets no `color-scheme`, so the browser draws
  the picker icon dark on a dark field. A `.dark .schedule-input` rule fixed it but failed CI:
  `tests/rendered-html.test.mjs` refuses any `.dark .x` rule, because the theme changes only
  through tokens. The field now reads `color-scheme: var(--control-scheme)`, a token set to
  `light` in `:root` and `dark` in `.dark` and listed in `tests/design-system.test.ts`. Only
  this field uses it. Other native date and time inputs likely have the same issue in dark mode.

## Prevention

- Give every `button`, `input`, and `select` a rule with a border or background. A size-only
  rule is not enough under preflight. Check that a disabled button still looks like a button.
- Name the object on a button that sits next to a panel or dialog: "Close task", "Delete task".
- Check a new control in both themes. Native widgets follow `color-scheme`, not the app's tokens.
