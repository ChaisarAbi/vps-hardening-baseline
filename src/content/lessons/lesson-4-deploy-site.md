---
title: "Lesson 4 — Deploying the Documentation Site (Live Session)"
description: "From empty domain to a live, hardened, auto-deploying website on the same VPS it documents — including every error we hit and how each was diagnosed."
date: 2026-12-20
status: complete
tags: [astro, nginx, certbot, github-actions, deployment, incident-response]
order: 4
---

## What this session was

Previous lessons hardened the server. This session put a **product on it**: the documentation
website for this very journey, live at **https://aventra.my.id**, deployed automatically from
GitHub on every push. Unlike Lessons 1–3 (planned from a curriculum), this was a live working
session — five real failures, five real diagnoses, and a working pipeline at the end. That's
why it's documented error-first.

## What we built

```text
GitHub repo (ChaisarAbi/Journey)
  └─ push to main
      └─ GitHub Actions: npm ci → astro build → rsync dist/ to VPS
          └─ /var/www/aventra (deploy:www-data)
              └─ nginx :443 (TLS via certbot, security headers on)
                  └─ https://aventra.my.id
```

- **Static Astro site** — Markdown lessons/scenarios compile to plain HTML. No PHP, no
  database, no runtime: the attack surface is "nginx serving files."
- **Dedicated deploy path** — rsync writes only to `/var/www/aventra` as a non-root
  `deploy` user with its own SSH keypair. A leaked deploy key cannot touch the webapp.
- **Shared doors, name-based routing** — 80/443 stay open once; nginx picks the vhost by
  `server_name`. No new firewall holes for the new site.
- **Security headers shipped in the vhost** — CSP, `X-Frame-Options DENY`, nosniff,
  `Referrer-Policy` — verified live with `curl -sI`.
