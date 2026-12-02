---
title: "Keep a failed outbox mark out of the send's error path"
date: 2026-11-06
category: architecture-patterns
module: voice-notes-worker
problem_type: architecture_pattern
component: background_job
severity: medium
applies_when:
  - "An outbox row is sent to an external service and then marked as sent in the database"
  - "The send and the mark share one try block"
  - "Several rows of one task are dispatched in parallel and write the same key"
related_components:
  - messaging
  - database
tags:
  - outbox
  - mark-message-dispatched
  - serializable
  - duplicate-send
  - telegram
---

# Keep a failed outbox mark out of the send's error path

## Context

`dispatchMessageRow` ran the Telegram send and `markMessageDispatched` inside one `try`. Its `catch`
read every error as a failed send and released the row. So when the mark failed after Telegram
accepted the message, the row went back to the queue and the same message was sent again, up to
`maxAttempts` times. The catch logged nothing, so no worker log showed it.

The mark runs at `SERIALIZABLE`. An `INSERT ... ON CONFLICT DO NOTHING` at that level raises `40001`
when the conflicting row came from a concurrent transaction that its snapshot cannot see. Since a
shared task's DMs all write one leader-copy key, and text rows dispatch in parallel, those marks can
collide, and `withTransactionRetry` gives each only three tries, a few milliseconds apart.

This was found while tracing repeated Team leader messages. It was not the cause of that report, and
PostgreSQL server logs are off, so how often it happened in production is not known.

## Guidance

`markDispatched` is the one mark path for every send site. It now retries only the mark, three tries
with a short wait (`markRetryMs`), and never throws:

```ts
for (let attempt = 1; attempt <= MARK_TRIES; attempt += 1) {
  try { /* mark */ return; } catch { /* wait, then try the mark again */ }
}
options.log?.({ code: "message_outbox_mark_failed_after_send" });
```

Nothing reaches the send's `catch`, so the row is not released.

## Limit

If every try fails, the row stays claimed. Its 30-second lease then expires and it can send again.
This is on purpose: while the database is down, a repeat is better than a lost message. Watch for
`message_outbox_mark_failed_after_send`; each one can mean a repeat.

A Telegram timeout after Telegram did deliver also repeats, because the Bot API has no idempotency
key. This fix does not change that.

## When to Apply

Any new send path must call `markDispatched`, never `repository.markMessageDispatched`. Tests are in
`tests/message-outbox-dispatcher.test.ts` under "a send that reached Telegram".
