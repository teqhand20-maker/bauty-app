# Architecture documentation

On-demand beauty and salon services marketplace (India). This folder holds the architecture set that follows the review of SAD v1.0.

| # | Document | What it decides |
|---|---|---|
| 01 | [Software Architecture Document v1.1](01-sad-v1.1.md) | The master document. It replaces v1.0 and links to the detailed designs. |
| 02 | [Architecture review of v1.0](02-architecture-review.md) | The gaps found in v1.0 and where each one is resolved. |
| 03 | [Booking and scheduling design](03-booking-and-scheduling.md) | Slot model, travel buffers, state machine, double-booking prevention, allocation. |
| 04 | [Payments, ledger and payouts design](04-payments-and-ledger.md) | Razorpay Route, double-entry ledger, webhooks, refunds, reconciliation, tax. |
| 05 | [Trust and safety design](05-trust-and-safety.md) | Professional KYC and verification, job-start OTP, call masking, SOS, fraud. |
| 06 | [Data model and API conventions](06-data-model-and-api.md) | Core ERD, schema rules, REST conventions, mobile version compatibility. |
| 07 | [Integrations, async processing and real-time](07-integrations-async-realtime.md) | Vendors, job queue and outbox, WebSockets, notifications. |
| 08 | [Infrastructure, security and operations](08-infrastructure-and-operations.md) | AWS layout, environments, CI/CD, observability, backup and DR, data protection. |
| 09 | [Non-functional requirements and MVP plan](09-nfr-and-mvp-plan.md) | Targets, phases, MVP scope, open business decisions. |
| 10 | [Development plan](10-development-plan.md) | Team, repo layout, branching, sprints, estimates and capacity, dependencies, testing, risks. |
| 11 | [Product roadmap](11-product-roadmap.md) | Post-MVP releases R1–R4: features, data gates, effort and capacity, decisions D20–D25. |

## Status

Documents are drafts. 01 and 03–10 were updated on **2027-01-01** to add the safety exit from the management and ops draft *Booking flow and safety exit* (1 January 2027). Decisions marked **DECISION NEEDED** need sign-off from the client before build starts. Items marked **CONFIRM WITH CA / COUNSEL** are tax or legal points that need a professional opinion; nothing in this folder is tax or legal advice.

## Suggested reading order

- **Client and business stakeholders:** 01, then 09, 05 and 11.
- **Engineering:** 01, then 03, 04, 06, 07 and 08.
