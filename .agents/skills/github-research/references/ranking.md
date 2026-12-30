# Ranking and reporting

Resolve redirects and deduplicate by canonical `owner/repo`. For discovery, apply the user's topic, language, star range, license, activity and other filters before scoring. Verify hard constraints and set aside uncertain matches. Record the UTC observation date, search scope, growth window and limits on coverage. Treat results as a sample.

## Build comparable evidence

- Use current GitHub stars and **net change in star count over 7 days** by default. Prefer the difference between dated totals. Label gross additions separately and compare only like measurements with matching windows and cutoffs. A trending position alone gives no star delta. Keep measured losses and zeros. Mark missing data unknown.
- Normalize within each eligible group before selection. For a single repository, skip percentiles and give a qualitative assessment. Convert stars and growth separately to 0–100 using `100 × (number below + (number tied including self − 1) / 2) / (count − 1)`. Ties share the midpoint. Omit metrics with fewer than two observations and flag small samples.
- The ranking and reporting specialist assesses usefulness from the collected evidence. Assess each dimension below against the same use case. Award 25 points per verified criterion met, up to 100. Give zero for a checked failure. If a criterion cannot be checked, mark the dimension unknown. Cite the evidence behind judgments.

| Dimension | Four criteria |
| --- | --- |
| Quality | Clear setup guide, working example verified by evidence, relevant tests, passing recent CI |
| Maintenance | Recent substantive change, current dependency support, recent release or documented stable status, timely fixes |
| Community | Multiple active contributors, external contributions accepted, user questions answered, recent independent usage reports |
| Usefulness | Direct task fit, compatible stack, feasible setup, demonstrated benefit for the user's workflow |

Use the requested activity horizon or disclose a consistent default of 90 days for recent activity. Inspect substantive changes and responses. Ignore bot churn and unsupported promotional claims.

## Rank

| Category | Stars | Growth | Quality | Maintenance | Community | Usefulness |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Popular | 40 | 15 | 10 | 10 | 15 | 10 |
| Rising | 5 | 45 | 10 | 15 | 15 | 10 |
| Hidden | 0 | 15 | 25 | 20 | 10 | 30 |

Popular requires verified stars. Rising requires a verified positive net change over the requested window. Gross additions alone cannot qualify a repository. Hidden requires fewer than 1,000 stars unless the user overrides that ceiling, plus evidence of practical value. Apply explicit filters even when they leave a category empty.

- `trending` uses Popular weights after verifying dated attention.
- `topic`, `alternatives` and `stack` prioritize relevance. Group direct matches ahead of partial matches and use Hidden weights within each relevance group for their emphasis on usefulness. The Hidden star ceiling does not apply to these modes. Explain the fit and any compromises.
- `deep` and `compare` retain all named targets, even when constraints fail or evidence is missing. Flag those gaps and compare dimensions directly without forcing a composite score.

After eligibility checks, omit a dimension for the entire group if any eligible member lacks comparable evidence for it. Disclose omissions and use `sum(retained weight × points) / sum(retained weights)` for every member. Keep all eligibility requirements. If no positive weight remains, give a qualitative assessment and disclose the gap.

Sort descending by score within each group. Explicit `--sort growth` takes priority across relevance groups within a list. Order by comparable measured growth descending, unknown last, then default ordering. Break ties by usefulness if retained, then canonical name. Compare scores only within the same group and run. Round only for display to whole points.

**Quick worked check.** Suppose two Popular candidates have verified GitHub star counts of 800 and 200. Their star percentiles are 100 and 0. GitHub alone leaves growth and community unknown for one candidate, so omit both dimensions for both candidates. With quality, maintenance and usefulness points of 75, 50 and 100 for each, the first scores `(4000 + 750 + 500 + 1000) / 70` or 89, and the second scores `2250 / 70` or 32. Unknown growth still disqualifies a project from Rising.

## Present results

Default to five distinct projects per category. Allocate Hidden, then Rising, then Popular to preserve scarce matches. Skip previously selected repositories and backfill in rank order. Report shortfalls without relaxing filters. Honor explicit category and count requests.

Show each linked canonical name, stars, labeled growth and window, score when applicable, concrete use case and main caveat. Link dated sources near each factual claim, including growth history and evidence for assessments. Distinguish inference from observation.

Recommend up to three distinct picks overall. For each, explain who should use it, what evidence favors it and what to verify first. Use context such as integration costs and maintenance risks to explain recommendations that differ from score order. Keep calculated rankings visible when available. For named comparisons and single deep reviews, report evidence and trade-offs without numeric rankings.
