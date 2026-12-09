# ADR-002 — Persistence

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt Event Sourcing, explicitly approved in decision 06/35. Persisted domain events are the authoritative source of execution state; materialized state is derived from them.

## Consequences
Design recovery, replay, event evolution, atomic event append and concurrency controls around domain invariants. Replay must not repeat external side effects. Snapshot policy, event store technology, stream boundaries, projection consistency, outbox, retention and performance targets remain pending approval.

## Supersession and follow-up
This ADR supersedes the pending persistence register entry and the hybrid transactional recommendation in Technical Research and Architecture. Those draft documents require reconciliation; no other technical decision is implied. Validate recovery, concurrency and performance through future authorized POCs.

No implementation authorized.
