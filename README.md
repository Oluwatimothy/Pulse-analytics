# Pulse

**Pulse** is a proposed first-party website analytics SaaS. Website owners register a property, install a Pulse tracking integration on a website they own or are authorised to administer, and view analytics collected from that integration.

> **Project status:** Architecture and product baseline drafted. No application code has been started. The documents under `docs/` are proposals awaiting explicit owner approval; they are not blanket authorisation to implement every proposed component.

## Product boundary

Pulse only measures activity on websites that have deliberately installed its tracker, SDK, or an authorised event integration. It cannot inspect private analytics or visitor activity on arbitrary third-party websites.

## Current direction

The current architecture proposal is intentionally conservative:

- Java + Spring Boot backend, organised initially as a modular monolith.
- React + TypeScript dashboard.
- PostgreSQL as the initial durable system of record.
- Asynchronous event processing through a queue; Amazon SQS is the leading AWS candidate.
- AWS ECS on Fargate is the initial container-runtime candidate.
- Redis, Kafka, ClickHouse, Kubernetes, and microservices are not assumed to be day-one requirements.

These are proposals. See the architecture decision records and obtain owner approval before implementation choices are treated as final.

## Documentation map

| Document | Purpose |
|---|---|
| [Project charter](docs/00-project-charter.md) | Product purpose, boundaries, principles, governance |
| [Product requirements](docs/01-product-requirements.md) | Users, journeys, MVP scope, metric definitions, acceptance criteria |
| [Functional and non-functional requirements](docs/02-requirements.md) | Testable behaviour, security, reliability, performance, operations |
| [System architecture](docs/03-system-architecture.md) | Components, event flow, deployment candidate, failure handling, scaling |
| [Logical data model](docs/04-data-model.md) | Entities, relationships, constraints, unresolved data decisions |
| [API contract outline](docs/05-api-contracts.md) | API groups, candidate event envelope, error and retry behaviour |
| [Delivery roadmap](docs/06-delivery-roadmap.md) | Phased implementation sequence and exit gates |
| [Architecture Decision Records](docs/decisions/README.md) | Decision history and current status |
| [Claude implementation guardrails](CLAUDE.md) | Instructions for scoped implementation and review |

## How we will work

1. The owner reviews and approves product scope and material architecture decisions.
2. Unresolved decisions are settled and recorded before they affect implementation.
3. Claude implements one explicitly approved, bounded task at a time.
4. Each task includes acceptance criteria and tests.
5. Changes are reviewed against the requirements, security boundaries, tests, and architecture.
6. Documentation and ADRs are updated when approved decisions change.
7. Performance claims are made only from reproducible measurements.

## Repository rules

- No application code until the owner approves the relevant specifications and first implementation task.
- No unapproved infrastructure or paid services.
- No secrets or credentials in source control.
- No ChatGPT contributor attribution, co-author trailers, or assistant identity in project credits.
- The owner is the final decision-maker for scope and architecture.

## First milestone

Complete the architecture review and resolve the open decisions listed in the project documents. The next implementation milestone begins only after that review is approved.
