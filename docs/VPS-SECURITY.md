# Forum VPS security baseline

Apply on a **fresh** Ubuntu 24.04 VPS before `./discourse-setup`.

## Automated (preferred)

As **root**:

```bash
cd /opt/umbraculum-hosting-forum
bin/pull
bin/harden
```

Script source: submodule `common/scripts/vps-hardening-baseline.sh` ([umbraculum-hosting-common](https://github.com/umbraculum-dev/umbraculum-hosting-common)).

| Default | Optional |
|---------|----------|
| UFW 22/80/443, fail2ban, unattended-upgrades, UTC | `bin/harden --ssh-hardening` — key-only SSH |

## Manual reference

Full checklist and SSH notes: [community-forum-vps-security.md](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-vps-security.md) in umbraculum-dev.

## Out of scope (Phase 0)

CrowdSec, orange-cloud Cloudflare proxy, non-root Discourse operator (upstream expects root for `./launcher rebuild`).
