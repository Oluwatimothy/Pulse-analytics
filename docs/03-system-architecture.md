\n> **Baseline authority:** This document began as a proposal. The owner-approved decisions in [the approved baseline](07-approved-product-and-technical-baseline.md) and accepted ADRs take precedence wherever this draft conflicts with them.\n# Pulse — System Architecture

- **Status:** Proposed baseline; owner approval required
- **Version:** 0.1
- **Last updated:** 2026-10-30

## 1. Architecture goals

The architecture must accept browser analytics events reliably, process them without making collection requests wait for expensive aggregation, isolate customer data, and provide queryable metrics. It should be straightforward to run locally and should evolve through measured evidence.

The first deployment should be a modular monolith with independently scalable runtime processes where necessary—not a collection of microservices by default.

## 2. Logical architecture

```text
Customer website
  |
  |  tracker.js (deferred/asynchronous)
  v
Public event collection endpoint
  |
  |  validate schema, site state, origin policy,
  |  payload size, abuse/rate limits
  v
Event ingestion module
  |
  |  durable enqueue; acknowledge only after handoff
  v
Message queue
  |
  v
Event processing worker
  |
  |  idempotency + normalisation + aggregation
  v
PostgreSQL
  |  accounts, sites, configuration,
  |  deduplication state and durable analytics data
  |
  v
Analytics query module
  |
  v
Dashboard API  <---- authenticated React + TypeScript dashboard

Operational telemetry:
API + worker + queue + database -> logs, metrics, traces/alerts
```

This is a logical view. It does not imply that every box is a separate deployable.

## 3. Runtime/deployment shape

### Initial local development
- Spring Boot application with explicit modules/packages.
- React + TypeScript dashboard.
- PostgreSQL container.
- Queue adapter appropriate for local development, selected before implementation.
- Optional local queue emulator only after compatibility and licensing are checked.
- Redis is not required for the first vertical slice.
- Docker Compose may orchestrate local dependencies once the repository implementation phase begins.

### Initial AWS target (candidate, not provisioned)
- Public HTTPS entry through an Application Load Balancer.
- Spring Boot ingestion/API task(s) on Amazon ECS with AWS Fargate.
- Amazon SQS queue between ingestion and processing.
- Separate ECS worker service consuming the queue; API and worker can scale independently.
- Amazon RDS for PostgreSQL as the managed relational database candidate.
- Amazon ECR for container images.
- Amazon CloudWatch for logs, metrics, and alarms.
- React dashboard served as static assets through an appropriate static hosting/CDN arrangement.
- AWS Identity and Access Management roles scoped to each workload.
- Secrets stored in an appropriate managed secret/configuration service.
- Infrastructure defined through Terraform after the service boundaries and costs are understood.

This is a target architecture for evaluation, not an instruction to create every resource now. Network design, private subnets, outbound access, TLS, domain/DNS, backup settings, and cost estimates require a deployment design before provisioning.

## 4. Component responsibilities

### Tracker
- Small browser script loaded asynchronously/deferred.
- Generates event identifiers and sends the minimum approved event payload.
- Avoids blocking page navigation if the analytics endpoint is unavailable.
- Does not collect form contents, keystrokes, or other sensitive data.
- Must handle network failure without unbounded retries.

### Collection API
- Accepts only supported schema versions and event types.
- Validates site status and configured origin policy.
- Applies request size limits and abuse controls.
- Does not trust client-supplied tenant identifiers.
- Performs a durable queue handoff.
- Returns an acknowledgement that clearly means "accepted for processing", not "visible in reports".

### Queue
- Decouples request handling from processing.
- Absorbs short-lived bursts and allows worker scaling.
- Uses bounded retries and a dead-letter path.
- Delivery may be repeated; consumers must be idempotent.
- Queue selection, ordering, retention, visibility timeout, and batch size must be configured from workload measurements.

### Processing worker
- Validates/normalises queued messages again at the trust boundary.
- Deduplicates by stable event identifier within the approved retention window.
- Computes durable aggregates or persists normalised events according to the approved data model.
- Emits metrics for success, failure, retry, duplicate, and processing latency.

### PostgreSQL
- System of record for accounts, properties, configuration, and durable analytics data.
- Enforces relational integrity and supports tenant-scoped queries.
- Stores migrations under version control.
- Must have indexes based on actual query patterns.
- Retention and deletion rules apply to source data, aggregates, backups, and derived identifiers.

### Redis (optional)
Potential uses include short-lived counters, dashboard caching, ephemeral coordination, and rate-limit state. It is not the source of truth. Add it only when a measured requirement exists and its consistency, expiry, failure, and rebuild behaviour are documented. If later adopted, local Redis and a managed AWS-compatible endpoint should be selected through configuration, not business-logic changes.

### Dashboard
- Authenticated application for account and site management.
- Requests tenant-scoped analytics from the backend.
- Displays metric definitions, selected period, timezone behaviour, and data freshness.
- Live updates (if included) can initially use Server-Sent Events rather than introducing WebSocket infrastructure without a need.

## 5. Data and event flow

1. Browser loads the customer's installed tracker.
2. Tracker creates an event with a stable unique event ID and the approved schema version.
3. Tracker sends the event to the collection endpoint.
4. API resolves the site and its owning tenant server-side, validates the request, and applies abuse controls.
5. API sends the event to the queue.
6. Only after successful queue handoff does the API return an accepted response.
7. Worker receives the message and applies idempotent processing.
8. Durable event/aggregate state is written to PostgreSQL.
9. Dashboard API queries only data belonging to the authenticated tenant and selected property.
10. Dashboard indicates the latest completed processing time.

## 6. Critical correctness rules

- **At-least-once delivery:** a queue can redeliver a message. A worker must not count the same event twice.
- **Acknowledgement boundary:** an HTTP success response must not be sent before successful queue handoff.
- **Tenant identity:** derive tenant ownership from the registered site record, not from a client-supplied account ID.
- **Public site ID:** the site identifier is discoverable by design and must not grant privileged access.
- **Origin checks:** browser Origin/Referer signals can help prevent casual misuse but are not authentication; non-browser clients can forge headers. Combine with rate limits and abuse monitoring.
- **Time handling:** preserve event time and ingestion/processing time separately; define accepted clock-skew limits and timezone aggregation rules.
- **Privacy:** page URLs may contain personal data in query strings or paths. Define URL sanitisation and collection policy before production.
- **Backpressure:** if queue handoff fails, return a retryable failure; do not silently drop events or claim they were accepted.
- **Deletion:** disabling a site and deleting its data are separate operations with explicit lifecycle semantics.

## 7. Scaling approach

Scale in this order, measuring each stage:

1. Establish a correct single-instance baseline.
2. Optimise database schema, indexes, and aggregation queries.
3. Increase worker concurrency and queue batch processing while preserving idempotency.
4. Scale API and worker task counts independently.
5. Introduce caching only for measured hot reads or counters.
6. Consider a specialised analytical store only when PostgreSQL's measured workload and query patterns justify the operational cost.
7. Split modules into separate services only when independent scaling, fault isolation, deployment cadence, or team ownership justify it.

Do not adopt EKS, Kafka, ClickHouse, Redis, or multi-region deployment solely to make the diagram look larger.

## 8. Failure handling

| Failure | Expected behaviour |
|---|---|
| Tracker cannot reach API | Page remains usable; bounded retry/drop policy; no false success |
| Invalid event | Reject and count it; do not enqueue |
| Queue unavailable | Return retryable failure; alert on sustained issue |
| Worker crashes | Queue retains/re-delivers messages; idempotency prevents double counting |
| Poison message | Bounded retries then dead-letter; alert and inspect safely |
| PostgreSQL unavailable | Worker retries according to bounded policy; queue backlog becomes visible |
| Redis unavailable (if introduced) | Core correctness must remain intact; cache can be bypassed or feature degraded |
| Dashboard query slow | Bound query range, use indexes/aggregates, monitor latency; do not expose unbounded scans |

## 9. Security boundaries

- Public collection API is an untrusted-input boundary.
- Dashboard APIs require authenticated identity and tenant authorisation.
- Queue messages are internal but must still be validated.
- Worker and API use separate least-privilege AWS roles where practical.
- Secrets are injected at runtime and never committed.
- Administrative operations are audited.
- Data minimisation and retention apply end-to-end.

## 10. Architecture decisions still open

The following must be resolved before implementation details are locked: authentication/session model, tenant model, queue adapter for local development, exact event envelope, persistence strategy (raw event retention versus aggregates), deduplication window, sessionisation strategy, reporting timezone, privacy/consent model, retention period, and first performance SLOs.