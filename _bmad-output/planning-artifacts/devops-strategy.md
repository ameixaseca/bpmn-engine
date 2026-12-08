# DevOps Strategy
Status: proposed v0.1 | FR-037–039, NFR-009/016/020
## Deployment
Candidate Docker Compose for local/self-hosted MVP: engine/API, UI, PostgreSQL, optional telemetry. One active engine replica; no HA promise. Document supported versions, resource requirements after benchmarks, persistent volumes, credentials, TLS and health checks. SaaS later: managed storage, tenant quotas, backups, isolation and operational controls.
## Delivery plan (not implemented)
CI stages restore/build, unit tests, integration tests, BPMN conformance, security/dependency scan, container build, SBOM, artifact signing and release checks. Pin dependencies and images; protected release tags and review. No workflow files created in planning.
## Operations
Readiness checks storage and ownership; liveness detects process failure without restart loops. Graceful shutdown stops intake, drains bounded work, preserves durable pending commands. Metrics for throughput, latency, queue depth, timer lag, leases, DB, CPU/GC; alerts based on baseline TBD.
## Data lifecycle
Versioned migrations with compatibility checks, backup before destructive changes, restore drills, documented rollback/forward-fix strategy. Backup consistency and RPO/RTO measured, not promised. Upgrade tests include active instances and definition compatibility.
## Runbooks
Engine restart, storage outage, backlog, timer lag, worker failures, tenant abuse, credential rotation, restore, incident escalation. Document ownership and escalation before production.
## Gates
Clean installation and sample process; restart recovery; backup restore; release provenance; security review. No infrastructure provisioned.
