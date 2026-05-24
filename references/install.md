# Install

**Cursor Landing setup:** [README.md](../README.md)

**Cursor Skills (official):** [cursor.com/docs/skills](https://cursor.com/docs/skills)

**This folder is the Cursor Landing install bundle.** Copy these files **flat** into `~/.cursor/skills/cursor-landing/` so `SKILL.md` is directly inside that folder — **not** nested as a subfolder under skills (e.g. `cursor-landing/cursor-landing/SKILL.md`). Project-local: copy this folder to `.cursor/skills/cursor-landing/` or `.agents/skills/cursor-landing/` in the target repo. Type `/cursor-landing` in **Cursor Agent** after install.

Copy this skill tree to the user skills directory (primary):

```text
~/.cursor/skills/cursor-landing/
```

On Windows, that is typically:

```text
C:\Users\<you>\.cursor\skills\cursor-landing\
```

## Steps

1. Copy **this entire folder** to your skills directory (see paths above). Contents:

   ```text
   SKILL.md
   README.md
   OVERVIEW.md
   references/
   assets/
   scripts/
   BUNDLE-MANIFEST.md
   ```

   **Do not** mix in factory-only paths (`Planner/`, `.cursor/`, factory `CONTEXT.md`/`AGENTS.md`, `tests/`).
2. Restart Cursor or reload skills if needed.
3. Confirm `/cursor-landing` appears in Agent chat (type `/cursor`). If not, see [troubleshooting.md](troubleshooting.md).
4. Invoke explicitly in **Cursor Agent** on a **target** existing repo:
   - Initializer: `/cursor-landing`
   - Emergency handoff: `/cursor-landing emergency`

## Install from GitHub

Clone the **[cursor-landing-skill](https://github.com/rphoward/cursor-landing-skill)** repository (this tree), then copy the **repository root** flat into `~/.cursor/skills/cursor-landing/` as described in [README.md](../README.md). Restart Cursor, open a **target** repo, and confirm **`/cursor-landing`** in Agent (type `/`).

## Team share (optional)

Copy the same tree into the target repo for project-local skills:

```text
.cursor/skills/cursor-landing/
.agents/skills/cursor-landing/
```

Cursor discovers both layouts (see [annexes/cursor.md](annexes/cursor.md)). Open **that target repo** in Cursor when using a project-local install.

**Skills vs rules on the target repo:** Cursor skills may use optional `paths` in `SKILL.md` frontmatter to scope when a skill is considered. **Project rules** written by `/cursor-landing` live in `.cursor/rules/*.mdc` and use `globs` (or `alwaysApply`) — do not put rule globs in skill frontmatter or mix the two mechanisms.

## Do not

- Run this skill against the repo where you **built** the skill unless you intend a deliberate self-migration session.
- Expect Claude Code, Codex CLI, or Gemini/Antigravity to run the full workflow (Cursor-only gate).

Per-IDE scan reference (not runtime): [annexes/INDEX.md](annexes/INDEX.md)

Install and invoke mistakes: [troubleshooting.md](troubleshooting.md)
