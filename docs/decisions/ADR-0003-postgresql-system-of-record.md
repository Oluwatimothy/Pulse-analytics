# ADR-0003: Use PostgreSQL as the initial system of record

- **Status:** Proposed; owner approval required
- **Date:** 2026-10-30

## Context

Pulse needs durable account, website, configuration, and analytics data with relational ownership constraints and transactional updates for idempotent processing.

## Decision proposal

Use PostgreSQL as the initial durable system of record. Keep account/property ownership and durable analytics state in PostgreSQL. Select raw-event retention versus aggregate-only persistence during Phase 0; do not assume that every event must be retained forever.

## Consequences

Positive:
- Strong relational constraints and transactions.
- Mature indexing, migration, backup, and operational ecosystem.
- One primary database technology for the initial product.
- Suitable for the expected first implementation pending measured workload.

Negative:
- Large-scale analytical scans may eventually compete with transactional workloads.
- High event volume may require careful batching, partitioning, aggregation, or a specialised analytical store later.
- Retention and deletion operations need deliberate design.

## Constraints

- All tenant-scoped reads and writes must be authorised.
- Migrations are versioned.
- Indexes are based on query patterns and query plans.
- Do not add ClickHouse or another warehouse until PostgreSQL's measured limitations justify it.

## Revisit when

Observed event volume, storage growth, query latency, or workload interference demonstrates that PostgreSQL cannot meet approved requirements at an acceptable cost and complexity.