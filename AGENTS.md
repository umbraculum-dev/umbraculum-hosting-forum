# AGENTS.md — umbraculum-hosting-forum

VPS operations for **`forum.umbraculum.dev`** only.

## Scope

- Discourse via official [discourse/discourse_docker](https://github.com/discourse/discourse_docker) at `/var/discourse` on the VPS.
- Scripts and templates in **this repo**; shared bootstrap in submodule `common/` ([umbraculum-hosting-common](https://github.com/umbraculum-dev/umbraculum-hosting-common)).
- **Do not** deploy Discourse from umbraculum-dev root `docker-compose.yml`.
- **Do not** put demo stack (Traefik, demo compose) in this repo.

## Submodule

- Update with `bin/pull` (`git pull --recurse-submodules`).
- **Do not** edit `common/` in place on the VPS — bump via hosting-common + submodule pointer per [`common/SYNC.md`](common/SYNC.md) (after clone).

## Governance docs

Forum categories, §7 Discourse admin settings, flip-day, secrets inventory labels:

**[umbraculum-dev](https://github.com/umbraculum-dev/umbraculum-dev)** — `docs/design/community-forum-runbook.md` §6–§7, not duplicated here.

## Gates

Full **apparatus** / **ci-parity** applies to **umbraculum-dev**, not this bash-only repo. No secrets in git.

## VPS entrypoints

| Command | Role |
|---------|------|
| `bin/pull` | Pull forum repo + `common/` submodule |
| `bin/bootstrap` | Prereqs (git, Docker CE, Compose) + security baseline — **fresh VPS** |
| `bin/harden` | Security baseline only (UFW, fail2ban, upgrades) |

Fresh VPS: documented `apt install git` + `git clone` **before** any `bin/*` command. Operator steps: [`docs/OPERATOR.md`](docs/OPERATOR.md).
