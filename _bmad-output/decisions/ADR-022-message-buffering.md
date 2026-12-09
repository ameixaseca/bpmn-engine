# ADR-022 — Message Buffering and Deduplication

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt persistent message buffering with configurable TTL and mandatory MessageId with persistent deduplication and configurable retention, explicitly approved in decision 19/35.

## Consequences
Preserve tenant isolation, strict correlation and durable acknowledgment. Deduplication must protect eligible buffered messages and prevent duplicate consumption within the configured guarantee window. Replay must preserve recorded expiration times. Exact identity scope, TTL and retention defaults, conflict handling, ordering, ambiguity resolution, cleanup, quotas, storage implementation and proposed MSG-001–014 requirements remain pending validation.

Complements ADR-012 and supersedes the buffering and deduplication portion of the pending messages entry in adr-register.md. No implementation authorized.
