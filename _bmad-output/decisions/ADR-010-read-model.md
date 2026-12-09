# ADR-010 — Operational Read Model

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt CQRS with asynchronous projections in PostgreSQL, explicitly approved in decision 14/35. Separate operational query models from authoritative execution events. Command acknowledgment does not await operational projections. Execution invariants must not depend solely on eventually consistent operational data.

## Consequences
Operational reads are eventually consistent. Projection catalog, checkpoint implementation, ordering mechanism, resource isolation, lag targets, retention and proposed PRJ-001–010 criteria remain pending validation. Dedicated read infrastructure is not approved by this decision.

Supersedes the pending read model entry in adr-register.md. No implementation authorized.
