---
layout: default
title: Phase 5 — AI orchestration
---

# Phase 5 — AI workflow orchestration

**Weeks 11–12 · AI as a controlled interface**

## Why you need this phase

The goal is AI-powered scientific infrastructure, but AI should not replace statistical packages, GIS engines, or validation code. Its strongest role is to help researchers discover available data, plan approved operations, coordinate tools, explain outputs, and request human decisions.

Build this after reliable tools exist.

## Learning objectives

### Tool contracts

Every tool needs a clear purpose, typed input/output schema, permission level, error behavior, timeout, and audit record. Start with normal Python APIs. Add MCP as a standardized interface for exposing selected tools to compatible AI clients.

### Agent orchestration

Learn structured tool calling, state, routing, retries, conditional flows, and human-in-the-loop checkpoints. A single coordinator is enough for the first prototype. Do not begin with a large autonomous multi-agent network.

LangGraph can manage stateful agent interactions. Prefect or another workflow engine can execute deterministic data pipelines. Keep these responsibilities separate.

### Safety and scientific boundaries

- Read-only inspection tools should not have write permissions.
- The model must not receive unrestricted shell or arbitrary SQL access.
- Consequential execution requires explicit approval.
- Tool arguments must be validated.
- Sensitive data must not be sent to an LLM unless approved by the organization.
- AI-generated interpretation must cite structured outputs and communicate uncertainty.
- Researchers remain responsible for scientific design and interpretation.

## Project example: Research Data Assistant

Researcher: "Inspect the newest household submissions and summarize possible data quality problems."

The coordinator resolves the project and permissions, calls read-only inspection, invokes a predefined QA workflow, retrieves flags and triggering rules, summarizes findings without changing source data, and asks for supervisor approval before consequential actions.

For a Stata export request, the agent inspects schema and metadata, proposes target tables and labels, then requests approval before generating the export.

## Initial tool registry

| Tool | Permission | Approval |
|---|---|---|
| `list_projects` | Read | No |
| `list_datasets` | Read | No |
| `inspect_dataset` | Read | No |
| `get_data_dictionary` | Read | No |
| `run_quality_checks` | Execute predefined checks | Policy-dependent |
| `get_quality_report` | Read | No |
| `prepare_stata_export` | Prepare | Review |
| `execute_approved_export` | Write/export | Yes |
| `generate_report_draft` | Create draft | Usually no |
| `publish_report` | Publish | Yes |

## Tools and why they matter

| Tool/topic | Why learn it |
|---|---|
| LLM structured tool calling | Select known operations instead of inventing code |
| MCP | Standard interface for selected tools, resources, and prompts |
| LangGraph | Stateful coordination and approval checkpoints |
| Prefect | Reliable execution of data tasks, retries, and logs |
| JSON Schema / Pydantic | Validate tool inputs and outputs |
| Audit and policy layer | Retain authorization outside the model |

## Action plan

- [ ] Define typed contracts for 5–8 tools.
- [ ] Implement tools as backend services first.
- [ ] Add a read-only coordinator.
- [ ] Connect a deterministic QA workflow.
- [ ] Add approvals for exports and publishing.
- [ ] Add structured errors and execution IDs.
- [ ] Test invalid arguments and unauthorized access.
- [ ] Test prompt injection in dataset descriptions and uploaded metadata.
- [ ] Ensure AI explanations are grounded in QA output objects.
- [ ] Record model/provider configuration without logging secrets.

## Acceptance criteria

- Agent can inspect data and run predefined checks.
- It cannot bypass service authorization.
- It cannot execute arbitrary shell commands or SQL.
- Consequential actions have approval records.
- AI summaries reference concrete QA results.
- Pipeline remains usable without AI.

## References

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)
- [Prefect](https://docs.prefect.io/)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
