# ADR-016 — Database

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt PostgreSQL as the database for the platform, explicitly approved in decision 07/35, in conjunction with Event Sourcing (ADR-002).

## Consequences
The event store must support durable atomic append, stream revision checks and recovery. Event store implementation (custom or library), PostgreSQL version, stream boundaries, snapshots, projection consistency, physical schema, partitioning and performance targets remain pending approval. No benchmark results are claimed.

This ADR supersedes the pending database entry in adr-register.md. Draft architecture and technical research require reconciliation with accepted ADRs. No implementation authorized.
