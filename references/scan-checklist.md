# Scan checklist (Phase 0)

Read-only. Record in Scan Report per [SCAN-REPORT-SCHEMA.md](SCAN-REPORT-SCHEMA.md); do not fix. Per-host paths: [annexes/INDEX.md](annexes/INDEX.md). New hosts: [HOST-EXTENSION.md](HOST-EXTENSION.md).

## Stack and layout

- [ ] Manifests: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, `pom.xml`
- [ ] Build/CI: `Makefile`, `justfile`, `Dockerfile`, `.github/workflows/*`, etc.
- [ ] Source roots + monorepo hints
- [ ] Nested `**/AGENTS.md`, `**/CLAUDE.md`, nested `.cursor/rules/` — note which folder to open in Cursor

## Entry and verify

- [ ] Entry config; test/lint hints in scripts or CI
- [ ] Candidate proof commands (for Scan Report `verify_commands` and grill Q3)

## Agent surfaces

- [ ] Universal: `**/AGENTS.md`, `**/CLAUDE.md`, `.claude/CLAUDE.md`, `.agents/skills/**/SKILL.md`
- [ ] Cursor: `.cursor/rules/*.mdc`, legacy `.cursorrules` — [annexes/cursor.md](annexes/cursor.md)
- [ ] Codex: `.codex/config.toml`, `.codex/hooks.json`, `AGENTS.override.md` — [annexes/codex.md](annexes/codex.md)
- [ ] Claude: `.claude/settings.json`, `.claude/rules/` — [annexes/claude.md](annexes/claude.md)
- [ ] Gemini / Antigravity: `GEMINI.md`, `.agents/rules/`, `.agents/workflows/`, `.agent/rules/` (legacy) — [annexes/gemini.md](annexes/gemini.md)
- [ ] Copilot: `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` — [annexes/copilot.md](annexes/copilot.md)
- [ ] Windsurf: `.windsurfrules`, `.windsurf/rules/` — [annexes/windsurf.md](annexes/windsurf.md)
- [ ] Cline: `.clinerules`, `.clinerules/`, `memory-bank/` — [annexes/cline.md](annexes/cline.md)
- [ ] Kiro: `.kiro/specs/`, `.kiro/steering/`, `.hooks/`, `.kiro/settings/mcp.json` — [annexes/kiro.md](annexes/kiro.md)
- [ ] Augment Intent: `.augment/settings.json`, `.augment/settings.local.json` — [annexes/augment-intent.md](annexes/augment-intent.md)
- [ ] Amp Neo: `.amp/plugins/`, `.amp/threads/` — [annexes/amp.md](annexes/amp.md)
- [ ] Continue: `.continue/rules/`, `.continuerc.json` — **checklist-only** (no annex; forensics [research/AGENT-FORENSICS-RESEARCH-RESULTS.md](research/AGENT-FORENSICS-RESEARCH-RESULTS.md) §1–§2, `continue_rules`)
- [ ] Aider: `.aider.conf.yml`, `CONVENTIONS.md` — **checklist-only** (no annex; forensics §1–§2, `aider_config`)
- [ ] Amazon Q Developer: rare/internal IDE paths (e.g. `.amazonq/`, Q-related settings) — **checklist-only**; not Kiro ([annexes/kiro.md](annexes/kiro.md)); see forensics §1 checklist-only note
- [ ] MCP — [annexes/mcp.md](annexes/mcp.md) (names only; flag secrets and duplicates)

Home dirs (`~/.cursor`, `~/.codex`, etc.): mention only; don’t read without permission.

## Glossary candidates (CONTEXT.md)

- [ ] Candidate domain nouns and collisions from README, agent glossary sections (`content_kind: glossary`), and public API / type names — populate Scan Report `proposed_glossary` (v2.1) and human **Glossary candidates** table; exclude architecture, run-state, proof, and stack trees

## Run-state exclusions (do not promote to CONTEXT or always-on rules)

- [ ] `memory-bank/activeContext.md`, `memory-bank/progress.md` (Cline)
- [ ] Kiro `.kiro/specs/**/tasks.md` (active task sequence)
- [ ] `.augment/settings.local.json`, `.amp/threads/`, `.chat` dumps (Amp/Augment)
- [ ] Codex `PLANS.md` or similar session plans (if present)
- [ ] AGENTS/CLAUDE sections matching: Current task, Next steps, Sprint, Slice, STATUS (see research bloat heuristics)

Route to `docs/EMERGENCY-HANDOFF.md` or trim — not `CONTEXT.md`.

## Health

- [ ] Bloated AGENTS / run-state; duplicate rules across tools; secrets in MCP JSON; stale README verify
- [ ] Dual-host (AGENTS + GEMINI / `.agent/`): note Q14 path — `proposed_mdc_rules` with `extract_from` + `merge_preview` per [MERGE-TO-RULES.md](MERGE-TO-RULES.md); do not plan to paste whole AGENTS/GEMINI into always-on `.mdc`
- [ ] Legacy host signals (`legacy_host_signals` — signal scoring, [research/AGENT-FORENSICS-RESEARCH-RESULTS.md](research/AGENT-FORENSICS-RESEARCH-RESULTS.md) §2.1)
- [ ] Conflicting proof commands across agent files

## Scan Report shape

**Emit order:** (1) fenced `json` block (`schema_version` `"2.1"` when `proposed_glossary` present; `"2.0"` still valid) against [scan-report.schema.json](scan-report.schema.json); (2) human summary per [SCAN-REPORT-SCHEMA.md](SCAN-REPORT-SCHEMA.md). Chat only in Phase 0.

**JSON fields (v2):** stack, layout, `agent_surfaces_by_host`, `legacy_host_signals`, trim candidates, optional `proposed_glossary` (v2.1), `proposed_mdc_rules`, conversion plan (proposal), verify commands, risks, open questions. Maintainer shape example: [examples/scan-report-example.json](examples/scan-report-example.json).
