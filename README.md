# Supersimple

Simple AI skills for everyday dev workflows. Install once, every Claude session gets smarter.

## Install

### Claude Code (recommended)

```bash
claude plugin add github:dhabita/supersimple
```

### Manual

```bash
git clone https://github.com/dhabita/supersimple.git ~/.claude/skills/supersimple
```

## Skills

### `vercel-memory`

Records your last successful deployment to `.deploy-memory.md` — so Claude never forgets how to deploy your project.

**Problem:** Every new AI session starts fresh. You re-explain deploy steps every time.

**Solution:** After a successful deploy, the skill writes the exact command, env vars, and gotchas to a file. Next session, Claude reads it first.

```markdown
# Deploy Memory
> Last successful deploy: 2026-12-04

## Command
vercel deploy --prod

## Pre-requisites
- Project linked via `vercel link`
- Env vars: `DATABASE_URL`, `AUTH_SECRET` set via `vercel env`

## Gotchas
- Must run `vercel link` first if cloned fresh
```

### `env-shield`

Protects `.env` files from being overwritten by AI. No more losing local secrets.

**Problem:** AI pulls env vars from Vercel/server and overwrites your `.env` — destroying local-only values that exist nowhere else.

**Solution:** The skill enforces strict rules:
- Server pulls save to `.env.vercel.{timestamp}`, never overwrite existing files
- Edits require backup first
- Merges are key-by-key with user confirmation on conflicts
- Deletions become comments, not data loss

### `env-sync-guard`

Forces AI to save env vars locally BEFORE pushing to any remote server.

**Problem:** AI pushes secrets straight to Vercel without saving locally. When you migrate or the project gets deleted, those values are gone forever.

**Solution:** Local `.env` is the source of truth, server is the copy. Write locally first, then push. Generated secrets (e.g. `openssl rand`) must be saved to file before piping to remote.

### `vercel-hygiene`

Stops AI from creating duplicate Vercel projects and losing track of token ownership.

**Problem:** AI runs `vercel deploy` without checking if the project exists — creating duplicates. It also uses tokens without knowing whose account they belong to.

**Solution:**
- Always `vercel project ls` before deploying — link to existing, don't create new
- `vercel whoami` on every token — record owner as comment in `.env`
- Token must live in the project's `.env.local`, not floating in shell

## Contributing

Add a new skill:

1. Create `skills/your-skill-name/SKILL.md`
2. Follow the frontmatter format (see existing skills)
3. Submit a PR

## License

MIT
