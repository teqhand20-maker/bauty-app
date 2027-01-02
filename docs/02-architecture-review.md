# Architecture review of SAD v1.0

**Date:** 2026-12-22 · **Reviewed document:** SAD v1.0 (initial architecture proposal)

## Verdict

The stack choice is sound and should be kept: a NestJS modular monolith, PostgreSQL, Redis, ECS Fargate, Terraform and GitHub Actions. v1.0 is a feature list plus an infrastructure list. It leaves out the designs that decide whether this marketplace works:

1. Booking consistency.
2. Money movement.
3. Safety of professionals and customers in the home.

It also misses several India-specific compliance requirements.

## Findings

Severity: **Critical** means build should not start without it. **High** means it is needed before launch. **Medium** means it should be planned now.

| # | Severity | Finding | Resolved in |
|---|---|---|---|
| R1 | Critical | There is no slot model: service duration, buffers and travel time between at-home jobs are undefined. | [03 §2–3](03-booking-and-scheduling.md) |
| R2 | Critical | Nothing prevents double-booking. | [03 §4](03-booking-and-scheduling.md) |
| R3 | Critical | There is no booking state machine, timeouts or reassignment. | [03 §5–6](03-booking-and-scheduling.md) |
| R4 | Critical | The allocation rule is ambiguous: §3.1 says the customer picks, while §10 lists "smart allocation" as future work. | [03 §7](03-booking-and-scheduling.md) |
| R5 | Critical | Serviceability and geography are missing: no cities, zones or PostGIS. | [03 §3](03-booking-and-scheduling.md), [06](06-data-model-and-api.md) |
| R6 | Critical | There is no money-flow design. Holding professionals' funds directly would bring RBI payment-aggregator rules into play. | [04 §2](04-payments-and-ledger.md) |
| R7 | Critical | There is no ledger. Payouts and commission have no auditable source of truth. | [04 §4](04-payments-and-ledger.md) |
| R8 | High | Webhook idempotency and reconciliation are missing. | [04 §6–7](04-payments-and-ledger.md) |
| R9 | High | GST TCS (s.52) and TDS u/s 194-O are not considered. | [04 §9](04-payments-and-ledger.md) |
| R10 | Critical | There is no trust and safety design: verification, job OTP, masking, SOS. | [05](05-trust-and-safety.md) |
| R11 | Critical | There is no DLT-registered SMS provider, so OTP can't be delivered. | [07 §2](07-integrations-async-realtime.md) |
| R12 | High | The DPDP Act (consent, retention, erasure, breach notice) and Aadhaar storage rules are not addressed. | [05 §3](05-trust-and-safety.md), [08 §7](08-infrastructure-and-operations.md) |
| R13 | High | There is no async processing layer or outbox. | [07 §3](07-integrations-async-realtime.md) |
| R14 | High | "Real-time" has no mechanism defined. | [07 §4](07-integrations-async-realtime.md) |
| R15 | High | There are no OTP abuse controls against SMS pumping. | [05 §6](05-trust-and-safety.md), [08 §5](08-infrastructure-and-operations.md) |
| R16 | High | Observability is limited to CloudWatch: no error tracking, tracing or SLOs. | [08 §6](08-infrastructure-and-operations.md) |
| R17 | Medium | Infrastructure omits Multi-AZ, WAF, VPC endpoints, region, restore testing and account separation. | [08 §2–4](08-infrastructure-and-operations.md) |
| R18 | Medium | Reporting would run on the primary database. | [08 §2](08-infrastructure-and-operations.md), [06 §5](06-data-model-and-api.md) |
| R19 | Medium | Mobile delivery is undefined: OTA updates, monorepo, minimum app version. | [01 §11](01-sad-v1.1.md), [06 §7](06-data-model-and-api.md) |
| R20 | Medium | Cancellation, reschedule, dispute and refund policy are missing from the product. | [03 §8](03-booking-and-scheduling.md), [04 §5](04-payments-and-ledger.md) |
| R21 | Medium | There are no NFRs: scale, SLOs, RPO and RTO. | [09 §1](09-nfr-and-mvp-plan.md) |
| R22 | Medium | There is no MVP scope or phasing. | [09 §2–3](09-nfr-and-mvp-plan.md) |
| R23 | Medium | API style and versioning are undefined. | [06 §6–7](06-data-model-and-api.md) |
| R24 | Medium | Support desk: build versus buy is not addressed. | [07 §2](07-integrations-async-realtime.md) |

## Updates since the review

| Date | Change | Where |
|---|---|---|
| 2026-12-26 | Development plan added: team, sprints, estimates, capacity check | [10](10-development-plan.md) |
| 2027-01-01 | **Safety exit** added from the management and ops draft *Booking flow and safety exit*. Either party can end a booking at once, ops call the reporter within 2 minutes, and management decides the money. This replaces the earlier professional-only "leave a job" rule. | [03 §5](03-booking-and-scheduling.md), [04 §5.1](04-payments-and-ledger.md), [05 §4.5, §7.1](05-trust-and-safety.md), decisions D16–D19 |
| 2027-01-02 | **Post-MVP roadmap** (R1–R4), with extension points written into each design and small MVP data hooks | [11](11-product-roadmap.md), [06 §8](06-data-model-and-api.md), decisions D20–D25 |

## What v1.0 got right

- A modular monolith, not microservices.
- Managed services (RDS, ElastiCache, Fargate) with no self-managed infrastructure.
- Infrastructure as code and CI/CD planned from day one.
- Separate dev, staging and production environments.
- Private subnets for workloads.

## Open business questions

These are carried into [09 §5](09-nfr-and-mvp-plan.md).

- Are professionals contractors or employees? (D3)
- Who supplies products and kits, and is that cost deducted from earnings? (D12, D25)
- Is cash on service allowed? (D5)
- Is dynamic or surge pricing part of the launch? (no surge; off-peak discounts in R2, [11 §4.4](11-product-roadmap.md))
- Which city and categories come first? (D7)
- Which languages besides English? (D8)
