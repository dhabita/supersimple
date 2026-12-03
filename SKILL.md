---
name: vercel-memory
description: "Use when deploying any project, or after a successful deploy. Records the last working deployment method (commands, env vars, flags, framework settings) to a `.deploy-memory.md` file in the project root so future AI sessions never forget how to deploy this project. Triggers: deploy, vercel deploy, deployment failed, how to deploy, push to production."
---

# Vercel Deploy Memory

Record the last successful deploy per project so no AI session ever starts from scratch.

## Core Rule

**BEFORE deploying:** Read `.deploy-memory.md` in the project root. If it exists, follow it. If the user says "deploy", this file IS your deployment guide for this project.

**AFTER a successful deploy:** Write/update `.deploy-memory.md` with exactly what worked. Every successful deploy overwrites the previous record.

## When to Read

Before ANY deploy action — even if you think you know how. The file is the source of truth, not your training data. Projects drift: flags change, env vars get added, frameworks get swapped.

## When to Write

Immediately after confirming a deploy succeeded (deploy URL returned, no errors). Don't wait for the user to ask.

## File Format

Write `.deploy-memory.md` in the project root with this structure:

```markdown
# Deploy Memory

> Last successful deploy: YYYY-MM-DD

## Command
The exact command(s) that worked, copy-pasteable.

## Pre-requisites
Env vars, linked project, build settings, or anything that must be true before the command runs.
Only list what's non-obvious — skip "must have node installed".

## Framework & Settings
Framework detected, build command, output dir, node version — only if non-default.

## Gotchas
Anything that failed before this worked. The traps future-you will fall into.
```

## Example

```markdown
# Deploy Memory

> Last successful deploy: 2026-12-04

## Command
vercel deploy --prod

## Pre-requisites
- Project linked via `vercel link` (team: acme, project: web-app)
- Env vars: `DATABASE_URL`, `AUTH_SECRET` set via `vercel env`
- Node 20 (set in package.json engines)

## Framework & Settings
- Next.js (App Router), auto-detected
- Build command: `next build` (default)
- Output dir: `.next` (default)

## Gotchas
- First deploy failed because `AUTH_SECRET` was missing — added via `vercel env add AUTH_SECRET production`
- Must run `vercel link` first if cloned fresh — project ID not in repo
```

## Rules

1. **Never deploy without checking for `.deploy-memory.md` first.** Even if you're confident.
2. **Always update after success.** Even if nothing changed — update the date.
3. **Record gotchas.** If something failed before succeeding, that's the most valuable part.
4. **Keep it short.** Only what's needed to reproduce the deploy. No essays.
5. **Git:** Add `.deploy-memory.md` to `.gitignore` if the project has secrets in pre-requisites, otherwise commit it so the whole team benefits.
