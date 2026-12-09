# DevOps Strategy
Status: proposed v0.1 | FR-037–039, NFR-009/016/020
## Deployment
Approved OCI/Compose, GHCR, required PostgreSQL and external IdP (Keycloak reference), optional observability infrastructure. Hybrid files/environment/external secrets/database operational configuration; exact precedence pending. One active engine replica; no HA promise. Document supported versions, resource requirements after benchmarks, persistent volumes, credentials, TLS and health checks. SaaS later: managed storage, tenant quotas, backups, isolation and operational controls.
## Delivery plan (not implemented)
CI stages restore/build, unit tests, integration tests, BPMN conformance, security/dependency scan, container build, SBOM, artifact signing and release checks. Pin dependencies and images; protected release tags and review. No workflow files created in planning.
## Operations
Readiness checks storage and ownership; liveness detects process failure without restart loops. Graceful shutdown stops intake, drains bounded work, preserves durable pending commands. Metrics for throughput, latency, queue depth, timer lag, leases, DB, CPU/GC; alerts based on baseline TBD.
## Data lifecycle
Independent versioned migrations; stop-and-upgrade, Expand and Contract, future rolling upgrades. Prefer roll-forward; rollback only with proven compatibility. Logical backups for simple installations, physical/WAL/PITR for production; full restore MVP, selective tenant future. Incremental event recovery and async projection rebuild; recovery mode, idempotency and external reconciliation. Profile RPO/RTO values pending. Upgrade tests include active instances and definition compatibility.
## Runbooks
Engine restart, storage outage, backlog, timer lag, worker failures, tenant abuse, credential rotation, restore, incident escalation. Document ownership and escalation before production.
## Gates
Clean installation and sample process; restart recovery; backup restore; release provenance; security review. Release stages Alpha/Beta/RC/GA, explicit PO approval, external beta and 24h minimum soak test for stable release (ADR-035). No infrastructure provisioned.

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
