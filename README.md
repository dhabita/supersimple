# vercel-memory

AI skill that records your last successful deployment to a `.deploy-memory.md` file — so Claude (or any AI assistant) never forgets how to deploy your project.

## Problem

Every new AI session starts fresh. It doesn't know:
- What deploy command worked last time
- Which env vars are needed
- What gotchas you already solved

You end up explaining the same deployment steps over and over.

## Solution

This skill teaches AI to:
1. **Read** `.deploy-memory.md` before deploying
2. **Write** `.deploy-memory.md` after a successful deploy

The file stays in your project, so every future session just works.

## Install

### Claude Code

```bash
# Clone into your skills directory
git clone https://github.com/nicestman/supersimple.git ~/.claude/skills/vercel-memory
```

Or add as a git submodule in a team repo:

```bash
git submodule add https://github.com/nicestman/supersimple.git .claude/skills/vercel-memory
```

### Manual

Copy `SKILL.md` into `~/.claude/skills/vercel-memory/SKILL.md`.

## How It Works

After install, when you ask Claude to deploy:

1. Claude checks for `.deploy-memory.md` in your project root
2. If found → follows the recorded steps
3. If not found → deploys normally, then creates the file
4. After success → updates the file with what worked

### Example `.deploy-memory.md`

```markdown
# Deploy Memory

> Last successful deploy: 2026-12-04

## Command
vercel deploy --prod

## Pre-requisites
- Project linked via `vercel link` (team: acme, project: web-app)
- Env vars: `DATABASE_URL`, `AUTH_SECRET` set via `vercel env`

## Gotchas
- Must run `vercel link` first if cloned fresh
- `AUTH_SECRET` was missing on first deploy — added via `vercel env add`
```

## Should I commit `.deploy-memory.md`?

- **Yes** if it contains no secrets → whole team benefits
- **No** (add to `.gitignore`) if pre-requisites mention sensitive values

## License

MIT
