# Cursor Landing Skill

Your tokens just ran out. Mid-task.

Not your fault. A news cycle, a market spike, a million people asking the same question at 2am — demand overwhelmed supply and your session hit the wall. The work is still there. The agent that understood your repo is gone.

Now you're looking at Cursor. New tool, fresh start, competitive model, high limits. The switch makes sense. But your repo has history — words your team uses that mean something specific, folders nobody should touch, a test command that isn't obvious. You taught your last agent all of it. Piece by piece, session by session.

You're about to do it again.

**Cursor Landing** stops that. One command reads your repo and writes three files at the root: a glossary in your words, a guardrails file the agent reads before touching anything, and rules that tie them together. The next session starts knowing your repo. So does the one after that.

This repository is the **installable skill** — copy it into Cursor’s skills folder, then run `/cursor-landing` on **your** project (not on this repo unless you mean to).

---

## What it writes (in your project)

On a full **`/cursor-landing`** run (not emergency), the agent writes **durable files in your repo**:

| Output | What it is |
|--------|------------|
| **`CONTEXT.md`** (repo root) | Glossary only — four-column table; usually 12–20 terms, not an architecture essay |
| **`AGENTS.md`** (repo root) | Slim guardrails: read order, boundaries, your proof command — readable by any agent tool, not Cursor-only |
| **`.cursor/rules/*.mdc`** | **Cursor project rules** — creates `.cursor/rules/` if missing; default **always-on** `conduct.mdc` + `safety.mdc` that link `CONTEXT.md` and `AGENTS.md`; optional extra `.mdc` files with `globs` when the scan found evidence (e.g. stack- or folder-scoped rules) |
| **Scan report (chat)** | Inventory of legacy agent surfaces; no file unless you ask to save a copy |

**Cursor-specific vs shared:** The **`.mdc` files under `.cursor/rules/`** are what Cursor Agent loads as project rules. `CONTEXT.md` and `AGENTS.md` live at the repo root so Claude Code, Antigravity, and others can use them too; the `.mdc` files point agents at those two files.

**Optional (only when scan + your answers say so):** `CLAUDE.md` bridge (`@AGENTS.md` / `@CONTEXT.md`), merge/leave on existing `GEMINI.md`, or project-local skill install — see [SKILL.md](SKILL.md). The skill does **not** add `.cursor/mcp.json` unless you explicitly ask (Q12).

**Emergency only:** `docs/EMERGENCY-HANDOFF.md` — `/cursor-landing emergency` does **not** create `.cursor/rules/` or rewrite AGENTS/CONTEXT unless you ask.

---

## If you're in crisis right now

Tokens gone, branch half-done, no clean way to resume — install the skill first (next section), then on **your** repo run:

```text
/cursor-landing emergency
```

It snapshots branch, changed files, task, blockers, and a paste-ready resume prompt. Git does not need to be clean. Paste what you remember when asked, or type `skip`.

Delete `docs/EMERGENCY-HANDOFF.md` after you resume. Run full `/cursor-landing` when you want lasting glossary + rules.

---

## Setup

### What you need first

This is a [Cursor Agent skill](https://cursor.com/docs/skills). Cursor is a code editor with an AI agent that reads and edits your repo.

If you have never used Cursor Agent, do [Cursor’s quickstart](https://cursor.com/docs/get-started/quickstart) first (~10 minutes), then come back.

Cursor Landing is for **repos you already have**. It does not scaffold greenfield apps.

### Step 1 — Install the skill (from this repo)

**Goal:** `SKILL.md` must live here (global install):

| OS | Path |
|----|------|
| **macOS / Linux** | `~/.cursor/skills/cursor-landing/SKILL.md` |
| **Windows** | `%USERPROFILE%\.cursor\skills\cursor-landing\SKILL.md` |

**Wrong:** `~/.cursor/skills/cursor-landing/cursor-landing-skill/SKILL.md` (extra folder layer — the skill will not load).

**Clone and copy (macOS / Linux):**

```bash
git clone https://github.com/rphoward/cursor-landing-skill.git
mkdir -p ~/.cursor/skills/cursor-landing
cp -R cursor-landing-skill/. ~/.cursor/skills/cursor-landing/
```

**Clone and copy (Windows PowerShell):**

```powershell
git clone https://github.com/rphoward/cursor-landing-skill.git
$dest = Join-Path $env:USERPROFILE '.cursor\skills\cursor-landing'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Path 'cursor-landing-skill\*' -Destination $dest -Recurse -Force
```

**Check:** these files exist directly under `cursor-landing/` (not only inside the clone folder):

```text
SKILL.md
README.md
references/
assets/
```

Restart Cursor. In **Agent** chat, type `/` and pick **cursor-landing**.

More paths (project-local install, team share): [references/install.md](references/install.md)

**Skills vs rules:** This skill uses slash invoke only. Rules it writes on **your** repo live in `.cursor/rules/*.mdc` with `globs` or `alwaysApply` — do not mix those with skill frontmatter `paths`. See [Cursor Skills](https://cursor.com/docs/skills).

### Step 2 — Open your project

**File → Open Folder** → the root of the app you want to set up.

- Not this skill repo (unless you are deliberately dogfooding here).
- Not a parent folder above your app — open the repo root where `package.json`, `pyproject.toml`, or similar lives.

Switch to **Agent** mode in chat. **Tab-only** edit mode will not run the workflow.

### Step 3 — Run it

In Agent chat on **your** project:

```text
/cursor-landing
```

What happens:

1. **Read-only scan** — inventory of agent files; nothing written yet.
2. **Short questions** — up to five, one at a time. Answer or type `skip`.
3. **Writes** — `CONTEXT.md`, `AGENTS.md`, and **`.cursor/rules/*.mdc`** (creates the folder if needed); optional `CLAUDE.md` bridge if scan found Claude.

If you already have `CONTEXT.md`, `AGENTS.md`, `GEMINI.md`, or `.cursor/rules/`, the agent asks **per file**: **replace**, **merge**, or **leave**. Say **merge** to keep valuable content and reshape to the slim formats.

Plain English like “set up my repo” **does not** load this skill — you must type `/cursor-landing`.

### Step 4 — Check the output

1. Read **`CONTEXT.md`** — fix wrong terms; confirm it is glossary-only (no proof commands or file trees).
2. Read **`AGENTS.md`** — run the **proof command** listed there (your test/lint/CI one-liner).
3. Glance at **`.cursor/rules/`** — you should see at least **two** `.mdc` files (conduct + safety) with `alwaysApply: true`, linking CONTEXT and AGENTS.

Done. The next agent session on that repo should read those files first.

---

## Commands

| Command | When to use |
|---------|-------------|
| `/cursor-landing` | Full init: glossary + guardrails + rules |
| `/cursor-landing emergency` | Mid-task handoff only; writes `docs/EMERGENCY-HANDOFF.md` |

---

## When something goes wrong

| What you see | What to do |
|--------------|------------|
| Nothing happens after you type the command | Switch to **Agent** mode, not Tab-only |
| `/cursor-landing` not in the `/` menu | Fix install path (Step 1), restart Cursor — [references/troubleshooting.md](references/troubleshooting.md) |
| Scan finds almost nothing | Wrong folder open — reopen your **project root** |
| It overwrote something you wanted | `git revert`; next time say **merge** or **leave** when asked |
| You need Antigravity + Cursor together | Say yes to **dual-host** when offered — keeps `AGENTS.md` / `GEMINI.md`, adds Cursor rules |

---

## More documentation

| Doc | Contents |
|-----|----------|
| [OVERVIEW.md](OVERVIEW.md) | Problem, phases, dual-host summary |
| [SKILL.md](SKILL.md) | Full agent workflow |
| [references/install.md](references/install.md) | Install paths and team share |
| [references/troubleshooting.md](references/troubleshooting.md) | Nested folder, wrong repo, proof failures |
| [references/annexes/INDEX.md](references/annexes/INDEX.md) | Per-tool scan reference |

---

## License

MIT — see [LICENSE](LICENSE).
