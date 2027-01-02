# Booking and scheduling design

**Version:** 1.3 draft · **Date:** 2027-01-02 (roadmap hooks added) · **Modules:** `geo`, `scheduling`, `booking`

## 1. Goals and non-goals

**Goals**
- A customer only sees slots that a real, verified, nearby professional can actually do.
- One professional can never hold two overlapping commitments, even under concurrent requests.
- Every booking is in exactly one well-defined state. Every waiting state has a timeout and a recovery path.
- Allocation is predictable and explainable to customers, professionals and support.

**Non-goals for MVP**
- ML-based allocation and dynamic pricing (phase 3).
- In-salon chair and room capacity (see §9).
- Multi-professional bookings, for example two professionals for a bridal party (phase 2).

## 2. Slot model

### 2.1 Time blocks
Every booking reserves a **block** of the professional's time:

```
block_start = arrival_time - travel_in - setup_buffer
block_end   = arrival_time + service_duration + pack_buffer
```

| Term | Source | Default |
|---|---|---|
| `service_duration` | Sum of service and add-on durations from the catalogue | Per service |
| `setup_buffer` | City configuration | 10 min |
| `pack_buffer` | City configuration | 10 min |
| `travel_in` | Estimated from the previous block's location (or home base) to this address. See §3.3. | Computed, minimum 15 min |

Customers pick an **arrival window start** on a **slot grid** (default 30 min, configured per city). The professional is expected within 15 min of the slot start, and the customer is told so.

### 2.2 Working time
A professional's availability is:

```
available = weekly_schedule  ∪  extra_shifts
          − leave/blocked_time
          − existing blocks (HELD, CONFIRMED … IN_PROGRESS)
```

- `weekly_schedule`: day-of-week rows `(weekday, start_local, end_local)` in the professional's city timezone.
- Overrides are dated rows that add or remove time.
- All stored timestamps are `timestamptz` (UTC). Local-time rules are expanded through the city's IANA timezone (`Asia/Kolkata` for India).

### 2.3 Booking horizon and cut-offs (configured per city)
- Bookable up to **14 days** ahead.
- **Minimum lead time** 90 min (so the professional has time to travel).
- First slot 08:00, last slot start 19:00, local time.

## 3. Serviceability and travel

### 3.1 Geography
- `city`: id, name, timezone, currency, and an `active` flag.
- `service_zone`: a PostGIS `geography(MultiPolygon)` per city, drawn in admin. Zones can be switched off temporarily, for example for weather or strikes.
- `professional.home_base`: a `geography(Point)` plus `max_travel_km` (default 8 km).

### 3.2 Serviceability check (on address save and before slot search)
1. The address point falls inside an active zone of an active city.
2. The service is offered in that city's price book.
3. At least one active professional with the skill has the point within `max_travel_km` of their home base (`ST_DWithin`).

If any check fails, return a typed reason (`OUTSIDE_SERVICE_AREA`, `SERVICE_NOT_IN_CITY`, `NO_PROFESSIONALS`). The app then offers a waitlist.

### 3.3 Travel-time estimation
Calling a routing API for every candidate slot is too expensive and too slow, so estimation runs in two tiers:

| Tier | When | Method |
|---|---|---|
| Estimate | Slot search, for every candidate | `travel_min = max(15, ceil(haversine_km × city.minutes_per_km + city.fixed_overhead_min))`. Tune per city and hour of day from observed trips. |
| Confirm | On hold creation, for the chosen professional only | Google Routes API (traffic-aware) from the previous block's address to this address. If the real value is larger than the estimate and causes overlap, the hold fails and the next candidate is tried. |

Record actual trip times (from "on the way" to "arrived") so the per-city factors can be recalibrated each week.

## 4. Double-booking prevention

Correctness is enforced **in the database**, not by application locks.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE professional_block (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  professional_id  uuid NOT NULL REFERENCES professional(id),
  booking_id       uuid REFERENCES booking(id),
  kind             text NOT NULL CHECK (kind IN ('BOOKING','LEAVE','BREAK')),
  period           tstzrange NOT NULL,
  active           boolean NOT NULL DEFAULT true,
  created_at       timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT period_valid CHECK (NOT isempty(period) AND lower_inc(period) AND NOT upper_inc(period)),
  CONSTRAINT no_overlap EXCLUDE USING gist (
    professional_id WITH =,
    period          WITH &&
  ) WHERE (active)
);
```

- Creating a hold inserts a block. If another request got there first, Postgres raises `exclusion_violation` (SQLSTATE `23P01`). The service catches it and tries the next candidate professional or returns `SLOT_TAKEN`.
- Releasing a hold (expiry, cancellation) sets `active = false`. Never delete the row; the history matters for disputes.
- Rescheduling inserts the new block and deactivates the old one **in one transaction**.
- Availability search reads from the same table. A search result is a *suggestion*; the hold insert is the *commitment*.

## 5. Booking state machine

```mermaid
stateDiagram-v2
  [*] --> HELD: customer selects slot
  HELD --> PENDING_PAYMENT: Razorpay order created
  HELD --> EXPIRED: hold TTL (10 min)
  PENDING_PAYMENT --> CONFIRMED: payment captured (webhook)
  PENDING_PAYMENT --> EXPIRED: hold TTL, no capture
  CONFIRMED --> ASSIGNED: professional accepts / pre-selected professional confirms
  CONFIRMED --> UNASSIGNED: all offers declined or timed out
  UNASSIGNED --> ASSIGNED: ops manual assign
  UNASSIGNED --> CANCELLED_BY_PLATFORM: no professional by T-60 min
  ASSIGNED --> EN_ROUTE: professional taps "on the way"
  ASSIGNED --> CONFIRMED: professional cancels (re-allocate)
  EN_ROUTE --> ARRIVED: geofence or tap
  ARRIVED --> IN_PROGRESS: customer OTP verified
  ARRIVED --> NO_SHOW_CUSTOMER: wait time exceeded + evidence
  ASSIGNED --> NO_SHOW_PROFESSIONAL: not en route by T-30 / not arrived by T+30
  NO_SHOW_PROFESSIONAL --> CONFIRMED: re-allocate if time allows
  IN_PROGRESS --> COMPLETED: professional completes
  COMPLETED --> DISPUTED: customer raises issue within 48h
  DISPUTED --> RESOLVED
  CONFIRMED --> CANCELLED_BY_CUSTOMER
  ASSIGNED --> CANCELLED_BY_CUSTOMER
  ASSIGNED --> SAFETY_EXIT: either party, "I feel unsafe"
  EN_ROUTE --> SAFETY_EXIT
  ARRIVED --> SAFETY_EXIT
  IN_PROGRESS --> SAFETY_EXIT
  COMPLETED --> [*]
  RESOLVED --> [*]
  EXPIRED --> [*]
  SAFETY_EXIT --> [*]
```

**Safety exit.** `SAFETY_EXIT` can be reached from ASSIGNED, EN_ROUTE, ARRIVED and IN_PROGRESS, by either party, with no precondition other than being a party to the booking. The transition can never be refused because of timing, payment state or a pending timer. It is terminal for the booking. What happens next (the ops call, the money decision) lives in the safety case, not in booking states. Full behaviour: [05 §4.5](05-trust-and-safety.md).

### Implementation rules
- Transitions are defined in **one table-driven module** (`booking/state-machine.ts`). Nothing else writes `booking.status`.
- Each transition is one database transaction that does four things:
  1. Lock the booking row (`SELECT … FOR UPDATE`).
  2. Check the transition is allowed from the current state.
  3. Write `booking.status` and a `booking_event` row (actor, from, to, reason, metadata).
  4. Write outbox events (notifications, ledger postings, timers).
- A transition that has already happened is a **no-op success** when it repeats with the same idempotency key, so webhook and app retries are safe.
- Professional cancellation after acceptance counts against their reliability score (see 05). A safety exit never does.
- On `SAFETY_EXIT`, the same transaction does five things:
  1. Releases the professional's block.
  2. Cancels every pending timer for the booking except safety ones, including `dispute_window_close`.
  3. Writes the `safety.exit` outbox event. That event opens the safety case, pages ops, ends the masking session and sends the neutral notice to the other party.
  4. Creates the mutual block.
  5. Records the reporter's location if it was sent.

## 6. Timers

Timers are BullMQ delayed jobs keyed by `booking_id:timer_name`. The worker re-checks the state before acting, so a stale timer does nothing. A sweeper cron runs every minute and catches any timer lost in a Redis failover, by querying the database for overdue states.

| Timer | Fires at | Action |
|---|---|---|
| `hold_expiry` | created + 10 min | If still HELD or PENDING_PAYMENT, move to EXPIRED and release the block. If payment is captured later, auto-refund (see 04 §6). |
| `offer_timeout` | offer + 90 s (configurable) | Move to the next candidate. |
| `assignment_deadline` | slot − 60 min | If UNASSIGNED, alert ops, then cancel by platform at the deadline and refund in full plus a goodwill coupon. |
| `en_route_check` | slot − 30 min | If not EN_ROUTE, nudge the professional, then alert ops. |
| `late_arrival` | slot + 30 min | If not ARRIVED: NO_SHOW_PROFESSIONAL and re-allocate or refund. |
| `customer_wait` | ARRIVED + 20 min | Unlocks the "customer no-show" action in the professional app (needs a call attempt plus location evidence). |
| `auto_complete_guard` | IN_PROGRESS + duration × 2 | Alert ops. Never auto-complete. |
| `dispute_window_close` | COMPLETED + 48 h | Release the professional's held transfer (see 04). |

The safety exit call-back timers (escalation at 90 s, reporter retries within 5 min) belong to the safety case, not the booking. They are listed in [05 §4.5](05-trust-and-safety.md).

## 7. Allocation

**DECISION NEEDED:** this design supports both modes. The proposed MVP default is **B for most bookings, with A optional**.

### Mode A: customer picks the professional
- The slot search returns professionals with ratings, number of jobs and earliest slots.
- A hold is created for that professional.
- After payment, the professional gets a confirmation offer. If they decline or time out, the customer is asked to accept the next-best professional or take a refund.

### Mode B: "best available" (system assigns)
1. **Candidate set:** active, verified, has the skill, inside travel radius, block fits after travel confirmation, not blocked by this customer, and the customer is not blocked by them.
2. **Score** (weights configurable per city):
   ```
   score = 0.35·proximity + 0.25·rating + 0.20·reliability
         + 0.10·fairness(low recent earnings) + 0.10·repeat_customer_affinity
   ```
3. **Hold** the block for the top candidate at search time, so the slot shown is real.
4. **Offer** after payment, with a 90 s countdown. On decline or timeout, release the block, re-hold for the next candidate, and send a new offer. Stop after 5 attempts or at `assignment_deadline`, whichever comes first, then mark UNASSIGNED and alert ops.

Store every offer in `booking_offer` (sent_at, responded_at, response, reason) so acceptance rate and fairness can be measured.

### Customer preferences
Only a female professional, a favourite professional, or language: these are hard filters on the candidate set and are shown in search.

## 8. Reschedule, cancellation and no-show policy

**DECISION NEEDED:** the numbers below are proposals. The policy version is snapshotted onto the booking at creation, so later changes never apply retroactively.

| Event | Customer gets | Professional gets |
|---|---|---|
| Customer cancels > 3 h before | 100% refund | — |
| Customer cancels 3 h to 1 h before | Refund minus fee (₹100) | 50% of the fee |
| Customer cancels < 1 h, or professional is en route | Refund minus fee (₹200) | 75% of the fee |
| Customer no-show (verified) | No refund of the visit fee; services refunded | Visit fee plus travel compensation |
| Professional cancels or no-shows | 100% refund plus a coupon | Penalty point; repeated penalties lead to suspension |
| Platform cancels (no professional) | 100% refund plus a coupon | — |
| **Safety exit (either party)** | No cancellation fee. Refund (full, partial or none) decided by management after the ops call. Nothing automatic. | Payment, including the visit fee, decided by management. No penalty. |
| Reschedule > 3 h before | Free (max 2 times) | — |
| Reschedule < 3 h before | Treated as cancel plus rebook (fee applies) | As cancellation |

All amounts go through the ledger (04 §5).

## 9. Later: salon partner bookings

A salon is a different capacity model: chairs or rooms and staff at a fixed location, with no travel. Model it as `resource` (chair, room) plus `staff` with the same `EXCLUDE` constraint on `(resource_id, period)` and `(staff_id, period)`. Keep the `booking` aggregate and state machine, minus the EN_ROUTE and ARRIVED states. Out of scope for the MVP.

## 10. API surface (summary)

| Method | Path | Notes |
|---|---|---|
| POST | `/v1/serviceability/check` | address → zone, reasons |
| GET | `/v1/slots?addressId&serviceIds[]&date&professionalId?` | Grid of available slots, plus suggested professional(s). When no slot is available, the server emits a `slot_search_no_availability` analytics event (zone, date, hour band, services), used later for demand forecasting ([11 §6](11-product-roadmap.md)). |
| POST | `/v1/bookings` | Creates a HELD booking. Needs `Idempotency-Key`. |
| POST | `/v1/bookings/{id}/payment-order` | → Razorpay order (HELD → PENDING_PAYMENT) |
| POST | `/v1/bookings/{id}/reschedule` | New slot; policy check |
| POST | `/v1/bookings/{id}/cancel` | `reason` from a fixed list (`CHANGE_OF_PLANS`, `BOOKED_BY_MISTAKE`, `PRICE`, `PROFESSIONAL_LATE`, `FOUND_ELSEWHERE`, `OTHER` with optional text). Returns the fee preview first via `?preview=true`. |
| POST | `/v1/pro/offers/{id}/accept` · `/decline` | Professional app |
| POST | `/v1/pro/bookings/{id}/en-route` · `/arrived` · `/start` (OTP) · `/complete` | Professional app |
| POST | `/v1/bookings/{id}/safety-exit` · `/v1/pro/bookings/{id}/safety-exit` | Body: optional `{ lat, lng, accuracyM }`. Needs `Idempotency-Key`. Never rejected for timing or payment state. Returns the safety screen content (SOS, 112). |

## 11. Test strategy highlights
- **Concurrency test:** 50 parallel holds on the same professional and period produce exactly 1 success and 49 `SLOT_TAKEN`.
- **State machine:** a property-based test that sends random event sequences and checks that no illegal state is ever reached.
- **Timers:** expired holds with a late payment capture must lead to an auto-refund.
- **Timezone:** DST is not used in India, but tests run in a second timezone so a future international expansion doesn't break.

## 12. Planned extensions (roadmap)

These are **not** in the MVP. They are recorded here so the MVP design doesn't block them. Detail: [11 Product roadmap](11-product-roadmap.md).

| Release | Extension | Impact on this design |
|---|---|---|
| R1 | Rebooking reminders | `service.rebook_interval_days` in the catalogue. The reminder deep link prefills a slot search with the last professional (mode A). |
| R2 | Grouping nearby jobs ([11 §4.3](11-product-roadmap.md)) | Adds a travel-cost term to the mode B score: `+ w_t · travel_saving`, where `travel_saving` is the travel minutes saved against the professional's previous and next blocks. Slot search can show a small discount on slots next to an existing nearby job. The exclusion constraint (§4) and travel confirmation (§3.3) don't change. |
| R2 | Off-peak pricing ([11 §4.4](11-product-roadmap.md)) | Per-city price adjustments by slot band, resolved by `pricing` and snapshotted on the booking like any other price. No surge pricing without a separate decision. |
| R2 | Group bookings ([11 §4.5](11-product-roadmap.md)) | A new `booking_assignment` child table, one row per professional, each with its own block, offer, start code and completion. The booking is COMPLETED when all assignments are. A safety exit ends only the reporter's assignment (05 §10). |
| R3 | Smart allocation ([11 §5](11-product-roadmap.md)) | Predicted acceptance, lateness and rating per candidate are added to the score. It runs in **shadow mode** first (logged next to the rule score), then as an A/B test, with a fairness constraint on professional earnings. |
| R4 | Salon partners | §9. |
