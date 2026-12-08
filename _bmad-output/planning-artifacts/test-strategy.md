# Test Strategy
Status: proposed v0.1 | BMAD QA | PRD FR/NFR and INV-001–012
## Layers
Pure transition unit tests; property-based invariant tests; BPMN fixture conformance; real database integration; API/SDK contract tests; UI end-to-end and accessibility; fault injection; security and performance tests. Candidate xUnit/Testcontainers/BenchmarkDotNet/k6; tools not approved.
## Traceability
Each FR has acceptance test ID AT-FR-nnn; each NFR verification VT-NFR-nnn; each invariant INV test suite. Stories link requirements and fixtures. CI fails on correctness/security regressions; performance thresholds established after baseline.
## Critical cases
Duplicate completion, stale lease, parallel join duplicate, cancellation vs job/timer, message correlation race and early delivery, crash before/after commit and before ACK, restart overdue timer, new definition with old active instance, cross-tenant IDs, storage unavailable, overload, query contention. Assert durable state and journal consistency, not just HTTP status.
## Performance
BM-001–010 as PRD. Warmup, repeated runs, fixed hardware/software, payload and worker counts, durability settings, p50/p95/p99, throughput, errors, CPU/memory/GC/storage, backlog and recovery. Compare equivalent guarantees; publish raw results and harness. Test steady state, burst, soak and noisy tenant. Targets TBD.
## Release gates
All mandatory FRs and invariants pass; no unresolved critical security defects; documented supported BPMN; recovery/restore demonstrated; performance targets approved; accessibility review; known limitations accepted. No tests executed yet.
