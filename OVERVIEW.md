# Cursor Landing — overview

**Agent-ready existing repos in one session.**

You use Cursor on a real codebase. The agent guesses terms, skips your test command, or edits folders it should avoid. **Cursor Landing** fixes the *repository*: one read-only scan, a few plain questions, then files at the root that persist after the chat ends.

This is **not** [Cursor’s product quickstart](https://cursor.com/docs/get-started/quickstart). That doc teaches the IDE. This skill **writes what Agent should read** in an existing codebase.

---

## The problem

Brownfield repos accumulate agent noise:

- **AGENTS.md** with last month’s sprint still inside  
- **CLAUDE.md**, **GEMINI.md**, **`.cursorrules`** from different tools  
- No shared glossary — every session re-explains domain words  
- A mid-task tool switch — prior chat gone, git tree still dirty  

Cursor Agent works best when the repo was set up for agents. Most brownfield repos were not.

---

## What you get

After **`/cursor-landing`** in **Cursor Agent** on your project:

| File | What it is |
|------|------------|
| **CONTEXT.md** | Glossary only — four-column table; 12–20 terms from scan evidence |
| **AGENTS.md** | Slim guardrails: read order, boundaries, proof command |
| **`.cursor/rules`** | Conduct and scope rules that **link** CONTEXT — not a second glossary |
| **Scan report (chat)** | What each tool left behind; optional `proposed_glossary` for Phase 2 |

Optional — **`/cursor-landing emergency`**:

| File | What it is |
|------|------------|
| **docs/EMERGENCY-HANDOFF.md** | Branch, snapshot, task, blockers, paste-ready resume prompt |

Nothing runs in the background. You invoke the skill explicitly; the agent does the work once.

---

## How it works

**Install once** — copy [this repository](README.md#quick-start) to:

```text
~/.cursor/skills/cursor-landing/
```

**Open your project** at the repo root in Cursor.

**Run in Agent chat:**

```text
/cursor-landing
```

1. **Phase 0** — read-only scan (checklist + host annexes); Scan Report in chat  
2. **Phase 1** — up to five questions; confirm glossary candidates when scan found them  
3. **Phase 2** — write CONTEXT → AGENTS → `.cursor/rules` (asks replace / merge / leave if files exist)  
4. **Phase 3** — verify CONTEXT gates and run your proof command  

Walkthrough: [README.md](README.md).

---

## Dual-host repos

If **GEMINI.md** or **`.agent/`** and **AGENTS.md** both exist, the skill can **leave** native host files and extract Cursor-facing guardrails into `.mdc` rules. See [references/MERGE-TO-RULES.md](references/MERGE-TO-RULES.md).

---

## Emergency mode

```text
/cursor-landing emergency
```

Handoff only — does not replace a full init. Use when resuming after Codex, Claude, or an outage.

---

## Reference

| Topic | Doc |
|-------|-----|
| Install paths | [references/install.md](references/install.md) |
| Agent workflow | [SKILL.md](SKILL.md) |
| Host scan paths | [references/annexes/INDEX.md](references/annexes/INDEX.md) |
| Issues | [references/troubleshooting.md](references/troubleshooting.md) |
