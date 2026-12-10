# ADR-044 — Message Correlation and Start (D09)

Status: Accepted
Decision owner: Product Owner
Date: 2026-12-10

## Decision

1. Use TenantId + MessageId with support for business identifiers.
2. Deduplicate through command receipts and persistent message identity using versioned canonical SHA-256 equivalence.
3. Separate correlation and process-start operations semantically.
4. Route Message Start explicitly by logical definition identifier and message name.
5. Default to the latest eligible published version, with optional explicit version selection.
6. Business keys are non-unique by default, with configurable uniqueness among active instances of the logical definition.
7. Bind subscriptions to element occurrences; evaluate and persist correlation keys at entry.
8. Use string correlation keys with exact comparison and no implicit normalization.
9. Block ambiguous consumption and preserve positive-TTL messages with operational diagnostics.
10. Allow multiple subscriptions with static and runtime ambiguity detection.
11. Require explicit auditable ambiguity resolution with eligibility revalidation.
12. Allow producer-requested TTL within hierarchical defaults and limits.
13. TTL zero means immediate attempt without buffering and a definitive idempotent outcome.
14. Retain deduplication identity independently throughout the active period and a configurable additional window after termination.
15. Use deterministic FIFO among eligible messages sharing tenant, name and key.
16. Consume message and subscription transactionally with events and critical state.
17. Coordinate transactionally by key with persistent reconciliation; select the mechanism experimentally.
18. Maintain a persistent critical subscription index routing to the owning partition.
19. Use isolated payload context, explicit mappings and result preservation.
20. Use explicit state machines separating message lifecycle and process progression.
21. Invalidate subscriptions transactionally with their BPMN occurrence lifecycle.
22. Return explicit outcomes distinguishing durable acceptance, consumption and progression.
23. Separate identity, payload and critical indexes logically; determine physical schema experimentally.
24. Expire logically by deadline and perform controlled physical cleanup in batches.
25. Apply hierarchical count, volume and rate quotas with explicit rejection.
26. Instrument with OpenTelemetry, controlled cardinality, data protection and authorized investigation in Operate.

## Consequences
Preserve tenant isolation, strict automatic correlation, durable acknowledgement, deterministic replay and explicit mappings. Duplicate publication must not create additional progression within the approved deduplication guarantees. Explicit ambiguity resolution must select only an eligible subscription. Preserve existing accepted messages under quota pressure. Exact TTL and retention values, canonical representation, ordering linearization, version eligibility, uniqueness lifecycle, locking, physical schema, API contracts, operational actions, normative BPMN compatibility and MSG acceptance criteria remain pending detailed review and validation. No implementation, POC, pipeline or benchmark is authorized.
