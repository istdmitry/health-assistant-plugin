# Connectors

Three external data sources the plugin can talk to. Only `healthcare-mcp` is required for the GP and specialists to function — the others are optional.

## 1. healthcare-mcp (required, auto-installed)

**What** — MCP server bundling clinical evidence sources: PubMed, FDA, ClinicalTrials.gov, ICD-10, MedRxiv, NCBI Bookshelf, BMI calculator. Published as the `healthcare-mcp` npm package by Cicatriz; the upstream repository is <https://github.com/Cicatriiz/healthcare-mcp-public>.

**How it's wired** — `plugins/health-assistant/.mcp.json`:

```json
{
  "healthcare-data-hub": {
    "command": "npx",
    "args": ["-y", "healthcare-mcp"],
    "env": {
      "NCBI_API_KEY": "${NCBI_API_KEY:-}"
    }
  }
}
```

`npx -y` makes Claude Code download and run the package on first launch. No manual clone, no build step.

**Tools exposed:**

| Tool | What it does |
|------|--------------|
| `pubmed_search` | Literature search by query — returns titles, abstracts, PMIDs |
| `fda_drug_lookup` | Drug labels: ingredients, indications, warnings, interactions |
| `clinical_trials_search` | Active trials by condition / location |
| `lookup_icd_code` | ICD-10 code by description, or description by code |
| `calculate_bmi` | Returns BMI + WHO classification |
| `health_topics` | MedlinePlus health topic summaries |
| `medrxiv_search` | Pre-print medical research |
| `ncbi_bookshelf_search` | Reference textbooks |

The GP and every specialist are instructed to use these tools (and only these) for clinical claims — `WebFetch`/`WebSearch` are explicitly forbidden for medical evidence.

**Optional API key** — without one, NCBI rate-limits to 3 req/s. Get a free key at <https://www.ncbi.nlm.nih.gov/account/settings/> → "API Key Management" and set `NCBI_API_KEY` in `~/.claude/settings.json` for 10 req/s.

**Troubleshooting:**

| Symptom | Fix |
|---------|-----|
| MCP fails to start, "command not found: npx" | Install Node.js 18+ |
| First call hangs ~30s | Normal — `npx` downloads the package on first run, then caches |
| `Rate limit exceeded` from PubMed | Add `NCBI_API_KEY` (see above) |
| `Tool not found: pubmed_search` | Restart Claude Code so the MCP server registers |

## 2. Oura Ring v2 (optional)

**What** — your sleep, readiness, activity, HRV, resting HR. Powers the lifestyle-coaching half of the GP.

**Setup:**

1. Get a personal access token: <https://cloud.ouraring.com/personal-access-tokens>
2. Add to `~/.claude/settings.json`:
   ```json
   {
     "env": {
       "OURA_PERSONAL_TOKEN": "your-token"
     }
   }
   ```
3. In `services.yaml`, leave the `wearables` section as-is (`auto_fetch: true`).

The GP fetches today's and yesterday's daily summaries on demand and caches them under `data_dir/oura-cache/YYYY-MM-DD.json`.

**Endpoints used** (see `adapters/wearables/oura-api.md`):

- `daily_sleep` — sleep score, deep/REM, latency, efficiency
- `daily_readiness` — readiness score, temperature deviation, resting HR, HRV balance
- `daily_activity` — steps, active calories, activity score

Auth: `Authorization: Bearer $OURA_PERSONAL_TOKEN`.

**Skip Oura** — remove the `wearables:` section from `services.yaml`. The GP will produce labs-only briefings.

## 3. Todoist via 8Hats Planner (optional)

**What** — when the GP wants to create a follow-up task ("retest LDL in 60 days", "schedule annual physical"), it can route the task into your Todoist via the 8Hats Planner agent.

**Requires:** the `8hats-planner` plugin installed and configured (it owns the Todoist credentials).

**How it works** — when the GP detects an action, it confirms with you, then issues a planner-keyword phrase ("Create a Todoist task: …") that the planner picks up and processes. No direct Todoist API calls from this plugin.

**Skip Todoist** — leave the `tasks:` section out of `services.yaml`. The GP will record actions in `data/tasks-log.json` only.

## Summary

| Connector | Required? | Setup time |
|-----------|-----------|------------|
| healthcare-mcp | **Required** | Zero — auto-installed |
| Oura | Optional | 2 min (token) |
| Todoist via planner | Optional | Requires 8hats-planner plugin |
