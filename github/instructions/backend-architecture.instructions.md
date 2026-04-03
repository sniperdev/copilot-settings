---
applyTo: "**/*.ts,**/*.tsx,packages/backend/**,plugins/**/backend/**"
---

# Backend architecture instructions

## For evolving backend workflows
- When requirements grow over time, do not append new logic blindly.
- First assess whether the new capability belongs in an existing shared pipeline.
- If provider flow and consumption flow share ingestion, normalization, matching, generation, publication, or reporting, extract those steps into reusable modules.
- Keep flow-specific differences behind adapters, strategy functions, or configuration objects.

## Required module boundaries
- `types/` for exported domain types and interfaces.
- `services/import/` for data ingestion from CSV, APIs, or Backstage.
- `services/matching/` for normalization and entity matching.
- `services/generation/` for YAML and report generation.
- `services/publish/` for GitLab publication and Backstage registration.
- `workflows/` or `orchestrators/` for composing steps.

## Do not do this
- Do not keep exported interfaces in service files.
- Do not create two near-identical flows if they differ only by source mapping rules.
- Do not mix file IO, API fetching, transformation, and publishing in a single module.
- Do not introduce abstractions with no second use case, but do extract obvious reusable logic.

## Before implementation
Always answer:
1. What is shared?
2. What is specific?
3. Do we reuse, extend, or refactor?