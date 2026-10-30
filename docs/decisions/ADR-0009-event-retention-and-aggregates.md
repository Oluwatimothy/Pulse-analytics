# ADR-0009: Retain raw events briefly and analytics aggregates longer

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

Keeping every raw browser event indefinitely increases storage cost and privacy exposure. Keeping only daily totals makes exact distinct-visitor calculations across a multi-day range incorrect if daily unique counts are simply added.

## Decision

Use PostgreSQL for both raw-event processing state and durable analytics:

- Retain normalised raw page-view events for 30 days.
- Retain daily page-view aggregates for 13 months.
- Retain a daily distinct-visitor membership set keyed by website, UTC date, and pseudonymous visitor identifier for 13 months.
- Calculate unique visitors for a reporting interval using a distinct count across the visitor membership rows in that interval. Never sum daily unique counts.
- Keep event idempotency state and aggregate updates transactionally consistent.
- Apply site/account deletion to raw events, visitor membership, aggregates, and derived data.
- Document backup expiry separately; logical deletion does not mean every backup copy is instantly erased.

These are initial product retention defaults and must be reviewed against applicable privacy obligations before public launch.

## Consequences

- Raw event detail is available for only 30 days.
- Page-view trends and distinct visitor reporting can be retained for 13 months using aggregate and pseudonymous membership data.
- The visitor membership table may become large and must be indexed and measured.
- Data deletion and retention jobs are first-class operational requirements.

## Revisit when

Measured volume, query performance, storage cost, customer retention needs, or privacy review requires a different retention policy or analytical store.
