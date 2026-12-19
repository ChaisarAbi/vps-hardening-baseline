---
title: "Scenario 4 — Deploying This Very Site (Without Breaking the Webapp)"
description: "The recursive scenario: putting aventra.my.id on the same VPS it documents. Shared ports, one Nginx, two vhosts, and the full go-live checklist."
date: 2026-12-19
tags: [nginx, deployment, dns, tls, ufw]
order: 4
---

This site is hosted on the same server it documents, alongside an existing web app that already serves traffic. That makes deployment a real hardening scenario: one IP, one Nginx, two hostnames, and no margin for breaking the thing that's already working.

## The setup

```text
                     ┌──────────────── VPS ─────────────────┐
Internet ──:443────► │ nginx                                │
                     │  ├─ aventra.my.id    → /var/www/aventra  (static)
                     │  └─ app.aventra.my.id → existing webapp  (proxy/app)
                     │ sshd :22   mysql :3306 (loopback only)│
                     └───────────────────────────────────────┘
```

Key insight: **port 80/443 don't care about domains — SNI and the Host header do.** Nginx terminates TLS and picks the `server` block by hostname, so both sites share the same port safely. No new listening ports needed.

## Step 1 — DNS first, low risk

Add an `A`/`AAAA` record for `aventra.my.id` → VPS IP before touching the server. Propagation delay is a feature: do DNS while building. The existing webapp keeps its hostname, so nothing changes for it.

## Step 2 — Ship with zero privileges to prod

The site is static: `npm run build` → upload `dist/`. The deploy path must not touch the webapp:

```bash
# VPS: dedicated directory, dedicated (non-root) deploy user
sudo mkdir -p /var/www/aventra
sudo useradd -m -s /usr/sbin/nologin deploy 2>/dev/null || true
sudo chown -R deploy:www-data /var/www/aventra
```

GitHub Actions then rsyncs `dist/` into that directory using a scoped SSH key — never the admin key, never root. **Blast radius of a leaked deploy key: this static directory only.**

## Step 3 — Nginx vhost, the cooperative way

The `deploy/nginx-aventra.conf` in this repo is a new `server` block; it never edits the existing webapp's config. Before enabling:

```bash
sudo nginx -t                              # syntax check — the sshd -t of nginx
sudo systemctl reload nginx                # reload, not restart: webapp keeps serving
```

Same philosophy as SSH: validate before applying, reload to keep live sessions, and the already-working site is never a test subject.

## Step 4 — TLS the right order

```bash
sudo certbot --nginx -d aventra.my.id --redirect
```

Certbot edits only the vhost matching that `server_name`, obtains a cert for that hostname, and adds the 80→443 redirect. The webapp's certificate is untouched. Then verify with the same evidence-first habit used for SSH:

```bash
curl -sI https://aventra.my.id | grep -iE 'strict-transport|content-security|x-frame'
```

## Step 5 — Firewall: what changed?

Nothing, and that's the point. UFW (Lesson 3) already plans to allow `80,443` — the site rides those doors. And MySQL stays loopback-only, so this site — like the webapp — talks to the database through the app, never through an exposed port:

```bash
sudo ufw status verbose
# 22/tcp  LIMIT   (ssh)
# 80/tcp  ALLOW   (nginx)      ← serves both hostnames
# 443/tcp ALLOW   (nginx)      ← serves both hostnames
# 3306    DENY    (not even listed — loopback only)
```

## Hardening the site itself (the on-brand part)

The vhost ships with the headers a static site should always send:

```text
Content-Security-Policy: default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

Plus: dotfiles denied (`location ~ /\.(?!well-known) { deny all; }`), no PHP/CGI runtimes exist to exploit, and `try_files ... =404` means unknown paths fail closed. The attack surface is: *Nginx serving files*. That's it.

## The go-live checklist (the whole scenario in 10 lines)

1. ☐ DNS A/AAAA record for `aventra.my.id` → VPS IP
2. ☐ `/var/www/aventra` owned by `deploy`, not root
3. ☐ Deploy key scoped, non-root, in GitHub secrets
4. ☐ `nginx -t` passes **before** any reload
5. ☐ `reload` (not restart) — webapp unaffected
6. ☐ `curl -I http://aventra.my.id` → 200 before certbot
7. ☐ `certbot --nginx -d aventra.my.id --redirect`
8. ☐ Security headers verified with `curl -sI`
9. ☐ Fresh `curl` from a second network (Session-B habit, applied to HTTP)
10. ☐ `ufw status` shows no new open ports

**The takeaway:** deploying a second site on a shared host is a hardening exercise in miniature — shared doors managed by name-based routing, privileged access reduced to a scoped deploy key, and every change validated before it touches the thing that's already live.
