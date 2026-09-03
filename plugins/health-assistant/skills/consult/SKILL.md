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
- **Always remind the specialist to follow `agents/EVIDENCE_QUALITY.md`** — tier-tagged citations (`[T1]`/`[T2]`/`[T3]`, skip `[T4]`), full format `[Author Year, T<tier>, <design>, N=<n>, <Journal>, PMID <id>]`, mandatory `⚠️ Conflicting evidence` block when 2+ studies disagree.
- Ask for structured report per templates/specialist-report.md

Launch in parallel where possible.

## Synthesis

1. Collect specialist findings.
2. **Validate evidence quality** for every cited PMID:
   - Each citation has tier tag (`[T1]`/`[T2]`/`[T3]`). If `[T4-avoid]` slipped in — discard and ask specialist to re-cite.
   - Each citation has design (RCT/MA/Cohort/etc.) and N. Missing fields → reject.
   - Default presentation order: T1 first, T2 second, T3 only as supporting context.
3. Identify consensus (2+ specialists agree on same direction = high confidence).
4. **Identify conflicts — and ALWAYS surface them explicitly** in the MDT report as a dedicated block:

   ```
   ⚠️ Conflicting evidence / cross-specialist disagreement
   - <Specialist A> recommends X, citing [PMID ..., T1, RCT, N=...]
   - <Specialist B> warns against X, citing [PMID ..., T1, RCT, N=...]
   - Design comparison: <which study has lower risk of bias, larger N, better population fit>
   - Weighted assessment: <which side carries more weight, and why>
   - Bottom line: <clear recommendation OR "evidence is mixed — clinical judgement required">
   ```

   Never silently pick one side. Never present only the consensus and hide the dissent.
5. Identify gaps (missing data, missing screenings).
6. Priority: Urgent → Important → Routine.
7. Update problem list.
8. Generate MDT report (templates/mdt-report.md) — must include "Evidence Quality" section listing tier mix of all citations used.
9. Save to `data/reports/monthly/YYYY-MM-DD-mdt.md`.
10. Suggest tasks.
