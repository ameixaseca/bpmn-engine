# ADR-005 — Job Delivery and Activation

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Use long polling in the MVP and evolve to gRPC streaming later. Adopt at-least-once delivery with activation leases and idempotent completion, explicitly approved in decision 16/35.

## Consequences
Persist activation state before delivery, reject obsolete activation completions, and prevent duplicate process progression. Confirm successful completion only after durable commit. External side effects are not guaranteed exactly once. Redelivery is subject to cancellation and retry policy. Lease duration, renewal, retry accounting, batching, transport allocation, streaming milestones, and proposed JOB-001–014 details remain pending validation.

Supersedes the pending job delivery entry in adr-register.md. No implementation authorized.
