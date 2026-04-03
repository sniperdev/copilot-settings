---
name: backstage-evolving-feature
description: Use when implementing a backend feature that is growing over time and may overlap with existing flows. Prioritize shared pipelines, reusable modules, and small architectural refactors before duplication.
user-invocable: true
---

Use this skill for evolving backend tasks where new requirements arrive incrementally.

## Goals
- Prevent duplicated flows.
- Keep architecture reusable as scope grows.
- Separate shared pipeline steps from flow-specific differences.

## Workflow
1. Inspect current modules.
2. Identify overlap with existing workflows.
3. Decide whether to reuse, extend, or refactor.
4. Implement shared core first.
5. Implement flow-specific adapters second.
6. Keep reporting, generation, publication, and matching separate.

## Heuristics
- If two flows share most steps, extract a shared pipeline.
- If a type is exported, move it to a dedicated type file.
- If a helper can be reused, move it to a helper module.
- If a service mixes too many concerns, split it by responsibility.

## Prompt starter
Use this structure:
- Existing workflow:
- New requirement:
- Shared steps:
- Specific steps:
- Expected reusable modules:
- Non-goals: