# Pulse — Approved Product and Technical Baseline

- **Status:** Owner-approved working baseline
- **Version:** 1.0
- **Date:** 2026-10-30
- **Authority:** This document records the initial decisions approved by the product owner. It supersedes conflicting open-question language in earlier drafts. Changes require discussion and an ADR update.

## 1. Product definition

Pulse is a first-party website analytics SaaS. A customer registers a website they own or are authorised to administer, installs the Pulse JavaScript tracker, and views analytics generated from events sent by that integration.

Pulse does not track arbitrary third-party websites or access their private analytics. Uptime monitoring is outside the MVP.

## 2. MVP scope

The first release will support:
- Account registration, login, logout, and account recovery.
- A personal workspace created automatically for each new account.
- Website property registration and management.
- A copyable JavaScript tracker snippet.
- Page-view event collection only.
- Asynchronous event processing.
- Dashboard metrics: page views, unique visitors, top pages, referrer origins, and coarse device/browser categories.
- Collection status and data freshness.
- A maximum 13-month reporting window for retained aggregate data, with exact distinct-visitor reporting supported by retained pseudonymous visitor-day records as defined in the retention design.

Deferred from MVP:
- Team invitations and multi-user workspace management UI.
- Custom events and conversion goals.
- Sessions, bounce rate, and session duration until sessionisation is designed and verified.
- Geography, raw IP storage, session replay, heatmaps, form/keystroke capture, and cross-site identity.
- Mobile SDKs, billing, uptime monitoring, and multi-region deployment.
- Redis, Kafka, ClickHouse, Kubernetes, and microservices unless evidence later justifies them.

## 3. Tenant and account model

- An **Account** represents a human login identity.
- A **Workspace** is the tenant and owns website properties and analytics.
- Registration automatically creates one personal workspace and an OWNER membership for the registering account.
- The schema includes workspace memberships so team access can be added without changing every tenant-owned table.
- The MVP exposes only the personal workspace and does not implement invitations or team administration.
- All website, event, and analytics records are scoped to a workspace through their website property. Tenant ownership is always resolved server-side.

## 4. Authentication

- Use Spring Security with email and password authentication.
- Hash passwords with Argon2id using a maintained implementation and parameters appropriate to the deployed environment.
- Use opaque server-side sessions, not browser-stored JWTs.
- Store sessions through JDBC/PostgreSQL for the first release; Redis is not required.
- Deliver the session identifier in a Secure, HttpOnly, SameSite cookie in production.
- Enable CSRF protection for cookie-authenticated state-changing requests.
- Use Mailpit locally for verification/reset email development. A production email provider is a deployment decision and must be selected before public launch.
- Require email verification and provide a secure password-reset flow before public beta.
- Apply session expiry, rotation after authentication, logout invalidation, and brute-force protections.

## 5. Tracker and event contract

- MVP event type: `page_view` only.
- Tracker creates a cryptographically random UUID visitor identifier and stores it in first-party localStorage, scoped by Pulse site identifier.
- This identifier is pseudonymous, resettable, browser-specific, and must never be described as a real-world person identifier.
- Each event receives a stable random event ID. Retries reuse the same event ID.
- Tracker sends bounded batches of at most 20 events and at most 64 KiB per request.
- Use asynchronous browser delivery. Normal delivery uses fetch; page-exit delivery may use `navigator.sendBeacon` with a text/plain JSON body to avoid unnecessary custom-header preflights.
- The tracker must not block page rendering and must use bounded retry behaviour.
- Strip URL query strings and fragments by default. Send the page origin/path only after applying the agreed URL sanitisation rules.
- Send referrer origin only, not the full referring URL.
- Derive coarse browser/device categories transiently; do not persist raw user-agent strings.
- Do not persist raw IP addresses. IP may be processed transiently by edge protections for abuse prevention; access logs must be configured to avoid unnecessary retention.
- No fingerprinting, form contents, keystrokes, credentials, arbitrary DOM data, or cross-site identifiers.
- Origin allowlists are a misuse-reduction control, not authentication; Origin and Referer headers can be forged by non-browser clients.

## 6. Analytics and metric definitions

MVP metrics:
- **Page views:** count of accepted, non-duplicate page_view events.
- **Unique visitors:** distinct site-scoped pseudonymous visitor identifiers in the selected reporting interval. A visitor can be reset or unavailable due to browser storage restrictions; this is not a count of verified humans.
- **Top pages:** counts grouped by sanitised origin/path.
- **Referrers:** counts grouped by referrer origin or a direct/unknown category.
- **Device/browser:** coarse categories derived from the request's user-agent and discarded after classification.

Deferred metrics:
- Sessions, bounce rate, and session duration are not displayed in MVP. They require an explicit sessionisation algorithm, late/out-of-order event policy, and test dataset before implementation.
- Geography is excluded from MVP.

## 7. Persistence and retention

PostgreSQL is the initial system of record.

- Persist normalised raw page-view events for 30 days for idempotency, troubleshooting, and recomputation.
- Persist daily page-view aggregates for 13 months.
- Persist a daily distinct-visitor membership table keyed by website, UTC date, and pseudonymous visitor identifier for 13 months. This allows exact distinct visitor counts across retained reporting intervals without retaining full raw events for 13 months.
- Do not sum daily unique counts to calculate a multi-day unique count; query distinct visitor identifiers across the selected interval.
- Apply deletion to raw events, visitor membership, aggregates, and derived records. Backup expiry must be documented and must not be represented as instantaneous physical erasure.
- These defaults are product retention choices, not a statement of legal compliance. Review applicable privacy requirements and customer expectations before public launch.

## 8. Event processing and queue

- Collection API validates and hands accepted event batches to a queue.
- A successful HTTP response means the batch was accepted by the queue, not that analytics have been updated.
- AWS production queue candidate is Amazon SQS Standard.
- Local development uses ElasticMQ's SQS-compatible API through Docker Compose. Automated integration tests must cover the adapter; a real AWS test environment must validate production SQS behaviour before launch.
- Queue delivery is treated as at-least-once. Worker processing must be idempotent.
- Event uniqueness is enforced in PostgreSQL. Insert/deduplication and aggregate updates must be in one database transaction so redelivery cannot increment metrics twice.
- Configure bounded retries and a dead-letter queue. Monitor queue age, backlog, retries, and dead-letter count.

## 9. Technology and deployment baseline

- Backend: Java + Spring Boot, modular monolith.
- Frontend: React + TypeScript.
- Durable database: PostgreSQL.
- Queue: ElasticMQ locally; Amazon SQS Standard in AWS.
- Local dependencies: Docker Compose with PostgreSQL 18.6, ElasticMQ, and Mailpit.\n- Database migrations: Flyway versioned SQL migrations.\n- Approved toolchain, repository layout, testing, and CI standards: [Engineering Foundation](09-engineering-foundation.md), recorded in [ADR-0011](decisions/ADR-0011-toolchain-and-repository-layout.md).
- AWS target: ECS on Fargate, ECR, SQS, RDS for PostgreSQL, CloudWatch, Application Load Balancer, and static frontend hosting with S3 + CloudFront, subject to cost review.
- Infrastructure as code: Terraform.
- CI: GitHub Actions.
- Redis is not in the MVP architecture. If later introduced, it is optional cache/ephemeral state and never the system of record.
- EKS, Kafka, ClickHouse, and service decomposition require a measured justification.

## 10. Decisions intentionally not fixed yet

These do not block local implementation:
- AWS region: choose after checking required service availability, estimating cost, and measuring latency from the target user locations.
- Production email provider.
- Production domain and brand identity.
- Numeric throughput/SLO targets: establish a reproducible baseline first, then set targets from observed results and business needs.
- Exact AWS network topology and whether NAT gateways can be avoided using suitable VPC endpoints: decide during costed deployment design.

## 11. Implementation gate

No application code is authorised by this document alone. The product/API/event contracts, physical PostgreSQL model, and engineering foundation are now documented. The next step is to prepare an empty build skeleton and local development configuration, validate the toolchain on the owner's Apple Silicon Mac, and establish initial CI checks. This remains a separate authorisation gate: do not implement product features until the owner explicitly approves the first bounded vertical slice.

Every implementation task must include acceptance criteria, tests, and a reviewable diff. No assistant contributor/co-author attribution is to be added to this repository.
