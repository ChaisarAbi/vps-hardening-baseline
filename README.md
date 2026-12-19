# aventra.my.id — Linux Server Hardening Learning Journey

Static documentation site (Astro) for a live-VPS hardening journey, deployed to the same
VPS it documents. Built with evidence: OpenSCAP/Lynis baselines, before/after numbers,
zero-lockout rollouts.

## Pages

- `/` — home + latest lessons
- `/lessons` — lesson index (Markdown in `src/content/lessons/`)
- `/progress` — OpenSCAP fails (130 → target 60–80) and Lynis index (61 → 75–85)
- `/about` — methodology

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
| `VPS_USER` | deploy user (not root) |

Server side, run once as root/sudo:

```bash
sudo mkdir -p /var/www/aventra
sudo useradd -m -s /bin/bash deploy          # or reuse an existing non-root user
sudo chown -R deploy:deploy /var/www/aventra
# install deploy key in ~deploy/.ssh/authorized_keys
sudo cp deploy/nginx-aventra.conf /etc/nginx/sites-available/aventra
sudo ln -s /etc/nginx/sites-available/aventra /etc/nginx/sites-enabled/
sudo certbot --nginx -d aventra.my.id
sudo nginx -t && sudo systemctl reload nginx
```

DNS: point an `A`/`AAAA` record for `aventra.my.id` at the VPS IP.

## Adding a lesson

Create `src/content/lessons/lesson-N-slug.md` with frontmatter (`title`, `description`,
`date`, `status`, `tags`, `order`) — the site rebuilds on push.
