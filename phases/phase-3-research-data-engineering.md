---
layout: default
title: Phase 3 — Research data engineering
---

# Phase 3 — APIs, high-frequency checks, and statistical interoperability

**Weeks 5–8 · Core specialization**

## Why this is the most important phase

This phase connects software engineering to research operations. APIs, data modeling, ingestion reliability, quality monitoring, codebooks, and statistical exports are central capabilities for Research Data Engineer, Survey Systems Developer, and Data Systems Specialist roles. It deserves four weeks: reliable pipelines involve retries, corrections, nested records, and metadata—not only downloading a CSV.

## Learning objectives

### API integration

Learn authenticated REST APIs, pagination, incremental synchronization, webhooks, retries, rate limits, timeouts, idempotency, and reconciliation. Build an adapter for KoboToolbox or ODK Central first; add the other after the adapter contract is stable.

Kobo REST Services can push new submissions to an external endpoint. Do not assume every source change is pushed: plan periodic reconciliation for edits, deletions, and missed deliveries.

### High-frequency checks (HFCs)

HFC is a fieldwork quality monitoring practice, not merely generic anomaly detection. Design checks with the instrument and research team.

Examples: duplicate/unknown IDs, interview duration outliers, missingness by question/enumerator/day, invalid response combinations, GPS outside assigned areas, unusual enumerator patterns, repeat-count inconsistencies, and synchronization issues.

A flag is a prompt for investigation, not proof of misconduct. Include triggering rule, evidence, severity, and resolution status. Researchers and supervisors determine the meaning and response. Study IPA's `ipacheck` Stata package rather than reinventing every check.

### Relational data and repeat groups

Do not flatten all repeat groups into one giant table. Model parent and child entities with stable keys:
- `households`: one row per household.
- `household_members`: one row per member, with `household_id` foreign key.
- `household_assets`: one row per asset, with `household_id` foreign key.

Preserve source submission IDs and form versions so transformations can be traced.

### Data dictionaries and Stata interoperability

Build a data dictionary containing variable name, label, meaning, type, unit, valid range, missing-value convention, source question, and form version.

Export appropriate tables to Stata `.dta` with variable and value labels. Understand storage types, date formats, missing values, string limits, and multiple tables. Use pyreadstat or pandas Stata export, then read exports back and compare values and metadata.

## Project example: field-to-analysis pipeline

Build a FastAPI service and worker that receives test webhooks and/or polls the source API, stores immutable raw payloads, deduplicates deliveries, reconciles edits/deletions, normalizes household and repeat data, runs configurable HFC rules, publishes a supervisor summary, and exports labeled Stata datasets and a codebook.

## Tools and why they matter

| Tool/topic | Why learn it |
|---|---|
| Python + FastAPI | Research integration services and APIs |
| requests/httpx | HTTP clients with explicit timeouts and retries |
| PostgreSQL | Transactional storage and relational modeling |
| pandas/Polars | Tabular transformations and profiling |
| pyreadstat | Statistical file interoperability and metadata |
| Stata | Common social-science analysis environment |
| Streamlit/Metabase | Supervisor view without overinvesting in frontend |
| GitHub Actions | Automatically test adapters, transformations, and form builds |

## Action plan

- [ ] Define a source adapter interface.
- [ ] Implement authentication and pagination.
- [ ] Build webhook endpoint with appropriate secret validation.
- [ ] Store raw payloads before transformation.
- [ ] Add idempotency keys and reconciliation.
- [ ] Normalize repeat groups into relational tables.
- [ ] Create data dictionary and codebook generation.
- [ ] Implement configurable HFC rules.
- [ ] Build a supervisor report/dashboard.
- [ ] Export labeled household and member `.dta` files.
- [ ] Read exports back and test labels, types, dates, and values.

## Acceptance criteria

- Duplicate deliveries do not create duplicate records.
- Source edits/deletions are detected through reconciliation.
- Raw source payloads remain preserved.
- Repeat groups retain parent-child relationships.
- HFC flags are explainable and reviewable.
- Stata export preserves key labels and values.
- Pipeline execution is logged and reproducible from versioned input.

## References

- [KoboToolbox Support/API](https://support.kobotoolbox.org/)
- [ODK Central API](https://docs.getodk.org/central-api/)
- [World Bank DIME Wiki](https://dimewiki.worldbank.org/)
- [DIME High Frequency Checks](https://dimewiki.worldbank.org/High_Frequency_Checks)
- [IPA ipacheck](https://github.com/PovertyAction/ipacheck)
- [pyreadstat](https://github.com/Roche/pyreadstat)
- [Stata Python integration](https://www.stata.com/python/)
