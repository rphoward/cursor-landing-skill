# Agent forensics research — Cursor Landing

research_date: 2026-05-20  
researcher_tool: Deep Research Engine (cleaned for Cursor Landing, 2026-05-20)  
repo_baseline_commit: cursor-landing main (SKILL.md May 2026)  
status: **sanitized** — third-party export normalized; sources tightened; aligned to [CONTEXT-FORMAT.md](../CONTEXT-FORMAT.md) and [annexes/mcp.md](../annexes/mcp.md).

---

## Cursor Landing alignment (read first)

These rules override generic “migrate everything to Cursor” advice in the raw research:

| Topic | Cursor Landing rule |
|-------|---------------------|
| **CONTEXT.md** | **Glossary only** — domain terms and “not confused with.” No architecture trees, stack dumps, or conduct. |
| **AGENTS.md** | Slim guardrails: read order, boundaries, proof command, short stack gotchas. No run-state or sprint logs. |
| **`.cursor/rules/*.mdc`** | Conduct and scoped boundaries (globs). Link `CONTEXT.md`; do not duplicate glossary. |
| **MCP** | Phase 0: **inventory + flag duplicates/secrets**. Phase 2: **do not add or merge MCP by default**. Offer consolidation into `.cursor/mcp.json` only if user asks; strip secrets; use `${env:VAR}` style. |
| **Run-state** | `memory-bank/activeContext.md`, `progress.md`, Codex `PLANS.md`, Claude `MEMORY.md` → **emergency handoff or trim**, never CONTEXT or always-on rules. |
| **Other tools** | Prefer **leave in place** + bridge (`CLAUDE.md` `@` imports). Replace only on Q6 **replace**. |

---

## 0. Executive summary

1. **Agent Skills** ([agentskills.io](https://agentskills.io/)) converged across Cursor, Codex, Claude, Copilot, and others on folder + `SKILL.md` with progressive disclosure.
2. **Antigravity** steers via `.agents/rules/` and `.agents/workflows/` (verify `.agent/rules/` legacy on older installs).
3. **Cline Memory Bank** (`memory-bank/`) is high-value for handoff, toxic as persistent CONTEXT.
4. **Copilot** scoped rules: `.github/instructions/*.instructions.md` with `applyTo` — map to Cursor globs, not one monolithic rule.
5. **Legacy files** still common: `.cursorrules`, `.windsurfrules`, `.clinerules` — scan, migrate content to `.mdc`, do not delete without Q6.
6. **MCP collisions**: duplicate stdio servers across `.mcp.json` / `.cursor/mcp.json` / `.github/mcp.json` — document, do not auto-merge.
7. **Windows**: Claude bridge via `@AGENTS.md` / `@CONTEXT.md`, not symlinks.
8. **Legacy host signals**: use signal scoring (§2.1), not single-file guessing (`legacy_host_signals` in Scan Report JSON).
9. **Unverified in raw research** (do not codify until confirmed): `~/.cursor/hooks.json`, Cursor `subagents` under `~/.cursor/projects/*/mcps/`. Cursor hooks: see [cursor.com/docs](https://cursor.com/docs) at apply time.

**Maintainer priority:** Week 1 — scan-checklist + gemini/copilot/cline annexes + Scan Report schema. Month 1 — optional read-only scanner script.

---

## 1. Host landscape matrix

Official docs preferred; community matrix used only where noted.

| Host | Instructions | Scoped rules | Skills | MCP (project) | State / workflows |
|------|--------------|--------------|--------|---------------|-------------------|
| **Cursor** | `AGENTS.md`, legacy `.cursorrules` | `.cursor/rules/*.mdc` | `.cursor/skills/`, `.agents/skills/` | `.cursor/mcp.json` | `.cursor/agents/` |
| **Claude Code** | `CLAUDE.md`, `.claude/CLAUDE.md` | `.claude/rules/*.md` | `.claude/skills/`, `.agents/skills/` | `.mcp.json` | `~/.claude/projects/.../memory/` (home; mention only) |
| **Codex** | `AGENTS.md`, `.codex/config.toml` | (in AGENTS / config) | `.agents/skills/`, `.codex/skills/` | `.codex/config.toml` | `PLANS.md` (if present — run-state) |
| **Gemini CLI** | `GEMINI.md`, `.gemini/settings.json` | via `context.fileName` | `.agents/skills/` | `settings.json` | — |
| **Antigravity** | `AGENTS.md`, `GEMINI.md` | `.agents/rules/` | `.agents/skills/` | project `mcp` / settings (verify) | `.agents/workflows/` |
| **Copilot** | `.github/copilot-instructions.md` | `.github/instructions/*.instructions.md` | `AGENTS.md` (team) | `.github/mcp.json`, `.vscode/mcp.json` | `.github/agents/*.md` |
| **Windsurf** | legacy `.windsurfrules` | `.windsurf/rules/*.md` | `AGENTS.md` | user config (mention) | `.windsurf/workflows/` |
| **Cline** | `.clinerules` | `.clinerules/` | — | `mcp_settings.json` / MCP UI | `memory-bank/*.md` |
| **Continue** | `.continuerc.json` | `.continue/rules/*.md` | — | `.continue/mcpServers/` | — |
| **Aider** | `CONVENTIONS.md` | — | — | — | `.aider.conf.yml` |

**Checklist-only hosts (no annex file):** **Continue**, **Aider**, and **Amazon Q Developer** — inventory via [scan-checklist.md](../scan-checklist.md) only. Amazon Q is distinct from **Kiro** ([annexes/kiro.md](../annexes/kiro.md)); rare/internal paths stay checklist bullets, not a dedicated annex unless a fixture later demands one.

**Primary sources**

- Cursor: [Rules](https://cursor.com/docs/context/rules), [Skills](https://cursor.com/docs/context/skills)
- Claude: [Settings](https://code.claude.com/docs/en/settings), [Memory](https://code.claude.com/docs/en/memory)
- Codex: [AGENTS.md](https://developers.openai.com/codex/guides/agents-md), [Hooks](https://developers.openai.com/codex/hooks), [Skills](https://developers.openai.com/codex/skills)
- Gemini CLI: [gemini-md.md](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md)
- Antigravity: [Rules & workflows](https://antigravity.google/docs/rules-workflows)
- Copilot: [Custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
- Cline: [Rules](https://docs.cline.bot/customization/cline-rules), [Memory Bank](https://docs.cline.bot/best-practices/memory-bank)
- Windsurf: [Workflows](https://docs.windsurf.com/windsurf/cascade/workflows)
- Continue: [Rules](https://docs.continue.dev/customize/deep-dives/rules)
- Aider: [aider.conf.yml](https://aider.chat/docs/config/aider_conf.html)
- Skills spec: [agentskills.io](https://agentskills.io/)

---

## 2. Detection signal catalog

### 2.1 Legacy host signals (scoring)

For each host, +1 per signal; highest score = inferred primary (report confidence: high ≥3, medium 2, low 1). Tie → list co-primary and ask in grill.

| Host | Signals (path or content) |
|------|---------------------------|
| Cursor | `.cursor/rules/*.mdc`, `.cursor/mcp.json`, recent `.cursor/` edits |
| Claude | `CLAUDE.md`, `.claude/settings.json`, `.mcp.json` |
| Codex | `.codex/config.toml`, `.codex/hooks.json`, root `AGENTS.md` with Codex-style proof |
| Antigravity | `.agents/rules/`, `.agents/workflows/` |
| Cline | `memory-bank/projectbrief.md`, `.clinerules/` |
| Copilot | `.github/instructions/*.instructions.md` |
| Windsurf | `.windsurf/rules/` |
| Continue | `.continue/rules/` |
| Aider | `.aider.conf.yml` + `CONVENTIONS.md` |

### 2.2 Signals (YAML)

```yaml
- signal_id: cursor_rules_mdc
  hosts: [cursor]
  path_globs: [".cursor/rules/*.mdc", ".cursor/rules/*.md"]
  content_heuristics: ["alwaysApply:", "globs:"]
  confidence: high
  recommend_scan_checklist_line: "Cursor .cursor/rules/*.mdc (alwaysApply vs glob-only)"

- signal_id: cursor_legacy_cursorrules
  hosts: [cursor]
  path_globs: [".cursorrules"]
  content_heuristics: []
  confidence: high
  recommend_scan_checklist_line: "Legacy .cursorrules (migrate content to .mdc; do not assume deprecated without Q6)"

- signal_id: claude_instructions
  hosts: [claude]
  path_globs: ["CLAUDE.md", "**/CLAUDE.md", ".claude/CLAUDE.md"]
  content_heuristics: ["@AGENTS.md", "@CONTEXT.md"]
  confidence: high
  recommend_scan_checklist_line: "CLAUDE.md and @ imports"

- signal_id: codex_agents_md
  hosts: [codex]
  path_globs: ["AGENTS.md", "**/AGENTS.md", "**/AGENTS.override.md"]
  content_heuristics: ["Proof", "verify", "npm test", "pytest"]
  confidence: high
  recommend_scan_checklist_line: "AGENTS.md / AGENTS.override.md (flag run-state paragraphs)"

- signal_id: antigravity_agents_dir
  hosts: [antigravity_ide, gemini_cli]
  path_globs: [".agents/rules/**", ".agents/workflows/**", ".agent/rules/**"]
  content_heuristics: ["alwaysApply", "description:"]
  confidence: medium
  recommend_scan_checklist_line: "Antigravity .agents/rules/ and .agents/workflows/ (verify .agent/ legacy)"

- signal_id: copilot_scoped_instructions
  hosts: [copilot]
  path_globs: [".github/copilot-instructions.md", ".github/instructions/*.instructions.md", "copilot-instructions.md"]
  content_heuristics: ["applyTo:"]
  confidence: high
  recommend_scan_checklist_line: "Copilot root + .github/instructions/*.instructions.md"

- signal_id: cline_memory_bank
  hosts: [cline]
  path_globs: ["memory-bank/*.md", "memory-bank/**"]
  content_heuristics: ["activeContext", "progress.md", "projectbrief"]
  confidence: high
  recommend_scan_checklist_line: "Cline memory-bank/ (run-state → emergency only)"

- signal_id: windsurf_rules
  hosts: [windsurf]
  path_globs: [".windsurf/rules/*.md", ".windsurfrules", ".windsurf/workflows/**"]
  confidence: high
  recommend_scan_checklist_line: "Windsurf .windsurf/rules/ and legacy .windsurfrules"

- signal_id: continue_rules
  hosts: [continue]
  path_globs: [".continue/rules/*.md", ".continuerc.json"]
  confidence: high
  recommend_scan_checklist_line: "Continue .continue/rules/"

- signal_id: aider_config
  hosts: [aider]
  path_globs: [".aider.conf.yml", "CONVENTIONS.md"]
  content_heuristics: ["read:", "conventions"]
  confidence: high
  recommend_scan_checklist_line: "Aider .aider.conf.yml and CONVENTIONS.md"

- signal_id: mcp_multi_file
  hosts: [cursor, claude, copilot, codex]
  path_globs: [".cursor/mcp.json", ".mcp.json", ".github/mcp.json", ".vscode/mcp.json"]
  content_heuristics: ["mcpServers", "command", "stdio"]
  confidence: high
  recommend_scan_checklist_line: "MCP configs (names only; flag secrets and duplicates)"

- signal_id: run_state_bloat
  hosts: [codex, claude, cline, cursor]
  path_globs: ["AGENTS.md", "CLAUDE.md", "memory-bank/progress.md", "PLANS.md"]
  content_heuristics: ["Current task", "Next steps", "Session", "Sprint", "Slice", "STATUS", "done:"]
  confidence: medium
  recommend_scan_checklist_line: "Run-state markers in agent files (trim candidates)"
```

### 2.3 Monorepo

- Scan **all** `**/AGENTS.md`, `**/CLAUDE.md`, nested `.cursor/rules/`.
- Report **which root** user should open in Cursor (workspace root vs package).
- Per-package rules: preserve globs; do not merge unrelated packages into one always-on rule.

### 2.4 Bloat heuristics (objective)

| Heuristic | Threshold | Suggested action |
|-----------|-----------|------------------|
| File tagged run-state | `activeContext`, `progress`, `PLANS`, `STATUS`, slice IDs | emergency or exclude from CONTEXT/rules |
| AGENTS.md length | >200 lines or >32 KiB (Codex cap hint) | trim run-state; keep proof + boundaries |
| Duplicate proof commands | 2+ different test commands across agent files | single command in AGENTS; note others |
| always-on rule count | >5 `alwaysApply: true` | split by glob; reduce always-on |

---

## 3. Forensic content taxonomy

Aligned with Cursor Landing output files:

```yaml
- type_id: glossary
  definition: Domain terms, business nouns, disambiguation.
  default_action: move_to_context
  cursor_output_file: CONTEXT.md

- type_id: conduct
  definition: Style, tone, general coding habits, reply shape.
  default_action: merge_to_mdc
  cursor_output_file: .cursor/rules/*.mdc

- type_id: boundary
  definition: Forbidden paths, do-not-touch dirs, safety limits.
  default_action: merge_to_agents_or_mdc
  cursor_output_file: AGENTS.md or .cursor/rules/*.mdc with globs

- type_id: proof_command
  definition: Test, lint, build verification commands.
  default_action: merge_to_agents
  cursor_output_file: AGENTS.md

- type_id: stack_gotcha
  definition: Short env/runtime pins (Node 20, WSL, etc.).
  default_action: merge_to_agents
  cursor_output_file: AGENTS.md

- type_id: architecture
  definition: Directory trees, layer maps, dependency diagrams.
  default_action: ask_user
  cursor_output_file: none
  note: Do NOT move to CONTEXT.md unless user explicitly wants glossary entries for layer names only.

- type_id: run_state
  definition: Session task, next steps, sprint/slice status, chat logs.
  default_action: trim_to_emergency
  cursor_output_file: docs/EMERGENCY-HANDOFF.md

- type_id: tool_native
  definition: Workflows, slash commands, IDE-only macros.
  default_action: leave
  cursor_output_file: none

- type_id: mcp_config
  definition: MCP server entries.
  default_action: inventory_only
  cursor_output_file: none
  note: Offer merge to .cursor/mcp.json on user request only; scrub secrets.

- type_id: hook
  definition: Codex/Claude lifecycle hooks.
  default_action: leave
  cursor_output_file: none
  note: Document in Scan Report; optional one-line in AGENTS.md "hooks live in .codex/..."

- type_id: skill
  definition: agentskills.io SKILL.md packages.
  default_action: leave
  cursor_output_file: none
  note: List paths; optional copy to .cursor/skills/ if user asks.
```

---

## 4. Conversion playbooks (per host)

### Claude → Cursor-first

- **CONTEXT.md:** glossary terms only (from CLAUDE.md domain sections).
- **AGENTS.md:** boundaries, read order, proof command.
- **`.mdc`:** conduct + scoped rules from `.claude/rules/`.
- **Leave:** `.claude/settings.json`, hooks, `.mcp.json`.
- **Bridge:** `CLAUDE.md` top → `@AGENTS.md` + `@CONTEXT.md` (Windows-safe).

### Codex → Cursor-first

- **AGENTS.md:** merge durable guardrails; strip run-state to emergency.
- **Leave:** `.codex/config.toml`, `.codex/hooks.json`.
- **Emergency:** capture `PLANS.md` if present.

### Copilot → Cursor-first

- Map each `.github/instructions/*.instructions.md` → separate `.mdc` with equivalent `globs` (from `applyTo`).
- **Leave:** `.github/copilot-instructions.md` for Copilot users unless Q6 replace.

### Antigravity / Gemini

- Inventory `.agents/rules/`, `GEMINI.md`, `AGENTS.md`; do not auto-merge precedence.
- **Leave:** `.agents/workflows/` (manual triggers).
- Glossary-only extraction to CONTEXT.md.

### Cline

- **CONTEXT.md:** static files only — `projectbrief.md`, `techContext.md` (terms, not logs).
- **Emergency:** `activeContext.md`, `progress.md`.
- **Never:** copy memory-bank logs into always-on rules.

### Windsurf / Continue / Aider

- Port scoped rules → `.mdc` with globs.
- **AGENTS.md:** proof command from config/conventions.
- **Leave:** tool-native config dirs unless Q6 replace.

---

## 5. Multi-agent conflict catalog

```yaml
- conflict_id: duplicate_mcp_stdio
  detection: Same server name in .cursor/mcp.json and .mcp.json
  default_recommendation: Inventory both; warn on port collision; offer merge only if user confirms; use env vars for secrets.
  cursor_landing_phase: Phase 0 scan; Phase 2 only on request

- conflict_id: run_state_context_pollution
  detection: memory-bank/activeContext.md or sprint text inside AGENTS.md
  default_recommendation: Trim to docs/EMERGENCY-HANDOFF.md; slim AGENTS.md

- conflict_id: competing_proof_commands
  detection: Different test commands in CLAUDE.md vs AGENTS.md vs .aider.conf.yml
  default_recommendation: One proof in AGENTS.md; note alternates in Scan Report

- conflict_id: duplicate_glossary
  detection: Same terms defined in CONTEXT.md, CLAUDE.md, GEMINI.md
  default_recommendation: Merge into CONTEXT.md; replace duplicates with links
```

---

## 6. Scan Report schema v2

Canonical spec: [../SCAN-REPORT-SCHEMA.md](../SCAN-REPORT-SCHEMA.md).

Phase 0 emits sections in **chat** (and optional `AGENT-INIT-SCAN.md` at Phase 1 start): stack, layout, `agent_surfaces_by_host`, `legacy_host_signals`, `trim_candidates`, `conversion_plan`, `risks`, `verify_commands`, `open_questions`.

---

## 7. MCP forensics addendum

| Topic | Guidance |
|-------|----------|
| **Inventory** | List server names, transport (stdio/http), paths — never paste secrets. |
| **Dedup** | Flag duplicates; **do not merge** without user approval. |
| **Secrets** | Replace inline keys with `${env:VAR}`; remind user to set env locally. |
| **Transport** | Stdio: absolute paths; `npx` needs non-interactive flags. Test command in terminal before committing config. |
| **Cursor Landing default** | Initializer does not write `.cursor/mcp.json`. |

---

## 8. Emergency handoff extensions

| Source | Extra capture |
|--------|----------------|
| Claude | User paste; optional note to check project memory path (home — do not read without permission) |
| Codex | `PLANS.md` excerpt if file exists |
| Cline | `memory-bank/activeContext.md` + `progress.md` excerpts into handoff sections |

---

## 9. Gaps vs Cursor Landing (applied)

| gap_id | priority | target | action taken |
|--------|----------|--------|--------------|
| antigravity_agents_rules | P0 | `annexes/gemini.md` | `.agents/rules/` documented |
| cline_memory_bank_bloat | P0 | `scan-checklist.md` | memory-bank run-state exclusion |
| copilot_scoped_instructions | P1 | `annexes/copilot.md` | new annex |
| windsurf_md_rules | P1 | `annexes/windsurf.md` | new annex |
| mcp_secret_leakage | P0 | `SKILL.md`, `annexes/mcp.md` | offer-only merge + secret scrub |
| legacy_cursorrules | P1 | `annexes/cursor.md` | legacy note + migrate guidance |
| scan_schema_v2 | P0 | `SCAN-REPORT-SCHEMA.md` | new file |
| legacy_host_signals | P1 | `scan-checklist.md` | scoring table in this doc §2.1 (JSON field `legacy_host_signals`; older label `primary_host_inference` retired) |

---

## 10. Grill / question bank

```yaml
- change: add
  question_id: Q11
  text: "Cline memory-bank detected — archive activeContext/progress into emergency handoff only, or skip?"
  automatable_from_scan: true
  when: signal cline_memory_bank

- change: add
  question_id: Q12
  text: "Duplicate MCP configs found — inventory only, or attempt merge into .cursor/mcp.json (secrets as env vars)?"
  automatable_from_scan: true
  when: signal mcp_multi_file

- change: modify
  question_id: Q3
  rationale: Pre-fill proof command from scan when found in AGENTS.md / CI / package.json scripts.
  automatable_from_scan: true
```

---

## 11. Scanner script feasibility

```yaml
recommend_build: defer
rationale: Checklist + schema v2 first; script after dogfood misses same signals twice.
minimum_signals: [.cursor/rules/*.mdc, CLAUDE.md, memory-bank/, .agents/rules/, .github/instructions/]
output_format: AGENT-INIT-SCAN.md
fallback: references/scan-checklist.md
max_depth: 6
respect_gitignore: true
```

---

## 12. Verify-locally checklist

- [ ] Antigravity: `.agents/rules/` vs `.agent/rules/` on installed build
- [ ] Gemini `context.fileName` includes custom instruction filenames
- [ ] Cursor `${env:VAR}` in `.cursor/mcp.json` on Windows PowerShell
- [ ] Codex `codex_hooks` feature flag if hooks.json present
- [ ] Claude `@` imports resolve on Windows without symlinks

---

## 13. Bibliography (primary sources only)

1. [Cursor Rules](https://cursor.com/docs/context/rules) — 2026-05-20  
2. [Cursor Skills](https://cursor.com/docs/context/skills) — 2026-05-20  
3. [Claude Code Settings](https://code.claude.com/docs/en/settings) — 2026-05-20  
4. [Claude Code Hooks](https://code.claude.com/docs/en/hooks) — 2026-05-20  
5. [Codex AGENTS.md](https://developers.openai.com/codex/guides/agents-md) — 2026-05-20  
6. [Codex Hooks](https://developers.openai.com/codex/hooks) — 2026-05-20  
7. [Agent Skills spec](https://agentskills.io/) — 2026-05-20  
8. [Gemini CLI gemini-md](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md) — 2026-05-20  
9. [Antigravity rules/workflows](https://antigravity.google/docs/rules-workflows) — 2026-05-20  
10. [VS Code Copilot custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions) — 2026-05-20  
11. [Cline Memory Bank](https://docs.cline.bot/best-practices/memory-bank) — 2026-05-20  
12. [Windsurf Workflows](https://docs.windsurf.com/windsurf/cascade/workflows) — 2026-05-20  

*Removed from raw export: third-party SEO blogs (techsy.io, nxcode.io, medium.com) unless corroborated by rows above.*
