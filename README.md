# Software Engineer → Research Software Engineer

A practical, portfolio-driven roadmap toward **Research Data Engineering, Research Software Engineering (RSE), and AI-powered scientific infrastructure**.

> **Core proposition:** Bridge field data collection, spatial and statistical computing, automated quality assurance, reproducible research, and carefully governed AI orchestration.

This repository is both a learning plan and the specification for a flagship portfolio project: a self-hostable research workflow platform demonstrated through a synthetic climate-and-health study.

## Start here

- **[Open the live roadmap website](https://riancintiyo.github.io/research-software-engineer-road-map/)** — after enabling GitHub Pages with GitHub Actions (Settings → Pages).
- [14-week plan](docs/roadmap.md)
- [Weekly checklist](docs/weekly-checklist.md)
- [Phase guides](phases/)
- [Flagship climate-health project](projects/climate-health-demo.md)
- [Platform architecture](docs/platform-architecture.md)
- [Career strategy](docs/career-strategy.md)
- [References and documentation](resources/README.md)
- [Decision log](docs/decision-log.md)

## Career direction

The roadmap is intentionally staged:

1. **Research data systems:** build reliable survey, field-data, and QA systems.
2. **Research software engineering:** build reusable scientific pipelines and integrations.
3. **AI-powered scientific infrastructure:** orchestrate approved research workflows through an open, self-hostable platform.

The 14 weeks are a focused learning and portfolio sprint, not a promise of mastery across survey methodology, epidemiology, GIS, statistics, and AI. The goal is one coherent, well-tested vertical slice.

## The 14-week sequence

| Phase | Weeks | Main outcome |
|---|---:|---|
| 1. Survey engineering | 1–2 | Version-controlled offline household survey |
| 2. Geospatial engineering | 3–4 | Spatial validation, sampling CLI, map package |
| 3. Research data engineering | 5–8 | Ingestion, HFC/QA, normalized data, Stata export |
| 4. Governance and reproducibility | 9–10 | Protected, auditable, reproducible pipeline |
| 5. AI workflow orchestration | 11–12 | AI coordinator invoking approved tools |
| 6. Open-source productization | 13–14 | Self-hostable platform prototype and portfolio |

Privacy, testing, documentation, and reproducibility are cross-cutting requirements from week one.

## Working principles

- Preserve source data; never silently alter raw observations.
- Treat AI output as a proposal, not a scientific finding.
- Use deterministic code for validation, transformations, calculations, and execution.
- Make methodological decisions visible and researcher-approved.
- Keep personally identifiable and sensitive data out of public demos and LLM prompts.
- Prefer mature tools (ODK/Kobo, Stata/R, QGIS) over rebuilding them.
- Make every result traceable to input versions, code, parameters, tools, and approvals.
- Design integrations as optional adapters; avoid coupling the platform to one vendor.

## Suggested weekly effort

Target 15–20 focused hours per week. If time is tighter, extend the schedule rather than skipping validation, security, or documentation.

## Repository status

This is a learning and prototype specification. It is not a production-ready clinical, epidemiological, survey, or data-governance system. All sample data must be synthetic or explicitly licensed for the intended use.
