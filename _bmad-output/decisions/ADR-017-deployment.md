# ADR-017 — Deployment and Distribution

Status: Accepted
Date: 2026-12-09
Decision owner: Product Owner

## Decision
Distribute OCI containers with Docker Compose as the MVP reference deployment, evolving to Kubernetes and Helm later. Require PostgreSQL and an external identity provider; observability infrastructure is optional. Use hybrid configuration through files, environment, external secrets and database-backed operational settings. Publish images through GitHub Container Registry. Use independent, versioned database migrations. Explicitly approved in decision 28/35.

## Consequences
Preserve the single active engine node MVP and provider portability. Exact topology, image boundaries, configuration precedence, migration tooling, deployment profiles, sizing, supply-chain controls and proposed DEP-001–016 requirements remain pending validation. Supersedes the pending deployment entry in adr-register.md. No implementation or infrastructure provisioning authorized.
