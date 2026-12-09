# ADR-028 — Tenant Quotas and Limits

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt configurable hierarchical platform and tenant quotas, Token Bucket rate limiting, work-conserving Weighted Round Robin scheduling, hybrid in-memory counters and persistent controls for durable resources, and adaptive backpressure protecting essential operations. Explicitly approved in decision 27/35.

## Consequences
Preserve per-instance execution serialization, durable acknowledgement and tenant isolation. Exact quotas, weights, burst sizes, admission consistency, essential-operation classification, overload thresholds, distributed coordination and proposed QTA-001–016 requirements remain pending validation. No implementation authorized.
