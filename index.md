---
type: Project
title: Agent Harness Template
description: Complete working template for AI-assisted development harness — CLAUDE.md rules, AGENT.md codebase summary, anti-patterns library, composable skills, and evolution hooks.
status: Active
tags: [ai-harness, claude-code, agentic-engineering, template, skills, anti-patterns, coding-rules]
timestamp: 2026-07-02T00:00:00Z
---

# PROJ-003 — Agent Harness Template

A battle-tested template for AI-assisted development that separates **rules** (what the AI must follow) from **knowledge** (what the codebase is) and **skills** (reusable automations). Used to bootstrap new projects in ~1 hour or retrofit existing ones in ~3 hours.

## Philosophy

Harness > Framework — ships working agent loop, not assembly required.

## File Structure

- `CLAUDE.md` — Rules for AI (project name, stack, hard constraints)
- `AGENT.md` — Codebase summary (directory map, rules, invariants)
- `.github/copilot-instructions.md` — Copilot-specific rules (optional)
- `.out-of-scope/ADR-*.md` — Rejected approaches
- `.claude/skills/` — Reusable skills (anti-patterns, schema-migration, code-review)

## Setup Paths

- **New Project (1 hour):** Copy template → edit CLAUDE.md, AGENT.md, anti-patterns.json
- **Existing Project (2-3 hours):** Day 1: CLAUDE.md, Day 2: AGENT.md, Day 3+: skills + anti-patterns

## Connections

- Related: [[AI-079]]–[[AI-084]] — Agent Harness Architecture
- Related: [[AI-085]]–[[AI-091]] — Skills Practice
- Related: [[AI-070]] — Out-of-Scope ADR Pattern
