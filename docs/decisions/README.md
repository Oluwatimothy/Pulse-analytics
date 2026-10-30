# Architecture Decision Records

ADRs record significant technical decisions, their context, consequences, and conditions for review.

## Status meanings

- **Proposed:** a recommendation awaiting product-owner approval.
- **Accepted:** explicitly approved and currently governing implementation.
- **Superseded:** replaced by a later ADR.
- **Rejected:** considered and not selected.

A proposed ADR is not permission to implement. Update its status only after the owner explicitly approves the decision.

## Index

| ADR | Decision | Status |
|---|---|---|
| [ADR-0001](ADR-0001-modular-monolith.md) | Start with a modular monolith | Proposed |
| [ADR-0002](ADR-0002-async-event-ingestion.md) | Decouple collection from processing with a queue | Proposed |
| [ADR-0003](ADR-0003-postgresql-system-of-record.md) | PostgreSQL as initial system of record | Proposed |
| [ADR-0004](ADR-0004-redis-is-optional.md) | Redis is optional, not day-one infrastructure | Proposed |
| [ADR-0005](ADR-0005-aws-runtime-candidate.md) | Evaluate ECS/Fargate before EKS | Proposed |

When a decision changes, create a new ADR and mark the old one superseded. Do not silently rewrite history.