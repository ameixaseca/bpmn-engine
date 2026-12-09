# Test Strategy
Status: proposed v0.1 | BMAD QA | PRD FR/NFR and INV-001–012
## Layers
Pure transition unit tests; property-based invariant tests; BPMN fixture conformance; real database integration; API/SDK contract tests; UI end-to-end and accessibility; fault injection; security and performance tests. BenchmarkDotNet, k6 and specialized .NET harness approved; xUnit/Testcontainers remain candidates.
## Traceability
Each FR has acceptance test ID AT-FR-nnn; each NFR verification VT-NFR-nnn; each invariant INV test suite. Stories link requirements and fixtures. CI fails on correctness/security regressions; performance thresholds established after baseline.
## Critical cases
Duplicate completion, stale lease, parallel join duplicate, cancellation vs job/timer, message correlation race and early delivery, crash before/after commit and before ACK, restart overdue timer, new definition with old active instance, cross-tenant IDs, storage unavailable, overload, query contention. Assert authoritative events and derived state consistency, not just HTTP status.
## Performance
BM-001–010 as PRD. Warmup, repeated runs, fixed hardware/software, payload and worker counts, durability settings, p50/p95/p99, throughput, errors, CPU/memory/GC/storage, backlog and recovery. Compare equivalent guarantees; publish raw results and harness. Test steady state, burst, soak and noisy tenant. Reference 8 vCPU/32 GB/NVMe/Linux shared by engine and PostgreSQL; preliminary 1k/5k/10k durable transitions/s, not measured. Open Loop primary, Closed Loop complementary; versioned isolated/mixed workloads, baselines and empirical regression thresholds; PR/nightly/weekly/release automation planned, public methodology/results/raw data.
## Release gates
All mandatory FRs and invariants pass; no unresolved critical security defects; documented supported BPMN; recovery/restore demonstrated; performance targets approved; accessibility review; known limitations accepted. Eliminatory security/integrity/durability gates; behavior/invariants primary, coverage complementary; resilience and >=24h soak; external beta, weighted scorecard and explicit PO release approval. Exact thresholds pending. No tests executed yet.

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
