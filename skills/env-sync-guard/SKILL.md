---
name: env-sync-guard
description: "Use when pushing env vars to Vercel, Cloudflare, Railway, or any remote server. Ensures every env var pushed remotely is also saved locally first. Prevents losing env values that only exist on the server. Triggers: vercel env add, vercel env push, wrangler secret put, railway variables set, remote env, push secret."
---

# Env Sync Guard

**Core rule: Never push an env var to a remote server without saving it locally first.**

If a value only exists on Vercel and that project gets deleted, the team changes, or you migrate — it's gone. Local `.env` is the backup. Always.

## The Rule

**Every `vercel env add` must be preceded by writing the same key=value to `.env.local`.**

No exceptions. The local file is the source of truth. The server is a copy.

### Flow: Adding an Env Var

```
1. Write to .env.local FIRST (follow env-shield rules)
2. THEN push to remote server
3. Never the other way around
```

### Correct

```bash
# Step 1: Save locally FIRST
echo 'DATABASE_URL=postgres://user:pass@host/db' >> .env.local

# Step 2: THEN push to Vercel
echo "postgres://user:pass@host/db" | vercel env add DATABASE_URL production
```

### Wrong

```bash
# WRONG — value only exists on Vercel, no local backup
echo "postgres://user:pass@host/db" | vercel env add DATABASE_URL production
# If project is deleted or migrated, this value is lost forever
```

## Applies to ALL Remote Env Commands

| Platform | Push command | Local-first rule still applies |
|----------|-------------|-------------------------------|
| Vercel | `vercel env add`, `vercel env push` | Yes — write to `.env.local` first |
| Cloudflare | `wrangler secret put` | Yes — write to `.dev.vars` first |
| Railway | `railway variables set` | Yes — write to `.env.local` first |
| Fly.io | `fly secrets set` | Yes — write to `.env.local` first |
| Any other | Any remote env/secret command | Yes — always local first |

## Bulk Push

When pushing multiple env vars at once (e.g. `vercel env push`):

```bash
# Step 1: Verify local file has ALL the values you're about to push
cat .env.production

# Step 2: Only then push
vercel env push .env.production
```

**Never generate env values on-the-fly and push them directly.** If you generate a secret (e.g. `openssl rand`), save it to the local file first, then push from that file.

```bash
# WRONG — secret exists only on Vercel
openssl rand -base64 32 | vercel env add AUTH_SECRET production

# RIGHT — save locally, then push
AUTH_SECRET=$(openssl rand -base64 32)
echo "AUTH_SECRET=$AUTH_SECRET" >> .env.local
echo "$AUTH_SECRET" | vercel env add AUTH_SECRET production
```

## After Pushing: Verify Sync

After any remote push, confirm local and remote match:

```bash
# Pull remote to timestamped file (env-shield rule — never overwrite)
vercel env pull ".env.vercel-check.$(date +%Y%m%d-%H%M%S)"

# Diff keys
diff <(grep -v '^#' .env.local | cut -d= -f1 | sort) \
     <(grep -v '^#' .env.vercel-check.* | cut -d= -f1 | sort)
```

If remote has keys that local doesn't → something was pushed without local backup. Fix it immediately.

## Quick Reference

| Action | Do | Don't |
|--------|-----|-------|
| Add env var | Write to `.env.local` → then `vercel env add` | `vercel env add` without local copy |
| Generate secret | Save to file → then push | Pipe directly to remote |
| Bulk push | Verify local file is complete → `vercel env push` | Push from memory or inline |
| After push | Pull to timestamped file, diff keys | Assume it's in sync |
