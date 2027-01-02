# Product roadmap: after the MVP

**Version:** 1.0 draft · **Date:** 2027-01-02 · **Builds on:** [09](09-nfr-and-mvp-plan.md) (MVP scope), [10](10-development-plan.md) (development plan)

## 1. Principles

1. **Launch first.** Nothing here is added to the MVP. The MVP plan is already over capacity ([10 §8](10-development-plan.md)), and every feature below is better once real booking data exists.
2. **Repeat bookings and margin before showpieces.** The roadmap is ordered by business impact:
   - Repeat bookings (beauty profile, reminders, memberships).
   - Professional productivity (grouping nearby jobs).
   - Reach and support cost (WhatsApp booking, AI support).

   Virtual try-on and photo analysis come last.
3. **Data gates, not dates, for AI.** Each AI feature has a minimum-data condition (§6). It starts when that condition is met, not on a calendar date.
4. **Safety and money stay with humans.** No AI feature may handle safety cases, change booking state on a safety exit, or approve refunds and payments ([05 §4.5](05-trust-and-safety.md)).
5. **Consent before personalisation.** Anything that uses profile, photo or behaviour data for recommendations needs its own consent under the DPDP Act ([08 §7](08-infrastructure-and-operations.md)).

## 2. Releases at a glance

Timing is relative to the soft launch (26 Apr 2027 in [10 §6](10-development-plan.md), or later if the launch moves).

| Release | When | Theme | Features |
|---|---|---|---|
| **R1 Launch+** | Weeks 1–8 after launch (alongside stabilisation) | Cheap things that set us apart | Beauty profile, rebooking reminders, sealed hygiene kit check, booking over WhatsApp, one more language |
| **R2 Growth** | Months 3–6 (replaces Phase 2 in [09](09-nfr-and-mvp-plan.md)) | Repeat revenue and margin | Memberships, packages and gift cards, grouping nearby jobs, off-peak pricing, group bookings, tools for professionals, experiments and data warehouse, plus new cities (configuration and ops work, no new build) |
| **R3 Intelligence** | Months 6–12, each feature once its data gate is met | AI on real data | Smart allocation, demand forecasting, AI support assistant, ops assistant, fraud detection, photo-based skin and hair analysis, AR try-on |
| **R4 Salons** | After R3, or instead of part of it (**DECISION NEEDED**, D20) | New supply model | Salon partners ([03 §9](03-booking-and-scheduling.md)) |

## 3. R1 Launch+ (weeks 1–8 after launch)

### 3.1 Beauty profile
- **What:** customer-owned profile with:
  - Skin type, hair type and texture.
  - Allergies and sensitivities, for example to wax, henna or certain products.
  - Preferences: professional gender, language, product brands.
  - Notes from past services.
- **Professional view:** read-only, shown from ASSIGNED to completion + 2 h, with the same visibility window as the address ([05 §8](05-trust-and-safety.md)).
- **Design:** new `beauty_profile` table, one per customer. Allergies are a structured list and also appear as a warning banner on the job. Professionals can suggest a note after a job, which the customer approves.
- **Privacy:** allergy data is health-related. It needs explicit consent, is kept out of analytics events and is encrypted at field level.
- **Metric:** share of repeat customers with a profile; complaints tagged "professional unprepared".

### 3.2 Rebooking reminders
- **What:** each service has a configurable interval (waxing 4 weeks, facial 4–6 weeks, threading 2–3 weeks, hair colour 6–8 weeks). The reminder says "due in 5 days" and offers one-tap rebooking with the same professional if available.
- **Design:** rules in `catalogue` (an interval per service), a daily job in the `notifications` queue, and a deep link prefilled with the last booking. Sent only to customers with marketing consent, respecting quiet hours ([07 §5](07-integrations-async-realtime.md)).
- **Metric:** 30- and 60-day repeat rate; conversion from reminder to booking.

### 3.3 Sealed hygiene kit check
- **What:** single-use kits (spatula, strips, gloves, sheets) carry a unique QR code. The professional scans it at job start, right after the start code. The customer sees "sealed kit verified ✓".
- **Design:**
  - `kit` table with serial, batch, expiry, issued_to and used_on_booking.
  - A kit can be scanned once. If a scan fails, the job can still start but the booking is flagged.
  - Ops handle kit inventory and issuing.
- **Dependency:** the business decision on kit supply (D12 in [09 §5](09-nfr-and-mvp-plan.md)).
- **Metric:** share of jobs with a verified kit; hygiene complaints per 1,000 jobs.

### 3.4 Booking over WhatsApp
- **What:** book a repeat service, check status, reschedule and get invoices over WhatsApp, for customers who won't install the app.
- **Design:**
  - WhatsApp Flows (structured forms) through the BSP already chosen in [07 §2](07-integrations-async-realtime.md). Calls the same booking and payment APIs.
  - Payment through a Razorpay payment link.
  - Phone number verified by WhatsApp itself, linked to the existing `user`.
- **Scope:** repeat and simple bookings first. First-time address capture and choosing a professional stay in the app.
- **Metric:** share of bookings made on WhatsApp; cost per booking.

### 3.5 One more language
- **What:** a second language after English, for example Hindi, chosen by launch city (D8).
- **Design:** i18n keys in both apps and the notification templates. DLT and WhatsApp templates must be registered per language, so start early.
- **Metric:** share of users who pick the new language; conversion difference.

## 4. R2 Growth (months 3–6)

### 4.1 Memberships
- **What:** a monthly or yearly plan with no visit fee, member prices (for example 10–15% off) and priority slots.
- **Design:**
  - Razorpay Subscriptions, with UPI Autopay and card e-mandates. RBI e-mandate rules apply; confirm limits and pre-debit notices.
  - `membership` and `membership_period` tables.
  - Pricing resolves member prices in `pricing`.
- **Ledger:** membership fees are **deferred revenue**, recognised month by month. New accounts: `MEMBERSHIP_DEFERRED_REVENUE` and `MEMBERSHIP_REVENUE`. The member discount is a platform-funded promotion.
- **Tax:** CONFIRM WITH CA on GST timing for subscription fees.
- **Metric:** member share of bookings, member retention, booking frequency of members against non-members.

### 4.2 Packages and gift cards
- **What:** prepaid bundles (for example 6 facials at 15% off, valid 12 months) and gift cards of a fixed value.
- **Design:**
  - A customer **credit wallet** in the ledger (`CUSTOMER_CREDIT` liability), redeemed at checkout.
  - Packages are redeemed per session. The professional's share is funded when each session completes, not at purchase.
  - Expiry and breakage (credit that is never used) follow a policy to be decided.
- **Tax:** gift vouchers and prepaid packages have specific GST timing rules (CONFIRM WITH CA).
- **This also enables** wallet refunds and referral credits, which were deferred from the MVP ([09 §3](09-nfr-and-mvp-plan.md)).
- **Metric:** prepaid revenue, redemption rate, repeat rate of package buyers.

### 4.3 Grouping nearby jobs
- **What:** give each professional back-to-back jobs in the same area, to cut travel time.
- **Design:**
  - Add a **travel-cost term** to allocation scoring ([03 §7](03-booking-and-scheduling.md)): strongly prefer a professional whose previous or next block is nearby.
  - Offer customers small incentives to pick slots next to an existing nearby job ("₹50 off at 11:30").
  - Show professionals a suggested day plan.
  - The exclusion constraint and travel-time checks stay exactly as they are; only the ranking changes.
- **Metric:** travel minutes per job, jobs per professional per day, professional earnings per hour. This is probably **the biggest margin lever on the roadmap**.

### 4.4 Off-peak pricing
- **What:** discounts for quiet slots (weekday mornings and afternoons) instead of surge pricing.
- **Design:** per-city, per-slot-band price adjustments in `pricing`, with effective dates. Shown as "save ₹X" on the slot grid and snapshotted on the booking like any other price.
- **Guardrail:** no surge pricing without a separate decision (D4 in [09 §5](09-nfr-and-mvp-plan.md)).
- **Metric:** share of slots filled off-peak, professional utilisation, margin per booking.

### 4.5 Group bookings (weddings, parties, corporate events)
- **What:** one booking served by 2 or more professionals at the same place and time, possibly with different services.
- **Design:**
  - A `booking_assignment` child table (one professional each, each with its own block, start code and completion).
  - The booking is complete when all assignments are complete.
  - Payment is split into several Route transfers.
  - A safety exit ends **only the reporter's assignment**. Ops decide whether to end the rest of the booking. This needs an update to [05 §4.5](05-trust-and-safety.md) before build.
  - Bridal and corporate bookings above a set value go to manual quotes handled by ops.
- **Metric:** group booking revenue share, average order value.

### 4.6 Tools for professionals
- **What:**
  - Earnings insights (per hour, per service, best slots).
  - In-app training modules and certifications that unlock better-paying services.
  - **Instant payout**, for a fee, through a partner.
  - Insurance and small loans through regulated partners (referral only; the platform is not the lender).
- **Design:** certifications feed `professional_skill.certified_at` and the allocation tier. Instant payout needs Razorpay Route's on-demand settlement or a payout partner (confirm availability and regulatory fit).
- **Metric:** professional retention at 90 days, share of certified professionals, rating improvement after training.

### 4.7 Experiments and data warehouse
- **What:** A/B testing for prices, reminder copy and allocation weights, plus a warehouse for analysis.
- **Design:** feature flags extended with experiment assignment (PostHog experiments, or the flag service in [08 §8](08-infrastructure-and-operations.md)). Nightly change-data-capture from the RDS replica into the warehouse (Redshift Serverless or BigQuery; **DECISION NEEDED**, D21). PII is minimised or pseudonymised in the warehouse.
- **Why now:** R2 and R3 features need measurement to tune them.

## 5. R3 Intelligence (months 6–12, gated by data)

| Feature | What | Data gate (starting guidance) | Design notes |
|---|---|---|---|
| **Smart allocation** | Predict acceptance, lateness and rating for each candidate professional, and use the predictions in the allocation score | 3+ months of `booking_offer` history per city, with enough volume (about 20k+ offers) | Shadow mode first (log predictions next to the rule score), then an A/B test. Fairness constraint on professional earnings. Explainable scores for support. |
| **Demand forecasting** | Forecast bookings per zone and hour, then nudge professionals to open availability ("high demand Sat 10–1 in Andheri") | 3–6 months of bookings per zone, ideally including one festival season | Tells professionals where demand is. Never forces schedules. Feeds the off-peak pricing bands. |
| **AI support assistant** | Chat in the app and on WhatsApp for booking status, reschedules, refund status and FAQs, handing over to a human | Enough support history to build test sets from real questions | Works only through the same APIs and permissions as the customer. Cannot approve refunds or waive fees. **Never handles safety topics**: any safety keyword or a safety-exit booking goes straight to a human. Every conversation logged and sampled for quality. |
| **Ops assistant** | Summarise case history, draft customer replies, suggest next actions | After R1 | Suggests only; a person approves every action. Not used to decide safety-case money (D17). |
| **Fraud detection** | Score promo abuse, fake accounts, off-platform leakage and chargeback risk | Labelled cases from the rules in [05 §6](05-trust-and-safety.md) | Starts as scores for human review, never automatic bans. Reviewed for bias. |
| **Photo-based skin and hair analysis** | The customer uploads a photo and gets service suggestions | After the beauty profile exists and a vendor is chosen | Separate explicit consent; photos deleted after analysis unless the customer saves them; **no medical or dermatological claims**; vendor DPA and data location reviewed (CONFIRM WITH COUNSEL). |
| **AR virtual try-on** | Try makeup looks or hair colours before booking | None | Use a vendor SDK; don't build it. Runs on the device where possible, so photos don't leave the phone. |

**Team:** R3 needs **one ML or data engineer** in addition to the current roles (**DECISION NEEDED**, D22).

**Model and vendor choice:** pick the LLM and ML vendors during R3 planning, based on quality on our own test sets, cost per conversation, data location and DPA terms.

## 6. Data to start collecting in the MVP, at near-zero cost

These cost little now and save months later. They are proposed additions to MVP stories. They are small, but count them against the capacity in [10 §8](10-development-plan.md).

| Data | Already planned? | Needed for |
|---|---|---|
| Offer history (sent, response, time to respond, reason) | Yes, `booking_offer` ([03 §7](03-booking-and-scheduling.md)) | Smart allocation |
| Actual trip times (en route → arrived) | Yes ([03 §3.3](03-booking-and-scheduling.md)) | Travel estimates, grouping nearby jobs |
| Slot searches with no availability (zone, time, service) | **Add:** one analytics event | Demand forecasting, recruiting professionals |
| Cancellation reason codes, with fixed options | **Add:** enum on the cancel API | Fraud detection, reminders, policy tuning |
| Product analytics events for the booking funnel | Yes, PostHog ([06 §5](06-data-model-and-api.md)) | Experiments, conversion |
| Consent flags per purpose (marketing, personalisation, photos) | **Extend** the consent table ([08 §7](08-infrastructure-and-operations.md)) with purposes | Beauty profile, recommendations, photo analysis |
| Support ticket categories | **Add:** a fixed category list in the support desk | AI support assistant test sets |

## 7. Effort and capacity

Estimates in person-weeks (±30%). Backend = BE, Mobile = Mob, Admin/frontend = FE.

| Release | Feature | BE | Mob | FE |
|---|---|---|---|---|
| R1 | Beauty profile | 1.0 | 1.5 | 0.5 |
| R1 | Rebooking reminders | 1.0 | 0.5 | 0.5 |
| R1 | Sealed hygiene kit check | 0.5 | 1.0 | 0.5 |
| R1 | Booking over WhatsApp | 2.0 | — | 0.5 |
| R1 | One more language | 0.5 | 1.0 | 0.5 |
| **R1 total** | | **5.0** | **4.0** | **2.5** |
| R2 | Memberships | 2.5 | 1.5 | 1.0 |
| R2 | Packages and gift cards (credit wallet) | 2.5 | 1.5 | 1.0 |
| R2 | Grouping nearby jobs | 3.0 | 0.5 | 1.0 |
| R2 | Off-peak pricing | 1.5 | 0.5 | 1.0 |
| R2 | Group bookings | 3.0 | 2.0 | 1.0 |
| R2 | Tools for professionals | 2.0 | 2.5 | 1.0 |
| R2 | Experiments and warehouse | 2.0 | 0.5 | 0.5 |
| **R2 total** | | **16.5** | **9.0** | **6.5** |
| R3 | Smart allocation | 3.0 | — | 0.5 |
| R3 | Demand forecasting | 2.0 | 1.0 | 1.0 |
| R3 | AI support assistant | 3.0 | 1.0 | 1.0 |
| R3 | Ops assistant | 1.5 | — | 1.0 |
| R3 | Fraud detection | 2.0 | — | 1.0 |
| R3 | Photo-based skin and hair analysis | 2.0 | 2.0 | 0.5 |
| R3 | AR try-on | 0.5 | 2.0 | — |
| **R3 total** | | **14.0** | **6.0** | **5.0** |

R3 also needs about 12 person-weeks from the ML or data engineer, not shown above.

**Capacity** (80% focus, leaving about 20% of time for production support after launch):

| Release | Window | BE capacity (2 / 3 engineers) | BE need | Fit |
|---|---|---|---|---|
| R1 | 8 weeks, shared with stabilisation (about 50% available) | 6.4 / 9.6 | 5.0 | Fits with either team size |
| R2 | 12 weeks | 19 / 29 | 16.5 | Fits with 2, comfortable with 3 |
| R3 | 24 weeks | 38 / 58 | 14.0 | Fits. The rest (about 24 / 44) is the budget for salons (R4). Size salons before committing to running them in parallel. |

Mobile has room in every release with 2 engineers. Admin is tight in R2 (6.5 of about 9.6).

## 8. Changes to existing designs

These are now written into each document's "Planned extensions" section: [03 §12](03-booking-and-scheduling.md), [04 §14](04-payments-and-ledger.md), [05 §10](05-trust-and-safety.md), [06 §8–9](06-data-model-and-api.md), [07 §2 and §7](07-integrations-async-realtime.md), [08 §10](08-infrastructure-and-operations.md). Each still needs a full design review before its release starts.

| Release | Document | Change |
|---|---|---|
| R1 | 06 | `beauty_profile`, `kit`, service rebooking interval; consent purposes |
| R1 | 07 | WhatsApp Flows, templates per language |
| R2 | 04 | Accounts `CUSTOMER_CREDIT`, `MEMBERSHIP_DEFERRED_REVENUE`, `MEMBERSHIP_REVENUE`; subscription payments; redeeming packages per session |
| R2 | 03 | Travel-cost term in allocation; off-peak price bands; `booking_assignment` for group bookings |
| R2 | 05 | Safety exit for group bookings (ends the reporter's assignment only) |
| R2 | 08 | Warehouse, change-data-capture pipeline, experiment service |
| R3 | 05, 07 | AI assistant guardrails: safety handover, permissions, logging, review |
| R3 | 08 | Model monitoring; LLM vendor DPA; data location review |

## 9. Success metrics

| Area | Metric | Target direction |
|---|---|---|
| Repeat bookings | 60-day repeat rate; member share of bookings | ↑ |
| Margin | Travel minutes per job; jobs per professional per day | ↓ / ↑ |
| Reach | Share of bookings made on WhatsApp; users of the new language | ↑ |
| Support | Share of tickets resolved without a human (R3); handover satisfaction | ↑ |
| Trust | Share of jobs with a verified hygiene kit; hygiene complaints | ↑ / ↓ |
| Professionals | 90-day professional retention; earnings per hour | ↑ |

## 10. Decisions needed

| # | Decision | Proposal |
|---|---|---|
| D20 | Order of R3 (AI) and R4 (salons) | R3 first. Salons run in parallel if their estimate fits the remaining R3 capacity (§7). |
| D21 | Data warehouse | Redshift Serverless (stays in AWS ap-south-1) |
| D22 | Hire an ML or data engineer for R3 | Yes, from month 5 after launch |
| D23 | Membership price and benefits | To set from R1 data (repeat rate, average order value) |
| D24 | Package and gift card expiry and breakage policy | 12 months; CONFIRM WITH CA / COUNSEL |
| D25 | Kit supply model (links to D12) | Platform supplies sealed kits to professionals at cost, deducted from earnings |
