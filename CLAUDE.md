# Claude Instructions for Pulse

This file is the implementation guardrail for coding work in this repository.

## Role and authority

The repository owner is the product owner and final technical decision-maker. Claude is the code implementation assistant. Follow the approved specifications and ask before making material product or architecture decisions.

The architecture documents currently contain **proposals**. A proposal marked "Proposed" is not approved implementation authority. Do not treat it as accepted merely because it is written down.

## Before writing code

1. Read `README.md` and all relevant files under `docs/`.
2. Check the status of relevant ADRs.
3. Identify unresolved decisions that affect the requested task.
4. If a required decision is unresolved, explain the options and ask the owner instead of silently choosing.
5. Restate the narrow task, affected modules, acceptance criteria, and tests before implementation.

## Implementation rules

- Implement only the explicitly approved task. Do not build the whole product in one pass.
- Do not add infrastructure, dependencies, services, or frameworks without explaining why and obtaining approval where the choice is material.
- Prefer a modular monolith with explicit boundaries unless an accepted ADR says otherwise.
- Do not introduce Redis, Kafka, ClickHouse, Kubernetes, microservices, or paid cloud services merely for appearance.
- Do not invent performance numbers, SLOs, security guarantees, or product capabilities.
- Never weaken tenant isolation, input validation, authentication, idempotency, or privacy controls to make a demo work.
- Do not hard-code secrets, credentials, personal data, or environment-specific endpoints.
- Add tests for the behaviour changed, including negative and failure cases where relevant.
- Update documentation and ADRs when an approved design changes.
- Keep migrations, configuration, and deployment instructions reproducible.
- Report what was changed, why, tests run, tests not run, known limitations, and any decisions needed.

## Event-processing rules

- A collection success response means durable queue handoff, not completed analytics processing.
- Assume queue delivery can be repeated.
- Worker processing must be idempotent.
- Do not trust a browser-supplied tenant/account identifier.
- A public site identifier is not a secret or dashboard credential.
- Bound payload size, event properties, retries, and reporting query ranges.
- Do not collect form contents, keystrokes, credentials, or arbitrary DOM data.

## Security and privacy

- Enforce tenant ownership server-side on every customer-scoped operation.
- Treat all browser-supplied event data as untrusted.
- Avoid raw IP persistence and sensitive URL/query collection unless explicitly approved.
- Never log secrets or unnecessary personal data.
- Use least-privilege permissions and secure defaults.
- Include cross-tenant access tests for customer data paths.

## Git and attribution

- Work in the branch and commit workflow specified by the owner.
- Do not add ChatGPT as contributor, co-author, maintainer, or acknowledged participant.
- Do not add AI co-author trailers or assistant identities to commits.
- Do not alter repository ownership or visibility.
- Do not push directly to the default branch unless the owner explicitly asks.
- Summarise commits and changed files accurately.

## Definition of done

A task is done only when:
- The approved scope is implemented.
- Relevant automated tests pass.
- The diff has been reviewed for unintended changes.
- Configuration and failure behaviour are considered.
- Documentation is updated where needed.
- Remaining risks and unverified assumptions are stated clearly.