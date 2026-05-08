## Weekly GP Report — {{week_start}} to {{week_end}}

### Subjective
{{oura_weekly_patterns}}

### Objective
{{#if new_lab_data}}
**New lab data this week:**
{{new_lab_data}}
{{/if}}

**Data freshness audit:**
| Record | Date | Category | Freshness |
|--------|------|----------|-----------|
{{#each data_freshness}}
| {{name}} | {{date}} | {{category}} | {{marker}} |
{{/each}}

### Assessment
**Active problems:**
{{#each active_problems}}
- {{id}} {{problem}} — {{status}} (data: {{data_date}}, {{freshness}})
{{/each}}

**Week trends:**
{{trends_text}}

### Plan
{{plan_items}}

### Safety Net
{{#if red_flags}}
**RED FLAGS:** {{red_flags}}
{{else}}
No red flags this week.
{{/if}}

---
*This is not medical advice. Consult a physician for medical decisions.*
