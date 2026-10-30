# Architecture Decision Records

ADRs record significant technical decisions, their context, consequences, and conditions for review.

## Status meanings

- **Proposed:** recommendation awaiting owner approval; not implementation authority.
- **Accepted:** approved and currently governing implementation.
- **Superseded:** replaced by a later ADR.
- **Rejected:** considered and not selected.

The approved product and technical baseline in [docs/07-approved-product-and-technical-baseline.md](../07-approved-product-and-technical-baseline.md) summarises the decisions currently governing the MVP.

## Index

| ADR | Decision | Status |
|---|---|---|
| [ADR-0001](ADR-0001-modular-monolith.md) | Start with a modular monolith | Accepted |
| [ADR-0002](ADR-0002-async-event-ingestion.md) | Decouple collection from processing with a queue | Accepted |
| [ADR-0003](ADR-0003-postgresql-system-of-record.md) | PostgreSQL as initial system of record | Accepted |
| [ADR-0004](ADR-0004-redis-is-optional.md) | Redis is optional, not day-one infrastructure | Accepted |
| [ADR-0005](ADR-0005-aws-runtime-candidate.md) | ECS/Fargate before EKS | Accepted |
| [ADR-0006](ADR-0006-workspace-tenant-model.md) | Workspace as tenant boundary | Accepted |
| [ADR-0007](ADR-0007-authentication-and-sessions.md) | Spring Security with server-side sessions | Accepted |
| [ADR-0008](ADR-0008-tracker-identity-and-privacy.md) | First-party pseudonymous visitor identifier | Accepted |
| [ADR-0009](ADR-0009-event-retention-and-aggregates.md) | Short raw-event retention and longer aggregates | Accepted |
| [ADR-0010](ADR-0010-sqs-and-local-emulator.md) | SQS Standard in AWS; ElasticMQ locally | Accepted |\n| [ADR-0011](ADR-0011-toolchain-and-repository-layout.md) | Toolchain and repository layout | Accepted |

When a decision changes, create a new ADR and mark the old one superseded. Do not silently rewrite decision history.
