# Implementation Plan: Org-Level AI Code Quality + Token Efficiency

*Synthesized from knowledge base entries AI-003, AI-004, AI-022–AI-029, AI-070, AI-072–AI-084*

---

## Tier 1 — Foundation (Do These First)

These are prerequisites. Skipping them means AI makes quality problems *worse*, not better.

**1. Test harness before any AI refactoring** `[AI-029]`
You cannot AI-refactor your way out of a broken codebase without first establishing tests. Write integration tests at module seams (boundaries between components). Tests don't need to prove correctness — they need to catch when a change breaks something. This is the safety net that makes everything else possible.

**2. CLAUDE.md baseline rules on every project** `[AI-003]`
Four rules that eliminate the most common LLM coding failure modes:
- Don't assume — surface confusion and tradeoffs
- Keep it minimal — minimum code that solves the problem
- Surgical precision — every changed line traces to the request
- Goal-driven — define success criteria and verify before finishing

**3. Separate strategic (human) from tactical (AI) roles** `[AI-028]`
Humans own: architecture decisions, which refactors to approve, module interface design, priority. AI owns: implementation inside approved interfaces, boilerplate, test generation. Set explicit guardrails in your CLAUDE.md: e.g., "never change a public API without approval." Without this, AI velocity compounds entropy rather than delivering value.

---

## Tier 2 — Architecture Standards

Define what "quality" means structurally so AI produces it consistently.

**4. Deep modules as the org standard** `[AI-023, AI-026]`
Every module must hide complexity behind a simple interface. Measure health by two metrics:
- **Locality** — is related logic grouped in one place? Can a change touch one module?
- **Leverage** — how much behavior does a caller get per unit of interface learned?

Shallow modules (complex interface, thin implementation) are the root cause of entropy. Make "is this deep?" a standard code review question.

**5. Explicit seams + test adapters** `[AI-025]`
Every external dependency (database, clock, HTTP, auth) gets a defined interface with a production adapter and a test adapter. If you can't mock it at a seam, the module is too coupled. This is what enables safe AI-driven refactoring later.

**6. Run the "Improve Codebase Architecture" skill periodically** `[AI-027]`
Run it every sprint or after major feature work. It scans for: shallow modules, scattered concepts (same logic in two places with no shared seam), untested boundaries. Returns ranked candidates. Humans decide which to fix — don't let it run autonomously. Use its output to create GitHub issues for agents to implement.

---

## Tier 3 — Token Efficiency Infrastructure

Set up once, saves tokens on every future session org-wide.

**7. Lean CLAUDE.md — under 300 lines, 5 elements only** `[AI-076]`
CLAUDE.md is loaded at session start and consumed on every request. Strip everything Claude can infer from the codebase. Keep only:
1. Project one-liner / motivational intent
2. Non-obvious tooling (e.g., "we're on Next.js 15, `middleware.ts` is now `proxy.ts`")
3. Architectural deviations from convention (not the conventions themselves)
4. Verifiable hard rules ("parameterize all SQL queries" not "write clean code")
5. Gotchas / tribal knowledge — workarounds that will recur

Test: "Could a senior engineer reading only the code infer this?" If yes, delete it.

**8. Intent Layers — AGENT.md per directory** `[AI-074, AI-077]`
Run `/intent-layer` once on existing projects. Generates a nested AGENT.md in every directory over ~20K tokens. Claude reads the summary instead of crawling files. Each AGENT.md includes: file roles, critical rules, anti-patterns (e.g., "never bypass `getOrCreateStripeCustomer`"), and `global_invariants` for project-wide conventions. Update after major refactors. Identified as **highest impact / easiest to implement** for existing codebases.

*Alternative:* For highly interconnected codebases with complex blast-radius concerns, consider **Code Review Graphs** (MCP server that builds a semantic knowledge graph). Provides faster context retrieval and automated impact analysis, but requires more infrastructure. Start with Intent Layers; graduate to graphs if you find Claude repeatedly asking "what calls this?"

**9. RTK proxy — filter terminal output** `[AI-078]`
Install globally: `brew install rtk`. Intercepts terminal commands before Claude reads them — filters noise, deduplicates repeated errors, truncates verbose output. Saves 192K tokens in a single heavy git session in real-world testing. Run `rtk gain` to track cumulative savings.

**10. Token Optimizer MCP audit** `[AI-072]`
Run as a one-time diagnostic before optimizing. Audits session startup across CLAUDE.md, skills, slash commands, MCPs, hooks, settings — and shows a breakdown by category. A typical setup burns ~25K tokens at session start (9K from skills alone). Use it to identify what to cut; then prune globally-installed skills to project-scoped where possible.

---

## Tier 4 — Workflow Standards

Team-level disciplines that compound token savings and quality.

**11. Caveman mode for exploration sessions** `[AI-073]`
Activate the Caveman skill during planning and exploration phases (not implementation). Delivers 30–40% output token reduction by forcing terse, precise responses while preserving technical accuracy. Especially valuable for multi-turn planning conversations.

**12. Research → Handoff → Implement pattern** `[AI-075]`
Standard workflow for any task requiring upfront exploration:
1. Run a research session (Caveman mode optional)
2. `/handoff "goal for next session"` — creates a dense context summary scoped to the goal
3. Open a fresh session, paste the handoff doc, implement

Preferred over Claude's built-in compaction because compaction keeps dead context weight alive; handoff resets to a clean slate.

**13. Goal-driven prompts as the team standard** `[AI-004]`
Replace imperative prompts ("do X, then Y") with success criteria prompts ("the output should satisfy A, B, C — verify before finishing"). Applies to code (specify passing tests), research (specify what a good result looks like), and architecture (specify interface contracts). Imperative prompts break when the AI hits an unexpected state; declarative goals let it adapt.

---

## Tier 5 — Skills as Persistent Systems

Move from one-off prompts to skills that persist, improve, and compose.

**14. Skills, not individual prompts** `[AI-085, AI-086]`
Shift the fundamental unit from "write a prompt" to "build a skill." Every skill has three layers:
1. **Description** — when Claude should use it (triggers automatic invocation)
2. **Instructions** — the step-by-step playbook
3. **Tools** — code, APIs, reference docs (where the leverage lives)

Most teams invest in layer 2; top teams invest in layer 3. Tools are where you trade expensive AI tokens for cheap deterministic code.

**15. Composable skills, not monolithic ones** `[AI-087]`
Design skills to be small, focused, and able to call other skills. Not `/do-everything`, but `/research`, `/write`, `/review` that chain together. Benefits:
- Issue isolation — when something breaks, you know where
- Compound improvements — fix once, benefit everywhere
- Reusability — `/check-domain` works in any workflow

**16. Skills improve every session through refinement** `[AI-088]`
When a skill output isn't right, ask: "Is this one-time or forever?" Forever → update the skill. Treat every session as training data. Over months, your skill layer becomes a custom AI OS that knows your standards, patterns, and preferences.

**17. Trade tokens for deterministic code** `[AI-089, AI-090]`
If Claude is writing the same script or query repeatedly, save it as a tool in the skill. Deterministic code is faster, cheaper, and repeatable. Don't pay AI tokens for the same logic twice.

**18. Control who can invoke skills** `[AI-091]`
- `user_invocable=false` — hidden from menus, agent-only
- `disable_model_invocation=true` — prevents risky autonomous actions (e.g., deploy skills)

---

## Tier 6 — Organizational Harness (Long-Term)

For building systems that compound over time rather than decaying.

**19. System evolution mindset — encode every failure** `[AI-083]`
After every unexpected agent failure: ask "what would prevent this in a future session?" and update the harness. Failure modes become:
- **Hooks** — pre-tool blocks on destructive patterns
- **Rules** — CLAUDE.md / agents.md conventions
- **Skills** — process encapsulation for recurring workflows

Performance compounds because the system learns even when the model doesn't change.

**20. Lifecycle hooks for organizational guardrails** `[AI-080]`
Pre-tool hooks: allow/deny/modify before an agent action executes. Post-tool hooks: audit-only after. Use to block known destructive patterns org-wide without touching individual projects. This is the mechanism for operationalizing #19.

**21. Prefix cache discipline** `[AI-081]`
System prompt ordering: static content first, dynamic content second. Never include per-turn data (timestamps, session IDs) in the static portion. Breaking this causes the prefix cache to miss on every turn — paying full token cost for the entire system prompt on every request.

**22. Out-of-scope ADR pattern** `[AI-070]`
Create a `.out-of-scope/` directory with ADR files explaining what NOT to build and why. Agents consult it before proposing solutions, preventing them from reinventing rejected approaches or building outside the intended scope.

---

## Tier 7 — Self-Improving Organizations via AI Loops

Structure organizations as recursive feedback loops to compound improvements.

**23. Recursive loop structure** `[AI-092]`
Build every major workflow as a loop with these layers:
1. **Sensor** — data sources (tickets, telemetry, user queries, code changes)
2. **Policy** — rules about what AI decides autonomously vs. what requires human approval
3. **Tools** — deterministic APIs, database queries, integrations
4. **Quality gate** — evaluations, safety checks, human review for high-risk calls
5. **Learning** — failures loop back to improve the system

Let the system run overnight. By morning, problems are diagnosed, fixed, and deployed.

**24. Make organizations legible to AI** `[AI-093]`
Record everything: emails, conversations, decisions, process flows. Synthesize to fit context windows. Regenerate knowledge bases monthly from fresh data. The more structured your operations, the more effective AI can be at improving them.

**25. Shift from hierarchies to AI-native structures** `[AI-094]`
- DRIs own outcomes (not middle managers passing messages)
- Remove human bottlenecks; let AI coordinate
- Humans handle novel, ethical, high-stakes moments
- Middle management collapses when AI can translate between layers

**26. Data precious, tools ephemeral** `[AI-095]`
Store everything (markdown, databases, records). Treat dashboards, workflows, and tools as disposable — regenerate them whenever models improve. The knowledge matters; the tools are renewable.

---

## Tier 8 — Knowledge Externalization & AI OS

Build a persistent knowledge system that compounds over time.

**27. Externalize your brain into systems** `[AI-097]`
The 10x multiplier isn't better prompts — it's externalizing your thinking into persistent systems. Months of refining skills, rules, and workflows encode your unique knowledge so Claude can deliver personalized outputs.

**28. One-prompt knowledge base pattern** `[AI-098]`
Minimal infrastructure: Obsidian + markdown. No vector DBs, no complex RAG. One sophisticated system prompt governs intake, organization, connection-finding, and evolution. Record everything; let the system handle the rest.

**29. Three-layer alignment framework** `[AI-099]`
Avoid vague prompts that require trial-and-error:
1. **Mental model alignment** — how do you think about the problem?
2. **Instruction alignment** — how should prompts/skills embody that?
3. **System alignment** — what tools and workflows support it?

Align all three layers before building.

**30. Generative UI over static components** `[AI-100]`
Move from copy-paste components to AI-generated, context-aware interfaces. Ephemeral UIs regenerate as data and needs change. Focus on design rules legible to AI, not individual components.

---

## Quick Reference: Priority Stack

| Priority | What | Why |
|----------|------|-----|
| 1 | Test harness at seams | Safe to change anything |
| 2 | CLAUDE.md 4 rules | Eliminates common failure modes |
| 3 | Strategic/tactical role split | Prevents entropy spiral |
| 4 | Deep module standard | Defines quality structurally |
| 5 | Lean CLAUDE.md (<300 lines) | Biggest startup token win |
| 6 | Intent Layers / AGENT.md | Highest impact for existing code |
| 7 | Composable skills layer | Foundation for persistent improvement |
| 8 | RTK proxy | Easy install, large token savings |
| 9 | System evolution mindset | Encode failures as harness rules |
| 10 | Recursive org loops | Self-improving workflows overnight |
| 11 | Knowledge externalization system | Compound growth from brain → systems |
| 12 | Research → Handoff → Implement | Session discipline |

---

## Implementation Path by Team Stage

**Stage 1: Single Developer/Project**
Start with Tiers 1–3: Test harness, CLAUDE.md, lean docs, basic skills.

**Stage 2: Small Team (3–5 people)**
Add Tier 4: Workflow standards. Add Tier 5: Early skills library. Build 2–3 foundational skills that all sessions use.

**Stage 3: Scaling Team (5–20 people)**
Activate Tiers 6–7: Org-wide hooks, evolution mindset, recursive loops. Make org legible to AI. Build 10–20 composable skills.

**Stage 4: AI-Native Organization (20+ people)**
Implement Tier 8: Full knowledge externalization system. Self-improving feedback loops run overnight. Harness becomes your competitive moat.
