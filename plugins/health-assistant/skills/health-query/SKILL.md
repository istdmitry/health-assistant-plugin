---
name: health-query
description: >
  Use when the user wants to search or browse their health data —
  lab results, medical documents, abnormal values, stale data.
  Triggers on: "health query", "мои анализы", "показать результаты",
  "health-query", "stale", "abnormal", "что просрочено"
---

# Health Data Query

Search and browse the health data index.

## On Invocation

1. Read `config/services.yaml` to get `data_dir`
2. Read `config/specialists.yaml` for `data_validity` windows
3. Read `data/index.json`
4. Parse user query

## Query Modes

- `/health-query all` — all records, newest first
- `/health-query labs` — lab_result type only
- `/health-query docs` — medical_doc type only
- `/health-query abnormal` — lab results with has_abnormal: true, list abnormal items
- `/health-query stale` — records beyond validity window, suggest retesting
- `/health-query recent N` — N most recent records
- `/health-query <keyword>` — search summaries, subtypes, facilities, item names

## Output

Table: Date | Type | Facility | Summary | Freshness

Freshness: Fresh / Aging / Stale / N/A (computed from record date vs validity window).
