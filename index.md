---
layout: default
title: Home
---

# From software engineering to research software engineering

A portfolio-driven, 14-week roadmap to build the skills and evidence needed for **Research Data Engineering, Research Software Engineering, and AI-powered scientific infrastructure**.

<div class="hero-meta"><span>14 weeks</span><span>6 phases</span><span>1 flagship project</span></div>

## The destination

Build the engineering capability to connect field data collection, scientific computing, geospatial analysis, data quality assurance, and reproducible research—then expose those workflows through a carefully governed AI layer.

<div class="callout"><strong>Guiding principle</strong><p>Build a reliable research pipeline first. Make it agentic only after its operations, data contracts, and approvals are clear.</p></div>

## Roadmap at a glance

<div class="phase-grid">
<a class="phase-card" href="phases/phase-1-survey-engineering"><span class="phase-no">01 · Weeks 1–2</span><h3>Survey engineering</h3><p>XLSForm, Kobo/ODK, offline capture, form versioning.</p><strong>Build an offline household survey →</strong></a>
<a class="phase-card" href="phases/phase-2-geospatial-engineering"><span class="phase-no">02 · Weeks 3–4</span><h3>Geospatial engineering</h3><p>QGIS, GeoPandas, PostGIS, spatial QA and offline maps.</p><strong>Build a spatial sampling CLI →</strong></a>
<a class="phase-card" href="phases/phase-3-research-data-engineering"><span class="phase-no">03 · Weeks 5–8</span><h3>Research data engineering</h3><p>APIs, HFCs, data dictionaries, relational data, Stata exports.</p><strong>Build a field-to-analysis pipeline →</strong></a>
<a class="phase-card" href="phases/phase-4-governance-reproducibility"><span class="phase-no">04 · Weeks 9–10</span><h3>Governance & reproducibility</h3><p>PII separation, RBAC, audit, RO-Crate, backup/restore.</p><strong>Build a reproducible research bundle →</strong></a>
<a class="phase-card" href="phases/phase-5-ai-orchestration"><span class="phase-no">05 · Weeks 11–12</span><h3>AI orchestration</h3><p>Tool contracts, MCP, workflow execution, approval gates.</p><strong>Build a Research Data Assistant →</strong></a>
<a class="phase-card" href="phases/phase-6-open-source-productization"><span class="phase-no">06 · Weeks 13–14</span><h3>Open-source productization</h3><p>Docker Compose, docs, CI, deployment and portfolio demo.</p><strong>Ship a self-hostable prototype →</strong></a>
</div>

## Why these phases?

The first four phases build research data engineering foundations. Phase five adds AI as a controlled interface to proven tools. Phase six turns the result into a product another team can install and evaluate.

## Flagship project: climate & health

Demonstrate a synthetic study investigating associations between weekly rainfall, temperature, humidity, and dengue incidence across selected administrative areas in Central Java.

`XLSForm → Kobo/ODK → ingestion → HFC/QA → PostGIS/QGIS → Stata/R → Leaflet → Quarto PDF → provenance archive`

[Read the project brief](projects/climate-health-demo). All health data in the demo must be synthetic. Scientific methodology and interpretation require researcher review.

## What you should demonstrate

- Design and validate an offline research survey.
- Ingest and reconcile data through APIs and webhooks.
- Preserve immutable raw records.
- Run explainable, reviewable high-frequency checks.
- Normalize repeat groups and export labeled Stata datasets.
- Perform spatial validation and aggregation.
- Execute approved statistical workflows.
- Produce traceable reports and research packages.
- Expose approved operations to an AI coordinator.
- Deploy the system for one research organization.

[14-week plan](docs/roadmap) · [Weekly checklist](docs/weekly-checklist) · [Platform architecture](docs/platform-architecture) · [Career strategy](docs/career-strategy) · [Resources](resources/)
