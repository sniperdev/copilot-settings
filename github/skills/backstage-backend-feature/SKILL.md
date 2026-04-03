---
name: backstage-backend-feature
description: Build or refactor a Backstage backend plugin feature with a core-path-first workflow, minimal logging, and small modules.
user-invocable: true
---

Use this skill when working on a custom Backstage backend plugin or an Express-style backend feature inside Backstage.

## Goals
- Deliver the simplest working feature first.
- Keep code modular and aligned with existing plugin structure.
- Add validation and edge cases only after the base flow is clear.

## Workflow
1. Inspect adjacent plugin files to identify routing, services, config, logging, and test conventions.
2. List the smallest set of files to edit.
3. Implement the happy path first.
4. Add only the validations required by the task.
5. Keep logs minimal and actionable.
6. Update tests only around changed behavior.

## Style rules
- Prefer small files and helper functions over one long implementation file.
- Prefer clear interfaces and local types over long generic-heavy types.
- Do not add feature flags, fallback branches, caching, metrics, retries, or background jobs unless explicitly requested.
- Do not add broad debug logging.
- Do not refactor unrelated code.

## Review checklist
- Is the router thin?
- Is business logic outside the route handler when it grows?
- Is input validated at the boundary?
- Are errors mapped to clear HTTP responses?
- Is the diff limited to the task?

## Prompt starter
Use this structure:
- Task:
- Existing files to inspect:
- Expected API behavior:
- Non-goals:
- Checks to run:
