# Data model and API conventions

**Version:** 1.3 draft · **Date:** 2027-01-02 (MVP data hooks; roadmap tables)

## 1. Core entity relationships

```mermaid
erDiagram
  USER ||--o| CUSTOMER : "is"
  USER ||--o| PROFESSIONAL : "is"
  USER ||--o{ DEVICE : has
  CUSTOMER ||--o{ ADDRESS : has
  CITY ||--o{ SERVICE_ZONE : has
  CITY ||--o{ PRICE_BOOK_ITEM : prices
  CATEGORY ||--o{ SERVICE : contains
  SERVICE ||--o{ PRICE_BOOK_ITEM : "priced in"
  SERVICE ||--o{ SERVICE_ADDON : has
  PROFESSIONAL }o--|| CITY : "works in"
  PROFESSIONAL ||--o{ PROFESSIONAL_SKILL : has
  SERVICE ||--o{ PROFESSIONAL_SKILL : "performed via"
  PROFESSIONAL ||--o{ WEEKLY_SCHEDULE : has
  PROFESSIONAL ||--o{ PROFESSIONAL_BLOCK : "time blocked by"
  PROFESSIONAL ||--o{ KYC_RECORD : has
  CUSTOMER ||--o{ BOOKING : places
  ADDRESS ||--o{ BOOKING : "service at"
  PROFESSIONAL ||--o{ BOOKING : "assigned to"
  BOOKING ||--|{ BOOKING_ITEM : contains
  BOOKING ||--o{ BOOKING_EVENT : "history"
  BOOKING ||--o{ BOOKING_OFFER : "offers"
  BOOKING ||--o| PROFESSIONAL_BLOCK : reserves
  BOOKING ||--o{ PAYMENT : "paid by"
  PAYMENT ||--o{ REFUND : has
  PAYMENT ||--o{ TRANSFER : "split via"
  BOOKING ||--o{ REVIEW : "rated in"
  BOOKING ||--o{ INCIDENT : "may have"
  BOOKING ||--o{ SAFETY_CASE : "may have"
  SAFETY_CASE ||--|{ SAFETY_CASE_ENTRY : "append-only log"
  JOURNAL_ENTRY ||--|{ JOURNAL_LINE : has
  LEDGER_ACCOUNT ||--o{ JOURNAL_LINE : "posted to"
  COUPON ||--o{ COUPON_REDEMPTION : has
  BOOKING ||--o| COUPON_REDEMPTION : uses
```

## 2. Key tables (selected columns)

| Table | Key columns | Notes |
|---|---|---|
| `user` | id, phone_e164 (unique), status, created_at | One identity; roles come from linked profiles plus `user_role` |
| `customer` | user_id (PK/FK), name, email, gender_pref, marketing_consent_at | |
| `address` | id, customer_id, label, line1, landmark, location `geography(Point)`, city_id, zone_id | Encrypted line1 (optional, see 08 §7) |
| `city` | id, name, timezone, currency, slot_grid_min, config jsonb, active | City-level knobs |
| `service_zone` | id, city_id, name, area `geography(MultiPolygon)`, active | GiST index |
| `category`, `service` | id, name, slug, duration_min, active, media | Base catalogue |
| `price_book_item` | city_id, service_id, price_paise, effective_from, effective_to | Price per city |
| `professional` | user_id, city_id, status, home_base `geography(Point)`, max_travel_km, gender, languages[], rating_avg, reliability_score, rzp_linked_account_id, gstin | |
| `professional_skill` | professional_id, service_id, certified_at | |
| `weekly_schedule` | professional_id, weekday, start_local, end_local | |
| `professional_block` | see 03 §4 | **EXCLUDE** constraint |
| `booking` | id, code (human-readable), customer_id, address_id, professional_id, city_id, status, slot_start, price_snapshot jsonb, policy_version, commission_rule_id, created_at, version | `version` for optimistic checks in the API |
| `booking_item` | booking_id, service_id, qty, unit_price_paise, duration_min | |
| `booking_event` | booking_id, from_status, to_status, actor_type, actor_id, reason, meta, at | Append-only |
| `booking_offer` | booking_id, professional_id, sent_at, expires_at, response, responded_at | |
| `payment` | id, booking_id, rzp_order_id, rzp_payment_id, amount_paise, status, method | |
| `refund`, `transfer` | rzp ids, amounts, status, reason | |
| `payment_webhook_event` | event_id (unique), type, payload, processed_at, error | |
| `ledger_*` | see 04 §4 | |
| `review` | booking_id, author_type, rating, text, status, released_at | |
| `incident` | see 05 §7 | |
| `safety_case` | id, booking_id, reporter_type, reporter_id, reported_type, reported_id, trigger (`SAFETY_EXIT` \| `SOS`), booking_status_at_trigger, location `geography(Point)`, opened_at, first_call_started_at, closed_at | Restricted access (`safety_case:read`). See 05 §7.1. |
| `safety_case_entry` | id, case_id, kind (call_attempt, page, escalation, script_answers, note, evidence, action, money_decision, correction), payload jsonb, author_id, corrects_entry_id, at | **Append-only** (INSERT-only grant). `money_decision` payload: refund_paise, pro_payment_paise, reason, approver_id. |
| `user_block` | blocker_id, blocked_id, source (`USER` \| `SAFETY_EXIT`), created_at | Checked in allocation; a safety exit writes both directions |
| `outbox_event` | id, aggregate, aggregate_id, type, payload, created_at, dispatched_at | See 07 §3 |
| `admin_audit_log` | id, admin_id, action, target, before, after, ip, at | Append-only; no UPDATE or DELETE grants |

## 3. Schema rules

- **Primary keys:** UUIDv7 (time-ordered, index-friendly), generated in the application. Customer-facing booking codes are short and separate (`BK-7Q3M9X`).
- **Money:** `bigint` paise plus `char(3)` currency where it can vary. No `numeric` floats in JavaScript.
- **Time:** `timestamptz` everywhere. Local-time rules (schedules) are stored as `time` plus the city's timezone.
- **Status columns:** `text` with a `CHECK` constraint, so adding a value is a migration that can be reviewed.
- **Foreign keys** on every reference, and **an index on every foreign key**.
- **No soft-delete by reflex.** Use explicit statuses (`DEACTIVATED`) where the business needs them. History lives in event and audit tables.
- **Optimistic concurrency** (`version` column) for edits from admin and the apps. Pessimistic row locks (`FOR UPDATE`) inside state transitions.
- **Migrations:** expand → migrate data → contract, each step deployable on its own. No locking DDL on hot tables during business hours. New columns are added as nullable and then backfilled; indexes are created `CONCURRENTLY`.
- **ORM:** Prisma or Drizzle for CRUD, raw SQL for the exclusion constraint, PostGIS queries and ledger postings. **DECISION NEEDED** (proposed: Drizzle, which handles raw SQL and PostGIS better).

## 4. Search

At MVP, use Postgres full-text search (`tsvector` on service name, synonyms and category, with `pg_trgm` for typos). The catalogue is small, a few hundred services, so a separate search engine is not justified until there are salons and products.

## 5. Read models and reporting

- Admin lists and reports run on the **RDS read replica** through a separate connection pool.
- Heavy reports are nightly materialised tables in a `reporting` schema.
- Product analytics events (funnel, retention) go to PostHog or Mixpanel from the apps and backend, **not** to Postgres.

## 6. API conventions

| Topic | Convention |
|---|---|
| Style | REST + JSON, OpenAPI 3.1 generated from NestJS decorators. A **typed client is generated** for the apps and admin from the spec. |
| Base paths | `/v1/...` (customer), `/v1/pro/...` (professional), `/v1/admin/...` (admin, separate guard), `/v1/webhooks/...` |
| Auth | `Authorization: Bearer <access JWT>` (15 min). Refresh token rotation through `/v1/auth/refresh`. Admin uses a separate audience. |
| Idempotency | `Idempotency-Key` header **required** on POSTs that create bookings, payments, refunds and cancellations. Stored 24 h with the response, and replayed on retry. |
| Errors | RFC 9457 Problem Details: `{ type, title, status, code, detail, traceId }`. `code` is a stable machine string (`SLOT_TAKEN`, `OUTSIDE_SERVICE_AREA`). No stack traces or SQL in responses. |
| Pagination | Cursor (keyset) based: `?cursor=&limit=` with a `nextCursor` in the response. No offset pagination on large tables. |
| Time | ISO-8601 with offset in responses; clients send UTC or an offset. |
| Money | `{ "amount": 164700, "currency": "INR" }`. Clients format; the server never sends formatted strings as data. |
| Rate limits | Per user and IP, Redis token bucket; `429` with `Retry-After`. |
| Tracing | `traceparent` is accepted and propagated. `X-Request-Id` is echoed. |

## 7. Mobile version compatibility

Store apps can't be force-updated instantly, so:
- **Additive changes only** within `/v1`. Never remove or rename fields, and never change their meaning.
- Every request sends `X-App-Version` and `X-Platform`. The server returns `426 Upgrade Required` below `min_supported_version` (configured per platform). The app shows a blocking update screen.
- Breaking changes go to `/v2` endpoints, while `/v1` is kept until the version share of old apps falls below 2%.
- Enum values: clients must handle unknown values gracefully, for example a new booking status shown as "Updating…".
- JS-only fixes go through EAS Update, and native changes through the stores.

## 8. Data hooks in the MVP (for the roadmap)

These are small, cheap additions to MVP stories that later features depend on ([11 §6](11-product-roadmap.md)).

| Hook | Where | Shape |
|---|---|---|
| No-availability searches | Analytics event from `GET /v1/slots` | `slot_search_no_availability { city_id, zone_id, date, hour_band, service_ids[] }` with no PII |
| Cancellation reasons | `booking_event.reason` on cancel transitions | A fixed list (03 §10), plus optional free text kept separately |
| Consent per purpose | `consent_record (id, user_id, purpose, policy_version, granted, channel, at)` | `purpose` ∈ `MARKETING`, `PERSONALISATION`, `ALLERGY_DATA`, `PHOTOS`. Append-only; the latest row per purpose wins. |
| Support ticket categories | Support desk configuration (07 §2) | A fixed category list, mapped to booking ids |
| Offer history, trip times | Already designed (`booking_offer`, location trail) | 03 §3.3, §7 |

## 9. Planned tables by release

| Release | Table | Key columns |
|---|---|---|
| R1 | `beauty_profile` | customer_id (PK), skin_type, hair_type, allergies (encrypted, structured list), preferences jsonb, updated_at |
| R1 | `beauty_profile_note` | id, customer_id, booking_id, author_professional_id, text, status (`SUGGESTED`, `APPROVED`, `REJECTED`) |
| R1 | `kit` | serial (PK), batch, expires_on, issued_to_professional_id, issued_at, used_on_booking_id (unique), used_at |
| R1 | `service.rebook_interval_days` | New column |
| R2 | `membership`, `membership_period` | customer_id, plan_id, rzp_subscription_id, status; period_start, period_end, amount_paise |
| R2 | `credit_grant` | id, customer_id, source (`PACKAGE`, `GIFT_CARD`, `REFUND`, `REFERRAL`), amount_paise, expires_at. Balances come from the ledger (04 §14). |
| R2 | `package`, `package_redemption` | package definition; redemption per booking |
| R2 | `booking_assignment` | id, booking_id, professional_id, block_id, status, start_otp_hash, completed_at |
| R2 | `price_adjustment` | city_id, slot_band, service_id?, delta_paise or basis points, effective_from, effective_to |
| R3 | `allocation_prediction` | offer_id, model_version, features jsonb, predicted scores (for shadow mode and A/B testing) |
