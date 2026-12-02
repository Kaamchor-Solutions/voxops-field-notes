---
title: Silent voice drops hid a paused intake and a directory ID miss
date: 2026-10-15
category: workflow-issues
module: telegram-webhook
problem_type: integration_issue
component: background_job
symptoms:
  - "A manager sent a voice instruction in their private chat with the bot: no reply, no task DM to the assignee, nothing on the dashboard."
  - "The only log line was {\"event\":\"ceo_voice_rejected\",\"reason\":\"chat_not_allowed\"}, from a sender who was not the CEO."
  - "Preflight was green and ready: true while reporting ingestionEnabled: false."
root_cause: missing_observability
resolution_type: code_fix
severity: high
related_components:
  - telegram-webhook
  - dashboard
tags:
  - telegram
  - voice
  - observability
  - directory
---

## What happened

The voice note was lost to two separate failures, and neither one left a usable trace.

1. **Voice intake was off.** `voice_demo_sessions.ingestion_enabled` is a database row, not the
   `VOICE_DEMO_INGESTION_ENABLED` env var. A revival or demo reset leaves it `false` on purpose,
   and the only way to switch it back on was `POST /api/voice-notes/session`. No dashboard surface
   called that route, so after the revival nobody turned intake back on. While it is off, receipt
   refuses every voice note, the CEO's included, and the sender gets no reply.
2. **The directory lookup missed the sender.** The webhook logged `ceo_voice_rejected` for every
   voice that came from outside the group, whoever sent it. After that, the remaining exits
   returned `OK` without logging anything: wrong chat, media caps, and an employee not found by
   Telegram ID. The employee API accepted any digit string as a Telegram ID, so a pasted phone
   number passed validation, but it can never equal `String(from.id)`.

## Fix

- Every employee voice exit logs `employee_voice_dropped` with a reason category, origin, and
  role, and never an identifier. `ceo_voice_rejected` is now logged only for allowlisted senders.
- A known employee whose voice is not taken gets a one-line reason in their DM: cap reached,
  reply not assignable, or capacity/intake paused. An unknown sender's DM voice gets the capped
  `/start` echo of their own ID.
- Manage has a Voice intake switch, and People shows a banner while intake is paused.
- The Telegram ID validator rejects IDs with a leading zero and IDs that match the contact number.

## Lesson

A silent `return OK` keeps an untrusted webhook safe, but it is the wrong default for a sender you
have already identified. Once the directory knows who is speaking, every way of declining them
needs a reason in the logs and a reason in their chat. Without that, a misconfiguration looks the
same as a bot that is down.

A readiness flag that lives in the database also needs a visible control and status on the
dashboard. If the only way to change it is an API call, the stack can sit switched off with
nobody noticing.
