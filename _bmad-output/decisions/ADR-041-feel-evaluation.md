# ADR-041 — FEEL Evaluation (D06)

Status: Accepted
Date: 2026-12-10
Decision owner: Product Owner

## Decision
Use an independent evaluator abstraction with experimental selection prioritizing native .NET execution. Support an intermediate functional FEEL subset with incremental versioned expansion. Evaluate immutable precompiled ASTs, with future optimizations. Use a dedicated FEEL type system leveraging compatible CLR types. Adopt Decimal128-compatible decimal semantics, with concrete representation selected experimentally. Use strict dynamic typing, explicit conversions and normative coercions. Preserve FEEL three-valued logic. Handle evaluation errors contextually, creating incidents for invalid gateway and execution results. Supply immutable, isolated, explicit variable contexts. Support only approved native functions in the MVP, with future extensibility. Supply explicit temporal context and preserve historical results. Preserve distinct FEEL temporal types and use UTC for scheduling instants. Use selectively typed JSON serialization. Enforce hybrid operation, time, memory and complexity budgets. Bound compiled expression caches by published definition and semantic version. Version capability profiles and FEEL semantics independently. Instrument with OpenTelemetry, structured diagnostics and sensitive-data protection.

## Consequences
Preserve isolated scopes, explicit mappings, deterministic replay without reevaluation, and published definition compatibility. Exact function catalog, normative fixtures, evaluator selection, numeric representation, serialization contracts, resource budgets, cache sizing and FEL-001–020 acceptance criteria remain pending review and validation. No implementation or POC authorized.
