# ADR-011 — Timer Execution

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt a persistent scheduler with later evolution to an in-memory lookahead window. Execute all overdue, still-valid timers after recovery. Resolve races between interrupting timers and job completion by the first valid committed transition. Explicitly approved in decision 20/35.

## Consequences
Memory is an optimization, not the authoritative timer store. A job may complete after its nominal deadline if the timer has not yet committed. Revalidate timer eligibility before firing and preserve recorded deadlines during replay. Polling interval, precision targets, clock handling, recurrence, batching, physical indexes and proposed TMR-001–014 requirements remain pending validation.

Supersedes the pending timer entry in adr-register.md. No implementation authorized.
