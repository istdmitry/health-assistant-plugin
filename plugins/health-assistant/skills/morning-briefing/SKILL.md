---
name: morning-briefing
description: >
  Use when the user wants their daily morning health briefing.
  Triggers on: "briefing", "morning", "утренний бриф",
  "как я сегодня", "morning-briefing", "доброе утро здоровье"
---

# Morning Briefing

Generate a 4-7 sentence daily health brief.

## On Invocation

1. Load GP config (services, specialists, profile, problem list, tasks log)
2. Fetch Oura data for yesterday (auto-fetch if not cached)
3. Load personal baselines from GP memory (30-day averages)
4. Read `templates/morning-briefing.md`

## Logic

1. **Safety Net first** — red flags from yesterday's Oura?
2. **Assess each domain vs baseline:**
   - Sleep: flag deviations >15%
   - Movement: flag deviations >20%
   - Stress/HRV: flag deviations >10%
   - Energy: flag readiness <65
3. **Synthesize 4-7 sentences:**
   - Only mention notable deviations
   - All normal → 2-3 sentences "all stable"
   - One actionable recommendation per deviation
   - Mention overdue tasks (>7 days)
4. **Save** to `data/reports/daily/YYYY-MM-DD.md`

Russian by default. Always end with disclaimer.
