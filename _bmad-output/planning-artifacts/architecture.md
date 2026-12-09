# Architecture
Status: reconciled strategic baseline v0.2 | detailed design pending PO review
## Constraints
Own .NET engine, React, BPMN L1/L2, one active engine node, logical tenants, self-hosted and SaaS goals. FR/NFR and INV-001–012 govern design.
## Conceptual topology
React Modeler/Operate → authenticated ASP.NET Core API → command dispatcher → execution core → PostgreSQL. External workers use public API, never database. Background schedulers handle timers, lease expiry and durable pending commands. Operational read module uses bounded queries. Modular monolith initially; separate deployable UI optional.
## Modules and boundaries
Definitions compiler validates XML and creates immutable graph; execution core is pure transition logic over state and commands; persistence owns transactions; jobs/timers/messages expose domain operations; API handles identity and validation; read model never mutates execution. Dependency direction inward; no UI or transport dependency in core.
## Transaction model
Event Sourcing is authoritative; derived runtime state and critical indexes must preserve atomic execution invariants. Expected stream revision and durable event append precede success ACK. Replay never repeats external effects. CQRS projections are asynchronous and do not gate ACK. Exact stream/transaction boundaries, deduplication and outbox design remain open.
## Data model
Tenant-scoped composite keys for definition/version, instance, element occurrence, job/activation, timer, subscription, message, command receipt, incident, journal, outbox and audit. Index eligible jobs by tenant/type/availability; timers by due time; subscriptions by tenant/name/correlation; history by instance/sequence. No orphan references. Retention cannot delete active dependencies.
## Concurrency
Bounded channels and deterministic routing by tenant+instance proposed. Serialize state changes per instance; optimistic expected stream revision checks enforce correctness even if routing fails. Correlation/start commands without instance ID use separate atomic uniqueness/locking rules. Scheduler claims are fenced; prevent simultaneous active engine hosts using deployment guard and storage-backed ownership if required. No external I/O inside transaction.
## Interfaces
REST by path and gRPC by package; independent mandatory .NET SDK. Operation allocation and idempotency key scope remain proposals. Error taxonomy validation/auth/conflict/not-found/overload/transient. Pagination and payload limits. No Camunda API compatibility.
## Evolution
Measure bottlenecks before splitting. Logical partitioning with exclusive ownership is approved; fencing, routing, rebalance and cross-partition correlation details require approval; do not claim current lanes provide distributed safety.
## Verification
See experimental-plan.md; BM-001–010; crash, race, tenant and load tests. Strategic architecture accepted; no benchmark run. See engine/security/devops/test documents and proposed ADRs.

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
