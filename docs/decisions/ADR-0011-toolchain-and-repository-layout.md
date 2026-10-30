# ADR-0011: Toolchain and Repository Layout

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

Pulse needs a reproducible toolchain that can be developed on the owner's Apple Silicon Mac, tested in CI, and deployed as containers. The project is a small product at inception, so multiple repositories and microservices would add coordination and operational overhead without a demonstrated benefit.

## Decision

- Use Java 25 LTS and Spring Boot 4.1.2.
- Use Maven 3.10.0 through the Maven Wrapper; do not use Maven 4 release candidates.
- Use Eclipse Temurin JDK 25 as the documented local JDK distribution.
- Use Node.js 24 LTS for dashboard and tracker development.
- Use React, TypeScript, and Vite for the dashboard and browser tracker build.
- Use PostgreSQL 18.6 as the local and integration-test major/minor baseline, updating patch releases deliberately.
- Use Flyway versioned SQL migrations.
- Keep one monorepo with separate application directories for API/worker, dashboard, and tracker.
- Keep API and worker as runtime modes of one Spring Boot application artifact until measured operational needs justify separate deployables.
- Use Docker Compose for local PostgreSQL, ElasticMQ, and Mailpit.
- Use JUnit Jupiter, Spring Boot test support, Testcontainers, and Vitest as the initial test-tooling direction.

## Consequences

- Developers and CI must use the documented Java and Node major versions.
- Spring Boot 4 introduces framework and dependency changes compared with Boot 3; select compatible libraries and avoid copying outdated Boot 3 tutorials without checking compatibility.
- The monorepo makes coordinated contract changes easier, while directory and module boundaries must be enforced.
- PostgreSQL remains the system of record; Redis and other additional data systems are not part of the initial local stack.
- Exact container patch tags and action commit SHAs must be selected and reviewed when the Compose and CI files are implemented.
- This ADR selects the toolchain and structure only; it does not authorise product feature implementation.

## Revisit when

- A required dependency does not support Java 25 or Spring Boot 4.1.x.
- A supported runtime or framework version reaches end of support.
- Measured build/deployment needs justify changing the repository layout or separating API and worker artifacts.
