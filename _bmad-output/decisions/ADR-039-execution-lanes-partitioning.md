# ADR-039 — Execution Lanes, Partitioning and Ownership (D04)

Status: Accepted
Date: 2026-12-10
Decision owner: Product Owner

## Decision
Route instances using a deterministic hash of TenantId + ProcessInstanceId. Use fixed logical partitions independent of nodes, with future repartitioning; 256 partitions are an experimental reference to compare with alternatives. Use sequential asynchronous lanes, evolving toward controlled concurrency. System.Threading.Channels is the preferred candidate, not a final selection. Lane count is configurable with an automatic reference and controlled restart. Bound queues by command count and memory budget, locally and globally. Apply tenant Weighted Round Robin before lanes with reserved capacity for essential operations. Serialize by aggregate without mandatory global ordering. Coordinate persistent ownership through PostgreSQL with one active node in the MVP. Use monotonically increasing epochs with transactional fencing validation. Prepare for future cooperative transfer and expiry-based recovery. Use local PostgreSQL transactions across partitions when required, evolving toward durable coordination. Instrument hotspots from the MVP; dynamic redistribution is future work.

## Consequences
Preserve durable acknowledgement, aggregate revision checks and tenant isolation. Exact hash algorithm, partition count, lane sizing, queue budgets, fairness implementation, fencing protocol, transfer contracts and LAN/PRT/OWN acceptance criteria remain pending validation. Distributed execution is not added to MVP scope. No implementation or POC authorized.
