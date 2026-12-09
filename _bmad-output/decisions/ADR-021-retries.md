# ADR-021 — Retry Policy

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt configurable retry policies with exponential backoff and jitter as the default. Consume retry attempts only on explicitly reported failures, with separate containment of repeated lease expirations. Explicitly approved in decision 17/35.

## Consequences
Persist retry scheduling decisions so replay does not resample jitter. Exact defaults, supported alternative strategies, configuration hierarchy, lease containment thresholds, incident resolution rules, event contracts and proposed RET-001–012 requirements remain pending validation.

No implementation authorized.
