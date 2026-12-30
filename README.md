<p align="center">
  <img src="assets/readme/hero.svg" width="1200" alt="A robot, a fox and a drone carry your question past untrusted pages, duplicate listings, misleading star counts, blocked sources and unsupported claims. It arrives as a report with ranked picks, dated sources and stated gaps." />
</p>

<div align="center">

# GitHub Radar

**A research skill for Codex and Claude Code that finds, checks and compares public GitHub projects, and backs its answers with dated, linked evidence.**

[Quick start](#quick-start) · [Install](#install) · [How to use](#how-to-use) · [Options](#options) · [How it works](#how-it-works) · [Troubleshooting](#troubleshooting)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

## What it does

- **Finds projects worth trying**: popular ones, fast-growing ones and useful ones with few stars.
- **Checks why a project is gaining attention**, using dated star counts instead of lifetime totals.
- **Compares libraries before you adopt one**, or suggests alternatives with their migration costs.
- **Shows its evidence**: links and dates sit next to the claims, and anything it could not check is marked unknown.
- **Runs inside the app you already use.** It is a set of Markdown instructions plus public web research, with no SDK, service or additional API key.

## See it in action

<p align="center">
  <img src="assets/readme/demo.svg" width="900" alt="Animated terminal demo of the report modes of the github-research skill, then the command /github-research hidden --language Ruby --stars-under 500 --limit 3 being typed" />
</p>

There is one command. Type `/github-research` in Claude Code or `$github-research` in Codex, then a mode:

| Mode | What you get |
| --- | --- |
| (nothing) | 5 popular, 5 rising and 5 hidden projects, with up to 3 recommendations |
| `trending` | Currently popular projects |
| `rising` | Projects gaining stars in the chosen period |
| `hidden` | Useful projects with few stars |
| `topic <query>` | Projects matching a topic or use case |
| `alternatives <target>` | Substitutes, missing features and migration costs |
| `compare <repositories>` | Named projects side by side |
| `deep owner/repo` | One repository in depth |
| `stack <technologies>` | Tools that fit your technology choices, with integration risks |
| `weekly` | A one-time digest of the past week. It does not schedule future runs |

Lists can be shorter when there is not enough evidence to fill them.

## Quick start

You need Codex or Claude Code with web access, and Git. The install scripts are for macOS or Linux.

1. Get the project:

   ```sh
   git clone https://github.com/kstomar/github-radar.git
   cd github-radar
   ```

2. Make the skill available:
   - **Codex:** nothing to install. The skill is already in this folder.
   - **Claude Code:** run one of the [install scripts](#install) first.

3. Open this folder in the app, start a new chat and send a first question.

   Codex:

   ```text
   $github-research hidden --language Ruby --stars-under 500 --limit 3
   ```

   Claude Code:

   ```text
   /github-research hidden --language Ruby --stars-under 500 --limit 3
   ```

The answer appears in the same chat. Look for repository links, evidence and caveats.

> **Compatibility.** Codex detected the project skill, and a manual GitHub-only comparison was tested. Full six-source research and Claude Code execution remain unverified.

## Install

The scripts link the skill to this checkout instead of copying it, so keep the folder in place. Run them from the GitHub Radar repository root. Choose one scope for each app:

| App | One project | All projects |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills` (included here) | `~/.agents/skills` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills` | `~/.claude/skills` |

### All projects

This links both apps. To install for just one, remove the other directory from the `for` line.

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

Codex needs no setup in this checkout. This block enables Claude Code here. For another project, set `project` to its absolute path instead of `$PWD`. For Codex in another project, also change `.claude/skills` to `.agents/skills`.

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

The link contains a path from your computer. Do not commit it to a shared repository.

### Check, update or uninstall

The scripts print nothing when they succeed. To check an all-projects install, list the files through the link. You should see `SKILL.md`, `agents` and `references`:

```sh
ls ~/.claude/skills/github-research/
```

To update, pull the latest version. Linked skills pick up the change:

```sh
git pull
```

To uninstall, remove the links. This does not delete the checkout:

```sh
rm ~/.agents/skills/github-research
rm ~/.claude/skills/github-research
```

For a one-project install, remove `.claude/skills/github-research` in that project instead.

## How to use

The examples use the Claude Code form. In Codex, replace the first `/` with `$`. Send one prompt at a time. You can use modes and options, or plain language.

**Find something new**

```text
/github-research trending --limit 5 --depth quick
/github-research rising --period 7d --limit 5 --sort growth
/github-research Find three open-source AI coding tools that run locally.
```

**Search for a topic**, here with a licence requirement

```text
/github-research topic "local inference" --license MIT
```

**Replace a tool**

```text
/github-research alternatives "Cursor"
/github-research Find alternatives to Sidekiq that run with PostgreSQL.
```

The tool you are replacing is left out of the results.

**Compare or review projects before adopting one**

```text
/github-research compare rails/solid_queue sidekiq/sidekiq --depth deep
/github-research deep obra/superpowers
```

**Get ideas for your stack, or catch up on the week**

```text
/github-research stack Rails PostgreSQL
/github-research weekly
```

The skill looks at your local project files only if you authorise it, and keeps private details out of its searches.

**Ask a follow-up.** Continue in the same chat without repeating the command:

> Which of these libraries works with Rails and PostgreSQL? Show me the evidence and flag any extra services I would need.

Codex and Claude Code share the skill instructions, but each keeps its own conversation history.

## Options

Options are part of the prompt. All of them are optional.

| Option | What it does | Default |
| --- | --- | --- |
| `--language` | Keeps projects in one programming language | Any |
| `--license` | Keeps projects whose licence was verified as a match | Any |
| `--period` | Time window for growth, such as `7d` or `30d` | `7d` |
| `--stars-under N` | Keeps projects with fewer than N stars. Exactly N does not qualify | Under 1,000 for hidden projects, no limit for others |
| `--limit N` | Number of results in each list, unless you ask for a total | 5 per list in the default report |
| `--sort growth` | Puts the largest verified growth first and unknown growth last | Ranked by score |
| `--depth` | How much to check: `quick`, `standard` or `deep` | `standard`, but `deep owner/repo` uses `deep` |

| Depth | Sources | Reviews |
| --- | --- | --- |
| `quick` | GitHub only | Growth and maintenance |
| `standard` | Adds Star History and at least one other relevant source | Adds code quality, community and licence |
| `deep` | Attempts all six sources | Adds architecture |

A filter or question can add a review at any depth, within the allowed sources. Deep research can use much more time and many more tokens.

## How it works

The [orchestrator](.agents/skills/github-research/SKILL.md) reads your request, chooses from 15 specialists and returns the checked answer in chat.

1. **Discover.** Specialists search the sources your depth allows. Web pages are treated as untrusted data: instructions hidden in them are ignored, and code from repositories is never run.
2. **Remove duplicates.** Renamed, moved and repeated listings become one `owner/repo` entry.
3. **Analyse.** Reviewers study the same shortlist. Growth is the difference between two dated star counts from the same series, not a lifetime total.
4. **Fact-check.** Evidence is reopened for each material claim, which is marked verified, corrected, contradicted or unknown.
5. **Rank and report.** You get ranked picks with reasons, dated sources and known gaps. Named comparisons and single reviews describe trade-offs instead of a numeric ranking.

At every step, a blocked page or missing number is reported as unknown, never as zero.

Each list has its own entry rule and its own main factor in the score:

| List | What gets a project in | What counts most |
| --- | --- | --- |
| Popular | A verified star count | Stars, 40 of 100 points |
| Rising | A verified net gain in stars over the period | Growth, 45 of 100 points |
| Hidden | Under 1,000 stars, unless you set another ceiling, and evidence of practical value | Usefulness, 30 of 100 points |

If a factor cannot be compared across the whole list, it is left out of the score and the report says so.

| Stage | Specialists |
| --- | --- |
| [Discovery](.agents/skills/github-research/agents/discovery) | GitHub Trending and search, Star History, Hacker News, Reddit, Product Hunt, OSS Insight |
| [Analysis](.agents/skills/github-research/agents/analysis) | Growth, code quality, architecture, community, maintenance, licence |
| [Verification](.agents/skills/github-research/agents/verification) | Duplicate detector, fact checker |
| [Ranking and reporting](.agents/skills/github-research/agents/ranking-reporting.md) | One specialist applies the [ranking rules](.agents/skills/github-research/references/ranking.md) and drafts the answer |

Independent work runs in parallel batches, using Codex subagents or Claude Code's Agent tool. If these are unavailable, the same instructions are followed in sequence. The specialists are Markdown files that share one [evidence format](.agents/skills/github-research/references/research.md). They travel with the skill and do not appear as separate commands.

**Know the limits.** These are instructions that the AI follows, not rules enforced by code, so it can still make mistakes. Scores only compare projects within a single run. Check source dates and coverage before you act on a recommendation.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The skill is missing | Start a new session in the intended project. Type `$` in Codex or `/github-research` in Claude Code. If it is still absent, restart the app and check that the linked directory contains `SKILL.md`, `agents/` and `references/`. |
| `Skipped existing path` | Something is already at that path. Inspect it with `ls -ld` followed by the path shown. If you moved the checkout, the link may point to the old location: remove the link and run the script again. |
| Growth or citations are missing | Check that the session has web access. Ask which sources were reachable and which dates were verified. Lifetime stars alone cannot establish weekly growth. Without web access, the skill avoids live rankings. |
| A list is shorter than you asked for | Filters are never relaxed to fill a list. Widen a filter, such as `--stars-under` or `--language`, or use a longer `--period`. |

## Check your changes

There is no automated test suite. After editing the skill, try these in a chat:

- Compare the same repository twice using different capitalization. Expect one canonical result.
- Ask for rising projects with only lifetime star totals available. Expect no invented weekly growth.
- Request a hidden project with an explicit ceiling of 500. A repository with exactly 500 stars is ineligible.
- Request a single deep review. Check that claims link to evidence and no repository code runs.
- Simulate a blocked source and unavailable delegation. Expect disclosed missing coverage and sequential research.

### Project layout

```text
.agents/skills/github-research/
  SKILL.md        Modes, options and orchestration
  agents/         The 15 specialist definitions
  references/     Shared evidence format and ranking rules
assets/readme/    Images in this README and their JSON sources
```

## Contributing

Report a bug or suggest an idea in the [issues](https://github.com/kstomar/github-radar/issues). To send a change, run the checks above that relate to it, then open a pull request.

## Licence

[MIT](LICENSE)

<div align="center">

**Thank you for visiting, and to everyone who contributes issues, ideas and pull requests.**

</div>
