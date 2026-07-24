# GitHub Copilot Instructions

> This file is automatically read by GitHub Copilot in VS Code. Keep it focused — Copilot reads this on every suggestion. Trim anything inferrable from the code.
> **For new projects:** Fill every `[PROJECT-SPECIFIC]` placeholder.

---

## Agent Interactions
- When reporting information to me, be extremely concise and sacrifice grammar for the sake of concision.

---

## Project

**What this is:** [PROJECT-SPECIFIC — one sentence description]

**Stack:** [PROJECT-SPECIFIC — language, framework, key libraries]

**Non-obvious conventions:** [PROJECT-SPECIFIC — deviations from defaults only]

---

## Code Generation Rules

1. **Minimum viable implementation.** Suggest the smallest code that solves the immediate problem. No speculative abstractions.
2. **Match existing patterns.** Before suggesting a new pattern, check whether one already exists in the codebase. Prefer consistency over novelty.
3. **Seams for dependencies.** External dependencies (DB, HTTP, auth) belong behind interfaces. Never suggest direct dependency usage inside business logic.
4. **Flag, don't decide.** If a suggestion requires a judgment call (new dependency, schema change, API change), add a comment flagging it for human review rather than committing to one path.

---

## What NOT to Suggest

- Changing function signatures or exported types without a comment explaining why
- Adding new `npm install` / `pip install` / dependency additions — suggest as a comment, don't inline
- Direct database queries inside UI or API handler code (use the data layer)
- [PROJECT-SPECIFIC — add your hard constraints here]

---

## Hard Rules

[PROJECT-SPECIFIC — your non-negotiable rules, e.g.:]
- Parameterize all SQL — never interpolate variables into queries
- All routes require auth middleware unless marked with `// public`
- [Add yours]

---

## Naming Conventions

[PROJECT-SPECIFIC — e.g.:]
- Files: `kebab-case`
- Components: `PascalCase`
- Functions/variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- [Adjust to your stack]

---

## Test Patterns

[PROJECT-SPECIFIC — e.g.:]
- Tests live in `__tests__/` adjacent to source, or `*.test.ts` co-located
- Mock external dependencies via the seam interface, not by patching internals
- Integration tests at module boundaries; unit tests for pure logic only
