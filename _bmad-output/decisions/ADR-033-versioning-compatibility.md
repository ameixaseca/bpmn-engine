# ADR-033 — Versioning and Compatibility

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt Semantic Versioning with independently versioned contracts. Pin instances permanently to their published definition in the MVP, with explicit migration in the future. Use immutable versioned events, upcasting and historical handlers when necessary. Version execution and FEEL semantics per published definition. Version REST by path, gRPC by package and SDK independently. Support current and previous stable contract versions with documented deprecation. Adopt stop-and-upgrade in the MVP, Expand and Contract, and future rolling upgrades. Prefer roll-forward and permit rollback only when compatibility is established. Explicitly approved in decision 33/35.

## Consequences
Preserve replay and execution semantics for retained streams. Exact support windows, compatibility matrices, migration procedures, exception policies, event schemas and proposed VER-001–018 and CMP-001–014 requirements remain pending validation. No implementation authorized.
