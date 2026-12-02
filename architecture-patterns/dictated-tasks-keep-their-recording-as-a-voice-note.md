---
title: Dictated tasks keep their recording as a born-ready voice note, rewrapped to Ogg for Telegram
date: 2026-10-20
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: messaging
severity: medium
applies_when:
  - "A task created outside the Telegram voice pipeline needs to be playable (digest Play button, assignment audio push, /tasks replay, timeline player)"
  - "Storing browser-recorded audio that Telegram must later send with sendVoice"
  - "Adding a voice_notes.purpose whose rows are written already finished, never received or queued"
  - "A Telegram surface is missing audio and it is unclear whether the read or the data is at fault"
related_components:
  - background_job
  - frontend_stimulus
tags: [dictation, calendar, voice-notes, purpose, task-audio, upcoming-digest, telegram, sendvoice, webm, ogg, opus, mediarecorder]
---

# Dictated tasks keep their recording as a born-ready voice note, rewrapped to Ogg for Telegram

## Context

PR #78 put a "▶ N" Play button beside every task in the upcoming digest whose recording is still
playable. The next morning's all-teams digest showed full task text but no buttons, and it was
reported as a regression.

It was not one. The button is gated on `task.audioPlayable`
(`composeDigest` in `worker/voice-notes/message-outbox-dispatcher.ts`), which is the full playability predicate
joined through `instructions.voice_note_id` (`digestAudioPlayable` in
`worker/voice-notes/command-repository.ts`). A
read-only production query showed two separate gaps:

- All four tasks in the digest were authored on the Calendar (`assignment_source = 'manual'`,
  `voice_note_id IS NULL`). Calendar dictation transcribed the recording and then threw it away, so
  there was nothing to play.
- The tasks that did have retained Telegram audio had no `due_at`. Both digest reads then
  required `due_at`, so those tasks never appeared. They now have their own scan and a "No due
  date" section, and only while the recording is still playable, so a missing deadline no longer
  hides a voice task and an undated routing failure still cannot spend either budget.

Every playback surface keys off `instructions.voice_note_id`: the digest predicate, the
`task_audio` row that `markMessageDispatched` enqueues after an assignment DM, the `/tasks` replay, and the timeline player. A dictated task had no
voice note, so it could have none of them. The user chose to keep the recording (PR #79). Letting
Telegram voice tasks carry a due date was the other option and was not built.

## Guidance

**Store the recording as a `voice_notes` row, not in a new table.** All four playback surfaces join
`instructions.voice_note_id`. A separate recordings table would need a second source in each of
them. With `purpose = 'dictation'` (`chk_voice_notes_purpose` in `db/schema.ts`, migration 0026), linking the note is the
whole change, and every surface works without a special case.

**The row is written finished.** `insertDictationRecording`
(`worker/voice-notes/postgres-repository.ts`) inserts it as `ready`, already transcribed and
translated. It does not touch `voice_note_outbox` or the session's `accepted_count`/`pending_count`.
The dictation endpoint paid for its provider calls under its own cap, and nothing was received from
Telegram. So the checklist in
[adding-a-voice-note-purpose-means-splitting-every-assignment-default](adding-a-voice-note-purpose-means-splitting-every-assignment-default.md)
mostly does not apply. Receipt caps, receipt context, both terminal checkpoints, and the webhook
acknowledgement are never reached by a row that is never received. A born-ready purpose needs a
different set of sites:

1. Widen `chk_voice_notes_purpose`, and add a preflight probe that inspects the catalog
   (`assertDictationRecordingSchema`). The insert fails open, so if the
   build ships ahead of the migration, every recording would be dropped and nothing else would flag
   it.
2. Exclude the purpose from the Telegram intake feed. `listFeed` lists every active voice note
   (`AND purpose <> 'dictation'`). The receipt-lane checklist does not
   cover this, because a received note belongs in the feed.
3. Label it in the timeline. The `voice_received` entry otherwise says "The voice instruction entered
   processing" (`getInstructionTimeline` adds `source: "dictation"`).
4. Widen the `markPurged` purpose union. Purge, the cleanup route, and the reset script handle the
   row generically. Its key sits under `voice-demo/{session}/`, so the seven-day lifecycle rule and
   the reset's `delete_blobs "$voice_prefix"` both reach it. The reset deletes `instructions` before
   `voice_notes`, and a dictation note has no foreign key back to a task.

**Rewrap browser WebM into Ogg before storing.** Telegram's `sendVoice` plays only OGG/Opus, MP3, or
M4A. Chrome and Firefox `MediaRecorder` both produce `audio/webm;codecs=opus`, which the composer
also prefers (`DICTATION_MIME_TYPES` in `app/components/CalendarView.tsx`). Opus packets are identical in both containers,
so `webmOpusToOgg` (`worker/voice-notes/webm-opus-to-ogg.ts`) walks the EBML tree, takes the
`OpusHead` from `CodecPrivate` and each block's packet, and writes Ogg pages (RFC 7845). It does not
re-encode, and it needs no ffmpeg (the production image has none). Points that are easy to get wrong:

- MediaRecorder writes Segment and Cluster with an unknown size. Walk into master elements rather
  than skipping them by size (`MASTERS`).
- Granule positions count 48 kHz samples, pre-skip included. Read them from each packet's TOC byte
  (`opusPacketSamples`).
- Ogg CRC-32 is polynomial `0x04C11DB7`, with no reflection and a zero init and final XOR. It is not
  zlib's CRC.
- Refuse what you do not understand, such as laced blocks or a non-Opus track, and return
  null. A dropped recording only costs audio. Wrong bytes would make Telegram reject the send.

`prepareDictationAudio` (`worker/voice-notes/dictation-recording.ts`) rewraps WebM, stores Ogg,
M4A, and MP3 as they are, and drops WAV and anything else it does not recognise. `sendVoice` names the upload by MIME type
(`voiceFileName` in `worker/voice-notes/telegram.ts`), so Safari's M4A is not sent as `instruction.ogg`.

**Link at save, and fail open at every step.** The endpoint stores the recording only after both
provider calls succeed, and returns `recordingId` with the prefill. Dictation still creates no work.
The composer sends `dictationRecordingId` with the task. `linkDictationRecording`
(`worker/voice-notes/command-repository.ts`) runs inside `createInstruction`'s transaction. It links only an
unlinked, active `dictation` note in the same session. In every other case the task is created
without audio: a second save from the same composer, a purged note, another session's id, or a
Telegram voice note's id. A blob or insert failure returns `recordingId: null`. If the insert fails
after the upload, the upload is deleted, because no row would ever purge it. A dictation that is
never saved expires unlinked under ordinary voice retention.

## Why This Matters

The playback surfaces are joined on one column. A path that creates a task without populating it is
silently excluded from all of them, and their own tests stay green. The digest code was correct.
Treating the missing buttons as a digest bug would have sent the investigation into code that had
nothing wrong with it.

The WebM point fails silently too. A stored WebM recording plays in the dashboard's `<audio>` player
and in local tests. It breaks only when Telegram receives it, after the operator has left.

## When to Apply

- A new way of creating tasks (import, API, another composer) should produce playable audio. Store a
  voice note and set `voice_note_id`. Do not add a parallel audio source.
- Any browser-recorded audio is headed for `sendVoice`.
- A Telegram surface shows no audio. Query `voice_note_id` and `due_at` on the affected rows before
  changing the surface. The production Postgres firewall does not admit a workstation. This session
  read the rows by running a read-only query inside the worker container with `az containerapp
  exec` (auto memory [claude]).

## Examples

What the production rows looked like (abridged). Every digest task was authored, and the voice tasks
had no due date:

```text
english_translation                              due_at       voice_note_id  assignment_source
Notify me when all vehicles have arrived ...     2026-10-18   null           manual
Discuss the issue about Borali ...               2026-10-22   null           manual
Ashish, please check once what work ...          null         6f07d12e-...   auto
```

Verifying a rewrap with real browser output, not only a synthetic fixture. Record with Playwright's
Chromium (`--use-fake-device-for-media-stream`, on an https origin, because `getUserMedia` needs a
secure context), then:

```bash
ffprobe -v error -show_entries stream=codec_name,channels,duration -of compact out.ogg
ffmpeg -v error -i out.ogg -f null -          # decodes clean
ffmpeg -v error -i in.webm -f s16le - | md5sum # same hash as the .ogg: sample-identical
ffmpeg -v error -i out.ogg -f s16le - | md5sum
```

A Chrome recording decoded sample-identical. An ffmpeg-written WebM differed by about 13 ms of end
trimming. That is WebM `DiscardPadding`, which the rewrap does not carry, and it does not matter here.

The tests that pin the behavior: `tests/webm-opus-to-ogg.test.ts` (unknown-size masters, granules,
CRCs, the 255-segment page limit, refusals, truncation), `tests/dictation-recording.test.ts`, and
`tests/dictation-recording.integration.test.ts` (link, digest `audioPlayable`, the `task_audio`
push, and each refusal case).

## Related

- [adding-a-voice-note-purpose-means-splitting-every-assignment-default](adding-a-voice-note-purpose-means-splitting-every-assignment-default.md):
  the checklist for a purpose that is received through the pipeline. This doc covers the born-ready
  case.
- [enqueue-dependent-rows-in-the-dispatch-transaction](enqueue-dependent-rows-in-the-dispatch-transaction.md):
  the `task_audio` push gated on `voice_note_id`, which dictated tasks now pass.
- [fail-open-profile-reads-need-a-preflight-probe](fail-open-profile-reads-need-a-preflight-probe.md):
  why a fail-open writer still needs a preflight probe, as `assertDictationRecordingSchema` does.
- [late-bound-telegram-task-audio-recall](late-bound-telegram-task-audio-recall.md): the `/tasks`
  replay and the full playability predicate the digest reuses.
- [split-oversize-digest-into-chained-outbox-rows](split-oversize-digest-into-chained-outbox-rows.md):
  the digest Play buttons this work made reachable for dictated tasks.
- [media-capture-needs-https-dev-origin](../developer-experience/media-capture-needs-https-dev-origin.md):
  why recording needs a secure context, in development and in the Playwright check above.
- PR #78 (digest Play buttons), PR #79 (this change).
