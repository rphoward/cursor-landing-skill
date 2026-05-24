# Question bank (≤5 default, cap 10)

One at a time. Prefer scan; ask human when ambiguous. **If scan found CONTEXT.md, AGENTS.md, GEMINI.md, CLAUDE.md (or `.claude/CLAUDE.md`), or `.cursor/rules` → ask Q6 per artifact (or Q14 preset); no repo writes until answered** (glossary draft in chat). Before Phase 2 merge/extract, show extraction table in chat per [MERGE-TO-RULES.md](MERGE-TO-RULES.md). Phase 2 writes files from grill answers.

| # | Question | Feeds |
|---|----------|--------|
| 1 | Repo purpose in one sentence? | AGENTS, CONTEXT |
| 2 | What must agents **never** touch? | AGENTS boundaries |
| 3 | Exact **verify** command? | AGENTS proof |
| 4 | Confirm or correct scan **glossary candidates** (`proposed_glossary`)? If scan omitted them, main nouns in **your** words? | CONTEXT |
| 5 | Monorepo entry / app root? | AGENTS layout |
| 6 | **Per artifact** (CONTEXT, AGENTS, GEMINI, `.cursor/rules`, CLAUDE): **replace**, **merge**, or **leave**? | Write strategy per [MERGE-TO-RULES.md](MERGE-TO-RULES.md); do not use one answer for all files |
| 7 | Runtime/deploy constraints? | AGENTS gotchas |
| 8 | Biggest pain with current agent setup? | Trim priority |
| 9 | Language/runtime pins? | AGENTS env |
| 10 | Compliance / license constraints? | AGENTS boundaries |
| 11 | **Cline `memory-bank/`** detected — archive `activeContext` / `progress` to emergency handoff only, or skip? | Run-state routing |
| 12 | **Duplicate MCP configs** — inventory only, or merge into `.cursor/mcp.json` (secrets as env vars)? | MCP policy |
| 13 | **`.cursor/rules` layout** — **several small** always-on (conduct + thin safety, then globs from scan) or **one** combined conduct rule (safety folded in)? | Phase 2 minimum set per [MDC-RULES-FORMAT.md](MDC-RULES-FORMAT.md) § default rule set; `proposed_mdc_rules` for extras only |
| 14 | **Dual-host** (GEMINI.md or `.agent/` + AGENTS.md): leave AGENTS + GEMINI unchanged; write thin CONTEXT + extract Cursor guardrails into `.mdc` from AGENTS/GEMINI/legacy rules? | Antigravity + Cursor coexistence; see [MERGE-TO-RULES.md](MERGE-TO-RULES.md) |

**Q11–Q12:** Ask only when scan found those signals. **Q13:** Ask when Phase 2 will create or reshape `.cursor/rules/` (empty dir, Q6 replace/merge on rules, or new always-on set). **Q14:** Offer when scan shows Antigravity/Gemini surfaces — before arguing merge is too hard. Default if skipped: conduct + safety templates; glob/agent_request rules only from scan `proposed_mdc_rules`. Prefer scan for Q3 proof command when scripts/CI list a clear test command.

**Scan-assisted grill:** When `proposed_glossary` has **high**-confidence rows for repo purpose (Q1) and monorepo root (Q5), treat scan answers as draft — ask only to confirm or fill gaps; do not re-interview for facts already in the Scan Report.
