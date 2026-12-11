---
layout: default
title: Phase 4 — Governance and reproducibility
---

# Phase 4 — Research governance and reproducibility

**Weeks 9–10 · Trust and traceability**

## Why you need this phase

Research systems may handle household, health, income, location, or other sensitive information. A technically correct pipeline can still be unsafe if it exposes identifiers, permits unauthorized exports, loses provenance, or cannot reproduce an earlier result.

Governance is a design constraint from week one. This phase implements and verifies the controls.

## Learning objectives

### Data protection concepts

- **Identifiable data:** direct or indirect information that can identify a person.
- **Pseudonymization:** replacing direct identifiers while retaining separately protected linkage information.
- **Anonymization:** reducing identification risk so people are not reasonably re-identifiable in the intended context.
- **Encryption:** protecting information from unauthorized access; encryption alone does not make data anonymous.

Hashing a predictable identifier is not enough to anonymize it. Exact GPS points may identify households even when names are removed.

### Access and data lifecycle

Learn data minimization, RBAC, least privilege, encryption in transit/at rest, key management, retention, deletion, audit trails, consent constraints, and disclosure review.

Use three logical zones:
1. Identity/linkage vault: direct identifiers and protected mapping keys.
2. Pseudonymized research data: research IDs and study variables.
3. Approved analytical outputs: reviewed/aggregated outputs for a defined audience.

### Provenance and reproducibility

Record dataset IDs, versions, checksums, transformations, code commit, parameters, software versions, execution logs, outputs, timestamps, and human approvals. Study RO-Crate to package research data, code, workflows, and metadata.

## Project example: reproducible research bundle

Take the synthetic household pipeline from Phase 3. Separate identity and research stores; define roles for enumerator, supervisor, analyst, and administrator; audit access and exports; checksum input/output files; version scripts and parameters; document software versions; produce RO-Crate metadata; test backup restoration.

## Tools and why they matter

| Tool/topic | Why learn it |
|---|---|
| PostgreSQL roles/RBAC | Restrict access to the data users need |
| Encryption/key management | Protect sensitive storage and transfer |
| Docker Compose secrets | Avoid baking credentials into images or source |
| Git | Version transformations and workflow definitions |
| Checksums | Detect changes and identify exact artifacts |
| RO-Crate | Package research outputs and metadata for reuse |
| Backup/restore | Demonstrate recoverability, not just backup creation |
| Audit logging | Make access and consequential operations reviewable |

## Action plan

- [ ] Write a data classification and access matrix.
- [ ] Identify direct, indirect, and location identifiers.
- [ ] Separate identity linkage from research records.
- [ ] Implement pseudonymous IDs with protected linkage.
- [ ] Add least-privilege access and audit events.
- [ ] Define retention and deletion behaviors.
- [ ] Capture checksums and workflow metadata.
- [ ] Build RO-Crate metadata for one analysis.
- [ ] Document key rotation and recovery assumptions.
- [ ] Perform a backup restore test.
- [ ] Scan public fixtures and logs for sensitive data.

## Acceptance criteria

- Public examples contain synthetic data only.
- Direct identifiers are segregated and access-controlled.
- Exports have explicit authorization and audit entries.
- Workflow artifacts record inputs, versions, parameters, and code.
- Backup restoration is demonstrated.
- Limitations and residual re-identification risks are documented.

A portfolio implementation is not an institutional compliance certification. Real studies require ethics approval, legal review, data-sharing agreements, security review, and applicable local regulations.

## References

- [World Bank DIME Wiki](https://dimewiki.worldbank.org/)
- [RO-Crate](https://www.researchobject.org/ro-crate/)
- [W3C PROV](https://www.w3.org/TR/prov-overview/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
