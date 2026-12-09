# Product Requirements Document — bpmn-engine

- Version: 0.2.0
- Status: Reconciled strategic baseline — detailed requirements pending Product Owner review
- BMAD role: John / Product Manager
- Date: 2026-12-08
- Sources: [Product Brief](product-brief.md), [Domain Research](domain-research.md), [Market Research](market-research.md), [Technical Research](technical-research.md)

## 1. Vision and problem

Build an open-source BPMN 2.0 process orchestration platform with a proprietary-to-the-project (not proprietary-licensed) execution engine written in .NET, React interfaces, and self-hosted and SaaS distribution. Teams should coordinate long-running distributed processes without implementing orchestration, state recovery, retries and operational visibility separately in each application.

Performance, scalability and resource efficiency are product goals, not demonstrated competitive advantages. Correctness and tenant isolation must not be sacrificed for performance.

## 2. Personas and outcomes

| Persona | Outcome |
|---|---|
| Developer | Publish workflows, integrate workers and troubleshoot execution without implementing orchestration infrastructure. |
| Architect | Specify distributed process behavior and understand execution guarantees. |
| Platform engineer | Deploy, configure, observe, back up and recover the platform. |
| Operations engineer | Find instances, diagnose incidents and perform authorized recovery. |
| Process designer | Create, validate and exchange supported BPMN models. |
| Tenant administrator | Manage access and tenant resources without cross-tenant exposure. |

## 3. Scope and phases

Approved: own .NET engine, React, BPMN standard without Camunda API compatibility, levels 1 and 2, single active engine node initially, logical multi-tenancy from MVP, balanced throughput/latency/efficiency. SaaS and self-hosted are product distribution goals.

M0 (approved milestone): engine feasibility, semantics, fault injection and benchmark baseline.
M1 (MVP): integrated engine, modeler, operational interface, worker integration and self-hosted distribution.
M2 (approved milestone): optimize bottlenecks and evolve distributed execution.
M3 (approved milestone): managed SaaS, operational automation and stronger availability.

Excluded from MVP: DMN, human task management, embedded subprocesses, call activities, multi-instance, inclusive/event-based gateways, compensation, process mining, connector marketplace, multi-region, engine HA, migration of running instances and Camunda API compatibility. Commercial SaaS follows self-hosted MVP (ADR-019/034).

## 4. User journeys

J-01 Developer models a workflow, validates it, publishes a version, starts an instance and obtains its identity.
J-02 Worker authenticates, acquires jobs by type, performs business work, completes or fails jobs and handles redelivery.
J-03 Operator searches for an instance, sees active elements and incident details, resolves the cause and requests an authorized retry.
J-04 Platform engineer deploys the platform, configures credentials, monitors load, restarts the engine and verifies recovery.
J-05 Tenant administrator provisions authorized users/workers and verifies that other tenants' resources are inaccessible.
J-06 Designer creates parallel branches, message waits and timers, then observes correct synchronization and recovery.

## 5. Functional requirements

All requirements below are MVP candidates unless explicitly marked later. Acceptance criteria are product-level; detailed BPMN semantics and executable tests belong to engine specification and stories. Priority M = mandatory; S = proposed should-have.

| ID | Priority | Requirement | Acceptance criterion |
|---|---|---|---|
| FR-001 | M | Create/edit BPMN diagrams visually | Supported nodes and sequence flows can be created, connected, edited and saved. |
| FR-002 | M | Import/export BPMN XML | Supported model semantics and diagram information survive a round trip; unsupported constructs are identified, not silently removed. |
| FR-003 | M | Configure node properties | Required job types, conditions, event and timer properties can be entered and validated. |
| FR-004 | M | Validate models | Invalid XML, missing references, invalid supported semantics and unsupported elements produce actionable diagnostics. |
| FR-005 | M | Publish definitions | Valid definitions receive immutable tenant-scoped identities and versions; invalid publication creates no executable version. |
| FR-006 | M | Browse definitions and versions | Authorized users can retrieve definitions and distinguish versions. |
| FR-007 | M | Start instances | Authorized caller starts a specified published version (or documented latest-version behavior), with variables, and receives identity. |
| FR-008 | M | Pin instance version | Publishing a newer version does not change execution of existing instances. |
| FR-009 | M | Execute sequential paths | Start, sequence flows, tasks and end progress according to model; completion occurs only when no active work remains. |
| FR-010 | M | Evaluate exclusive gateways | Conditions and default flow follow documented BPMN semantics; invalid/no eligible flow produces defined failure behavior. |
| FR-011 | M | Execute parallel gateways | Fork creates required paths and join waits for required arrivals; duplicate commands cannot release join twice. |
| FR-012 | M | Create external jobs | Reaching service task creates durable work tied to tenant, instance and element occurrence. |
| FR-013 | M | Activate jobs | Authorized workers request eligible jobs by type and capacity and receive a time-limited activation identity. |
| FR-014 | M | Complete jobs | Valid activation records result and applies mappings atomically with progression when conflict-free; unresolved conflicts preserve result and create incident; duplicate completion cannot progress twice. |
| FR-015 | M | Fail and retry jobs | Worker reports failure; retry policy controls eligibility and exhausted work creates an incident. |
| FR-016 | M | Recover expired leases | Expired work becomes eligible under documented policy; stale activation cannot overwrite a newer activation. |
| FR-017 | M | Manage variables | Completely isolated scopes, explicit input/output mappings, granular events, static and optimistic per-variable conflict detection; preserve activity result and create incident on unresolved conflict. |
| FR-018 | M | Evaluate expressions | Conditions use a documented safe expression subset; evaluation errors are observable and no arbitrary host code executes. |
| FR-019 | M | Wait for messages | Intermediate message catch creates a durable subscription; eligible correlation advances it according to documented rules. |
| FR-020 | M | Start by message | Eligible message start event creates a versioned instance under documented correlation and deduplication rules. |
| FR-021 | M | Publish messages | Authorized publishers provide name, business correlation key, mandatory MessageId and payload; strict single eligible subscription, persistent TTL buffer and dedup retention. |
| FR-022 | M | Execute intermediate timers | Persisted timer advances waiting path when due, including after restart, without duplicate progression. |
| FR-023 | M | Execute boundary timers | Interrupting boundary behavior follows declared subset; non-interrupting support remains unresolved; races with job completion preserve invariants. |
| FR-024 | M | Handle BPMN errors | Error end and matching error boundary follow documented scope and propagation; unhandled errors are observable. |
| FR-025 | M | Cancel instances | Authorized cancellation stops eligible active work, timers and subscriptions; late completions cannot revive cancelled execution. |
| FR-026 | M | Recover execution | Restart resumes durable pending work without losing confirmed transitions within stated storage failure model. |
| FR-027 | M | Search instances | Authorized users filter by definition/version, identity, state and time, with bounded pagination. |
| FR-028 | M | Inspect instance | Display model version, active/completed elements, variables (subject to permissions), jobs and incident context. |
| FR-029 | M | Inspect execution history | Show ordered per-instance history sufficient to diagnose transitions and failures; retention limits documented. |
| FR-030 | M | List and inspect incidents | Filter incidents and display failure context, affected element and available recovery actions. |
| FR-031 | M | Resolve incidents | Authorized operator requests retry/resolution; invalid or duplicate actions cannot violate execution invariants. |
| FR-032 | M | Audit interventions | Record actor, tenant, action, target, time and outcome for administrative and operational changes. |
| FR-033 | M | Manage tenants | Provision and administer tenant identities and access; tenant resources remain isolated. |
| FR-034 | M | Authenticate users and workers | Unauthorized identities cannot access protected resources. |
| FR-035 | M | Authorize operations | Enforce permissions server-side for publication, execution, queries, workers and administration. |
| FR-036 | M | Enforce resource limits | Configurable limits for payloads, concurrency and request load reject or defer work predictably. |
| FR-037 | M | Expose operational telemetry | Export execution, job, timer, incident, backlog and resource metrics; health/readiness distinguish unavailable dependencies. |
| FR-038 | M | Install self-hosted | Documented installation starts a working platform and example workflow in a clean supported environment. |
| FR-039 | M | Backup and restore | Document and test backup/restore of durable state and definitions within declared recovery guarantees. |
| FR-040 | M | Provide public integration contracts | Document versioned operations, errors, authentication, idempotency and worker lifecycle independently of implementation language. |
| FR-041 | M | Provide .NET worker SDK | Example worker can acquire, complete and fail jobs with configurable concurrency and cancellation. |
| FR-042 | S | Publish benchmark harness | Users can reproduce documented benchmark scenarios with configuration and results. |
| FR-043 | M | Document compatibility | Public matrix distinguishes supported, restricted and unsupported BPMN constructs. |
| FR-044 | M | Manage definition lifecycle | Prevent new starts on disabled definitions under documented rules without invalidating active instances. |

## 6. BPMN compatibility matrix

| Level | Element | Related FR |
|---|---|---|
| 1 | None Start Event, None End Event, Sequence Flow | 007,009 |
| 1 | Service Task | 012–016 |
| 1 | Exclusive Gateway, conditional/default sequence flows | 010,018 |
| 2 | Parallel Gateway | 011 |
| 2 | Intermediate Message Catch Event, Message Start Event | 019–021 |
| 2 | Intermediate Timer Catch Event, Timer Boundary Event | 022–023 |
| 2 | Error End Event, Error Boundary Event | 024 |

Detailed restrictions for timer cycles, interrupting boundaries, error scopes, gateway loops, message start routing, TTL defaults, mapping conflict resolution and expression syntax are open. Any restriction must be visible at publication and documented; scope reductions require PO approval. BPMN 2.0.2 is the normative reference; extensions must use documented namespaces.

## 7. Non-functional requirements

Reference hardware is 8 vCPU, 32 GB RAM, NVMe, Linux, shared by Engine and PostgreSQL. Preliminary 1,000/5,000/10,000 durable transitions/s targets are approved hypotheses; mandatory SLOs await POCs. The measurement obligations below are acceptance gates, not invented capacity promises.

| ID | Requirement | Verification |
|---|---|---|
| NFR-001 | Atomicity and durable acknowledgment | Fault injection before/after commit; zero lost confirmed transitions within declared failure model. |
| NFR-002 | Idempotent state progression | Duplicate commands, lease races and replay tests show zero duplicate progression. |
| NFR-003 | Tenant isolation | Negative authorization tests across API, workers, queries, caches and storage; zero unauthorized cross-tenant access. |
| NFR-004 | Safe model processing | Reject external XML entities and unsafe expression operations; bounded parsing/evaluation. |
| NFR-005 | Throughput | Report sustained starts, completions, jobs and transitions/sec under documented load. Target TBD. |
| NFR-006 | Latency | Report p50/p95/p99 command, job activation/completion and timer lag. Targets TBD. |
| NFR-007 | Efficiency | Report CPU, memory, allocations, GC, disk/WAL and resource-normalized throughput. Targets TBD. |
| NFR-008 | Bounded overload | Under sustained overload, memory/queues remain bounded by configuration and rejection is explicit; accepted work is not silently lost. |
| NFR-009 | Recovery | Measure restart recovery time, backlog drain and RPO under declared storage failure model. RTO/RPO targets TBD. |
| NFR-010 | Incremental scalability | Document bottlenecks and compare throughput at increasing resources/concurrency; no mandatory distributed consensus in MVP. |
| NFR-011 | Operational query isolation | Measure impact of concurrent operational queries on execution; degradation budget TBD. |
| NFR-012 | Tenant fairness | Measure noisy-neighbor impact under mixed workloads; quotas and degradation budget TBD. |
| NFR-013 | Observability | Correlatable logs/traces and metrics without sensitive variables by default or unbounded metric labels. |
| NFR-014 | Security | Least privilege, encrypted transport for production, secret management, dependency scanning and audit coverage. |
| NFR-015 | Maintainability | Automated unit, integration, semantic, security and recovery tests; documented module contracts and ADRs. |
| NFR-016 | Portability | Reproducible supported self-hosted deployment; no mandatory proprietary runtime dependency. |
| NFR-017 | Compatibility | Versioned public API and definition formats; documented breaking-change and upgrade policy. |
| NFR-018 | Usability/accessibility | Keyboard-accessible critical workflows, clear errors and accessible labels; test target WCAG 2.2 AA for applicable UI (proposed). |
| NFR-019 | Retention/privacy | Configurable history and audit retention, sensitive-data access controls and documented deletion policy. |
| NFR-020 | Availability | Single active engine node; no HA promise. Document downtime and recovery behavior. |

## 8. Execution guarantees

Domain invariants INV-001–012 apply. Approved at-least-once delivery of external jobs; exactly-once external business effects are not promised. State progression must be idempotent. No global ordering guarantee; define ordering within execution contexts. External work must not hold engine database transactions open. Confirmed durable state is recoverable only within the documented storage and failure assumptions. Command success follows durable event commit; operational projections are asynchronous.

## 9. Security and data

Tenant identity must be derived from authenticated authorization, not solely client input. Roles proposed: tenant admin, designer/publisher, operator, read-only observer, worker and service client. Define permissions separately for variable access, execution mutation and administrative operations. Data categories: BPMN definitions, runtime state, variables, jobs, events, timers, history, audit and credentials. Specify retention, encryption, backup, deletion and sensitive payload policy before production. SaaS privacy/compliance requirements require separate validation.

## 10. Success metrics and experiments

Product: successful installation, time to first completed workflow, integration effort, successful execution of representative BPMN models, repeat usage, external contributions and incident resolution time. Baselines and targets TBD.

Engineering: BM-001 start/end; BM-002 one service task; BM-003 ten sequential jobs; BM-004 ten parallel jobs; BM-005 message waits; BM-006 timers; BM-007 retries; BM-008 restart; BM-009 multiple tenants; BM-010 operational queries under load. Record hardware, versions, durability settings, payloads, worker count, warmup, run duration, repetitions and errors. Compare competitors only with disclosed differences in durability and availability. No benchmark has been run.

## 11. Traceability and capability groups

| Goal | Journeys | FR | NFR |
|---|---|---|---|
| BPMN modeling and versioning | J-01,J-06 | 001–008,043–044 | 004,017–018 |
| Reliable execution | J-01,J-02,J-06 | 009–026 | 001–002,004,009 |
| Operational visibility | J-03,J-04 | 027–032,037 | 011,013,019 |
| Secure multi-tenancy | J-05 | 033–036 | 003,012,014 |
| Developer adoption | J-01,J-02,J-04 | 038–042 | 015–018 |
| Performance/scalability | J-02,J-04,J-06 | 013,036–037,042 | 005–012,020 |

Candidate epic groups (not decomposed stories): E1 definition/modeling; E2 core execution; E3 workers; E4 parallelism/events/errors; E5 operations; E6 tenancy/security; E7 deployment/observability; E8 performance/reliability.

## 12. Dependencies and risks

- BPMN semantic complexity: conformance suite per element and race scenario.
- Duplicate effects: explicit delivery contract and worker idempotency guidance.
- Storage contention/history growth: benchmarks, retention and query limits.
- Tenant leaks: defense in depth and adversarial integration tests.
- Premature distribution: single-node MVP, explicit boundaries and evidence-driven evolution.
- License compatibility: dependency review before release; Apache 2.0 is approved.
- Market uncertainty: validate real workflows and adoption with potential users.

## 13. MVP release gates

1. All mandatory FRs implemented and acceptance tests passed; approved scope exceptions documented.
2. BPMN compatibility matrix and normative semantic tests published.
3. INV-001–012 verified, including crash, duplicate, concurrency and tenant tests.
4. Reproducible self-hosted installation and example end-to-end workflow.
5. Benchmark baseline published and numerical targets reviewed/approved before production readiness.
6. Backup/restore, security review, operational documentation and dependency license review complete.
7. PO approves release scope, known limitations and license.

## 14. Open decisions

All 35 strategic ADRs are accepted. See [open decisions](open-decisions.md) for unresolved details. Existing FR/NFR IDs and candidate acceptance criteria are preserved; detailed additions require PO review.

## 15. BMAD handoff

Next: validate PRD with PO; UX specification for Modeler/Operate; architecture and ADRs; engine semantic specification; epics/stories with acceptance tests; implementation readiness review. Architecture decisions must trace back to FR/NFR and domain invariants. No implementation or proof of performance is claimed.

## 16. Approved cross-cutting requirements (traceability supplement)

| Existing requirement | Accepted ADR constraints |
|---|---|
| FR-001–006,017–018 | Immutable graph, React/bpmn-js, incremental FEEL, mappings and isolated scopes (007/008/015/024/025/034). |
| FR-012–016,024 | Long polling, leases, explicit failure retry accounting, exponential backoff+jitter, ThrowError exact/catch-all and uncaught incident (005/021/023). |
| FR-019–023 | Strict correlation, persistent TTL/dedup, persistent timers, overdue recovery and commit-order races (011/012/022). |
| FR-027–032 | Async PostgreSQL CQRS, controlled interventions and audit (010/025/034). |
| FR-033–036, NFR-003/012/014/019 | Shared schema, composite keys, RLS, external identity/internal RBAC+scoping, legal hold, retention, hierarchical quotas, Token Bucket, WRR and adaptive backpressure (006/026–028). |
| FR-038–041, NFR-009/016/017/020 | OCI/Compose/GHCR, independent migrations, PostgreSQL+IdP, logical and physical/PITR backup, full restore, REST/gRPC/SDK, versioned semantics/events, stop-and-upgrade (017/029/033/034). |
| NFR-001/002/005–008/010–011, FR-042 | Event Sourcing, durable ACK, execution lanes+optimistic concurrency, logical partitioning, empirical performance and public reproducible benchmarks (002–004/014/030–032). |

Release policy ADR-035: Alpha/Beta/RC/GA; behavioral and invariant tests, non-waivable security/integrity/durability gates, >=24h soak, external beta, weighted scorecard and explicit PO approval. Exact thresholds pending. No implementation authorized.
