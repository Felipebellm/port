# Deploy pipeline status (for picking this up on another machine)

> **Update (December 2026)**: the portfolio is served at https://felipebell.com/
> (nginx site file: `nginx-felipebell.com.conf`, felipebell.com + www). The old
> subdomain only 301-redirects there. `deploy-production.yml` health-checks
> https://felipebell.com/.

No secrets/keys/passwords are in this file — only what's already public in the repo or generic facts.

## What's live right now

- **Production is deployed and working**: https://felipebell.com/
- Pattern: **no Docker for this project** (it's static-only) — nginx serves
  `frontend/dist` directly. GitHub Actions just SSHes into the VPS and runs
  a deploy script already checked out there; nothing is built in CI.
- VPS access: `VPS_USER=root`, reusing the **same SSH key already used for
  `bpagenda`/`bhelper`** on this VPS (not a new deploy user).
- GitHub Secrets already set on this repo: `VPS_HOST`, `VPS_USER`,
  `VPS_SSH_KEY` (optionally `VPS_PORT`). Nothing more to add for production.
- On the VPS: repo cloned at `/var/www/port`, nginx site config placed +
  enabled, certbot certs issued for `felipebell.com` + `www.felipebell.com`.

## No staging

There is no staging environment: a push to `main` deploys straight to
production, and development happens locally (`docker compose up --build`).
The staging scaffolding that was never bootstrapped (workflow, script, nginx
file) was removed in December 2026.

## Repo files relevant to this pipeline

- `.github/workflows/deploy-production.yml`
- `scripts/deploy-production.sh`
- `nginx-felipebell.com.conf` (live site); `nginx-production.conf` is the
  original file for the old subdomain, kept as history
- `.claude/skills/vps-docker-deploy/` — the reusable skill, revised based on
  what actually broke/worked during this rollout (see its SKILL.md for the
  full recipe: git-pull deploy, no registry, static-vs-backend branch, etc.)

## Uncommitted as of this note

The skill revision under `.claude/skills/vps-docker-deploy/` was **not yet
committed** when this file was written — run `git status` to check before
assuming it's already pushed.

## Continuing on another computer

1. `git pull` this repo — gets you the project-level skill copy (in
   `.claude/skills/vps-docker-deploy/`) plus everything above, as long as it's
   been committed and pushed from this machine first.
2. The **personal** copy of the skill at `~/.claude/skills/vps-docker-deploy/`
   (which makes it usable from *other* project directories, not just this
   one) lives outside git and won't follow you automatically. On the other
   computer, copy it over again:
   ```bash
   mkdir -p ~/.claude/skills
   cp -r .claude/skills/vps-docker-deploy ~/.claude/skills/vps-docker-deploy
   ```
3. If you need `VPS_SSH_KEY` again on the other machine for anything manual
   (you generally won't — GitHub Actions already has it as a secret), retrieve
   it from the VPS itself (`cat /root/.ssh/<key-file>`), not from GitHub
   (secrets are write-only) and not from this repo (never stored here).
