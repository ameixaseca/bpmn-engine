# ADR-023 — BPMN Error Handling

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Provide an explicit ThrowError operation distinct from technical failure and successful completion. Resolve eligible error handlers by exact code match with catch-all fallback. Create an operational incident for uncaught BPMN errors. Explicitly approved in decision 21/35.

## Consequences
Preserve durable acknowledgment, activation validation and idempotent progression. Handler eligibility must respect BPMN scope. Root Error End Event semantics, normative compatibility of catch-all precedence and unhandled-error incidents, ambiguity validation, incident resolution, API contracts, events and proposed ERR-001–014 requirements remain pending validation. No implementation authorized.
