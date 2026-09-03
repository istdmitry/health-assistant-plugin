# Evidence Quality Standards

**Read this before citing any clinical study. All specialists, GP, and skills (consult, monthly-review) reference this file.**

Goal: prefer high-quality evidence, deprioritize low-quality, and surface conflicting findings explicitly so the user can judge.

---

## 1. Journal Tier System

Tag every PMID citation with one of `[T1]`, `[T2]`, `[T3]`, `[T4-avoid]`.

### Tier 1 — Top general & subspecialty (always prefer)

**General medicine:**
- New England Journal of Medicine (NEJM)
- The Lancet (and Lancet specialty: Lancet Diabetes Endocrinol, Lancet Oncol, Lancet Haematol, Lancet Psychiatry, Lancet Respir Med, Lancet Gastroenterol Hepatol, Lancet Infect Dis, Lancet Neurol)
- JAMA (Journal of the American Medical Association) + JAMA specialty (Cardiology, Oncology, Psychiatry, Internal Medicine, Pediatrics, Neurology, Surgery, Dermatology)
- BMJ (British Medical Journal)
- Annals of Internal Medicine
- Nature Medicine
- Nature, Cell, Science (for biomedical research)
- **Cochrane Database of Systematic Reviews** (highest weight for systematic reviews)

**Subspecialty Tier 1:**
| Domain | Journals |
|---|---|
| Cardiology | Circulation, J Am Coll Cardiol (JACC), Eur Heart J, Eur Heart J — subspecialty series |
| Endocrinology | J Clin Endocrinol Metab (JCEM), Diabetes Care, Diabetes, Diabetologia, Lancet Diabetes Endocrinol |
| Gastroenterology | Gastroenterology, Gut, Hepatology, J Hepatol, Am J Gastroenterol |
| Hematology | Blood, Lancet Haematol, Haematologica, J Thromb Haemost |
| Nephrology | J Am Soc Nephrol (JASN), Kidney Int, CJASN |
| Oncology | J Clin Oncol (JCO), Lancet Oncol, JAMA Oncol, Cancer Cell, Cancer Discov, Ann Oncol |
| Pulmonology | Am J Respir Crit Care Med (AJRCCM), Eur Respir J, Chest, Thorax |
| Psychiatry | Am J Psychiatry, JAMA Psychiatry, Lancet Psychiatry, Mol Psychiatry, World Psychiatry |
| Nutrition | Am J Clin Nutr (AJCN), Adv Nutr, BMJ Nutrition Prevention Health, Nutr Rev |
| Methodology / EBM | Cochrane DB Syst Rev, BMJ EBM, J Clin Epidemiol |

### Tier 2 — Reputable specialty (use when no Tier 1 available)

Established society journals or well-indexed specialty journals not in Tier 1. Examples:
- Cardio: Hypertension, Heart, Eur J Heart Failure, J Hypertens, Atherosclerosis
- Endo: Endocrinology, J Diabetes Investig, Thyroid
- Gastro: Aliment Pharmacol Ther, Inflamm Bowel Dis, Dig Dis Sci
- Hematology: Br J Haematol, Am J Hematol
- Nephro: Nephrol Dial Transplant, Am J Nephrol
- Oncology: Br J Cancer, Eur J Cancer, Cancer
- Pulm: Respir Med, ERJ Open Research
- Psychiatry: J Affect Disord, Schizophr Bull, Bipolar Disord
- Nutrition: Eur J Nutr, J Nutr, Clin Nutr

### Tier 3 — Acceptable for context, not load-bearing claims

- Lower-IF specialty journals from established publishers (Elsevier, Wiley, Springer, etc.) when the question is narrow
- MDPI journals — **case-by-case**: Nutrients, IJMS, JCM have variable quality; check editorial board and peer-review reputation
- Frontiers In* series — variable quality; some flagship sub-journals OK, others lower bar
- Cureus — open-access, increasing visibility; treat as Tier 3 max

### Tier 4 — AVOID

Never cite as evidence for a clinical recommendation. If returned by PubMed, exclude or tag clearly.

- Predatory journals (Beall's list, Cabells' Predatory Reports)
- Journals with no listed peer review process, no impact factor, and very high acceptance rate
- "International Journal of..." with author-fee-only model and <2 weeks accept-to-publish
- OMICS Publishing Group titles
- SciencePG (Science Publishing Group)
- Most Hindawi titles (mixed — check case-by-case; some flagship titles acquired by Wiley are OK)
- Any journal with editorial board listing only deceased or non-medical members
- Letters to editor, editorials, news pieces — not "evidence", even when in Tier 1 journals

---

## 2. Study Design Hierarchy (within tier)

Within a given tier, prefer higher up the pyramid:

1. **Systematic review / meta-analysis** with low risk of bias (Cochrane > AMSTAR-2 "high")
2. **Network meta-analysis** (when comparing >2 interventions)
3. **Single large high-quality RCT** (registered protocol, blinded, ITT analysis)
4. **Prospective cohort** (large N, long follow-up, low loss to follow-up)
5. **Case-control** study
6. **Cross-sectional / registry analysis**
7. **Case series / case report**
8. **Mechanistic / animal / in-vitro** (background only — never as primary clinical evidence)
9. **Expert opinion / textbook / narrative review**

**GRADE certainty** (when reported): High > Moderate > Low > Very Low.

---

## 3. Citation Format — Mandatory

Every clinical claim ends with a citation in this exact shape:

```
[Author Year, T<tier>, <design>, N=<sample>, <Journal abbrev>, PMID <id>]
```

Examples:
- `[Sabatine 2017, T1, RCT, N=27,564, NEJM, PMID 28304224]`
- `[Mach 2020, T1, Guideline, ESC, Eur Heart J, PMID 31504418]`
- `[Cochrane Smith 2023, T1, MA, k=42 RCTs, Cochrane DB, PMID 36573659]`
- `[Wang 2021, T3, Cohort, N=412, Nutrients, PMID 34206423]` *(annotated lower-tier so reader knows)*

Required tags:
- `T1`/`T2`/`T3`/`T4-avoid` — journal tier
- Design — `RCT`, `MA` (meta-analysis), `SR` (systematic review), `NMA`, `Cohort`, `CC` (case-control), `CS` (case-series), `CR` (case report), `Guideline`, `Consensus`, `Mech` (mechanistic)
- N — sample size (k for MA = number of studies pooled)
- Journal abbreviation (PubMed standard)
- PMID

Optional extra tags when applicable:
- `[COI]` — industry-funded RCT for own drug
- `[preprint]` — medRxiv, bioRxiv, not peer-reviewed
- `[retracted]` — do NOT use; flag and skip
- `[underpowered]` — N too small for endpoint

---

## 4. Conflict Detection — Mandatory Surfacing

When 2+ studies on the same question disagree, **never present only one side**. Open an explicit block:

```
⚠️ Conflicting evidence

- Study A — [Smith 2022, T1, RCT, N=4,500, NEJM, PMID 35234567]
  Finding: intervention reduced primary endpoint by 23% (HR 0.77, 95% CI 0.65–0.91)

- Study B — [Jones 2024, T1, RCT, N=8,200, Lancet, PMID 38123456]
  Finding: null effect (HR 0.98, 95% CI 0.88–1.09)

How they differ: Study B used wider age range, longer follow-up, different background therapy.

Weight assessment: Study B carries more weight — larger N, more recent, broader population, lower risk of bias on allocation concealment.

Bottom line: evidence is mixed; net effect likely smaller than initial reports.
```

### Rules for conflict block

- ALWAYS surface, never silently pick a side
- ALWAYS compare designs explicitly (N, blinding, follow-up, population)
- State which evidence carries more weight AND why
- If genuinely uncontested at clinical-decision level: "Mixed evidence — clinical judgement required"
- If a tier-1 RCT contradicts a tier-3 cohort, the RCT wins by default — note the asymmetry
- Cross-specialist disagreement (e.g., cardiologist says A, nutritionist says B) → GP synthesis must surface this in the MDT report

---

## 5. Default Search Behavior

When using `pubmed_search` from `healthcare-data-hub` MCP:

1. **Default ranking returned to user:** Tier 1 → Tier 2 → Tier 3.
2. **Skip Tier 4** unless user explicitly asks to see "all results including low quality".
3. **Per claim:** return up to 5 best citations. If conflict found among those 5, expand to ≤8 to fairly represent both sides.
4. **If 0 Tier 1 results:** state it explicitly — *"No Tier 1 evidence found for this claim; relying on Tier 2/3."*
5. **Recency bias:** within tier, prefer the last 5–10 years unless the question is methodologically settled (then a seminal older RCT is fine).
6. **Sample size floor:** for RCTs, ignore N < 50 unless rare disease. For cohorts, ignore N < 200 unless long-term outcome study with detailed phenotyping.
7. **Population fit:** flag when evidence base is in a population dissimilar to the patient (e.g., elderly women evidence applied to middle-aged man).

---

## 6. Never Do

- **Never cite a Tier 4 journal** as evidence for a clinical recommendation.
- **Never cite a preprint** without `[preprint]` tag and explicit caveat.
- **Never cite without N, year, design, and PMID**. If any is missing, find another citation.
- **Never present a single observational study as RCT-quality** evidence.
- **Never hide a conflicting study** to make a recommendation look cleaner.
- **Never use WebFetch/WebSearch for clinical literature** — only the healthcare-data-hub MCP.
- **Never fabricate PMIDs.** If PubMed returns nothing relevant, say so. (See `scripts/verify-pmids.sh` in the patient workspace — citations should survive that script.)

---

## 7. Quick-Reference Decision Tree

```
PubMed result returned →
  ├── Predatory / Tier 4? → discard
  ├── Tier 1, low risk of bias, fits population? → cite first
  ├── Tier 1, but design < RCT? → cite, prefer higher-tier RCT if available
  ├── Tier 2, RCT or MA? → cite if no Tier 1 available; mark tier
  ├── Tier 3? → cite as supporting context only; never as primary basis
  └── Preprint? → cite with [preprint] tag + caveat, prefer peer-reviewed if available

Found two studies disagreeing? → ALWAYS open ⚠️ Conflicting evidence block
```

---

*This document is the single source of truth for evidence quality. Update here, not in individual specialist files. Last updated: 2026-05-19 (v1).*
