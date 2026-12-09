# ADR-031 — Benchmark Strategy

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt microbenchmarks, component, end-to-end and resilience benchmarks. Use versioned isolated processes and configurable reproducible mixed workloads. Use Open Loop as the primary load generation model and Closed Loop as a complement. Adopt BenchmarkDotNet, k6 and a specialized .NET harness. Progressively automate benchmarks for pull requests, nightly, weekly and release runs. Use versioned baselines and empirically calibrated regression thresholds. Publish methodology, results and raw data. Explicitly approved in decision 31/35.

## Consequences
Preserve durability, tenant isolation and execution invariants in benchmarks. Public results must exclude secrets and personal data. Exact scenario catalog, workload distributions, durations, tool versions, infrastructure, statistical methods, regression thresholds and proposed BMK-001–018 requirements remain pending validation. No implementation, pipeline or benchmark execution authorized.
