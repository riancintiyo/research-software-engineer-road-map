---
layout: default
title: 14-week roadmap
---

# The 14-week roadmap

This is a focused learning-and-building sprint, not a claim that a learner can master epidemiology, statistics, GIS, survey methodology, software architecture, and AI in fourteen weeks. Target 15–20 hours each week. Extend the calendar rather than skipping testing, research ethics, or documentation.

## Sequence and rationale

| Phase | Weeks | Why it belongs here | Main evidence |
|---|---:|---|---|
| Survey engineering | 1–2 | Research data originates in instruments; poor forms create downstream errors. | Validated XLSForm and offline collection demo |
| Geospatial engineering | 3–4 | Field research often needs spatial sampling, boundaries, and location QA. | Spatial sampling/validation CLI |
| Research data engineering | 5–8 | This is the integration spine: APIs, HFCs, relational data, metadata, and statistical exports. | Reproducible field-to-analysis pipeline |
| Governance and reproducibility | 9–10 | Research data is sensitive and results must be traceable. | Protected research bundle and restore test |
| AI workflow orchestration | 11–12 | AI becomes useful when stable, permissioned operations already exist. | Tool-using assistant with approval gates |
| Open-source productization | 13–14 | Turn reusable learning artifacts into something another team can install. | Self-hostable prototype and public documentation |

## Phase 1 — Survey engineering (Weeks 1–2)

**Why:** Survey definitions determine the shape and quality of every downstream dataset. Understanding forms, skip logic, repeats, offline behavior, and form versions prevents avoidable cleaning work.

Learn XLSForm structure and constraints, KoboToolbox and ODK concepts, Collect/KoboCollect behavior, form testing, external datasets, and automated compilation with pyxform.

**Project:** A household survey with consent, household roster repeat, cascading administrative selection, preloaded respondent codes, GPS capture, and field constraints. Test airplane-mode collection and later synchronization on Android.

**Acceptance:** Form compiles in CI; logic paths are tested; form version is recorded; sample submissions sync; raw exports are retained.

## Phase 2 — Geospatial engineering (Weeks 3–4)

**Why:** Field research often assigns enumerators, selects locations, checks GPS observations, and aggregates results by administrative areas. Spatial mistakes can invalidate field operations or analytical joins.

Learn QGIS, GeoPandas, Shapely, pyproj, GeoJSON, CRS selection, spatial joins, geometry validity, PostGIS basics, and MBTiles.

**Project:** A CLI that loads licensed administrative boundaries and synthetic household candidates, validates CRS and geometries, performs a documented sampling procedure, assigns enumerator zones, and exports GeoJSON plus an offline map package.

**Sampling caveat:** A building footprint is not necessarily a household. Treat it only as a candidate structure unless a researcher validates it as a suitable sampling frame. Record the actual sampling unit, frame, strata, random seed, selection probabilities, replacements, and exclusions.

**Acceptance:** Known test geometries produce expected results; invalid geometries and CRS mismatches are surfaced; output includes method metadata.

## Phase 3 — Research data engineering (Weeks 5–8)

**Why:** API ingestion, QA, relational modeling, metadata, and statistical interoperability form the central engineering capability for the target roles. This phase deserves the most time because reliable pipelines involve retries, corrections, nested records, and metadata—not only downloading a CSV.

Learn FastAPI, HTTP clients, REST/webhooks, incremental synchronization, idempotency, PostgreSQL, data modeling, pandas/Polars, pyreadstat, Stata labels, and DIME-style high-frequency checks.

**Project:** An ingestion service for synthetic Kobo/ODK submissions. Preserve raw payloads; normalize household and repeat-group data into relational tables; run configurable HFC rules; publish supervisor summaries; export labeled Stata .dta tables and a codebook.

**Acceptance:** Duplicate deliveries do not duplicate records; edits/deletions are reconciled; flags identify rules and evidence; export round-trip tests preserve values and labels.

## Phase 4 — Governance and reproducibility (Weeks 9–10)

**Why:** Privacy and provenance are system qualities, not final polish. Design them from week one; use this phase to implement and verify controls.

Learn data minimization, pseudonymization versus anonymization, encryption/key management, RBAC, retention, backup/restore, checksums, environment capture, RO-Crate, and audit trails.

**Project:** Separate identity/linkage information from pseudonymized research data; enforce roles; record approvals and exports; create a research bundle with inputs, code, parameters, software versions, results, and provenance.

**Acceptance:** No PII in public fixtures/logs; least-privilege tests pass; backup restores; historical analysis can be traced to inputs and code.

## Phase 5 — AI workflow orchestration (Weeks 11–12)

**Why:** AI is valuable when it can call reliable, narrowly scoped operations. Starting with agents before tools and data contracts are stable creates fragile demos.

Learn structured tool calling, MCP concepts, stateful orchestration, prompt injection risks, authorization boundaries, human approval, and workflow execution. Keep deterministic processing in normal services.

**Project:** A research data assistant that lists datasets, inspects schemas, retrieves data dictionaries, runs approved QA checks, summarizes flags with evidence, and requests approval before analytical export.

**Acceptance:** Invalid tool arguments are rejected; read-only tools cannot write; consequential actions require approval; calls are logged; AI explanations link to structured outputs.

## Phase 6 — Open-source productization (Weeks 13–14)

**Why:** A portfolio is more credible when another team can install, run, inspect, and evaluate it. Productization also tests whether the system is modular.

Learn Docker Compose, environment configuration, migrations, CI, health checks, backup/restore docs, release/versioning, contribution guidelines, and issue triage.

**Project:** A single-organization self-hosted deployment with API, database, object storage, worker, dashboard, one survey adapter, one QA workflow, and optional AI provider configuration.

**Acceptance:** A clean machine can follow installation; synthetic demo runs end-to-end; backups restore; configuration is documented; core workflow tests pass.

## Cross-cutting habits

- Keep raw source data immutable.
- Version forms, schemas, code, and workflow configurations.
- Maintain a data dictionary and explicit units.
- Use synthetic data in public examples.
- Treat automated checks as flags for review, not proof of misconduct.
- Keep research design and interpretation under qualified human review.
- Document known limitations and assumptions.
