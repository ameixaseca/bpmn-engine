# ADR-040 — BPMN Execution Semantics (D05)

Status: Accepted
Date: 2026-12-10
Decision owner: Product Owner

## Decision
Use token-based execution with an evolvable scope structure and independent element occurrence and token identities. Execute until a wait point within a bounded budget, with durable continuation. Exclusive gateways select the first true condition in deterministic order. Parallel forks create tokens for all outgoing flows atomically; joins synchronize by incoming flow while preserving occurrences. Support parallel graphs incrementally with explicit restrictions and validation. Support explicit sequence-flow cycles with automatic progression containment. Create one logical job per service task occurrence with multiple possible activations. Create and consume intermediate catch resources transactionally. Support only interrupting timer boundaries in the MVP. Error boundaries are interrupting and ambiguous handlers are rejected. Uncaught root Error End produces an operational incident. Natural completion requires all paths and executable resources to be ended and no blocking incidents. Separate lifecycle from operational condition. Cancellation is immediate, logical and atomic. Apply multi-stage static validation with errors, warnings and information.

## Consequences
Preserve the approved BPMN subset, isolated variable scopes, durable acknowledgement and execution invariants. Root Error End incident behavior is a platform policy. Exact graph restrictions, transition budgets, ordering representation, cancellation resource invalidation, lifecycle contracts and BPM-001–022 acceptance criteria remain pending detailed normative review and validation. No implementation or POC authorized.
