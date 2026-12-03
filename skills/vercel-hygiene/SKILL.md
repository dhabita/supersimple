---
name: vercel-hygiene
description: "Use before any Vercel deploy, project creation, or when handling a Vercel token. Prevents duplicate projects, enforces token ownership tracking, and requires token to be stored in the project's .env. Triggers: vercel deploy, vercel link, vercel project, VERCEL_TOKEN, vercel login, new vercel project."
---

# Vercel Hygiene

Three problems this skill prevents:
1. AI creates duplicate Vercel projects instead of deploying to the existing one
2. AI uses a Vercel token without knowing whose account it belongs to
3. Vercel token floats in shell history instead of living in the project's .env

## Rule 1: Check Before You Create

**BEFORE `vercel deploy` or `vercel link` on any project, check if it already exists.**

```bash
# Step 1: List existing projects on the account
vercel project ls

# Step 2: Search for this project name
vercel project ls | grep -i "<project-name>"
```

If the project already exists → `vercel link` to it. Do NOT create a new one.

If `vercel link` prompts "Set up and deploy?" → answer **No** if the project already exists on the dashboard. Link to the existing project instead.

```bash
# RIGHT — link to existing project
vercel link --yes --project=existing-project-name

# WRONG — blindly run deploy which creates a new project
vercel deploy
```

**When in doubt, ask the user:** "I found these projects on your Vercel account: [list]. Which one should I deploy to, or should I create a new one?"

## Rule 2: Know Your Token Owner

A Vercel token belongs to a specific person/account. Before using any `VERCEL_TOKEN`:

```bash
# Identify who owns this token
vercel whoami
```

Record the result. The token owner info must be saved as a comment in the project's `.env`:

```bash
# .env or .env.local
# VERCEL_TOKEN owner: alex@example.com (team: my-team, username: dhabita)
VERCEL_TOKEN=xxxxxxxxxxxxx
```

**If `vercel whoami` fails** → the token is invalid or expired. Tell the user. Do not proceed with deployment.

**If the token owner doesn't match the expected project owner** → stop and ask the user. Deploying to the wrong account creates orphaned projects.

## Rule 3: Token Lives in Project .env

The Vercel token for a project must be stored in that project's `.env` or `.env.local` file — not passed inline, not stored only in shell env, not floating in `~/.bashrc`.

**Before deploying, check:**

```bash
# Does this project have a VERCEL_TOKEN?
grep -l "VERCEL_TOKEN" .env .env.local .env.production 2>/dev/null
```

If not found:
1. Ask the user for the token or run `vercel login`
2. Run `vercel whoami` to identify the owner
3. Save to `.env.local` with owner comment (following env-shield rules — never overwrite existing file)

```bash
# Append to .env.local (never overwrite — see env-shield skill)
echo "" >> .env.local
echo "# VERCEL_TOKEN owner: $(vercel whoami) — added $(date +%Y-%m-%d)" >> .env.local
echo "VERCEL_TOKEN=<token>" >> .env.local
```

## Pre-Deploy Checklist

Run this mentally before every deploy:

| Check | Command | If NO |
|-------|---------|-------|
| Project exists on Vercel? | `vercel project ls \| grep <name>` | Ask user: create new or link existing? |
| Token in .env? | `grep VERCEL_TOKEN .env*` | Add it (with owner comment) |
| Token owner known? | Check comment in .env, or `vercel whoami` | Identify and record |
| Token owner matches project? | Compare whoami with expected | Stop and ask user |
| Already linked? | Check `.vercel/project.json` | `vercel link --project=<name>` |

## Quick Reference

| Action | Do | Don't |
|--------|-----|-------|
| First deploy | `vercel project ls` first → link or create | `vercel deploy` blind |
| New token | `vercel whoami` → save to .env with owner | Use token without identifying owner |
| Token storage | `.env.local` with owner comment | Inline `VERCEL_TOKEN=xxx vercel deploy` |
| Multiple projects | Link to correct existing one | Let Vercel auto-create a new one |
| Wrong account | Stop, ask user | Deploy and hope for the best |
