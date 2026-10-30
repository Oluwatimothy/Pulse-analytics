# ADR-0008: Use a first-party pseudonymous visitor identifier

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

Pulse needs a repeatable way to distinguish browser visits for unique-visitor reporting. Browser fingerprinting and cross-site identity are disproportionate and invasive for the MVP.

## Decision

- Generate a random UUID visitor identifier in the browser and store it in localStorage under a key scoped to the Pulse site identifier.
- Treat it as a resettable, browser-specific pseudonymous identifier—not a person or verified identity.
- Do not fingerprint browsers or join identities across sites.
- Strip URL query strings and fragments by default; collect only sanitised origin/path.
- Collect referrer origin only.
- Derive coarse browser/device categories from the user-agent transiently and discard the raw value.
- Do not persist raw IP addresses or include geography in MVP.
- Do not collect form values, keystrokes, credentials, or arbitrary DOM content.
- Document that Origin/Referer checks reduce casual misuse but do not authenticate a sender.
- Review consent, disclosure, and privacy obligations for target markets before public launch.

## Consequences

- Visitors who clear storage, use another browser/device, or block storage may be counted as new or unidentifiable.
- Metrics are estimates of browser identifiers, not verified humans.
- Data collection is narrower and less invasive.
- The product must clearly disclose collection behaviour and allow site owners to disable collection.

## Revisit when

A validated product requirement justifies additional data collection and a privacy/security review approves the purpose, minimisation, retention, and user disclosures.
