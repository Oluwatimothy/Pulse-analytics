\n> **Baseline authority:** This document began as a proposal. The owner-approved decisions in [the approved baseline](07-approved-product-and-technical-baseline.md) and accepted ADRs take precedence wherever this draft conflicts with them.\n# Pulse — Project Charter

- **Product name:** Pulse (working name; branding is not final)
- **Repository:** `Oluwatimothy/Pulse-analytics`
- **Document status:** Baseline proposal for owner review
- **Version:** 0.1
- **Last updated:** 2026-10-30

## 1. Purpose

Pulse is a website analytics service. A website owner registers a property in Pulse, receives a site-specific tracking snippet, installs it on a website they own or are authorised to administer, and views collected analytics in a dashboard.

Pulse is intended to be a technically credible, production-minded SaaS project. Its engineering quality must be demonstrated through correctness, security, measured performance, operational behaviour, and clear documentation—not unsupported claims about scale.

## 2. Product boundary

Pulse measures activity only on properties that have deliberately integrated the Pulse tracker, SDK, or an authorised event API. It does not provide access to another company's private analytics and cannot observe visitors on arbitrary third-party websites.

Public uptime monitoring, if added later, is a separate feature. It must not be represented as visitor analytics.

## 3. Intended users

1. **Account owner:** creates an account, manages websites, controls access, and views analytics.
2. **Website operator:** installs and maintains the tracking integration on an authorised website.
3. **Pulse operator:** maintains the service, investigates incidents, manages abuse, and protects customer data.

The first release is aimed at individual site owners and small teams. Multi-user organisation roles, billing, and enterprise administration are not assumed to be part of the first release.

## 4. Product outcome

A customer should be able to:

1. Create and authenticate an account.
2. Register one or more websites.
3. obtain a site-specific installation snippet.
4. Install the snippet on a website they control.
5. Verify that events arrive.
6. View reliable, clearly defined traffic metrics for a selected time range.

The product must make clear when data is delayed, incomplete, filtered, or unavailable.

## 5. Proposed technology baseline

These are working proposals, not permission to implement without review:

- Backend: Java with Spring Boot.
- Web dashboard: React with TypeScript.
- Primary persistent database: PostgreSQL.
- Containerised local development.
- Asynchronous event processing behind a queue.
- AWS deployment target, with Amazon Elastic Container Service on AWS Fargate as the initial orchestration candidate.
- Amazon Simple Queue Service as the initial managed queue candidate.
- Amazon Elastic Container Registry for container images.
- Infrastructure as code and automated CI/CD introduced deliberately.

Redis is optional and must not become a required dependency until a concrete use case and measurements justify it. Kubernetes, Kafka, ClickHouse, microservices, and a managed cache are not day-one requirements.

## 6. Engineering principles

- Correctness before throughput claims.
- Explicit tenant isolation on every customer-owned data path.
- Collect the minimum data required for useful analytics.
- Keep ingestion fast and move expensive aggregation out of the request path.
- Make event processing safe against retries and duplicate delivery.
- Keep persistent records in the system of record; caches must be rebuildable.
- Prefer a modular monolith until independent scaling or ownership justifies service separation.
- Make performance claims only from reproducible, documented tests.
- Keep cloud spend observable and controlled.
- Record important design decisions and the reasons behind them.

## 7. Initial exclusions

Unless explicitly approved through a scope change, the first release does not include:

- Tracking websites without their owner's integration and authorisation.
- Scraping or bypassing access controls on third-party analytics platforms.
- Session replay, keystroke capture, form-field capture, or invasive fingerprinting.
- Advertising attribution or cross-site identity graphs.
- Mobile application SDKs.
- Billing, subscriptions, and payment processing.
- Public uptime monitoring.
- Data warehouse or streaming-platform complexity without measured need.
- A promise of a particular number of events per second or concurrent users.

## 8. Governance and change control

The product owner approves scope and material architecture decisions. Claude is the implementation assistant selected by the owner. Code changes must be reviewed against the repository specifications and tests before acceptance.

This repository must not add ChatGPT as a contributor, co-author, maintainer, or acknowledged project participant. Commits made through the connected GitHub account are attributed by GitHub to that account; no separate assistant identity or co-author trailer is to be added.

## 9. Open questions to resolve before implementation

- Final product name and public domain.
- Initial geographic deployment region.
- Exact authentication method and account recovery approach.
- Initial event schema and privacy/retention policy.
- Whether the first release includes only page views or a customer-defined event API.
- Queue choice and local development strategy.
- The first measurable performance and reliability acceptance targets.
- Whether the initial release supports one user per account or shared team access.

These questions are intentionally visible. They must not be silently guessed in code.