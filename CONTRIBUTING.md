# Contributing to Website Visual Scorer

Thanks for your interest in contributing. This project is maintained by a small team and designed to stay lean — contributions that make the rubric more accurate or extend it to new industries are especially welcome.

---

## What We're Looking For

### High-Value Contributions

**Rubric improvements**
- Revised scoring criteria based on A/B test data or conversion rate research
- New detection patterns for the Red Flags list
- Calibration examples for edge cases (scores that feel wrong)

**Industry extensions**
- New `references/industries/` modules for verticals not yet covered:
  - E-commerce / DTC
  - Healthcare / Medical devices
  - Logistics / Freight
  - Education / EdTech
  - Arabic-language / RTL site evaluation

**Language support**
- Trigger phrase additions for non-English languages (Japanese, Spanish, Arabic, etc.)
- Localized Red Flag patterns (e.g., detecting Japanese placeholder text on English-targeted pages)

**Example evaluations**
- Real-world anonymized evaluations submitted to `examples/`
- Before/after comparisons showing score improvement after fixes

---

## What We're Not Looking For

- Changes that make the rubric more lenient without evidence
- Client data, real site URLs, or proprietary business information
- Benchmark data with identifiable companies (anonymize first)
- Rewrites of the core scoring formula without discussion via Issue first

---

## How to Contribute

### Small fixes (typos, broken links, minor rubric clarifications)
Open a PR directly. No issue needed.

### Rubric changes or new features
1. Open an Issue describing what you want to change and why
2. Wait for discussion / acknowledgment before writing code
3. Submit a PR referencing the Issue

### New industry module
1. Copy `references/scoring-rubric.md` as a starting point
2. Create `references/industries/your-industry.md`
3. Adjust the scoring criteria and band descriptions for your industry
4. Add 2–3 calibration examples showing what a 3/10, 6/10, and 9/10 looks like for each item
5. Update `SKILL.md` to reference the new module in the Industry Context table
6. Submit a PR with a brief explanation of your industry context

### Example evaluations
1. Evaluate a real site (with or without the owner's knowledge — public sites are fair game)
2. Anonymize if needed: replace the URL with `[manufacturing-site-cn]` or similar
3. Add to `examples/` as `your-industry-score.md` following the existing format
4. Submit a PR

---

## Evaluation Example Format

When submitting an example evaluation to `examples/`, use this structure:

```markdown
# [Industry] — Score: XX/100

**URL:** [site URL or anonymized descriptor]  
**Date evaluated:** YYYY-MM-DD  
**Evaluator notes:** [1–2 sentences on context]

## Score Summary

| Dimension | Score |
|-----------|-------|
| Visual Hierarchy | XX/25 |
| Brand Consistency | XX/20 |
| Conversion Guidance | XX/25 |
| Readability | XX/20 |
| Performance Perception | XX/10 |
| **Total** | **XX/100** |

## Key Findings

### 🚨 Block
- [Finding with specific evidence]

### ⚠️ Improve  
- [Finding with specific evidence]

### ✓ Keep
- [What's working well]

## Sub-item Scores

[Optional: full 20-item breakdown]
```

---

## Code of Conduct

- Be specific. Vague critiques ("this feels wrong") without evidence won't move forward.
- Cite sources when proposing rubric changes based on research.
- Don't submit other companies' confidential information.
- Anonymize real client data before submitting anything.

---

## Questions?

Open an Issue with the `question` label. We try to respond within a week.
