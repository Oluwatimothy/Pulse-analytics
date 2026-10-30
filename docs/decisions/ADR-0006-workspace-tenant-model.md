# ADR-0006: Use workspaces as the tenant boundary

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

Pulse is a SaaS product. Modelling ownership only as a direct user-to-website relationship makes future team access and workspace-level settings harder to introduce and can spread user ownership assumptions through the data model.

## Decision

Use Workspace as the tenant boundary from the first schema.

- Account represents a login identity.
- Workspace owns website properties and analytics.
- Account-to-workspace access is represented by WorkspaceMembership.
- Registration creates a personal workspace and an OWNER membership.
- The MVP supports the personal workspace only. Invitation flows and team administration are deferred.
- All tenant-owned records are reached through a website/workspace relationship and every access is authorised server-side.

## Consequences

- The schema supports future teams without changing the ownership model of every customer record.
- There is modest initial schema and authorisation complexity.
- The application must never infer workspace access from a client-supplied workspace ID alone.
- Cross-workspace access tests are mandatory.

## Revisit when

The product needs organisation hierarchies, multiple workspaces per account, or finer-grained roles beyond the initial OWNER/MEMBER model.
