# ADR-030 — Performance Targets

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt multidimensional performance objectives emphasizing resource efficiency and predictable latency. Use durably committed execution transitions per second as the primary indicator, complemented by other metrics. Reference hardware: 8 vCPU, 32 GB RAM, NVMe, Linux, with Engine and PostgreSQL sharing the same resource budget. Adopt preliminary throughput targets of 1,000 / 5,000 / 10,000 transitions per second (minimum candidate, MVP objective, aspirational target), subject to validation. Consolidate targets progressively through proofs of concept and benchmarks. Conduct reproducible comparative benchmarks without an advance percentage superiority requirement. Explicitly approved in decision 30/35.

## Consequences
Preserve durability, isolation and execution semantics during measurements. Targets are hypotheses, not measured capacity or release guarantees. Exact workload and transition counting definitions, latency targets, simultaneous capacity, operational lag, benchmark methodology and proposed PRF-001–018 requirements remain pending validation. No implementation or benchmark execution authorized.
