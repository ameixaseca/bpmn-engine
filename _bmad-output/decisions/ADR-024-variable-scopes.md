# ADR-024 — Variable Scopes

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt completely isolated variable scopes, local writes with explicit propagation through output mapping, and granular events with materialized state per scope. Explicitly approved in decision 22/35.

## Consequences
Activities do not implicitly inherit or mutate ancestor variables; cross-scope data transfer requires explicit mappings. Events remain authoritative and materialized scope state is derived. The previous hierarchical visibility recommendation is superseded. Input/output mapping is necessary to support this model; its precise MVP scope must be reconciled with the PRD and BPMN scope. Mapping syntax, evaluation timing, types, limits, lifecycle, parallel output conflicts, storage schema and proposed VAR requirements remain pending validation. No implementation authorized.
