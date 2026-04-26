---
name: pingback-integrate
description: Use when the user wants to add cron jobs, background tasks, scheduled functions, or recurring jobs to their app. Also use when user mentions "pingback", "cron job", "background task", "scheduled function", or "recurring job" in the context of adding new functionality to a project.
---

# Pingback Integration

Guide the user through adding Pingback cron jobs and background tasks to their application.

## Step 1: Detect Framework

Check the project to determine which framework is in use:

- `next.config.ts` or `next.config.mjs` or `next.config.js` → **Next.js**
- `nest-cli.json` or `@nestjs/core` in package.json → **NestJS**
- `requirements.txt` or `pyproject.toml` with `flask`, `fastapi`, or `django` → **Python**
- `go.mod` → **Go**

If none detected, ask the user which framework they're using.

## Step 2: Check if Pingback Is Already Set Up

Look for signs of an existing Pingback integration:

- **Next.js**: `pingback.config.ts` exists, or `@usepingback/next` in `package.json`
- **NestJS**: `@usepingback/nestjs` in `package.json`
- **Python**: `pingback-py` in `requirements.txt` or `pyproject.toml`
- **Go**: `pingback-go` in `go.mod`

If already set up, skip to Step 4.

## Step 3: Set Up Pingback

### Next.js
Run `npx pingback init` — this creates:
- `pingback.config.ts` — SDK configuration
- `next.config.ts` wrapped with `withPingback()`
- `app/api/pingback/route.ts` — webhook handler
- `lib/pingback/example.ts` — example cron job
- `CLAUDE.md`, `.cursorrules`, `.windsurfrules` — AI agent rules files

Then ensure environment variables are set:
- `PINGBACK_API_KEY` — get from https://app.pingback.lol project settings
- `PINGBACK_CRON_SECRET` — get from https://app.pingback.lol project settings

### NestJS
1. Install: `npm install @usepingback/nestjs`
2. Add to root module:
   ```typescript
   import { PingbackModule } from '@usepingback/nestjs';

   @Module({
     imports: [
       PingbackModule.register({
         apiKey: process.env.PINGBACK_API_KEY!,
         cronSecret: process.env.PINGBACK_CRON_SECRET!,
       }),
     ],
   })
   export class AppModule {}
   ```

### Python
1. Install: `pip install pingback-py`
2. Initialize client:
   ```python
   from pingback import Pingback
   pb = Pingback(
       api_key=os.environ["PINGBACK_API_KEY"],
       cron_secret=os.environ["PINGBACK_CRON_SECRET"],
   )
   ```
3. Mount handler:
   - Flask: `app.post("/api/pingback")(pb.flask_handler())`
   - FastAPI: `app.post("/api/pingback")(pb.fastapi_handler())`
   - Django: add `pb.django_handler()` to urlpatterns

### Go
1. Install: `go get github.com/usepingback/pingback-go`
2. Initialize:
   ```go
   pb := pingback.New(os.Getenv("PINGBACK_API_KEY"), os.Getenv("PINGBACK_CRON_SECRET"))
   ```
3. Mount: `http.Handle("/api/pingback", pb.Handler())`

## Step 4: Fetch Latest Docs

Fetch `https://pingback.lol/llms-full.txt` for the complete, up-to-date SDK reference. Use this as your guide for API signatures, options, and patterns.

## Step 5: Define the Job

Ask the user:
1. **What should this job do?** (the business logic)
2. **Cron or task?** Cron = runs on a schedule. Task = triggered by code or fan-out.
3. **If cron, what schedule?** Help with cron expression if needed. Common patterns:
   - Every hour: `0 * * * *`
   - Every day at 3 AM: `0 3 * * *`
   - Every 15 minutes: `*/15 * * * *`
   - Every Monday at 9 AM: `0 9 * * 1`
4. **Options?** Retries (0-10), timeout ("30s", "5m"), concurrency (1-10)
5. **Fan-out?** Does this job need to dispatch child tasks?

## Step 6: Generate Code

Create the function file following the detected framework's conventions:

- **Next.js**: Create in `lib/pingback/`, re-export from `app/api/pingback/route.ts`
- **NestJS**: Add decorated method to a Pingback service
- **Python**: Add decorated function to the module where `pb` is initialized
- **Go**: Add handler registration after client init

## Step 7: Verify

Guide the user to test:
1. Start local dev (`npx pingback dev` for Next.js, or deploy)
2. Check https://app.pingback.lol — the job should appear
3. Trigger a test run from the dashboard or via API
4. Check execution logs in the dashboard
