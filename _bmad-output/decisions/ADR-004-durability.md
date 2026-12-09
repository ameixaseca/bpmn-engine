# ADR-004 — Durability

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Use synchronous acknowledgment after durable persistence, explicitly approved in decision 09/35. Report command execution success only after the corresponding event append has durably committed. Internal processing may remain asynchronous. In-memory queues do not constitute durable acceptance.

## Consequences
A response lost after commit creates an ambiguous outcome for the caller; duplicate commands must not cause duplicate progression. Durability is distinct from availability and external exactly-once effects. Detailed DUR-001–007 verification criteria, idempotency mechanism, PostgreSQL durability settings, snapshots, RPO/RTO and replication remain pending validation. No benchmarks or recovery tests performed.

Supersedes the pending durability entry in adr-register.md. No implementation authorized.
