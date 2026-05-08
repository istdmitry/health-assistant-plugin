---
name: health-profile
description: >
  Use when the user wants to set up or update their health profile —
  height, weight, birth date, allergies, medications, conditions.
  Triggers on: "health profile", "мой профиль", "рост", "вес",
  "аллергии", "лекарства", "health-profile"
---

# Health Profile Setup

Manage the user's medical profile stored at `data/profile.json`.

## On Invocation

1. Read `config/services.yaml` to get `data_dir` path
2. Read `data/profile.json`
3. If profile is empty (all nulls), run full interactive setup
4. If profile exists, show current values and ask what to update

## Full Setup Flow

Ask one field at a time using AskUserQuestion:

1. **Gender** — M/F
2. **Birth date** — YYYY-MM-DD
3. **Height** — cm (validate: 50-250)
4. **Weight** — kg (validate: 2-300)
5. **Blood type** — A+/A-/B+/B-/AB+/AB-/O+/O- or unknown
6. **Allergies** — free text, multiple. Each: allergen, reaction, severity (mild/moderate/severe)
7. **Current medications** — free text, multiple
8. **Chronic conditions** — free text, multiple
9. **Smoking status** — never/former/current
10. **Alcohol** — none/occasional/moderate/heavy

## After Collection

1. Compute derived fields:
   - `age`: from birth_date to today
   - `bmi`: weight_kg / (height_cm/100)^2, round to 1 decimal
   - `bmi_category`: underweight (<18.5), normal (18.5-24.9), overweight (25-29.9), obese (>=30)
   - `body_surface_area`: sqrt(height_cm * weight_kg / 3600), round to 2 decimals
2. Set `created_at` or `updated_at` to current ISO8601 timestamp
3. Write to `data/profile.json`
4. Show summary

## Partial Update

If user provides specific field (e.g., `/health-profile weight 80`):
- Update only that field, recompute derived fields, save, confirm
