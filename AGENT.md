# AGENT.md — Root Directory Intent Layer

**Synthesis:** AI-074 (Intent Layers)

> **What this file is:** A token-efficient architectural summary for AI agents. Instead of crawling files repeatedly, the agent reads this first to understand structure, rules, and patterns. One per major directory; update after significant refactors.
>
> **For new projects:** Start minimal and grow as the project takes shape. Even a partial AGENT.md saves tokens later.
> **For existing projects:** Write the root AGENT.md first, then add per-directory files for directories AI touches most. Identified as highest-impact/easiest-to-implement for codebases >20K tokens. Can be auto-generated via `/intent-layer` skill.
> 
> **Update cadence:** After major refactors, schema changes, or when you notice Claude repeating the same questions about structure.

---

## What This Project Does

[PROJECT-SPECIFIC — 2–3 sentences. What does the software do? Who uses it? What problem does it solve?]

---

## Directory Map

| Directory | Role |
|-----------|------|
| `src/` | [PROJECT-SPECIFIC — e.g., "Application source code"] |
| `src/api/` | [PROJECT-SPECIFIC — e.g., "HTTP route handlers — thin, delegate to services"] |
| `src/services/` | [PROJECT-SPECIFIC — e.g., "Business logic — no direct DB or HTTP here"] |
| `src/db/` | [PROJECT-SPECIFIC — e.g., "Data layer — all DB access goes through here"] |
| `src/adapters/` | [PROJECT-SPECIFIC — e.g., "External dependency interfaces + production adapters"] |
| `tests/` | [PROJECT-SPECIFIC — e.g., "Integration tests at module seams"] |
| `.out-of-scope/` | Rejected approaches — read before proposing solutions |
| `CLAUDE.md` | Full AI instruction set for Claude Code sessions |
| `.github/copilot-instructions.md` | AI instruction set for GitHub Copilot |

---

## Critical Rules (Read Before Touching Anything)

[PROJECT-SPECIFIC — the 3–5 things that will cause the most damage if an AI gets them wrong]

- [Example: "Never write to the `users` table directly — always call `getOrCreateUser()`"]
- [Example: "The `adapters/` directory defines interfaces — never put business logic here"]
- [Example: "All DB queries must go through `src/db/` — never import the DB client elsewhere"]

---

## Anti-Patterns (Things AI Commonly Gets Wrong Here)

[PROJECT-SPECIFIC — patterns that look reasonable but are architecturally wrong for this codebase]

- [Example: "Don't add try/catch inside service functions — errors bubble up to the API layer handler where they're logged/formatted. Catching internally hides state from the handler."]
- [Example: "Don't create new utility files in `src/` root — utilities belong in `src/utils/` if shared across 3+ modules, otherwise co-locate with the code using them."]
- [Example: "Don't write validation logic in the route handler — it belongs in the service layer. Routes are thin."]

**Why this matters:** These patterns look correct to an LLM because they're common in tutorials, but they violate the architectural decisions you've made. Documenting them prevents Claude from reinventing reasonable-but-wrong approaches.

---

## Global Invariants

[PROJECT-SPECIFIC — rules that must hold everywhere, always]

- [Example: "Every API response follows the `{ data, error, meta }` envelope shape"]
- [Example: "All timestamps are UTC, stored as ISO 8601 strings"]
- [Example: "Authentication is checked at the route layer — never inside services"]

---

## Key Entry Points

[PROJECT-SPECIFIC — where to start reading when unfamiliar with this codebase]

- [Example: "`src/index.ts` — server startup and middleware registration"]
- [Example: "`src/api/routes.ts` — all route definitions in one place"]
- [Example: "`src/services/` — business logic; read this to understand what the app does"]

---

## Supplementary Tools

**Intent Layers vs. Code Review Graphs** — Two approaches to reduce token overhead on large codebases:

### Intent Layers (AGENT.md files) — Recommended
- **Best for:** Most projects, especially existing codebases
- **How:** Document structure, rules, anti-patterns, invariants in readable markdown
- **Cost:** Human time to write once, then minimal maintenance
- **Benefit:** Forces you to articulate architecture; catches AI mistakes early
- **Maintenance:** Update after major refactors

### Code Review Graphs — For highly interconnected codebases
- **Best for:** Large projects where blast radius analysis matters; complex dependency chains
- **How:** MCP server builds semantic graph (functions, imports, relationships)
- **Cost:** Initial setup + graph maintenance
- **Benefit:** Faster context retrieval; automated blast radius analysis
- **Trade-off:** More infrastructure; modest token savings; primarily speeds up discovery

**Recommendation:** Start with Intent Layers (AGENT.md). Only add Code Review Graphs if Claude frequently asks "what calls this?" or you're doing large refactors across interconnected modules.
