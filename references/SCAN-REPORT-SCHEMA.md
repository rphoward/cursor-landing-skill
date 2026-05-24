# Scan Report schema v2 (Phase 0)

Read-only inventory for `/cursor-landing` Phase 0. Emit in **chat** by default. Optional file: `AGENT-INIT-SCAN.md` at Phase 1 start (before grill) if the user wants a copy.

**Machine schema:** [scan-report.schema.json](scan-report.schema.json) (`schema_version` `"2.1"` preferred; `"2.0"` still valid). Validate fixtures with that file; this markdown remains the human authority for wording and examples.

**v2.1 (backward compatible):** optional top-level `proposed_glossary` — omit on 2.0-style reports; no other required fields change.

Research basis: [research/AGENT-FORENSICS-RESEARCH-RESULTS.md](research/AGENT-FORENSICS-RESEARCH-RESULTS.md).

---

## Required sections

### 1. `stack`

| Field | Example |
|-------|---------|
| `detected_languages` | TypeScript, Python |
| `detected_frameworks` | Express, FastAPI |
| `package_managers` | pnpm, uv |
| `monorepo` | yes / no + note |

### 2. `layout`

| Field | Example |
|-------|---------|
| `workspace_root` | path user should open in Cursor |
| `source_roots` | `src/`, `apps/web/` |
| `nested_instruction_paths` | `apps/web/AGENTS.md` |

### 3. `agent_surfaces_by_host`

Repeat per detected host (`cursor`, `claude`, `codex`, `gemini_cli`, `antigravity_ide`, `copilot`, `windsurf`, `cline`, `continue`, `aider`, `mcp`):

| Field | Example |
|-------|---------|
| `host_id` | claude |
| `active_surfaces` | `CLAUDE.md`, `.mcp.json` |
| `skills_folders` | `.agents/skills/foo/SKILL.md` |
| `legacy_paths` | `.cursorrules` |
| `confidence` | high \| medium \| low |

### 4. `legacy_host_signals`

JSON property name (replaces older `primary_host_inference` label). Scoring when ambiguous: research doc §2.1.

| Field | Example |
|-------|---------|
| `inferred_host` | claude |
| `confidence` | high \| medium \| low |
| `evidence_signal_ids` | `claude_instructions`, `mcp_multi_file` |
| `co_primary` | cursor (if tie) |

### 5. `trim_candidates`

| Field | Example |
|-------|---------|
| `file_path` | `memory-bank/progress.md` |
| `type_id` | run_state (see research taxonomy) |
| `reason` | ephemeral task log |
| `suggested_action` | emergency_only \| exclude_from_context \| merge_to_agents \| ask_user |
| `confidence` | high |

**Never** suggest moving run-state into `CONTEXT.md` or always-on `.mdc`.

### 5b. `proposed_glossary` (optional, v2.1)

Harvest from README, types/modules, and **glossary sections** of agent files (`content_kind: glossary` in `extract_from` taxonomy). **Do not** promote `architecture`, `run_state`, `proof`, or `stack` into glossary rows.

Human summary must include a **Glossary candidates** table (even when JSON omits the array).

| Field | Required | Example |
|-------|----------|---------|
| `term` | yes | Knowledge base |
| `meaning` | yes | Curated Q&A corpus indexed for retrieval |
| `source_paths` | yes | `fictional-app/CLAUDE.md` |
| `confidence` | yes | high \| medium \| low |
| `not_confused_with` | optional | Vector store (infra) |
| `aliases` | optional | `["KB"]` |

Phase 2 writes `CONTEXT.md` from approved rows per [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md).

### 6. `proposed_mdc_rules` (Phase 0 proposal)

Per [MDC-RULES-FORMAT.md](MDC-RULES-FORMAT.md) — each item needs **`activation`** and **`rationale`** (one line from scan/grill evidence). Minimum proposal: `conduct.mdc` + `safety.mdc` (`activation`: `always`, `alwaysApply`: true). Add glob-scoped rules only with `source_paths` from scan.

**Merge / dual-host:** When `AGENTS.md` or `GEMINI.md` will stay for another host, every non-default rule should include **`extract_from`** + **`merge_preview`** so Phase 1 can show an extraction table. Playbook: [MERGE-TO-RULES.md](MERGE-TO-RULES.md).

| Field | Required | Example |
|-------|----------|---------|
| `filename` | yes | safety.mdc |
| `activation` | yes | always \| glob \| agent_request |
| `alwaysApply` | yes | true when `activation` is `always` |
| `globs` | if `glob` | src/**/*.ts |
| `description` | if `agent_request` | API route handlers |
| `rationale` | yes | Strict CI + existing scoped Copilot instructions |
| `source_paths` | yes | .cursorrules |
| `external_links` | optional | docs/CONTRIBUTING.md |
| `status` | yes | write \| merge_existing \| skip_not_found |
| `extract_from` | when porting from AGENTS/GEMINI/legacy | `[{ "path": "AGENTS.md", "section": "§4 Behavioral", "content_kind": "conduct" }]` |
| `dest_sections` | optional | `["conduct", "proof"]` |
| `merge_preview` | when `extract_from` present | "Scope + secrets bullets → safety.mdc; link GEMINI for Antigravity" |

### 7. `conversion_plan`

Ordered steps for Phase 2 (proposal only in Phase 0):

| Field | Example |
|-------|---------|
| `step` | 1 |
| `target_file` | CONTEXT.md |
| `source_paths` | `CLAUDE.md` (glossary sections only) |
| `merge_strategy` | merge \| replace \| leave \| extract_to_mdc |
| `notes` | optional | Step 1: glossary sections only — not project map trees |

### 8. `verify_commands`

| Field | Example |
|-------|---------|
| `candidates` | `pnpm test`, `pytest` |
| `recommended_proof` | `pnpm run lint && pnpm test` |
| `source` | package.json scripts / CI / grill Q3 |

### 9. `risks` (optional)

| Field | Example |
|-------|---------|
| `risk_type` | mcp_duplicate \| secret_in_repo \| conflicting_proof |
| `description` | same stdio server in two MCP files |
| `mitigation` | inventory only; offer merge if user asks |

### 10. `open_questions` (optional)

| Field | Example |
|-------|---------|
| `question_id` | Q11 |
| `description` | memory-bank detected — archive to handoff? |

---

## MCP block (always when MCP files exist)

Top-level JSON object `mcp_inventory` (or human subsection under `risks`):

| Field | Example |
|-------|---------|
| `config_paths` | `.cursor/mcp.json`, `.mcp.json` |
| `server_names` | names only — no tokens |
| `duplicate_servers` | `["postgres"]` |
| `secrets_flagged` | false |
| `cursor_landing_default` | `inventory_only` \| `offer_merge_if_user_asks` |

---

## Example (abbreviated)

```markdown
# Agent init scan — example-repo

scan_date: 2026-05-20
schema_version: "2.1"

## Stack
- Languages: TypeScript
- Monorepo: no

## Agent surfaces
| Host | Paths | Confidence |
|------|-------|------------|
| Claude | CLAUDE.md, .mcp.json | high |
| Cursor | .cursorrules (legacy) | medium |

## Legacy host signals
- Inferred: claude (high) — signals: claude_instructions, mcp_multi_file

## Trim candidates
| Path | Type | Action |
|------|------|--------|
| memory-bank/progress.md | run_state | emergency_only |

## Glossary candidates
| Term | Meaning (draft) | Not confused with | Confidence |
|------|-----------------|-------------------|------------|
| Widget | Domain object users configure | UI component | high |

## Conversion plan (proposed)
1. CONTEXT.md ← glossary terms from CLAUDE.md only
2. AGENTS.md ← boundaries + proof from package.json
3. .cursor/rules/conduct.mdc ← from conduct.template
4. CLAUDE.md ← add @AGENTS.md @CONTEXT.md if merge

## Verify
- Recommended proof: `pnpm test`

## Open questions
- Q12: MCP duplicate postgres — merge or inventory only?
```
