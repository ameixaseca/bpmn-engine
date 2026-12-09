# ADR-035 — Release Criteria

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Adopt progressive releases through Alpha, Beta, Release Candidate and General Availability. Prioritize behavioral and invariant validation, with code coverage as a complementary indicator. Consolidate mandatory performance criteria after proofs of concept. Require non-waivable security, integrity and durability quality gates. Require resilience testing and a soak test of at least 24 hours for the stable release. Conduct beta validation with external users without requiring a corporate pilot. Use a weighted readiness scorecard with mandatory elimination criteria. Require a Release Readiness Review and explicit Product Owner approval before release promotion. Explicitly approved in decision 35/35.

## Consequences
A weighted score cannot compensate for failure of a mandatory gate. Exact scorecard weights and thresholds, coverage targets, external beta participant counts and duration, detailed REL criteria, workload and soak-test acceptance thresholds remain pending validation. No performance or production-readiness claims are established by this ADR.

## Strategic decision round closure
This approval closes the 35-decision strategic planning round. Consolidation of the ADR register, reconciliation of planning documents, requirements and backlog, and planning readiness review remain pending. Experimental validation and implementation remain subject to their previously approved explicit authorization gates. No POC, implementation, pipeline, benchmark or release execution is authorized by this decision.
