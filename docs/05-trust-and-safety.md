# Trust and safety design

**Version:** 1.1 draft · **Date:** 2026-12-22 · **Modules:** `professional`, `trust`, `identity`, `review`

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
- **DECISION NEEDED:** the ops on-call roster and escalation chain. A safety feature without staffed response is worse than none.

### 4.5 Leaving a job
A professional can end a job early, for any reason, with "I feel unsafe". The booking moves to an `ABORTED_SAFETY` sub-state, the professional is paid the visit fee, the customer is reviewed by ops, and there is no penalty for the professional.

## 5. Ratings, reviews and reliability

- Only the two parties of a COMPLETED booking can rate, within 7 days.
- **Double-blind:** neither rating is shown until both are submitted or the window closes, which prevents retaliation.
- Reviews are moderated with automatic filters for phone numbers, profanity and abuse, and flagged ones go to a queue.
- **Reliability score** (professional): acceptance rate, cancellations after acceptance, late arrivals, no-shows, all weighted over 30 days. It is used in allocation (03 §7) and for warnings and suspension.
- **Customer score** (internal only): no-shows, safety reports, chargebacks. Low scores lead to prepaid-only, or manual review and blocking.
- Blocking works both ways: a professional can block a customer (never matched again), and so can a customer.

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

## 8. Privacy defaults

- Customers never see a professional's phone number or home base. Professionals never see a customer's phone number, and only see the address for active jobs.
- After completion + 2 h, the professional app hides the customer address and masked number.
- Before and after photos (optional, for quality disputes) need explicit customer consent per booking, are kept 30 days, and are visible only to ops.

## 9. Metrics

- Incidents per 10,000 jobs, by type.
- SOS acknowledgement time, p95.
- Share of jobs started with a verified OTP (target 100%; overrides need ops approval).
- Verification funnel conversion and time to activate.
- Reliability score distribution, and the suspension rate.
