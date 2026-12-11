---
layout: default
title: Decision log
---

# Decision log

| Decision | Current position | Reason | Revisit when |
|---|---|---|---|
| Product scope | Integration/orchestration layer, not replacement apps | Mature tools already exist | A concrete gap cannot be served by adapters |
| First deployment | Single organization | Limits early identity/isolation complexity | Multiple organizations need shared service |
| Survey platforms | Learn Kobo and ODK; operate one first | Avoid duplicate infrastructure effort | A target user requires the second |
| Workflow execution | Deterministic service first; Prefect when useful | Reliability before agent complexity | Workflow graph/retry needs justify engine |
| AI architecture | Single coordinator and controlled tools | Easier to test and secure | Independent stateful capabilities are needed |
| Tool integration | Application APIs first, MCP adapter second | Keep non-AI clients supported | External AI clients need protocol access |
| Data examples | Synthetic publicly | Avoid exposing participant information | Approved/licensed data release exists |
| Sampling | Researcher-approved frame and design | Building footprints are not necessarily households | A validated household frame is available |
| Statistics | Stata/R/Python as execution engines | Preserve scientific computation in trusted tools | A method requires another engine |
| Provenance | Inputs, code, parameters, outputs, approvals | Reproducibility and audit | Institution mandates another standard |
