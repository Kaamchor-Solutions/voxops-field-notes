---
title: "Closing a human-correction loop around an unsupervised AI step"
date: 2026-07-26
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: ai_pipeline
severity: high
applies_when:
  - "Letting a human correct the output of an automated AI step"
  - "Adding a branch to mutateInstruction, or any dashboard mutation"
  - "Feeding accumulated corrections back into a provider prompt"
  - "Adding a read to the translation, transcription, or routing path"
  - "Deciding whether a corrective action should re-notify a recipient"
tags:
  - translation
  - learning-loop
  - openai
  - prompt-engineering
  - schedule-generation
  - fail-open
  - dashboard-mutation
  - postgres
---

# Closing a human-correction loop around an unsupervised AI step

## Context

VoxOps translates every CEO voice note once, unsupervised, through the OpenAI Responses API.
That single string then drives routing, the employee's Telegram DM, live collation, and EOD
snapshots. Until now there was no way to hear the source, no way to fix a bad translation, and
no way for a fix to prevent the same mistake recurring — Assamese and Hindi site vocabulary was
mistranslated identically, forever.

Adding the loop touched a data model, a dashboard mutation, a provider prompt, a read surface,
and the deploy gate. Three decisions in it are non-obvious and worth reusing.

## Decision 1: a corrective action is record-only unless re-delivery is explicitly chosen

The tempting shape is "correct the text, then re-send the corrected instruction." Resist it.

The employee has already acted on the message they received. A corrected duplicate DM invites
contradictory instructions, and — in this codebase specifically — automatic re-delivery drags in
the entire outbox-supersession problem: cancelling queued rows, bumping the schedule generation,
and deleting reminder rows whose keys are not generation-scoped (see
`superseding-outbox-rows-on-reassignment.md`).

So the correction fixes **what the dashboard and later collation read** and nothing else. Manual
`Re-send` already exists as a deliberate operator action; a manager who does want the assignee to
see the fix taps it. One decision removed an entire class of delivery bugs from the feature.

The same reasoning applies to sealed EOD snapshots: a correction saved after cutoff does not
rewrite the snapshot, because the snapshot records what was known at cutoff. Rewriting it would
destroy its audit value.

## Decision 2: the odd branch must be written fresh, not adapted from its siblings

`PostgresCommandRepository.mutateInstruction` is a long `if/else if` chain. Five of its branches —
assign, reassign, resend, schedule, unschedule — deliberately bump `schedule_generation` and
re-enqueue scheduled reminders. That is correct for them and **wrong** for a correction.

A `schedule_generation` bump on a correction would cancel the queued reminder rows, and because
scheduled-reminder message keys are generation-scoped while the cancelled row retains its key,
the re-enqueue would be silently swallowed by `ON CONFLICT (message_key) DO NOTHING`. The task
would simply stop reminding, with nothing in the logs.

The failure mode is invisible in manual testing and survives a casual code review, because the
adapted branch *looks* like its neighbours. Two defences:

1. Write the new branch from scratch. Copy-paste is the vector.
2. Pin it with a test that snapshots every scheduling, reminder, and status field before the
   mutation and asserts byte-equality after — not just the fields you think are relevant:

```
for (const field of [
  "status", "schedule_generation", "scheduled_reminder_count", "reminder_count",
  "processing_generation", "due_at", "lead_minutes", "pending_since",
  "next_reminder_at", "completed_at", "employee_id", "department_id",
]) expect(after[field]).toEqual(before[field]);
```

That test, plus one asserting zero new `message_outbox` rows, is the highest-value pair in the
feature.

## Decision 3: an enhancement on a paid path must fail open

Correction memory is a database read that happens immediately before the OpenAI translation call.
That call is paid, lease-held, retry-budgeted, and fenced by a processing generation. If the memory
read throws — a missing migration, a connection blip — and the exception propagates, it lands in
the processor's failure path: a translation attempt is consumed, the note may exhaust its retry
budget, and a *quality* feature has broken a *correctness* path.

Wrap it so failure yields an empty list:

```
try { return await repository.listTranslationCorrections({ ... }); }
catch (error) { log("correction_memory_unavailable"); return []; }
```

Test this explicitly. It is the constraint most likely to pass by accident, because the happy path
is green whether or not the guard exists. Assert both that translation still completes *and* that
`recordFailure` was never called.

Two structural properties make the guard cheap. The interface method is optional, so a repository
that predates the loop still satisfies it. And with an empty example list the provider payload is
byte-identical to the pre-loop shape — worth its own test, because it proves an empty or broken
memory can never change translation behavior.

## Decision 4: retrieval-augmented prompting, not fine-tuning

"Train it back" reads as fine-tuning. Fine-tuning needs an export pipeline, a training run, and a
model-version rollout before a single error stops recurring, and the result is opaque.

Storing each correction as a row and injecting the most relevant ones into the prompt improves
behavior on the very next note, is fully inspectable in a request payload, and is reversible by
flipping a row inactive. Selection here is language + recency rather than semantic similarity,
because no vector store exists in this stack and the injected set is capped at ~12 examples —
ranking a set that small is not worth new infrastructure.

Two bounds are mandatory, both through the normal config parser: a cap on example count and a cap
on per-field characters. Without them the prompt grows without limit as corrections accumulate,
turning a quality feature into an unbounded cost regression. Operator-supplied text also lands in a
provider prompt, so label it as reference data and instruct the model not to treat it as
instructions.

## Also worth knowing

**Retention and playability are different questions.** The task timeline reports
`audioAvailable` using the same predicate the audio route uses —
`purge_status = 'active' AND audio_object_key IS NOT NULL AND audio_expires_at > now` — rather than
reusing the coarser `voiceNoteRetention`. Audio expires while the row is still `active`, so
retention alone would render a player that 404s. The two predicates live in different repository
classes and are duplicated by necessity; an expired-audio test pins them together.

**Ordering has a weak tiebreaker.** Corrections sort by `created_at` with a random UUID as
tiebreaker, so same-millisecond corrections order arbitrarily. Real usage never hits this; a
fixed-clock test does immediately. Space the timestamps in tests rather than adding a column.

**Widen the deploy gate with the table.** Per `CLAUDE.md`, preflight's schema coverage is the set
of queries it runs. A new table on a paid path belongs in that `Promise.all` as a **count** (so it
executes on an empty session) and in `checks.bindings.postgres.surfaces`.

## See also

- `routing-decline-designation-and-memory.md` — the same loop applied to routing: a declined voice task asks its assigner for an owner, and each answer becomes a lesson in later routing prompts. It reuses this doc's fail-open, byte-identical, and bounded-example rules, and adds a lock-order rule and a regex-escaping gotcha.
- `superseding-outbox-rows-on-reassignment.md` — why automatic re-delivery was scoped out
- `docs/plans/2026-07-26-001-feat-audio-playback-translation-learning-loop-plan.md`
