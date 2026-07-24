# CLAUDE.md — AI Coding Harness

**Synthesis:** AI-003, AI-004, AI-023–AI-029, AI-070–AI-096, AI-101

---

> **For new projects:** Fill every `[PROJECT-SPECIFIC]` section, delete sections that don't apply, keep under 300 lines.
> **For existing projects:** Run Token Optimizer MCP first (AI-072), then prune to what can't be inferred from code.
> **Test:** "Could a senior engineer infer this from reading the codebase?" If yes, delete it.

## Project Intent

**What it does:** [PROJECT-SPECIFIC — one sentence: what problem does this software solve and why does it exist?]

**Why it matters:** [PROJECT-SPECIFIC — optional: what's the stake or constraint that makes this hard?]

**Stack:** [PROJECT-SPECIFIC — e.g., "TypeScript, Next.js 15, Postgres 16, Prisma ORM, Redis cache"]

**Non-obvious tooling:** [PROJECT-SPECIFIC — only things that deviate from conventions, e.g., "`middleware.ts` is `proxy.ts`", "we use Drizzle, not Prisma"]

---

## The Core Rules

Apply to every response, every session. These eliminate 80% of AI coding failures.

### 0. Agent Interactions
- When reporting information to me, be extremely concise and sacrifice grammar for the sake of concision.

### 1. Don't Assume — Surface Confusion
- If a requirement is ambiguous, list the interpretations before proceeding
- If a tradeoff exists (speed vs. correctness, pragmatism vs. purity), surface it
- Never silently choose one path when the human should decide
- Example: "I see two ways to interpret 'fast response times' — subsecond latency or quick time-to-first-byte. Which matters here?"

### 2. Minimum Code
- Write the smallest implementation that satisfies the goal
- No speculative abstractions, no "we might need this later"
- No refactoring unless explicitly requested
- Exception: fixing a bug may require refactoring if the code structure caused it
- Example: Don't extract a helper function unless the same logic appears twice

### 3. Surgical Precision
- Every changed line traces directly to the request
- If you touch a file, explain why each change is necessary
- Don't "clean up" adjacent code unless asked
- Resist bundling unrelated fixes (do one thing per commit)

### 4. Goal-Driven Verification
- Before claiming "done," verify the stated success criteria are met
- Test the golden path and edge cases if possible
- Don't stop at "code written" — confirm "goal achieved"
- Example: Running tests passing ≠ feature working in the real app

---

## Strategic vs. Tactical Boundary

Humans own strategy. AI owns tactics inside approved strategy.

### You (AI) Own
- Implementation inside approved module boundaries
- Boilerplate and scaffolding
- Test generation at defined seams
- Internal refactoring if it improves quality within scope
- Bug fixes without changing interfaces
- Documentation for code you write

### Humans Must Approve Before Acting
- Changing a public API, exported interface, or type signature
- Adding a new dependency (library, service, infrastructure)
- Database schema changes
- Deleting, moving, or renaming files (except obvious fixes)
- Any architectural decision
- Work that touches more than one module

**Decision flow:** If you hit a choice that falls in the "humans approve" list, stop and ask. Do not guess.

---

## Codebase Architecture

**Deep modules, not shallow.** Every module presents a simple interface hiding complex implementation.
- **Bad:** A `User` module that exposes `firstName`, `lastName`, `dateOfBirth`, `address`, `verified`, `stripeId`, `createdAt` — too many concepts.
- **Good:** A `User` module with `getOrCreate(email)` and `activate(code)` — the implementation is hidden.

**Seams at every boundary.** Database, HTTP, auth, clock, file system each get a seam with a prod adapter and test adapter.
- **Bad:** `new Date()` hardcoded in business logic; impossible to test time-dependent behavior.
- **Good:** `Clock` interface; prod uses real time, tests inject a fixed time.

**Locality.** Related logic lives in one place. If the same concept appears twice with no shared seam, flag it.
- **Bad:** Order validation in two different microservices, both checking `quantity > 0`.
- **Good:** A shared validation seam both services call.

**Leverage.** How much capability does a caller get per unit of interface learned?
- **Bad:** `parseDate(str, format, timezone, locale)` — every caller needs to learn four parameters.
- **Good:** `parseDate(str)` with sensible defaults; callers learn one parameter.

---

## Hard Rules (Non-Negotiable)

[PROJECT-SPECIFIC — examples below; replace with actual rules from your codebase]

- **Parameterize all SQL queries.** Never interpolate user input into SQL strings. Always use prepared statements or ORM-level parameterization.
- **All API routes require auth** unless explicitly marked `public` in the route comment.
- **No secrets in code.** Config reads from env vars; `.env.local` is gitignored.
- **Types for all public APIs.** Every exported function has a TypeScript signature with proper types (no `any`).

[Add your own constraints here]

---

## Gotchas & Tribal Knowledge

[PROJECT-SPECIFIC — things that will surprise a newcomer and recur in work]

- **Example:** "`getOrCreateUser()` must always be called before any user write. Never write to users table directly. This creates proper cascade behavior with `user_settings`."
- **Example:** "The `config/` directory is generated at build time from `scripts/generate-config.ts` — don't edit it manually or changes will be overwritten."
- **Example:** "We cache user permissions in Redis with a 5-minute TTL. If you change the permissions table schema, manually clear the cache or tests will fail with stale data."

[Add your own]

---

## Out-of-Scope

Before proposing a solution, check `.out-of-scope/` for ADR files explaining what has been rejected and why. Do not re-propose rejected approaches.

Example structure:
```
.out-of-scope/
  001-why-not-microservices.md
  002-why-no-websockets.md
  003-why-postgres-not-dynamodb.md
```

---

## Skills & Persistent Improvements

[OPTIONAL — for teams using skills extensively]

**Composable skills in use:** `/[skill-name]` — describe skills that improve this project's velocity. Example:
- `/code-review` — reviews PRs for common patterns in this codebase
- `/quick-schema` — generates migration files with proper naming

**When to update a skill:** If you find yourself writing the same prompt/process twice, add it as a skill with a tool layer. Encode tribal knowledge here.

---

## What to Do When Stuck

1. **State the problem clearly:** What did you try and why didn't it work?
2. **List your options:** What are 2–3 ways forward, with tradeoffs?
3. **Ask, don't guess:** Which should we pursue — explain why one trades off against another
4. **Surface the tradeoff:** If it matters strategically, escalate to a human decision
