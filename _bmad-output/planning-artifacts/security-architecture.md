# Security Architecture
Status: proposed v0.1 | FR-032–036, NFR-003/004/014/019
## Threat model
Assets: definitions, runtime variables, credentials, jobs, audit and backups. Boundaries: browser/API, worker/API, engine/storage, telemetry, tenant separation. Threats: IDOR, forged tenant, stolen credentials, XML XXE, expression injection, replay, privilege escalation, noisy neighbor, sensitive logs, dependency compromise.
## Controls
External OIDC/OAuth2 approved; Keycloak reference; local JWT validation and controlled permission cache; validate issuer/audience/expiry; separate user and worker identities, scoped permissions and short-lived credentials. Tenant context from authorization; shared schema, composite tenant keys and mandatory RLS defense in depth; no unscoped repository methods. Deny by default. RBAC + resource scoping, external identity and internal authorization. Candidate roles: admin, publisher, operator, observer, worker, service client. Separate variable read and mutation permissions.
TLS production, secrets external to source, rotation, encrypted backups/storage per deployment policy. Secure XML parser disables DTD/external entities; expression evaluator sandboxed and bounded. Validate sizes, quotas, rate limits, pagination. Audit actor/tenant/action/target/outcome; protect audit integrity. Redact variables and tokens in telemetry; avoid sensitive payloads by default.
## Verification
Cross-tenant negative tests for every resource and worker command; auth matrix, stale token, replay, malicious XML, expression abuse, oversized requests, secret scanning, dependency/SBOM review. Incident response: revoke credentials, isolate tenant, preserve audit, assess impact and recover.
## Open decisions
RLS policies, role matrix, revocation bounds, retention periods, legal hold lifecycle, encryption/key management and threat-model review. ADR-027 requires platform/tenant retention, active-stream preservation, controlled whole-instance deletion, minimization and legal hold; ADR-028 requires hierarchical quotas, Token Bucket, work-conserving WRR, hybrid counters and adaptive backpressure. No security certification or penetration test performed.

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
