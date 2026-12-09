# ADR-026 — Authentication and Authorization

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Use external OIDC/OAuth 2.0 with Keycloak as the reference self-hosted provider. Adopt RBAC with resource scoping, external identity with internal authorization, and local JWT validation with controlled permission caching. Explicitly approved in decision 25/35.

## Consequences
Keep provider independence and enforce authorized tenant context consistently across REST and gRPC. Permission caching must account for revocation. Exact roles, scopes, token flows, cache invalidation and revocation bounds, administrator bootstrap, provider compatibility and proposed SEC-001–016 requirements remain pending validation. No implementation authorized.
