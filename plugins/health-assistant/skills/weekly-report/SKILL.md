---
name: weekly-report
description: >
  Use when the user wants their weekly GP health report.
  Triggers on: "weekly", "weekly report", "недельный отчёт",
  "еженедельный", "weekly-report", "итоги недели здоровье"
---

# Weekly GP Report

Full SOAP report for the past 7 days.

## On Invocation

1. Load GP config
2. Fetch Oura for past 7 days
3. Check for new lab/medical data this week
4. Read problem list, tasks log
5. Read `templates/weekly-report.md`

## Logic

1. **Subjective:** Oura 7-day patterns by domain (patterns > individual days)
2. **Objective:** New lab data, data freshness audit (ALL records vs validity windows)
3. **Assessment:** Problem list changes, weekly trends, watchful waiting items near review
4. **Plan:** Actions, stale data refresh, open tasks follow-up
5. **Safety Net:** Red flags this week or "no red flags"
6. **Save** to `data/reports/weekly/YYYY-MM-DD.md`
