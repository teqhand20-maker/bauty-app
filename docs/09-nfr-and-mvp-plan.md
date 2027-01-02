# Non-functional requirements and MVP plan

**Version:** 1.4 draft · **Date:** 2027-01-02 (roadmap decisions D20–D25)

## 1. Non-functional requirements

Volumes are **planning assumptions** and must be replaced with the client's business plan figures (**DECISION NEEDED**).

| Category | Requirement | Launch (single city) | 12 months (≈5 cities) |
|---|---|---|---|
| Volume | Completed bookings per day | 200 | 5,000 |
| | Active professionals | 150 | 3,000 |
| | Peak concurrent app users | 1,000 | 20,000 |
| | Peak API requests per second | 50 | 800 |
| Performance | Slot search p95 | < 800 ms | < 800 ms |
| | Other API reads p95 | < 300 ms | < 300 ms |
| | App cold start (mid-range Android) | < 3 s | < 3 s |
| Availability | API monthly availability | 99.9% | 99.9% |
| | Planned maintenance | Zero-downtime deploys; database maintenance in 02:00–05:00 IST windows | Same |
| Data | RPO / RTO (availability zone loss) | ≈0 / < 5 min | Same |
| | RPO / RTO (region loss) | 5 min / 4 h | Same |
| Security | External pentest | Before launch, no open High findings | Yearly |
| Compliance | DLT, DPDP, tax readiness | Complete at launch | Audit-ready |
| Mobile | Supported OS | Android 9+ (API 28), iOS 16+ | Review yearly |
| | Low-end devices | Usable on 3 GB RAM Android, 3G-like connections | Same |
| Accessibility | WCAG 2.1 AA for admin; platform accessibility APIs in apps (labels, dynamic type, contrast) | Yes | Yes |
| Localisation | Languages | English + Hindi (**DECISION NEEDED**) | + regional languages per city |
| Safety | SOS acknowledgement | < 2 min, around the clock during service hours | Same |

The architecture in 01 handles the 12-month figures on the sizing in 08 §2 by scaling ECS and RDS vertically. The first expected bottleneck is the slot search query, which can be fixed with caching availability per professional per day in Redis, invalidated on block changes.

## 2. Phases

```mermaid
gantt
  dateFormat  YYYY-MM-DD
  title Indicative plan (starts after design sign-off)
  section Phase 0: Foundations
  Vendor onboarding (DLT, WhatsApp, Route, KYC, masking) :p0a, 2027-01-11, 6w
  AWS accounts, Terraform, CI/CD, monorepo                :p0b, 2027-01-11, 3w
  section Phase 1: MVP
  Identity, catalogue, geo, scheduling                    :p1a, after p0b, 4w
  Booking state machine + allocation                      :p1b, after p1a, 4w
  Payments, Route, ledger, refunds                        :p1c, after p1a, 5w
  Pro onboarding/KYC + trust & safety                     :p1d, after p1a, 5w
  Apps UI (customer + pro) + admin                        :p1e, after p0b, 12w
  Hardening, pentest, load test, UAT                      :p1f, after p1c, 3w
  Soft launch (1 city, limited zones)                     :milestone, after p1f, 0d
  section Phase 2
  Multi-professional jobs, wallets, referrals, more cities :p2, after p1f, 10w
  section Phase 3
  Salons, smart allocation, memberships, recommendations   :p3, after p2, 12w
```

The plan is **indicative**. It assumes a team of roughly 2 backend, 2 mobile, 1 frontend (admin), 1 QA, 0.5 DevOps, 1 product or design, and 1 ops lead for professional onboarding. **DECISION NEEDED:** team size and the target launch date. With a smaller team the plan stretches roughly in proportion.

## 3. MVP scope

### In scope (soft launch, one city)

| Area | Included |
|---|---|
| Customer app | OTP login, catalogue and search, address with serviceability, slot booking (best available + choice of professional), Razorpay payment, coupons (platform-funded), tracking, OTP to start, masked calls, SOS, safety exit ("I feel unsafe"), cancel and reschedule, ratings, help through the support desk, English + 1 language |
| Professional app | Onboarding with KYC, BGV and bank, schedule and leave, job offers, navigation deep link, en route / arrive / start / complete, earnings and statements, ratings, SOS, safety exit |
| Admin | City, zone and catalogue setup, price books and commission, professional verification queue, booking console with reassign / cancel / refund, refunds with four-eyes approval, reconciliation exceptions, incident queue, restricted safety case queue with manager money decision, coupons, core reports, RBAC, audit log |
| Backend | Everything in 03, 04 (no cash), 05, 06 and 07 at MVP level, plus the roadmap data hooks in 06 §8 |
| Ops | Staffed SOS response and allocation monitoring during all service hours |

### Deferred

| Item | Phase | Reason |
|---|---|---|
| Cash on service | 2 or never | Fraud and receivables risk (04 §11) |
| Multi-professional jobs (bridal or group) | 2 | Allocation complexity |
| Wallet and credits, referral programme | R2 ([11 §4.2](11-product-roadmap.md)) | Ledger extension, abuse controls |
| Memberships and subscriptions | R2 ([11 §4.1](11-product-roadmap.md)), moved earlier | Main lever for repeat bookings; pricing set from R1 data |
| Recurring appointments | 3 | Allocation over long horizons |
| Salon partners | R4 ([11](11-product-roadmap.md)) | Different capacity model (03 §9) |
| Smart (ML) allocation; off-peak pricing (no surge) | R3 / R2 ([11](11-product-roadmap.md)) | Needs history; the rule-based score covers the MVP |
| AI recommendations, support assistant, photo analysis, try-on | R3 ([11 §5](11-product-roadmap.md)) | Needs data volume and consent |
| Product and kit sales to professionals | 2 (if needed) | Depends on business decision |
| Warehouse and advanced analytics | 2–3 | Replica + PostHog cover the MVP |

## 4. Launch readiness checklist

- [ ] DLT entity, headers and templates approved; WhatsApp templates approved.
- [ ] Razorpay live account with Route enabled; webhook endpoints verified in live mode.
- [ ] CA sign-off on invoice model, GST TCS and TDS handling (04 §9).
- [ ] Counsel sign-off on terms, privacy policy, professional agreement, Aadhaar handling, DPDP notice.
- [ ] Pentest done; all High and Critical findings fixed.
- [ ] Load test at 3× launch peak: no SLO breach; concurrency test on holds passes.
- [ ] Restore test of production database snapshot done and timed.
- [ ] Runbooks: payment webhook backlog, Redis failover, RDS failover, vendor outage (SMS, Maps, masking), SOS escalation.
- [ ] Ops team trained; SOS and safety rota staffed with an escalation chain; drills done end to end for SOS and for a safety exit started by each side (customer and professional), including the unreachable-reporter path.
- [ ] At least 50 active, verified professionals in the launch zones before opening to customers.
- [ ] App store listings, privacy labels (Data Safety and Privacy Nutrition) filled in accurately.

## 5. Decisions needed from the client

| # | Decision | Proposed default | Affects |
|---|---|---|---|
| D1 | Allocation mode | Best available by default, choosing a professional optional | 03 §7 |
| D2 | Cancellation and reschedule fees and windows | 03 §8 table (₹100 and ₹200, the same as the 1 Jan 2027 ops draft). Never applied to a safety exit. | 03, 04 |
| D3 | Are professionals contractors or employees? | Independent contractors (marketplace model) | Tax, invoices, Route, legal |
| D4 | Invoice model (who is the supplier?) | Marketplace: professional is the supplier; platform invoices its fees | 04 §9 |
| D5 | Cash on service | No at MVP | 04 §11 |
| D6 | Commission rates per category | — | `pricing` |
| D7 | Launch city, zones, categories, service hours | — | Data, ops |
| D8 | Languages | English + Hindi | Apps, templates, DLT |
| D9 | Vendors per capability | 07 §2 proposals | Integrations |
| D10 | Business-plan volumes | 09 §1 assumptions | Sizing, cost |
| D11 | Ops staffing for SOS and allocation | Staffed during all service hours | 05 §4.4 |
| D12 | Kit and product supply to professionals | Out of scope at MVP | 04 §8 deductions |
| D13 | Admin identity provider | Google Workspace | 08 §2 |
| D14 | ORM | Drizzle | 06 §3 |
| D15 | Team size and launch date | §2 assumptions | Plan |
| D16 | How fast must the safety call start? | Within 2 minutes, whenever jobs are running | 05 §4.5, 08 §6 |
| D17 | How fast must the refund and payment be decided after a safety exit? | Within 2 working days | 04 §5.1, 05 §4.5 |
| D18 | How long are safety case records kept? | 8 years after the case closes (CONFIRM WITH COUNSEL) | 05 §7.1, 08 §7 |
| D19 | Can safety calls be recorded? | Only after telling the person (CONFIRM WITH COUNSEL) | 05 §7.1 |
| D20 | Order of R3 (AI) and R4 (salons) | R3 first; salons in parallel if they fit the remaining capacity | 11 §7 |
| D21 | Data warehouse | Redshift Serverless (AWS ap-south-1) | 08 §10 |
| D22 | Hire an ML or data engineer for R3 | Yes, from month 5 after launch | 11 §5 |
| D23 | Membership price and benefits | Set from R1 data | 11 §4.1 |
| D24 | Package and gift card expiry and breakage policy | 12 months (CONFIRM WITH CA / COUNSEL) | 04 §14 |
| D25 | Hygiene kit supply (links to D12) | Platform supplies sealed kits at cost, deducted from earnings | 04 §14, 05 §10 |
