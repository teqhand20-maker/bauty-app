# Payments, ledger and payouts design

**Version:** 1.3 draft · **Date:** 2027-01-02 (roadmap R2 money changes) · **Modules:** `payment`, `ledger`, `pricing`

> Tax and regulatory statements here are engineering assumptions. Everything marked **CONFIRM WITH CA / COUNSEL** needs a professional opinion before go-live. Razorpay API details must be checked against Razorpay's current Route documentation during implementation.

## 1. Goals
- The platform never holds professionals' money outside a regulated settlement mechanism.
- Every rupee is traceable: who paid, who earned, what was refunded, what was paid out, and why.
- Payment state is correct even when webhooks arrive late, twice, out of order, or not at all.
- Finance can reconcile any day to the bank in under an hour.

## 2. Money flow: Razorpay Route

Collecting customer payments into the platform's own account and later paying professionals would make the platform an intermediary holding third-party funds, which is regulated under RBI's payment aggregator framework. **Razorpay Route** avoids this: Razorpay splits each settlement between the platform's account and the professional's **linked account**.

```mermaid
sequenceDiagram
  participant C as Customer
  participant App as Customer app
  participant API as Backend
  participant RZP as Razorpay
  participant Pro as Pro linked acct
  App->>API: POST /bookings/{id}/payment-order
  API->>RZP: Create order (amount, receipt=booking_id, notes)
  RZP-->>API: order_id
  API-->>App: order_id, key
  C->>RZP: Pays (UPI/card/...) via Checkout SDK
  RZP-->>API: webhook payment.captured / order.paid
  API->>API: Verify signature, store raw, ledger: customer payment
  API->>RZP: Create transfer to pro linked acct (on_hold=true)
  Note over API,RZP: Job happens
  API->>RZP: Release hold after COMPLETED + dispute window
  RZP->>Pro: Settles pro share (T+N)
  RZP->>API: Settles platform share (commission + fees)
```

**Key choices**
- **Transfer timing:** create the transfer right after capture with `on_hold = true`, and release the hold when the dispute window closes (COMPLETED + 48 h). Funds are earmarked for the professional early but can still be reversed for refunds.
- **Linked accounts:** one per professional, created during onboarding after KYC (05). The professional cannot receive jobs until the linked account is active.
- **Refunds after a transfer:** reverse the transfer (fully or partly) before or alongside the customer refund, so the platform does not pay the professional's share out of its own pocket.
- **DECISION NEEDED:** confirm that Route is enabled on the client's Razorpay merchant account, and agree settlement cycles with Razorpay.

## 3. Price composition

Prices are computed server-side at hold time and **snapshotted** on the booking. The app never sends prices.

| Line | Example | Goes to |
|---|---|---|
| Service price(s) | ₹1,499 | Split between professional and platform commission |
| Add-ons | ₹299 | Split between professional and platform commission |
| Visit or convenience fee | ₹49 | Platform |
| Coupon discount | −₹200 | Funded by the platform (or co-funded, see §10) |
| Taxes | per tax engine | See §9 |
| **Customer pays** | ₹1,647 + taxes | |

Commission rules (`pricing` module) are resolved by **city → category → service → professional tier**, the most specific match wins, and each rule has `effective_from` and `effective_to` dates. Rules are versioned, and the rule id is stored on the booking.

## 4. Ledger

### 4.1 Principles
- **Double entry:** every journal entry has lines that sum to zero.
- **Append-only:** corrections are reversing entries, never updates.
- **Integer paise** (`bigint`). Never floats.
- Every entry links to a **source** (booking, payment, refund, transfer, payout, adjustment) and an **idempotency key** that is unique per source event.
- Balances are derived from lines and can be cached in a materialised balance table updated in the same transaction.

### 4.2 Schema

```sql
CREATE TABLE ledger_account (
  id          uuid PRIMARY KEY,
  code        text NOT NULL,              -- e.g. 'PRO_PAYABLE'
  owner_type  text,                       -- 'PROFESSIONAL' | 'PLATFORM' | 'CUSTOMER'
  owner_id    uuid,
  currency    char(3) NOT NULL DEFAULT 'INR',
  UNIQUE (code, owner_type, owner_id, currency)
);

CREATE TABLE journal_entry (
  id               uuid PRIMARY KEY,
  occurred_at      timestamptz NOT NULL,
  source_type      text NOT NULL,
  source_id        text NOT NULL,
  idempotency_key  text NOT NULL UNIQUE,
  memo             text
);

CREATE TABLE journal_line (
  id         bigserial PRIMARY KEY,
  entry_id   uuid NOT NULL REFERENCES journal_entry(id),
  account_id uuid NOT NULL REFERENCES ledger_account(id),
  amount     bigint NOT NULL CHECK (amount <> 0)   -- +debit / -credit, paise
);
-- Deferred constraint trigger: SUM(amount) per entry_id = 0
```

### 4.3 Chart of accounts (core)

| Code | Meaning |
|---|---|
| `RZP_CLEARING` | Money captured by Razorpay, not yet settled |
| `BANK` | The platform's bank account |
| `CUSTOMER_PREPAID` | Customer payments for bookings not yet completed (liability) |
| `PRO_PAYABLE:{pro}` | Owed to the professional, held |
| `PRO_RELEASED:{pro}` | Released to Razorpay for settlement to the professional |
| `PLATFORM_COMMISSION_REVENUE` | Commission earned |
| `PLATFORM_FEE_REVENUE` | Visit or convenience fees |
| `PROMO_EXPENSE` | Coupon subsidy |
| `CANCELLATION_FEE_REVENUE` | Platform share of cancellation fees |
| `SAFETY_COMPENSATION_EXPENSE` | Platform-funded payments decided after a safety exit (§5.1) |
| `REFUNDS_PAYABLE` | Refunds initiated, not yet processed |
| `GATEWAY_FEES_EXPENSE` | Razorpay MDR and fees |
| `TAX_PAYABLE:{type}` | GST output and TCS (see §9) |
| `PRO_RECEIVABLE:{pro}` | Owed by the professional (penalties, cash commission, see §11) |
| `SUSPENSE` | Unmatched items awaiting reconciliation (must trend to zero) |

### 4.4 Postings (worked example: ₹1,798 services + ₹49 fee − ₹200 coupon = ₹1,647, 20% commission, taxes left out for clarity)

| Event | Debit | Credit |
|---|---|---|
| Payment captured | `RZP_CLEARING` 1,647 · `PROMO_EXPENSE` 200 | `CUSTOMER_PREPAID` 1,847 |
| Job completed | `CUSTOMER_PREPAID` 1,847 | `PRO_PAYABLE` 1,438.40 · `PLATFORM_COMMISSION_REVENUE` 359.60 · `PLATFORM_FEE_REVENUE` 49 |
| Hold released (dispute window closed) | `PRO_PAYABLE` 1,438.40 | `PRO_RELEASED` 1,438.40 |
| Razorpay settlement report | `PRO_RELEASED` 1,438.40 · `BANK` (208.60 − x) · `GATEWAY_FEES_EXPENSE` x | `RZP_CLEARING` 1,647 |

`BANK` is the platform's bank account and x is Razorpay's fee. Check: commission 359.60 + fee 49 − coupon 200 = 208.60, which is the platform's net before gateway fees.

## 5. Refunds and cancellation fees

- Refund amount comes from the **policy version snapshotted on the booking** (03 §8). The cancel API returns a preview first.
- The flow is one outbox-driven job:
  1. Ledger posts `CUSTOMER_PREPAID → REFUNDS_PAYABLE`, plus fee splits.
  2. Reverse the professional's transfer for the refunded share, if one was created.
  3. Create the Razorpay refund with `Idempotency`: receipt = `refund:{booking_id}:{seq}`.
  4. On the `refund.processed` webhook, post `REFUNDS_PAYABLE → RZP_CLEARING`.
- Refunds go to the original payment method. Wallet or credit refunds are a phase-2 option and would need their own ledger accounts.
- Admin refunds above a threshold need a second approver (four-eyes) and are audit-logged.
- Partial refunds for a disputed service quality complaint deduct from `PRO_PAYABLE` only after the dispute decision.

### 5.1 Safety exit: money frozen until a manager decides

A safety exit ([05 §4.5](05-trust-and-safety.md)) never triggers an automatic refund, release or fee.

**On `SAFETY_EXIT`**
- No cancellation fee is computed, whatever the timing.
- The Route transfer, if one was created, **stays on hold**. The `dispute_window_close` release is cancelled, and nothing else may release it.
- The customer's money stays in `CUSTOMER_PREPAID`, tagged with the safety case id. Nothing is posted yet.
- The booking shows *"Refund under review"* to the customer and *"Payment under review"* to the professional.

**On the manager's decision** (a case entry with customer refund R, professional payment P, reason and approver, [05 §7.1](05-trust-and-safety.md)), one outbox-driven job, idempotency key `safety:{case_id}:decision:{seq}`, does the following:

| Step | Ledger | Razorpay |
|---|---|---|
| Refund R to the customer (0 ≤ R ≤ amount paid) | `CUSTOMER_PREPAID → REFUNDS_PAYABLE` for R | Refund R on the original payment |
| Pay P to the professional | `CUSTOMER_PREPAID → PRO_PAYABLE` for what is left of the customer's payment, and `SAFETY_COMPENSATION_EXPENSE → PRO_PAYABLE` for any part of P the customer's payment doesn't cover | Reverse the held transfer to P if it's larger, or create a top-up transfer if P is larger. Then release the hold. |
| Any remainder | `CUSTOMER_PREPAID → PLATFORM_FEE_REVENUE` (only if management decides so explicitly) | — |

- The job refuses to run unless the decision entry has an approver different from the ops person who ran the call.
- If no decision is recorded within the target (proposed **2 working days**, D17), an alarm goes to the ops lead and the finance owner. Money still never moves by default.
- Razorpay refunds have a time limit on the original payment. If a decision is late enough to hit that limit, the refund goes out by bank payout from the platform account, with the same ledger postings. Confirm the limit with Razorpay.
- New account: `SAFETY_COMPENSATION_EXPENSE`, for platform-funded payments to professionals or customers after a safety exit.

## 6. Webhooks and idempotency

1. The endpoint `/v1/webhooks/razorpay` verifies `X-Razorpay-Signature` (HMAC-SHA256 of the raw body with the webhook secret) **before parsing**.
2. Insert into `payment_webhook_event (event_id UNIQUE, type, payload jsonb, received_at, processed_at, error)`. A duplicate `event_id` returns 200 straight away.
3. Respond **200 within ~1 s**. Processing happens in the worker (BullMQ `payments` queue).
4. Handlers are idempotent and **check state against Razorpay** (fetch payment or order) instead of trusting event order.
5. Events handled: `payment.captured`, `payment.failed`, `order.paid`, `refund.processed`, `refund.failed`, `transfer.processed`, `transfer.failed`, `settlement.processed`. Confirm the exact Route transfer and reversal event names in the current docs.
6. **Late capture after hold expiry:** if the slot is still free, revive the booking; otherwise auto-refund the payment and notify the customer.
7. **Missing webhooks:** a poller every 5 min checks PENDING_PAYMENT bookings older than 3 min against the Razorpay Orders API.
8. Every outbound call to Razorpay that creates something (orders, transfers, refunds) carries a deterministic receipt or idempotency reference derived from the booking id and sequence number.

## 7. Reconciliation

A daily job at 06:00 IST, plus an on-demand run from admin:

| Check | Source A | Source B | On mismatch |
|---|---|---|---|
| Payments | `payment` rows captured yesterday | Razorpay payments API / report | `SUSPENSE` entry, plus an exception in the admin queue |
| Refunds | `refund` rows | Razorpay refunds | Same |
| Transfers | `transfer` rows | Route transfers | Same |
| Settlements | Ledger `RZP_CLEARING` movements | Razorpay settlement recon report | Same |
| Bank | Settlement UTRs | Bank statement (CSV upload, manual at MVP) | Finance review |

Success criterion: the `SUSPENSE` balance is zero, or every item in it is explained, within 2 business days.

## 8. Professional earnings and payouts

- With Route, **payouts are Razorpay settlements** to the linked account on the agreed cycle, after the hold is released. The platform does not run a separate payout rail at MVP.
- The professional app shows statements from the ledger:
  - Pending: job done, dispute window open.
  - Released.
  - Settled: matched to the settlement report.
  - Deductions.
- **Deductions** (penalties, kit purchases, cash commission owed) are posted to `PRO_RECEIVABLE`, then **netted from the next transfer** (transfer amount = professional share − receivable, never below 0). The netting is recorded explicitly in the ledger.
- Monthly downloadable statement (PDF) with a TDS summary (§9).

## 9. Tax (CONFIRM WITH CA / COUNSEL)

Engineering builds a **tax engine interface** so that rates and rules are configuration, not code:

| Topic | Assumption to confirm | System impact |
|---|---|---|
| GST on services to customers | Who is the supplier on the invoice: the professional (marketplace model) or the platform (principal model)? Is the platform liable under **s.9(5) CGST** for these services? | Invoice issuer, GSTIN on invoice, `TAX_PAYABLE` postings |
| GST on commission and fees | The platform charges the professional GST on commission and the customer GST on the convenience fee. | Tax lines on internal invoices |
| GST TCS (s.52) | The platform as e-commerce operator collects TCS on net taxable supplies made through it by **GST-registered** suppliers. Rates have been revised recently; confirm the current rate. | Deduction on transfer, monthly GSTR-8 data export |
| TDS u/s 194-O | The platform deducts TDS on gross amount to e-commerce participants (rate revised from 1 Oct 2024; confirm current rate and PAN/no-PAN rates). | Deduction on transfer, quarterly return data, Form 16A for professionals |
| Professionals without GSTIN | Most individual professionals will be below the GST threshold. | `professional.gstin` nullable, with tax logic branching on it |
| Invoices | E-invoicing applicability by turnover; invoice numbering series per GSTIN and financial year | Gap-free sequence per series (database sequence plus a row lock) |

## 10. Coupons and promotions

- Types: flat, percentage with a cap, first booking, category, city, referral.
- Rules: validity window, minimum order, per-user limit, total budget, stacking (none at MVP).
- **Funding:** platform-funded by default. Professional co-funded promotions need an explicit opt-in and a ledger split.
- Coupon redemption reserves budget atomically: `UPDATE coupon SET used = used + 1 WHERE id = $1 AND used < max_uses`.

## 11. Cash on service (DECISION NEEDED; recommended: not at MVP)

Cash creates a receivable from the professional (the platform's commission), raises fraud and collection risk, and complicates TCS and TDS. If it is required later:
- The professional confirms the cash amount at completion, and the customer confirms it in the app.
- Post `PRO_RECEIVABLE` for commission plus fees. Net it from future transfers, and suspend the professional above a receivable limit.

## 12. Data retention
Financial records (ledger, invoices, payment metadata) are kept **8 years** (CONFIRM WITH CA). They are excluded from DPDP erasure requests on the grounds of legal obligation, but personal fields not needed for that obligation are minimised (see 08 §7).

## 13. Never do
- Store card numbers, CVV or UPI PINs. Checkout is fully Razorpay-hosted or SDK-based, which keeps the platform out of PCI DSS scope beyond SAQ-A.
- Trust amounts or payment status sent by the client app.
- Mark a booking paid from the Checkout success callback alone. Use it only as a hint to poll; the webhook or API fetch is the truth.

## 14. Planned extensions (roadmap R2)

Not in the MVP. Each needs its own design review and a CA opinion before build. Detail: [11 §4](11-product-roadmap.md).

**New accounts**

| Code | Meaning |
|---|---|
| `CUSTOMER_CREDIT:{customer}` | Prepaid value held for a customer: packages, gift cards, wallet refunds, referral credit (liability) |
| `MEMBERSHIP_DEFERRED_REVENUE` | Membership fees received, not yet earned (liability) |
| `MEMBERSHIP_REVENUE` | Membership fees earned, recognised month by month |
| `BREAKAGE_REVENUE` | Expired credit, recognised under the expiry policy (D24) |

**Postings**

| Event | Debit | Credit |
|---|---|---|
| Membership paid (yearly, ₹1,200) | `RZP_CLEARING` 1,200 | `MEMBERSHIP_DEFERRED_REVENUE` 1,200 |
| Month end, recognition | `MEMBERSHIP_DEFERRED_REVENUE` 100 | `MEMBERSHIP_REVENUE` 100 |
| Package or gift card bought | `RZP_CLEARING` | `CUSTOMER_CREDIT` |
| Session paid from credit | `CUSTOMER_CREDIT` | `CUSTOMER_PREPAID` (then the normal completion postings in §4.4) |
| Credit expires | `CUSTOMER_CREDIT` | `BREAKAGE_REVENUE` |

**Other money changes**
- **Memberships:** Razorpay Subscriptions with UPI Autopay and card e-mandates. RBI e-mandate rules apply (pre-debit notices, limits).
- **Packages:** the professional's share is funded **when each session completes**, never at purchase. So Route transfers are created per session, as today.
- **Group bookings:** one Route transfer per `booking_assignment`, each held and released on its own.
- **Instant payout for professionals:** Razorpay on-demand settlement or a payout partner, for a fee. Confirm availability and regulatory fit.
- **Hygiene kits (D25):** kit cost is posted to `PRO_RECEIVABLE` and netted from the next transfer (§8).
- **Tax (CONFIRM WITH CA):** GST timing for subscriptions, gift vouchers and prepaid packages.
