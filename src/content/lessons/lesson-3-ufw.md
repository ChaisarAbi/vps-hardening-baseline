---
title: "Lesson 3 — UFW Firewall"
description: "Default-deny inbound, allow-list the ports the server actually needs, and make the rules survive a reboot."
date: 2026-12-19
status: in-progress
tags: [ufw, firewall, networking, incident-response]
order: 3
---

## The problem

SSH is hardened, but every open port is still a door. Which doors does this server actually need — and how do we close the rest without cutting our own access?

## The mental model: two kinds of doors

| Service | Should it be reachable from the internet? | Why |
|---|---|---|
| sshd :22 | Yes (hardened) | We need remote admin |
| nginx :80/:443 | Yes | The webapp and this site live there |
| MySQL :3306 | **No** | Only the webapp talks to it — over loopback |
| Node/Python dev servers | No | Never intended for the outside |

A firewall's job isn't "block bad IPs" (they change daily) — it's **deny-by-default and allow-list by service**. An attacker can't exploit a port they can't reach.

## Planned approach

1. `sudo ufw default deny incoming` / `sudo ufw default allow outgoing`
2. Allow only what the server serves: 22 (hardened SSH), 80, 443
3. Rate-limit SSH (`ufw limit 22/tcp`) to slow brute-force attempts
4. Enable with `ufw enable` — **verify the rule for SSH exists first**, or we lock ourselves out
5. Verify: `uf status verbose` after a reboot

## Scenario walkthrough — the pre-enable ritual

`ufw enable` on a remote server is the scariest single command in this journey: a wrong ruleset takes effect *immediately*. So before it, we run the ritual:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw limit 22/tcp          # rate-limited SSH, not wide open
sudo ufw status numbered        # ← PROOF: rule #1 must allow 22/tcp
```

Only when the list shows SSH allowed do we:

```bash
sudo ufw enable
```

And — the Session-B habit from Lesson 2, ported to firewalls — immediately open a **fresh SSH session** to prove the path still works while the original one is still open.

## Scenario walkthrough — "it broke MySQL!"

After enabling, panic message: *"UFW blocked MySQL, the webapp is down!"* It isn't. Walk through it:

1. `ufw status` shows 3306 has **no rule** — with default-deny *incoming*, that means no external connections.
2. But the webapp connects to `127.0.0.1:3306` — **loopback traffic doesn't traverse the firewall**. Loopback is exempt; the app never notices.
3. Verify with evidence, not assumption: `sudo ss -tlnp | grep 3306` shows the listener, and the app's own health endpoint returns 200.

What default-deny *did* do: kill the internet's access to MySQL. That was the point — an unencrypted DB port on a public IP is one of the most-scanned services on the planet.

## Scenario walkthrough — locking in the right order (the lockout delta)

Compare two orderings of the same three commands:

```bash
# WRONG ORDER                          # RIGHT ORDER
ufw enable        ← deny all           ufw allow 22/tcp
ufw allow 22/tcp  ← never received —   ufw allow 80/tcp
                    connection already ufw allow 443/tcp
                    severed            ufw enable   ← SSH already permitted
```

`ufw enable` isn't queued; it's immediate. If SSH's allow rule comes after it, your terminal freezes mid-keystroke and only the provider console (see [Scenario 2](/scenarios/scenario-2-self-lockout)) gets you back in. Same commands, opposite outcomes — order *is* the safety protocol.

## Verification checklist

- ☐ `ufw status verbose` — exactly 3 inbound rules: 22 (limit), 80, 443
- ☐ Fresh SSH session works after enable
- ☐ `curl -I https://aventra.my.id` still returns 200 from outside
- ☐ `sudo reboot`, then re-check `ufw status` — rules persist (ufw is enabled at boot via systemd)
- ☐ `journalctl -k | grep -i ufw` shows blocked-connection logging (detection, like sshd's VERBOSE)

