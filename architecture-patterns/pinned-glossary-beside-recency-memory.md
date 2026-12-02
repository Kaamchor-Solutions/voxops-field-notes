---
title: "Pairing a durable pinned set with a recency-bounded memory"
date: 2026-07-26
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: ai_pipeline
severity: medium
applies_when:
  - "A recency-bounded prompt memory silently drops knowledge users expect to persist"
  - "Matching a stored language code against a provider-reported one"
  - "Adding a second enrichment read to a paid provider path"
  - "Choosing between a partial and a total unique index for an upsert"
tags:
  - translation
  - learning-loop
  - openai
  - prompt-engineering
  - fail-open
  - postgres
  - unique-index
---

# Pairing a durable pinned set with a recency-bounded memory

## Context

The translation correction loop injects the newest N corrections for a language into each
translation prompt. That is the right shape for *evidence* — a correction says "this note
was translated wrongly" — but it silently fails the case users actually described: "when it
says this in this accent, it always means this."

Recency is the problem. Correct a term, accumulate N newer corrections, and the term stops
teaching. Nothing surfaces the moment it stops. The fix is not a bigger N; it is a second,
differently-shaped store beside the first.

## Decision 1: pin durability separately, don't stretch the recency window

Two stores, read independently, rendered as two blocks:

- **Corrections** — evidence about one note, selected by recency, naturally churning.
- **Glossary terms** — a standing instruction about a word, selected by nothing but being
  active, never aging out.

Raising the correction cap instead would have made every prompt longer for every note,
without ever making any single term reliable. Splitting the concern keeps both bounded, and
makes the operator's intent legible in the data: a row in one table means "this was wrong
once", a row in the other means "this is always true".

The two are read with `Promise.all` and each has its own fail-open guard, so a broken
glossary cannot cost the correction memory and neither can consume a translation attempt.

## Decision 2: normalize the language, or the feature silently never fires

`voice_notes.detected_language_code` holds the raw provider string. ElevenLabs returns
`asm`, `as`, and `as-IN` for the same language depending on the note. The existing
correction memory matches it with `IS NOT DISTINCT FROM` on that raw value, which works only
when the provider happens to emit the identical string twice.

An operator picking "Assamese" from a dropdown produces exactly one string. Inheriting the
raw match would mean their term applies to some notes and not others, with no error, no log
line, and no way to tell from the UI. So the glossary normalizes both sides — lowercase,
strip region, map ISO-639-3 to -1 for the first-class languages — and treats a null as
"every language" rather than "notes with no detected language".

That is a **deliberate divergence from the neighbouring column**, which is exactly the kind
of thing a later consistency pass unifies away. Document the semantic at the column
definition, not just in the query.

Related: a language whose notes bypass the enriched step entirely should be rejected at the
API rather than accepted. English voice notes skip translation, so an English glossary term
could never fire; accepting one would be a silent no-op the operator has no way to diagnose.

## Decision 3: total unique index, so re-pinning reactivates

The obvious index is partial — `UNIQUE (...) WHERE active` — so retiring a term frees its
slot. It also drags in the arbiter trap already documented for series occurrences: a partial
index requires its predicate repeated verbatim in `ON CONFLICT`, or Postgres rejects the
statement outright.

A **total** index over `(session, coalesce(language,''), lower(btrim(term)))` avoids that and
produces a better behaviour: re-pinning a retired term hits the conflict and the `DO UPDATE`
sets `active = true`, so "pin it again" restores it instead of erroring. `coalesce` rather
than `NULLS NOT DISTINCT` keeps the null-language rows deduped and reads identically in the
index and the arbiter.

Case-folding and trimming in the index costs nothing for scripts without case and stops
`Godown`/`godown` both riding the prompt for transliterations.

## Decision 4: a cap that truncates must say so

The prompt read is `ORDER BY created_at DESC LIMIT n`, then reversed before rendering.

- **Newest-first selection** because the failure to avoid is: operator pins a word, nothing
  changes, nothing explains why. A term pinned just now must be inside the cap.
- **Oldest-first rendering** so the block is stable as terms accumulate — existing lines keep
  their position and a new term appends, rather than the whole block reshuffling on each pin.
- **The operator surface states the truncation.** `GET` returns the cap alongside the terms,
  and Manage renders either "N of M available terms reach every translation" or, past the
  cap, "M of N live terms reach each translation — the most recently pinned win." A silent
  cap reads as "everything I pinned is applied".

## Also worth knowing

**Put the affordance where the mistake is noticed.** The glossary's system of record is
Manage, but the moment an operator learns a term is wrong is while correcting a task. A small
pin form inside the correction editor, with the note's language prefilled, posts to the same
endpoint. Without it, most terms would never be recorded — the operator would have to leave
the task, change view, and retype what they were just looking at.

**Deriving the language needed no new query.** The dashboard `Instruction` type carries no
language, but the already-loaded timeline does: its transcription entry records what the
provider detected. Reading it there avoided widening `listInstructions` and its row shape.

**Operator text in a provider prompt is reference data.** Both blocks are labelled as such in
the static instruction string, and the renderer collapses whitespace so a newline in a term
cannot forge an extra glossary line. The API rejects control characters outright — the
collapse is the backstop for rows written any other way.

## See also

- `translation-correction-learning-loop.md` — the recency-bounded half, and why a correction
  is record-only
- `superseding-outbox-rows-on-reassignment.md` — the `ON CONFLICT` arbiter trap in its
  original setting
