---
title: "Lesson 2 — SSH Hardening"
description: "SSH config precedence, a zero-lockout rollout, and closing every door a brute-force bot would love."
date: 2026-12-10
status: complete
tags: [ssh, hardening, systemd, zero-lockout]
order: 2
---

## The problem

Our VPS is reachable from the entire internet on port 22. Every bot knows the IP exists and tries `root`, `admin`, `ubuntu`, `secops` with common passwords — and by default the server accepts password logins and root logins. The goal: **make SSH usable for us, useless to attackers.**

## Config layering — why the file is named `00-hardening.conf`

Ubuntu 24.04's `/etc/ssh/sshd_config` contains:

```text
Include /etc/ssh/sshd_config.d/*.conf
```

Drop-ins load **alphabetically** and SSH applies **first match wins**. Since `50-cloud-init.conf` and `60-cloudimg-settings.conf` already exist, our file must load before them:

```text
00-hardening.conf → 50-cloud-init.conf → 60-cloudimg-settings.conf → sshd_config
```

A `99-hardening.conf` would load last and be *silently* overridden by cloud-init defaults.

## What we changed

```text
# /etc/ssh/sshd_config.d/00-hardening.conf
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
MaxSessions 4
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
ClientAliveInterval 300
ClientAliveCountMax 12
LogLevel VERBOSE
```

Idle timeout math: 300 s × 12 missed keepalives = **60 minutes** max idle.

## Files vs. truth

The config files are what humans wrote. `sshd -T` shows what SSH *actually* enforces. (It needs `sudo` because `50-cloud-init.conf` is root-owned mode 600 — sshd refuses to print the effective config if it can't read all sources.)

## The zero-lockout rollout

1. Understand config precedence (Include at the top + first match wins)
2. Back up before changing: `/etc/ssh` tar + snapshot
3. Validate syntax before reload: `sshd -t`
4. Verify the effective config: `sshd -T`
5. Apply with `reload`, not `restart` — reload sends SIGHUP and keeps existing sessions alive
6. Keep one session open (Session A), test login in another (Session B)
7. Disable root and password auth **only after** verifying key login works
8. Close lateral-movement surfaces (`AllowTcpForwarding`, `AllowAgentForwarding`, `X11Forwarding`)
9. Set the idle timeout
10. Raise `LogLevel` to `VERBOSE` for detection
11. Prove it: before/after config snapshots + login test matrix, committed to Git

## Self-check answers (the interview-ready versions)

- **`PasswordAuthentication no`** controls *how* anyone authenticates (keys only). **`PermitRootLogin no`** controls *who* can authenticate (root blocked even with a valid key).
- Disabling `AllowTcpForwarding` is safe because the web app talks to MySQL directly over `127.0.0.1:3306` — not through an SSH tunnel.
- `Permission denied (publickey)` proves password auth is off: bots are rejected without even getting a password prompt.
- Rollback: `sudo rm /etc/ssh/sshd_config.d/00-hardening.conf && sudo systemctl reload ssh` (full pre-hardening backup in `/var/backups/pre-hardening/ssh/`).

Next up: **Lesson 3 — UFW Firewall.**

## Scenario walkthrough — "just add one line" (the config-precedence trap)

Weeks later you decide to re-enable TCP forwarding for a one-off database tunnel. You edit `00-hardening.conf`, set `AllowTcpForwarding yes`, reload — and the tunnel still fails. Why?

```bash
sudo sshd -T | grep allowtcpforwarding
allowtcpforwarding no
```

The effective config says `no` even though "your" file says `yes` — because you edited the file you *remembered*, not the one that *wins*. If a second drop-in had also set this directive and sorted earlier alphabetically, first-match-wins silently overrides you. This is exactly why `00-` exists and why the only source of truth is `sshd -T`, never the file.

## Scenario walkthrough — proving password auth is dead (in 30 seconds)

An interviewer asks: "How do you *know* password logins are off — did you just read the config?" Prove it live:

```bash
$ ssh -o PreferredAuthentications=password secops@<server-ip>
Permission denied (publickey).
```

That one line carries three proofs:

1. The server offered **no password prompt at all** — auth methods are negotiated by the server, and `publickey` is the only one advertised.
2. The rejection happens **pre-guessing**: there is no password to brute-force, so the bot math from Scenario 1 collapses.
3. It's server-side enforcement, not client settings — the client *asked* for password auth and the server refused.

Compare with the pre-hardening behavior, which prompted `secops@<ip>'s password:` — that prompt was the attack surface.

## Scenario walkthrough — which directive breaks the web app?

A teammate reports "SSH hardening broke the site." Which directive could actually do that? Walk the list:

| Directive | Could it break the webapp? | Why |
|---|---|---|
| `PermitRootLogin no` | No | Webapp doesn't run as root via SSH |
| `PasswordAuthentication no` | Only if a cron/CI script *SSH'd in with a password* | Keys still work |
| `AllowTcpForwarding no` | **The suspicious one** — unless something tunneled through SSH | App→MySQL is loopback, not a tunnel |
| `ClientAliveInterval 300` | Long-running SSH sessions idle-killed after 60 min | rsync/CI sessions should use keys + keepalive |

The loopback fact (Scenario 4 draws the diagram) is what acquits `AllowTcpForwarding`: the webapp reaches MySQL at `127.0.0.1:3306` directly — no SSH tunnel exists to break. "Hardening broke it" is a hypothesis; `sshd -T` + process tracing is an investigation.

