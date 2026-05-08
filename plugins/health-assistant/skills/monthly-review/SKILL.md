---
name: monthly-review
description: >
  Use when the user wants their monthly strategic health review.
  Triggers on: "monthly", "monthly review", "ежемесячный обзор",
  "месячный отчёт", "monthly-review", "итоги месяца"
---

# Monthly Strategic Review

Comprehensive monthly health review. May trigger MDT consultation.

## On Invocation

1. Load GP config
2. Fetch Oura for past 30 days
3. Audit ALL data in index for validity
4. Read problem list, tasks log
5. Read `templates/monthly-review.md`

## Logic

1. **Overall status** — 1-2 paragraphs high-level assessment
2. **Oura 30-day summary** — table: averages, trends, vs last month
3. **Lab data status** — ALL categories: last test, freshness, next due
4. **Auto-trigger MDT** if: abnormal data, stale important data, action_needed problems
5. **Problem list review:** progression, resolution, new items
6. **Screening recommendations** by age/sex/risk (USPSTF guidelines)
7. **Tasks for next month:** retests, follow-ups, screenings
8. **Save** to `data/reports/monthly/YYYY-MM-DD.md`
