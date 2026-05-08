# Agents and skills

The plugin ships one orchestrating agent (the GP) and nine specialist subagents that the GP calls during MDT consultations. Eight skills expose the agent to the user as slash commands.

## GP agent (`agents/gp.md`)

**Role** — Personal General Practitioner. Front-door for every health request. Interprets labs, medical documents, Oura data; produces SOAP-style outputs; coordinates specialist consultations; manages the problem list and tasks.

**Activation** — keyword-triggered. Matches: `health`, `briefing`, `анализы`, `здоровье`, `утренний`, `отчёт`, `самочувствие`, `oura`, `sleep`, `сон`, `hrv`, `консилиум`, `consult`, `витамины`, `давление`, `пульс`, `лаборатория`, `кровь`, `checkup`, `screening`, `медицина`, `врач`, `doctor`, `labs`, `blood test`.

**Memory** — `memory: user` — reads/writes per-user memory between sessions. Caches 30-day Oura baselines, last briefing date, last MDT findings, known data gaps.

**Tools** — `Bash`, `Read`, `Write`, `Glob`, `Grep`, `WebFetch` (Oura only), `Task` (to launch specialists), `healthcare-data-hub` (MCP).

**Safety rules — non-negotiable:**

1. Output always ends with: *"This is not medical advice. Consult a physician for medical decisions."*
2. Never prescribes specific drugs, doses, or treatment protocols.
3. Never diagnoses — uses *"suggests / may indicate / recommend investigation"*.
4. Never predicts outcomes (mortality, prognosis, progression).
5. Cites every clinical claim with PMID or FDA reference, retrieved via `healthcare-data-hub` MCP. `WebSearch` and `WebFetch` are forbidden for medical evidence (Oura API is the one exception).

**Clinical methodology** — SOAP framework (Subjective / Objective / Assessment / Plan), problem-list management, RCGP-style safety net (red-flag checks at the top of every output), watchful-waiting workflow, data-validity windows from `specialists.yaml`.

**Lifestyle coaching from Oura** — four domains (Sleep, Movement, Stress/HRV, Energy/Recovery), always compared against the user's own baseline, not population norms.

## Specialists (`agents/specialists/*.md`)

Nine subagents the GP launches via the `Task` tool during `/consult` or monthly reviews. Each has its own biomarker thresholds, risk stratification, and PubMed-search triggers.

| Specialist | Owns | Routed labs |
|------------|------|-------------|
| **Cardiologist** | CV risk, lipid panel, cardiac markers, HRV, resting HR | lipid_panel, cardiac_markers |
| **Endocrinologist** | Glucose, HbA1c, thyroid, hormones, autoimmune diabetes | glucose_metabolism, thyroid, hormones, autoimmune |
| **Gastroenterologist** | Liver function, GI symptoms | liver_function |
| **Hematologist** | CBC, coagulation, anemia patterns | complete_blood_count, autoimmune (subset) |
| **Nephrologist** | Kidney function (creatinine, eGFR, urinalysis) | kidney_function |
| **Nutritionist** | Vitamins, minerals, dietary inputs from Oura activity | vitamins_minerals |
| **Oncologist** | Tumour markers, screening recommendations by age/sex | tumor_markers |
| **Psychiatrist** | Mental-health screens, sleep architecture, stress patterns | mental_health |
| **Pulmonologist** | Respiratory function, oxygen saturation | respiratory |

**Routing logic** — `config/specialists.yaml` → `category_routing` decides which specialists fire for a given lab category. The GP reads this map and dispatches the relevant ones in parallel via `Task`.

**Common contract** — every specialist receives the patient profile, relevant lab records, problem list, and recent Oura summary; returns a structured report (template at `templates/specialist-report.md`) with assessment, risk stratification, evidence citations, and recommendations.

**Evidence rules** — same as GP: only `healthcare-data-hub` MCP for clinical claims, no `WebFetch`/`WebSearch` for medicine.

## Skills (slash commands)

Each skill is a self-contained workflow under `skills/<name>/SKILL.md`.

| Slash | Triggers (subset) | What happens |
|-------|-------------------|--------------|
| `/health-profile` | `health profile`, `мой профиль`, `рост`, `вес`, `аллергии` | Set up or update demographics, allergies, medications, conditions → `data/profile.json` |
| `/save-report` | `save report`, `import lab`, `загрузить анализ`, `добавить анализ` | Parse a PDF/image lab result from `source_dir` → structured JSON in `data/lab-results/`; problem list updated |
| `/save-doc` | `save doc`, `выписка`, `направление`, `vaccination` | Parse a non-lab medical document → `data/medical-docs/` |
| `/health-query` | `мои анализы`, `показать результаты`, `stale`, `abnormal`, `что просрочено` | Search and browse imported data; freshness audit |
| `/briefing` | `briefing`, `morning`, `утренний бриф`, `как я сегодня` | 4-7 sentence daily briefing with Oura + active problems + overdue tasks |
| `/weekly` | `weekly`, `weekly report`, `недельный отчёт` | Full SOAP for 7 days, Oura patterns, validity audit, safety net |
| `/monthly` | `monthly`, `monthly review`, `ежемесячный обзор`, `итоги месяца` | 30-day trends, MDT auto-trigger if data is stale or abnormal, screening recommendations |
| `/consult` | `consult`, `consultation`, `консилиум`, `MDT`, `мнение специалистов` | Launches relevant specialists in parallel, synthesizes urgent / important / routine findings |

## Templates (`templates/*.md`)

Output scaffolds with `{{handlebars-style}}` placeholders that the agent fills:

- `morning-briefing.md` — daily briefing skeleton
- `weekly-report.md` — full SOAP weekly
- `monthly-review.md` — 30-day strategic
- `mdt-report.md` — synthesized MDT consultation output
- `specialist-report.md` — per-specialist contract; what each specialist must return

Edit templates to adjust output style without touching agent logic.

## Adding a specialist

1. Add the role to `active_specialists` in `config/specialists.yaml`.
2. Add a routing entry under `category_routing` if the new role owns a lab category.
3. Create `agents/specialists/<name>.md` modelled after an existing specialist (e.g. `cardiologist.md`).
4. Reference the same evidence rules (healthcare-data-hub MCP only for clinical claims).
5. Restart Claude Code so the agent registers.

## Customizing the GP

Most behavior is in `agents/gp.md`. Common tweaks:

- **Safety thresholds** — edit the "Safety Net" table to match your jurisdiction's standards
- **Output language** — defaults to Russian; change the "Output Language" section
- **Briefing length** — edit "Daily Briefing" / "Weekly Report" / "Monthly Review" sections
- **Memory contents** — what the GP caches between sessions is described under "Persistent Memory"
