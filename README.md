# AI coding-agent files in open source, 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25331302.svg)](https://doi.org/10.5281/zenodo.25331302)

Which of the 1,000 most-starred open-source projects ship instructions for AI coding agents (`AGENTS.md`, `CLAUDE.md`,
Copilot instructions, Cursor rules and others), and **when each project added them**, taken from the git history of
every repository. Every date links to the commit that introduced the file.

Snapshot: **16 December 2026**. Made by [qmetrics.net](https://qmetrics.net), a directory of open-source software and
the paid products it replaces. Licence: [CC BY 4.0](LICENSE).

![Repositories with each kind of agent file, by month](charts/agent_files_adoption.png)

## Findings

- **More than half now have one.** 543 of the 1,000 projects (54%) carry at least one AI-agent instruction file at the
  repository root. Eighteen months ago (end of June 2025) it was 49.
- **2026 was the year it became normal.** 349 projects added their first agent file in 2026, more than in all
  earlier years together (194). The busiest month was March 2026 (53 projects).
- **`AGENTS.md` won.** The shared, tool-neutral file is in 448 projects (45%). Claude Code files (`CLAUDE.md` or a
  `.claude/` folder) are in 314, GitHub Copilot instructions in 113, Gemini CLI in 43, OpenAI Codex config in 42 and
  Cursor rules in 38. 260 projects have both `AGENTS.md` and Claude Code files; in 50 of them `CLAUDE.md` is just a
  symlink.
- **The big names are in.** The Linux kernel added an `AGENTS.md` in October 2026, Kubernetes in May, Rust in August,
  Node.js in August, TypeScript in March, Next.js in January; React has a `CLAUDE.md` (January 2026), Django and Deno
  have Copilot instructions.
- **The first wave came with the tools.** The first `AGENTS.md` files appeared in May 2025, the month OpenAI's Codex
  launched with that convention; Claude Code files ramped from June 2025, and Copilot instructions go back to VS Code in
  November 2024.
- **Services lead, libraries lag.** 64% of self-hostable services and 59% of frameworks have an agent file, against 52%
  of apps and 45% of libraries.
- **Bonus, funding:** 384 projects (38%) have a `FUNDING.yml`; GitHub Sponsors is listed in 284, Open Collective in 126,
  Patreon in 40 and Ko-fi in 36.

## Files

| File | What is in it |
|---|---|
| [`data/repos.csv`](data/repos.csv) | One row per repository: rank, stars, kind, whether it has a root-level agent file, the date each kind of file was first committed, files found only in subfolders, `FUNDING.yml` platforms. |
| [`data/repos.json`](data/repos.json) | The same, plus the evidence: the dated path, number of matching files, an example file link and the link to the first commit. |
| [`data/summary.csv`](data/summary.csv) | How many repositories have each kind of file. |
| [`data/adoption_by_month.csv`](data/adoption_by_month.csv) | Per month: repositories adding their first agent file, the running total, and additions per tool. |
| [`data/funding_summary.csv`](data/funding_summary.csv) | Platforms named in `FUNDING.yml`. |

## What counts as an agent file

| Tool | Paths matched |
|---|---|
| AGENTS.md (shared standard) | `AGENTS.md` |
| Claude Code | `CLAUDE.md`, `.claude/` |
| GitHub Copilot | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, `.github/prompts/*.prompt.md`, `.github/agents/`, `.github/chatmodes/` |
| Cursor | `.cursorrules`, `.cursor/rules/`, `.cursor/commands/` |
| Gemini CLI | `GEMINI.md`, `.gemini/` |
| OpenAI Codex | `.codex/` |
| Windsurf, Cline, JetBrains Junie, Kiro | `.windsurfrules`/`.windsurf/`, `.clinerules`, `.junie/`, `.kiro/` |
| MCP config (not counted as an agent file) | `.mcp.json`, `.vscode/mcp.json`, `.cursor/mcp.json` |

**Root level** means the file is at the repository root or in one of these root folders (`.github/`, `.claude/`, ...).
All headline numbers use root-level files only. Files found only deeper (a monorepo package, for example OpenAI Codex
keeps its `AGENTS.md` files under `codex-rs/`) are listed in a separate column. Folders that hold product content rather
than instructions for the repository (`plugins/`, `skills/`, `templates/`, `examples/`, `docs/`, `tests/`) are not counted
there; `node_modules/`, `vendor/` and `third_party/` are skipped entirely.

## How it was made

1. **Repositories**: the 1,000 most-starred GitHub repositories that qmetrics.net lists as an app, a self-hostable
   service, a library or a framework (lists, tutorials and other collections are left out). Stars come from
   qmetrics.net's daily GitHub refresh; the smallest has about 24,500.
2. **Files**: the full file list of each default branch (GitHub git trees API). For the 16 repositories whose tree is too
   large for one response, the root and the agent folders were listed directly.
3. **Dates**: for each kind of file, the oldest commit on the default branch that touched its path (the file, or the
   folder for `.claude/`, `.cursor/rules/` and similar), from the GitHub commits API.

### Limits

- A date is when the file first appeared at its current path. Renames and moves are not followed, so a file that was
  moved can look newer than it is, and a file that was added and later deleted is not counted.
- A file in the repository says the maintainers (or a contributor) committed it; it does not say how much the project
  is developed with AI. Some projects are themselves agent tools, and their agent files are part of the product.
- Only the default branch is read.

## Reuse

CC BY 4.0: use, share and adapt it, including commercially, with a credit and a link to
[qmetrics.net](https://qmetrics.net) or this repository. Corrections are welcome as issues or pull requests.
