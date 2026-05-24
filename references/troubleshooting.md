# Troubleshooting (new users)

Expect mistakes. This skill is **manual** (`disable-model-invocation`) — it runs only when you type the **`/` command** in **Cursor Agent** on the **target repo**.

## Skill does not appear when you type `/`

| Cause | Fix |
|-------|-----|
| Not installed | Copy the whole `cursor-landing` folder to `~/.cursor/skills/cursor-landing/` (not a nested `.../cursor-landing/cursor-landing/`). |
| Wrong name | Type `/cursor` and pick **cursor-landing** from the list. |
| Stale skill list | Restart Cursor or reload the window after copying files. |
| Project-local install | If the skill lives in `.cursor/skills/cursor-landing/` or `.agents/skills/cursor-landing/` inside one repo, open **that** repo in Cursor. |
| Opened the factory git repo | The skill is **not** auto-loaded here. Install to `~/.cursor/skills/cursor-landing/` or copy the bundle to your **target** project's skills path, then open the target repo. |
| Not in Agent | Use **Agent** chat (tools enabled), not a plain chat mode without agent tools. |

You typed a sentence like “initialize my repo” **without** `/cursor-landing` → the skill will **not** load. Use the slash command.

## Install path mistakes

Three installs get confused. Use the row that matches your situation.

| Mistake | Symptom | Fix |
|---------|---------|-----|
| **Nested skill folder** | Skill list empty or wrong files; path looks like `~/.cursor/skills/cursor-landing/cursor-landing/SKILL.md` | Install the **inner** bundle only: copy contents of `cursor-landing/cursor-landing/` (after [build](install.md)) so `SKILL.md` sits directly under `~/.cursor/skills/cursor-landing/`, not under another `cursor-landing/` folder. |
| **Opened the factory git repo** | You cloned [cursor-landing](https://github.com/rphoward/cursor-landing) to develop the skill; `/cursor-landing` does not appear on your app repo | The factory repo root is **not** the install bundle. Run `scripts/build-install-bundle.ps1`, then sync to `~/.cursor/skills/cursor-landing/` (or project skills — below). Open your **target** brownfield app in Cursor. |
| **Global vs project-local skills** | Skill works in one repo but not another | **Global (default):** `~/.cursor/skills/cursor-landing/` — available in any workspace. **Project-local:** `.cursor/skills/cursor-landing/` or `.agents/skills/cursor-landing/` inside **one** repo — open **that** repo’s root in Cursor. Do not mix paths without copying the same flat folder layout. |

See [install.md](install.md) for clone → build → sync steps.

## Wrong folder open in Cursor

Symptoms: scan finds almost nothing, or paths look like your home directory.

**Fix:** File → Open Folder → choose the **project root** (where `package.json`, `pyproject.toml`, `go.mod`, or your app lives). Monorepo: open the repo root unless you intentionally mean one package only — say so in chat.

## “Initializer” vs “emergency”

| You want | Command |
|----------|---------|
| Glossary + AGENTS + rules for the long term | `/cursor-landing` |
| Resume mid-task after Codex/outage/tool switch | `/cursor-landing emergency` |

Emergency **does not** replace a full init. Init **does not** write `docs/EMERGENCY-HANDOFF.md` unless you used emergency mode.

## Git problems (emergency mode)

No git, corrupt git, or a huge dirty tree is **OK**. The agent should still write `docs/EMERGENCY-HANDOFF.md` using your paste and chat. Paste what you remember or type **skip**.

## Files the agent creates

| Path | Created if missing? |
|------|---------------------|
| `docs/EMERGENCY-HANDOFF.md` | Agent should create `docs/` if needed (emergency only). |
| `.cursor/rules/*.mdc` | Agent should create `.cursor/rules/` if needed (init only). |
| `CONTEXT.md`, `AGENTS.md` | At repo root unless you say otherwise. |

## Existing AGENTS.md / CONTEXT.md / CLAUDE.md / rules

The agent should **ask Q6 per file** (not one answer for everything): replace, merge, or leave. It must **not** delete large existing content without your choice.

**Dual-host (Cursor + Antigravity):** Choose **leave** on `AGENTS.md` and `GEMINI.md` if Antigravity must keep working unchanged. Say yes to **Q14** (or ask explicitly) so Cursor still gets thin `CONTEXT.md` and `.cursor/rules/` built by **extracting** guardrails from AGENTS/GEMINI — not by copying those files into always-on rules. Details: [MERGE-TO-RULES.md](MERGE-TO-RULES.md).

**Cursor-only brownfield:** **merge** on AGENTS means slim to [AGENTS-FORMAT.md](AGENTS-FORMAT.md), not append. **merge** on rules means port evidence into `.mdc` with a visible extraction table before writes.

**Claude Code after init:** Cursor reads `AGENTS.md` automatically; Claude Code does not — it reads `CLAUDE.md`. After init, ensure project `CLAUDE.md` has `@AGENTS.md` and `@CONTEXT.md` at the top (init should offer this when you did not choose **leave** for `CLAUDE.md`).

If the proof command from grill Q3 **fails**, fix the command in AGENTS yourself — init can still finish with “proof: not run” noted.

## Ran the skill on the wrong repo

If you accidentally ran init on the repo where the skill was **built** (not your app), revert those file changes in git or undo in Cursor. The skill is meant for your **target** brownfield app.

## Other AI tools in your repo (scan only)

Cursor Landing runs **only** in **Cursor Agent** via `/cursor-landing` on the **target** repo. It does **not** execute inside Kiro, Augment Intent, or Amp.

During **Phase 0 scan**, the agent may **inventory** files those tools left behind (specs, settings, plugins) and flag run-state for trim — it does **not** merge their configs into `.cursor/mcp.json` unless you explicitly approve (grill Q12). Path tables live in host annexes; **verify locally** on your installed versions (annexes reviewed **May 2026** — vendors drift).

| Tool | Typical paths (inventory) | Phase 0 does | Skill does **not** |
|------|---------------------------|--------------|-------------------|
| **Amazon Kiro** | `.kiro/specs/**`, `.kiro/steering/`, `.hooks/`, `.kiro/settings/mcp.json` | Note specs vs run-state; flag MCP names only | Run inside Kiro; edit Kiro hooks without your ask |
| **Augment Intent** (Auggie CLI) | `.augment/settings.json`, `.augment/settings.local.json` | Flag local settings as secrets/run-state; note BYOA overlap with Codex/Claude | Run inside Intent; auto-merge `.augment` MCP into Cursor |
| **Amp Neo CLI** | `.amp/plugins/`, `.amp/threads/`, legacy `@sourcegraph/amp` in lockfiles | Flag threads/chats as run-state; note `@ampcode/cli` migration | Run inside Amp; treat thread dumps as durable CONTEXT |

**Not the same as Kiro:** **Amazon Q Developer** is checklist-only (no dedicated annex) — see [annexes/INDEX.md](annexes/INDEX.md).

**Deeper path notes:** [annexes/kiro.md](annexes/kiro.md) · [annexes/augment-intent.md](annexes/augment-intent.md) · [annexes/amp.md](annexes/amp.md) · full host list [annexes/INDEX.md](annexes/INDEX.md).

If scan surfaces a host you do not use, say so in chat — the agent can note “absent / ignore” in the Scan Report without deleting vendor files.

## Still stuck

1. Confirm Agent mode and the slash command.
2. Open [README.md](../README.md) — **Cursor Landing setup**.
3. Paste into Agent: `/cursor-landing` and add one line: *“I’m new — confirm this folder is correct before writing files.”*
