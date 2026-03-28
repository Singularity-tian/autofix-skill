---
name: autofix
description: >
  Set up an automated production error monitoring and auto-fix pipeline using
  GitHub Actions and Claude Code Action. Analyzes the project's deployment
  platform (Railway, Vercel, or both), generates a complete GitHub Actions
  workflow that fetches production logs daily, extracts and deduplicates errors,
  and uses Claude Code to automatically fix bugs and create PRs.

  Use this skill whenever the user mentions: setting up autofix, production error
  monitoring, automated bug fixing, log monitoring pipeline, CI/CD for error
  fixing, "watch my logs and fix errors", Railway or Vercel error monitoring,
  or any request to automatically detect and fix production bugs. Also trigger
  when the user asks about monitoring deployed services for errors, even if
  they don't explicitly say "autofix".
---

# AutoFix Pipeline Skill

Create an automated pipeline that monitors production logs, extracts errors,
and uses Claude Code to fix them — generating PRs for human review.

## How It Works

```
cron (daily or custom schedule)
  → fetch production logs (Railway CLI / Vercel CLI)
  → extract & deduplicate errors (filter noise, classify severity)
  → build structured prompt for Claude Code
  → Claude Code reads code, fixes bugs, runs typecheck
  → PR created for human review
```

## Step 1: Analyze the Project

Before generating anything, understand the project:

1. **Read project config files** to detect:
   - Package manager: check for `pnpm-lock.yaml` (pnpm), `yarn.lock` (yarn), `package-lock.json` (npm), `bun.lockb` (bun)
   - Test command: look in `package.json` scripts for `test`, `typecheck`, `lint`
   - Build command: `build` script in `package.json`
   - Framework: Next.js (`next.config.*`), Express, Fastify, etc.

2. **Detect deployment platform(s)**:
   - Railway: `Procfile`, `railway.json`, `railway.toml`, or user confirmation
   - Vercel: `vercel.json`, `.vercel/`, Next.js project deployed to Vercel, or user confirmation
   - Ask the user if unclear

3. **Detect Claude API configuration**:
   - Standard Anthropic API (`ANTHROPIC_API_KEY`)
   - Azure Foundry (`ANTHROPIC_FOUNDRY_API_KEY` + `ANTHROPIC_FOUNDRY_BASE_URL`)
   - Check `.env*` files, `lib/` code, or ask the user

4. **Identify project-specific error patterns** by reading:
   - Main source files to understand error logging patterns
   - Known transient errors (network timeouts, rate limits, etc.)
   - Framework-specific noise (Next.js redirects, HMR, etc.)

## Step 2: Generate Files

Create these files, adapted to the project:

### File structure

```
.github/workflows/autofix.yml     — Main GitHub Actions workflow
scripts/autofix/fetch-logs.sh     — Log fetcher (platform-specific)
scripts/autofix/extract-errors.mjs — Error parser + deduplicator
scripts/autofix/build-prompt.mjs   — Prompt builder for Claude Code
```

### Platform-specific log fetching

Read the appropriate reference file for the detected platform:
- Railway: read `references/railway.md` for Railway CLI log fetching
- Vercel: read `references/vercel.md` for Vercel CLI log fetching
- Both: generate a combined script that fetches from both and merges

### Workflow configuration

The GitHub Actions workflow should:

- **Trigger**: daily cron (suggest appropriate time based on platform — e.g.,
  after market hours for trading apps, early morning for web apps) + manual
  `workflow_dispatch` for testing
- **Concurrency**: prevent parallel autofix runs
- **Steps**: checkout → install platform CLI → fetch logs → setup Node/package
  manager → install deps → extract errors → build prompt → early exit if no
  errors → Claude Code Action → summary
- **Claude Code Action config**: adapt based on API type:
  - Standard Anthropic: use `anthropic_api_key` input
  - Azure Foundry: use `use_foundry: "true"` + env vars for key and base URL
- **Allowed tools**: restrict Claude to read/write/edit + typecheck/build only.
  No destructive commands, no network fetches, no daemon/server starts.

### Error extraction

The `extract-errors.mjs` script should:

- Parse newline-delimited JSON logs (platform CLI output format)
- Filter by error/fatal severity or error-keyword matches
- Apply project-specific ignore patterns (transient network errors, rate limits,
  framework noise, infrastructure messages)
- Deduplicate by normalizing dynamic values (IDs, timestamps, agent names) and
  hashing the normalized message
- Sort by frequency, cap at 5 unique errors
- Output JSON with signature, count, message, priority, timestamps

### Prompt building

The `build-prompt.mjs` script should:

- Map error log tags/prefixes to source files (project-specific)
- Include a concise project context section
- List important shared modules and their paths
- Give clear instructions: investigate, fix root cause, run typecheck, don't
  modify config/CI/env files
- Output empty file if no errors (triggers workflow early exit)

## Step 3: Guide Secret Configuration

After generating files, walk the user through adding GitHub secrets.

Present a clear table of required secrets with:
- Secret name
- Where to find the value (specific dashboard page / settings path)
- Brief description

**Always required:**
- GitHub token (auto-provided, no action needed)

**Platform-specific — read the reference doc for each platform to get the exact
secrets and where to find them.**

**Claude API — depends on detected config:**
- Standard: `ANTHROPIC_API_KEY`
- Azure Foundry: `ANTHROPIC_FOUNDRY_API_KEY` + `ANTHROPIC_FOUNDRY_BASE_URL`

Tell the user:
1. Go to GitHub repo → Settings → Secrets and variables → Actions
2. Click "New repository secret" for each one
3. After adding all secrets, trigger a manual test run from the Actions tab

## Step 4: Test Guidance

After secrets are configured, guide the user to test:

1. **Manual trigger**: Go to Actions tab → select the workflow → "Run workflow"
2. **Check the run**: Verify log fetch works, error extraction runs, and either
   Claude Code fixes something or the pipeline correctly exits with "0 errors"
3. **Iterate on ignore patterns**: If too many false positives appear, update
   the `IGNORE_PATTERNS` array in `extract-errors.mjs`

## Important Rules

- Always use the project's package manager (detected in Step 1), never hardcode npm
- Never modify existing `CLAUDE.md`, `.claude/settings.json`, `package.json`, or `.env*` files
- The Claude Code Action `allowed_tools` must be a strict whitelist — only
  typecheck/build/lint + read/write/edit
- Generate `.mjs` files for scripts (ES modules without needing package.json changes)
- Make the shell script executable (`chmod +x`)
- If the project has no test suite, note this in the prompt builder so Claude
  knows typecheck is the only validation
