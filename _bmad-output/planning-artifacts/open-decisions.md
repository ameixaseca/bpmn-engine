# Open Decisions — post-strategic review
Status: proposed review queue; none of the following choices are approved. Existing 35 ADRs remain binding. Resolve one at a time with PO approval; sequencing below is proposed, not a commitment.

| ID | Question | ADR | Evidence / proposed review |
|---|---|---|---|
| D01 | Event store implementation, stream and atomic transaction boundaries | 002,003,004,016 | Compare custom Npgsql and Marten; include atomic indexes, receipts and concurrency. Approve experiment design before execution. |
| D02 | Command idempotency identity, retention and duplicate outcomes | 004,005,009 | Lost ACK and payload conflict cases |
| D03 | Snapshot, replay and critical runtime index consistency | 002,010,029,033 | Recovery and projection lag |
| D04 | Lane routing, capacity, partition keys and fencing | 003,014,028 | Contention and fairness |
| D05 | Exact BPMN subset, loops, join activation, gateway order, boundary and root Error End semantics | 008,011,023,034 | BPMN normative review; reject unsupported constructs explicitly |
| D06 | FEEL subset, evaluator selection, types, null/error and resource limits | 007,033 | Semantic fixtures and dependency review |
| D07 | Mapping syntax, scope lifecycle, revision capture and conflict resolution | 024,025 | Parallel results and external-effect preservation |
| D08 | Lease durations, renewal, retry defaults, expiry containment and incident actions | 005,021 | Worker failure scenarios |
| D09 | Message start routing, identity scope, TTL/dedup windows and ambiguity handling | 012,022 | Atomic correlation tests |
| D10 | Timer recurrence, clock, precision and scheduler batching | 011 | Downtime and races |
| D11 | Role/resource matrix, token flows, revocation and RLS policies | 006,026 | Threat model and negative tests |
| D12 | Retention periods, legal hold, purge and backup privacy | 027,029 | Active dependencies and restore cases |
| D13 | Quota values, scheduling weights and essential operations | 028 | Noisy neighbor and overload |
| D14 | API operation allocation, schemas, SDK and compatibility windows | 009,033,034 | Contract review |
| D15 | UX drafts, permissions, accessibility and dependency licensing | 015,034 | UX review and license audit |
| D16 | Deployment topology, config precedence, tooling and migration procedures | 017,029,033 | Clean installation/restore |
| D17 | RPO/RTO by profile, backup schedules and recovery reconciliation | 029 | Restore experiments |
| D18 | Workload, transition counting, SLOs and regression thresholds | 030,031 | POC and benchmark evidence |
| D19 | Experiment catalog, success criteria and reuse review | 032 | Approve each experiment separately |
| D20 | Release scorecard, defect thresholds, coverage and beta criteria | 035 | Release evidence |
| D21 | Contribution policy, official license/third-party notices, product name and commercial details | 013,018,019 | Legal review and market validation |
| D22 | Detailed FR/NFR/INV acceptance criteria and story dependencies | 034,035 | PO review; preserve existing IDs |

Cross-cutting open details include library/runtime/database versions, schema and event contracts, security key management, projection checkpoints, observability and operational limits. No proposed numeric defaults or new feature scope is accepted. No implementation authorized.
