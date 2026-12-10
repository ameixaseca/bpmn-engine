# ADR-043 — Job Lifecycle and Recovery (D08)

Status: Accepted
Decision owner: Product Owner
Date: 2026-12-10

## Decision

1. Use explicit state machines separating logical jobs from activations.
2. Use stable JobId, unique ActivationId and monotonic activation sequence.
3. Configure lease duration by job type, allowing worker requests within hierarchical limits.
4. Provide explicit renewal with optional automatic SDK management.
5. Expire leases by deadline with transactional validation.
6. Validate activation identity and generation for mutation commands.
7. Use notification-driven long polling with persistent revalidation and safety polling.
8. Support worker-requested bounded batches with individual durable activation confirmation.
9. Provide SDK concurrency control, bounded prefetch and backpressure.
10. Use approximate FIFO per tenant and job type with fairness and quotas.
11. Resolve retry policies hierarchically across platform, tenant, definition and activity; persist the effective policy.
12. Configure retry parameters within hierarchical limits, defaulting to exponential backoff with jitter.
13. Distinguish recoverable and permanent technical failures explicitly.
14. Maintain independent persistent and reconstructible counters.
15. Contain lease expirations through independent configurable backoff and limits, evolving toward adaptive containment.
16. Address systemic failures through backpressure, jitter and tenant fairness, evolving toward adaptive control.
17. Use individual renewals in the MVP; batching depends on benchmark evidence.
18. Return explicit completion outcomes distinguishing normal completion from durable result preservation with an incident.
19. Expose stable logical work identity through the SDK and document external idempotency guarantees and limitations.
20. Support configurable graceful drain and explicit release of demonstrably unstarted work.
21. Require explicit authorized and auditable incident interventions with state validation.
22. Maintain transactional critical indexes, batch queries and notifications as an optimization for persistence and recovery.
23. Instrument through OpenTelemetry with controlled cardinality and data protection.

## Consequences
Preserve at-least-once delivery, durable acknowledgement, command idempotency, isolated scopes and preserved worker results. Only explicit technical failures consume technical retry attempts; lease expiration containment remains separate. Persist actual retry scheduling decisions for deterministic replay. External effects are not guaranteed exactly once. Exact state transitions, numerical defaults, clock and validation linearization rules, activation receipt behavior, API contracts, incident actions and JOB acceptance criteria remain pending detailed review and experimental validation. No implementation, POC, pipeline or benchmark is authorized by this decision.
