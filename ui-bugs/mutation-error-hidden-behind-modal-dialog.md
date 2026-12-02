---
title: "A page-level mutation error is invisible while a modal dialog is open"
date: 2026-10-14
category: ui-bugs
module: command-dashboard
problem_type: ui_bug
component: frontend_stimulus
severity: high
symptoms:
  - "An operator fills the Add person dialog, clicks the enabled Add person button, and nothing visible happens"
  - "The typed details stay in the form; no error, no success toast"
  - "On success the dialog also stayed open, so the Employee added toast was hidden too"
root_cause: logic_error
resolution_type: code_fix
tags:
  - dialog
  - show-modal
  - top-layer
  - mutation-error
  - silent-failure
  - manage-form-dialog
---

# A page-level mutation error is invisible while a modal dialog is open

## Problem

The dashboard's shared `mutate` helper in `app/page.tsx` reports a failure by setting
`mutationError`. That value renders as `<div className="page-alert error">` inside `<main>`.
Every create and edit form in Manage and Teams sits in a native `<dialog>` opened with
`showModal()`. That puts the form in the browser's top layer, above the backdrop. So when
`POST /api/employees` was rejected (for example, a viewer-role user gets a 403, or the
Telegram ID already exists), the alert appeared behind the modal. To the user the button
did nothing. The success toast was hidden the same way, because no create form closed its
dialog.

## What Didn't Work

The form itself was not at fault. The button was enabled, which meant every field passed
the client check and the request did reach the server. Looking for a broken submit handler
or a field validation bug is a dead end. The useful question is where the server's error
message is rendered.

## Solution

- `MutationErrorContext` (`{ error, clear }`) wraps the dashboard's `<main>`.
  `<DialogMutationError/>` repeats the current error inside the dialog sheet.
  `ManageFormDialog` and `DeleteTaskDialog` render it and call `clear()` when they open, so
  an error from an earlier action never shows up in a new dialog. While a modal is open,
  only that dialog can start a mutation, so any error shown in it belongs to it.
- `ManageDialogCloseContext` gives each create form (person, team, repeating task,
  dashboard user, glossary term) the close function for its dialog. The form calls it when
  `onMutate` resolves `true`, which makes the success toast visible.
- `.manage-form-sheet .dialog-alert` cancels the page alert's negative top margin.
- `tests/dashboard-ui.test.tsx` adds "shows a rejected add inside the open dialog and closes
  it once the add succeeds".

## Prevention

Any new `showModal()` dialog that triggers a mutation must render `<DialogMutationError/>`
and clear the error when it opens. If it builds its own dialog shell instead of using
`ManageFormDialog`, follow `DeleteTaskDialog`'s pattern. Any feedback that lives in `<main>`
(page alert, toast) is invisible while a modal is open.
