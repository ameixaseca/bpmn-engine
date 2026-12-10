# ADR-045 — Timer Scheduling and Recovery (D10)

Status: Accepted
Decision owner: Product Owner
Date: 2026-12-10

## Decision

1. Support timeDuration and timeDate in the MVP, preparing for timeCycle.
2. Evaluate expressions once at occurrence entry and persist results and deadlines.
3. Use PostgreSQL as authoritative time reference and local monotonic clocks for waiting.
4. Represent instants in UTC, preserving FEEL types and explicit timezone handling.
5. Use independent TimerId per occurrence with persistent generation.
6. Use persistent scheduling with indexed batch queries, evolving toward lookahead.
7. Use adaptive polling with notifications and periodic safety queries.
8. Consider a priority queue bounded by count and memory for future lookahead.
9. Maintain transactional critical indexes; determine physical structure experimentally.
10. Allow repeated discovery with idempotent firing and aggregate serialization.
11. Resolve Timer Boundary races by commit order, preserving approved semantics.
12. Make past deadlines immediately eligible while preserving the original deadline.
13. Recover all overdue timers that remain valid, with backpressure and fairness.
14. Use configurable backlog recovery budgets, utilizing idle capacity and evolving toward adaptive control.
15. Prioritize earliest deadline within each tenant combined with Weighted Round Robin.
16. Prepare explicit recurrence recovery policies, with catch-up as the initial reference.
17. Use fixed rate as the future reference for calendar recurrence.
18. Invalidate timers transactionally with BPMN occurrence lifecycle.
19. Keep timers immutable in the MVP; explicit auditable rescheduling is future work.
20. Share temporal discovery and dispatch infrastructure while preserving category-specific semantics.
21. Measure timer lag and validate objectives experimentally without hard real-time guarantees.
22. Apply configurable hierarchical quotas with persistent control of durable resources.
23. Instrument with OpenTelemetry lag histograms, controlled cardinality and investigation in Operate.

## Consequences
Preserve durable acknowledgement, deterministic replay, tenant isolation and transactional critical state. Timer eligibility does not itself interrupt an activity; a committed transition does. Lease and message expiry retain their independent deadline semantics. Future recurrence and lookahead do not expand MVP scope. Exact polling intervals, batch sizes, clock linearization, calendar and timezone rules, quota admission, physical indexes, lag targets, normative BPMN compatibility and TMR acceptance criteria remain pending review and experimental validation. No implementation, POC, pipeline or benchmark is authorized.
