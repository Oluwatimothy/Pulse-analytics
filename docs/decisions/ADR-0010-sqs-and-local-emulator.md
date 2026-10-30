# ADR-0010: Use SQS Standard in AWS and ElasticMQ locally

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

The collection API must decouple browser-facing request latency from event processing. The project needs a local development queue without requiring a continuously running AWS environment.

## Decision

- Use Amazon SQS Standard as the initial AWS production queue.
- Use ElasticMQ's SQS-compatible API as the local Docker Compose queue.
- Keep queue access behind an application-owned interface so application/domain logic is not coupled to emulator-specific details.
- Acknowledge a collection request only after successful queue handoff.
- Assume at-least-once delivery and implement idempotent consumers.
- Configure a dead-letter queue, bounded retries, visibility timeout, and queue-age/backlog alarms.
- Validate the real AWS SQS integration in a controlled AWS environment before production. The local emulator is not proof of perfect service equivalence.

## Consequences

- No Kafka cluster or Redis dependency is required for MVP.
- Local integration testing is convenient and repeatable.
- Production-specific behaviour and IAM permissions still require tests against AWS.
- Queue outage means the collector returns a retryable failure rather than falsely acknowledging an event.

## Revisit when

Requirements emerge for durable event replay, multiple independent stream consumers, long-lived ordered event logs, or stream-processing semantics that justify evaluating Kafka or another platform.
