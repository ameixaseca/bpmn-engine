# ADR-037 — Command Idempotency (D02)

Status: Accepted
Date: 2026-12-10
Decision owner: Product Owner

## Decision
Use persistent command receipts combined with domain invariants. Prefer UUID v7 with UUID v4 support. Scope command identity by TenantId + CommandId. Compare semantic equivalence using SHA-256 over a versioned canonical representation. Persist receipts atomically with events and definitive outcomes; transient failures must not become definitive outcomes. Configure retention at platform and tenant levels with category-specific policies. Document the idempotency window, preserve domain invariants after expiry, and allow an optional stable ProcessInstanceId for starts. Require CommandId for mutations, with automatic SDK management and reuse on retries.

## Consequences
Revalidate authorization on duplicate requests. Command identity does not replace MessageId or ActivationId. Stable instance identity protects starts only while its uniqueness is durably preserved. No external exactly-once guarantee is implied. Exact retention durations, canonicalization rules, receipt schema, definitive outcome classification, concurrent duplicate response contracts, transport details and IDM-001–016 acceptance criteria remain pending review. No implementation or POC authorized.
