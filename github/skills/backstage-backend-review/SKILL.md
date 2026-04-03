---
name: backstage-review
description: Use when reviewing evolving backend code for duplication, architecture drift, bad module boundaries, and missing reuse opportunities.
user-invocable: true
---

Use this skill to review backend changes in repositories where requirements grow over time.

## Review checklist
- Is shared logic extracted?
- Did the new requirement extend the existing pipeline instead of copying it?
- Are types in dedicated files?
- Are reusable helpers extracted?
- Is orchestration thin?
- Are generation, publication, registration, and reporting separate?
- Is there optional code that can be deleted?
- Are files too large?

## Output format
- Critical
- Important
- Optional
- Reuse opportunities
- Next refactor candidates