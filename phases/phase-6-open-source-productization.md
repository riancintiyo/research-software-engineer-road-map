---
layout: default
title: Phase 6 — Open-source productization
---

# Phase 6 — Open-source productization and self-hosting

**Weeks 13–14 · From portfolio to reusable infrastructure**

## Why you need this phase

Your longer-term ambition is software that NGOs, academic labs, policy think tanks, and independent research groups can deploy on their own infrastructure. A working demo is not enough: another team needs to install, configure, understand, operate, back up, and update it.

## Product boundary

Do not rebuild Kobo/ODK, Stata/R, QGIS, or sensor platforms. Build the integration and orchestration layer around them.

The platform owns project metadata, dataset registry, integration adapters, QA orchestration, workflow execution records, approvals, audit events, AI-assisted interaction, and research provenance.

It does not own statistical or GIS algorithms that mature external applications already provide.

## Project example: single-organization research workbench

Create a Docker Compose deployment with API, PostgreSQL/PostGIS, S3-compatible or local object storage, worker/workflow service, web dashboard, and optional AI provider configuration.

Include one end-to-end synthetic climate-health workflow. Keep deployment single-organization initially; multi-tenancy adds isolation and authorization complexity.

## Tools and why they matter

| Tool/topic | Why learn it |
|---|---|
| Docker Compose | Reproducible, approachable single-server installation |
| PostgreSQL migrations | Evolve schemas safely between releases |
| GitHub Actions | Test and publish changes automatically |
| Health checks and logs | Help small teams diagnose failures |
| Backup/restore | Protect research work |
| Semantic versioning | Communicate compatibility and upgrades |
| Docs and issue templates | Make contribution and support manageable |
| License and security policy | Clarify reuse and vulnerability reporting |

## Action plan

- [ ] Define MVP boundary and supported integrations.
- [ ] Create Docker Compose and example environment file.
- [ ] Add database migrations and health checks.
- [ ] Configure persistent volumes and backup scripts.
- [ ] Add CI for tests, lint, form validation, and build.
- [ ] Write clean-install guide.
- [ ] Write backup, restore, upgrade, and troubleshooting guides.
- [ ] Add an open-source license after reviewing dependencies and adoption goals.
- [ ] Add contribution, code of conduct, and security reporting guidance.
- [ ] Create synthetic demo seed and end-to-end script.
- [ ] Record product walkthrough.
- [ ] Test installation on a fresh machine or VM.

## Acceptance criteria

- New user can follow installation guide from a clean host.
- Synthetic demonstration runs end-to-end.
- No real participant data or secrets are included.
- Backup and restoration are tested.
- Integrations are optional and documented.
- Platform has a clear license and support boundary.
- Reviewer can understand architecture and limitations.

## Incremental release strategy

- v0.1: CLI ingestion and QA.
- v0.2: Kobo/ODK adapter.
- v0.3: dataset registry and labeled statistical export.
- v0.4: monitoring dashboard.
- v0.5: workflow orchestration and execution history.
- v0.6: GIS integration.
- v0.7: optional AI coordinator.
- v0.8: provenance/research package.
- v1.0: stable single-organization self-hosted release.

## References

- [Docker Compose](https://docs.docker.com/compose/)
- [GitHub Actions](https://docs.github.com/actions)
- [Semantic Versioning](https://semver.org/)
- [Choose an open-source license](https://choosealicense.com/)
