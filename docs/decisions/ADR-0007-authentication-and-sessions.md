# ADR-0007: Use Spring Security with server-side sessions

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

The initial dashboard is a browser application served alongside a same-origin or controlled-origin backend. Browser-stored bearer tokens introduce additional exposure and lifecycle concerns. The first release does not need a distributed identity platform or stateless cross-service authentication.

## Decision

Use email/password authentication with Spring Security and opaque server-side sessions.

- Hash passwords with Argon2id using a maintained implementation and reviewed parameters.
- Persist sessions through JDBC/PostgreSQL for the first release.
- Deliver the session identifier using a Secure, HttpOnly, SameSite cookie in production.
- Enable CSRF protection for cookie-authenticated state-changing requests.
- Rotate session identifiers after authentication and invalidate them on logout.
- Implement email verification and secure password reset before public beta.
- Use Mailpit for local email-flow testing. Select a production email provider before public launch.
- Add rate limiting and abuse protection to authentication endpoints.

Do not store bearer access or refresh tokens in localStorage. Do not add Redis solely for session storage.

## Consequences

- Browser JavaScript cannot read the session cookie.
- CSRF protection and cookie configuration must be correct.
- JDBC session persistence adds database reads/writes but avoids another infrastructure dependency.
- If the API and dashboard later become cross-site or mobile clients are added, authentication architecture can be revisited with explicit threat modelling.

## Revisit when

There is a concrete requirement for third-party identity federation, mobile clients, independently deployed services with different trust boundaries, or a managed identity provider that materially improves security/operations.
