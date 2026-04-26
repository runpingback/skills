# Pingback Skills

Claude Code skills plugin for [Pingback](https://pingback.lol) — reliable cron jobs and background tasks for modern web apps.

## Skills

### pingback-integrate

Guides you through adding Pingback to your app. Detects your framework (Next.js, NestJS, Python, Go), sets up the SDK, and helps you define cron jobs and background tasks.

**Triggers on:** "add a cron job", "set up background tasks", "integrate pingback", etc.

### pingback-manage

Helps you manage, monitor, and debug Pingback jobs. Lists jobs, checks execution status, views logs, pauses/resumes jobs, retries failures, and walks through debugging steps.

**Triggers on:** "check job status", "debug pingback failure", "pause this job", etc.

## Installation

### From Claude Code marketplace

```
/install-plugin pingback
```

### Manual (local)

Clone this repo into your Claude Code plugins directory:

```bash
git clone <repo-url> ~/.claude/plugins/cache/pingback/0.1.0
```

Then add to `~/.claude/plugins/installed_plugins.json`.

## How it works

Both skills reference `https://pingback.lol/llms-full.txt` at runtime for up-to-date SDK and API documentation. This means the skills stay current without needing to republish when Pingback's SDKs change.
