# ADR-0002: Decouple collection from event processing

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

Browser collection traffic can arrive in bursts. Performing database aggregation synchronously in each HTTP request would couple visitor-facing latency to database work and processing cost.

## Decision

The collection API validates the event and durably hands it to a queue. A successful collection response is returned only after the queue confirms the handoff. Worker processes consume messages asynchronously and update durable analytics state.

Amazon SQS Standard is the leading AWS candidate because it is managed and fits independent asynchronous consumers. It provides at-least-once delivery and does not promise strict ordering. The consumer must therefore be idempotent. Local development uses ElasticMQ's SQS-compatible API through Docker Compose, with real AWS SQS integration tests required before launch.

## Consequences

Positive:
- Shorter and more predictable collection request path.
- API and worker capacity can be scaled independently.
- Queue buffers temporary bursts and isolates transient processing slowdowns.
- Worker retry and dead-letter handling can be operated independently.

Negative:
- Analytics are eventually consistent; dashboard data can lag.
- Queue operations, retries, visibility timeouts, and dead-letter handling add complexity.
- Duplicate delivery must be handled correctly.
- Queue outage prevents successful acceptance unless a separately approved durable fallback exists.

## Required safeguards

- Stable event ID.
- Idempotent worker processing.
- Bounded retry policy and dead-letter queue.
- Queue age/backlog monitoring.
- Clear accepted-versus-processed semantics.
- Reconciliation test against a known event set.

## Revisit when

Measured requirements demonstrate a need for event replay, multiple independent consumers, long-lived event retention, stream processing, or ordering guarantees that justify evaluating Kafka or another event-streaming platform.