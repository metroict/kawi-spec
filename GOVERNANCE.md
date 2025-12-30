# Governance (KAWI Specification)

This repository contains the **normative** KAWI Genesis Specification.

## Maintainers
Maintainers are designated by Metro ICT and act as stewards of the specification.

## Change Proposals (KIP)
All proposed changes must be submitted as a KAWI Improvement Proposal (KIP) via pull request.

A KIP must:
- state the motivation and scope
- specify affected sections
- classify the change as PATCH, MINOR, or MAJOR
- explicitly state whether any protocol invariant is impacted

## Review & Approval Rules

### PATCH (v1.0.x)
Allowed:
- typos
- clarifications that do not alter meaning
- non-normative example refinements

Approval: **simple majority** of maintainers.

### MINOR (v1.y.0)
Allowed:
- additive clarifications
- optional extensions that preserve all invariants

Approval: **2/3 majority** of maintainers.

### MAJOR (v2.0.0)
Required when:
- any protocol invariant changes
- authority boundaries change
- task determinism requirements change
- tenant isolation guarantees change

Approval: **unanimous** consent of maintainers.

## Cooling-off Period
- MINOR and MAJOR proposals must remain open for review for at least **7 days** before merge.

## Releases
- Releases are made via signed Git tags.
- Release assets must not be replaced.
