---
title: "The Not designated prompt seemed to stop because routing confidently assigned work that named no one"
date: 2026-10-31
category: architecture-patterns
module: voice-notes-worker
problem_type: logic_error
component: ai_pipeline
symptoms:
  - "The Telegram \"Not designated\" prompt stopped appearing for voice instructions that named no one"
  - "Voice tasks went straight to an owner the instruction never mentioned"
  - "Every designation tap made more later unnamed tasks auto-assign"
  - "Routing confidence on those picks was 0.70–1.00, mostly 0.9 or higher, above the 0.65 threshold"
root_cause: incorrect_assumption
resolution_type: code_fix
severity: high
related_components:
  - messaging
tags:
  - routing
  - designation-prompt
  - routing-memory
  - llm-validation
  - model-confidence
  - structured-output
---

# The Not designated prompt seemed to stop because routing confidently assigned work that named no one

## Problem

On 2026-10-31 the "Not designated" prompt seemed to have stopped working for voice instructions.
The prompt was healthy. Routing simply almost never declined: the model picked an owner for work
that named nobody, and routing memory taught it to do so more each time someone answered a prompt.

## Symptoms

- On 31 Oct, routing auto-assigned 26 of 30 voice tasks at a self-reported confidence of
  0.70–1.00 (`routing_confidence_ppm` 700000–1000000).
- 13 of the 25 auto-assigned voice tasks contained no active employee's first name. In 11 of
  those 13, the chosen owner already had a routing-memory lesson, and four lessons had been
  written that morning.
- The prompt was sent 4 times that day, and every send was dispatched and answered. No outbox row
  was stuck and no error was logged.
- The prompts the user remembered from the day before were file-brief pickers, which always ask.
  The last voice prompt before 31 Oct was on 27 Oct.

## What Didn't Work

- **Treating it as a delivery bug.** The first hypothesis was a broken prompt pipeline, possibly
  caused by the previous day's Team leader release (#95). Log Analytics and preflight showed
  nothing wrong. Only a read-only production query joining `voice_notes`, `instructions`,
  `designation_prompts`, and `message_outbox` settled it: every decline had produced a prompt,
  there were just very few declines.
- **Raising the confidence threshold.** `VOICE_DEMO_ROUTING_CONFIDENCE_PPM` defaults to 650000
  (`worker/voice-notes/config.ts:288`). The model's self-reported confidence clustered at 0.9–1.0
  on correct and guessed picks alike. Any threshold that stopped the guesses would also have
  stopped picks that really named the person. Self-reported confidence did not separate them.
- **Rewording the prompt alone.** Telling the model to "choose only a named person" is still a
  request the model may ignore, at the same high confidence. The rule had to be checked in code.

## Solution

There were two causes, both in `worker/voice-notes/instruction-router.ts`:

1. Nothing in the routing instructions required the instruction to name the person.
2. The routing-memory instruction licensed generalisation by task type:

   ```text
   When an instruction uses the same name, nickname, place, or kind of task as one of them,
   prefer that example's employee.
   ```

   Each designation tap wrote a `routing_corrections` lesson. The next instruction about the same
   kind of work then went straight to that person with no prompt, so answering prompts made
   prompts rarer. That looked like the feature switching off.

The fix (#97) has the router quote its evidence and the processor verify it:

- The router now returns `mention`, the exact words that name the chosen employee, or null. The
  instructions say to choose an employee only when the instruction names them, by name or by a
  nickname a past correction uses for them. "Kind of task" and "place" are gone from the memory
  instruction (`instruction-router.ts:52`, `:66`). A non-string `mention` is an
  `invalid_response`.
- `namesEmployee` (`worker/voice-notes/instruction-processor.ts:129`) accepts a pick only when
  the normalised mention occurs in the English the router saw, **and** either:
  - a mention word starts with one of the employee's name words. Only name words of at least 3
    characters count (`MIN_NAME_WORD_LENGTH`, `:144`), so "Meera-di", "Meerada", and "Meera ji"
    all match "Meera", while a name part like "Md" matches nothing;
  - or the mention occurs in one of **that employee's own** memory examples. This is the learned
    nickname path: designate "the new boy" once, and the same words route straight through next
    time.
- Anything else declines with the new reason `unnamed` (`:100`), which takes the ordinary decline
  path. `checkpointUnassigned` keeps the proposed Team, the prompt lists that Team's people first,
  and the tap still writes a lesson. The prompt, its tap, and the memory write needed no change.

```ts
const confident = confidencePpm >= dependencies.config.routingConfidencePpm;
const named = valid && namesEmployee(record.englishTranslation, result.mention, selected, memory);
if (!valid || !confident || !named) {
  // ... reason: !valid ? "invalid_assignment" : !confident ? "low_confidence" : "unnamed"
}
```

## Why This Works

The model's output used to carry a judgement (`confidence`) that nothing could check. Now it
carries a claim (`mention`) that code can check against the instruction text and the directory.
A guess based on the kind of work cannot produce a quote that both appears in the instruction and
matches the chosen person's name or one of their lessons, so a guess becomes a decline whatever
confidence the model reports. Confidence still gates, but it only adds to the check.

Restricting the memory path to the chosen employee's own lessons matters. If a mention could match
any lesson, a nickname learned for one person would justify routing to anyone.

## Prevention

- **Don't gate on self-reported model confidence alone.** Wherever an AI step's decision skips a
  human (routing, classification, auto-close), have the model return the evidence it relied on and
  verify that evidence deterministically. Compare the AI Reports case in
  `all-or-nothing-model-output-validation-failed-every-ai-report.md`, the other place this repo
  learned to validate structured model output rather than trust it.
- **Read memory-instruction wording as policy.** "Prefer that example's employee when … kind of
  task" was a rule that widened auto-assignment with every lesson. A feedback loop that teaches
  from corrections must not teach the model to stop asking for them.
- **When "the prompt stopped appearing", count the declines first.** Check how many voice tasks
  declined against how many auto-assigned, and their `routing_confidence_ppm`, before debugging
  delivery. A healthy prompt with almost no declines looks exactly like a broken one.
- Tests that pin the contract:
  - `tests/instruction-router.test.ts`: `mention` is parsed and trimmed; a blank, null, or missing
    mention becomes null; a non-string one is `invalid_response`; the instructions say "only when
    the instruction names them" and no longer say "kind of task".
  - `tests/instruction-processor.test.ts`: a confident pick that names no one, a mention that is
    not in the English, and a non-name mention ("the store") each decline as `unnamed` and keep
    the proposed Team; the "Meera-di", "Meerada", and "Meera ji" variants assign; "the new boy" is
    accepted only through the chosen employee's own lesson.

**Known limit (closed 2026-11-11).** The memory path matched the quoted words anywhere in that
employee's lessons. In November "Ashish" instructions went to Nayan for several days. The probable
cause (not confirmed against production rows) is one lesson for Nayan that contained the word
"Ashish": the model followed the example and the check passed. The memory path now refuses a mention that carries another candidate's directory name or
any digit, and a failed pick still assigns when the mention names exactly one candidate. Operators
can also add a name rule in Manage (`source = 'manual_rule'`) for a nickname or a name the
transcription often gets wrong. The generic-phrase case ("sweep the store") without digits or a
name is still open.

## Related Issues

- `routing-decline-designation-and-memory.md` describes the designation prompt and routing memory
  this fix corrects. Its claim that memory examples help only by fixing misses no longer holds
  without the named-person check.
- `translation-correction-learning-loop.md` is the sibling learning loop. Its fail-open and
  byte-identical-payload contract is unchanged here. An empty memory still sends no
  `pastCorrections`, but the base instructions changed for every call.
- PR #97: "fix: route a voice instruction only to a person it names".
- The read-only production query path used for this diagnosis (container exec with a
  brotli-compressed command, because an uncompressed one over about 2KB gets an IIS 404) is in the
  operator's auto memory, not the repo (auto memory [claude]).
