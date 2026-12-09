# Project Context

Strategic baseline: 35/35 accepted ADRs, see [register](decisions/adr-register.md). Apache 2.0, BDFL, self-hosted first, managed SaaS later; .NET 10 LTS, independent core modular monolith, PostgreSQL Event Sourcing, React/bpmn-js, incremental FEEL, REST/gRPC and mandatory .NET SDK. Single active node, logical partitions, multi-tenancy, vertical MVP with mappings, no subprocesses or multi-instance. No Camunda API compatibility obligation.

Governance: PO approves all new decisions and scope changes. Accepted ADRs govern; later accepted ADRs resolve earlier pending references. Detailed proposals are not approved by reconciliation. GitHub is source of truth. Preserve FR/NFR/INV IDs. Documentation only authorized; no code, POCs, pipelines, benchmarks, sprints or infrastructure. Each experiment needs explicit approval; critical POCs and readiness review plus PO authorization precede implementation. Release requires separate approval.

See [open decisions](planning-artifacts/open-decisions.md).
