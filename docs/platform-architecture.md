---
layout: default
title: Platform architecture
---

# Platform architecture

## Product thesis

Build an open-source, self-hostable research operations and workflow orchestration layer. Connect existing scientific applications; do not attempt to replace them.

## Architectural principles

1. API-first adapters: each integration has a stable contract and can be disabled independently.
2. AI is optional: deterministic workflows remain usable without a model.
3. Raw data is immutable: transformations create new versioned artifacts.
4. Permissions live in services: the model cannot grant itself access.
5. Human decisions remain explicit: methodological choices, release, publication, and sensitive exports require authorized review.
6. Provenance is first-class: results retain lineage to inputs, software, code, parameters, and approvals.
7. Single-organization first: avoid premature multi-tenant complexity.

## Logical architecture

```text
Research workspace (web UI)
        |
        v
Research API + authentication
        |
        +----------------------------+
        |                            |
        v                            v
AI coordinator (optional)       Workflow engine
        |                            |
        v                            v
Tool registry + policy          Deterministic tasks
        |                            |
        +-------------+--------------+
                      |
                      v
              Integration adapters
       +--------------+--------------+
       |              |              |
   Kobo / ODK      Stata / R      QGIS / GIS
       |              |              |
       +--------------+--------------+
                      |
                      v
       PostgreSQL / PostGIS + object store
                      |
                      v
       Dataset registry + provenance archive
```

## Suggested technology choices

| Layer | Initial choice | Reason |
|---|---|---|
| Web | Next.js or lightweight React | Reuse frontend skills |
| API | FastAPI | Python integration ecosystem |
| Database | PostgreSQL + PostGIS | Relational and spatial metadata |
| Object storage | S3-compatible storage or local adapter | Research files and artifacts |
| Queue/workflow | Start with a worker; add Prefect when task graphs/retries warrant it | Avoid premature infrastructure |
| AI | Provider-agnostic tool calling; LangGraph if stateful routing is needed | AI is replaceable and optional |
| Tool protocol | MCP adapter over application APIs | Interoperability with AI clients |
| GIS | QGIS Processing / PyQGIS | Reuse mature GIS functions |
| Statistics | Stata / R / Python adapters | Preserve researchers' preferred tools |
| Reporting | Quarto | Reproducible multi-format reporting |
| Deployment | Docker Compose | Practical single-server setup |

## Service boundaries

- **Project service:** study metadata, roles, protocol references, configuration.
- **Source connectors:** authentication, API-specific behavior, event normalization; preserve original payloads.
- **Dataset registry:** versions, schema, dictionary, quality state, license/classification, checksums, storage references.
- **QA service:** versioned deterministic rules; flags include rule ID, evidence, severity, and review status.
- **Workflow service:** approved task graphs, state, retries, parameters, logs, outputs.
- **Scientific adapters:** Stata, R, QGIS, Python, and Quarto in isolated, permission-controlled environments.
- **AI coordinator:** project context and authorized tool contracts; no direct raw filesystem access.
- **Provenance service:** source datasets, transformations, software, approvals, runs, generated artifacts.

## Data zones

- **Raw:** immutable source submissions and observations.
- **Curated:** validated, normalized, pseudonymized as appropriate.
- **Analytical:** study-specific datasets prepared under approved protocol.
- **Outputs:** maps, tables, reports, and packages subject to disclosure review.

## Initial single-organization deployment

Start with API, PostgreSQL/PostGIS, object storage, worker, and web UI. Keep Stata, QGIS, and AI integrations optional. Use separate workers/containers for heavy scientific dependencies. Document license requirements for commercial software such as Stata.

## Security boundaries

- No unrestricted shell, SQL, or filesystem tool for the LLM.
- Validate tool input and output.
- Use least privilege and secrets management.
- Restrict sensitive data egress to AI providers.
- Audit export, linkage, and publication actions.
- Test restore, not only backup creation.
- Treat data values and uploaded metadata as untrusted input.

## Architecture decisions to revisit

- Prefect versus simpler worker queue.
- Object storage implementation.
- Identity provider and organizational SSO.
- Whether separate provenance storage is needed.
- MCP server topology and transport.
- Multi-organization support only after a real need exists.
