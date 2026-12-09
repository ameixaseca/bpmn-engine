# ADR-027 — Data Retention

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt configurable retention with controlled deletion in the MVP and evolution toward tiered storage. Configure retention at platform and tenant levels in the MVP, with process-level policies in the future. Preserve active streams and delete terminated streams after their retention period, subject to legal hold. Adopt data minimization, external references and controlled whole-instance deletion. Support legal hold from the MVP. Explicitly approved in decision 26/35.

## Consequences
Retention must preserve execution and recovery dependencies, respect legal holds and coordinate deletion of related derived data. Exact retention periods, eligibility rules, legal hold authorization and lifecycle, purge implementation, selective personal-data erasure, backup handling, archive infrastructure and proposed RTN-001–016 requirements remain pending validation. This decision does not establish regulatory compliance. No implementation authorized.
