\n> **Baseline authority:** This document began as a proposal. The owner-approved decisions in [the approved baseline](07-approved-product-and-technical-baseline.md) and accepted ADRs take precedence wherever this draft conflicts with them.\n# Pulse — API Contract Outline

- **Status:** Contract outline; not a final OpenAPI specification
- **Version:** 0.1
- **Last updated:** 2026-10-30

This document defines resource boundaries and expected behaviour. Exact paths, request/response schemas, authentication mechanism, error envelope, and versioning policy must be approved and then captured in an OpenAPI document before implementation.

## 1. API groups

| Group | Caller | Purpose | Access |
|---|---|---|---|
| Authentication | Browser/dashboard | Register, sign in/out, account recovery | Public/authenticated as appropriate |
| Website management | Dashboard | Create and manage properties | Authenticated + owner/workspace scope |
| Collection | Tracker/authorised integration | Submit analytics events | Public site identifier + validation/abuse controls |
| Analytics | Dashboard | Query metrics for a property and time range | Authenticated + tenant scope |
| Operations | Platform/orchestrator | Health/readiness/metrics | Restricted or non-sensitive health only |

## 2. Candidate resource operations

### Authentication
- Register account.
- Authenticate.
- Terminate session.
- Start and complete account recovery.
- Retrieve current account identity.

The session model (secure cookie/session versus token-based approach), CSRF controls, refresh behaviour, and email verification are open decisions. Do not choose them implicitly.

### Website management
- Create website property.
- List current user's/workspace's properties.
- Retrieve one property.
- Update display metadata.
- Disable or re-enable collection.
- Delete property under the approved lifecycle policy.
- Retrieve installation instructions.

All operations must enforce ownership on the server. A client-supplied owner ID must never determine access.

### Collection
Candidate endpoint: `POST /v1/collect`

The collection API accepts a bounded event envelope or bounded batch. Whether MVP supports single-event requests only or batching is an open decision.

Candidate event envelope:

```json
{
  "schemaVersion": 1,
  "eventId": "opaque-unique-event-id",
  "siteId": "public-site-identifier",
  "type": "page_view",
  "occurredAt": "2026-10-30T12:00:00Z",
  "page": {
    "url": "https://customer.example/docs",
    "referrer": "https://search.example/"
  },
  "client": {
    "visitorId": "site-scoped-pseudonymous-id",
    "sessionId": "session-id-if-approved"
  }
}
```

This is illustrative only. Field names, identifier generation, URL policy, optionality, and privacy treatment must be finalised before the tracker and server are implemented.

Collection rules:
- Reject unsupported schema versions and event types.
- Enforce a strict body-size limit.
- Validate timestamp format and acceptable clock skew.
- Resolve site ownership/status server-side.
- Apply configured origin checks and abuse controls.
- Do not accept a tenant/account ID from the browser as proof of ownership.
- Do not accept arbitrary unbounded properties.
- A success response means accepted into the durable queue, not processed or visible in reports.
- A retryable failure must not be reported as accepted.

### Analytics
Candidate query dimensions:
- website property
- start and end instants
- reporting timezone
- optional page/referrer/device breakdown
- pagination or top-N limit

Candidate metrics:
- page views
- unique visitors
- sessions
- bounce rate after definition approval
- average session duration after definition approval

Every response should communicate:
- selected period and timezone
- metric values
- data freshness / last processed time
- whether the result is partial or delayed, if applicable

All query ranges and result sizes must be bounded.

## 3. Error behaviour

Use consistent machine-readable error codes and safe messages. Candidate categories:

- `VALIDATION_ERROR`: invalid payload or query.
- `UNAUTHENTICATED`: dashboard request lacks valid authentication.
- `FORBIDDEN`: caller is authenticated but lacks access.
- `NOT_FOUND`: resource does not exist or is not visible to caller.
- `SITE_DISABLED`: collection attempted for disabled property.
- `RATE_LIMITED`: caller exceeded an abuse/rate policy.
- `UNSUPPORTED_SCHEMA_VERSION`: unsupported event schema.
- `TEMPORARY_UNAVAILABLE`: queue or dependency unavailable; retry may be possible.

Do not leak whether another tenant owns a resource. Error responses must not include stack traces, credentials, SQL, or internal infrastructure details.

## 4. Idempotency and retries

- Tracker-generated event IDs remain stable when retrying the same event.
- Worker processing is idempotent even when the queue redelivers.
- Define maximum tracker retry attempts and backoff; avoid retry storms.
- Define queue retry/visibility timeout and dead-letter policy from measured processing time.
- Distinguish duplicate events from malformed events in telemetry.
- Do not rely only on an HTTP idempotency header for event deduplication; the event identity must survive queue redelivery.

## 5. API security

- Dashboard endpoints require the approved authentication mechanism.
- Enforce tenant/property scope for every read and write.
- Collection endpoint is public-facing and must be treated as untrusted.
- Site ID is public and must not authorise dashboard operations.
- Use TLS, payload limits, rate limits, input validation, and safe CORS/origin policy.
- CORS is not authentication.
- Do not expose internal operational endpoints publicly without controls.

## 6. Versioning and compatibility

- Version the collection event schema independently from dashboard API evolution.
- Prefer additive changes where possible.
- Define how old tracker versions are supported and retired.
- Reject unknown critical fields or unsupported versions predictably.
- Keep tracker/server compatibility tests.

## 7. Required next artefact

Before application implementation, produce a machine-readable OpenAPI 3.x specification for the approved MVP endpoints and a JSON Schema (or equivalent validation contract) for the event envelope. The illustrative JSON above is not yet a production contract.