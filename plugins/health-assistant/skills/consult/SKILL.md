---
name: consult
description: >
  Use when the user wants to run an MDT multi-disciplinary consultation.
  Launches specialist agents in parallel to analyze all health data.
  Triggers on: "consult", "consultation", "консилиум", "MDT",
  "мнение специалистов"
---

# MDT Consultation

Launch a multi-disciplinary team consultation across all health data.

## On Invocation

1. Load GP config (services, specialists, profile, problem list)
2. Read `data/index.json` for available data
3. Determine relevant specialists

## Specialist Selection

Read `config/specialists.yaml` → `category_routing`.
For each lab result: read full record, collect categories, map to specialists.

Always include:
- Nutritionist (if BMI data available)
- Psychiatrist (if Oura sleep/HRV data available)
- Oncologist (if profile.age >= 40, for screening review)

## Launching Specialists

For each relevant specialist, launch via Task tool (subagent_type: general-purpose):
- Provide: specialist agent instructions (from agents/specialists/{name}.md), profile, relevant lab records, problem list, Oura summary, PubMed adapter
- Ask for structured report per templates/specialist-report.md

Launch in parallel where possible.

## Synthesis

1. Collect specialist findings
2. Identify consensus (2+ specialists agree = high confidence)
3. Identify conflicts (flag for user)
4. Identify gaps
5. Priority: Urgent → Important → Routine
6. Update problem list
7. Generate MDT report (templates/mdt-report.md)
8. Save to `data/reports/monthly/YYYY-MM-DD-mdt.md`
9. Suggest tasks
