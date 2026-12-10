# ADR-038 — Snapshots, Replay and Execution Indexes (D03)

Status: Accepted
Date: 2026-12-10
Decision owner: Product Owner

## Decision
Use event-count-based snapshot policy with adaptive evolution. Generate snapshots asynchronously, with future generation on aggregate eviction. Snapshots are disposable and rebuildable; migration is an optional future optimization. Replay deterministically applies events without side effects. Use a bounded aggregate cache with on-demand loading. Update execution-critical indexes transactionally and rebuild them under controlled conditions. Maintain independent checkpoints per projection, evolving toward partition-specific checkpoints. Rebuild critical indexes offline and operational projections using shadow rebuild. Recover incrementally on demand and resume projections asynchronously. Retain a configurable bounded number of recent snapshots per stream.

## Consequences
Events remain authoritative; recovery must preserve durable complementary records and must not enable execution against unverified critical indexes. Exact snapshot thresholds, formats, cache eviction, checkpoint ordering mechanism, rebuild procedures and SNP/RPL/IDX/CAC acceptance criteria remain pending validation. No implementation or POC authorized.
