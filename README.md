# VPS Hardening Baseline — aventra.my.id

Security baseline, hardening automation, compliance evidence, **and** the live
documentation site (Astro) for an Ubuntu 24.04 VPS hardening journey — built with
evidence: OpenSCAP/Lynis baselines, before/after numbers, zero-lockout rollouts.

Live site: **https://aventra.my.id**

## Structure

- `src/` — Astro documentation site (lessons in `src/content/lessons/`, scenarios in `src/content/scenarios/`)
- `reports/before/` — pre-hardening scan evidence (Lynis index 61, OpenSCAP CIS L1: 464 rules)
- `reports/after/` — post-hardening scan evidence
- `docs/` — design decisions and learning logs

## Curriculum

| Lesson | Status |
|---|---|
| 1 — OpenSCAP baseline | ✅ complete |
| 2 — SSH hardening | ✅ complete |
| 3 — UFW firewall | ��� next (goes live after the PR) |
| 4 — unattended-upgrades / auditd / sysctl | ⬜ planned |
| 5 — Backups | ⬜ planned |
| 6 — Postflight re-scan + comparison | ⬜ planned |
| 7 — Ansible automation | ⬜ planned |

## Local dev

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
```

## Deploy

On push to `main`, GitHub Actions builds the site and rsyncs `dist/` to the VPS
(`/var/www/aventra`). Required repo secrets:

| Secret | Value |
|---|---|
| `DEPLOY_SSH_KEY` | private key of a deploy user on the VPS (key-only login) |
| `VPS_HOST` | `aventra.my.id` (or the server IP) |
