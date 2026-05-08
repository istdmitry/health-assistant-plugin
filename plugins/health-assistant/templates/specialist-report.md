## {{specialty}} Specialist Analysis — {{date}}

### Data Reviewed
{{data_overview}}

### Analysis
{{#each findings}}
**{{category}}:**
{{analysis}}
{{/each}}

### Risk Stratification
{{risk_assessment}}

### Recommendations
{{recommendations}}

{{#if pubmed_refs}}
### Evidence
{{#each pubmed_refs}}
- [PMID: {{pmid}}] {{title}} — {{summary}}
{{/each}}
{{/if}}

---
*Specialist sub-analysis. See GP report for integrated assessment.*
