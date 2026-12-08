# Architecture
Status: candidate v0.1 | BMAD Winston | all technical choices pending approval
## Constraints
Own .NET engine, React, BPMN L1/L2, one active engine node, logical tenants, self-hosted and SaaS goals. FR/NFR and INV-001–012 govern design.
## Candidate topology
React Modeler/Operate → authenticated ASP.NET Core API → command dispatcher → execution core → PostgreSQL. External workers use public API, never database. Background schedulers handle timers, lease expiry and durable pending commands. Operational read module uses bounded queries. Modular monolith initially; separate deployable UI optional.
## Modules and boundaries
Definitions compiler validates XML and creates immutable graph; execution core is pure transition logic over state and commands; persistence owns transactions; jobs/timers/messages expose domain operations; API handles identity and validation; read model never mutates execution. Dependency direction inward; no UI or transport dependency in core.
## Transaction model
Candidate hybrid current state + journal + outbox when needed. Atomic command deduplication, version check, state changes, jobs/subscriptions/timers and journal. ACK after commit; async accepted commands durably stored before ACK. On restart scan durable pending work. Outbox delivery at-least-once with consumer deduplication.
## Data model
Tenant-scoped composite keys for definition/version, instance, element occurrence, job/activation, timer, subscription, message, command receipt, incident, journal, outbox and audit. Index eligible jobs by tenant/type/availability; timers by due time; subscriptions by tenant/name/correlation; history by instance/sequence. No orphan references. Retention cannot delete active dependencies.
## Concurrency
Bounded channels and deterministic routing by tenant+instance proposed. Serialize state changes per instance; optimistic version checks or locks enforce correctness even if routing fails. Correlation/start commands without instance ID use separate atomic uniqueness/locking rules. Scheduler claims are fenced; prevent simultaneous active engine hosts using deployment guard and storage-backed ownership if required. No external I/O inside transaction.
## Interfaces
Versioned REST administration/query/start and candidate gRPC worker operations; idempotency key scoped to tenant+operation, payload mismatch rejected. Error taxonomy validation/auth/conflict/not-found/overload/transient. Pagination and payload limits. No Camunda API compatibility.
## Evolution
Measure bottlenecks before splitting. Future partition ownership, fencing, durable routing, rebalance and cross-partition correlation require new ADRs; do not claim current lanes provide distributed safety.
## Verification
POC-001–009; BM-001–010; crash, race, tenant and load tests. No architecture approved or benchmark run. See engine/security/devops/test documents and proposed ADRs.
