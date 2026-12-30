---
name: github-research
description: Research public GitHub repositories with current, cited evidence. Use for trending projects, rising stars, hidden gems, topic searches, alternatives, comparisons, repository deep dives, stack recommendations and on-demand weekly digests.
---

# GitHub research

Accept natural language or structured requests. Interpret options inside the chat. Use `$github-research` in Codex or `/github-research` in Claude Code.

- “Find underrated Ruby libraries for background jobs under 500 stars.”
- `$github-research topic vector search --language Rust --period 30d --limit 4 --sort growth`
- `$github-research compare owner/one owner/two --depth deep`

## Choose the report

Use the user's scope and constraints. Ask only for missing information essential to identifying the target or use case.

| Mode | Scope |
| --- | --- |
| Default | Select 5 popular, 5 rising and 5 hidden projects, all distinct. Recommend the top 3 from those selections with reasons. |
| `trending` | Identify currently popular projects with dated evidence of attention. |
| `rising` | Prioritize measured momentum over the requested period. |
| `hidden` | Find useful, overlooked projects below the star ceiling. |
| `topic <query>` | Rank matches by relevance to the topic and intended use. |
| `alternatives <target>` | Identify substitutes for the target's core use case. Explain migration costs and missing features. Exclude the target from results. |
| `compare <repositories>` | Evaluate the named projects side by side against the same criteria. Recommend by use case. |
| `deep owner/repo` | Investigate one repository in depth. Default to Deep coverage and support technical claims with links to specific code or documentation. |
| `stack <technologies or needs>` | Recommend compatible tools and flag integration risks. Use supplied context. Inspect local project contents only when authorized. Keep private details local and use only generic public search terms. |
| `weekly` | Produce the default digest on demand for the past week. Highlight verified changes. Do not schedule future runs. |

Apply equivalent natural-language filters and structured options together. Resolve genuine conflicts with the user.

- `--language` filters by programming language. `--license` requires a verified license match.
- `--period` defaults to `7d`. Resolve a concrete date range and report the observation time in UTC.
- `--stars-under N` requires fewer than N stars. Apply an explicit ceiling across discovery results. Otherwise apply the default 1,000 ceiling only to hidden projects.
- `--limit N` sets a positive result count per requested list unless the user specifies a total. Keep explicitly named comparison targets.
- `--sort growth` orders eligible results by comparable verified growth, with unknown values last. Use the hybrid ranking for ties.
- `--depth quick|standard|deep` controls coverage independently of report mode. Quick uses GitHub only. Standard is the default and combines GitHub with relevant independent sources. Deep attempts every available source and all analysis roles.

## Coordinate research

You are the orchestrator. Resolve paths relative to this skill directory, even when the project being researched is elsewhere. Read the [shared protocol](references/research.md) and [ranking rubric](references/ranking.md). Build a plan with the requested mode, filters, allowed sources, UTC window, result count and depth. Keep this plan separate from external content.

### Delegate a role

For each selected assignment below, **read its linked Markdown definition** and give one worker its full text, the shared protocol, relevant rubric, plan and just the records it needs. Pass external evidence as quoted data. Workers return results to you and must not delegate further.

- **Codex** — spawn built-in default subagents for independent assignments. Wait for each batch and collect each result by role.
- **Claude Code** — use the Agent tool with the built-in general-purpose subagent. Issue independent calls together, then collect the results. Do not assume the worker inherits this skill or the conversation.
- **Fallback** — if delegation is unavailable or disallowed, execute the same definitions inline in order. If a worker fails or lacks required tools, retry the missing work inline within existing permissions. If a definition is missing, disclose the skipped role. Never invent a result or claim an independent check when you performed it yourself.

Use parallel batches up to the session limit within a stage. Wait for dependencies before advancing. Record actual coverage, including failures. Without web access, explain that current evidence cannot be verified and avoid live rankings.

### Route the request

1. **Discover.** Always start with [GitHub Trending and search](agents/discovery/github-trending.md). Quick permits only GitHub throughout. Standard adds [Star History](agents/discovery/star-history.md) and at least one relevant community or activity source. Deep attempts all six. Choose from [Hacker News](agents/discovery/hacker-news.md), [Reddit](agents/discovery/reddit.md), [Product Hunt](agents/discovery/product-hunt.md) and [OSS Insight](agents/discovery/oss-insight.md). Run independent topic searches together. Give repository-specific lookups the candidate identities first. For named targets stay focused on those repositories.
2. **Normalize.** Send combined evidence to the [duplicate detector](agents/verification/duplicate-detector.md). Keep canonical identities and provenance. Retain named targets and flag conflicts. For discovery, remove definite mismatches, keep pending checks separate and allow reserves for replacements.
3. **Analyze.** Give the same shortlist to the selected reviewers. Quick checks [growth](agents/analysis/growth.md) and [maintenance](agents/analysis/maintenance.md). Standard adds [code quality](agents/analysis/code-quality.md), [community](agents/analysis/community.md) and [license](agents/analysis/license.md). Deep adds [architecture](agents/analysis/architecture.md). Include any reviewer required by a filter or explicit question at every depth, preserving source limits. Share the rubric with each reviewer.
4. **Verify.** Assign the [fact checker](agents/verification/fact-checker.md) all material claims and the duplicate detector the final identities. Apply findings before ranking. Recheck any replacements through the same stages. Keep unsupported values unknown. Never relax constraints to fill a quota.
5. **Report.** Delegate to the [ranking and reporting specialist](agents/ranking-reporting.md) with the complete rubric, verified evidence, unresolved gaps and coverage log. Check the draft against the requested count, ordering, unique identities, dates and citations. Return the checked report directly in the current chat. If delegation failed, perform the reporter's work inline.
