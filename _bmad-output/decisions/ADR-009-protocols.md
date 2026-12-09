# ADR-009 — Protocols

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt REST and gRPC, explicitly approved in decision 10/35. Both must preserve the approved execution and durable acknowledgment semantics.

## Consequences
Maintain consistent application semantics across transports. Operation allocation, endpoint contracts, streaming versus polling, authentication, SDK details and versioning policy remain pending approval. No comparative benchmark has been performed.

Supersedes the pending protocol entry in adr-register.md. No implementation authorized.
