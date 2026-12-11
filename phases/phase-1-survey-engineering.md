---
layout: default
title: Phase 1 — Survey engineering
---

# Phase 1 — Field data collection and survey engineering

**Weeks 1–2 · Foundation**

## Why you need this phase

Research data quality starts before the first interview. Poorly designed forms create ambiguous variables, invalid combinations, missing identifiers, inconsistent repeat structures, and expensive cleaning work. An RSE needs to understand the instrument that produced the data—not only the API that exports it.

## Learning objectives

### XLSForm

Understand the workbook structure: survey, choices, and settings. Learn question types, names and labels, groups, repeat groups, calculations, constraints, relevance/skip logic, choice filters, external datasets, and multilingual labels.

- `relevant`: display a question or group only when its condition is true."
- `constraint`: prevent invalid values and provide useful feedback."
- `calculate`: derive values using explicit, tested expressions."
- Repeat groups preserve one-to-many structures such as household members.
- External CSV datasets can preload reference information where supported.

### KoboToolbox and ODK

Learn the shared XLSForm ecosystem, then understand platform-specific differences. KoboToolbox is useful for hosted collection and integration practice. ODK Central is useful for self-hosted infrastructure and administration. ODK Collect/KoboCollect provide Android field collection, including offline work.

Do not deploy both servers initially. Start with hosted collection; deploy ODK Central as a separate infrastructure exercise only after the instrument works.

### Offline collection and form lifecycle

Test airplane mode, local storage, submission queueing, later synchronization, attachments, device time, GPS permissions, and form updates. Keep form versions identifiable so every submission can be linked to the instrument version used.

## Project example: Central Java household baseline survey

Build a synthetic household survey containing consent and eligibility, household identification, administrative hierarchy, household characteristics, household roster repeat group, asset repeat group, validation constraints, GPS capture, and preloaded synthetic respondent IDs.

Use synthetic data only. Do not capture real names, phone numbers, or precise home locations for a public demo.

## Tools and why they matter

| Tool/topic | Why learn it |
|---|---|
| XLSForm | Portable, versionable survey definitions used by ODK/Kobo |
| pyxform | Compile and validate forms automatically in development and CI |
| KoboToolbox | Common hosted field-data platform and API integration target |
| ODK Central | Understand self-hosting, project administration, and operations |
| ODK Collect / KoboCollect | Understand enumerator experience and offline behavior |
| Git/GitHub Actions | Review form changes and prevent invalid survey releases |

## Action plan

- [ ] Create a hosted KoboToolbox project.
- [ ] Read XLSForm and platform-specific function documentation.
- [ ] Build the household survey.
- [ ] Add a synthetic external CSV.
- [ ] Add `relevant`, `constraint`, and `calculate` logic."
- [ ] Compile with pyxform.
- [ ] Test on Android offline.
- [ ] Sync submissions and export sample data.
- [ ] Add form versioning and change log.
- [ ] Optionally deploy ODK Central with Docker Compose and document backups.

## Acceptance criteria

- Form compiles without errors.
- Logic paths are tested.
- Repeat records retain parent identifiers.
- Offline submissions synchronize.
- Each submission can be associated with a form version.
- Demo respondent data is synthetic.

## Defer

Do not build a custom mobile survey app, complex enumerator navigation, or a production multi-server collection cluster.

## References

- [ODK XLSForm documentation](https://docs.getodk.org/xlsform/)
- [KoboToolbox Support](https://support.kobotoolbox.org/)
- [pyxform](https://github.com/XLSForm/pyxform)
- [ODK Central deployment](https://docs.getodk.org/central-install/)
