# ADR-012 — Message Correlation

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Correlate messages by message name and business correlation key within the authorized tenant. Adopt strict cardinality: exactly one eligible subscription may consume a message; ambiguous matches must not be consumed. Explicitly approved in decision 18/35.

## Consequences
Preserve tenant isolation and prevent duplicate subscription consumption. Zero-match handling, buffering, TTL, deduplication, FEEL key evaluation details, subscription indexing, cross-partition coordination, Message Start routing and proposed COR-001–012 details remain pending validation.

Supersedes the pending correlation portion of the messages entry in adr-register.md. No implementation authorized.
