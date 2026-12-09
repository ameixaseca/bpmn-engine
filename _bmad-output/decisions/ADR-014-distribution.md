# ADR-014 — Distributed Evolution

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt logical partitioning with exclusive ownership as the distributed evolution strategy, explicitly approved in decision 15/35. Retain the single-node MVP. Logical partitions are distinct from local execution lanes; future distributed ownership must prevent stale owners from committing writes.

## Consequences
Partition count, routing keys, coordination and fencing implementation, rebalancing, cross-partition correlation, replication, physical storage and proposed DST-001–010 requirements remain pending validation. No distributed deployment or performance guarantee is implied.

Supersedes the pending distribution entry in adr-register.md. No implementation authorized.
