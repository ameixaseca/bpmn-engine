# Proposed story backlog

Status: Pending Approval. These are candidate vertical slices within approved ADR-034 scope, not approved story details or sprint assignments. FR references are from PRD. All depend on relevant ADR and semantic approvals; no implementation authorized.

## E01 — Definitions and Modeler

### E01-S01 — Create, import, edit and validate BPMN

Requirements: FR-001–FR-004.

Acceptance: Supported model round trips; invalid/unsupported constructs diagnosed.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E01-S02 — Publish and browse immutable versions

Requirements: FR-005–FR-006.

Acceptance: Valid publication creates tenant-scoped version; invalid publication creates none.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E01-S03 — Compatibility and lifecycle

Requirements: FR-043–FR-044.

Acceptance: Document support and disable new starts without altering active instances.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

## E02 — Core execution

### E02-S01 — Start and execute sequential process

Requirements: FR-007–FR-009.

Acceptance: Instance pinned to version; completion only when no active work.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E02-S02 — Conditional and parallel routing

Requirements: FR-010–FR-011.

Acceptance: Correct selection and join; duplicate arrivals do not advance twice.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E02-S03 — Variables and expressions

Requirements: FR-017–FR-018.

Acceptance: Isolated scopes, explicit mappings, incremental FEEL, static and optimistic per-variable conflicts; invalid values rejected.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E02-S04 — Cancellation and recovery

Requirements: FR-025–FR-026.

Acceptance: Late commands cannot revive cancelled instance; confirmed state survives declared failure.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

## E03 — Workers

### E03-S01 — Create and activate jobs

Requirements: FR-012–FR-013.

Acceptance: Durable job linked to occurrence; authorized lease.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E03-S02 — Complete, fail and recover jobs

Requirements: FR-014–FR-016.

Acceptance: Atomic progression when mappings succeed; preserve result and incident on conflicts; retry and stale lease rejection.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E03-S03 — Integration contracts and mandatory .NET SDK

Requirements: FR-040–FR-041.

Acceptance: Versioned contracts and example worker; SDK mandatory.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

## E04 — Events

### E04-S01 — Message correlation and starts

Requirements: FR-019–FR-021.

Acceptance: Strict correlation, persistent TTL buffer and mandatory MessageId/dedup retention.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E04-S02 — Timers and boundaries

Requirements: FR-022–FR-023.

Acceptance: Recover overdue timers; race preserves invariants.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E04-S03 — BPMN errors

Requirements: FR-024.

Acceptance: Matching and unhandled errors follow approved semantics.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

## E05 — Operations

### E05-S01 — Search and inspect instances

Requirements: FR-027–FR-029.

Acceptance: Tenant-scoped filters, diagram, history and authorized variables.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E05-S02 — Incident resolution and audit

Requirements: FR-030–FR-032.

Acceptance: Authorized retry and recorded actor/action/outcome.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

## E06 — Security

### E06-S01 — Tenant identity and permissions

Requirements: FR-033–FR-035.

Acceptance: Cross-tenant negative tests; shared schema/composite keys/RLS, external OIDC and internal RBAC/resource scoping.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E06-S02 — Resource limits

Requirements: FR-036.

Acceptance: Hierarchical quotas, Token Bucket, work-conserving WRR, hybrid counters, adaptive backpressure.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

## E07 — Deployment

### E07-S01 — Operational telemetry

Requirements: FR-037.

Acceptance: Metrics and health distinguish dependency failures.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

### E07-S02 — Install and restore

Requirements: FR-038–FR-039.

Acceptance: Clean install example and verified backup/restore.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

## E08 — Performance

### E08-S01 — Benchmark harness

Requirements: FR-042.

Acceptance: Reproduce BM-001–010 with documented conditions and results.

Dependencies: approved PRD, relevant ADRs and semantic specification; identify concrete dependencies during refinement.

Status: Pending Approval; estimate TBD.

Cross-cutting: NFR-001–020 and INV-001–012 must be traced to verification cases during refinement. Preliminary 1k/5k/10k transitions/s; binding targets after POCs.

## Candidate refinement and dependencies (not approved stories)
E01-S02 depends on E01-S01 and E06-S01; E02-S01 depends on E01-S02 and persistence POC; E02-S02/S03 depend on core semantics; E03-S01/S02 depend on core and lease semantics; E04 depends on core and durable indexes; E05 depends on asynchronous projections and authorization; E07 and E08 span all slices. Candidate additions: E06-S03 retention/legal hold (NFR-019, ADR-027); E07-S03 upgrade/compatibility (NFR-017, ADR-033); E05-S03 variable conflict intervention (FR-017/031, ADR-025). All acceptance details, estimates and dependencies require review. No sprint assigned.
