# Forum VPS maintenance

**Host:** `forum.umbraculum.dev` — `/var/discourse`  
**Governance:** [umbraculum-dev community-forum-runbook](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-runbook.md) §10, §7.5

---

## Routine commands

```bash
cd /var/discourse
./launcher logs app
./launcher enter app
./launcher rebuild app   # after app.yml change or upgrade
```

Update operator repo on VPS: `cd /opt/umbraculum-hosting-forum && bin/pull`.

---

## Backup strategy (phased)

| Layer | Bootstrap | Kick-off | Full target |
|-------|-----------|----------|-------------|
| Contabo Auto Backup | OFF optional pre-kick-off | ON (+€1.50/mo) | Keep |
| Discourse → Object Storage | Not configured | Deferred post-flip | +€2.50/mo |

Enable Auto Backup when the forum is the canonical governance home (even if low traffic). Manual snapshot before risky `./launcher rebuild app` when Auto Backup is off.

Object Storage: Admin → Backups when ready; keys in password manager only.

---

## Monthly cadence

- Discourse stable upgrade + `./launcher rebuild app`
- Contabo backup check (after kick-off)
- Moderation / meeting minutes
- Re-run §7.5 spot-check after major Discourse version ([dev runbook §7.5](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/design/community-forum-runbook.md))

---

## Upgrade procedure

```bash
cd /var/discourse
git pull
./launcher start app
./launcher rebuild app
```

---

## Sync template

After SMTP/hostname changes on VPS, update [`templates/app.yml.template`](../templates/app.yml.template) here (placeholders only).

---

## Host migration

Entity-owned VPS: Discourse backup + restore + DNS — [CORE §4.6.7](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/CORE-DEVELOPMENT-AND-COMMUNITY.md). Do not transfer personal Contabo account.

---

## Cost reminder

Bootstrap VPS ~€3.60/mo; ~€10/mo public figure when backup layers fully enabled — [CORE §4.6](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/CORE-DEVELOPMENT-AND-COMMUNITY.md).
