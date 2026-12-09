# ADR-006 — Tenant Storage

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Use a shared PostgreSQL database and shared schema in the MVP, with evolution toward a hybrid storage model. Enforce tenant isolation through application-level controls, composite keys and PostgreSQL Row-Level Security (RLS). Explicitly approved in decision 24/35.

## Consequences
Tenant-owned data must remain isolated across execution, persistence and operational queries. RLS complements rather than replaces application authorization. Physical keys, policies, privileged internal roles, connection context, storage routing, migration procedures, performance validation and proposed TEN-001–014 requirements remain pending. Supersedes the pending tenant storage entry in adr-register.md. No implementation authorized.
