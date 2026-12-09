# ADR-032 — Proof of Concept Strategy

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt incremental risk-driven proofs of concept culminating in integrated validation. Prioritize persistence and integrity before other components. Discard experimental code by default, allowing reuse only after review. Isolate experiments in the experiments directory of the same repository. Require explicit review and approval of each experiment and architectural change. Transition to MVP implementation only after critical POCs are validated, an Implementation Readiness Review is completed, and the Product Owner authorizes implementation. Explicitly approved in decision 32/35.

## Consequences
The detailed experiment catalog, dependencies, acceptance thresholds, evaluation weights and proposed POC-REQ-001–012 requirements remain pending validation and reconciliation with Technical Research. No experiment, directory creation, implementation or pipeline execution authorized by this decision.
