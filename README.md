# Pulse

**Pulse** is a first-party website analytics SaaS. Website owners register a property, install a Pulse tracking integration on a website they own or are authorised to administer, and view analytics collected from that integration.

> **Project status:** Product and technical baseline approved. No application code has been started. The approved baseline is documented in [docs/07-approved-product-and-technical-baseline.md](docs/07-approved-product-and-technical-baseline.md).

## Product boundary

Pulse measures activity only on websites that have deliberately installed its tracker. It cannot inspect private analytics or visitor activity on arbitrary third-party websites.

## Approved technical direction

- Java + Spring Boot backend, initially a modular monolith.
- React + TypeScript dashboard.
- PostgreSQL as the durable system of record.
- Asynchronous event processing through Amazon SQS Standard in AWS.
- ElasticMQ for local SQS-compatible development.
- Amazon ECS on AWS Fargate as the initial AWS container runtime.
- Redis, Kafka, ClickHouse, Kubernetes, and microservices are not MVP dependencies.

See the approved baseline and ADRs for details and consequences.

## Documentation map

| Document | Purpose |
|---|---|
| [Project charter](docs/00-project-charter.md) | Product purpose, boundaries, principles, governance |
| [Product requirements](docs/01-product-requirements.md) | Users, journeys, MVP scope, metrics, acceptance criteria |
| [Functional and non-functional requirements](docs/02-requirements.md) | Testable behaviour, security, reliability, performance, operations |
| [System architecture](docs/03-system-architecture.md) | Components, event flow, deployment, failure handling, scaling |
| [Logical data model](docs/04-data-model.md) | Entities, relationships, constraints |
| [API contract outline](docs/05-api-contracts.md) | API groups, event envelope, errors, retry behaviour |
| [Delivery roadmap](docs/06-delivery-roadmap.md) | Phased implementation sequence and exit gates |
| [Approved baseline](docs/07-approved-product-and-technical-baseline.md) | Authoritative initial product and technical decisions |\n| [Physical data model](docs/08-physical-data-model.md) | PostgreSQL tables, keys, transaction boundaries, retention |\n| [Engineering foundation](docs/09-engineering-foundation.md) | Approved toolchain, repository layout, local stack, testing and CI |\n| [OpenAPI contract](api/openapi.yaml) | Machine-readable MVP HTTP API specification |\n| [Event schema](schemas/event-batch-v1.schema.json) | Version 1 page-view batch JSON Schema |
| [Architecture Decision Records](docs/decisions/README.md) | Decision history and current status |
| [Claude implementation guardrails](CLAUDE.md) | Instructions for scoped implementation and review |

Where an earlier draft conflicts with the approved baseline, the approved baseline and accepted ADRs take precedence. Conflicts must be corrected before the affected implementation task begins.

## How we will work

1. Product owner and architecture review establish the scope and decisions.
2. Claude implements one explicitly authorised, bounded task at a time.
3. Each task has acceptance criteria and tests.
4. The implementation is reviewed against the requirements, security boundaries, tests, and architecture.
5. Documentation and ADRs are updated when approved decisions change.
6. Performance claims are made only from reproducible measurements.

## Repository rules

- No application code until the owner authorises the first implementation task.
- No unapproved infrastructure or paid services.
- No secrets or credentials in source control.
- No ChatGPT contributor attribution, co-author trailers, maintainer credit, or assistant identity in project credits.
- The repository owner is the final decision-maker.

## Current milestone

Architecture baseline approved. Next: finalise the machine-readable API/event contract and physical database design. Implementation starts only after those artefacts are reviewed and the owner explicitly authorises the first bounded task.
