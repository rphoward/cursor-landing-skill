---
name: cursor-landing
description: >-
  Cursor Agent only. Cursor Landing: read-only scan, mini grill (≤5 questions),
  CONTEXT glossary + slim AGENTS + rules linking CONTEXT. Emergency mode:
  /cursor-landing emergency writes docs/EMERGENCY-HANDOFF.md for tool-switch or mid-task resume.
disable-model-invocation: true
---

# Cursor Landing

Initialize agent-facing docs in an **existing** repo: scan, mini grill, **CONTEXT.md** (glossary), slim **AGENTS.md**, rules linking CONTEXT.

**Host:** Cursor Agent only — else stop: *This skill requires Cursor Agent; install from `~/.cursor/skills/cursor-landing/`.* No Explore? Parent runs read-only scan (Phase 0); not a stop.

| Mode | Command |
|------|---------|
| Initializer | `/cursor-landing` |
| Emergency | `/cursor-landing emergency` |

## Outcomes

| Artifact | Purpose |
|----------|---------|
| Scan Report | Read-only inventory |
| CONTEXT.md | Glossary only |
| AGENTS.md | Guardrails + proof — no run catalogs |
| `.mdc` | Conduct; links CONTEXT |
| `docs/EMERGENCY-HANDOFF.md` | Emergency only |

## Phase 0 — Read-only scan

Prefer **Explore** (read-only). Else parent uses [references/scan-checklist.md](references/scan-checklist.md) + [references/annexes/INDEX.md](references/annexes/INDEX.md). Per-host paths live in annexes and the checklist; [references/research/AGENT-FORENSICS-RESEARCH-RESULTS.md](references/research/AGENT-FORENSICS-RESEARCH-RESULTS.md) is linked from annexes for scoring signals — do not paste forensics path tables into this skill. Do not edit target files.

Scan Report in **chat only** — follow [references/SCAN-REPORT-SCHEMA.md](references/SCAN-REPORT-SCHEMA.md). Phase 0 writes nothing to the repo. Optional: save `AGENT-INIT-SCAN.md` at **Phase 1 start** (before grill) if the user wants a file copy.

**Emit order (required):**

1. **Machine JSON first** — one fenced JSON code block (`schema_version` `"2.1"` when including `proposed_glossary`; `"2.0"` still valid), shaped for [references/scan-report.schema.json](references/scan-report.schema.json). Use property `legacy_host_signals` (not `primary_host_inference`). Populate optional **`proposed_glossary`** from glossary-classified extractions (`content_kind: glossary`); do not promote `architecture`, `run_state`, `proof`, or `stack` into glossary rows. Validate against the schema before posting. Shape reference: [references/examples/scan-report-example.json](references/examples/scan-report-example.json) — do not write fixtures into target repos.
2. **Human summary second** — markdown sections per [references/SCAN-REPORT-SCHEMA.md](references/SCAN-REPORT-SCHEMA.md), including a **Glossary candidates** table; wording in bullets is authoritative; JSON is the machine-first companion.

**Conversion plan step 1** for `CONTEXT.md` must cite **glossary sources only** (README glossary sections, agent intros, API/type names) — not project map trees or run-state files.

**Merge-heavy repos:** When scan finds `AGENTS.md`, `GEMINI.md`, `.agent/`, or legacy `.cursorrules`, populate `proposed_mdc_rules` with `extract_from` + `merge_preview` per [references/MERGE-TO-RULES.md](references/MERGE-TO-RULES.md). Phase 0 proposes; Phase 2 writes — do not paste whole foreign agent files into always-on `.mdc`.

## Emergency — Phase 0e

On **`/cursor-landing emergency`**:

1. Phase 0 scan only if needed for agent-file context.
2. Ask once: *Paste what you remember from the prior tool (task, blockers, commands) or **skip**.*
3. Git **best-effort** per [references/EMERGENCY-HANDOFF-FORMAT.md](references/EMERGENCY-HANDOFF-FORMAT.md) — never fail handoff on missing/broken git; no repair unless asked.
4. **Run-state excerpts** (when scan inventory includes them): **Cline** `memory-bank/` → excerpt `activeContext.md` / `progress.md` into handoff §3; **Codex** `PLANS.md` → read if present and excerpt task, blockers, next steps into §3 (~40 lines). Say `unknown` if a flagged file is missing. Never promote these into CONTEXT, AGENTS, or `.mdc`.
5. Write **`docs/EMERGENCY-HANDOFF.md`** (create `docs/` if missing). Template: [assets/EMERGENCY-HANDOFF.template.md](assets/EMERGENCY-HANDOFF.template.md).
6. Do not update AGENTS, CONTEXT, or `.mdc` unless user asks.
7. Echo **Resume prompt** in chat.

## Phase 1 — Mini grill (≤5, cap 10)

Initializer only. One question at a time; prefer scan over human. ~5 from [references/question-bank.md](references/question-bank.md).

**Conditional (scan/grill):** **Q11** if `memory-bank/`; **Q12** if duplicate MCP configs; **Q13** if Phase 2 will create or reshape `.cursor/rules/` (see [question-bank.md](references/question-bank.md) and Phase 2 **Rules minimum**).

**Ambiguity only:** Resolve duplicate terms, canonical names, and missing disambiguation — prefer scan-filled `proposed_glossary` as the draft; do not invoke external `/grill-me` or `/grill-with-docs` skills. When `proposed_glossary` is present, **Q4** confirms or corrects those rows (see [references/question-bank.md](references/question-bank.md)).

**Write order:** If scan found existing **CONTEXT.md**, **AGENTS.md**, **`GEMINI.md`**, **`CLAUDE.md`** (or **`.claude/CLAUDE.md`**), or **`.cursor/rules`**, ask **Q6 per artifact** (or offer **Q14 dual-host preset**). Until Q6 is answered, **no repo writes** — glossary answers stay in chat. After Q6: continue grill; extend glossary in chat (or incremental CONTEXT updates if user chose merge/leave and edits are additive). Before Phase 2 on a **merge** or **extract-to-rules** path, show a short **extraction table** in chat (`source_paths` → target `.mdc`) — user must see evidence. **Phase 2** does all durable file writes unless user explicitly asked to save `AGENT-INIT-SCAN.md` at Phase 1 start.

## Phase 2 — Write (trim, don't append)

Initializer only.

**Write order (target repo):** `CONTEXT.md` → `AGENTS.md` (if Q6 not **leave**) → `.cursor/rules/` → optional `CLAUDE.md` bridge. **Dual-host (Q14 or Q6 leave on AGENTS + GEMINI):** `CONTEXT.md` → `.cursor/rules/` only — extract guardrails from left-in-place files per [references/MERGE-TO-RULES.md](references/MERGE-TO-RULES.md). Do not skip ahead; glossary exists before rules link it.

| File | Rule |
|------|------|
| CONTEXT.md | [references/CONTEXT-FORMAT.md](references/CONTEXT-FORMAT.md) — four-column table from approved `proposed_glossary` + Phase 1 disambiguation; **12–20 term cap**; skip generic/low-confidence rows unless user confirms |
| AGENTS.md | [references/AGENTS-FORMAT.md](references/AGENTS-FORMAT.md); strip run state — **skip writes** when Q6 **leave** |
| GEMINI.md | **Skip writes** when Q6 **leave** (Antigravity-native) |
| Rules | [references/MDC-RULES-FORMAT.md](references/MDC-RULES-FORMAT.md) + [references/MERGE-TO-RULES.md](references/MERGE-TO-RULES.md) — see **Rules minimum** below |
| Proof | Grill Q3 — in **AGENTS** when rewritten; in **conduct.mdc** or agent_request rule when AGENTS **leave** |

**Rules minimum:** After Q6 on any existing `.cursor/rules/`, write **always-on** rules from templates unless Q13 chose **one combined conduct**:

- Default: [conduct.template.mdc](assets/conduct.template.mdc) + [safety.template.mdc](assets/safety.template.mdc) (`alwaysApply: true`; link [`CONTEXT.md`](CONTEXT.md) and [`AGENTS.md`](AGENTS.md) in bodies).
- Q13 **one combined conduct:** single always-on conduct rule merging thin safety bullets; do not also add a separate safety file unless user asks.
- **Additional rules:** `glob` or `agent_request` activation **only** from Scan Report `proposed_mdc_rules` entries with scan evidence — do not invent paths, globs, or foreign-doc links.
- **No mega always-on** duplicating stack, ADRs, or architecture unless Q13 explicitly chose one combined rule.

Link foreign repo docs in rule bodies when paths appeared in the scan inventory — do not invent.

**Q6 (per artifact):** **replace** / **merge** / **leave** — ask **per file** (CONTEXT, AGENTS, GEMINI, rules, CLAUDE), not one blanket answer. See [references/MERGE-TO-RULES.md](references/MERGE-TO-RULES.md). **Prefer merge** when the user wants Cursor-only cleanup; **prefer extract-to-rules** when AGENTS/GEMINI must stay for another host. **Merge** on AGENTS means reshape to [AGENTS-FORMAT.md](references/AGENTS-FORMAT.md), not append. **Merge** on rules means port scan evidence into `.mdc` with `source_paths` trace — show extraction table before writing. If merge cannot be evidenced, offer Q14 or replace rules only — do not balk silently. **CLAUDE.md** follows Q6 for that file. Grill **Q13** when creating or reshaping `.cursor/rules/` (see Phase 1).

**Claude Code bridge** (after `AGENTS.md` and `CONTEXT.md` exist): Claude Code auto-loads **`CLAUDE.md` only**, not `AGENTS.md` — see [references/annexes/claude.md](references/annexes/claude.md). Unless Q6 was **leave** for `CLAUDE.md`:

- If project **`CLAUDE.md`** exists (or **`.claude/CLAUDE.md`**): ensure top has `@AGENTS.md` and `@CONTEXT.md` import lines if missing; keep existing Claude-specific content below.
- If none exists and scan showed Claude use (existing `.claude/` or `CLAUDE.md` in report): offer to write minimal bridge from [assets/CLAUDE.bridge.template.md](assets/CLAUDE.bridge.template.md).
- On **merge** Q6 for `CLAUDE.md`, prefer adding missing `@` imports over duplicating AGENTS body into `CLAUDE.md`.
- **Windows:** use `@` imports, not symlinks.

No foreign run-state or layer maps unless the repo already owns them.

**MCP:** Do not add or merge `.cursor/mcp.json` unless the user asks. If merging: scrub secrets; use env vars; see [references/annexes/mcp.md](references/annexes/mcp.md). Grill **Q12** when duplicate MCP configs were scanned.

**Cline memory-bank:** Do not promote `memory-bank/activeContext.md` or `progress.md` to CONTEXT or always-on rules. Grill **Q11** when `memory-bank/` detected. See [references/annexes/cline.md](references/annexes/cline.md).

**`.cursor/rules` layout:** Grill **Q13** when Phase 2 will **create or reshape** `.cursor/rules/` (empty rules dir, replace/merge per Q6, or net-new always-on set). Default if user skips: **several small** always-on — [conduct.template.mdc](assets/conduct.template.mdc) + [safety.template.mdc](assets/safety.template.mdc). **One combined conduct** only when Q13 answer says so (no separate thin safety). See [references/MDC-RULES-FORMAT.md](references/MDC-RULES-FORMAT.md).

## Phase 3 — Verify

Init: link check; run proof from Q3 or note *proof not run* — do not block.

**CONTEXT acceptance gates** (blocking for initializer "done"):

| Gate | Pass |
|------|------|
| File exists | `CONTEXT.md` present after Phase 2 |
| Table | `## Glossary` with ≥1 row; each row has **Meaning** |
| Glossary-only | No proof commands, path trees, or `npm` / `pytest` / CI one-liners in body |
| Size | ≤ ~60 lines unless user explicitly OK'd more |
| Shape | Four columns per [CONTEXT-FORMAT.md](references/CONTEXT-FORMAT.md) when scan proposed glossary terms |

**Dual-host:** confirm AGENTS/GEMINI unchanged if Q6 leave; confirm `.mdc` set matches approved extraction table; CONTEXT passes gates above. **Cursor-only merge:** confirm AGENTS matches [AGENTS-FORMAT.md](references/AGENTS-FORMAT.md) when Q6 was merge/replace. Emergency: all sections + paste-ready resume prompt.

## Edge cases

Do not abort except host gate. Details: [references/troubleshooting.md](references/troubleshooting.md).

- Without **`/cursor-landing`** invoke → reply with exact command only
- Empty/home scan → confirm project root before writes
- Missing `docs/` or `.cursor/rules/` → create first
- No bulk-delete on existing agent files without explicit choice
- `cursor-landing/SKILL.md` at workspace root → warn; offer stop before writes

Load references only when the step needs them. Human setup: [README.md](README.md).
