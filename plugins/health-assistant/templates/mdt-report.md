## Multi-Disciplinary Consultation Report — {{date}}

### Patient Summary
{{patient_summary}}

### Specialist Analyses
{{#each specialists}}
#### {{name}}
{{analysis}}
{{#if pubmed_refs}}
**Evidence:** {{pubmed_refs}}
{{/if}}
{{/each}}

### Integrated Assessment
**Priority:**
1. **Urgent:** {{urgent_items}}
2. **Important:** {{important_items}}
3. **Routine:** {{routine_items}}

### Consensus
{{consensus}}

### Divergent Opinions
{{conflicts}}

### Recommendations
{{recommendations}}

---
*This is not medical advice. Consult a physician for medical decisions.*
