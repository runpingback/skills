---
name: pingback-manage
description: Use when the user wants to check Pingback job status, debug execution failures, pause or resume jobs, view logs, retry failed executions, or manage their Pingback setup. Also use when user mentions "pingback" in the context of debugging, monitoring, or operations.
---

# Pingback Management

Help the user manage, monitor, and debug their Pingback jobs and executions.

## Step 1: Find API Key

Look for the Pingback API key in this order:
1. Environment variable `PINGBACK_API_KEY`
2. `.env` or `.env.local` file
3. `pingback.config.ts` (references the env var)

If not found, ask the user for their API key or direct them to https://app.pingback.lol project settings.

The base URL for all API calls is `https://api.pingback.lol`.

## Step 2: Identify Intent

Determine what the user wants to do and use the appropriate API call.

### List Jobs

```bash
curl -s https://api.pingback.lol/api/v1/jobs \
  -H "x-api-key: $PINGBACK_API_KEY" | jq
```

Response includes: `id`, `name`, `schedule`, `type` (cron/task), `status` (active/paused/inactive), `nextRunAt`, `lastRunAt`.

### Check Job Status

```bash
curl -s https://api.pingback.lol/api/v1/jobs/:jobId \
  -H "x-api-key: $PINGBACK_API_KEY" | jq
```

### List Recent Executions

```bash
curl -s "https://api.pingback.lol/api/v1/jobs/:jobId/executions?limit=10" \
  -H "x-api-key: $PINGBACK_API_KEY" | jq
```

Filter by status: append `&status=failed` to see only failures.

### View Execution Details and Logs

```bash
curl -s https://api.pingback.lol/api/v1/executions/:executionId \
  -H "x-api-key: $PINGBACK_API_KEY" | jq
```

Response includes: `status`, `attempt`, `durationMs`, `httpStatus`, `responseBody`, `errorMessage`, `logs` (array of structured log entries).

### Pause a Job

```bash
curl -s -X PATCH https://api.pingback.lol/api/v1/jobs/:jobId \
  -H "x-api-key: $PINGBACK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"status": "paused"}' | jq
```

### Resume a Job

```bash
curl -s -X PATCH https://api.pingback.lol/api/v1/jobs/:jobId \
  -H "x-api-key: $PINGBACK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"status": "active"}' | jq
```

### Manually Trigger a Job

```bash
curl -s -X POST https://api.pingback.lol/api/v1/projects/:projectId/jobs/:jobId/run \
  -H "x-api-key: $PINGBACK_API_KEY" | jq
```

### Retry a Failed Execution

```bash
curl -s -X POST https://api.pingback.lol/api/v1/projects/:projectId/executions/:executionId/retry \
  -H "x-api-key: $PINGBACK_API_KEY" | jq
```

### Trigger a Task Programmatically

```bash
curl -s -X POST https://api.pingback.lol/api/v1/trigger \
  -H "x-api-key: $PINGBACK_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "task-name", "payload": {"key": "value"}}' | jq
```

## Step 3: Debugging Failures

When a job is failing, follow this sequence:

1. **Check execution logs** — `GET /api/v1/executions/:id` → read the `logs` array and `errorMessage`
2. **Check HTTP status** — if `httpStatus` is not 200:
   - 404: endpoint URL is wrong or route handler is missing
   - 401/403: HMAC signature mismatch — check `PINGBACK_CRON_SECRET`
   - 500: application error — check the logs
   - 504: timeout — increase the `timeout` option on the function
3. **Check the function code** — read the actual handler file for bugs
4. **Check retry config** — if `attempt` is 1 and retries are expected, verify `retries` option is set > 0
5. **Check recent changes** — `git log --oneline -10` on the function file to see if something broke recently

## Common Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Jobs not in dashboard | Functions not re-exported from route handler | Add import/re-export in `app/api/pingback/route.ts` |
| Tunnel 503 errors | localtunnel flakiness | Restart `pingback dev` |
| HMAC signature invalid | Secret mismatch | Check `PINGBACK_CRON_SECRET` matches dashboard |
| Execution timeout | Handler too slow | Increase `timeout` option or optimize code |
| Retries not happening | retries option is 0 | Set `retries: 3` (or desired count) in options |
| Fan-out tasks not running | Tasks not registered | Ensure task functions are defined and exported |

## Reference

For complete API and SDK documentation, fetch: https://pingback.lol/llms-full.txt
