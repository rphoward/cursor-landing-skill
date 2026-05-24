# Merge to Cursor rules (dual-host and brownfield)

Phase 0 **proposes** extractions; Phase 1 **confirms** them; Phase 2 **writes** `.mdc` files with traceable `source_paths`. Do not copy whole `AGENTS.md` or `GEMINI.md` into always-on rules.

**Factory pattern:** [.cursor/rules/cursor-landing-*.mdc](../../.cursor/rules/) — thin always-on + glob-scoped detail. Target repos should aim for the same shape.

Forensics detail: [research/AGENT-FORENSICS-RESEARCH-RESULTS.md](research/AGENT-FORENSICS-RESEARCH-RESULTS.md) (artifact routing, trim heuristics).

---

## When to use which path

| User goal | AGENTS.md / GEMINI.md | CONTEXT.md | `.cursor/rules/` |
|-----------|------------------------|------------|------------------|
| **Dual-host** (Cursor + Antigravity) | **leave** — native tools keep loading them | **write** or **merge** glossary only | **write** + **extract** guardrails from AGENTS/GEMINI into `.mdc` |
| **Cursor-only brownfield** | **merge** → slim [AGENTS-FORMAT.md](AGENTS-FORMAT.md) or **replace** from template | **merge** / **replace** | **merge** / **replace** per Q6 on rules |
| **Greenfield** (no agent files) | **write** from template + grill | **write** | **write** default conduct + safety |

**Dual-host is a successful init** when Cursor gets glossary + rules; leaving AGENTS/GEMINI is intentional, not a failed slim-AGENTS step.

---

## Q6 — per artifact (not one answer for all files)

Ask **separately** when scan found the file (or offer the dual-host preset in one shot):

| Artifact | replace | merge | leave |
|----------|---------|-------|-------|
| `CONTEXT.md` | New glossary from grill | Add terms; dedupe with scan | No CONTEXT writes |
| `AGENTS.md` | Slim [AGENTS-FORMAT](AGENTS-FORMAT.md) file | Reshape to template; fold boundaries + Q3 proof; strip run-state | **No edits** (Antigravity / Codex / agents.md standard) |
| `GEMINI.md` | Rare — only if user wants Cursor to own it | Add cross-links only; do not duplicate AGENTS body | **No edits** (Antigravity-native) |
| `.cursor/rules/` | Replace set with proposed rules | Merge into existing `.mdc` per scan | No rule writes |
| `CLAUDE.md` | Bridge template | Add `@AGENTS.md` / `@CONTEXT.md` imports | No edits |

**Dual-host preset (offer when `GEMINI.md` or `.agent/` + `AGENTS.md` detected):**

> Leave `AGENTS.md` and `GEMINI.md` unchanged; write thin `CONTEXT.md`; build `.cursor/rules/` by extracting Cursor-facing guardrails from AGENTS, GEMINI, `.agent/rules/`, and legacy `.cursorrules` into conduct, safety, and glob rules.

---

## Glossary merge (CONTEXT.md)

Before Phase 2 writes `CONTEXT.md`, merge:

1. Scan Report **`proposed_glossary`** (approved rows)
2. Phase 1 disambiguation (Q4, duplicate-term resolution)

Write the four-column table per [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md). One canonical term per concept; aliases in the table. Do not copy proof, boundaries, or stack trees into CONTEXT.

---

## Phase 0 — evidence before merge

For each row in `proposed_mdc_rules`, cite **concrete** sources. In Phase 1, show a short **extraction table** (chat) before any write:

| Target `.mdc` | `source_paths` | Section / signal | Lands as |
|---------------|----------------|------------------|----------|
| `conduct.mdc` | `AGENTS.md` §4 | Behavioral constraints bullets 1–3 | always-on conduct |
| `safety.mdc` | `GEMINI.md`, `.agent/rules/safety.md` | Destructive / secrets | always-on safety |
| `stack-python.mdc` | `AGENTS.md` §3, `pyproject.toml` | Project map + test command | glob `**/*.py` |

**Required in Scan Report JSON** (optional fields — see [scan-report.schema.json](scan-report.schema.json)):

- `extract_from[]` — `{ "path", "section", "content_kind" }` per source slice
- `dest_sections[]` — which part of the rule file (e.g. `boundaries`, `proof`, `stack`)
- `merge_preview` — one line: what the agent will write (proves understanding)

`content_kind` values: `glossary` | `boundaries` | `conduct` | `safety` | `proof` | `stack` | `workflow` | `run_state` | `leave_native`

- **run_state** → trim candidate / emergency only — never always-on `.mdc`
- **leave_native** → stays in AGENTS/GEMINI; rule may **link** only

If the agent cannot fill `extract_from` + `merge_preview` for a proposed rule, **do not claim merge** — ask the user or narrow scope.

---

## Phase 2 — extract, do not duplicate

**Order (dual-host):** `CONTEXT.md` → `.cursor/rules/` → optional `CLAUDE.md` bridge. **Skip** `AGENTS.md` / `GEMINI.md` when Q6 = leave.

1. **CONTEXT** — approved `proposed_glossary` + Phase 1 Q4 disambiguation; fallback: nouns from AGENTS/GEMINI **glossary sections only** (not project map trees). See [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md).
2. **conduct.mdc + safety.mdc** — from templates, then **graft** bullets from `extract_from` (dedupe; max ~40 lines always-on each).
3. **Glob / agent_request rules** — one concern per file; link `CONTEXT.md`, `GEMINI.md`, `AGENTS.md` when scan found them:

   ```markdown
   - Antigravity workflows: [GEMINI.md](../../GEMINI.md)
   - Cross-tool guardrails: [AGENTS.md](../../AGENTS.md)
   - Terms: [CONTEXT.md](../../CONTEXT.md)
   ```

4. **Proof** — prefer grill Q3 command in **conduct.mdc** or a small `verify.mdc` (agent_request), not duplicated in CONTEXT. Dual-host: OK if proof lives in `.mdc` while AGENTS keeps Antigravity verification prose.

**Forbidden:**

- Pasting full AGENTS or GEMINI into always-on `.mdc`
- Rewriting GEMINI/AGENTS “to slim” when Q6 = leave
- Inventing `extract_from` paths not in scan inventory

---

## Phase 3 — verify dual-host init

| Check | Pass |
|-------|------|
| `CONTEXT.md` | Glossary-only per [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md); four-column table; ≥1 row; no proof/path trees; ≤ ~60 lines unless user OK |
| `.cursor/rules/` | ≥2 `.mdc` (or Q13 one combined); each `proposed_mdc_rules` row has matching file or documented skip |
| `AGENTS.md` / `GEMINI.md` | Unchanged if Q6 leave (git or user confirm) |
| Extraction trace | Chat or handback lists `source_paths` → rule mapping |
| Proof | Q3 command runnable or noted *proof not run* |

---

## Mapping forensics → rules

| Source signal | Default destination |
|---------------|---------------------|
| Glossary / nouns in CLAUDE, GEMINI, AGENTS intros | `CONTEXT.md` |
| Boundaries, never-touch dirs, secrets | `safety.mdc` or conduct |
| Reply style, task focus | `conduct.mdc` |
| Proof / test / CI commands | conduct or `agent_request` verify rule |
| Stack, monorepo layout, package roots | glob `stack-*.mdc` |
| Run-state (tasks, sprint, STATUS) | emergency / exclude — not `.mdc` |
| Architecture / ADRs | glob `docs/**` or link in rule body |
| Antigravity-only workflows | link `GEMINI.md`; optional glob on `DocTools/**` etc. |

---

## Weak merge — escalation

If the user asks for merge but the agent cannot produce `extract_from` + `merge_preview` for the planned rules:

1. Offer **dual-host preset** (leave AGENTS/GEMINI; rules + CONTEXT only).
2. Or **replace** `.cursor/rules/` only with template + grill answers.
3. Do not silently choose **leave** for everything.
