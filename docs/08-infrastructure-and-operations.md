# Infrastructure, security and operations

**Version:** 1.3 draft · **Date:** 2027-01-02 (consent purposes; roadmap infrastructure)

## 1. Principles
- Managed services only. No self-run databases, brokers or Kubernetes.
- Everything is in Terraform. Console changes in production are an incident.
- Production is isolated by **AWS account**, not only by tags.
- Correctness and safety alarms come before cost optimisation, but every component has a cost owner.

## 2. AWS layout (per environment)

**Region:** `ap-south-1` (Mumbai), with three availability zones in production.

```mermaid
flowchart TB
  subgraph Edge
    CF[CloudFront<br/>catalogue media, admin static]
    WAF[AWS WAF<br/>managed rules + rate rules]
  end
  subgraph VPC[VPC 10.x.0.0/16]
    subgraph Public[Public subnets x3]
      ALB[Application Load Balancer]
      NAT[NAT Gateway<br/>1 in dev/staging, 1 per AZ prod]
    end
    subgraph Private[Private app subnets x3]
      API[ECS: api]
      WK[ECS: worker]
      ADM[ECS: admin-web]
    end
    subgraph Data[Private data subnets x3]
      RDS[(RDS Postgres<br/>Multi-AZ + read replica)]
      RED[(ElastiCache Redis<br/>Multi-AZ)]
    end
    VPCE[VPC endpoints:<br/>S3 gateway, ECR, Logs,<br/>Secrets Manager, STS]
  end
  WAF --> ALB
  WAF --> CF
  ALB --> API
  ALB --> ADM
  API --> RDS
  API --> RED
  WK --> RDS
  WK --> RED
  API -. vendors .-> NAT
  WK -. vendors .-> NAT
```

| Component | Production sizing (starting point) | Staging and dev |
|---|---|---|
| ECS `api` | 2–6 tasks × 1 vCPU / 2 GB, target tracking on CPU 60% and ALB request count | 1 task × 0.5 vCPU |
| ECS `worker` | 2–4 tasks × 1 vCPU / 2 GB, step scaling on queue depth | 1 task |
| ECS `admin-web` | 2 tasks × 0.5 vCPU / 1 GB | 1 task |
| RDS Postgres 16 | `db.m7g.large` Multi-AZ, gp3 100 GB with autoscaling storage, plus 1 read replica `db.t4g.large` | `db.t4g.medium` single-AZ |
| ElastiCache Redis | `cache.t4g.medium` primary + replica, Multi-AZ | `cache.t4g.micro` |
| S3 buckets | `media-public` (behind CloudFront, OAC), `kyc-private` (SSE-KMS with its own CMK, no CloudFront, Object Lock optional), `exports-private`, `logs` | Same, with separate keys |

- **Admin access:** `admin-web` sits behind the ALB with an authentication layer (OIDC through Google Workspace or Microsoft Entra, with MFA) **plus** a WAF IP allow-list for office or VPN ranges. **DECISION NEEDED:** the identity provider.
- **Database access for engineers:** no public endpoint. Use SSM Session Manager port-forwarding through a bastion task, with IAM database authentication and a read-only role by default. Production write access needs break-glass approval and is audited.
- **NAT cost:** VPC endpoints for S3, ECR, Logs and Secrets Manager carry most AWS traffic. Only vendor API calls go through NAT.

## 3. Accounts and environments

| Account | Purpose |
|---|---|
| `management` | AWS Organizations, SSO (IAM Identity Center), billing, SCPs |
| `shared` | ECR (images pushed once, promoted by digest), Terraform state bucket and lock table |
| `dev` | Engineering, preview environments, cheapest sizing |
| `staging` | Production-like topology at a smaller size. Razorpay **test mode**, vendor sandboxes. |
| `prod` | Production only. Razorpay live keys. |
| `security` | CloudTrail organisation trail, GuardDuty and Security Hub delegated admin, log archive |

- **SCPs:** deny actions outside `ap-south-1` (except global services), deny disabling CloudTrail and GuardDuty, deny root user actions.
- **Data:** production data is **never** copied to lower environments. Staging uses synthetic seed data.

## 4. Backup, restore and DR

| Item | Setting |
|---|---|
| RDS automated backups | 14-day PITR in production |
| RDS snapshots | Daily via AWS Backup, kept 35 days. Monthly kept 12 months. Copied to a second region (`ap-south-2` Hyderabad) for DR. |
| Restore test | **Monthly**, automated: restore the latest snapshot to a scratch instance, run integrity checks (row counts, ledger balance sum = 0), record the time taken. |
| S3 | Versioning on all buckets. Cross-region replication for `kyc-private` (CONFIRM WITH COUNSEL on data location) |
| Redis | Not a system of record. It can be rebuilt (03 §6 sweeper, outbox). |
| Targets | **RPO 5 min, RTO 4 h** for loss of a region; **RPO ≈ 0, RTO < 5 min** for loss of an availability zone (Multi-AZ failover) |
| DR runbook | Terraform can stand up the stack in `ap-south-2` from snapshot copies. Practised once a year. |

## 5. Security controls

| Area | Control |
|---|---|
| Identity (humans) | IAM Identity Center SSO, MFA required, least-privilege permission sets, no IAM users |
| Identity (CI) | GitHub Actions OIDC → environment-specific deploy roles, scoped to the repo and environment |
| Secrets | Secrets Manager with rotation for RDS credentials. Secrets are injected into ECS task definitions by ARN. No secrets in images or env files in git. |
| Network | Security groups: ALB → api/admin only. api/worker → RDS and Redis only. No 0.0.0.0/0 inbound except ALB 443. |
| Edge | WAF: AWS managed Core, Known Bad Inputs, SQLi and IP reputation rules. Rate rules: 2,000 requests per 5 min per IP general, stricter on `/v1/auth/*`. |
| Encryption | KMS CMKs per data class. TLS to RDS and Redis enforced. Field-level encryption (application-level envelope encryption with a KMS data key) for PAN, bank account and address line 1. |
| Application | Ownership-scoped queries on every resource (IDOR), allow-listed DTO fields (mass assignment), Helmet headers, CORS allow-list, request size limits |
| Detection | GuardDuty, Security Hub (AWS Foundational Best Practices), CloudTrail, Config rules, alarms on root login and IAM changes |
| Supply chain | Lockfile-enforced installs, Dependabot/Renovate, `npm audit` / OSV scan, Trivy image scan, private npm scope for internal packages |
| Testing | SAST (Semgrep) in CI. **External pentest before launch**, then yearly and after major changes. |
| Mobile | Certificate pinning (optional, phase 2), no secrets in the app bundle, Play Integrity and App Attest on OTP and booking endpoints (phase 2) |

## 6. Observability

| Signal | Tooling | Details |
|---|---|---|
| Logs | Structured JSON (pino) → CloudWatch Logs | Fields: `traceId`, `userId` (pseudonymous), `bookingId`, `route`, `latencyMs`. **PII redaction** at the logger: phone numbers, addresses, OTPs, tokens. Retention: 30 days hot, 1 year archived to S3. |
| Traces | OpenTelemetry SDK → AWS X-Ray or a vendor (Grafana Cloud, Honeycomb) | Spans across HTTP, database, Redis, queue and vendor calls |
| Metrics | CloudWatch (infrastructure) + OTel metrics (application) | RED metrics per route; queue depth and age; business metrics |
| Errors | Sentry | Backend, both apps (with release health), admin |
| Uptime | Synthetic checks every minute on the health endpoint, login OTP (test number) and slot search | From outside AWS |

### SLOs (initial)

| SLO | Target | Measured as |
|---|---|---|
| API availability | 99.9% monthly | Non-5xx responses / total, excluding 429 |
| Slot search latency | p95 < 800 ms | Server-side |
| Booking creation success | 99.5% of attempts with valid input | Excludes `SLOT_TAKEN` |
| Payment confirmation | 99% of captures confirmed < 60 s after capture | Webhook or poll |
| Offer delivery | 99% of offers delivered to the device < 10 s | FCM receipt |
| SOS acknowledgement | 100% < 2 min | Incident timestamps |
| Safety exit call-back | 100% of calls to the reporter started < 2 min after the press | `safety_case.first_call_started_at − opened_at` |
| Safety money decision | 100% within 2 working days (proposed, D17) | Case opened → `money_decision` entry |

### Alarms (page on-call)
- 5xx rate > 2% for 5 min; p95 latency > 2 s for 10 min.
- A queue's oldest job is older than 5 min (`payments`, `booking-timers`, `trust`) or 15 min (others). Any dead-letter in `payments` or `trust`.
- PENDING_PAYMENT bookings with a capture older than 5 min.
- `SUSPENSE` ledger balance not zero after reconciliation.
- RDS CPU > 80% for 15 min, free storage < 15%, replica lag > 60 s.
- SMS spend anomaly (05 §6).
- Unacknowledged SOS, or a safety exit with no call started, after 90 s → escalate to the next person on the rota.
- A safety case with no money decision after 2 working days → ops lead and finance owner.

On-call: PagerDuty or Opsgenie, with runbooks linked from each alarm. **DECISION NEEDED:** the on-call rota (engineering) and the ops rota (safety, 05 §4.4).

## 7. Data protection (DPDP Act 2023 and Rules)

> CONFIRM WITH COUNSEL: the DPDP Rules were notified in November 2025 with phased commencement. Confirm which obligations apply from which date and whether the platform could be a Significant Data Fiduciary.

| Obligation | Implementation |
|---|---|
| Notice and consent | Clear notice at sign-up, in the app's language. Separate consent per purpose (`MARKETING`, `PERSONALISATION`, `ALLERGY_DATA`, `PHOTOS`; see 06 §8) in an append-only consent record table (purpose, version, timestamp, channel). Marketing consent is separate and can be withdrawn. |
| Purpose limitation and minimisation | Collect only what each feature needs. No contacts or SMS permissions. Location only during jobs (professional) and address entry (customer). |
| Retention | A retention schedule per data class (below), enforced by scheduled deletion jobs |
| Data principal rights | In-app access, correction and erasure requests, routed to a DPO ticket queue. Erasure anonymises the profile and keeps financial records required by law (04 §12). |
| Security safeguards | §5 controls |
| Breach notification | An incident runbook covering notice to the Data Protection Board and affected users within the prescribed time |
| Processors | DPAs with every vendor in 07 §2. Record of processing. |
| Children | No accounts for under-18s. Age confirmation at sign-up. |
| Grievance officer | Named in the app and privacy policy |

| Data class | Retention |
|---|---|
| Account profile | While active + 3 years after closure, then anonymised |
| Bookings | 8 years (financial linkage); PII fields minimised after 3 years |
| Ledger, invoices | 8 years (CONFIRM WITH CA) |
| KYC artefacts | Engagement + period required by law (CONFIRM WITH COUNSEL) |
| Location trails | 30 days (longer only if tied to an incident) |
| Call recordings (if enabled) | 30 days |
| Safety case records (and any safety call recordings) | 8 years after the case closes; append-only (proposed, D18/D19; CONFIRM WITH COUNSEL) |
| Logs | 30 days hot, 1 year archive, PII-redacted |
| Notification logs | 90 days |

## 8. CI/CD

```mermaid
flowchart LR
  PR[Pull request] --> CI[Lint · typecheck · unit<br/>integration tests on Postgres+Redis containers<br/>Semgrep · OSV · build image · Trivy]
  CI --> M[Merge to main]
  M --> IMG[Push image to ECR shared<br/>tag = git SHA]
  IMG --> MIG1[Run migrations: staging]
  MIG1 --> DS[Deploy staging<br/>ECS rolling + circuit breaker]
  DS --> E2E[Smoke + API e2e on staging]
  E2E --> TAG[Release tag]
  TAG --> APPROVE{Manual approval}
  APPROVE --> MIG2[Run migrations: prod]
  MIG2 --> DP[Deploy prod]
  DP --> VERIFY[Synthetic checks + error-rate watch 15 min<br/>auto-rollback on alarm]
```

- **Migrations** run as a one-off ECS task with the new image before the service update. They must be backward-compatible with the running version (expand/contract, 06 §3).
- **Feature flags** (Unleash, Flagsmith or a simple DB-backed flag table at MVP) separate deploy from release and gate city launches.
- **Mobile:** EAS Build on tag, internal track then staged rollout (Play) and phased release (App Store). EAS Update channels per environment.
- **Terraform:** `plan` on PR (posted as a comment), `apply` on merge for dev and staging, manual approval for production.

## 9. Cost guardrails

- AWS Budgets per account with alerts at 50%, 80% and 100%. Cost allocation tags: `env`, `service`, `owner`.
- Dev and staging: scheduled scale-to-zero at night for ECS; a single NAT; single-AZ RDS.
- Review Savings Plans after 3 months of steady production usage.
- Watch the third-party lines too: SMS, WhatsApp, Maps and masking minutes can exceed the AWS bill at scale. Track them per booking as a unit cost.

## 10. Planned extensions (roadmap)

Not in the MVP. Detail: [11 Product roadmap](11-product-roadmap.md).

| Release | Extension | Infrastructure |
|---|---|---|
| R2 | Data warehouse (D21) | Redshift Serverless in ap-south-1, in the `prod` account or a separate `data` account. Nightly change-data-capture from the RDS **replica** (AWS DMS, or an export to S3 then a load). PII minimised or pseudonymised on the way in. Access through SSO roles only. |
| R2 | Experiments | Experiment assignment in the feature flag service or PostHog. Assignments logged for analysis in the warehouse. |
| R3 | ML models (allocation, forecasting, fraud) | Batch training from the warehouse. Models served inside the API, or as a separate ECS service if larger. Registry with versions, drift and performance monitoring, and shadow-mode logging before release. |
| R3 | LLM assistants | Vendor API through NAT with an egress allow-list. Prompts and responses logged with PII redacted (90 days). Cost budget alarms. Vendor DPA and data location reviewed (CONFIRM WITH COUNSEL). |
| R3 | Photo analysis | Photos in a separate private bucket with a short lifecycle (deleted after analysis unless the customer saves them), encrypted with a dedicated KMS key. |
