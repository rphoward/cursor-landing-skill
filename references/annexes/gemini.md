# Google Gemini CLI & Antigravity — agent surfaces (scan reference)

**Scope:** Inventory only. This skill does **not** run inside Gemini CLI or Antigravity.

**Doc freshness (May 2026):** Google shipped **Antigravity IDE** and **Antigravity CLI** on a fast release cadence. Paths and precedence below mix **stable Gemini CLI docs** with **newer Antigravity behavior**. Treat conflicting blog/post vs official pages as **verify in the user’s installed version** — do not assume one global layout.

When scanning, **ask which product** the team uses: Gemini CLI only, Antigravity IDE, Antigravity CLI, or more than one.

---

## Three products (do not conflate)

| Product | What it is | Primary instruction files |
|---------|------------|---------------------------|
| **Gemini CLI** | Terminal agent (`google-gemini/gemini-cli`) | `GEMINI.md`, `~/.gemini/settings.json` |
| **Antigravity IDE** | Agentic IDE (Google Antigravity) | `GEMINI.md`, `AGENTS.md`, `.agents/rules/`, `.agents/workflows/` (legacy: `.agent/rules/`) |
| **Antigravity CLI** | CLI companion to Antigravity ecosystem | Overlaps Gemini CLI / shared `~/.gemini/` — **confirm locally** |

Official entry points (check for updates):

- Gemini CLI context: [gemini-md.md](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md)
- Antigravity: [antigravity.google/docs](https://antigravity.google/docs/get-started)
- Google codelabs: “Getting Started with Google Antigravity”, “Autonomous pipelines with agents.md and skills”

---

## GEMINI.md (Gemini CLI — best documented)

Hierarchy (Gemini CLI):

1. **Global:** `~/.gemini/GEMINI.md`
2. **Workspace:** `GEMINI.md` in workspace dirs and parents
3. **JIT:** loaded when tools touch a path (ancestors up to trusted root)

Commands: `/memory show`, `/memory reload`, `/memory add`.

**Custom names:** `settings.json` → `context.fileName` can list e.g. `["AGENTS.md", "CONTEXT.md", "GEMINI.md"]` — scan for **all configured names**, not only `GEMINI.md`.

Modular imports: `@./path/to/file.md` inside GEMINI.md.

---

## AGENTS.md (Antigravity + cross-tool)

Antigravity added **`AGENTS.md`** support (cross-tool constitution). Release notes and codelabs describe using **`AGENTS.md`** for portable team rules and **`GEMINI.md`** for Antigravity-/Gemini-specific tone and overrides.

**Reported precedence when both exist (Antigravity — verify locally):**

1. System rules (immutable)
2. `GEMINI.md` (Antigravity-specific — often wins over AGENTS for same topic)
3. `AGENTS.md` (cross-tool foundation)
4. `.agents/rules/` (legacy installs: `.agent/rules/`) or supplemental workspace rules

**Scan:** if both `AGENTS.md` and `GEMINI.md` exist, list both and note possible duplication — do not merge automatically.

---

## Settings

| Product | User settings | Workspace settings |
|---------|---------------|-------------------|
| Gemini CLI | `~/.gemini/settings.json` | `<project>/.gemini/settings.json` (workspace overrides user) |

Antigravity may share or extend these paths — **flag “shared ~/.gemini/”** if user reports IDE + CLI on same machine (historical conflict: global context written to same file from multiple entry points; may be fixed in newer builds).

---

## Skills

Antigravity and Gemini CLI adopt **Agent Skills**-style folders (`SKILL.md`, progressive load). Community docs mention `.agents/skills/` and Antigravity skill marketplaces — **inventory folder names only**; do not trust third-party path lists without matching the user’s install.

Scan for:

- `.agents/skills/**/SKILL.md`
- Any Antigravity-specific skill install dirs the user names

---

## Scan Report lines to emit

- Which Google product(s) evidence suggests (CLI vs IDE vs both)
- `GEMINI.md` locations (global path note only — don’t read home without permission)
- `AGENTS.md` if present (Antigravity / cross-tool)
- `.gemini/settings.json`, `context.fileName` overrides
- `.agents/rules/`, `.agents/workflows/` (and legacy `.agent/rules/` if present)
- **Doc uncertainty:** one line if paths conflict with vendor blog vs CLI readme

---

## Forensics reference

Selective cross-reference — **path tables above stay authoritative**. [AGENT-FORENSICS-RESEARCH-RESULTS.md](../research/AGENT-FORENSICS-RESEARCH-RESULTS.md): §1 **Gemini CLI** and **Antigravity** rows; §2.1 `legacy_host_signals` scoring; §2.2 `antigravity_agents_dir`.

---

## Cursor Landing conversion

When user chooses **Q14 dual-host** or Q6 **leave** on `AGENTS.md` + `GEMINI.md`: extract Cursor-facing bullets into `.cursor/rules/` per [MERGE-TO-RULES.md](../MERGE-TO-RULES.md) — link GEMINI/AGENTS in rule bodies; do not paste full files into always-on `.mdc`. Populate Scan Report `extract_from` + `merge_preview` on each `proposed_mdc_rules` row.
