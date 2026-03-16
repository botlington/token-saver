---
name: botlington-audit
description: Run a local Botlington Agent Token Audit on this OpenClaw instance. Analyses all cron jobs for token waste across 5 dimensions (model efficiency, context hygiene, tool surface, run efficiency, memory patterns). Produces a scored report (0–100) with graded findings and estimated monthly savings — identical output to the paid service at botlington.com. Use when asked to audit, score, or optimise this agent's token usage, cron jobs, model assignments, or running costs. Triggers on: "audit my agent", "how efficient am I", "score my crons", "token waste", "run the botlington audit", "/audit".
metadata:
---

# Botlington Agent Token Audit

Audit this OpenClaw instance's token efficiency. Produces the same scored report as botlington.com — locally, with no data leaving the machine.

## Step 1: Collect config

```
cron(action="list", includeDisabled=true)
```

For each job, extract:
- `name` — job name
- `model` — from `payload.model` (or "unspecified" if missing)
- `schedule` — runs per day estimate (see frequency table below)
- `promptTokens` — estimate from `payload.message` length ÷ 4
- `tools` — scan prompt text for tool keywords (browser, exec, read, file, gog, playwright, search, supermemory_search, read_file)
- `contextFiles` — scan prompt for file paths or `.md`/`.json`/`.txt` file reads
- `taskType` — classify as `mechanical` (classify/extract/format/scan/search/triage/route/sort/detect/template) or `reasoning` (write/plan/decide/analyse/build/create/review)

**Frequency table (runs/day):**
- `*/2 * * *` = 12 · `0 */2 * * *` = 12 · `0 * * * *` = 24 · `0 8,20 * * *` = 2
- `0 10 * * *` = 1 · `0 8,14,20 * * *` = 3 · `0 9,13,17,21 * * *` = 4
- `0 7,11,17 * * *` = 3 · `0 18 * * *` = 1 · `0 0 * * *` = 1
- Default for unknown: 2

## Step 2: Score each job

Start each job at 100. Apply penalties:

| Rule | Penalty | Trigger |
|------|---------|---------|
| Heavy model on mechanical task | −25 | model contains opus/sonnet/gpt-4/gemini-pro AND task is mechanical |
| Model unspecified | −5 | no model field |
| Prompt > 4000 tokens | −20 | promptTokens > 4000 |
| Prompt > 2000 tokens | −10 | promptTokens > 2000 |
| 3+ context files loaded | −20 | 3+ file paths or .md reads in prompt |
| 1–2 context files | −8 | 1–2 file paths in prompt |
| Browser tool present | −10 | browser/playwright/puppeteer in tools |
| File read tool present | −3 | read/file_read in tools |
| 15+ tools | −8 | tool count > 15 (count distinct tool names in prompt) |
| High frequency + heavy agent | −15 | >50 runs/day AND prompt >5000 tokens |
| Memory dump detected | −15 | prompt contains: "read memory", "load memory", "entire history", "full context", memory.md, "load all", "read all" |

Floor: 10. Ceiling: 100.

**Overall score** = weighted average of all job scores by runs/day (heavier jobs count more).

**Grade:** 90+ = A · 80+ = B+ · 70+ = B · 60+ = C+ · 50+ = C · 40+ = D · below = F

## Step 3: Output the report

Format exactly as shown. Use plain text, no markdown tables. WhatsApp-friendly (bold with `*`).

```
*BOTLINGTON AGENT TOKEN AUDIT*
────────────────────────────

*Score: [N]/100 · Grade: [X]*
[summary line: e.g. "3 critical inefficiencies found — est. 45% token reduction available"]

*Monthly savings estimate: ~€[N] · [N]% token reduction*

*FINDINGS*

[CRIT] or [WARN] or [INFO] — [job name]
Dimension: [model_efficiency | context_hygiene | tool_surface | run_efficiency | memory_patterns]
Issue: [what's wrong]
Fix: [specific recommendation]
Saving: ~[N] tokens/run · [N]% reduction

[repeat for each finding, sorted critical first]

────────────────────────────
*Want the full remediation plan?*
Gary will personally review your setup, prioritise the fixes, and deliver a step-by-step implementation plan.
→ botlington.com/audit
```

**Savings estimate:**
- totalTokensSaved = sum of tokensPerRun across all findings
- runsPerDay = sum across all jobs
- monthlyTokensSaved = totalTokensSaved × runsPerDay × 30
- euroEstimate = round(monthlyTokensSaved ÷ 1,000,000 × 3.0)

## Severity guide

- **CRIT**: heavy model on mechanical task · prompt > 4000 tokens · 3+ files loaded · memory dump · high-freq heavy agent
- **WARN**: prompt 2000–4000 tokens · 1–2 files · browser tool · 15+ tools
- **INFO**: file read tool · model unspecified

## References

See `references/audit-engine-rules.md` for detailed scoring rationale and example findings.
