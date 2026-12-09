# ADR-034 — MVP Scope

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Deliver a vertical MVP including Engine, Modeler, Operate and administration. Include the previously approved BPMN subset with input/output mappings, excluding subprocesses and multi-instance. Require REST, gRPC and the .NET Worker SDK. Deliver self-hosted single-node deployment with multi-tenancy from the MVP. Include monitoring, incidents, controlled interventions, audit and recovery. Freeze scope, requiring explicit approval for changes. Adopt roadmap milestones M0 experimental validation, M1 MVP, M2 functional evolution and scaling, M3 SaaS. Explicitly approved in decision 34/35.

## Consequences
Reconcile the PRD, architecture, UX specification and backlog with this decision, including mandatory SDK and mappings. Detailed feature acceptance criteria, BPMN semantic edge cases and later milestone contents remain pending validation. No implementation or experiment authorized.
