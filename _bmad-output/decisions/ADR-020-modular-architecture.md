# ADR-020 — Modular Architecture

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt a modular monolith with an independent Engine Core, explicitly approved in decision 05/35. Preserve the previously approved single-active-node constraint and future distributed evolution objective.

## Consequences
Engine Core remains independent of web frameworks and concrete persistence technologies. Module boundaries and explicit contracts support future extraction. Exact project layout, transaction boundaries, persistence, concurrency, DDD, CQRS and other patterns remain pending approval. Horizontal scalability is not established by this decision alone.

No implementation authorized.
