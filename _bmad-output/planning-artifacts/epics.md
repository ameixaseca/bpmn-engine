# Epics and Stories
Status: proposed v0.1 | BMAD PM/SM
## Epic map
E01 Definitions/Modeler FR001–006,043–044; E02 Core FR007–011,017–018,025–026; E03 Workers FR012–016,040–041; E04 Events FR019–024; E05 Operate FR027–032; E06 Security FR033–036; E07 Deployment FR037–039; E08 Performance FR042 and NFR005–012.
## Story policy
Vertical slices with acceptance criteria, dependency and FR/NFR references. No estimates or sprint commitments until architecture and semantic decisions approved. All stories proposed; implementation prohibited until PO approval.
## Sequence
Foundation/security and definition validation precede execution; core and worker lifecycle precede advanced events; operational UI follows read contracts; deployment and performance verification span all slices. See implementation-artifacts/stories for proposed story backlog.

## Reconciled scope
ADR-034 approves vertical MVP and mandatory SDK/mappings. E02 includes isolated scopes/conflicts, E03 mandatory SDK, E05 conflict interventions, E06 RLS/authorization/retention/legal hold/quotas, E07 recovery and compatibility, E08 approved benchmark methodology. Detailed story proposals remain pending; see ../implementation-artifacts/stories/backlog.md. No implementation authorized.
