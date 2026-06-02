# Forum VPS operator guide (`forum.umbraculum.dev`)

**Repo:** umbraculum-hosting-forum. **Governance** (categories, §7 settings): [umbraculum-dev community-forum-runbook §6–§7](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-runbook.md).

---

## 1. Prerequisites

| Gate | Notes |
|------|--------|
| Cloudflare `umbraculum.dev` zone | Brochure/docs on Workers — forum is **A → VPS**, grey cloud |
| Brevo SMTP + `forum@umbraculum.dev` | See §4.1; secrets in password manager ([secrets inventory](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-secrets-inventory.md)) |
| Contabo VPS 10, Ubuntu 24.04, 75 GB NVMe | Do **not** co-host demo on this VPS |
| Root SSH to the VPS | e.g. `ssh root@<vps-ip>` |

---

## 2. First boot — install git, clone this repo, bootstrap

A brand-new VPS has no git. Install git with `apt`, clone this repo (HTTPS needs no deploy key on the server), then run **`bin/bootstrap`** (Docker CE, Compose plugin, UFW, fail2ban, upgrades).

As **root**:

```bash
apt-get update && apt-get install -y git
git clone --recurse-submodules https://github.com/umbraculum-dev/umbraculum-hosting-forum.git /opt/umbraculum-hosting-forum
cd /opt/umbraculum-hosting-forum
bin/bootstrap
```

Optional later: `bin/harden --ssh-hardening` after key login works from two terminals.

**Already cloned?** Skip the clone block; run `cd /opt/umbraculum-hosting-forum && bin/pull && bin/bootstrap`.

**Submodule failed with `Permission denied (publickey)`?** The parent repo must use an **HTTPS** `common/` URL in `.gitmodules` (no GitHub deploy key on the VPS). Fix: `bin/pull` after the repo is updated, or run `git submodule sync && git submodule update --init --recursive` from `/opt/umbraculum-hosting-forum`.

Details: [`docs/VPS-SECURITY.md`](VPS-SECURITY.md). SSL: [community-forum-ssl-strategy.md](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-ssl-strategy.md).

`bin/harden` alone re-runs **security only** (no Docker install). Use `bin/bootstrap` if Docker or git tooling might be missing.

**Hardening succeeded?** `bin/harden` and `bin/bootstrap` end with `All hardening checks passed.` and exit code **0**. On failure you get `FAIL:` lines and a non-zero exit — do not continue to `./discourse-setup` until fixed.

**Kernel reboot prompt?** After `bin/bootstrap`, Ubuntu may report a pending kernel upgrade (`6.8.0-*`). That is normal on a fresh Contabo image. Finish `./discourse-setup` first, then `reboot` and SSH back in before treating the host as done.

---

## 3. Cloudflare DNS

Do this **before** `./discourse-setup` if you want Let's Encrypt on first install.

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| **A** | `forum` | Contabo VPS IPv4 | **DNS only** (grey) |

```bash
dig +short forum.umbraculum.dev A
```

---

## 4. Discourse install

Requires **`bin/bootstrap`** finished (`docker compose version` works).

### 4.1 Brevo SMTP (before `./discourse-setup`)

| Brevo field | Value |
|-------------|--------|
| SMTP server | `smtp-relay.brevo.com` |
| Port | `587` (or `2525`) |
| SMTP login | Brevo SMTP login (usually maintainer Proton) |
| SMTP password | Brevo SMTP **key** |
| From | **`forum@umbraculum.dev`** |

Brevo “block unauthorized IPs for SMTP keys” is optional; leave off until the VPS outbound IP is listed under **Security → Authorized IPs**.

### 4.2 `./discourse-setup`

```bash
git clone https://github.com/discourse/discourse_docker.git /var/discourse
cd /var/discourse
./discourse-setup
```

| Prompt | Value |
|--------|--------|
| Hostname | `forum.umbraculum.dev` |
| Admin email | `forum@umbraculum.dev` |
| SMTP | Brevo values above |
| Let's Encrypt | **Yes** (DNS must point here first) |

Compare live `containers/app.yml` with [`templates/app.yml.template`](../templates/app.yml.template). After edits:

```bash
cd /var/discourse && ./launcher rebuild app
```

### 4.3 Admin → Email

Set notification and contact email to `forum@umbraculum.dev`; disable email posting/replying (§7.3 in dev runbook). Send test email.

### 4.4 Sync template

After material `app.yml` changes on VPS, update `templates/app.yml.template` in this repo (placeholders only) and push.

---

## 5. Smoke tests

```bash
dig +short forum.umbraculum.dev A
curl -sI https://forum.umbraculum.dev/ | head -5
curl -so /dev/null -w '%{http_code}\n' https://forum.umbraculum.dev/srv/status
```

Manual: test user registration, password reset email, default avatar (after §7 in dev runbook).

---

## 6. Next: governance bootstrap

Execute [community-forum-runbook.md §6–§7](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-runbook.md) in Discourse Admin (categories, pins, anti-verticality settings). Sign off in dev runbook §12.

Ongoing ops: [`MAINTENANCE.md`](MAINTENANCE.md). Updates: `bin/pull` on `/opt/umbraculum-hosting-forum`.
