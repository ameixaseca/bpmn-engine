# ADR-036 — Event Store and Transaction Boundaries (D01)

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Use an independent persistence abstraction and experimentally compare a custom Npgsql event store with Marten. Adopt hybrid aggregate-oriented streams. Use an atomic transaction per command, with future experimental command grouping. Maintain transactional execution-critical derived state and asynchronous operational projections. Use relational metadata plus JSONB as an experimental reference. Batch events within each command in the MVP; cross-command grouping is conditional on evidence.

## Consequences
Event Sourcing remains authoritative. Final library selection, physical schema, aggregate identities, transaction contracts and experimental thresholds remain pending. D01 is accepted at the design-strategy level; experimental selection remains open. No implementation or POC authorized.
