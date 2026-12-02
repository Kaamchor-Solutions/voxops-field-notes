---
title: "A mounted-flag ref that is never re-armed is permanently false under Strict Mode"
date: 2026-08-02
category: ui-bugs
module: command-dashboard
problem_type: ui_bug
component: frontend_stimulus
severity: high
symptoms:
  - "Microphone button renders and is clickable in `npm run dev`, the browser permission prompt appears, and then nothing happens"
  - "No recording phase, no elapsed timer, and no Stop recording affordance after granting permission"
  - "The OS microphone indicator flickers on and immediately off"
  - "A production build of the same commit records normally"
  - "The whole unit suite passes with the defect present, and two adversarial reviewers of the same component missed it"
root_cause: logic_error
resolution_type: code_fix
related_components:
  - testing_framework
  - development_workflow
tags:
  - react-strict-mode
  - useref
  - use-effect-cleanup
  - component-lifecycle
  - dev-only-bug
  - react-testing-library
  - test-coverage-gap
  - dictation
---

# A mounted-flag ref that is never re-armed is permanently false under Strict Mode

## Problem

`DictationControl` in the Calendar task composer guards its post-`await` work with a
`mountedRef` so a microphone stream acquired after the component went away still gets
released. The flag was initialized with `useRef(true)` and cleared in the effect cleanup,
but never set back to `true` in the effect body. React Strict Mode mounts, unmounts, and
remounts the *same* component instance in development, and refs survive that cycle — so by
the time the operator saw the button, `mountedRef.current` was already `false`. Every
dictation attempt acquired a microphone stream, immediately decided the component was gone,
stopped the tracks, and returned. Voice task authoring was non-functional in `npm run dev`,
and the same commit recorded normally in a production build.

## Symptoms

- The microphone button renders and is clickable; the browser permission prompt appears
  normally.
- After granting permission: no recording phase, no elapsed timer, no `Stop recording`
  label, no error text. The control returns to idle as if nothing was clicked.
- The OS microphone indicator flickers on and off — the stream really is acquired, then
  really is stopped.
- Nothing is logged. `start()` returns through a silent early return, not a `catch`.
- `npm run build && npm run start` on the same commit works. So does every test.

## What Didn't Work

This is the section worth the most, because the defect survived several passes that should
have caught it.

**The test suite passed.** All 755 unit tests across 51 files were green with the bug
present, including dictation tests that exercise `getUserMedia`, `MediaRecorder`, upload,
and track release end to end. (The 756th is the Strict Mode regression test this fix added.)
The suite was not thin here; it was blind to this failure mode.

**Two independent adversarial reviews missed it.** Both were pointed at this exact
component and asked specifically about microphone stream lifecycle — the highest-value
question you could ask of this file. Both found real defects and both fixed them; the fixes
are still in the file, each carrying the comment explaining why it exists:

- A stream leaked when the permission prompt outlived the component.
- A second click during the prompt opened a second stream and orphaned the first, which
  nothing would then stop.
- An unmount stopped the tracks, which fires `stop` by itself, which would have spent a
  dictation cap unit and both provider calls on a prefill no composer was left to receive.
- A failed start dropped the transcript the operator was still reading, so `onStart()` moved
  to run only after a recording actually began.

Two of those four fixes read `mountedRef` — the prompt-outlives-component guard and the
unmount-before-upload guard; the other two use a separate re-entrancy latch and statement
ordering. Reviewers reasoned carefully about *when* the flag should be consulted and never
about *whether it was ever true*. `useRef(true)` reads as an invariant at a glance.

**Why the tests could not see it.** React Testing Library does not wrap the tree in
`<StrictMode>` unless asked: `reactStrictMode` defaults to `false` in its config and must be
opted into per `render` or globally via `configure`. Every dictation test called
`render(<TaskComposer … />)` directly, so every test exercised the single-mount path, where
the effect cleanup never runs before the interaction and `useRef(true)`'s initial value still
holds. Nothing about the ref is wrong on a single mount. The suite was testing a code path
the browser never took in development.

**Nothing in the repo configured this.** `next.config.ts` sets `output` and `turbopack` and
does not mention `reactStrictMode`, so the Next default applies — Strict Mode is on in
development, on React 19.2.6 under Next 16.2.6 (`package.json`). There was no setting to
notice, no diff to review, no explicit opt-in anywhere in the tree. The behavior arrived
entirely from the framework default.

**What actually found it** was not reading the code. It was asking a question about the
*environment*: production works, development does not, so what does development do that
production does not? Strict Mode double-invokes effects. What does a double-invoke do to a
ref that is only ever cleared? That reasoning identified the line before any instrumentation
existed, and the fix was then confirmed empirically — the Strict Mode test was written and
verified to pass, then the fix was temporarily reverted to confirm that the test failed, and
that exactly that one test failed and nothing else did.

## Solution

Re-arm the flag in the effect body, so it is set on every mount rather than once at
initialization.

Before:

```ts
const mountedRef = useRef(true);

useEffect(() => {
  return () => {
    mountedRef.current = false;
    streamRef.current?.getTracks().forEach((track) => track.stop());
    streamRef.current = null;
  };
}, []);
```

After, in `app/components/CalendarView.tsx`:

```ts
// A microphone left live after a failure or an unmount is a privacy problem, so every
// exit path stops the tracks. Strict Mode runs this cleanup against a still-live instance,
// so the flag must be re-armed on mount rather than only at its initial value.
useEffect(() => {
  mountedRef.current = true;
  return () => {
    mountedRef.current = false;
    streamRef.current?.getTracks().forEach((track) => track.stop());
    streamRef.current = null;
  };
}, []);
```

The `useRef(true)` initializer stays, so the flag is also correct before the first effect
flush.

The regression test renders the composer inside `<StrictMode>` and asserts that recording
still completes, in `tests/task-composer-ui.test.tsx`:

```tsx
render(<StrictMode>
  <TaskComposer … onDictate={onDictate} />
</StrictMode>);

await record();

// Strict Mode is the default in dev. Its cleanup runs against a live instance, so a
// mounted flag that is never re-armed would stop every stream right after the prompt.
await waitFor(() => expect(onDictate).toHaveBeenCalledOnce());
expect(getUserMedia).toHaveBeenCalledWith({ audio: true });
expect(track.stop).toHaveBeenCalled();
```

It reuses the existing `installRecorder()` stub and `record()` helper, so it costs one
`render` wrapper and a trimmed assertion list over the test that already existed beside it.

## Why This Works

`useRef(initialValue)` supplies the value for the *first* render of a component instance and
is never consulted again. The ref object is part of the instance's hook state, not of a
mount, so it survives an unmount/remount of that instance.

Strict Mode in development deliberately performs that unmount/remount on the same instance:
it mounts, runs effects, runs every cleanup, then runs the effects again. The cleanup wrote
`mountedRef.current = false`, and no code path afterward wrote `true`. From the second mount
onward — which is the only mount an operator ever interacts with — the flag was a constant
`false`.

That made `start()` a guaranteed no-op with a side effect. It set `startingRef`, cleared the
error, awaited `navigator.mediaDevices.getUserMedia({ audio: true })` — which is what raised
the permission prompt the operator saw — then hit the mounted guard, stopped the tracks it
had just acquired, and returned before `streamRef`, the `MediaRecorder`, or
`setPhase("recording")` were ever reached. No throw, no state change, no message: the
symptom was silence, which is why it read as "the button does nothing" rather than as an
error.

Moving the assignment into the effect body makes the flag describe the *current* mount
instead of the first one. Strict Mode's second effect invocation sets it back to `true`; a
genuine unmount leaves it `false` and its cleanup still stops any live tracks. Both
`mountedRef` guards keep their meaning, because both wanted "is this instance still mounted"
and now get an answer that tracks reality; the re-entrancy latch and the `onStart()` ordering
never consulted the flag and are unchanged.

Production builds were never affected because Strict Mode's double-invoke is a
development-only behavior. That asymmetry is the whole shape of the bug: the environment
where the feature is developed was the only environment where it was broken.

## Prevention

**A ref used as a mounted / initialized / subscribed / connected flag must be assigned in
the effect body, not only in the initializer.** State the rule in terms of `useRef`
semantics rather than Strict Mode: `useRef(x)` is an initial value, not a per-mount value,
so any flag meaning "the current mount is live" has to be written where mounts happen.
Strict Mode is the common trigger, but so is any remount of the same instance — offscreen or
suspended subtrees resuming, and future React features that reuse instance state, produce
the same cycle. The pattern to look for in review is asymmetry: a ref written in a cleanup
and nowhere else.

**Render at least one lifecycle-sensitive component under `<StrictMode>`.** React Testing
Library's `render()` does not add it unless you pass `reactStrictMode: true` (or wrap the
element yourself), so a suite that never opts in cannot observe this class of defect at all —
and because the defect is development-only, it is also the class most likely to consume an
afternoon before anyone suspects the code. The cost is one wrapper on
one existing test. Apply it wherever a component holds an external resource across an
`await`: media streams, WebSockets, `EventSource`, `IntersectionObserver`, timers whose
handles live in refs, or an in-flight fetch guarded by a mounted check.

**When a fix targets a dev-only behavior, verify the test fails without it.** A test that
renders under `<StrictMode>` passes just as happily against correct and incorrect code if it
does not actually depend on the flag. Reverting the one-line fix and confirming that exactly
one test turns red is what distinguishes a regression test from decoration.

**Calibrate what code review can find.** Two adversarial reviewers, aimed at this file and
this exact concern, fixed four real bugs and walked past this one. That is not a reviewer
failure to correct with more review. Reviewers reason about the code as written, and as
written the code is correct; the defect exists only in interaction with a framework default
that the test environment silently omitted. Defects of this shape — correct code, wrong
environment assumption — are found by asking what the runtime does differently, and by making
the test environment match the runtime, not by looking harder at the diff. When production
and development disagree about a feature, the first question should be what the development
runtime adds, not what the code gets wrong.

## Related Issues

- [media-capture-needs-https-dev-origin](../developer-experience/media-capture-needs-https-dev-origin.md) —
  the other dev-only failure on this same control, where the microphone button was absent
  entirely because `navigator.mediaDevices` is undefined on a plain-HTTP tailnet origin. The
  two are told apart by one question: a button that never appears points at the origin; a
  button that appears and goes inert after the permission prompt points at this. Both are
  environment defects on code that reads as correct.
- The fix and its regression test ship in the pull request that adds Calendar dictation,
  open and unmerged as of this writing.
