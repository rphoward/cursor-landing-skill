# `.cursor/rules` output format (target repos)

Phase 0 **proposes** a rule set (Scan Report `proposed_mdc_rules`). Phase 2 **writes** only rules grounded in scan + grill — do not invent paths, globs, or foreign-doc claims not in the repo.

**Merge / dual-host:** When `AGENTS.md` or `GEMINI.md` stays in place for another host, extract Cursor-facing bullets into `.mdc` per [MERGE-TO-RULES.md](MERGE-TO-RULES.md). Each proposed rule should list `extract_from` + `merge_preview` in the Scan Report JSON.

**Cursor behavior (verify locally):** [Rules](https://cursor.com/docs/context/rules) — project rules in `.cursor/rules/*.mdc`; precedence Team → Project → User; `alwaysApply: true` loads every chat; `globs` attach when matching files are in context; `description` enables agent-requested rules. **`AGENTS.md`** is separate plain markdown (root and nested). **`GEMINI.md` / Antigravity paths** are not Cursor-native — inventory via annexes; do not assume Cursor loads them unless the user @-mentions or a rule links out.

**Factory pattern (reference):** several small always-on rules + glob-scoped rules — see [.cursor/rules/cursor-landing-mdc-authoring.mdc](../../.cursor/rules/cursor-landing-mdc-authoring.mdc) in this repo.

---

## Default rule set (brownfield init)

| File (typical) | `alwaysApply` | Purpose |
|----------------|---------------|---------|
| `conduct.mdc` | true | Links [`CONTEXT.md`](../../CONTEXT.md) + [`AGENTS.md`](../../AGENTS.md); reply style; proof reminder |
| `safety.mdc` | true | Destructive commands, scope, secrets, pause before large edits |

Templates: [assets/conduct.template.mdc](../assets/conduct.template.mdc), [assets/safety.template.mdc](../assets/safety.template.mdc).

**Activation pattern (no hard cap on rule count):** Propose only what scan + grill support. Prefer **thin always-on** (conduct + safety) plus **glob** or **agent_request** rules for stack/docs/architecture. Do not add always-on rules to hit a quota.

| Scan / grill signal | Typical pattern |
|---------------------|-----------------|
| Sparse repo, few guardrails | conduct + **thin** safety always-on; optional one glob from stack |
| Heavy existing `.mdc` / strict CI / ADRs | merge or glob-scope legacy content; avoid duplicating always-on |
| User Q13 “minimal” | conduct + thin safety only |
| User Q13 “thorough” | more glob rules + links to `docs/`; still avoid mega always-on |

**Yolo / fast-moving repos:** Keep **thin safety** always-on; reduce conduct/architecture always-on; use globs and external doc links instead.

**Add more** only when scan or grill justifies them (stack, monorepo package, `src/` vs `docs/`):

| File (example) | Activation | Source |
|----------------|------------|--------|
| `stack-typescript.mdc` | `globs: **/*.{ts,tsx}` | Existing `.cursor/rules`, Copilot `applyTo`, or package layout |
| `docs-style.mdc` | `globs: docs/**,**/*.md` | Repo `docs/` conventions or README |

Prefer **linking** durable foreign docs in rule bodies over copying them:

```markdown
- Domain terms: [CONTEXT.md](../../CONTEXT.md)
- ADRs: `docs/adr/001-auth.md` in the target repo (link in rule body when scan found it)
- API contract: `openapi.yaml` at the target repo root — do not duplicate in rules
```

If a path is **not** in the scan inventory, omit the link or list under Scan Report `open_questions` — do not hallucinate files.

---

## Scan Report: `proposed_mdc_rules` (Phase 0)

Repeat per planned rule:

| Field | Required | Example |
|-------|----------|---------|
| `filename` | yes | `safety.mdc` |
| `activation` | yes | `always` \| `glob` \| `agent_request` |
| `alwaysApply` | yes | true when `activation` is `always` |
| `globs` | if `glob` | `src/**/*.py` |
| `description` | if `agent_request` | Standards for Python services |
| `rationale` | yes | One line from scan/grill evidence |
| `source_paths` | yes | `.cursorrules`, `.github/instructions/foo.instructions.md` |
| `external_links` | optional | `docs/CONTRIBUTING.md` |
| `status` | yes | `write` \| `merge_existing` \| `skip_not_found` |
| `extract_from` | when merging from AGENTS/GEMINI/legacy | `[{ "path", "section", "content_kind" }]` — see [MERGE-TO-RULES.md](MERGE-TO-RULES.md) |
| `dest_sections` | optional | `conduct` \| `safety` \| `boundaries` \| `proof` \| `stack` \| `workflow` |
| `merge_preview` | when `extract_from` present | One line: what lands in this `.mdc` |

`status: skip_not_found` when a glob or link target has no evidence in the tree.

---

## Phase 2 write order (target repo)

Authoritative workflow: [SKILL.md](../SKILL.md) § Phase 2.

1. `CONTEXT.md` (glossary)
2. `AGENTS.md` (guardrails + proof) — **omit when Q6 leave** (dual-host)
3. `.cursor/rules/` — **conduct + safety** minimum from [assets/](../assets/) templates unless grill **Q13** chose one combined conduct; graft from `extract_from`; then optional `glob` / `agent_request` rules from Scan Report `proposed_mdc_rules`
4. Optional `CLAUDE.md` bridge per annex

Q6 applies **per artifact** — see [MERGE-TO-RULES.md](MERGE-TO-RULES.md). Grill **Q13** when Phase 2 creates or reshapes the rules set; **Q14** for dual-host preset (see [question-bank.md](question-bank.md)).

---

## Anti-hallucination

- Empty scan for `.cursor/rules/` → create default pair from templates; do not claim pre-existing rules.
- Scan found N legacy rules → list in report; merge content into proposed set; do not drop without Q6.
- No single mega-`alwaysApply` unless user explicitly chose one combined rule in grill.
