---
layout: default
title: Flagship project — Climate and health
---

# Flagship project: Climate & health research data infrastructure

## Purpose

Demonstrate the complete research data lifecycle using a synthetic climate-and-health study. This is an engineering portfolio demonstration, not an epidemiological study and not evidence that climate variables cause changes in disease incidence.

## Example research question

How are weekly rainfall, temperature, and humidity associated with reported dengue incidence across selected administrative areas in Central Java?

A qualified researcher must specify and approve study design, outcome definition, exposure windows, lag structure, confounders, spatial and temporal units, model family, diagnostics, and interpretation.

## Data sources

| Dataset | Demonstration source | Shape |
|---|---|---|
| Household baseline | Synthetic XLSForm submissions | Household and repeat tables |
| Climate observations | Simulated MQTT sensor stream | Time-stamped station observations |
| Dengue surveillance | Synthetic aggregate records | Weekly counts per area |
| Population denominators | Synthetic or licensed reference data | Annual area totals |
| Administrative boundaries | Licensed public boundary dataset | Versioned polygons |

Do not use real health records or identifiable household data in the public demo. Document license and attribution for every non-synthetic geography dataset.

## End-to-end workflow

1. Design and compile the XLSForm.
2. Collect synthetic submissions through Kobo/ODK.
3. Produce simulated environmental readings.
4. Ingest both streams while preserving raw records.
5. Normalize survey repeats and validate schemas.
6. Run HFC checks and publish reviewable flags.
7. Associate climate observations with approved spatial units and time periods.
8. Execute researcher-approved Stata/R analysis.
9. Publish reviewed spatial and statistical outputs in a Leaflet dashboard.
10. Generate a Quarto PDF report.
11. Package inputs, code, parameters, versions, outputs, and provenance metadata.

## Example application-level observation record

```json
{
  "station_id": "station_001",
  "observed_at": "2026-06-01T08:00:00Z",
  "property": "air_temperature",
  "value": 28.5,
  "unit": "Cel",
  "location": {
    "type": "Point",
    "coordinates": [109.9, -7.35]
  },
  "source": "synthetic-sensor-simulator"
}
```

This is an illustrative application record, not a complete OGC SensorThings API payload.

## Expected user experience

- **Research overview:** objectives, period, geography, variable definitions, availability.
- **Field monitoring:** submissions, sync status, enumerator progress, sensor status, QA flags.
- **Analysis:** dataset versions, statistical outputs, diagnostics, spatial layers, review notes.
- **Reports and provenance:** report versions, execution history, sources, code versions, parameters, approvals, downloadable package.

## Minimum acceptance criteria

- Synthetic demo data loads through a documented process.
- Ingestion is idempotent and raw payloads are preserved.
- QA flags are deterministic and explainable.
- Spatial outputs pass known-fixture tests.
- Statistical output is produced by the configured statistical package, not an LLM.
- Reports are generated from validated artifacts.
- Provenance connects report to inputs, code, parameters, and run.
- AI summaries distinguish association from causation and disclose uncertainty.
- No direct identifiers are present in public repository.

## Stretch goals

- Simulated OGC SensorThings-compatible endpoint.
- QGIS Processing model.
- OGC API Features endpoint.
- Workflow package using Common Workflow Language.
- RO-Crate export.
- AI-assisted query and workflow planning.
