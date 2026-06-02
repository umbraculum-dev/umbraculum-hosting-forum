# umbraculum-hosting-forum

Operator repo for **`forum.umbraculum.dev`** — Discourse on a dedicated Contabo VPS.

**Start here** if you maintain the forum VM. Do not use umbraculum-dev `docker-compose.yml` for Discourse.

## Quick start (VPS)

```bash
git clone --recurse-submodules git@github.com:umbraculum-dev/umbraculum-hosting-forum.git /opt/umbraculum-hosting-forum
cd /opt/umbraculum-hosting-forum
bin/harden          # UFW, fail2ban, unattended-upgrades (as root)
# DNS: forum A → VPS IPv4 (grey cloud) — see docs/OPERATOR.md
# Then: discourse-setup per docs/OPERATOR.md
```

Day to day: `bin/pull` then follow [`docs/OPERATOR.md`](docs/OPERATOR.md) / [`docs/MAINTENANCE.md`](docs/MAINTENANCE.md).

## Submodule

| Path | Repo |
|------|------|
| `common/` | [umbraculum-hosting-common](https://github.com/umbraculum-dev/umbraculum-hosting-common) — shared hardening |

Always use **`bin/pull`**, not raw `git pull` alone (so `common/` stays in sync).

## Governance (umbraculum-dev)

Categories, pinned topics, §6 anti-verticality Discourse settings, flip-day:

- [community-forum-runbook.md](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-runbook.md) §6–§7, §12
- [production-hosts.md](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/production-hosts.md)

## Local laptop layout

Sibling clones under `/home/rf/dkprojects/rfapps/umbraculum-hosting/` (see production-hosts doc above).

## Architecture

```
Browser → forum.umbraculum.dev (Cloudflare grey) → VPS :443
                                              → /var/discourse (upstream discourse_docker)
                                              → containers/app.yml
```

| Artifact | Location |
|----------|----------|
| This repo on VPS | e.g. `/opt/umbraculum-hosting-forum` |
| Discourse launcher | `/var/discourse` (not this repo) |
| Redacted template | [`templates/app.yml.template`](templates/app.yml.template) |
