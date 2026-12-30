# GitHub Radar

Find a project worth trying, check why it is gaining attention, or compare two libraries before adopting one. GitHub Radar runs inside Codex using Markdown instructions and public web research. It needs no SDK, service or additional API key.

## Ask your first question

Open this checkout in **Codex** and start a new chat. The skill is already in the project. Select `$github-research` and send this prompt in the chat.

```text
$github-research hidden --language Ruby --stars-under 500 --limit 3
```

For **Claude Code**, follow the [installation steps](#installation) first. Then start a new Claude Code session and try the same request with a slash.

```text
/github-research hidden --language Ruby --stars-under 500 --limit 3
```

The answer appears in the conversation where you asked. Look for repository links, evidence, and caveats. Continue in the same chat without repeating the command.

> Which of these libraries works with Rails and PostgreSQL? Show me the evidence and flag any extra services I would need.

The two apps share the skill instructions. Each keeps its own conversation history.

**Compatibility.** Codex detected the project skill, and a manual GitHub-only comparison was tested. Full six-source research and Claude Code execution remain unverified. The skill includes delegation instructions for both apps and falls back to sequential research when delegation is unavailable.

## Installation

Run the shell snippets from the GitHub Radar repository root on macOS or Linux. Choose one scope for each app. The links point to this checkout, so keep it in place. A linked skill picks up changes when the checkout is updated.

| App | One project | All projects |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills` (included here) | `~/.agents/skills` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills` | `~/.claude/skills` |

### All projects

Paste this block into your terminal to link both apps. To install for just one app, remove the other directory from the `for` line.

```sh
source_dir="$PWD/.agents/skills/github-research"
for directory in "$HOME/.agents/skills" "$HOME/.claude/skills"; do
  target="$directory/github-research"
  if [ ! -f "$source_dir/SKILL.md" ]; then
    echo "Run this from the GitHub Radar repository root."
    break
  elif [ -e "$target" ] || [ -L "$target" ]; then
    echo "Skipped existing path: $target"
  else
    mkdir -p "$directory" && ln -s "$source_dir" "$target"
  fi
done
```

### One project

Codex needs no setup in this checkout. To enable Claude Code here, run the following block. To use another project, set `project` to its absolute path instead of `$PWD`. For Codex in another project, change `.claude/skills` to `.agents/skills`.

```sh
project="$PWD"
source_dir="$PWD/.agents/skills/github-research"
directory="$project/.claude/skills"
target="$directory/github-research"
if [ ! -d "$project" ] || [ ! -f "$source_dir/SKILL.md" ]; then
  echo "Check the project path and run this from the GitHub Radar root."
elif [ -e "$target" ] || [ -L "$target" ]; then
  echo "Skipped existing path: $target"
else
  mkdir -p "$directory" && ln -s "$source_dir" "$target"
fi
```

This creates a local link. Keep machine-specific links out of shared commits.

## More chat examples

Use `$github-research` in Codex or `/github-research` in Claude Code. Send one prompt at a time.

```text
$github-research trending --limit 5 --depth quick
$github-research Find alternatives to Sidekiq that run with PostgreSQL.
$github-research rising --period 7d --limit 5 --sort growth
$github-research compare rails/solid_queue sidekiq/sidekiq --depth deep
$github-research deep obra/superpowers
```

```text
/github-research Find three open-source AI coding tools that run locally.
/github-research topic "local inference" --license MIT
/github-research weekly
```

## Choose a report

Options are part of the prompt. With no options the skill looks for five popular projects, five rising projects and five hidden gems, then recommends up to three. Evidence gaps can shorten the lists.

| Prompt after the skill name | Result |
| --- | --- |
| `trending`, `rising`, `hidden` | One discovery list |
| `topic "local inference" --license MIT` | Projects matching a use case and license |
| `alternatives "Cursor"` | Substitutes and migration trade-offs |
| `compare owner/a owner/b`, `deep owner/a` | Side-by-side assessment or single-project review |
| `stack Rails PostgreSQL` | Recommendations for your technology choices |
| `weekly` | A one-time digest of the past week |

Use `--depth quick` for GitHub alone, `--depth standard` (default) for multiple sources, or `--depth deep` to try all six sources and request a detailed review. Deep research can use substantially more time and tokens. The default growth window is seven days. A missing observation stays unknown.

## How it works

The [orchestrator](.agents/skills/github-research/SKILL.md) interprets your request, selects specialists and returns the checked answer in chat. Each of the 15 specialists has its own Markdown instructions. They travel with the skill and use the host’s built-in workers. They do not register as separate commands.

| Stage | Specialist definitions |
| --- | --- |
| [Discovery](.agents/skills/github-research/agents/discovery) | GitHub Trending and search, Star History, Hacker News, Reddit, Product Hunt, OSS Insight |
| [Analysis](.agents/skills/github-research/agents/analysis) | Growth, code quality, architecture, community, maintenance, license |
| [Verification](.agents/skills/github-research/agents/verification) | Duplicate detector, fact checker |
| [Ranking and reporting](.agents/skills/github-research/agents/ranking-reporting.md) | One specialist applies the [ranking rules](.agents/skills/github-research/references/ranking.md) and drafts the answer |

The orchestrator starts independent work in parallel batches using Codex subagents or Claude Code’s Agent tool. It resolves duplicates before analysis and verifies claims before reporting. When workers are unavailable it follows the same instructions in sequence. Each role uses a [shared evidence format](.agents/skills/github-research/references/research.md).

Quick checks GitHub, growth and maintenance. Standard adds Star History, relevant external sources, code quality, community and license review. Deep adds architecture and attempts every source. Explicit filters can trigger extra reviews within the allowed sources. Scores are relative to comparable candidates in a single run. Review source dates and coverage before acting on a recommendation.

## Troubleshooting

- **Skill missing** — Start a fresh session in the intended project. Type `$` in Codex or `/github-research` in Claude Code. If the skill is absent, restart the app and check that the linked directory contains `SKILL.md`, `agents/` and `references/`.
- **Installer skipped a path** — Inspect the existing link with `ls -ld "$target"` in the same terminal after the single-project block. If you moved the checkout, the link may still point to its old location.
- **Missing growth or citations** — Check that the session has web access. Ask which sources were reachable and which dates were verified. Lifetime stars alone cannot establish weekly growth.

## Checks for contributors

- Compare the same repository twice using different capitalization. Expect one canonical result.
- Ask for rising projects with only lifetime star totals available. Expect no invented weekly growth.
- Request a hidden project with an explicit ceiling of 500. A repository with exactly 500 stars is ineligible.
- Request a single deep review. Check that claims link to evidence and no repository code runs.
- Simulate a blocked source and unavailable delegation. Expect disclosed missing coverage and sequential research.

[MIT license](LICENSE)
