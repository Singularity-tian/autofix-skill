# Vercel Log Fetching Reference

## Overview

Vercel provides a REST API and CLI for accessing runtime logs. For the autofix
pipeline, the REST API is preferred because it supports filtering by level and
time range without requiring interactive login.

## API-Based Log Fetching (Recommended for CI)

Vercel's Log Drains API and Runtime Logs API can be used. For simplicity in a
GitHub Actions context, use the REST API with a Vercel token.

### Fetching Runtime Logs

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${VERCEL_TOKEN:?Missing VERCEL_TOKEN}"
: "${VERCEL_PROJECT_ID:?Missing VERCEL_PROJECT_ID}"
: "${VERCEL_TEAM_ID:?Missing VERCEL_TEAM_ID}"

# Calculate timestamp for lookback period (default 24h)
LOOKBACK="${LOOKBACK:-24h}"
HOURS="${LOOKBACK%h}"
SINCE=$(date -u -d "${HOURS} hours ago" +%s 2>/dev/null \
     || date -u -v-${HOURS}H +%s)  # Linux || macOS
SINCE_MS=$((SINCE * 1000))

# Fetch runtime logs (error level)
curl -sf "https://api.vercel.com/v1/projects/${VERCEL_PROJECT_ID}/logs?teamId=${VERCEL_TEAM_ID}&since=${SINCE_MS}&level=error&limit=500" \
  -H "Authorization: Bearer ${VERCEL_TOKEN}" \
  | jq -c '.[] // empty' \
  > /tmp/vercel-logs.json 2>/dev/null || true

LINE_COUNT=$(wc -l < /tmp/vercel-logs.json 2>/dev/null || echo 0)
echo "[fetch-vercel-logs] Fetched ${LINE_COUNT} error log lines."
```

### Alternative: Vercel CLI

If the REST API proves fragile, the Vercel CLI can be used:

```bash
npx vercel logs <deployment-url> --token "$VERCEL_TOKEN" --output json \
  > /tmp/vercel-logs.json 2>/dev/null || true
```

However, the CLI requires a specific deployment URL, making it less convenient
for automated daily runs. The REST API is preferred.

## Log JSON Format

Vercel runtime log entries typically contain:
- `message`: the log text
- `level`: log level (`error`, `warning`, `info`)
- `timestamp` or `date`: Unix timestamp in milliseconds
- `source`: `build` or `lambda` or `edge` or `static`
- `requestId`: associated request ID
- `statusCode`: HTTP status code (for lambda/edge logs)

## Required GitHub Secrets

| Secret | Where to find |
|--------|--------------|
| `VERCEL_TOKEN` | Vercel Dashboard → Settings → Tokens → Create Token |
| `VERCEL_PROJECT_ID` | Vercel Dashboard → Project Settings → General → Project ID |
| `VERCEL_TEAM_ID` | Vercel Dashboard → Team Settings → General → Team ID (or from URL) |

## Combining with Railway

If the project uses both Railway (daemon) and Vercel (web), the fetch script
should pull from both and combine:

```bash
# Fetch Railway daemon logs
bash scripts/autofix/fetch-railway-logs.sh

# Fetch Vercel web logs
bash scripts/autofix/fetch-vercel-logs.sh

# Combine
cat /tmp/railway-logs.json /tmp/vercel-logs.json > /tmp/all-logs.json
```

The extract-errors script then reads the combined file.

## Common Vercel-Specific Noise to Ignore

These are normal Vercel behaviors, not application bugs:

- `NEXT_REDIRECT` / `NEXT_NOT_FOUND` — Next.js internal routing, not errors
- `EDGE_FUNCTION_INVOCATION_TIMEOUT` — cold start timeout, usually transient
- `FUNCTION_INVOCATION_TIMEOUT` — Lambda timeout (may be transient or real)
- `ERR_CANCELED` / `AbortError` — client disconnected mid-request
- `STREAMING` — streaming response markers
- Status 304 / 404 on static assets — normal cache behavior
