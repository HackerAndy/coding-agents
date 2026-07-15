# AI Coding Harness Template

A working example of a complete AI coding harness—rules, codebase summaries, composable skills, and evolution hooks. Copy this into your project and follow the steps below.

---

## Quick Start (Pick Your Path)

### 🆕 New Project (1 hour setup)

```bash
# 1. Copy the template
cp -r coding-harness/* your-new-project/

# 2. Edit these files (fill the [PROJECT-SPECIFIC] placeholders)
edit CLAUDE.md           # Add your project name, stack, hard rules
edit AGENT.md            # Describe what your codebase does and directory roles
edit .claude/skills/anti-patterns.json  # Add 5-10 architectural pitfalls to avoid
```

**That's it.** You now have project rules, codebase documentation, and an anti-patterns library.

### 📦 Existing Project (2-3 hours setup)

**Day 1 — Core rules (1 hour):**
```bash
# Copy rules file
cp coding-harness/CLAUDE.md your-project/CLAUDE.md

# Fill in CLAUDE.md with your real stack and hard rules
edit CLAUDE.md
# Change: [PROJECT-SPECIFIC] → your actual project name, stack, hard rules
# Keep: The Four Core Rules, Strategic vs. Tactical Boundary sections
```

**Day 2 — Codebase summary (1–2 hours):**
```bash
# Create root intent layer
cp coding-harness/AGENT.md your-project/AGENT.md

# Fill in: directory structure, critical rules, anti-patterns
# Reference: Check .claude/skills/README.md for guidance
edit AGENT.md
```

**Day 3+ — Skills library (30 min per skill, ongoing):**
```bash
# Copy skills scaffolding
mkdir -p your-project/.claude/skills
cp coding-harness/.claude/skills/* your-project/.claude/skills/

# Customize anti-patterns for your architecture
edit your-project/.claude/skills/anti-patterns.json

# Delete example skills you don't need; adapt ones you do
rm your-project/.claude/skills/schema-migration.md  # if not a database project
```

---

## What Each File Does

| File | Purpose | When to Use |
|------|---------|-------------|
| `CLAUDE.md` | **Rules for Claude Code** — what's allowed, hard constraints, strategic boundaries | **Every session** — Claude reads this first |
| `AGENT.md` | **Codebase summary** — directory structure, critical rules, anti-patterns | **Large projects** — replaces file crawling; saves tokens |
| `.out-of-scope/ADR-*.md` | **Rejected approaches** — "we tried this, don't rebuild it" | **During planning** — agents check before proposing |
| `.claude/skills/` | **Reusable automations** — `/schema-migration`, `/project-code-review`, your own skills | **Ongoing** — improves after each session |
| `.claude/skills/anti-patterns.json` | **Architectural pitfalls** — things that look right but are wrong in your codebase | **Code review** — prevents Claude mistakes |
| `.claude/settings.json` | **Hooks & guards** — prevent force-push, audit schema changes, etc. | **Scaling phase** — org-wide safety layer |

---

## Complete File Structure

```
your-project/
├── CLAUDE.md                        ← START HERE (1st file to fill)
├── AGENT.md                         ← START HERE 2nd (describe your codebase)
├── .github/
│   └── copilot-instructions.md      ← Copilot-specific rules (optional)
├── .out-of-scope/
│   └── ADR-001-why-no-microservices.md  ← rejected patterns (add as needed)
└── .claude/
    ├── settings.json                ← hooks & permissions (later)
    └── skills/
        ├── README.md                ← how to build skills
        ├── anti-patterns.json       ← START HERE 3rd (list 5-10 pitfalls)
        ├── schema-migration.md      ← example: keep or delete
        ├── project-code-review.md   ← example: keep or delete
        └── [your-skills-here.md]    ← add your workflows as skills
```

---

## Step-by-Step Setup

### Step 1: Copy & Configure CLAUDE.md (20 min)

```bash
cp coding-harness/CLAUDE.md your-project/
edit your-project/CLAUDE.md
```

**What to change:**
- Line 10: Replace `[PROJECT-SPECIFIC]` with actual project name & purpose
- Line 13: Replace with your real tech stack (TypeScript, Next.js, Postgres, etc.)
- Section "Hard Rules": Add 3–5 constraints you enforce in code review
- Section "Gotchas": Add 2–3 "tribal knowledge" things Claude needs to know

**What to keep:**
- "The Four Core Rules" section — these are universal
- "Strategic vs. Tactical Boundary" section — defines human vs. AI roles

### Step 2: Create AGENT.md (30–45 min)

```bash
cp coding-harness/AGENT.md your-project/
edit your-project/AGENT.md
```

**What to fill:**
- "What This Project Does" — 2–3 sentences. What problem does your code solve?
- "Directory Map" — List your main directories and what each contains
- "Critical Rules" — Copy the hard rules from CLAUDE.md that are most important
- "Anti-Patterns" — Architectural mistakes you don't want Claude to make
- "Global Invariants" — Rules that must hold everywhere (API response format, auth checks, etc.)
- "Key Entry Points" — Where to start reading to understand the codebase

### Step 3: Configure Anti-Patterns Library (15 min)

```bash
cp coding-harness/.claude/skills/anti-patterns.json your-project/.claude/skills/
edit your-project/.claude/skills/anti-patterns.json
```

**What to do:**
1. Read the 4 example anti-patterns in the file
2. Add 3–5 patterns specific to your architecture
3. For each: describe what the bad pattern looks like, why it's wrong, and how to fix it

**Example:**
```json
{
  "name": "business-logic-in-routes",
  "description": "Writing validation in API handlers instead of service layer",
  "why": "Routes should be thin. Logic belongs in services.",
  "bad": "app.post('/users', (req) => { if (age < 18) return 400; ... })",
  "good": "app.post('/users', async (req) => { const user = await createUser(req.body); })"
}
```

### Step 4: (Optional) Set Up Skills

```bash
# If you use database migrations:
cp coding-harness/.claude/skills/schema-migration.md your-project/.claude/skills/

# If you do code reviews:
cp coding-harness/.claude/skills/project-code-review.md your-project/.claude/skills/

# If you don't need them:
rm your-project/.claude/skills/schema-migration.md
rm your-project/.claude/skills/project-code-review.md

# Read how to build your own skills:
cat your-project/.claude/skills/README.md
```

### Step 5: (Later) Add Out-of-Scope ADRs

As you reject approaches or decide not to build things, document them:

```bash
# Create a decision record
cat > your-project/.out-of-scope/ADR-001-why-no-websockets.md << 'EOF'
# ADR-001: No WebSocket Support

**Decision:** We are not building WebSocket support.

**Reason:** Our user base accesses the app via REST APIs. Real-time updates are not a requirement. Adding WebSocket infrastructure would add complexity without solving a real problem.

**If Claude Proposes This:** Remind them to check `.out-of-scope/` before suggesting new features.
EOF
```

### Step 6: (At Scale) Enable Hooks

Once your team is working with AI regularly and you've seen mistakes repeat:

```bash
cp coding-harness/.claude/settings.json your-project/.claude/
edit your-project/.claude/settings.json

# Uncomment hooks that match your failure modes
# Example: if Claude ever force-pushed main, uncomment "prevent-force-push"
```

---

## Progress Checklist

**Harness Ready for Day 1:**
- [ ] CLAUDE.md completed
- [ ] AGENT.md completed
- [ ] anti-patterns.json customized with 5+ entries
- [ ] Team reviews and agrees with hard rules

**Harness Ready for Scaling:**
- [ ] 2–3 composable skills in `.claude/skills/`
- [ ] `.out-of-scope/` has 3+ ADR files
- [ ] `.claude/settings.json` hooks configured
- [ ] Team updated on anti-patterns list monthly

---

## Key Files Explained

### CLAUDE.md
**Purpose:** Project rules for Claude Code sessions.

**Contains:**
- Project description & stack
- The Four Core Rules (non-negotiable)
- Strategic vs. Tactical boundary (what humans decide vs. what AI decides)
- Hard Rules (SQL parameterization, auth checks, etc.)
- Gotchas (tribal knowledge)

**When Claude reads it:** At the start of every session.

---

### AGENT.md
**Purpose:** Codebase summary (replaces file crawling).

**Contains:**
- Directory map with roles
- Critical rules for this codebase
- Anti-patterns specific to this project
- Global invariants (rules that hold everywhere)
- Key entry points

**When Claude reads it:** When working in a directory; saves tokens vs. crawling files.

---

### .claude/skills/anti-patterns.json
**Purpose:** Architectural pitfalls to prevent.

**Contains:** List of patterns that look reasonable but violate your codebase's architecture.

**Example:**
- Don't add try-catch inside services (errors must propagate to handler)
- Don't write business logic in routes (belongs in services)
- Don't call database directly (use the seam)

**When Claude uses it:** During code review; prevents common mistakes.

---

### .claude/skills/README.md
**Purpose:** How to build and maintain composable skills.

**Contains:**
- What a skill is (three layers: description, instructions, tools)
- When to create new skills
- How skills improve over time
- Examples: `/schema-migration`, `/project-code-review`

**When to read it:** Before creating your first skill, or when you notice Claude repeating the same task.

---

## Common Questions

**Q: Do I need to fill in everything?**
A: No. Fill CLAUDE.md and AGENT.md first. Everything else is optional and grows over time.

**Q: What if my project doesn't have X (databases, API routes, etc.)?**
A: Delete those example skills. The template is a menu; take what you need.

**Q: How often should I update this?**
A: CLAUDE.md and AGENT.md after major refactors. anti-patterns.json after every code review. Skills grow organically as you discover repeated workflows.

**Q: Does this work for non-code projects?**
A: Yes. The principles (rules, boundaries, anti-patterns) apply to writing, research, design, etc. Adapt the examples.

---

## Next Steps

1. **This week:** Copy CLAUDE.md and AGENT.md, fill them in
2. **Next week:** Add anti-patterns.json; start using skills
3. **Ongoing:** After each mistake Claude makes, ask "should this be in the harness?" (anti-pattern, skill, rule, or hook)
