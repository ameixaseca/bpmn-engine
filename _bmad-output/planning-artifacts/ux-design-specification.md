# UX Design Specification
Status: proposed v0.1 | BMAD Sally | PRD FR-001–008,027–035,043–044
## Principles
Developer-first, tenant context always visible, progressive disclosure, keyboard access, explicit state and actionable errors. Never imply that a command succeeded before acknowledgment.
## Navigation
Tenant selector; Modeler (drafts, definitions, versions); Operate (instances, incidents); Administration (access, tenants); documentation. Worker integration is API/SDK-first; .NET SDK mandatory. React/bpmn-js approved; exact visual design remains proposed.
## Modeler
Three panes: supported-element palette, BPMN canvas, properties inspector including explicit input/output mappings; toolbar import/export, undo/redo, validate, publish. Draft is separate from immutable published version. Validation panel links diagnostics to nodes. Unsupported XML is preserved on import where possible and blocks publication; never silently discard it. Publishing shows tenant, definition key, version and validation result. Unsaved changes warning; conflict detection on draft updates.
## Operate
Instance list filters tenant, definition/version, status, date, ID; paginated results. Detail: diagram with active/completed/failed markers (not color alone), timeline, variables with redaction, jobs, incidents. Distinguish waiting, running, incident and terminal states; show projection freshness. Incident detail shows cause, attempts, affected element and authorized retry and conflict resolution preserving recorded activity result. Cancel/retry confirmation includes target and effect; pending/accepted/completed states distinct.
## Admin
Tenant-scoped users/workers, internal roles/resource scopes, quotas, retention and legal hold administration; audit search. Exact screens and permission matrix pending. No cross-tenant selector unless authorized. Empty/loading/error/forbidden states for all screens; expired session preserves draft locally only if safe.
## Journeys and acceptance
J01 import → validate → publish → start → inspect; J03 filter → inspect → retry → observe outcome; J05 switch tenant → verify scope. Test keyboard-only navigation, focus management, screen-reader labels, contrast and non-color status. WCAG 2.2 AA proposed. Desktop-first modeling; responsive read-only operations on smaller screens. No final visual design or usability testing yet.
## Open decisions
Draft storage/collaboration, navigation naming, branding, variable editing permissions, responsive canvas and bpmn-js licensing. No implementation.

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
