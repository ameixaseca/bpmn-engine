# ADR-042 — Variable Mappings and Conflict Resolution (D07)

Status: Accepted
Decision owner: Product Owner

## Decision
Use process-instance and activity-occurrence scopes with an evolvable structural hierarchy. Bind scope lifecycle to element occurrences and preserve scopes across retries. Use FEEL source expressions and explicit static destinations, replacing whole variables. Evaluate mappings independently against an immutable snapshot and apply all mappings of a transition atomically. Capture expected revisions at activity entry and preserve them across retries. Require write revision validation with explicitly declared critical read dependencies. Reject invalid configurations and warn about potential conflicts. Resolve conflicts explicitly and audibly without automatically reexecuting workers. Prioritize individual variable records as an experimental storage reference. Use granular versioned events containing actually applied results. Distinguish absence, null and deletion. Initially restrict authorized operational variable changes to incident resolution. Enforce configurable hierarchical platform and tenant limits. Instrument with OpenTelemetry while protecting values and enforcing access controls.

## Consequences
Preserve isolated scopes, explicit propagation, durable worker results and deterministic replay. Physical schema, mapping XML syntax, read dependency representation, revision contracts, intervention actions, numerical limits and VAR-001–020 acceptance criteria remain pending detailed review and validation. No implementation or POC authorized.
