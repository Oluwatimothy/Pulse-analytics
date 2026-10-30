# ADR-0001: Start with a modular monolith

- **Status:** Proposed; owner approval required
- **Date:** 2026-10-30

## Context

Pulse needs account management, website management, event ingestion, event processing, analytics queries, and dashboard APIs. These are distinct responsibilities, but the project begins with one small engineering team and an evolving domain model.

Starting with many networked services would add deployment, observability, security, and data-consistency costs before independent scaling needs are known.

## Decision proposal

Organise the backend as a modular monolith with explicit boundaries and dependency rules. Initially, API and worker responsibilities may run as separate process modes/deployments from the same codebase if that is operationally useful. This does not require separate repositories or microservices.

Candidate modules:
- identity/access
- website properties
- collection/ingestion
- event processing
- analytics/query
- operations/configuration

Modules must not access one another's persistence internals arbitrarily. Cross-module interactions should use explicit interfaces and domain contracts.

## Consequences

Positive:
- Easier local development and debugging.
- Fewer deployments and network boundaries.
- Simpler transactions where appropriate.
- Lower operational cost while the product is small.
- Clear path to extract a component later if evidence supports it.

Negative:
- Requires discipline to prevent package/module coupling.
- A shared deployment can couple release cadence unless API and worker process modes are separated.
- Independent scaling is limited to separately deployable runtime roles.

## Revisit when

A module has a demonstrated need for independent scaling, fault isolation, security boundary, release cadence, or team ownership that outweighs the cost of extraction.

## Implementation constraint

Do not split into microservices solely to claim a microservices architecture.