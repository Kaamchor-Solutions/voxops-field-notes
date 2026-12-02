---
title: "Split an oversize Telegram message into chained outbox rows, one row per message"
date: 2026-10-18
last_updated: 2026-10-27
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: medium
applies_when:
  - "A message_outbox kind composes text at dispatch that can exceed Telegram's 4096-character limit"
  - "Replacing truncated labels in a Telegram message with full task text"
  - "Deciding whether one outbox row may send more than one Telegram message"
  - "Adding an inline button that must work in the command group and in employee DMs"
  - "Writing integration tests that seed message_outbox rows with day-scoped keys"
tags:
  - message-outbox
  - upcoming-digest
  - telegram
  - message-length
  - continuation-row
  - transaction-boundary
  - task-audio
  - callback-data
  - inline-keyboard
related_components:
  - messaging
  - testing_framework
---

# Split an oversize Telegram message into chained outbox rows, one row per message

## Context

The once-a-day `upcoming_digest` ("Upcoming tasks — all teams" for the CEO group, "Your upcoming
tasks" for an employee) cut each task to a 32-character label ("Notify me when all vehicles hav…").
Readers did not get the context of the task. The user asked for the full English of every task and
a way to play its original recording. With full text, one digest can be longer than one Telegram
message (4096 characters). The user chose to split the digest into more messages, not to trim it.

The `message_outbox` contract stays as it is. One row is delivered as one Telegram message: its
dispatch makes one send (or, for `attachment_ack` and `designation_resolved`, one edit). Claims are
fenced by `claim_token`, and each row has its own attempt counter. Every enqueue is keyed on the
globally unique `message_key` and conflicts on it (`DO NOTHING`, except the `attachment_ack`
revision upsert). A "send N messages" job must fit that contract. It must not loosen it.

## Guidance

**One row per Telegram message. Chain the next row from the checkpoint of the current row.**

1. **The head row reads live data and composes all parts.** `composeDigest` in
   `worker/voice-notes/message-outbox-dispatcher.ts` returns `DigestPart[] | null`.
   `dispatchDigest` sends only the first part.
2. **The remaining parts go into a sealed continuation.** The dispatcher builds a
   `MessageContinuation`: key `${headKey}:p${index + 1}`, payload
   `{ continuation: true, ...sealOutboxPayload({ chatId, headKey, index: index + 1, parts: rest }) }`, and
   passes it to `markDispatched`.
3. **The repository inserts the next row in the transaction that marks this row dispatched.**
   `markMessageDispatched` in `worker/voice-notes/command-repository.ts` takes an optional
   `continuation` argument. After the claim-fenced `UPDATE … SET status = 'dispatched'`, it inserts
   the next `upcoming_digest` row with `ON CONFLICT (message_key) DO NOTHING`. This is the pattern in
   `enqueue-dependent-rows-in-the-dispatch-transaction.md`, applied to a second kind: part k+1 cannot
   exist until part k has a Telegram message id.
4. **A continuation row sends its frozen part and re-checks only the recipient.** An employee row
   calls `getEmployeeUpcomingDigest` again; `null` cancels as `digest_recipient_inactive`. The CEO
   row compares the sealed chat with `allowedChatId`; a mismatch cancels as `digest_chat_revoked`.
   It never composes again, so a live read that is now empty still sends the frozen part.
5. **Make each part readable alone.** Number tasks across the whole digest, so "▶ 4" names the same
   task in every part. A section that splits repeats its heading with " (cont.)". Pack each part
   under `TELEGRAM_TEXT_BUDGET - DIGEST_PART_RESERVE` and at most `DIGEST_MAX_TASKS_PER_PART` tasks, so
   the ▶ keyboard stays small; each part carries only its own tasks' buttons. No section is capped. Stop at `DIGEST_MAX_PARTS`; the last part
   counts what it leaves out ("+N more — see VoxOps"). Cut only a single task that is too long for
   a part on its own, with `fitSection` ("… (full text in VoxOps)").

**Rejected alternative:** one row that sends all parts and records progress in its payload. If the
worker stops between two sends, the claim expires and the retry sends the earlier parts again, and N
sends share one claim and one attempt counter. With chained rows, each part has its own claim and
its own retry budget. Delivery is still at least once: a claim lost after a send repeats only that
one part, never parts already delivered. A replayed checkpoint stops at the claim fence, with
`ON CONFLICT` behind it, so at most one next row is ever created.

### Play buttons in the same change

- Each task whose recording passes the full `getAudioRecord` predicate (`purge_status = 'active'`,
  object key present, `audio_expires_at > now`) gets a "▶ N" button. The digest reads compute this
  as `audioPlayable` with a `LEFT JOIN voice_notes`. A retained note can still have expired audio.
- On an employee DM digest the button is `tsk:a:<id>:<N>`, which reuses the `/tasks` replay path and its
  private-chat ownership check.
- On the group digest the button is `dga:<id>:<N>`; N captions the replayed voice. `handleDigestAudioCallback` in `webhook.ts` accepts
  it only in the configured command chat, from an allowlisted CEO or an active directory employee.
  `enqueueCommandChatTaskAudio` writes a `task_audio` row with `employee_id NULL`,
  `origin: "command_chat"`, and a sealed chat plus the digest part's message id.
  `dispatchCommandChatAudio` re-checks the chat (a mismatch cancels as `task_audio_chat_revoked`)
  and posts the voice as a reply in the group, or "Audio is no longer available." there. `sendVoice` gained `reply_parameters` with
  `allow_sending_without_reply: true`, so a deleted digest part does not block the recording.
- No migration was needed: `message_outbox.kind` has no CHECK constraint.

### Every task listed (2026-10-27 update)

The CEO saw "No due date (18)" with 8 tasks and "+10 more". The cause was a per-section cap
(`DIGEST_BUCKET_LIMITS = { employee: 6, ceo: 8 }`), applied before packing. It was a leftover from the
one-message digest. The chained parts already existed, so the cap only hid tasks. The user asked for
every task, and for the ▶ buttons of each message to match the tasks in that message.

- **Remove the section cap; do not add a second remainder line.** Every task is a `DigestUnit`. The
  only remainder line is the tail on the last part ("+N more — see VoxOps"), whose count is a floor
  when either scan hit `DIGEST_SCAN_LIMIT` (`truncated || undatedTruncated`).
- **Telegram does not split a bot message; it refuses one over 4096 characters.** The packer splits:
  it closes a part when the next task would pass `TELEGRAM_TEXT_BUDGET - DIGEST_PART_RESERVE`. With
  full English, the text limit binds first (about 15–25 tasks a part).
- **Bound the tasks per part as well (`DIGEST_MAX_TASKS_PER_PART = 40`).** With no section cap, a
  part of very short tasks could carry more than 100 ▶ buttons, past Telegram's inline-keyboard size.
  The task bound is part of the same `if` as the text test.
- **Buttons ride with their unit.** A button is attached to the task's unit, and a part's keyboard is
  `partUnits.flatMap(unit => unit.button)`, so a part can never carry another part's buttons. The test
  "gives each part the Play buttons of exactly the tasks it prints" checks the printed numbers against
  the button numbers per part.
- **Raise the part cap with the section cap removed** (`DIGEST_MAX_PARTS` 5 → 10). It is now the only
  bound on message count; 10 stays under Telegram's 20-messages-a-minute group limit, and a 429 is
  retryable.
- **Known effect:** recurring occurrences in "Next 3 days" and "Later" now all print, and those
  sections come before "No due date". A very large digest pushes undated voice tasks into the tail
  count first.

## Why This Matters

- **Idempotency stays row-local.** The claim fence, the attempt counter, and `ON CONFLICT` all work
  per row. Sending several messages from one row breaks each of them differently: every earlier part
  sent again after a crash, one claim covering N sends, and one retry budget shared by N sends.
- **Order is structural.** The outbox claims rows in batches, gives no order across batches, and
  dispatches a batch's text rows concurrently. Enqueueing all parts at once would let part 3 arrive
  before part 2. A row that does not
  exist yet cannot be sent early.
- **Frozen parts keep the chain consistent.** If each part composed again from live data, a task
  completed between part 1 and part 2 would shift the numbering. "▶ 4" in part 1 and task 4 in part
  2 would then name different tasks, and tasks could repeat or disappear at the split. The recipient
  check is the only live check a part needs, because a send to a deactivated employee or a revoked
  chat is a privacy failure.

## When to Apply

- An outbox kind's content can be longer than one provider message (Telegram 4096 characters, a
  caption limit, an SMS segment) and the product wants all of it delivered.
- Any "one job → N external sends" flow where each send returns its own id or can fail on its own.
- Do not apply it when trimming is acceptable. Then use the one-message `fitSection` path, as
  `composeTaskText` does for assignment DMs.

### Gotchas from this change

- `message_key` is unique across all demo sessions, not per session. An integration test in a new
  session still collided with `digest:employee-rita:2026-07-21`, written by an earlier day-close
  test in the same file. Use a distinct day in the key.
- `uq_instructions_voice_note` allows one instruction per voice note. Seed one note per instruction.
- `toHaveBeenCalledWith` treats a trailing `undefined` argument as a mismatch. The dispatcher calls
  `sendMessage` with exactly two arguments when there is no keyboard, and `markMessageDispatched`
  with exactly four when there is no continuation, so existing assertions stay valid.

## Examples

Continuation hand-off in `dispatchDigest`:

```ts
const [part, ...rest] = parts;
const keyboard = digestKeyboard(part.buttons);
const result = keyboard
  ? await telegram.sendMessage(chatId, part.text, { inlineKeyboard: keyboard })
  : await telegram.sendMessage(chatId, part.text);
const next: MessageContinuation | undefined = rest.length
  ? {
      messageKey: `${headKey}:p${index + 1}`,
      payload: {
        continuation: true,
        ...await sealOutboxPayload(
          { chatId, headKey, index: index + 1, parts: rest } satisfies DigestContinuation,
          options.auditSecret,
        ),
      },
    }
  : undefined;
await markDispatched(repository, row, result.messageId, now, options, next);
```

The insert in the same checkpoint transaction, inside `markMessageDispatched`:

```ts
const rows = await tx`
  UPDATE message_outbox SET status = 'dispatched', dispatched_at = ${now},
    claim_token = NULL, claim_expires_at = NULL, updated_at = ${now}
  WHERE id = ${id} AND status = 'dispatching' AND claim_token = ${claimToken}
  RETURNING instruction_id, kind, message_key, employee_id, demo_session_id
`;
const row = rows[0];
if (!row) return false;
if (continuation && row.kind === "upcoming_digest") {
  await tx`
    INSERT INTO message_outbox (id, message_key, kind, demo_session_id, instruction_id,
      employee_id, payload_json, status, available_at, attempts, created_at, updated_at)
    VALUES (${crypto.randomUUID()}, ${continuation.messageKey}, 'upcoming_digest',
      ${row.demo_session_id}, NULL, ${row.employee_id},
      ${JSON.stringify(continuation.payload)}::jsonb, 'pending', ${now}, 0, ${now}, ${now})
    ON CONFLICT (message_key) DO NOTHING
  `;
}
```

Tests:

- `tests/digest-domain.integration.test.ts`, "chains the next digest part in the same checkpoint,
  once": a second `markMessageDispatched` with the same claim returns `false` and writes no row.
  The same `describe` covers `audioPlayable` (expired, purged, typed) and the group replay enqueue
  and resolve.
- `tests/message-outbox-dispatcher.test.ts`, `describe("upcoming-task digests")`: packing, "(cont.)",
  global numbering, the part cap, single-task cutting, chaining, frozen-part dispatch, and
  cancellation for a recipient deactivated mid-chain. `describe("all-teams digest Play taps")`
  covers the group voice reply, unavailable audio, a revoked chat, and work the digest can no longer
  show.

## Related

- `docs/solutions/architecture-patterns/enqueue-dependent-rows-in-the-dispatch-transaction.md` — the
  same mechanism for the `task_audio` companion row. Its claims that every `task_audio` row pins an
  `employee_id`, and that there are two audio origins, predate the `command_chat` origin added here.
- `docs/solutions/architecture-patterns/late-bound-telegram-task-audio-recall.md` — owns the
  `task_audio` replay path, the `tsk:a:` callback, and the 64-byte callback budget. Its rule that
  audio callbacks come only from a private chat predates the `dga:` group callback.
- `docs/solutions/architecture-patterns/superseding-outbox-rows-on-reassignment.md` — key scoping.
  A continuation key derives from its head key, which is day-scoped, so it needs no supersession.
- `docs/solutions/architecture-patterns/routing-decline-designation-and-memory.md` — precedent for a
  sealed payload that addresses the command group rather than a directory employee.
