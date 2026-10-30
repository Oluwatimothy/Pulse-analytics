# Pulse — Engineering Foundation

- **Status:** Approved baseline
- **Date:** 2026-10-30
- **Scope:** Toolchain, repository layout, local development services, migrations, testing, and CI expectations.
- **Authority:** This document implements the product baseline and accepted ADRs. It does not authorise application feature implementation.

## 1. Runtime and toolchain

| Concern | Decision | Reason |
|---|---|---|
| Java | Java 25 LTS | Current Java LTS line; long support runway. |
| Backend framework | Spring Boot 4.1.2 | Current stable Spring Boot line at baseline approval; supports Java 25. |
| Backend build | Maven 3.10.0, Maven Wrapper | Stable Maven 3 line; wrapper makes builds reproducible. Do not use Maven 4 release candidates. |
| Java distribution | Eclipse Temurin JDK 25 | OpenJDK distribution with macOS Apple Silicon and Linux ARM64 builds. |
| Frontend runtime | Node.js 24 LTS | Mature Active LTS line; avoid adopting a just-promoted runtime without need. |
| Frontend | React + TypeScript + Vite | Separate dashboard build and tracker bundle, fast local feedback. |
| Database | PostgreSQL 18.6 for local development | Current supported major/minor baseline; use the same major version in integration tests and production unless a reviewed ADR changes it. |
| Database migrations | Flyway versioned SQL migrations | Explicit, reviewable schema evolution; no Hibernate schema auto-update. |
| Local infrastructure | Docker Compose | Reproducible local dependencies on macOS and Linux. |

Patch versions must be updated deliberately and tested. Keep Java, Spring Boot, Maven, Node, and PostgreSQL versions visible in the repository (Maven properties/wrapper, `.nvmrc`, dependency manifests, Compose file). Do not use floating `latest` tags for build or runtime dependencies.

**Version support references at approval time:** Java 25 is an LTS release; Spring Boot 4.1.2 is stable and supports Java 25; Node 24 is Active LTS; PostgreSQL 18.6 is supported; Maven 3.10.0 is a GA release. Re-check upstream support before major upgrades.

## 2. Repository layout

Use one repository (monorepo) while the product is small. Keep independently buildable deployables in separate top-level application directories, but do not split into separate repositories yet.

```text
Pulse-analytics/
├── apps/
│   ├── api/                  # Spring Boot application: HTTP API + worker runtime modes
│   ├── dashboard/            # React + TypeScript customer dashboard
│   └── tracker/              # TypeScript browser tracker; builds a small distributable JS bundle
├── infra/
│   ├── local/                # Docker Compose and local service configuration
│   └── terraform/            # AWS infrastructure, introduced in the deployment phase
├── api/
│   └── openapi.yaml          # Reviewed HTTP contract
├── schemas/
│   └── event-batch-v1.schema.json
├── docs/
│   └── ...                   # Product, architecture, decisions, operations
├── .github/
│   └── workflows/            # CI workflows, introduced with buildable application skeleton
├── .editorconfig
├── .gitignore
├── .nvmrc
├── CLAUDE.md
└── README.md
```

The API and worker are initially runtime modes of one Spring Boot codebase and one versioned application artifact. Do not create separate microservices or duplicate domain logic. The tracker is a separate browser-delivered package because it has a different runtime and distribution path from the dashboard.

## 3. Backend module boundaries

Use package-by-feature under a single root package (for example, `com.pulse`). Each feature owns its API/controller, application/use-case, domain, and persistence/integration code where applicable.

Initial logical modules:

- `identity`: registration, login, verification, password reset, sessions.
- `workspace`: account-to-workspace ownership and tenant authorisation.
- `sites`: website properties, origins, enable/disable, deletion.
- `collection`: public event endpoint, validation, abuse controls, queue handoff.
- `processing`: queue consumption, idempotency, raw-event persistence, aggregate updates.
- `analytics`: tenant-scoped reporting queries and response models.
- `shared`: narrowly scoped cross-module primitives only.

Do not create a generic `common` dumping ground. Avoid cross-module repository access. A module must expose a small application-facing interface for other modules. Add automated architecture tests to enforce important dependency rules when the first backend skeleton is created. Spring Modulith is not a mandatory dependency; evaluate it only if it materially improves module verification.

## 4. Local development services

The first local Compose environment will provide:

| Service | Purpose | Local port |
|---|---|---:|
| PostgreSQL 18.6 | Durable relational data | 5432 |
| ElasticMQ | SQS-compatible queue for local development | 9324 |
| Mailpit | Capture verification and password-reset emails without sending real email | SMTP 1025; web UI 8025 |

The application and frontend will run on the host during the earliest development phase for fast feedback; they may later be containerised for parity testing. Persist PostgreSQL data in a named Docker volume. Provide health checks and wait for healthy dependencies rather than relying on startup order alone.

Use local-only credentials in an ignored `.env` file. Commit only `.env.example` with variable names and safe placeholder values. Never commit real secrets. Bind local service ports to loopback where possible. Do not expose local database, queue, or mail interfaces to the public network.

No Redis, Kafka, ClickHouse, LocalStack, or Kubernetes in the initial Compose stack.

## 5. Database migration and persistence rules

- Flyway owns schema creation and evolution.
- Use ordered, immutable migration files (for example, `V1__create_identity_tables.sql`).
- Never edit a migration that has already been applied in a shared environment; add a new migration.
- Hibernate schema mode must be validation or disabled in deployed/test environments, never `update` or `create`.
- Database integration tests use Testcontainers with the same PostgreSQL major version as local development.
- Enforce tenant boundaries in application queries and database constraints where possible.
- Use transactions for raw-event insertion and aggregate updates as specified in the physical data model.
- Test migrations from an empty database and from the previous released schema before deployment.

## 6. Testing strategy

### Backend
- JUnit Jupiter for unit and integration tests.
- Spring Boot test support for application context and HTTP-level tests.
- Testcontainers for PostgreSQL and any containerised integration dependency where useful.
- Mock external boundaries only in unit tests; keep integration tests against real PostgreSQL and the SQS-compatible local queue.
- Architecture tests for module dependency boundaries.
- Security tests for unauthenticated access, CSRF, session handling, and cross-workspace isolation.
- Collection and processing tests for payload limits, retry safety, duplicate delivery, queue failure, and transactional idempotency.

### Frontend and tracker
- TypeScript strict mode.
- Vitest for unit/component tests.
- Browser-level tests for key journeys when the first user-facing flows exist.
- Tracker tests for URL sanitisation, event identifiers, batching, retry behaviour, consent/configuration behaviour, and browser compatibility.
- Do not collect data outside the approved tracker contract.

### Performance
- Establish reproducible k6 tests after a functional vertical slice exists.
- Record request rate, event rate, p50/p95/p99 latency, errors, queue age, processing lag, database saturation, CPU, and memory.
- A benchmark must state the environment, test shape, duration, and limitations. Never report a synthetic event count as real visitors.

## 7. Continuous integration expectations

Add GitHub Actions after the buildable application skeleton exists. On every pull request and push to the default branch, CI must:

1. Compile and test the backend with the committed Maven Wrapper and JDK 25.
2. Run frontend lint, type-check, and tests using Node 24 and `npm ci`.
3. Validate the OpenAPI document and JSON Schema.
4. Run formatting and static checks selected for the relevant codebase.
5. Publish test results and fail on any required check failure.

Use least-privilege workflow permissions, pin third-party actions to reviewed immutable commit SHAs, avoid repository secrets for jobs that do not need them, and do not expose secrets to untrusted pull-request code. Add dependency and secret scanning before production. Do not add a deployment workflow until deployment infrastructure and environments are explicitly approved.

## 8. Git and change control

- Keep `main` releasable; use short-lived feature branches and pull requests.
- No application feature work directly on `main`.
- Each task must state scope, acceptance criteria, tests, and documentation impact.
- One logical change per commit; commit messages explain the change.
- Do not include assistant identities, ChatGPT contributor attribution, co-author trailers, or acknowledgements.
- Do not add secrets, generated build output, local databases, or IDE state.
- Update the relevant specification and ADR when a material decision changes.

## 9. What this document does not authorise

This document does not authorise implementation of authentication, site management, event ingestion, worker processing, dashboard features, AWS infrastructure, or production deployment.

The next implementation-preparation task is to create the empty build skeleton and local development configuration, validate that it builds on the owner's MacBook Air M1, and establish the first CI checks. The owner must explicitly authorise that task before Claude writes application code.
