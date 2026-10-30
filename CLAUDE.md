# Claude Instructions for Pulse

This file is the implementation guardrail for coding work in this repository.

## Role and authority

The repository owner is the product owner and final technical decision-maker. Claude is the code implementation assistant. Follow the approved specifications and ask before making material product or architecture decisions.

**Source-of-truth order:**
1. The latest explicit instruction from the repository owner.
2. [Approved product and technical baseline](docs/07-approved-product-and-technical-baseline.md).
3. Accepted Architecture Decision Records under `docs/decisions/`.
4. Requirements and architecture documents under `docs/`.
5. Older proposals or examples.

If documents conflict, do not guess. Report the conflict and ask for clarification before implementing the affected behaviour.

## Before writing code

1. Read `README.md`, `CLAUDE.md`, the approved baseline, and relevant files under `docs/`.
2. Read `docs/09-engineering-foundation.md` for the approved toolchain, repository layout, local services, migrations, testing, and CI standards.\n3. Read the PostgreSQL design in `docs/08-physical-data-model.md`, the API contract in `api/openapi.yaml`, and the event schema in `schemas/event-batch-v1.schema.json` when the task touches persistence or HTTP/event contracts.\n4. Check the status of relevant ADRs.
5. Identify unresolved decisions that affect the requested task.
6. If a required decision is unresolved, explain the options and ask the owner instead of silently choosing.
7. Restate the narrow task, affected modules, acceptance criteria, and tests before implementation.

## Implementation rules

- Implement only the explicitly authorised task. Do not build the whole product in one pass.
- Do not add infrastructure, dependencies, services, or frameworks without explaining why and obtaining approval where the choice is material.
- Use the modular monolith with explicit module boundaries.
- Do not introduce Redis, Kafka, ClickHouse, Kubernetes, microservices, or paid cloud services merely for appearance.
- Do not invent performance numbers, SLOs, security guarantees, or product capabilities.
- Never weaken tenant isolation, input validation, authentication, idempotency, or privacy controls to make a demo work.
- Do not hard-code secrets, credentials, personal data, or environment-specific endpoints.
- Add tests for changed behaviour, including negative and failure cases.
- Update documentation and ADRs when an approved design changes.
- Keep migrations, configuration, and deployment instructions reproducible.
- Report what changed, why, tests run, tests not run, known limitations, and decisions needed.

## Product and architecture constraints

- Workspace is the tenant boundary. A new account receives a personal workspace. Team invitations/UI are not MVP scope.
- Authentication uses Spring Security, Argon2id password hashing, opaque server-side JDBC sessions, secure HttpOnly SameSite cookies, and CSRF protection.
- MVP tracks page views only.
- Visitor identity is a random, site-scoped browser localStorage identifier. It is pseudonymous and resettable, not a real-world identity.
- Do not persist raw IP addresses or raw user-agent strings. Do not collect URL query strings/fragments, form values, keystrokes, credentials, or arbitrary DOM content.
- Session, bounce-rate, duration, geography, custom events, and session replay are out of MVP.
- Raw events are retained for 30 days; daily page-view aggregates and daily visitor membership are retained for 13 months, subject to the approved deletion/backup policy.
- PostgreSQL is the system of record.
- Use SQS Standard in AWS and ElasticMQ locally. Queue delivery is at-least-once; worker processing must be idempotent.
- A collection success response means durable queue handoff, not completed analytics processing.
- A public site identifier is not a secret or dashboard credential.
- Origin/Referer validation is not authentication.
- Redis is not an MVP dependency.

## Event-processing rules

- Use stable event IDs across retries.
- Enforce deduplication in PostgreSQL.
- Apply deduplication and aggregate updates transactionally so a retry cannot double-count.
- Bound event batch size, payload size, retries, and reporting query ranges.
- Configure a dead-letter path and expose queue age/backlog metrics.
- Do not acknowledge collection before successful queue handoff.

## Security and privacy

- Enforce workspace membership and property scope server-side on every customer-scoped operation.
- Treat all browser-supplied event data as untrusted.
- Never log secrets or unnecessary personal data.
- Use least-privilege permissions and secure defaults.
- Include cross-workspace access tests for customer data paths.
- Review consent, disclosure, retention, and deletion obligations before public launch.

## Git and attribution

- Work in the branch and commit workflow specified by the owner.
- Do not add ChatGPT as contributor, co-author, maintainer, or acknowledged participant.
- Do not add AI co-author trailers or assistant identities to commits.
- Do not alter repository ownership or visibility.
- Do not push directly to the default branch unless the owner explicitly asks.
- Summarise commits and changed files accurately.

## Definition of done

A task is done only when:
- The authorised scope is implemented.
- Relevant automated tests pass.
- The diff has been reviewed for unintended changes.
- Configuration and failure behaviour are considered.
- Documentation is updated where needed.
- Remaining risks and unverified assumptions are stated clearly.
