# Trust and safety design

**Version:** 1.3 draft · **Date:** 2027-01-02 (safety exit; roadmap rules added) · **Modules:** `professional`, `trust`, `identity`, `review`

## 1. Why this is a first-class concern

Every job puts a professional, very often a woman, alone in a stranger's home, and a stranger in the customer's home. One serious incident can end the business. Safety features are **launch blockers**, not enhancements.

## 2. Threats

| Threat | Who is at risk | Controls |
|---|---|---|
| Harassment or assault of the professional by the customer | Professional | Address revealed only after assignment, masked calls, SOS, live location, customer blocklist, the professional may decline or leave |
| Theft, misconduct or assault by the professional | Customer | KYC, background verification, training, photo shown before arrival, OTP to start, ratings, incident response |
| Impersonation (someone else turns up) | Customer | Job-start OTP, professional's photo and name in app, selfie check at shift start (phase 2) |
| Off-platform poaching (taking customers private) | Business | Masked numbers, contact details hidden after the job, leakage detection from cancellation patterns |
| Fake accounts, promo abuse | Business | Device fingerprint, one first-booking coupon per device, phone and payment instrument |
| OTP and SMS pumping fraud | Business | Rate limits, spend cap, CAPTCHA (see §6) |
| Fake reviews, retaliation | Both | Reviews only from completed bookings, double-blind release |
| Account takeover | Both | Device binding, re-verification on a new device for professionals, session revocation |

## 3. Professional onboarding and verification

```mermaid
flowchart LR
  A[Sign up: phone OTP] --> B[Profile, skills, home base]
  B --> C[KYC via DigiLocker / vendor]
  C --> D[PAN + bank account verify<br/>penny drop]
  D --> E[Background verification<br/>vendor]
  E --> F[Skill assessment +<br/>safety training]
  F --> G[Agreement e-sign]
  G --> H[Route linked account created]
  H --> I[ACTIVE]
  C -. fail .-> R[REJECTED / NEEDS_INFO]
  E -. adverse .-> R
```

| Step | Method | Stored | Not stored |
|---|---|---|---|
| Identity | DigiLocker-based Aadhaar eKYC or offline XML through a licensed vendor | Vendor reference id, verified name, date of birth, photo, **masked** Aadhaar (last 4) | Full Aadhaar number, biometric data |
| PAN | Vendor PAN verification | PAN (field-encrypted), name-match score | — |
| Bank | Penny-drop verification | Account number (field-encrypted), IFSC, name-match score | — |
| Background check | BGV vendor: address, criminal record and court records | Vendor case id, result, date | Raw reports (kept in vendor portal, linked by reference) |
| Skill and training | Ops-led assessment, safety training module | Pass or fail, trainer, date | — |
| Agreement | E-sign | Signed PDF in the private S3 KYC bucket | — |

- **Status lifecycle:** `APPLIED → KYC_PENDING → BGV_PENDING → TRAINING → ACTIVE → SUSPENDED / DEACTIVATED`. Only `ACTIVE` professionals appear in allocation.
- **Re-verification:** BGV every 24 months; KYC again when bank or phone changes.
- **CONFIRM WITH COUNSEL:** Aadhaar use must follow the Aadhaar Act and UIDAI rules. Use a licensed vendor and never collect or store raw Aadhaar numbers or copies in the platform.

## 4. Safety during a job

### 4.1 Before arrival
- The customer sees the professional's name, photo, rating, number of jobs and verification badge.
- The professional sees area or locality only, until they accept. Full address and landmark appear after accepting.
- All calls go through **number masking**: a virtual number session per booking, valid from assignment until completion + 2 h.

### 4.2 Job start OTP
- A 4-digit OTP is generated when the booking reaches ASSIGNED. It is shown in the customer app and sent by SMS or WhatsApp.
- The professional enters it to move ARRIVED → IN_PROGRESS. After 5 wrong attempts the job is locked and ops are alerted.
- The OTP is stored hashed and expires at slot end + 2 h.

### 4.3 Live location
- The professional's location is shared with the customer while **EN_ROUTE** (ETA view).
- The professional's location is recorded by the platform (not shown to the customer) during **IN_PROGRESS**, every 60 s, for SOS response. Tracking stops at completion.
- Retention: 30 days, then deleted, unless linked to an incident.

### 4.4 SOS
- A big button in both apps during ASSIGNED → COMPLETED.
- Pressing it:
  1. Creates a P1 `incident` with the current location.
  2. Pages the on-call ops lead (phone call through the masking or telephony vendor, plus push and SMS).
  3. Notifies up to 2 emergency contacts the professional registered.
  4. Shows a one-tap call to **112** (India's emergency number).
- Ops target: **acknowledge within 2 minutes**, around the clock while any job is live.
- Silent mode: a long-press sends SOS without visible confirmation.
- SOS is for emergencies. It does not end the booking by itself. To end the booking, use the safety exit (§4.5), which is on the same screen.
- **DECISION NEEDED:** the ops on-call roster and escalation chain. A safety feature without staffed response is worse than none.

### 4.5 Safety exit ("I feel unsafe")

Source: *Booking flow and safety exit*, management and ops draft, 1 January 2027.

**Who and when.** Both the customer and the professional can use it, from ASSIGNED until the job is COMPLETED (ASSIGNED, EN_ROUTE, ARRIVED, IN_PROGRESS). They don't need permission and don't have to give a reason first.

**Screen.** One screen in both apps shows three options: **"I feel unsafe"**, **SOS**, and a one-tap call to **112**. The screen tells the user to use SOS or 112 in an emergency.

**What the system does on confirmation.** The user confirms once. Then, in one transaction plus outbox events:

1. The booking moves to `SAFETY_EXIT`, a terminal state ([03 §5](03-booking-and-scheduling.md)). The professional's time block is released, so they are free to leave.
2. **Money is frozen:**
   - Cancellation fees never apply.
   - Nothing is refunded or released automatically.
   - Any held Route transfer stays on hold, and the pending release timers are cancelled ([04 §5.1](04-payments-and-ledger.md)).
3. The masked-call session between the two people ends, and live location sharing to the customer stops. The platform keeps the reporter's location from the moment they pressed the button, sent with the request, or the last known location.
4. A **mutual block** is created, so the two are never matched again (§5).
5. A **safety case** is opened at P1 (§7.1), and the on-call safety staff are paged.
6. The other person is told only: *"This booking has ended. Our team will contact you."* If the other person is the professional, the message also asks them to pack up and leave. It never says who reported, or why.

**The call-back procedure.** Timers run in the `trust` queue ([07 §3.3](07-integrations-async-realtime.md)).

| Time | Condition | Action |
|---|---|---|
| T+0 | Case opened | Page the safety on-call (push + phone call) |
| T+90 s | No team member has started the call | Page the next person on the rota, and keep escalating |
| T+2 min | **Target: call to the reporter started** | Measured on every case (SLO in [08 §6](08-infrastructure-and-operations.md)) |
| Within 5 min of the first try | Reporter does not answer | Up to 3 call attempts in total, plus a push notification and an SMS |
| After the 3rd failed attempt | Still no answer | The ops lead checks the last known location and decides whether to contact the emergency contact or the police. The decision is recorded on the case. |

**The call script.** These four questions are mandatory fields on the case screen:
- Are you safe now? Do you need the police or an ambulance?
- Where are you now, and where did it happen?
- What happened, and why did you feel unsafe?
- Is anyone else in danger?

**Protecting the person who reported**
- Ops speaks to the reporter **first**. The admin action to contact the other person stays disabled until the reporter call has been logged, unless the ops lead records an override with a reason.
- The reporter pays no cancellation fee and gets no penalty, no reliability-score impact and no rating loss. Rating prompts for this booking are switched off for both people.
- Calls and location sharing between the two stop, and they are never matched again.
- Ops reviews the reported person's upcoming bookings and can suspend them (hide them from allocation, or stop them booking) while the case is reviewed.
- Repeated safety exits by the same account are flagged for review, never penalised automatically.

**Money decision.** After the call, ops shares the case with management. A manager decides:
- How much the customer is refunded: full, partial or none.
- How much the professional is paid, including the visit fee.

Money moves only after the decision, its reason and the approving manager are recorded (§7.1, [04 §5.1](04-payments-and-ledger.md)). The proposed target is a decision **within 2 working days** (**DECISION NEEDED**, D17).

## 5. Ratings, reviews and reliability

- Only the two parties of a COMPLETED booking can rate, within 7 days.
- **Double-blind:** neither rating is shown until both are submitted or the window closes, which prevents retaliation.
- Reviews are moderated with automatic filters for phone numbers, profanity and abuse, and flagged ones go to a queue.
- **Reliability score** (professional): acceptance rate, cancellations after acceptance, late arrivals, no-shows, all weighted over 30 days. It is used in allocation (03 §7) and for warnings and suspension.
- **Customer score** (internal only): no-shows, safety reports, chargebacks. Low scores lead to prepaid-only, or manual review and blocking.
- Blocking works both ways: a professional can block a customer (never matched again), and so can a customer. A safety exit creates this block automatically in both directions (§4.5).
- A booking that ended in a safety exit has no rating prompts, and it never counts towards either person's reliability or customer score.

## 6. Fraud and abuse controls

| Control | Rule (initial, tunable) |
|---|---|
| OTP send limits | 3 per phone number per 10 min, 10 per day; 20 per IP per hour; 5 per device per day |
| SMS spend guard | Daily SMS budget alarm at 150% of the 7-day average; automatic CAPTCHA, then a block, at 300% |
| Country restriction | OTP to +91 numbers only at launch |
| Promo abuse | First-booking coupon checked against phone, device id, payment fingerprint and address |
| Velocity | Max 3 active future bookings per new customer, raised with history |
| Chargebacks | A chargeback freezes coupons for the account and triggers ops review |
| Off-platform leakage | Alert when one customer and professional pair cancels and then stops booking; masked numbers expire |

## 7. Incident management

- `incident` record: type (safety, theft, misconduct, property damage, harassment, other), severity P1–P4, parties, booking, evidence (S3 references), timeline, actions, outcome.
- Severity targets: **P1** (physical safety) acknowledged in 2 min, **P2** (harassment, theft) in 1 h, **P3 and P4** within 1 business day.
- Interim actions available to ops: suspend the professional or customer, hide them from allocation, freeze payouts related to the incident.
- **Legal and police requests:** a documented process with a named responsible person. Data is disclosed only on a valid written request, and every disclosure is logged.
- Every P1 or P2 gets a monthly safety review: what happened, which controls worked, what changes.

### 7.1 Safety case record

Every safety exit and every SOS creates a `safety_case`. It is a kind of incident with stricter rules.

| Saved automatically | Added by the ops team |
|---|---|
| Who reported, and about whom | Full reason and call notes (the four script answers, §4.5) |
| Booking, service and the booking state when it was pressed | Location confirmed on the call |
| Date and time | Photos or other evidence (S3 references) |
| Location at the press, or the last known location | Action taken: warning, suspension, police report, emergency contact reached |
| Every call attempt, with time, caller and result | Refund and payment decision, the reason, and the approving manager |
| Every page and escalation, with times | |

- **Append-only:** nobody can edit or delete entries while the record is kept. A correction is a new entry that references the one it corrects. This is enforced with database grants (INSERT only) and audited.
- **Access:** only the safety team and the managers deciding the case can open safety cases (permission `safety_case:read`). Every view is written to the audit log. Safety cases never appear in general support tooling.
- **Money decision:** recorded as a case entry with the customer refund amount, the professional payment amount, the reason and the approver. The ledger postings and Razorpay calls run only after that entry exists ([04 §5.1](04-payments-and-ledger.md)). The approver cannot be the same person who ran the call.
- **Retention:** proposed as 8 years after the case closes (**DECISION NEEDED**, D18; CONFIRM WITH COUNSEL).
- **Call recording:** safety calls are recorded only after the person is told (**DECISION NEEDED**, D19; CONFIRM WITH COUNSEL). If they are recorded, the recordings follow the case retention above, not the 30-day default.
- **Closing:** a case closes only when it has a recorded decision (or "no money impact") and an action.

## 8. Privacy defaults

- Customers never see a professional's phone number or home base. Professionals never see a customer's phone number, and only see the address for active jobs.
- After completion + 2 h, the professional app hides the customer address and masked number.
- Before and after photos (optional, for quality disputes) need explicit customer consent per booking, are kept 30 days, and are visible only to ops.

## 9. Metrics

- Incidents per 10,000 jobs, by type.
- SOS acknowledgement time, p95.
- Safety exit: time from press to call started (target 100% under 2 min), the number of escalations, and the unreachable-reporter rate.
- Time from safety case opened to money decision (target: 2 working days).
- Safety exits per 10,000 jobs, split by who reported.
- Share of jobs started with a verified OTP (target 100%; overrides need ops approval).
- Verification funnel conversion and time to activate.
- Reliability score distribution, and the suspension rate.

## 10. Planned extensions (roadmap)

Not in the MVP. Detail: [11 Product roadmap](11-product-roadmap.md).

| Release | Extension | Trust and safety rules |
|---|---|---|
| R1 | Beauty profile ([11 §3.1](11-product-roadmap.md)) | Allergy and sensitivity data is health-related: explicit consent (purpose `ALLERGY_DATA`), field-level encryption, kept out of analytics. The professional sees it read-only from ASSIGNED to completion + 2 h, the same window as the address (§8). Allergies appear as a warning banner on the job. |
| R1 | Sealed hygiene kit check ([11 §3.3](11-product-roadmap.md)) | The professional scans a single-use kit QR right after the start code (§4.2). Each kit can be used once. If the scan fails, the job can still start but the booking is flagged for ops. |
| R2 | Group bookings | A safety exit ends **only the reporter's assignment**. Ops then decide whether to end the rest of the booking. The other professionals are told neutrally, as in §4.5. The safety case covers the whole booking. |
| R3 | AI support assistant | **Never handles safety topics.** Any safety keyword, SOS or safety-exit booking hands over straight to a person. It cannot change booking state on a safety exit, approve refunds, waive fees or see safety cases. |
| R3 | Ops assistant | Can summarise and draft, but **has no access to safety cases** for money decisions (D17). A person approves every action. |
| R3 | Fraud detection | Scores go to human review; nothing is banned automatically. Reviewed for bias. Replaces the fixed rules in §6 only after it beats them on labelled cases. |
| R3 | Photo-based skin and hair analysis | Separate explicit consent (purpose `PHOTOS`); photos deleted after analysis unless the customer saves them; no medical or dermatological claims (CONFIRM WITH COUNSEL). |
