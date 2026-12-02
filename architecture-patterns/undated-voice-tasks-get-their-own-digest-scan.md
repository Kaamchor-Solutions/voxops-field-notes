---
title: Undated voice tasks get their own digest scan
date: 2026-10-21
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: messaging
severity: medium
applies_when:
  - "A Telegram voice assignment has a recording and no due time, and the group reminder does not offer Play"
  - "A digest read is about to treat due_at null as either invisible or as one more row in the dated scan"
  - "The bot already replied Received, so the recording exists, and the reminder still has no play button"
related_components:
  - background_job
tags: [upcoming-digest, voice-notes, due-at, play-button, telegram, scan-budget]
---

# Undated voice tasks get their own digest scan

## Context

The all-teams reminder for 21 Oct 2026 printed four Calendar tasks and no Play buttons. About an
hour after PR #79 was live, a manager sent a group voice and the bot answered "Received — follow
progress in VoxOps." That reply is sent only after the voice note row is accepted, so the recording
was stored. The reminder still had nothing to play.

PR #79 keeps a Calendar dictation. It does not change this path. Telegram voices were already
stored. What the reminder reads is a different question from whether the file exists.

## Guidance

**Do not give the voice task a due time so it can enter the dated buckets.** A due time starts the
scheduled-reminder cycle. The task was not given a deadline, and inventing one would DM the owner
about a time nobody set.

**Do not fold undated rows into the dated scan.** Both reads are capped by `DIGEST_SCAN_LIMIT` and
ordered by due instant. Voice tasks have no due instant. Sharing one `LIMIT` lets a day of them
crowd out scheduled work, or the reverse, and a routing failure sorted into that window spends the
budget the way the dated read already refuses to.

**Read them on a second scan, and only when the recording can be played.** `getEmployeeUpcomingDigest`
and `getCeoUpcomingDigest` keep the dated query as it was. The undated query requires `due_at IS
NULL`, an open or Team-Pool row, and `digestAudioPlayable` in the `WHERE`, then orders by
`created_at` descending under the same ceiling. `bucketUpcomingDigestTasks` takes that list as its
own argument, so `truncated` stays the dated scan and `undatedTruncated` is the voice scan.
`composeDigest` prints them last, under "No due date", with no date on the line, and the same ▶
button (`dga:` in the group, `tsk:a:` in an employee digest). Numbering continues, so the button's
number is the task's place in the whole message.

A typed or dictated task whose audio was never stored stays in its dated bucket with no button.
There is nothing to backfill.

## Why This Matters

"Received" proves the voice note. It does not prove the reminder can see the task. The reminder
used to require a due time, and a voice assignment never has one (`createInstructionForVoice` does
not set `due_at`). The four lines in that morning's message were older Calendar tasks with no
recording. Treating the missing buttons as a broken Play path, or as PR #79 having shipped too
late, sends the next change at code that was already doing what it said.

The already-sent reminder is not edited. The next dispatch composes from the live read.

## When to Apply

- A new way of creating work without a due time should appear in the reminder only when it has a
  playable recording. Add it to the undated scan's visibility predicate. Do not drop `due_at IS NOT
  NULL` from the dated query.
- A playability check that lives only in the `SELECT` list will still let unplayable rows spend the
  undated ceiling. The predicate belongs in the `WHERE`.

## Related

- [dictated-tasks-keep-their-recording-as-a-voice-note](dictated-tasks-keep-their-recording-as-a-voice-note.md):
  Calendar dictation audio, and the earlier finding that Telegram voices had audio but no due time.
- [split-oversize-digest-into-chained-outbox-rows](split-oversize-digest-into-chained-outbox-rows.md):
  the Play buttons and the part chain this section reuses.
- [late-bound-telegram-task-audio-recall](late-bound-telegram-task-audio-recall.md): the playability
  predicate the undated scan requires up front.
