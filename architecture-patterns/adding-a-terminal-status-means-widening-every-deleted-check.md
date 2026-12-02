---
title: "Adding a second terminal status means widening every negative `deleted` check"
date: 2026-10-24
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: persistence
severity: high
applies_when:
  - "Adding a new terminal instructions.status beside the deleted tombstone"
  - "A Telegram tap or dashboard mutation could move a closed row back into open work"
  - "A mutation branch (close, unschedule) checks no status of its own"
  - "Merging a second keyset-paginated source into an existing (timestamp, id) feed"
related_components:
  - messaging
  - background_job
  - frontend_stimulus
tags:
  - terminal-status
  - general-update
  - tombstone
  - status-guard
  - keyset-pagination
  - team-updates
  - outbox
  - telegram
---

# Adding a second terminal status means widening every negative `deleted` check

## Context

The "📣 General update" button (branch `feat/general-update`, PR pending) lets a task's owner say
"this DM was news, not work". The tap ends the task for good and shows the message in the
Team Updates stream of the task's Team. Two design problems came out of it:

1. The task needed a second final status beside the existing `deleted` tombstone. Many code
   paths already guarded against `deleted` by name, and a status they did not know about would
   pass straight through those guards.
2. The Team Updates feed is keyset-paginated on `(received_at, id)` over `photo_submissions`.
   Filed general updates live in a different table (`instruction_general_updates`) and had to
   join that same stream, on the same cursor, without breaking page boundaries.

The new status is declared in `worker/voice-notes/dashboard.ts` (`INSTRUCTION_STATUSES`, about
line 13). `instructions.status` has no CHECK constraint, so the status itself needed no
migration; only the filing table did (`drizzle/postgres/0028_general_updates.sql`).

## Guidance

### 1. A second terminal status: name the set, then hunt the negative checks

Put every "nothing moves a row out of this" status in one named set, and test the set, never a
literal (`worker/voice-notes/command-repository.ts:107`):

```ts
const TERMINAL_STATUSES = new Set<string>(["deleted", "general_update"]);
```

Then find every place that excluded the old tombstone by name. Positive status lists
(`status IN ('assigned','sent','pending')`, `EMPLOYEE_ACTIONABLE_STATUSES`) already exclude a
new value, because it is not in the list. Negative checks do not. Search for these shapes:

```bash
grep -rnE "=== ?\"deleted\"|'deleted'\)|NOT IN \(|IN \('completed', ?'deleted'\)" worker app
```

In this change the widened sites were:

- Telegram taps that outlive the task: `completeInstruction` (Done tap, line ~1283),
  `armPhotoCompletion`, `startTaskNote`, `armTaskReply` (lines ~1326, ~1387, ~1493), and the
  designation tap (line ~5096). Each now returns `"missing"` on `TERMINAL_STATUSES`.
- The `listInstructions` unfiltered path, which skips terminal rows explicitly (line ~2296).
- Outbox: the `claimMessages` pre-cancel now reads
  `i.status IN ('completed', 'deleted', 'general_update')` (line ~5147), so a stale reminder or
  `task_updated` is canceled. The `releaseMessageClaim` park reads
  `status NOT IN ('completed', 'deleted', 'general_update')` (line ~5617), so a failed send
  cannot flip a filed update to `send_failed`.
- The signed calendar link: `CLOSED_STATUSES` in `app/api/calendar-link/[token]/route.ts:18`.

**The Done-tap hazard.** The old DM still carries its Done button. Without the guard, a late
Done tap would reach `markInstructionCompleted` and turn the filed update back into completed
work. The same applies to every other button on that DM.

**One guard for the shared mutation body.** Dashboard mutations all run through
`applyInstructionMutation` (line 3485). Some of its branches (`close`, `unschedule`) check no
status of their own. Do not add a check to each branch. Put one guard right after the
`FOR UPDATE` row load (line ~3516), so every branch, including future ones, refuses:

```ts
if (instruction.status === "general_update") {
  throw new DashboardConflictError("This message was filed as a general update and is no longer a task");
}
```

### 2. Merge a second keyset source in JavaScript, not as a SQL UNION

`listTeamUpdates` (line 2513) keeps its original Team Update query unchanged. A second query
reads `instruction_general_updates` with the same cursor predicate and order (lines ~2580-2606):

```sql
AND (cursorAt IS NULL OR (g.filed_at, g.id) < (cursorAt, cursorId))
ORDER BY g.filed_at DESC, g.id DESC
LIMIT limit + 1
```

Both queries fetch `limit + 1`. The rows are then merged and cut (lines ~2609-2647):

```ts
const stream = [...parents, ...filed].sort((a, b) => {
  const byTime = new Date(b.at).getTime() - new Date(a.at).getTime();
  return byTime !== 0 ? byTime : b.id < a.id ? -1 : b.id > a.id ? 1 : 0;
});
const pageEntries = stream.slice(0, limit);
const last = pageEntries.at(-1);
nextCursor: stream.length > limit && last ? { receivedAt: last.at, id: last.id } : null
```

**Why it is exact.** The global top `limit` items after the cursor come from the two sources.
Each source can contribute at most `limit` of them, and those are its own top `limit` after the
cursor, which the `limit + 1` read contains. So the merged top `limit` is the true page. If the
merged list has more than `limit` entries, at least one more item exists, so a next cursor is
due. The next cursor is the last item on the page, applied to both sources, so the next page
starts at the right point in each.

**The id caveat.** The JS tie-break compares ids by UTF-16 code units. The cursor is compared
in the database as text. These agree only because every id is a lowercase
`crypto.randomUUID()` string (hex digits, hyphens at fixed positions), which sorts the same way
in code-unit order and in the database's text order. If either table ever gets ids of another
shape (mixed case, prefixed, numeric), the comparator and the SQL order can disagree and a page
can skip or repeat an item. The source comment at line ~2607 states this assumption; keep it
true or compare with the database's collation instead.

The page type became a discriminated union: `TeamUpdatePage.updates` is
`Array<TeamUpdate | GeneralUpdate>` (`worker/voice-notes/dashboard.ts:200`), and `GeneralUpdate`
has `kind: "general_update"` (line ~177). The dashboard renders by `kind`.

### Alternatives rejected

- **Reuse `deleted` plus a record table.** Safer, because every guard already handles
  `deleted`. Rejected for meaning: a filing is not a deletion and must not show in the
  Deletion Log or read as removed work.
- **Convert the task into a `photo_submissions` `team_update` parent.** Not possible:
  `employee_id` is NOT NULL there, the CEO (a common sender) is not in the directory, and
  Team Updates carry group-origin invariants that a DM tap does not satisfy.

## Why This Matters

A missed negative check fails silently. Nothing errors; a filed update just comes back as
completed work, a canceled reminder still sends, or a failed send parks the row as
`send_failed`, which puts it back on the dashboard. The UNION rewrite would have touched a
tested query that the photo report reads share in near-identical form; the JS merge leaves it
byte-for-byte unchanged and puts the new risk in one small, testable block.

## When to Apply

- Adding any status that must be final (archived, merged, filed, superseded) next to an
  existing tombstone.
- Adding a shared guard when a mutation body has branches that check no status.
- Adding a second row source to an existing keyset-paginated feed, when both sources can
  produce the same `(time, id)` key shape and the ids sort the same in JS and in the database.
  If the ids do not, compare in SQL instead.

## Examples

`tests/general-update.integration.test.ts` proves both lessons against real PostgreSQL:

- "is final: no tap, outbox event, or dashboard action turns it back into a task" (line 254):
  after `fileGeneralUpdate`, `completeInstruction`, both `startTaskNote` modes,
  `armPhotoCompletion`, and `armTaskReply` return `"missing"`; `close`, `unschedule`, and
  `delete` reject with `DashboardConflictError`; `claimMessages` cancels a queued
  `task_updated`; and `listInstructions` no longer lists the task.
- "pages across both sources without skipping or repeating an item" (line 304) walks the
  merged feed page by page.
- "shows a filing to its Team and to both people, merged in time order with Team Updates"
  (line 278) checks the merge order and the person/Team filters.

The writer itself, `fileGeneralUpdate` (line 1521), shows the full filing in one serializable
transaction: replay and terminal checks, ownership and open checks, withdrawal of queued sends
with the operator delete's per-kind policy, a `schedule_generation` bump, the status change, the
filing row, and the assigner feedback event.

## Related

- `docs/solutions/architecture-patterns/superseding-outbox-rows-on-reassignment.md` — the per-kind withdraw policy `fileGeneralUpdate` reuses, and the `claimMessages` sweep this status widens.
- `docs/solutions/architecture-patterns/one-writer-for-notes-taps-with-last-tap-wins.md` — the same task-DM callback shape (ownership, replay before status).
- `docs/solutions/architecture-patterns/relay-owner-feedback-to-the-task-sender.md` — the relay that tells the sender about the filing.
- `docs/solutions/architecture-patterns/bounded-group-origin-telegram-reporting.md` — the Team Updates lane whose feed now carries a second source.
- `docs/solutions/workflow-issues/reset-script-drifted-from-the-schema-it-empties.md` — why the new table also extended the reset SQL, counts, and test seed.
