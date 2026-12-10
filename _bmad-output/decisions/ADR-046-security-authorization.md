# ADR-046 — Security and Authorization (D11)

Status: Accepted
Decision owner: Product Owner
Date: 2026-12-10

## Decision

1. Independent authorization module shared by REST and gRPC, with authorized context in Engine Core.
2. Common Principal abstraction distinguishing humans, applications and internal components.
3. Stable internal identity associated with Issuer + Subject.
4. Web authentication through Authorization Code + PKCE with Backend for Frontend.
5. Client Credentials for workers and automated integrations.
6. Short-lived JWTs, local validation and renewal through the IdP.
7. Established .NET libraries with explicit claim and algorithm validation.
8. Continue validating valid tokens with known trusted keys during IdP outages.
9. Granular RBAC and Resource Scoping with deny-by-default.
10. Predefined and custom roles in the MVP.
11. Versioned granular permissions without implicit grants during upgrades.
12. Scopes by tenant, definition, instance, job type and message name.
13. Additive permissions subject to mandatory restrictions, with advanced policies deferred.
14. Shared identity with independent memberships and roles per tenant.
15. Separate platform administration from tenant data access; exceptional access is temporary and auditable.
16. Controlled just-in-time provisioning through invitation or prior authorization; SCIM deferred.
17. Explicit external identity bootstrap through deployment configuration, without default credentials.
18. Bounded versioned local permission cache with TTL and invalidation after changes.
19. Change-driven revocation with maximum TTL and fresh authorization for sensitive operations.
20. Revalidate authorization for all worker mutations; recover affected jobs through lease mechanisms.
21. Revalidate authorization before disclosing persisted idempotent results.
22. RLS on all tenant-owned tables as defense in depth.
23. Transaction-scoped PostgreSQL tenant context, denying access without valid context.
24. Separate database credentials by responsibility and enforce least privilege.
25. Controlled cross-tenant discovery with tenant-contextualized execution.
26. Separate metadata and value permissions, with classification and backend masking.
27. Encryption in transit and at rest in production, secure secrets management, selective field encryption deferred.
28. Persistent append-only audit with transactional consistency for administrative mutations.
29. Explicit tenant suspension modes preserving data and essential operations.
30. OpenTelemetry with controlled cardinality and separation of telemetry from audit.

## Consequences
Preserve tenant isolation, durable execution and current authorization across transports. No automatic global administrator access to tenant business data. Exact permission matrix, token and cache durations, revocation guarantees, RLS policies, privileged discovery contracts, suspension semantics, threat model and SEC acceptance criteria remain pending detailed review and validation. No compliance certification is implied. No implementation, POC, pipeline or benchmark is authorized.
