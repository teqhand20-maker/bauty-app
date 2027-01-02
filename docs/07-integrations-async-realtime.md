# Integrations, async processing and real-time

**Version:** 1.3 draft · **Date:** 2027-01-02 (roadmap vendors, AI guardrails) · **Modules:** `notification`, `trust`, `geo`, `payment`, `support`

## 1. Principles

- Every vendor sits behind an **adapter interface** in our code (`SmsSender`, `CallMasker`, `KycProvider`), so we can switch vendors or use a fallback without touching domain logic.
- Calls to vendors from request paths have **timeouts** (2–5 s) and **no unbounded retries**. Anything that can wait runs in the worker.
- Retries use exponential backoff with jitter and a retry budget. Every vendor call that creates something carries an idempotency reference.
- Every vendor webhook is signature-verified, stored raw and processed asynchronously (same pattern as 04 §6).
- Vendor credentials live in Secrets Manager, with one secret per vendor per environment.

## 2. Vendor matrix

| Capability | Proposed vendor(s) | Fallback | Notes and compliance |
|---|---|---|---|
| Payments and split | Razorpay Payments with Route | — | See 04 |
| SMS (OTP, transactional) | MSG91 or Gupshup | Second DLT vendor | **TRAI DLT**: register the principal entity, sender header and every template **before** launch. This takes days to weeks, so start early. OTP template content must match the registered template exactly. |
| WhatsApp | WhatsApp Business Platform via a BSP (Gupshup, Interakt, or Meta Cloud API directly) | SMS | Templates need Meta approval. Marketing messages need explicit opt-in and are priced per conversation category. |
| Push | Firebase Cloud Messaging (Android, plus iOS through APNs) | In-app inbox | Data messages for job offers on the professional app, with a high-priority channel. |
| Email | Amazon SES | — | SPF, DKIM and DMARC on the sending domain. Invoices and statements. |
| Call masking | Exotel or Knowlarity | Ops-bridged call | Virtual number pool per city, session per booking (05 §4.1) |
| KYC | IDfy, Signzy or HyperVerge (DigiLocker, PAN, penny drop) | Manual ops review | 05 §3 |
| Background verification | IDfy, AuthBridge or similar | — | 05 §3 |
| Maps | Google Maps Platform: Places Autocomplete, Geocoding, Routes | Haversine estimate | Restrict API keys by app id or bundle and by API. Set budget alerts. |
| Support desk | Freshdesk or Zendesk | Email | **Buy, don't build.** The app creates tickets via API with booking context. Agents get a deep link to the admin booking page. |
| Product analytics | PostHog (can be self-hosted later) or Mixpanel | — | No PII in event properties. User id only. |
| Errors and crashes | Sentry (backend, React Native, Next.js) | Crashlytics | Source maps uploaded in CI |
| E-sign | Through the KYC vendor or Leegality / Digio | — | Professional agreement |

**Roadmap vendors** (not needed for the MVP; [11](11-product-roadmap.md)):

| Capability | Release | Proposed | Notes |
|---|---|---|---|
| WhatsApp Flows (booking over WhatsApp) | R1 | Same BSP as above | Structured forms calling the booking APIs; payment by Razorpay payment link |
| Translation and localisation | R1 | Professional translators plus an i18n platform (Lokalise or Crowdin) | DLT and WhatsApp templates must be registered per language |
| Subscriptions | R2 | Razorpay Subscriptions | UPI Autopay, card e-mandates |
| Data warehouse | R2 | Redshift Serverless (D21) | See 08 §10 |
| LLM for support and ops assistants | R3 | Choose on our own test sets | DPA, data location, no training on our data |
| Skin and hair analysis | R3 | A specialist vendor | Consent, no medical claims |
| AR try-on | R3 | A vendor SDK (runs on device) | Don't build |

**DECISION NEEDED:** pick a vendor for each row. Start DLT registration and WhatsApp BSP onboarding **now**, as they take the longest.

## 3. Async processing

### 3.1 Process layout
- `api` service: HTTP and WebSocket only. It never runs long jobs.
- `worker` service: the same codebase, a different entry point. It runs BullMQ consumers and the outbox dispatcher.
- Both scale independently on ECS. The worker scales on queue depth.

### 3.2 Transactional outbox
A domain change and the events it produces are committed **together**:

```ts
await db.transaction(async (tx) => {
  await bookingRepo.transition(tx, bookingId, 'CONFIRMED', ctx);
  await outbox.add(tx, { aggregate: 'booking', aggregateId: bookingId,
                         type: 'booking.confirmed', payload: {...} });
});
```

The dispatcher runs in the worker:
1. Poll `outbox_event WHERE dispatched_at IS NULL ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED`.
2. Enqueue each event to its BullMQ queue with `jobId = outbox_event.id`, which deduplicates.
3. Set `dispatched_at`.
4. Keep dispatched events for 7 days, then delete them in batches.

Consumers are **idempotent**. Delivery is at-least-once.

### 3.3 Queues

| Queue | Examples | Concurrency | Retry |
|---|---|---|---|
| `payments` | Webhook processing, transfers, refunds | 5 | 8 tries, exponential, then dead-letter and alert |
| `booking-timers` | Hold expiry, offer timeout, deadlines (03 §6) | 20 | 3 tries |
| `allocation` | Offer the next candidate | 10 | 3 tries |
| `notifications` | SMS, WhatsApp, push, email fan-out | 20 | 5 tries; channel fallback |
| `trust` | SOS and safety exit paging, the 90 s escalation, reporter call retries (3 in 5 min), ending masking sessions | 10 | Aggressive, alert on first failure |
| `kyc` | Vendor callbacks, status polling | 5 | 10 tries over 24 h |
| `reports` | Nightly jobs, exports | 2 | 3 tries |

- **Dead-letter:** failed jobs are kept and shown in a Bull Board admin view (internal only). There is a "retry" action with an audit log entry.
- **Redis durability:** ElastiCache with Multi-AZ and AOF where supported. Correctness never depends on Redis alone: timers have a database sweeper (03 §6) and the outbox is in Postgres.
- **Scheduled jobs** (reconciliation, nightly reports) use BullMQ repeatable jobs with a single-runner guard.

## 4. Real-time

| Need | Mechanism |
|---|---|
| Customer sees booking status and the professional's live location while EN_ROUTE | **Socket.IO** over WSS. Room `booking:{id}`. Redis adapter for fan-out across API tasks. ALB with sticky sessions disabled (WebSocket transport only). |
| Professional receives a job offer | **FCM high-priority data message** (works when the app is backgrounded), plus a socket event if the app is open. The offer timer runs on the server. |
| Admin live ops map | Socket.IO room `ops:{city}`. Throttled to one update per professional every 10 s. |
| State after reconnect | The client always fetches `GET /v1/bookings/{id}` on reconnect. Sockets carry hints; REST carries the truth. |

**Location updates:** the professional app sends a location every 15 s while EN_ROUTE (60 s while IN_PROGRESS) through REST `POST /v1/pro/location` in batches when the connection is poor. The server stores the latest position in Redis (`GEOADD` per city) and the trail in Postgres (partitioned by day, 30-day retention), then publishes to the booking room.

**Mobile OS limits:** Android background location needs a foreground service with a persistent notification. iOS needs "Always" permission with a justification string in the App Store review notes. Both are documented in the professional app onboarding.

## 5. Notifications

- **Template registry:** `(event, channel, locale) → template id`, with versioning. Each template maps to its DLT template id, WhatsApp template name or push payload.
- **Routing:** for each event, a channel priority list. Example for `booking.assigned`: push → WhatsApp → SMS. Fall back on delivery failure or after a 60 s receipt timeout for critical events only.
- **Preferences and consent:** transactional messages are always sent; marketing needs opt-in per channel, recorded with a timestamp and source (DPDP and WhatsApp policy).
- **Quiet hours:** no marketing between 21:00 and 09:00 local.
- **Delivery log:** `notification_log` with vendor message id and status callbacks. Kept 90 days.
- **Rebooking reminders (R1):** a daily job in the `notifications` queue picks customers whose service interval is due in 5 days. Sent only with `MARKETING` consent, respecting quiet hours.

### Critical events

| Event | Customer | Professional |
|---|---|---|
| booking.confirmed | push, WhatsApp, email invoice | — |
| offer.created | — | FCM high-priority + sound |
| booking.assigned | push + WhatsApp (professional's name and photo, OTP) | push |
| booking.en_route | push (ETA link) | — |
| booking.reminder (T−2h, T−24h) | push / WhatsApp | push |
| booking.cancelled | push + SMS + refund details | push |
| incident.sos | — | Ops: phone call + push + SMS |
| safety.exit | Neutral notice only: "This booking has ended. Our team will contact you." Never says who reported or why. | Same neutral notice, plus "please pack up and leave" when the professional is the other party. Ops safety on-call: phone call + push, with escalation at 90 s. |
| safety.reporter_unreachable | Push + SMS to the reporter after unanswered calls | Ops lead: page to check the last known location |
| safety.decision_recorded | Refund amount, if any | Payment amount, if any |

## 6. Maps usage and cost control

- **Places Autocomplete** with session tokens, then a single Place Details call per address save.
- **Geocoding** only on address save; results are cached on the address.
- **Routes API:** only for travel confirmation at hold time (03 §3.3) and for the ETA when EN_ROUTE (every 2 min at most).
- Navigation for the professional opens a **deep link** to Google Maps, Apple Maps or Waze. No turn-by-turn in-app.
- Set per-API quotas and billing budget alerts in GCP.

## 7. AI assistants (roadmap R3)

Not in the MVP. Detail: [11 §5](11-product-roadmap.md).

- The AI assistants call the **same public APIs with the same permissions** as the customer, or as the ops user they assist. They have no direct database access.
- **Allowed actions:** booking status, reschedule within policy, refund *status*, FAQs, creating support tickets.
- **Not allowed:** approving refunds or payments, waiving fees, changing booking state on a safety exit, reading safety cases.
- **Safety handover:** safety keywords (in English and each launch language), an SOS, or any booking in `SAFETY_EXIT` route the conversation straight to a person ([05 §10](05-trust-and-safety.md)).
- **Logging:** every conversation is stored with PII redacted, sampled weekly for quality, and kept 90 days.
- **Evaluation:** every model or prompt change is tested against test sets built from real, categorised support tickets before release.
