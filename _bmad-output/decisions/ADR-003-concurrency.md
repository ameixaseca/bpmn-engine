# ADR-003 — Concurrency

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt execution lanes plus optimistic concurrency, explicitly approved in decision 08/35. Serialize state mutations per process instance through lane routing; independent instances and external worker activities may execute concurrently. Event Store appends must enforce expected stream revisions. Conflicting commands must be re-evaluated against current state before any retry.

## Consequences
In-memory scheduling alone is not a persistence consistency guarantee. Lane count, queue capacity, routing implementation, stream boundaries, fairness, retry policies and distributed ownership remain pending approval. Validate contention, head-of-line blocking and recovery in future authorized POCs.

Supersedes the pending concurrency entry in adr-register.md. No implementation authorized.
