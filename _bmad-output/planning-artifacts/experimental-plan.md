# M0 Experimental Plan
Status: proposed catalog, not authorized for execution. ADR-032 governs. This catalog supersedes the preliminary POC numbering for planning only; historical references remain in Git history.

| POC | Hypothesis / alternatives | Candidate evidence | Dependencies |
|---|---|---|---|
| 001 Event Store | PostgreSQL custom Npgsql vs Marten | Durable atomic append, revisions, replay, throughput and resource cost | D01–03 |
| 002 Core/lanes | Serialized instance transitions with parallel independent instances | No invariant violations, bounded queues, contention | 001, D04–05 |
| 003 Durability | Crash before/during/after commit and lost ACK | No lost confirmed transitions within tested model; no duplicate progression or replay side effects | 001–002 |
| 004 Jobs | Long polling, leases and retries | Stale activation rejection, idempotent completion, expiry containment | 002–003, D08 |
| 005 Timers/messages | Persistent scheduler and strict correlation | Overdue recovery, no ambiguous consumption, TTL/dedup and races | 002–003, D09–10 |
| 006 Tenancy/backpressure | RLS, quotas, Token Bucket and WRR | No cross-tenant access, bounded resources and progress under noisy neighbor | 001–003, D11–13 |
| 007 BPMN/FEEL | Immutable graph and safe incremental FEEL | Supported fixtures, deterministic compilation, mapping conflicts | D05–07 |
| 008 Protocols/SDK | REST/gRPC, long polling and SDK | Equivalent semantics, cancellation and measured overhead | 004, D14 |
| 009 Modeler | React/bpmn-js | XML round trip, backend validation, mappings, license review | 007, D15 |
| 010 Integrated platform | End-to-end vertical slice | Publish/start/work/wait/inspect/recover, security and recovery evidence | 001–009 |

Persistence and integrity first; independent research may be proposed in parallel. Each experiment needs explicit PO approval of hypothesis, alternatives, failure model, environment, fixtures, success criteria, measurements, reproducibility and limitations before execution. Use approved benchmark methodology and reference hardware where applicable; preliminary throughput targets are not mandatory gates yet. Preserve raw results without secrets or personal data. Record validated/partial/invalidated/inconclusive/blocked outcomes; architectural changes require PO approval. Experimental code discarded by default, reuse only after review. Future experiments/ directory is approved conceptually, not created. Critical POCs validated + Implementation Readiness Review + explicit PO authorization precede M1. No experiments run.
