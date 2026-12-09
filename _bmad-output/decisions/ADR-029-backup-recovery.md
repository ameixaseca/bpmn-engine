# ADR-029 — Backup and Recovery

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Use logical backups for simple installations and physical backups with WAL archiving and PITR for production. Adopt incremental Event Sourcing recovery with asynchronous projection rebuilding. Support full-platform restoration in the MVP and selective tenant recovery in the future. Use native and established PostgreSQL tooling. Establish preliminary RPO/RTO targets by deployment profile, subsequently validated through recovery tests. Address external effects through recovery mode, idempotency and operational reconciliation. Explicitly approved in decision 29/35.

## Consequences
Preserve execution dependencies and distinguish local durable acknowledgement from disaster recovery guarantees. Exact RPO/RTO values, backup schedules, tooling selection, restore procedures, fencing, reconciliation contracts, privacy and legal hold handling, and proposed BKR-001–016 requirements remain pending validation. No implementation or infrastructure provisioning authorized.
