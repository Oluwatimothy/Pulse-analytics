# ADR-0004: Redis is optional, not a day-one dependency

- **Status:** Proposed; owner approval required
- **Date:** 2026-10-30

## Context

Redis could support short-lived counters, caching, rate limiting, or ephemeral coordination. However, each additional stateful dependency adds cost, operational work, failure modes, and consistency questions.

## Decision proposal

Do not require Redis for the first vertical slice. Begin with PostgreSQL and the queue. Introduce Redis only when a specific workload demonstrates a need that cannot be met acceptably with the existing design.

If Redis is introduced:
- Treat it as cache/ephemeral state unless a separate durability decision is approved.
- Define key design, expiry, memory limits, eviction, failure behaviour, and rebuild strategy.
- Keep connection details externalised.
- Use a local Redis instance for development and an appropriate managed compatible service in AWS if operational cost justifies it.
- Do not make core correctness depend on cache contents.

## Consequences

Positive:
- Lower initial complexity and cloud cost.
- Avoids premature cache invalidation and consistency problems.
- Application can add a cache behind a defined interface later.

Negative:
- Some hot counters or reads may initially be served from PostgreSQL.
- A later cache introduction requires explicit design and load testing.

## Revisit when

Profiling demonstrates repeated hot reads, expensive counter contention, or rate-limit state requirements that justify Redis, and the team can define cache consistency and outage behaviour.