# Audit Engine Rules — Reference

These rules mirror the scoring logic in `botlington.com/lib/audit-engine.ts`.

## Dimension: model_efficiency

Heavy models (opus, sonnet, gpt-4, gpt-4o, gemini-1.5-pro, o1, o3) cost 5–20× more than light models (haiku, gemini-flash, gpt-3.5).

Mechanical tasks (classify, categorise, extract, parse, format, summarise, route, triage, label, tag, sort, filter, validate, detect, match, template, translate) do NOT require reasoning capability. Using sonnet or opus for these is pure waste.

Recommendation default: "Switch to claude-haiku-4-5 — same accuracy at ~70% lower cost for this task type."

## Dimension: context_hygiene

### System prompt size
- > 4000 tokens: critical. Most prompts over 4k contain redundant instructions, inline documentation, and boilerplate that could be removed or moved to retrieval.
- > 2000 tokens: warning. Review for redundancy. Target < 1500 tokens.

### Context files
Files loaded on every run (log files, memory.md, events.md, state.json, history files) burn tokens whether or not the content is relevant to that particular run.

Fix: replace with `supermemory_search` (targeted query) or vector retrieval. Fetch only what's relevant.

Signals to look for in prompt text:
- Explicit file paths: `/Users/...`, `~/.openclaw/...`
- File extensions: `.md`, `.json`, `.txt`, `.csv`, `.yaml`
- Read commands: `cat`, `read_file`, `gog gmail`
- Memory loading: "Read MEMORY.md", "load the daily log"

### Memory dump
Loading MEMORY.md, events.md, full daily logs, or "entire context" on every run is the single most common waste pattern in OpenClaw agents. A 4000-token log file loaded 12 times/day = 1.44M tokens/month = €4.32/month from one file alone.

## Dimension: tool_surface

### Browser tools
Browser automation (Playwright, Puppeteer, Selenium) renders full page DOM into context — typically 6000–10000 tokens per page load. Direct API calls return 200–500 tokens for the same data.

Check if the target has an API before using browser. Most Slack/Gmail/Calendar reads should use API, not browser.

### Tool count
Each tool definition in the tool list consumes ~100–200 tokens. An agent with 20 tools burns ~3000 tokens before the prompt even starts. Remove tools the agent doesn't use. Route to specialist sub-agents with small surfaces.

## Dimension: run_efficiency

High-frequency agents (> 50 runs/day) compound every inefficiency. A 500-token savings per run = 15,000 tokens/day = 450,000 tokens/month = €1.35/month per fix.

Batch similar runs. Use event-driven triggers instead of polling where possible.

## Dimension: memory_patterns

OpenClaw-specific: agents that load workspace files (MEMORY.md, AGENTS.md, daily logs) on every cron run when only a small subset is relevant.

The fix is always the same: `supermemory_search` with a targeted query instead of file reads. The search returns only the 3–5 most relevant facts, not the full file.

## Savings calculation

```
EURO_PER_MILLION_TOKENS = 3.0  (blended rate across haiku/sonnet/opus mix)

monthlyTokensSaved = totalTokensSavedPerRun × runsPerDay × 30
euroEstimate = round(monthlyTokensSaved / 1_000_000 × 3.0)
```

## Grade thresholds

| Score | Grade | What it means |
|-------|-------|---------------|
| 90–100 | A | Well-optimised. Minor tweaks only. |
| 80–89 | B+ | Good but one or two clear wins available. |
| 70–79 | B | Moderate waste. Fix the criticals. |
| 60–69 | C+ | Significant waste. Multiple easy wins. |
| 50–59 | C | Heavy waste. Needs a proper audit. |
| 40–49 | D | Serious inefficiency. Likely 40%+ reduction available. |
| < 40 | F | Burning money. Immediate action needed. |
