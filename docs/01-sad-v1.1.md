# Software Architecture Document (SAD)
## On-demand beauty and salon services marketplace

| | |
|---|---|
| **Version** | 1.2 (draft) |
| **Date** | 2027-01-01 |
| **Supersedes** | v1.0 (initial architecture proposal) |
| **Status** | For review. Items marked DECISION NEEDED need client sign-off. |

### Changes in v1.2 (2027-01-01)

- Added the **safety exit** ("I feel unsafe") from the management and ops draft *Booking flow and safety exit* (1 January 2027). Either party can end a booking at once. Ops call the reporter within 2 minutes, and management decides any refund or payment; nothing moves automatically. See [05 §4.5](05-trust-and-safety.md), [03 §5](03-booking-and-scheduling.md) and [04 §5.1](04-payments-and-ledger.md).
- Added restricted, append-only safety case records ([05 §7.1](05-trust-and-safety.md)) and decisions D16–D19 ([09 §5](09-nfr-and-mvp-plan.md)).

### Changes from v1.0

- Added the booking and scheduling design ([03](03-booking-and-scheduling.md)).
- Added the payments, ledger and payout design using Razorpay Route ([04](04-payments-and-ledger.md)).
- Added trust and safety as a top-level concern ([05](05-trust-and-safety.md)).
- Added the data model and API conventions ([06](06-data-model-and-api.md)).
- Added an async job layer, a transactional outbox and a real-time channel ([07](07-integrations-async-realtime.md)).
- Added these integrations: DLT-registered SMS, call masking, a KYC and background-verification vendor, and error tracking.
- Hardened the infrastructure with Multi-AZ RDS, WAF, VPC endpoints, PITR and a tested restore ([08](08-infrastructure-and-operations.md)).
- Added non-functional requirements and a phased MVP plan ([09](09-nfr-and-mvp-plan.md)).

---

## 1. Executive summary

The platform lets customers discover, book and pay for professional beauty, grooming and wellness services, delivered **at the customer's home** at launch. Salon partner bookings are a later phase.

It is made of three applications backed by one backend:

- **Customer app** (iOS and Android)
- **Professional app** (iOS and Android)
- **Admin dashboard** (web)

The backend is a **modular monolith**. It handles discovery, scheduling, professional allocation, payments and split settlement, notifications, trust and safety, and reporting.

## 2. Architecture objectives

| Objective | How the design meets it |
|---|---|
| Correct bookings | The database rejects overlapping bookings for one professional (exclusion constraint), and every booking follows an explicit state machine with timeouts. |
| Correct money | A double-entry ledger with idempotent webhook handling and daily reconciliation against Razorpay. |
| Safety | Verified professionals, an OTP to start each job, masked calls, SOS and live location during jobs. |
| Scalability | A stateless API on ECS behind an ALB, Postgres with a read replica, and Redis for cache, queues and real-time fan-out. |
| Multi-city from day one | `city_id`, timezone and service zones are in the schema from the start. City-level pricing and commission are configuration. |
| Compliance | The DPDP Act, TRAI DLT for SMS, RBI rules for marketplace payments (handled through Route), and GST and income-tax obligations. |
| Changeability | Module boundaries are enforced in code, so a module can be extracted later if load requires it. |
| Operability | SLOs, structured logs, traces, error tracking and alarms tied to business metrics. |

## 3. System context

```mermaid
flowchart LR
  C[Customer app] -->|HTTPS + WSS| API
  P[Professional app] -->|HTTPS + WSS| API
  A[Admin dashboard] -->|HTTPS| API
  subgraph AWS ap-south-1
    API[NestJS API<br/>ECS Fargate]
    W[Worker<br/>ECS Fargate]
    DB[(RDS Postgres<br/>+ PostGIS)]
    R[(ElastiCache Redis)]
    S3[(S3)]
    API --- DB
    API --- R
    W --- DB
    W --- R
    API --- S3
  end
  API <-->|orders, webhooks| RZP[Razorpay + Route]
  W --> SMS[DLT SMS provider]
  W --> WA[WhatsApp Business API]
  W --> FCM[FCM / APNs]
  W --> EM[Email provider]
  API --> MAPS[Google Maps Platform]
  API <--> MASK[Call masking]
  API <--> KYC[KYC + background verification]
```

## 4. Application components

### 4.1 Customer app
- Phone number and OTP sign-in.
- Catalogue, search and service details, with prices shown for the customer's city.
- Address management with a pin-drop and a serviceability check.
- Slot selection and choice of professional (or "best available").
- Payment (UPI, cards, netbanking, wallets), coupons and invoices.
- Live booking tracking: assignment, professional en route, ETA.
- Start-of-service OTP, masked calls to the professional, SOS, safety exit ("I feel unsafe").
- Reschedule and cancel under the policy shown at booking time.
- Ratings, reviews and support tickets.

### 4.2 Professional app
- Onboarding, KYC, background verification, bank account linking (Route linked account), and agreement acceptance.
- Skills and service menu, home base and service radius.
- Weekly schedule, leave and blocked time.
- Job offers with an accept-or-decline countdown.
- Navigation, an "on the way" status, live location while en route and on the job.
- Job start (customer OTP), before and after photos (optional), job completion.
- Earnings, payouts and statements; ratings received; SOS, safety exit.

### 4.3 Admin dashboard
- Customer and professional management, with a verification queue.
- Catalogue, categories, city and zone setup, pricing and commission rules.
- Booking console: search, manual reassign, cancel or refund with a reason code.
- Payments, refunds, payouts, reconciliation exceptions.
- Promotions and coupons.
- Trust and safety incident queue, and a restricted safety case screen with the call script and the manager money decision.
- Support desk (integrated vendor, see 07) and reports.
- Granular RBAC and a full audit log of every admin action.

## 5. Technology architecture

| Layer | Technology | Notes |
|---|---|---|
| Customer and professional apps | React Native with **Expo** (EAS Build, EAS Update) | Over-the-air JS fixes. Both apps live in one monorepo with shared packages. |
| Admin frontend | Next.js | Internal only, behind SSO or IP allow-list plus MFA. |
| Backend | Node.js, **NestJS** modular monolith | Separate API and worker processes built from the same codebase. |
| Database | PostgreSQL 16 on RDS with **PostGIS** and **btree_gist** | Multi-AZ in production. |
| Cache, queue and pub/sub | Redis (ElastiCache) | Cache, **BullMQ** jobs, Socket.IO adapter, rate limits. |
| Object storage | S3 (private) with CloudFront for public catalogue media | KYC documents are never served through CloudFront. |
| Compute | ECS Fargate | Services: `api`, `worker`, `admin-web`. |
| IaC | Terraform | Per-environment state, with modules shared across environments. |
| CI/CD | GitHub Actions to ECR to ECS | OIDC to AWS with no long-lived keys. |
| Monorepo | pnpm workspaces with Turborepo | Apps, API, shared types, generated API client. |
| Observability | CloudWatch, **Sentry**, **OpenTelemetry** | See 08. |
| Payments | Razorpay Payments with **Route** | See 04. |
| Maps | Google Maps Platform (Places, Geocoding, Routes) | See 07. |

## 6. Backend modules

The backend stays one deployable. Module boundaries are enforced with lint rules, so a module reaches another only through its public service interface or through domain events, never through its tables.

| Module | Owns |
|---|---|
| `identity` | Users, OTP, sessions, devices, RBAC |
| `customer` | Customer profiles, addresses |
| `professional` | Profiles, skills, documents, verification status, linked account |
| `catalogue` | Categories, services, add-ons, city price books |
| `geo` | Cities, service zones (PostGIS), serviceability, travel-time estimates |
| `scheduling` | Working hours, leave, availability computation |
| `booking` | Booking aggregate, state machine, allocation, offers |
| `payment` | Orders, payments, refunds, webhook ingestion |
| `ledger` | Double-entry accounts and journal entries, payouts, statements |
| `pricing` | Commission rules, fees, coupons and promotions |
| `notification` | Templates, channel routing, preferences, delivery log |
| `trust` | Job OTP, SOS, incidents, call masking sessions, blocklists |
| `review` | Ratings, reviews, moderation |
| `support` | Ticket bridge to the support desk vendor |
| `reporting` | Read-model queries on the replica, exports |
| `audit` | Append-only admin audit log |

Cross-module side effects (notifications, ledger postings, search index updates) go through **domain events written to an outbox table** in the same transaction, then dispatched by the worker. See 07.

## 7. Key designs (summaries)

### 7.1 Booking and scheduling
The schedulable unit is a **professional's time range**: service duration, plus setup and packing buffers, plus travel time from the previous job. A Postgres `EXCLUDE USING gist` constraint makes overlapping holds or bookings for the same professional impossible. A booking moves through `HELD → PENDING_PAYMENT → CONFIRMED → ASSIGNED → EN_ROUTE → IN_PROGRESS → COMPLETED`, with cancellation, no-show and dispute branches. Every waiting state has a timeout job. Full design: [03](03-booking-and-scheduling.md).

### 7.2 Payments and ledger
Customers pay through Razorpay Orders. The professional's share goes to their **Route linked account** with transfers held until the job completes. Commission, fees, coupon subsidies, refunds and payouts are recorded in a **double-entry ledger**. Webhooks are verified, stored raw and processed idempotently. A daily job reconciles the ledger against Razorpay settlement reports. Full design: [04](04-payments-and-ledger.md).

### 7.3 Trust and safety
Professionals are activated only after KYC, background verification and training. Every job starts with a customer OTP. Calls go through number masking. Both sides have SOS during a job, which sends live location to an on-call operations team. Either side can also use the **safety exit**: the booking ends at once, the money is frozen, and ops call the reporter within 2 minutes. A manager then decides the refund and payment. Full design: [05](05-trust-and-safety.md).

## 8. Security architecture

- TLS 1.2 or later everywhere. HSTS on web.
- Encryption at rest with KMS on RDS, S3 and ElastiCache. **Field-level encryption** for KYC identifiers and bank details.
- Phone and OTP authentication for customers and professionals. Short-lived access tokens (15 min) and rotating refresh tokens bound to the device.
- Admins sign in through SSO with MFA. RBAC uses granular permissions, not just roles. Sensitive actions (refunds above a threshold, payout changes, PII export) need a second approver.
- OTP abuse controls: rate limits per phone number, device and IP, a ceiling on SMS spend, and CAPTCHA after repeated failures.
- Every resource lookup is scoped to the caller to prevent IDOR. Professionals see customer data only for active jobs, and the address is revealed only after assignment.
- Request validation with DTOs and class-validator, parameterised queries only, and AWS WAF managed rules.
- Secrets live in AWS Secrets Manager. CI deploys through GitHub OIDC.
- Append-only audit log for admin actions.
- Dependency and container scanning in CI, a pentest before launch, then yearly.

Detail: [08](08-infrastructure-and-operations.md).

## 9. Infrastructure architecture

The platform runs in a single AWS region, **ap-south-1 (Mumbai)**, across three availability zones. ALB and NAT sit in public subnets. ECS tasks, RDS and Redis sit in private subnets. VPC endpoints carry S3, ECR, Secrets Manager and CloudWatch traffic to cut NAT cost. WAF sits in front of the ALB and CloudFront. Production RDS is Multi-AZ with 14-day PITR, and restores are tested monthly. Environments are `dev`, `staging` and `prod` in **separate AWS accounts**. Detail: [08](08-infrastructure-and-operations.md).

## 10. Integration architecture

| Purpose | Provider (proposed) | DECISION NEEDED |
|---|---|---|
| Payments, split settlement | Razorpay Payments with Route | Activate Route on the merchant account. |
| OTP and transactional SMS | MSG91 or Gupshup (DLT-registered) | Pick a vendor and register DLT entity, header and templates. |
| WhatsApp | Meta WhatsApp Cloud API via a BSP (Gupshup, Interakt) | Pick a BSP and get templates approved. |
| Push | Firebase Cloud Messaging (APNs through FCM) | |
| Email | Amazon SES | |
| Call masking | Exotel or Knowlarity | Pick a vendor. |
| KYC and background verification | DigiLocker-based KYC through a vendor (IDfy, Signzy, HyperVerge) plus a BGV vendor | Pick a vendor. |
| Maps | Google Maps Platform | |
| Support desk | Freshdesk or Zendesk (buy, don't build) | Pick a vendor. |
| Product analytics | PostHog or Mixpanel | |
| Error tracking | Sentry | |

## 11. DevOps and deployment

- Short-lived feature branches with PR checks: lint, type-check, unit tests, integration tests against Postgres in Docker, SAST, dependency audit, image scan.
- Merging to `dev` deploys to the dev environment. Merging to `main` deploys to staging. Production deploys from a release tag after manual approval. Detail: [10 §4](10-development-plan.md).
- ECS rolling deployments with the circuit breaker, which rolls back automatically on failed health checks.
- Database migrations are a separate pipeline step that runs before deploy and follows expand-then-contract.
- Mobile: EAS Build for store builds, EAS Update channels for JS-only fixes. The API enforces a minimum supported app version.

## 12. Future enhancements (post-MVP)

The full plan, with effort, data gates and decisions, is in [11 Product roadmap](11-product-roadmap.md).

- **R1 Launch+:** beauty profile, rebooking reminders, sealed hygiene kit check, booking over WhatsApp, one more language.
- **R2 Growth:** memberships, packages and gift cards, grouping nearby jobs, off-peak pricing, group bookings, tools for professionals, experiments and a data warehouse.
- **R3 Intelligence:** smart allocation, demand forecasting, AI support and ops assistants, fraud detection, photo analysis, AR try-on. No AI ever handles safety cases or approves money.
- **R4:** salon partners (in-salon bookings, a different capacity model, see 03 §9).
- **Later:** recurring appointments; international expansion, which brings multi-currency, other payment gateways and data residency review.

## 13. Architecture decisions (summary)

| ID | Decision | Rationale |
|---|---|---|
| ADR-01 | Modular monolith, not microservices | Team size, consistency needs, speed of change |
| ADR-02 | Database-enforced no-overlap for professional time | Correctness can't depend on application locks |
| ADR-03 | Razorpay Route for split settlement | Avoids holding third-party funds, which is regulated |
| ADR-04 | Double-entry ledger as the money source of truth | Auditable, reconcilable payouts and refunds |
| ADR-05 | BullMQ on Redis with a transactional outbox | No new infrastructure, and events can't drift from database state |
| ADR-06 | Socket.IO for live tracking, FCM for background | Real-time in the foreground, reliable delivery in the background |
| ADR-07 | Expo-managed React Native | OTA updates, simpler native builds |
| ADR-08 | Separate AWS accounts per environment | Contains the damage from mistakes, gives clean IAM |
| ADR-09 | Buy, don't build, support desk and KYC | Not differentiating, and compliance-heavy |
