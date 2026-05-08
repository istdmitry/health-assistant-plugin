# Configuration

Everything the plugin needs to find your data, your token, and your active providers.

## Files

| File | Tracked in git? | Purpose |
|------|-----------------|---------|
| `config/services.yaml.example` | Yes | Template you copy and edit |
| `config/services.yaml` | **No** (gitignored) | Your real paths and providers |
| `config/specialists.yaml` | Yes | Active specialists, data validity windows, lab category routing — usually doesn't need editing |
| `data/profile.json` | No (gitignored, lives in `data_dir`) | Demographics, allergies, medications |
| `data/problem-list.json` | No | Active health concerns, watchful waiting items |
| `data/tasks-log.json` | No | Pending health tasks |

## services.yaml — fields

```yaml
data_dir: "/absolute/path/to/health-data"
source_dir: "/absolute/path/to/medical-pdfs"

wearables:
  - provider: oura
    version: v2
    cache_dir: oura-cache
    auto_fetch: true

evidence:
  - provider: healthcare-data-hub
    type: mcp
    tools: [pubmed_search, fda_drug_lookup, clinical_trials_search, lookup_icd_code, calculate_bmi, health_topics, medrxiv_search, ncbi_bookshelf_search]

tasks:
  - provider: todoist-via-planner
```

| Field | Required | What it is |
|-------|----------|------------|
| `data_dir` | Yes | Where the plugin writes parsed reports, JSON profiles, daily/weekly/monthly snapshots. Owned by you, persists between sessions. |
| `source_dir` | Yes | Where you drop raw medical files — PDF lab results, scanned discharge summaries, photos of prescriptions. Plugin reads from here on `/save-report` and `/save-doc`. |
| `wearables[]` | No | Active wearable providers. Currently only Oura. Remove the section if you don't have a wearable. |
| `evidence[]` | No (auto-added) | Evidence MCP. Don't change unless you're swapping the data source. |
| `tasks[]` | No | Task router. `todoist-via-planner` requires the 8hats-planner plugin installed. |

## data_dir layout

The plugin creates this structure under `data_dir/`:

```
data_dir/
├── profile.json              ← demographics (run /health-profile)
├── problem-list.json         ← active concerns + watchful waiting
├── tasks-log.json            ← health tasks pending
├── index.json                ← inventory of all imported records
├── lab-results/              ← parsed labs by date: YYYY-MM-DD-<panel>.json
├── medical-docs/             ← parsed docs: discharge, imaging, ECG, vaccinations
├── oura-cache/               ← daily Oura JSON pulls
└── reports/
    ├── daily/                ← /briefing output
    ├── weekly/               ← /weekly output
    └── monthly/              ← /monthly output
```

Empty on first install. Populates as you use `/save-report`, `/save-doc`, `/briefing`, etc.

## Environment variables

Set in `~/.claude/settings.json` (or your shell):

| Var | Required | Purpose |
|-----|----------|---------|
| `OURA_PERSONAL_TOKEN` | Only if you use Oura | Bearer token for `https://api.ouraring.com/v2` |
| `NCBI_API_KEY` | Optional | Raises PubMed rate limit from 3 → 10 req/s |

```json
{
  "env": {
    "OURA_PERSONAL_TOKEN": "...",
    "NCBI_API_KEY": "..."
  }
}
```

## specialists.yaml — when to edit

The default routing covers most use cases. Edit if you want to:

- **Add or remove specialists** from the active set (`active_specialists`)
- **Change data validity windows** (`data_validity`) — e.g. shorten lipid panel from 180 → 120 days if you retest more often
- **Reroute lab categories** to different specialists (`category_routing`)

Each specialist has its own agent file at `agents/specialists/<name>.md` — keep that file in sync with the YAML if you add a new role.

## Verifying setup

After setup, run:

```text
/health-profile
```

The plugin should prompt you for demographics. If it errors with "data_dir not found", recheck the path in `services.yaml`. If it errors about `healthcare-data-hub` MCP, check that `npx` is on your PATH (Node.js 18+).
