\n> **Baseline authority:** This document began as a proposal. The owner-approved decisions in [the approved baseline](07-approved-product-and-technical-baseline.md) and accepted ADRs take precedence wherever this draft conflicts with them.\n# Pulse — Delivery Roadmap

- **Status:** Proposed sequence; owner approval required
- **Version:** 0.1
- **Last updated:** 2026-10-30

The roadmap is milestone-based, not a promise of calendar dates. Each milestone has an exit gate. Do not begin a later milestone while correctness or security gates from an earlier milestone are failing.

## Phase 0 — Product and architecture decisions

**Work**
- Confirm MVP scope and product terminology.
- Decide account/workspace boundary.
- Approve authentication and session model.
- Approve event envelope, visitor/session definitions, privacy policy, retention, and deletion semantics.
- Select local queue strategy and AWS queue candidate.
- Agree on initial deployment region and cloud budget guardrails.
- Turn API outline into OpenAPI and event schema.
- Review architecture and ADRs with the product owner.

**Exit gate**
- Owner-approved requirements, data model, API contract, architecture, and decisions.
- No unresolved decision that would materially change the first vertical slice.

## Phase 1 — Repository and engineering foundation

**Work**
- Establish backend/frontend project layout.
- Establish build tooling, formatting, static analysis, and test conventions.
- Add local development environment and dependency health checks.
- Add database migration framework.
- Add CI for build, tests, and dependency/security checks.
- Add configuration/secrets conventions.
- Document how to run and test the system locally.

**Exit gate**
- A clean clone can be built and tested using documented steps.
- No secrets are committed.
- CI is reproducible.

## Phase 2 — Identity and website management

**Work**
- Implement approved account/authentication flow.
- Implement website property CRUD and site identifier generation.
- Enforce ownership/tenant isolation.
- Add audit-relevant actions and tests.

**Exit gate**
- Cross-tenant access tests pass, including identifier substitution attempts.
- Auth/session security tests pass.

## Phase 3 — First collection vertical slice

**Work**
- Implement tracker with asynchronous page-view collection.
- Implement collection endpoint and strict schema validation.
- Implement queue handoff and retryable error semantics.
- Add local end-to-end collection test.

**Exit gate**
- A real test website can send a page view through the tracker to the queue.
- Queue outage does not produce false successful acknowledgements.
- Payload limits and abuse controls are tested.

## Phase 4 — Processing and durable analytics

**Work**
- Implement worker.
- Implement idempotency and duplicate handling.
- Implement durable persistence and approved aggregates.
- Implement metric calculations from approved definitions.
- Add reconciliation tests using known event datasets.

**Exit gate**
- Redelivery does not double-count.
- Known input dataset produces expected metrics.
- Processing delay, retries, and failures are observable.

## Phase 5 — Dashboard MVP

**Work**
- Implement authenticated dashboard.
- Add site setup/integration status.
- Add reporting period controls.
- Add summary metrics and top breakdowns.
- Communicate data freshness and partial data.

**Exit gate**
- Dashboard metrics match backend fixtures and API responses.
- Tenant isolation applies to all dashboard paths.
- Usability and responsive layout are reviewed.

## Phase 6 — Reliability and performance engineering

**Work**
- Establish reproducible k6 or equivalent workloads.
- Run smoke, load, stress, spike, and soak tests.
- Profile JVM and database.
- Measure queue backlog and recovery.
- Tune batching, concurrency, indexes, and resource limits based on evidence.
- Define initial SLOs from observed capability and business expectations.

**Exit gate**
- A repeatable performance report exists.
- No unexplained event loss or duplicate counting in the tested workload.
- Known failure scenarios and recovery behaviour are documented.
- Claims are limited to the tested configuration and conditions.

## Phase 7 — AWS deployment

**Work**
- Estimate costs and configure budgets/alerts before provisioning.
- Build and publish images to ECR.
- Deploy API and worker on ECS/Fargate if approved.
- Configure queue, database, networking, secrets, logs, metrics, TLS, and health checks.
- Host dashboard assets.
- Manage infrastructure through Terraform.
- Add CI/CD with least-privilege deployment identity.

**Exit gate**
- Deployment is repeatable from infrastructure code.
- Backup/restore and rollback procedures are tested.
- No public database/cache endpoints.
- Cloud costs are monitored and unused resources removed.

## Phase 8 — Production hardening and controlled expansion

**Work**
- Security review and dependency/container scanning.
- Retention/deletion verification.
- Alert tuning and incident runbooks.
- Capacity and cost review.
- Evaluate live dashboard updates, caching, team access, and additional integrations based on evidence.

**Exit gate**
- Operational owner can detect, diagnose, and recover from defined failure modes.
- Privacy, security, and support procedures are documented.

## Rules for all phases

- One agreed vertical slice at a time.
- Claude implements only the scoped task and acceptance criteria.
- Review the diff, tests, configuration, and failure behaviour—not just the summary.
- Do not merge incomplete work because a demo looks successful.
- Update docs and ADRs when approved design changes.
- No infrastructure is provisioned merely to match a diagram.
- Every cloud experiment has a budget, cleanup owner, and teardown plan.