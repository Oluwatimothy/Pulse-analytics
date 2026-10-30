\n> **Baseline authority:** This document began as a proposal. The owner-approved decisions in [the approved baseline](07-approved-product-and-technical-baseline.md) and accepted ADRs take precedence wherever this draft conflicts with them.\n# Pulse — Functional and Non-Functional Requirements

- **Status:** Proposed baseline; owner approval required
- **Version:** 0.1
- **Last updated:** 2026-10-30

This document converts the product goals into requirements that can be tested. Numeric service-level targets are deliberately not invented before the workload and deployment design are measured.

## 1. Functional requirements

| ID | Requirement | Priority | Verification |
|---|---|---:|---|
| FR-001 | A user can register and authenticate using the approved auth design. | Must | API and browser integration tests |
| FR-002 | An authenticated user can create and manage website properties they own. | Must | API tests |
| FR-003 | Each property receives a unique, opaque public site identifier. | Must | Unit/integration tests |
| FR-004 | A user can obtain installation instructions for a property. | Must | UI test |
| FR-005 | The tracker can submit versioned page-view events. | Must | Browser-to-API test |
| FR-006 | The collector validates site status, schema, origin policy, payload size, and rate limits. | Must | Positive and negative tests |
| FR-007 | The collector hands accepted events to a durable queue before returning success. | Must | Queue integration test |
| FR-008 | A worker processes events asynchronously. | Must | Worker integration test |
| FR-009 | Duplicate delivery does not double-count an event. | Must | Redelivery/idempotency test |
| FR-010 | Analytics queries are scoped to the authenticated tenant and property. | Must | Cross-tenant security tests |
| FR-011 | The dashboard presents approved metrics and their reporting period. | Must | UI and dataset comparison tests |
| FR-012 | The dashboard communicates collection state and data freshness. | Must | UI test |
| FR-013 | A property can be disabled so subsequent events are not accepted. | Must | Integration test |
| FR-014 | A user can request deletion under the approved retention/deletion policy. | Must | Data lifecycle test |
| FR-015 | Operational metrics expose ingestion, queue, worker, database, and API health. | Must | Monitoring verification |
| FR-016 | Live updates are delivered using an approved mechanism if included after MVP. | Later | End-to-end latency test |

## 2. Non-functional requirements

### Security and privacy
- NFR-SEC-001: Enforce tenant ownership in the service layer and, where appropriate, database constraints or row-level controls. Never rely only on frontend filtering.
- NFR-SEC-002: Treat the site identifier as public and non-secret. It must not grant dashboard or account access.
- NFR-SEC-003: Do not place credentials, signing keys, database passwords, or cloud secrets in source control.
- NFR-SEC-004: Validate all untrusted input, constrain payload size, and rate-limit collection endpoints.
- NFR-SEC-005: Use TLS for public traffic and encrypted service connections where supported.
- NFR-SEC-006: Avoid collecting raw IP addresses, full user-agent strings, or sensitive page/query data unless an approved requirement justifies it.
- NFR-SEC-007: Define retention, deletion, access, and backup-expiry behaviour before production launch.
- NFR-SEC-008: Protect authentication endpoints against brute force and credential abuse.
- NFR-SEC-009: Log security-relevant events without logging secrets or unnecessary personal data.
- NFR-SEC-010: Apply least-privilege identities to application components and deployment automation.

### Reliability and correctness
- NFR-REL-001: Successful event acceptance means the event has been durably handed to the configured queue; it does not mean analytics have already been updated.
- NFR-REL-002: Processing must tolerate at-least-once queue delivery and retry safely.
- NFR-REL-003: Poison messages must not block healthy messages indefinitely; define bounded retries and a dead-letter path.
- NFR-REL-004: Database migrations must be versioned and repeatable.
- NFR-REL-005: Backup and restore procedures must be tested before production reliance.
- NFR-REL-006: Partial dependencies or outages must produce observable, bounded failure rather than silent data corruption.

### Performance and scalability
- NFR-PERF-001: Tracker execution must be asynchronous and must not synchronously block page rendering on the analytics service.
- NFR-PERF-002: Ingestion request handling must perform bounded validation and queue handoff; aggregation must occur outside the request path.
- NFR-PERF-003: The system must measure request latency (p50/p95/p99), accepted events per second, processed events per second, queue age/backlog, errors, and resource use.
- NFR-PERF-004: Dashboard queries must be bounded by tenant, property, and reporting interval and supported by appropriate indexes/aggregates.
- NFR-PERF-005: Load tests must disclose workload shape, event size, batching, concurrency/arrival rate, test duration, and load-generator limits.
- NFR-PERF-006: Scale-out must not compromise event idempotency, tenant isolation, or metric correctness.
- NFR-PERF-007: Performance targets are to be set after a baseline workload and deployment budget are agreed; no throughput or concurrency guarantee is implied by this document.

### Operability
- NFR-OPS-001: Services must expose health/readiness information suitable for deployment orchestration.
- NFR-OPS-002: Structured logs must include correlation identifiers while avoiding sensitive payloads.
- NFR-OPS-003: Metrics must distinguish accepted, rejected, retried, dead-lettered, and processed events.
- NFR-OPS-004: Alerts must be based on actionable symptoms such as sustained queue age, elevated errors, worker failure, or database saturation.
- NFR-OPS-005: Deployments and rollbacks must be documented and repeatable.
- NFR-OPS-006: Cloud resources must be tagged, budget-monitored, and removed when temporary experiments end.

### Maintainability and portability
- NFR-MNT-001: Keep domain logic independent from AWS-specific SDK details where practical.
- NFR-MNT-002: External dependencies such as queue, database, and cache must be configured outside application code.
- NFR-MNT-003: Maintain clear module boundaries and automated tests.
- NFR-MNT-004: Document architectural decisions and update documentation when implementation changes an approved decision.

## 3. Operational measurements

At minimum, performance and production-readiness reviews must examine:

- HTTP request rate, response latency percentiles, and status/error rates.
- Events accepted, rejected, processed, retried, and dead-lettered.
- Queue depth and oldest-message age.
- End-to-end event delay.
- Duplicate detection and event loss against a known test workload.
- JVM heap, garbage collection, CPU, and memory.
- Database query latency, connections, locks, and storage.
- Cache latency/hit ratio only if a cache is introduced.
- Dashboard query latency and response size.
- Recovery time and backlog drain behaviour after a worker outage.

## 4. Acceptance policy

A requirement is not considered complete because a code path exists. It needs a repeatable verification method and evidence (automated test, test report, operational observation, or documented manual test).