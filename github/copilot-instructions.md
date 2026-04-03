# Repository-wide Copilot instructions

## General working style
- Deliver the simplest working solution for the current scope.
- Keep changes narrow and task-focused.
- Do not refactor unrelated code.
- Prefer small files and small functions over long implementation files.
- Avoid verbose logging. Add only minimal logs that help diagnose real failures.
- Prefer simple readable types. Do not place exported domain types inside service implementation files.
- Extract reusable helpers, matching logic, parsing logic, reporting logic, and artifact generation into separate modules when they are likely to be reused.

## Architecture guardrails
- Treat new requirements as extensions of an existing system, not isolated one-off tasks.
- Before implementing a new step, determine whether it should reuse existing modules, extend them, or trigger a small refactor.
- If two flows share most steps, extract a shared pipeline instead of duplicating orchestration.
- Do not create parallel flows when one reusable workflow with adapters or strategies is enough.
- If the current structure no longer fits, stop and propose a minimal refactor plan before continuing.

## Expected implementation order
1. Inspect existing structure.
2. Decide: reuse existing / extend existing / refactor needed.
3. Propose files and responsibilities.
4. Implement shared core first.
5. Implement flow-specific adapters second.
6. Add or update tests.
7. Summarize risks and remaining gaps.

## Code organization rules
- Domain types go into dedicated types files.
- Reusable helpers go into helper or utility modules.
- Parsing, normalization, matching, generation, publication, registration, and reporting should be separate concerns.
- Orchestrators should be thin and compose reusable services.
- Do not mix data fetching, transformation, YAML generation, Git publishing, and reporting in one file.

## Review priorities
- Detect duplication between flows.
- Detect oversized files and functions.
- Detect optional code that is not required right now.
- Detect architecture drift when scope grows over time.

## Refactoring existing code
- When working on already functional code, preserve behavior unless explicitly asked to change it.
- Prefer incremental refactors over rewrites.
- Before refactoring, summarize current behavior and identify duplication, oversized files, and bad module boundaries.
- Separate structural improvements from behavioral changes whenever possible.
- When refactoring someone else's code, prioritize clarity, safety, and small diffs.

## Scaffold and example code rules
- When working in newly scaffolded plugins, treat example code, sample services, demo routes, and tutorial placeholders as temporary starter code.
- If the requested feature replaces the example domain, remove or rename scaffold code instead of appending new parallel code.
- Do not keep sample names like Todo, TodoService, example router, or demo handlers when the real feature has a different domain.
- Prefer replacing scaffold implementations with the real implementation over adding a second service beside the sample one.
- If starter code is still useful structurally, reuse its shape but rename it to the real domain and delete leftover example semantics.
- Before implementing, explicitly state which scaffold files will be removed, renamed, or repurposed.