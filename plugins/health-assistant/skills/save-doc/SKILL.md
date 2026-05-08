---
name: save-doc
description: >
  Use when the user wants to import non-lab medical documents —
  discharge summaries, prescriptions, referrals, imaging reports,
  vaccination records, ECG reports. Triggers on: "save doc",
  "загрузить документ", "выписка", "направление", "save-doc"
---

# Save Medical Document

Import non-lab medical documents into the structured health database.

## On Invocation

1. Read `config/services.yaml` to get `data_dir`
2. User provides file path and optionally document type
3. Process the file

## Processing

1. **Read the file** using Read tool
2. **Determine document type** (if not specified):
   - `discharge_summary`, `prescription`, `referral`, `imaging`, `checkup`, `vaccination`, `ecg`, `other`
3. **Extract:**
   - Date, Facility, Language (RU/EN)
   - Diagnoses (with ICD-10 if present)
   - Content summary (2-3 sentences)
   - Medications prescribed (if any)
   - Follow-up required (yes/no)
4. **Generate record ID:** `doc-YYYY-MM-DD-{subtype}`
5. **Save:** JSON + original to `data/medical-docs/YYYY-MM/`, update index
6. **Side effects:**
   - Prescriptions → ask to update profile medications
   - New diagnoses → ask to add to chronic_conditions
   - Follow-up required → suggest creating task

## Special Cases

- DICOM: record metadata only, don't parse slices
- Password-protected: inform user, skip
- Insurance/receipts: inform user, skip
