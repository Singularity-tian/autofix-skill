# Railway Log Fetching Reference

## Overview

Railway provides a CLI tool for fetching production logs. The CLI authenticates
via a `RAILWAY_TOKEN` environment variable and supports JSON output, time-based
filtering, and service/environment targeting.

## CLI Installation (in GitHub Actions)

```bash
curl -fsSL https://railway.com/install.sh | sh
echo "$HOME/.railway/bin" >> "$GITHUB_PATH"
```

## Fetching Logs

```bash
railway logs \
  --project "$RAILWAY_PROJECT_ID" \
  --service "$RAILWAY_SERVICE_ID" \
  --environment "$RAILWAY_ENVIRONMENT_ID" \
  --since "${LOOKBACK:-24h}" \
  --lines 2000 \
  --json \
  > /tmp/railway-logs.json 2>/dev/null || true
```

Key flags:
- `--project`: Railway project UUID
- `--service`: specific service UUID (daemon, web, worker, etc.)
- `--environment`: environment UUID (production, staging)
- `--since`: lookback period (e.g., `24h`, `2d`, `1w`)
- `--lines`: max lines to fetch (2000 is a good default)
- `--json`: output as newline-delimited JSON

The `|| true` ensures the workflow doesn't fail if the service has no recent logs.

## Multiple Services

If the project has multiple Railway services (e.g., daemon + worker), fetch each
separately and combine:

```bash
railway logs --service "$SERVICE_1_ID" ... > /tmp/logs-service1.json || true
railway logs --service "$SERVICE_2_ID" ... > /tmp/logs-service2.json || true
cat /tmp/logs-service1.json /tmp/logs-service2.json > /tmp/railway-logs.json
```

## Log JSON Format

Each line is a JSON object. Common fields:
- `message` or `msg`: the log text
- `severity` or `level`: log level (info, warn, error, fatal)
- `timestamp` or `time`: ISO 8601 timestamp

The exact field names can vary by the application's logging library. The error
extractor should check both `message` and `msg`, both `severity` and `level`.

## Required GitHub Secrets

| Secret | Where to find |
|--------|--------------|
| `RAILWAY_TOKEN` | Railway Dashboard → Account Settings → Tokens → Create Token |
| `RAILWAY_PROJECT_ID` | Railway Dashboard → Project Settings (or from the URL) |
| `RAILWAY_SERVICE_ID` | Railway Dashboard → click service → Settings → "Railway provided variables" |
| `RAILWAY_ENVIRONMENT_ID` | Railway Dashboard → click service → Settings → "Railway provided variables" |

If monitoring multiple services, create a separate secret for each service ID
(e.g., `RAILWAY_DAEMON_SERVICE_ID`, `RAILWAY_WEB_SERVICE_ID`).

## Common Railway-Specific Noise to Ignore

These are normal Railway lifecycle messages, not application bugs:

- `healthcheck` — Railway health check pings
- `gracefully` / `SIGTERM` — normal shutdown during redeploy
- `Listening on port` — startup message
- `Connected to database` — startup confirmation
