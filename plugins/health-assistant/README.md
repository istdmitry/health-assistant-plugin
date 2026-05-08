# Health Assistant

Personal medical assistant for Claude Code. A General Practitioner (GP) agent + 9 specialist subagents review your lab results, medical documents, and Oura Ring data, then produce SOAP-style daily briefings, weekly reports, monthly strategic reviews, and on-demand MDT (multi-disciplinary) consultations. Evidence-based via PubMed, FDA, ClinicalTrials.gov, ICD-10. Bilingual EN/RU.

> **This plugin is not a doctor.** It interprets data and surfaces patterns. Every output recommends consulting a physician for medical decisions. No prescriptions, no diagnoses, no prognoses.

## What it does

- **Daily briefing** — `/briefing` → 4-7 sentences: yesterday's Oura vs baseline, active problems, overdue tasks
- **Weekly report** — `/weekly` → full SOAP for 7 days with Oura patterns and validity audit
- **Monthly review** — `/monthly` → 30-day trends, MDT auto-trigger on stale or abnormal data, screening recommendations
- **MDT consult** — `/consult` → launches relevant specialists in parallel, synthesizes urgent / important / routine findings
- **Save lab report** — `/save-report` → extracts structured data from a PDF lab result, problems list updated automatically
- **Save medical doc** — `/save-doc` → discharge summaries, prescriptions, referrals, imaging, ECG, vaccinations
- **Health profile** — `/health-profile` → set/update demographics, allergies, medications, conditions
- **Health query** — `/health-query` → search your data: abnormal values, what's stale, freshness audit

### Connected services

| Service | How accessed | What for |
|---------|-------------|----------|
| **healthcare-mcp** | npm package via `npx -y healthcare-mcp` (auto-installed) | PubMed, FDA, ClinicalTrials, ICD-10, MedRxiv, NCBI Bookshelf, BMI |
| **Oura Ring v2** | REST API, Personal Access Token | Sleep, readiness, activity, HRV, resting HR |
| **Todoist** | Via 8Hats Planner agent (optional) | Health-related follow-up tasks |

Evidence lookup works **out of the box** — `healthcare-mcp` is pulled by Claude Code via `npx` on first run, no manual install needed. Oura is optional.

## Install

This plugin lives in the **8hats marketplace**.

```text
/plugin marketplace add 8hats
/plugin install health-assistant@8hats
```

If you already have the `8hats` marketplace registered for the planner, just run `/plugin marketplace update 8hats` and then install.

## Quick start (2 steps)

After install, restart Claude Code so the marketplace is picked up.

### 1. Configure your paths

Copy the template and edit it with your own paths:

```bash
cd ~/.claude/plugins/cache/8hats/health-assistant/<version>/config/
cp services.yaml.example services.yaml
```

Open `services.yaml` and set:

```yaml
data_dir: "/absolute/path/to/your/health-data-dir"     # plugin output: parsed reports, profiles, snapshots
source_dir: "/absolute/path/to/your/medical-docs-dir"  # raw clinic PDFs/scans the plugin reads from
```

`services.yaml` is gitignored, so it stays on your machine.

### 2. (Optional) Connect Oura Ring

Get a personal token at <https://cloud.ouraring.com/personal-access-tokens> and add to `~/.claude/settings.json`:

```json
{
  "env": {
    "OURA_PERSONAL_TOKEN": "your-token-here"
  }
}
```

That's it. Try `/health-profile` to set demographics, then `/save-report` to import a lab PDF, or `/briefing` for a morning summary.

## Optional: NCBI API key for higher rate limit

PubMed E-utilities allows 3 req/s without a key, 10 req/s with one. Get a free key at <https://www.ncbi.nlm.nih.gov/account/settings/> → "API Key Management". Add to `~/.claude/settings.json`:

```json
{
  "env": {
    "NCBI_API_KEY": "your-key-here"
  }
}
```

Most users won't need it.

## Documentation

- **[docs/CONFIGURATION.md](docs/CONFIGURATION.md)** — services.yaml fields, data directory layout, env vars
- **[docs/CONNECTORS.md](docs/CONNECTORS.md)** — healthcare-mcp, Oura, Todoist-via-planner setup details
- **[docs/AGENTS.md](docs/AGENTS.md)** — GP agent + 9 specialists: when each fires, what data they need, evidence rules

## Disclaimers

- This plugin assists with health data interpretation and lifestyle coaching. It is **not** a substitute for medical care.
- It does not prescribe, diagnose, or predict outcomes.
- All clinical claims are sourced from PubMed/FDA/ClinicalTrials with cited references (PMID, FDA labels). Verify independently.
- Health data is sensitive. The plugin keeps it in your local `data_dir`; it is never uploaded.
- Built for personal use. Adapt the safety rules in `agents/gp.md` to your jurisdiction's standards before relying on it.

## Author

Dmitry Istomin — <https://www.linkedin.com/in/dmitriy-istomin/>

## License

Internal 8Hats Lab tooling. Use within your team only.
