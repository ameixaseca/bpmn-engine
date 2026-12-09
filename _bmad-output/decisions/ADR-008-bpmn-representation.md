# ADR-008 — Executable BPMN Representation

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt an immutable compiled executable graph for BPMN definitions, explicitly approved in decision 11/35. Validate supported BPMN semantics before publication and compile the XML into an internal graph. Instances remain bound to their published definition version; persisted execution events must retain the corresponding definition identity and version.

## Consequences
Separate definition data from mutable instance state. Preserve BPMN element identities for operational traceability. Compiler implementation, graph serialization, cache policy, compiler compatibility and expression language remain pending approval. No performance measurements have been performed.

Supersedes the pending BPMN representation entry in adr-register.md. No implementation authorized.
