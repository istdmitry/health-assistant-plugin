## Monthly Health Review — {{month}} {{year}}

### Overall Health Status
{{overall_status}}

### Oura — 30-Day Summary
| Domain | Average | Trend | vs Last Month |
|--------|---------|-------|---------------|
| Sleep score | {{sleep_avg}} | {{sleep_trend}} | {{sleep_delta}} |
| HRV (ms) | {{hrv_avg}} | {{hrv_trend}} | {{hrv_delta}} |
| Steps | {{steps_avg}} | {{steps_trend}} | {{steps_delta}} |
| Readiness | {{readiness_avg}} | {{readiness_trend}} | {{readiness_delta}} |

### Lab Data Status
| Record | Date | Category | Freshness | Next Due |
|--------|------|----------|-----------|----------|
{{#each lab_status}}
| {{name}} | {{date}} | {{category}} | {{marker}} | {{next_due}} |
{{/each}}

{{#if mdt_summary}}
### MDT Consultation Summary
{{mdt_summary}}
{{/if}}

### Problem List Changes
{{problem_changes}}

### Screening Recommendations
{{screening_recs}}

### Tasks for Next Month
{{#each next_month_tasks}}
- [ ] {{description}} (deadline: {{due_date}})
{{/each}}

---
*This is not medical advice. Consult a physician for medical decisions.*
