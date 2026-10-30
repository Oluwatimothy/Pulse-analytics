\n> **Baseline authority:** This document began as a proposal. The owner-approved decisions in [the approved baseline](07-approved-product-and-technical-baseline.md) and accepted ADRs take precedence wherever this draft conflicts with them.\n# Pulse — Product Requirements Document

- **Status:** Proposed baseline; owner approval required
- **Version:** 0.1
- **Last updated:** 2026-10-30

## 1. Problem statement

Website owners need understandable traffic information about websites they operate. Pulse will provide a first-party analytics service that collects events through an explicitly installed integration and presents useful summaries in a dashboard.

The product must prioritise trustworthy numbers and transparent definitions over a large collection of superficial charts.

## 2. Goals

### MVP goals

- Let a user create and access a Pulse account.
- Let an authenticated user register, view, edit, and disable their own website properties.
- Issue a non-secret public site identifier for each property.
- Provide a copyable JavaScript installation snippet.
- Accept a small, versioned set of browser events from authorised integrations.
- Process accepted events asynchronously.
- Persist the information required to produce historical analytics.
- Present page views, visitors, sessions, top pages, referrers, and device/browser summaries where the collected data supports them.
- Show a clear integration/collection status and data freshness indicator.
- Provide automated tests for tenant isolation, event validation, duplicate handling, and metric calculations.

### Later goals (not MVP commitments)

- Live visitor view and server-sent events (SSE).
- Customer-defined events and conversion goals.
- Team membership and roles.
- Alerts and scheduled reports.
- Consent-aware configuration and regional data controls.
- Billing and usage plans.
- Additional SDKs and content-management-system integrations.
- Separate uptime monitoring product capability.

## 3. User journeys

### Journey A — First-time setup

1. User registers and verifies or otherwise activates their account according to the approved authentication design.
2. User signs in.
3. User creates a website property by entering a display name and canonical website origin.
4. Pulse creates a unique site identifier.
5. Pulse displays installation instructions and the site's status as not yet verified or not yet receiving events.
6. User installs the snippet on an authorised website.
7. Pulse receives valid events and updates the integration status.

### Journey B — View analytics

1. User opens a website property.
2. User selects an allowed reporting period and timezone behaviour.
3. Dashboard displays available metrics and the time at which data was last processed.
4. User can inspect top pages and traffic breakdowns.
5. Empty, delayed, filtered, or partial data is explained rather than displayed as misleading zeroes.

### Journey C — Manage a website

1. User views only properties belonging to their account or organisation.
2. User can edit permitted metadata, disable collection, or remove a property subject to the approved data deletion policy.
3. Disabled or deleted properties cannot continue to inject accepted events simply by reusing a public identifier.

## 4. Functional scope

### Account and access
- Registration, login, logout, and account recovery.
- Secure password handling if password authentication is selected.
- Authenticated dashboard routes.
- Ownership checks on every customer-scoped operation.

### Website properties
- Create, list, view, update, disable, and delete website properties.
- Validate submitted origins and normalise them consistently.
- Generate opaque site identifiers.
- Provide copyable installation instructions.
- Support multiple properties per account, subject to future limits.

### Collection
- Provide a small browser tracker that sends events to Pulse.
- Support page-view collection in the MVP.
- Include event schema version, event identifier, site identifier, event type, event timestamp, page URL, referrer where available, and limited client metadata.
- Validate origin/site configuration, payload size, allowed event types, and rate limits.
- Do not treat the public site identifier as an authentication secret.
- Do not accept arbitrary event properties without size, type, and privacy controls.

### Processing and analytics
- Acknowledge accepted events only after the queue handoff succeeds.
- Process events asynchronously.
- Handle redelivery and duplicate events safely.
- Calculate metrics using documented definitions.
- Preserve enough event or aggregate information to support the approved reporting windows and deletion policy.

### Dashboard
- Show summary metrics for a selected site and period.
- Show top pages and referrers.
- Show device and browser categories only when enough reliable information exists.
- Display processing delay and collection status.
- Prevent one customer from querying another customer's analytics.

## 5. Metric definitions required before implementation

Metric names alone are insufficient. The following definitions must be approved and then implemented consistently:

- **Page view:** one accepted page-view event after validation and filtering.
- **Visitor:** a privacy-conscious pseudonymous identifier scoped to a site and a defined expiry window. It is not a verified human identity.
- **Unique visitors:** distinct visitor identifiers in the selected reporting window, with the chosen identity and expiry rules disclosed.
- **Session:** a group of events for a visitor separated by a defined inactivity timeout. The timeout remains an open product decision.
- **Bounce rate:** the proportion of sessions that meet an explicitly defined single-engagement or single-page criterion. The exact definition must be selected before this metric ships.
- **Session duration:** calculated from session event timestamps with explicit treatment of single-event sessions and missing end events.
- **Referrer:** a normalised referring origin or category when the browser supplies it; it may be absent or suppressed.
- **Geography:** approximate location inferred from an IP address only if approved, with minimisation, retention, accuracy caveats, and privacy review. Do not store raw IP addresses by default.

Do not label a metric "real-time" unless its latency is measured and the dashboard communicates its freshness.

## 6. Non-goals for MVP

- Cross-site tracking or identity resolution.
- Tracking sites without an installed authorised integration.
- Session replay, heatmaps, keystroke logging, or form-content capture.
- Advertising network integrations.
- Mobile SDKs.
- Billing and paid plans.
- Multi-region active-active deployment.
- Kubernetes or a microservice fleet.
- Claims of enterprise scale without load-test evidence.

## 7. Product quality requirements

- Numbers must be explainable and reproducible.
- Event loss, duplicates, processing delay, and partial outages must be observable.
- Customer data must be isolated.
- The tracker must be small, asynchronous, and must not materially block page rendering.
- The collection API must fail safely and avoid exposing internal errors or secrets.
- Data collection and retention must be documented for users.

## 8. MVP acceptance criteria

The MVP is not complete until all of the following are demonstrated:

1. A user can register/sign in using the approved authentication flow.
2. User A cannot read, modify, or delete User B's sites or analytics, including by changing identifiers in requests.
3. A user can register a website and obtain a working tracker snippet.
4. The tracker sends a valid page-view event without blocking page rendering.
5. Invalid, oversized, disallowed, or unauthorised events are rejected with documented responses.
6. Accepted events are handed to the queue before the API reports successful acceptance.
7. A worker can process events and safely tolerate redelivery.
8. Dashboard totals match an independently constructed test dataset for the selected metric definitions.
9. Data freshness and collection status are visible.
10. Automated tests, dependency checks, and a reproducible deployment procedure pass.
11. A load-test report records test environment, workload, latency percentiles, throughput, error rate, and resource use. No unmeasured scale claim is made.

## 9. Decisions still requiring owner approval

Authentication model, organisation model, metric definitions, event retention, visitor identity strategy, geography processing, allowed tracker configuration, and the MVP boundary for custom events must be approved before implementation of those areas.