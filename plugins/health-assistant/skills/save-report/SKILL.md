---
name: save-report
description: >
  Use when the user wants to import lab results or medical test reports
  from PDF files or photos. Extracts structured data from medical documents.
  Triggers on: "save report", "import lab", "загрузить анализ",
  "импорт анализов", "save-report", "добавить анализ"
---

# Save Lab Report

Import lab results from PDF or image files into the structured health database.

## On Invocation

1. Read `config/services.yaml` to get `data_dir` and `source_dir`
2. User provides file path (or glob pattern for batch)
3. Process each file

## Single File Processing

1. **Read the file** using Read tool (supports PDF and images)
2. **Extract structured data:**
   - Date of test
   - Facility/clinic name
   - Language (RU/EN)
   - For each test item: name, name_translated, value, unit, reference range, is_abnormal, category
3. **Classify each item:**
   - `lipid_panel`: Total cholesterol, LDL, HDL, Triglycerides, VLDL
   - `glucose_metabolism`: Glucose, HbA1c, Insulin, C-peptide, Anti-GAD
   - `liver_function`: ALT, AST, Bilirubin, GGT, ALP, Albumin
   - `kidney_function`: Creatinine, BUN/Urea, eGFR, Uric acid
   - `complete_blood_count`: WBC, RBC, Hemoglobin, Hematocrit, Platelets, MCV, MCH
   - `thyroid`: TSH, FT3, FT4, T3, T4, Anti-TPO, Anti-TG
   - `tumor_markers`: CEA, AFP, CA19-9, CA125, PSA
   - `vitamins_minerals`: Vitamin D, B12, Folate, Iron, Ferritin, Calcium, Magnesium, Zinc
   - `inflammatory`: CRP, ESR, Fibrinogen, Procalcitonin
   - `autoimmune`: ANA, Anti-GAD, RF, Anti-CCP
   - `hormones`: Testosterone, Cortisol, DHEA-S, Estradiol
   - `cardiac_markers`: Troponin, BNP, Homocysteine
   - `infection`: HIV, Hepatitis B/C, Syphilis, HPV
4. **Generate record ID:** `lab-YYYY-MM-DD-{subtype}` (append sequence for duplicates)
5. **Save:**
   - Create `data/lab-results/YYYY-MM/` and `originals/` subdirectory
   - Copy original to originals/
   - Write JSON record
   - Update `data/index.json`
6. **Output summary:** items extracted, facility, date, abnormals highlighted, suggest `/consult`

## Batch Mode

Path with `*` → expand glob, process each, skip duplicates (same date+facility+similar items).

## Error Handling

- Password-protected: inform user, skip
- Unreadable: inform user, skip
- No structured data (receipt/insurance): suggest `/save-doc` instead
