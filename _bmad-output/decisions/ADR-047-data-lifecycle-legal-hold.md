# ADR-047 — Data Lifecycle and Legal Hold (D12)

Status: Accepted
Decision owner: Product Owner
Date: 2026-12-10

## Decision

1. Independent retention policies by category, preserving dependencies.
2. Explicit lifecycle with derived eligibility and persistent purge control.
3. Platform and tenant policies with configurable bounds; definition-level policies deferred.
4. Configurable category defaults determined after operational and legal assessment.
5. Retention starts at definitive closure, with category-specific milestones.
6. Versioned policies, prospective by default, with explicit auditable retroactive application.
7. Preserve active streams in full; purge eligible closed streams in full.
8. Coordinate aggregate deletion while independently retaining required records.
9. Delete BPMN definitions only after deactivation and absence of relevant dependencies.
10. Persistent asynchronous idempotent retention service with batch processing.
11. Atomic logical isolation followed by recoverable incremental physical deletion.
12. Coordinate projection deletion using minimal persistent markers to prevent reappearance.
13. Independent persistent legal hold resource with identity, justification and history.
14. Legal hold scopes: tenant, logical definition and instance, propagating to relevant dependencies.
15. Independent overlapping holds with individual release.
16. Specific segregated permissions and justified auditable release.
17. Preserve original retention deadline with configurable grace period after release.
18. Transactional coordination between legal hold and irreversible purge initiation.
19. Prioritize data minimization and external references.
20. Controlled whole-aggregate deletion in MVP; evaluate crypto-shredding and selective mechanisms later.
21. Explicit asynchronous tenant deletion with suspension, grace period and dependency and legal hold checks.
22. Immutable backups during retention, encryption, restricted access and controlled expiry.
23. Durable deletion and legal hold register recoverable independently of the primary restore point, reconciled before resuming operations.
24. Minimized persistent audit with independent retention and no deleted payloads.
25. Bounded batches, configurable resource budgets and adaptive backpressure.
26. Indexed batch deletion as reference, with experimental partitioning evaluation.
27. Prepare for future warm and cold storage without requiring them in MVP.
28. Administrative interface for policies, deletion impact and legal holds.
29. OpenTelemetry with controlled cardinality, storage estimates and alerts.

## Consequences
Preserve execution and recovery dependencies, tenant isolation, immutable event history while retained, and approved idempotency windows. Legal holds prevent irreversible deletion when established before its authorization; already destroyed data cannot be guaranteed recoverable. Restore must remain controlled if reconciliation evidence is unavailable. Selective erasure of personal data within active streams is not guaranteed. Exact retention and grace periods, policy migration rules, purge fencing, dependency catalog, physical schema, marker lifetime, independent register durability and recovery topology (D17), legal assessment and RTN acceptance criteria remain pending. No compliance certification is implied. No implementation, POC, pipeline or benchmark is authorized.
