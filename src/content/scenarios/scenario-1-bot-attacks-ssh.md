---
title: "Scenario 1 — A Bot Finds Our Server"
description: "Follow a real brute-force attempt minute by minute: what it sees, what it tries, and exactly which layer stops it at each stage."
date: 2026-12-15
tags: [ssh, attack-replay, logs]
order: 1
---

This is a replay of what actually happens to an internet-facing VPS every day. We follow one attacker from first packet to final rejection, and name the defense that fires at each stage.

## T-minus 0:00 — Reconnaissance

A botnet scans a /24 range with masscan and finds `22/tcp` open on our IP. The first thing it learns from the SSH banner:

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13
```

**What this reveals:** the OS family and OpenSSH version — enough to look up known CVEs and pick a credential list.
**What it can't reveal:** our auth rules. The banner tells you the door exists, not whether the lock works.

## T+0:02 — First connections

The bot opens parallel connections and offers usernames: `root`, `admin`, `ubuntu`, `secops`, `deploy`, `git`, `test`.

**Before hardening:** the server responds with `Permission denied, please try again` for *password* auth. Every retry is a live chance to guess right. Default `MaxAuthTries 6` gives it six shots per connection, and it can reconnect endlessly.

**After hardening:** the pre-auth exchange dies immediately. With `PasswordAuthentication no`, the server never offers a password prompt:

```text
Permission denied (publickey).
```

The bot is now doing math it can't win: it would need a private key with no known vulnerability. Not "hard to brute-force" — **cryptographically impossible**.

## T+0:05 — The root attempt

`root` is the highest-value target, so bots try it first. With `PermitRootLogin no`, the server doesn't even evaluate the credential:

```bash
# from the server side, LogLevel VERBOSE
sshd[2411]: Failed publickey for root from 203.0.113.7 port 51444 ssh2
sshd[2411]: Connection closed by authenticating user root 203.0.113.7 port 51444 [preauth]
```

Note the two separate layers: `PermitRootLogin no` answers **who**, `PasswordAuthentication no` answers **how**. Even a bot holding a *valid stolen key for a regular user* can't get in as root.

## T+0:10 — Resource starvation check

A smarter bot pivots from guessing to exhausting: hundreds of concurrent connections hoping to hit `MaxStartups` limits and crowd out legitimate logins, or hoping OpenSSH is unpatched against a pre-auth RCE (e.g., CVE-2024-6387 regreSSHion).

**Our defenses:**
- `MaxAuthTries 3` — kills each connection after 3 failures
- `MaxSessions 4` — limits sessions per connection
- Unattended-upgrades keeps OpenSSH patched — the CVE window closes itself
- **Lesson 3 adds:** `ufw limit 22/tcp` rate-limits repeated connection attempts from one source IP

## T+0:30 — Detection: would we even know?

This is the question that separates hardening from theater. With `LogLevel VERBOSE`, every failed attempt lands in the journal:

```bash
journalctl -u ssh --since today | grep "Failed publickey" | wc -l
# 4,812
```

Four thousand eight hundred attempts *today* — all rejected, all logged. If we'd left `LogLevel INFO` (the default), we'd have only a vague sense of "some connection noise." VERBOSE is what turns the log from a diary into an intrusion-detection source.

## The scorecard

| Attack stage | Defense that fires | Result |
|---|---|---|
| Recon | Nothing hides port 22 — by design (we still need it) | Door found |
| Password guessing | `PasswordAuthentication no` | Prompt never offered |
| Root login | `PermitRootLogin no` | Account unreachable |
| Connection floods | `MaxAuthTries 3`, `MaxSessions 4`, (Lesson 3: UFW rate-limit) | Resource protected |
| Pre-auth exploits | Unattended-upgrades on OpenSSH | Window closed |
| Any success that slips through | No TCP/agent/X11 forwarding | Lateral movement blocked |

**The takeaway:** no single directive saved us. The win is the *stack* — each layer reduces the attacker's options until the only remaining move is a cryptographic one.
