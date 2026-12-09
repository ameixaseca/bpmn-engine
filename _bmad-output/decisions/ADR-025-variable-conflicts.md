# ADR-025 — Parallel Variable Conflicts

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Combine static validation with optimistic conflict detection at individual variable granularity. Preserve the activity result and create an operational incident for unresolved conflicts. Explicitly approved in decision 23/35.

## Consequences
Avoid silent conflicting overwrites and preserve worker results without automatically repeating external effects. Complements ADR-024 and ADR-003. Revision capture timing, static analysis coverage, mapping atomicity, incident resolution contracts, merge policies and proposed CON-001–012 requirements remain pending validation. No implementation authorized.
