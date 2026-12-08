# Architecture Decision Register

Status: Pending Approval. No option is selected. Strategic constraints already approved in Domain Research remain binding. Technical Research recommendations are not approvals.

## ADR-001 — Runtime

Status: Pending Approval

Options: .NET 10 LTS; outra versão .NET suportada.

Evaluation criteria: Support lifecycle, dependencies, deployment and benchmark compatibility.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-002 — Persistence

Status: Pending Approval

Options: Transactional current state; hybrid state+journal; event sourcing; command log.

Evaluation criteria: Atomicity, recovery, write amplification, operational complexity.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-003 — Concurrency

Status: Pending Approval

Options: Execution lanes; actor model; database-controlled concurrency.

Evaluation criteria: Instance serialization, fairness, contention, recovery.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-004 — Durability

Status: Pending Approval

Options: Synchronous commit acknowledgment; durable asynchronous acceptance; combined contracts.

Evaluation criteria: Failure model, duplicate commands, ACK semantics.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-005 — Job delivery

Status: Pending Approval

Options: At-least-once with leases; explicit acknowledgment alternatives.

Evaluation criteria: Stale activation fencing, retries, external idempotency.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-006 — Tenant storage

Status: Pending Approval

Options: Shared schema; schema per tenant; database per tenant.

Evaluation criteria: Isolation, cost, migrations, noisy neighbors.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-007 — Expressions

Status: Pending Approval

Options: FEEL subset; restricted custom DSL; existing safe evaluator.

Evaluation criteria: BPMN interoperability, determinism, security.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-008 — BPMN representation

Status: Pending Approval

Options: Compiled immutable graph; interpreted XML; intermediate representation.

Evaluation criteria: Validation, performance, version compatibility.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-009 — Protocols

Status: Pending Approval

Options: REST; gRPC; REST plus gRPC.

Evaluation criteria: Worker throughput, interoperability, operational complexity.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-010 — Operational read model

Status: Pending Approval

Options: Shared transactional queries; asynchronous projections; separate read store.

Evaluation criteria: Freshness, isolation, retention, cost.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-011 — Timers

Status: Pending Approval

Options: Indexed persistent polling; durable scheduler; hybrid scheduling.

Evaluation criteria: Recovery, timer lag, recurrence and race handling.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-012 — Messages

Status: Pending Approval

Options: Persistent TTL buffer; subscription-only correlation; configurable policy.

Evaluation criteria: Early arrival, deduplication, cardinality, version selection.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-013 — License

Status: Pending Approval

Options: Apache 2.0; MIT; AGPL 3.0.

Evaluation criteria: Adoption, patent grant, reciprocity, dependency compatibility.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-014 — Distribution

Status: Pending Approval

Options: Single active node with future partitioning; alternative migration strategies.

Evaluation criteria: Approved single-node constraint; future fencing, routing and failover.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-015 — Modeler

Status: Pending Approval

Options: bpmn-js; custom editor; alternative BPMN library.

Evaluation criteria: License, accessibility, fidelity, maintenance.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-016 — Database

Status: Pending Approval

Options: PostgreSQL; SQL Server; other transactional storage.

Evaluation criteria: Durability, locking, licensing, throughput.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

## ADR-017 — Deployment

Status: Pending Approval

Options: Docker Compose; native packages; Kubernetes optional.

Evaluation criteria: Installation simplicity, support, operational burden.

Evidence required: compare alternatives against PRD and domain invariants; document tradeoffs and relevant POC results where necessary.

Decision: TBD — Product Owner approval required.

No implementation is authorized. Individual ADRs may be expanded after review; this register is not a set of accepted decisions.
