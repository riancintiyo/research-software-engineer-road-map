---
layout: default
title: Weekly checklist
---

# Weekly checklist

Mark an item complete only when the artifact exists and its acceptance criteria have been tested.

## Weeks 1–2 · Survey engineering

- [ ] Read XLSForm structure and form design guidance.
- [ ] Build a household questionnaire with a repeat group.
- [ ] Add relevant, constraint, calculate, and external CSV lookup logic.
- [ ] Add consent, respondent IDs, and GPS capture.
- [ ] Compile and validate with pyxform.
- [ ] Test offline collection and synchronization on Android.
- [ ] Version the form and document changes.

**Deliverable:** Validated, version-controlled XLSForm and short mobile demo.

## Weeks 3–4 · Geospatial engineering

- [ ] Learn CRS fundamentals and inspect source metadata.
- [ ] Validate and reproject administrative boundary data.
- [ ] Build spatial joins and point-in-polygon QA.
- [ ] Generate synthetic household candidates.
- [ ] Implement documented sampling with reproducible seed.
- [ ] Export GeoJSON and offline map artifact.
- [ ] Document proxy sampling-frame limitations.

**Deliverable:** Spatial processing CLI with tests and QGIS project.

## Weeks 5–8 · Research data engineering

- [ ] Implement KoboToolbox or ODK API client.
- [ ] Add webhook ingestion or scheduled polling.
- [ ] Preserve raw submissions and implement idempotency.
- [ ] Add reconciliation for edits and deletions.
- [ ] Create normalized household and repeat-group tables.
- [ ] Create data dictionary and codebook.
- [ ] Implement explainable HFC rules.
- [ ] Build supervisor summary dashboard.
- [ ] Export labeled Stata files with pyreadstat.
- [ ] Add export round-trip tests.

**Deliverable:** Field-to-analysis pipeline using synthetic submissions.

## Weeks 9–10 · Governance and reproducibility

- [ ] Define data classification and role matrix.
- [ ] Separate direct identifiers from research responses.
- [ ] Implement pseudonymous IDs and protected linkage.
- [ ] Add access control and audit logs.
- [ ] Define retention, deletion, and disclosure review.
- [ ] Capture checksums, parameters, versions, and execution logs.
- [ ] Produce a research package with provenance metadata.
- [ ] Test backup restoration.

**Deliverable:** Reproducible, privacy-aware research bundle.

## Weeks 11–12 · AI orchestration

- [ ] Define JSON schemas for each exposed tool.
- [ ] Implement read-only dataset inspection tools.
- [ ] Expose approved QA workflow execution.
- [ ] Add coordinator with explicit project context.
- [ ] Add human approval for consequential operations.
- [ ] Test prompt injection and invalid tool requests.
- [ ] Log inputs, tool calls, results, and approvals.
- [ ] Verify AI explanations against structured results.

**Deliverable:** Controlled research data assistant.

## Weeks 13–14 · Open-source productization

- [ ] Create Docker Compose deployment.
- [ ] Document configuration and secrets.
- [ ] Add migrations, health checks, and service logs.
- [ ] Create synthetic demo setup.
- [ ] Add CI for tests, linting, and form validation.
- [ ] Write installation, backup, restore, and upgrade guides.
- [ ] Add license, contribution guide, code of conduct, and security policy.
- [ ] Record end-to-end demonstration.
- [ ] Write architecture decisions and limitations.

**Deliverable:** Self-hostable prototype another research team can evaluate.

## Weekly review

1. What can I demonstrate now that I could not demonstrate last week?
2. Which assumptions need validation by a researcher?
3. Which failure case did I test?
4. What is still manual, and should it remain manual?
5. What evidence can I show in the repository?
