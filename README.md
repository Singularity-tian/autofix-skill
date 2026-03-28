# AutoFix Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that sets up an automated production error monitoring and auto-fix pipeline using GitHub Actions and [Claude Code Action](https://github.com/anthropics/claude-code-action).

## What It Does

When invoked, this skill analyzes your project and generates a complete CI pipeline that:

1. **Fetches production logs** daily from Railway, Vercel, or both
2. **Extracts and deduplicates errors** — filters noise, classifies severity, caps at 5 unique errors
3. **Invokes Claude Code** to read your codebase, diagnose root causes, and write fixes
4. **Opens a PR** for human review (never auto-merges)

```
cron (daily)
  -> fetch logs (Railway CLI / Vercel REST API)
  -> extract & deduplicate errors
  -> build structured prompt
  -> Claude Code fixes bugs + runs typecheck
  -> PR created for review
```

## Generated Files

The skill creates 4 files in your repo:

| File | Purpose |
|------|---------|
| `.github/workflows/autofix.yml` | GitHub Actions workflow (cron + manual trigger) |
| `scripts/autofix/fetch-logs.sh` | Platform-specific log fetcher |
| `scripts/autofix/extract-errors.mjs` | Error parser, deduplicator, noise filter |
| `scripts/autofix/build-prompt.mjs` | Prompt builder with project context |

## Supported Platforms

- **Railway** — fetches logs via Railway CLI
- **Vercel** — fetches logs via REST API
- **Both** — combined log fetching and merged error extraction

## Claude API Support

- Standard Anthropic API (`ANTHROPIC_API_KEY`)
- Azure Foundry (`ANTHROPIC_FOUNDRY_API_KEY` + `ANTHROPIC_FOUNDRY_BASE_URL`)

## Usage

Invoke the skill in Claude Code by asking it to set up autofix, e.g.:

> Set up autofix for my project. It's deployed on Railway and I use pnpm.

The skill will:
1. Detect your package manager, deployment platform, framework, and Claude API type
2. Generate the pipeline files tailored to your project
3. Walk you through adding the required GitHub secrets
4. Guide you through a manual test run

## Project Structure

```
SKILL.md                         # Skill definition
evals/evals.json                 # Evaluation test cases
references/railway.md            # Railway platform reference
references/vercel.md             # Vercel platform reference
```

## Evals

Three evaluation scenarios cover the supported configurations:

| # | Scenario | Key checks |
|---|----------|------------|
| 1 | Railway + Azure Foundry + pnpm (no tests) | Foundry env vars, pnpm, Railway secrets |
| 2 | Vercel + standard API + Next.js | Vercel REST API, Next.js noise filters, Anthropic key |
| 3 | Railway + Vercel + yarn + jest | Combined log fetch, yarn, jest in allowed tools |
