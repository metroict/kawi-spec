# KAWI Genesis Specification

This repository contains the **authoritative specification** of the KAWI Control Plane.

The KAWI Genesis Specification defines:
- the control-plane authority model
- non-negotiable protocol invariants
- tenant isolation guarantees
- task-based deterministic operations
- what constitutes conformance vs a hard fork

## Normative Authority

This specification is **normative**.

If any implementation, OpenAPI definition, documentation, or operational practice
conflicts with this specification, the implementation is **non-conforming**.

## Scope

This specification is implementation-independent and workload-agnostic.
It defines *what KAWI is*, not how a particular version is coded.

## Versioning

This repository follows strict semantic versioning.
- PATCH (v1.0.x): clarifications and non-normative example updates (no meaning change)
- MINOR (v1.y.0): additive clarifications/extensions that preserve all protocol invariants
- MAJOR (v2.0.0): changes that alter protocol invariants, authority boundaries, or task semantics

See **GOVERNANCE.md** for change control.

## Publishing Model

**Canonical:** GitHub signed tags and releases  
**Formal citation:** Zenodo DOI (one DOI per release)  
**Readable mirror:** docs.metroict.net/spec (read-only)

## Quick Start (Release Discipline)

1. Finalize `SPEC.md`
2. Generate `signatures/KAWI-GENESIS-v1.0.0.sha256` from `SPEC.md`
3. Tag and release: `v1.0.0`
4. Enable Zenodo DOI for this repo and cite the DOI in future releases

---
© 2025 Metro ICT — KAWI Control Plane.
