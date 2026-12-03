---
name: env-shield
description: "Use when touching any .env file — writing, pulling from Vercel/server, merging, or editing environment variables. Prevents AI from overwriting .env files and losing values that exist nowhere else. Triggers: .env, env vars, vercel env pull, environment variables, dotenv, secrets."
---

# Env Shield

**Core rule: NEVER overwrite a .env file. Ever.**

A `.env` file often contains values that exist nowhere else — local secrets, API keys for personal accounts, debug flags, service tokens that were hand-pasted. Overwriting it means data loss with no recovery path.

## The Rules

### 1. Never overwrite `.env*` files

Do not use `>` (redirect), `Write`, or any command that replaces the contents of an existing `.env`, `.env.local`, `.env.development`, `.env.production`, or any dotenv file. No exceptions.

### 2. Pull from server → save to timestamped file

When pulling env vars from Vercel, Cloudflare, Railway, or any remote service:

```bash
# WRONG — destroys local values
vercel env pull .env.local

# RIGHT — save to timestamped file
vercel env pull ".env.vercel.$(date +%Y%m%d-%H%M%S)"
```

The same applies to any equivalent command (`railway env`, `wrangler secret list`, etc.). Always redirect to a new timestamped file, never to an existing `.env*` file.

### 3. Before editing → backup first

Before modifying any `.env*` file (adding a key, changing a value):

```bash
cp .env.local ".env.local.backup.$(date +%Y%m%d-%H%M%S)"
```

Then use `Edit` (append/replace a single line), never `Write` (full overwrite).

### 4. Merging → manual, key by key

When the user wants to combine server env with local env:

1. Pull server env to timestamped file (rule 2)
2. Diff the two files — show the user what's different
3. Add only the **new** keys to the existing `.env` file (append, not replace)
4. For **conflicting** keys (same key, different value) — ask the user which value to keep. Never auto-pick.

```bash
# Show what server has that local doesn't
diff <(sort .env.local | cut -d= -f1) <(sort .env.vercel.20261204-143022 | cut -d= -f1)
```

### 5. Never delete lines from `.env*`

Removing an env var from the file means losing it. If a key seems unused, comment it out — don't delete.

```bash
# WRONG
# (deleting DATABASE_URL line)

# RIGHT
# DATABASE_URL=postgres://old-value  # disabled 2026-12-04, was for staging
```

## Quick Reference

| Action | Do | Don't |
|--------|-----|-------|
| Pull from server | `vercel env pull .env.vercel.$(date +%Y%m%d-%H%M%S)` | `vercel env pull .env.local` |
| Edit a value | `Edit` on the specific line, after backup | `Write` the whole file |
| Add new key | Append to end of file | Rewrite file with new key included |
| Remove a key | Comment it out with `#` | Delete the line |
| Merge server + local | Diff → append new keys → ask user about conflicts | Overwrite local with server dump |
| Create `.env` from scratch | Only if no `.env*` exists yet | — |

## When This Skill Does NOT Apply

- Creating a brand new `.env` file where none exists yet — go ahead.
- Writing `.env.example` or `.env.template` (these are documentation, not secrets).
