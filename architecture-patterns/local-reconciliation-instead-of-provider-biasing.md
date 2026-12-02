---
title: "Reconciling locally instead of paying a provider to bias"
date: 2026-07-26
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: ai_pipeline
severity: medium
applies_when:
  - "A provider offers a paid accuracy knob and the same result can be derived downstream"
  - "Fuzzy-matching text in Indic or other combining-mark scripts"
  - "Deciding whether a derived correction should rewrite its source"
  - "Adding a column that embeds content another column is purged for"
tags:
  - translation
  - transcription
  - fuzzy-matching
  - unicode
  - cost
  - privacy
  - postgres
---

# Reconciling locally instead of paying a provider to bias

## Context

Pinned glossary terms rode the *translation* prompt, but the error they exist to fix happens
one step earlier: an accent makes speech recognition mis-hear a word, so the term never
appears in the form the glossary lists. ElevenLabs sells the obvious fix — `keyterms`
biasing — at **+20% on every transcription**, forever, to catch an occasional word.

The same reconciliation can be done locally, after the fact, for nothing.

## Decision 1: derive downstream rather than pay upstream

The matcher runs in the translation pulse, where the glossary is **already loaded**. No new
provider call, no new database read, no new query — the only cost is CPU over 60 terms and a
short transcript.

Be honest about what "free" means: the hint block does add tokens to the OpenAI translation
call that was happening anyway. Bounded by the hint cap times the per-term clamp, that is on
the order of a hundred bytes against a permanent 20% levy on a separate provider.

The general shape: when a provider sells accuracy as a per-call surcharge, check whether the
signal it would inject is already in your possession at a later step. Here the glossary was.

## Decision 2: annotate, never rewrite

The tempting implementation substitutes the corrected term into the transcript. Resist it,
for a reason specific to this codebase: the employee's Telegram DM sends the raw transcript
alongside the English and **hard-fails if it is missing**, and five dashboard surfaces
display it. The transcript is the record of what was said.

So the matcher emits a hint — *the transcript's গুদমটো likely means গুদাম = warehouse* — and
the model receives the true text beside it. A wrong match therefore **degrades**: the model
weighs it and can reject it. A substitution would have corrupted the input silently, with
nothing on any screen to explain the result.

This is the difference between a suggestion and a lie, and it costs nothing to choose.

## Decision 3: code points, not grapheme clusters

Grapheme segmentation is the intuitive choice for Assamese and Hindi, where one visual letter
spans several code points. It is the wrong one, and measurement is the only way to see it:

| Pair | Verdict | code points | graphemes |
|---|---|---|---|
| গুদাম vs গুদম | mis-heard | 0.20 | 0.33 |
| ট্ৰাক vs ট্রাক | mis-heard | 0.20 | **0.50** |
| চাউল vs গুদাম | unrelated | 1.00 | 1.00 |

Grapheme clustering collapses exactly the combining marks that distinguish these words. It
halves the margin, and reduces ট্ৰাক to two units where one edit is already half the word.
Code points keep mis-hearings near 0.20 against unrelated words at 1.00, which a ratio
threshold of a third separates with room on both sides.

Leave a comment saying so. "Use `Intl.Segmenter`, this is Unicode-naive" is exactly the
review note a later reader will write.

## Decision 4: containment, not length, rejects the look-alikes

The dangerous false positive is not an unrelated word — those sit at ratio 1.0 and never come
close. It is a **real, shorter word the term happens to contain**: হাতী (elephant) is one edit
from a transcript saying হাত (hand).

The first guard tried was "a mis-heard word is never shorter than the term." It is wrong: a
mis-hearing that drops a vowel sign also shortens the word (চউল for চাউল), and that is the
main case. The correct guard is **containment** — if the term literally contains the
candidate, the candidate is a real word and the term is a longer one that starts the same
way. Refuse to guess.

Two supporting rules earn their place:

- **A candidate spans at most as many words as the term.** Otherwise a one-word term escapes
  the containment guard by matching across a space: হাতী is one edit from "হাত ধুই" as surely
  as from "হাত".
- **Distance 0 anywhere suppresses the term entirely.** The transcript already contains it,
  inflected or not — গুদামটো contains গুদাম — and the glossary block lists it verbatim. A hint
  would add noise and invite the model to second-guess a correct spelling.

Approximate *substring* matching (Sellers: zero the first row of the edit-distance table) is
what makes the inflection case work at all. Assamese and Hindi suffix heavily, so whole-token
equality would miss every real occurrence.

## Decision 5: a derived column inherits its source's purge obligations

`glossary_matches_json` stores `heardAs` — a verbatim span of the transcript. `markPurged`
nulls `original_transcript`; a derived column quoting it must join that list, or purge
retains the very content it exists to remove.

This is easy to miss because the column reads as metadata. The test for it is cheap and the
regression is silent, which is the worst combination to leave untested.

Storing rather than recomputing also buys a subtler guarantee: written in the same
transaction as `checkpointTranslation`, the record is 1:1 with the translation it explains,
so a **retried** translation replaces its predecessor's matches. An append-only table would
accumulate rows from superseded attempts and show hints that never influenced the surviving
translation — the same "what would match now" bug in a different disguise.

## Also worth knowing

**The deploy failure mode is worse than a 500.** The column is written by the worker, so
shipping code ahead of its migration does not break a read surface — it fails every voice
note's translation checkpoint, three times each, then permanently. Preflight exercised
neither the worker write nor the timeline read, so a count with an `IS NOT NULL` predicate
was added to force Postgres to resolve the column.

**A new timeline entry type has four homes, not two.** The worker union, the client union,
the `TimelineEvent` if/else chain, and a CSS class. The chain's final `else` is the
completion fallback, so a type added to the unions but not the chain renders **silently as
"Completed"**. Assert the negative — that the entry does not render as a closed instruction —
because the positive assertion alone passes if someone renders both.

## See also

- `pinned-glossary-beside-recency-memory.md` — the glossary this reconciles against
- `translation-correction-learning-loop.md` — the fail-open convention both matchers follow
