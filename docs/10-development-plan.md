# Development plan

**Version:** 1.3 draft · **Date:** 2027-01-02 (roadmap linked; data hooks added) · **Scope:** Phase 0 (foundations) and Phase 1 (MVP soft launch) from [09](09-nfr-and-mvp-plan.md). Phases 2 and 3 are summarised in §13.

## 1. Planning assumptions

These need client confirmation (D10 and D15 in [09 §5](09-nfr-and-mvp-plan.md)).

| Assumption | Value |
|---|---|
| Start date | **Mon 2027-01-11**, once the design is signed off and the team is in place |
| Sprint length | 2 weeks; Phase 0 is a 3-week Sprint 0 |
| Team | 2 backend, 2 mobile (React Native), 1 frontend (admin), 1 QA, 0.5 DevOps, 1 product manager / designer, 1 ops lead |
| Focus factor | 80% of time on planned work; the rest goes to meetings, reviews, support and unplanned work |
| Launch | One city, a few service zones, at least 50 active professionals |

## 2. Team and responsibilities

| Area | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Backlog and priorities | PM | Client sponsor | Tech lead | Team |
| Architecture and code quality | Tech lead (senior backend) | Tech lead | All engineers | PM |
| Backend modules | Backend engineers | Tech lead | Mobile, FE | QA |
| Customer and professional apps | Mobile engineers | Mobile lead | Designer | QA |
| Admin dashboard | FE engineer | Tech lead | Ops lead | — |
| Infrastructure and CI/CD | DevOps | Tech lead | Backend | Team |
| Test strategy and release sign-off | QA | Tech lead | PM | Client |
| Vendor onboarding (DLT, WhatsApp, Route, KYC, masking) | PM | Client sponsor | Tech lead | Team |
| Professional recruitment and training, SOS rota | Ops lead | Client sponsor | PM | Team |
| Tax and legal sign-offs | Client | Client sponsor | CA / counsel | PM, Tech lead |

## 3. Repository and code structure

A single monorepo (`bauty-app`) using pnpm workspaces and Turborepo:

```
apps/
  api/                NestJS: HTTP + WebSocket entry point
  worker/             NestJS: BullMQ consumers, outbox dispatcher, cron jobs
  customer-app/       Expo React Native
  pro-app/            Expo React Native
  admin-web/          Next.js
packages/
  domain/             Shared types, enums, booking state definitions
  api-client/         Typed client generated from OpenAPI
  ui-native/          Shared RN design system (tokens, components)
  config/             ESLint, tsconfig, Prettier presets
  testing/            Factories, fixtures, Testcontainers helpers
backend/modules/      identity, customer, professional, catalogue, geo,
                      scheduling, booking, payment, ledger, pricing,
                      notification, trust, review, support, reporting, audit
infra/
  terraform/          modules/ + envs/{dev,staging,prod}
docs/                 This documentation
.github/workflows/    CI/CD pipelines
```

- **Module boundaries:** one module may only import another module's `public` folder, and an ESLint rule enforces this ([01 §6](01-sad-v1.1.md)).
- **Code owners:** a `CODEOWNERS` file requires tech lead review on `ledger`, `payment`, `booking/state-machine` and `infra/`.

## 4. Branching and release workflow

| Branch | Purpose | Deploys to | Protection |
|---|---|---|---|
| `feature/<ticket>-<slug>`, `fix/...` | Day-to-day work, short-lived (under 3 days) | Preview (optional) | — |
| `dev` | Integration branch; feature PRs merge here | **dev** environment, automatically | PR + 1 review + green CI |
| `main` | Release candidate branch; `dev` is merged in at the end of each sprint | **staging**, automatically | PR + 2 reviews + green CI + QA sign-off |
| `v*` tags on `main` | Production releases | **prod** after manual approval | Tech lead or PM approves |
| `hotfix/...` | Urgent production fixes, branched from the latest tag | prod, then merged back to `main` and `dev` | Same as `main` |

- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`). Release notes are generated from them.
- **Feature flags:** half-finished features are merged behind flags rather than kept on long-lived branches.
- **Database migrations:** every PR with a migration also needs a rollback note. The expand/contract rules in [06 §3](06-data-model-and-api.md) apply.
- **Mobile releases:** store builds are made from release tags. EAS Update channels are `dev`, `staging` and `production`.

## 5. Environments

| Env | Purpose | Data | Payments | Ready by |
|---|---|---|---|---|
| Local | Developer machines; Docker Compose (Postgres + PostGIS, Redis, mock vendors) | Seed script | Razorpay test | Sprint 0 |
| dev | Integration, demos to the team | Synthetic seed | Razorpay test | Sprint 0 |
| staging | QA, UAT, load tests, pentest | Synthetic, sized close to production | Razorpay test | Sprint 2 |
| prod | Live service | Real | Razorpay live + Route | Sprint 5 (dark), launch after Sprint 6 |

## 6. Milestones

| # | Milestone | Target date | Exit criteria |
|---|---|---|---|
| M0 | Design sign-off | 2027-01-08 | D1–D19 decided or defaulted; vendor applications submitted |
| M1 | Foundations ready | 2027-01-29 | CI/CD to dev green; auth skeleton; monorepo; Terraform for dev and staging |
| M2 | First bookable flow (test mode) | 2027-03-12 | A customer can book and pay in test mode in staging; a professional can accept |
| M3 | Feature complete | 2027-04-09 | All MVP scope in [09 §3](09-nfr-and-mvp-plan.md) built behind flags; production environment up |
| M4 | Launch ready | 2027-04-23 | Launch checklist in [09 §4](09-nfr-and-mvp-plan.md) complete |
| M5 | Soft launch | **2027-04-26** | Live in one city with limited zones |

**Schedule risk:** this timeline has **no contingency**, and the capacity check in §8 shows the backend is over-committed. The realistic options are in §8. Without one of them, plan on a soft launch around **late May 2027**.

## 7. Sprint plan

### Sprint 0: Foundations (2027-01-11 → 01-29, 3 weeks)
- Monorepo, lint and test tooling, CODEOWNERS, PR templates.
- Terraform: AWS accounts and SSO, VPC, ECR, RDS, Redis, ECS for dev and staging.
- CI: lint, type-check, tests, image build, deploy to dev on merge to `dev`.
- NestJS skeleton: config, structured logging with PII redaction, error format (Problem Details), health checks, OpenTelemetry, Sentry.
- Database migration tooling and the first schema (user, city, zone).
- Outbox table and dispatcher, BullMQ setup, Bull Board.
- RN apps: Expo projects, navigation, design tokens, API client generation, Sentry.
- Admin: Next.js shell, SSO login, layout.
- Design: wireframes for the core booking flow and professional job flow.
- **Ops and vendors:** start DLT registration, WhatsApp BSP onboarding, Razorpay Route activation, choice of KYC, BGV and masking vendors.

### Sprint 1 (02-01 → 02-12): Identity, catalogue, geography
- OTP login with rate limits, JWT and refresh rotation, device registry, RBAC base.
- Consent records per purpose (06 §8).
- Catalogue, categories, city price books; admin CRUD for these.
- Cities and service zones (PostGIS), zone drawing in admin, serviceability API.
- Customer app: login, address with map pin and serviceability, catalogue browse.

### Sprint 2 (02-15 → 02-26): Scheduling and professional onboarding
- Weekly schedule, leave, `professional_block` with the exclusion constraint, and availability computation.
- Slot search API with travel estimates ([03 §3.3](03-booking-and-scheduling.md)), including the `slot_search_no_availability` event.
- Professional onboarding flow: profile, skills, home base; KYC vendor integration (DigiLocker, PAN, penny drop).
- Admin verification queue.
- Pro app: onboarding screens, schedule management.
- Staging environment live.

### Sprint 3 (03-01 → 03-12): Booking and payments core → **M2**
- Booking aggregate, state machine, booking events, holds with timers, sweeper.
- Razorpay orders, Checkout in the customer app, webhook ingestion (signature, dedup, async processing), payment poller.
- Ledger schema and postings for capture and completion.
- Allocation mode B (scoring, offers, timeouts) and mode A.
- Pro app: job offers (FCM high-priority), accept or decline.
- **Concurrency test** for holds (50 parallel → exactly 1 success).

### Sprint 4 (03-15 → 03-26): Job execution and trust
- En route, arrival, OTP start, completion; live location through Socket.IO; customer tracking screen.
- Call masking sessions; SOS flow with incident creation and ops paging; incident queue in admin.
- Safety exit in both apps (shared screen with SOS and 112); `SAFETY_EXIT` transition; safety case with the 90 s escalation and reporter retries; neutral notice to the other party; mutual block.
- BGV vendor integration, agreement e-sign, Route linked account creation.
- Notifications: template registry, channel routing; SMS (DLT), WhatsApp, push, email.

### Sprint 5 (03-29 → 04-09): Money completeness and admin → **M3**
- Route transfers with holds, release after the dispute window, reversals.
- Cancellation, reschedule and refund flows with policy snapshot and fee preview, and a fixed list of cancellation reasons; refund approval (four-eyes).
- Support desk ticket categories configured.
- Restricted safety case screen in admin (call script, append-only entries, manager money decision with approver) and the decision-driven refund and transfer job (04 §5.1).
- Daily reconciliation job and exceptions queue.
- Coupons (platform-funded), reviews (double-blind), reliability score.
- Admin: booking console, manual reassign, refunds, reports on the read replica, audit log viewer.
- Earnings and statements in the pro app.
- Production environment provisioned (dark), with alarms and runbooks.

### Sprint 6 (04-12 → 04-23): Hardening → **M4**
- External pentest and fixes; load test at 3× launch peak.
- Database restore test; vendor outage drills; SOS drill with the ops team.
- UAT with the client; bug fixing only (feature freeze).
- App store submissions: listings, privacy labels, reviewer notes for background location.
- Tax engine configuration after CA sign-off; legal texts in the apps.

## 8. Effort estimate and capacity check

Estimates are in **person-weeks**, with an expected accuracy of ±30% at this stage.

| Epic | Backend | Mobile | Admin FE | Docs |
|---|---|---|---|---|
| E1 Platform foundations (repo, logging, outbox, queues, auth framework) | 3.0 | 1.5 | 1.0 | 01, 07 |
| E2 Identity and OTP | 1.5 | 1.0 | 0.5 | 05 §6 |
| E3 Catalogue, pricing, geography | 2.5 | 2.0 | 1.5 | 03 §3, 06 |
| E4 Scheduling and availability | 2.5 | 1.5 | 0.5 | 03 §2–4 |
| E5 Booking state machine and timers | 3.0 | 2.0 | 0.5 | 03 §5–6 |
| E6 Allocation and offers | 2.0 | 1.5 | 0.5 | 03 §7 |
| E7 Payments, Route, webhooks | 3.0 | 1.0 | 0.5 | 04 §2–6 |
| E8 Ledger, refunds, reconciliation, payouts | 3.0 | 1.0 | 1.5 | 04 §4–8 |
| E9 Professional onboarding, KYC, BGV | 2.0 | 2.0 | 1.0 | 05 §3 |
| E10 Trust: job OTP, masking, SOS, safety exit, safety cases and money decision | 2.5 | 2.5 | 1.5 | 05 §4, §7; 04 §5.1 |
| E11 Notifications | 1.5 | 0.5 | 0.5 | 07 §5 |
| E12 Reviews and reliability | 0.5 | 1.0 | 0.5 | 05 §5 |
| E13 Admin RBAC, audit, booking console, reports | 2.0 | — | 2.5 | 01 §4.3 |
| E14 Live tracking (real-time) | 1.0 | 1.5 | 0.5 | 07 §4 |
| E15 Hardening, store release, launch | 2.0 | 1.5 | 0.5 | 09 §4 |
| E16 Roadmap data hooks (no-availability events, cancellation reasons, consent purposes, ticket categories) | 0.5 | 0.5 | — | 06 §8, 11 §6 |
| **Total** | **32.5** | **24.0** | **13.5** | |

QA and DevOps effort are planned separately: QA works one sprint behind on regression and end-to-end tests, and DevOps work is mostly in Sprint 0, Sprint 5 and Sprint 6.

**Capacity over 15 weeks at an 80% focus factor:**

| Role | Capacity (pw) | Estimate (pw) | Gap |
|---|---|---|---|
| Backend (2) | 24 | 32.5 | **−8.5: over-committed** |
| Mobile (2) | 24 (≈19 after Sprint 0 setup and design waits) | 24.0 | **−5: tight** |
| Admin FE (1) | 12 | 13.5 | −1.5 |

**Options (DECISION NEEDED):**
1. **Add a third backend engineer from Sprint 1** (recommended). Backend capacity rises to about 33 pw and the April date holds, although mobile stays tight.
2. **Move the launch about 4 weeks** to late May 2027 with the current team.
3. **Cut scope:**
   - Launch with only mode B allocation (saves about 1 pw).
   - Do reconciliation manually in the first month (saves about 1.5 pw).
   - Defer live tracking and show ETA via a status only (saves about 2.5 pw across roles).
   - Defer coupons (saves about 1 pw).

## 9. Critical path and dependencies

```mermaid
flowchart LR
  DLT[DLT registration<br/>2–4 wks] --> OTP[OTP live in staging]
  RZP[Route activation] --> PAY[Payments + Route transfers]
  KYCV[KYC/BGV vendor contract] --> ONB[Pro onboarding]
  ONB --> RECRUIT[50 pros active]
  SCHED[Scheduling + blocks] --> BOOK[Booking state machine]
  BOOK --> PAY
  BOOK --> TRUST[Job OTP, SOS]
  PAY --> LEDGER[Ledger + refunds + recon]
  LEDGER --> UAT[UAT + pentest]
  TRUST --> UAT
  RECRUIT --> LAUNCH[Soft launch]
  UAT --> LAUNCH
  CA[CA + counsel sign-off] --> LAUNCH
```

The **outside dependencies** are the longest poles. Their target dates:

| Dependency | Owner | Needed by |
|---|---|---|
| Design sign-off and D1–D19 decisions | Client | 2027-01-08 |
| Vendor contracts (SMS, WhatsApp BSP, KYC, BGV, masking) | PM, client | 2027-01-22 |
| DLT entity, header and templates approved | PM | 2027-02-12 |
| Razorpay Route enabled (test, then live) | Client | Test by 03-01, live by 04-09 |
| CA opinion on invoice model, TCS and TDS | Client | 2027-03-12 |
| Legal texts (terms, privacy, professional agreement) | Client, counsel | 2027-04-02 |
| 50 professionals verified and trained | Ops lead | 2027-04-23 |

## 10. Definition of Ready and Definition of Done

**Ready (before a story enters a sprint)**
- Acceptance criteria written, including error and edge cases.
- Designs attached for UI stories, covering every state (loading, empty, error).
- API contract agreed for stories that span backend and apps.
- Dependencies identified; estimate given.

**Done**
- Code reviewed and merged to `dev`; CI green.
- Unit tests for domain logic; integration tests for database, queue and vendor-adapter paths.
- OpenAPI spec updated and the API client regenerated.
- Logs, metrics and alarms added where the story touches money, booking state or safety.
- Feature flag added if the feature isn't complete.
- Deployed to dev and checked by QA; acceptance criteria demonstrated.
- Docs updated if the design changed.

## 11. Quality and testing plan

| Level | Tools | Scope |
|---|---|---|
| Unit | Vitest or Jest | Domain logic: state machine, pricing, policy, allocation scoring, ledger postings |
| Property-based | fast-check | State machine sequences; ledger entries always balance |
| Integration | Testcontainers (Postgres + PostGIS, Redis) | Repositories, exclusion constraint, outbox, queues, webhook handling |
| Contract | Recorded vendor fixtures plus sandbox runs | Razorpay, SMS, WhatsApp, KYC, masking adapters |
| API end-to-end | Playwright API tests or Supertest against staging | Booking, payment, cancellation and refund journeys |
| Mobile end-to-end | Maestro | Login, book, pay (test), track; professional accept, start, complete |
| Admin end-to-end | Playwright | Verification queue, refund approval, reassign |
| Load | k6 | Slot search, hold creation, webhook burst; 3× launch peak |
| Security | Semgrep, OSV, Trivy in CI; external pentest in Sprint 6 | — |

**Coverage targets:** 90% branch coverage on `booking`, `payment`, `ledger` and `pricing`; no number targets elsewhere, where the coverage should be judged in review.

## 12. Working rhythm and reporting

| Ceremony | When | Who |
|---|---|---|
| Daily stand-up (15 min) | Every working day | Team |
| Sprint planning | First Monday of a sprint | Team, PM |
| Backlog refinement | Mid-sprint Wednesday | PM, tech lead, one engineer per area |
| Sprint review and demo | Last Friday of a sprint, on staging | Team, client |
| Retrospective | Last Friday of a sprint | Team |
| Architecture review | Weekly, 30 min | Tech lead, seniors |
| Client status report | Weekly, written | PM → client sponsor |

The weekly status report covers: milestone status (on track, at risk, late), progress against the sprint goal, burn-up on MVP scope, the state of each outside dependency, the top risks and the decisions needed.

**Tooling (DECISION NEEDED):** Jira or Linear for the backlog, GitHub for code and CI, Slack for team communication, Figma for design.

## 13. Risk register

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| K1 | Backend capacity shortfall (§8) | High | High | Option 1, 2 or 3 in §8, decided before Sprint 1 | Client, PM |
| K2 | DLT or WhatsApp approvals delayed | Medium | High | Start in Sprint 0; email OTP for internal testing; a second DLT vendor | PM |
| K3 | Route activation or live-mode approval slow | Medium | High | Apply in Sprint 0; build against test mode; escalate through the Razorpay account manager | Client |
| K4 | Not enough verified professionals at launch | Medium | High | Recruitment starts in Sprint 2; launch zones sized to supply | Ops lead |
| K5 | Tax opinion changes the invoice model late | Medium | Medium | Tax engine is configuration; get the opinion by 03-12 | Client |
| K6 | App store rejection (background location, payments) | Medium | Medium | Submit a test build early in Sprint 5; clear justification strings | Mobile lead |
| K7 | Travel-time estimates wrong, causing late arrivals | Medium | Medium | Conservative buffers at launch; recalibrate weekly from real trips | Tech lead |
| K8 | SOS and safety rota not staffed, or the 2-minute call-back missed | Low | Critical | Launch blocker in the checklist; SOS and safety exit drills in Sprint 6; escalation at 90 s | Ops lead |
| K9 | Mid-project scope growth | High | Medium | Changes go through the PM against the deferred list in [09 §3](09-nfr-and-mvp-plan.md) | PM |
| K10 | Key-person dependency on the tech lead (money and booking code) | Medium | High | Pair programming on `ledger` and `booking`; docs kept current | Tech lead |

## 14. After the MVP

| Phase | Window (indicative) | Focus |
|---|---|---|
The post-launch plan is in [11 Product roadmap](11-product-roadmap.md). It replaces the earlier Phase 2 and Phase 3 outline.

| Release | Window (indicative) | Focus |
|---|---|---|
| Stabilise + R1 Launch+ | Weeks 1–8 after launch | Bug fixes, tuning buffers and scoring weights, ops tooling, cost review; beauty profile, rebooking reminders, hygiene kit check, booking over WhatsApp, one more language |
| R2 Growth | Months 3–6 | Memberships, packages and gift cards, grouping nearby jobs, off-peak pricing, group bookings, tools for professionals, experiments and warehouse, new cities |
| R3 Intelligence | Months 6–12, gated by data | Smart allocation, demand forecasting, AI support and ops assistants, fraud detection, photo analysis, AR try-on |
| R4 Salons | After or alongside R3 (D20) | Salon partners |

Each release starts with its own design update to the relevant documents (03–08, see [11 §8](11-product-roadmap.md)) and a refreshed version of this plan.
