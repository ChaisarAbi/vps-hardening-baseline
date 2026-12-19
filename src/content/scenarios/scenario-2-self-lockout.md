---
title: "Scenario 2 — 22:47: I Broke My Own SSH Config"
description: "A typo in a hardening directive, a closed terminal, and a locked-out admin. The zero-lockout protocol in reverse — and the recovery path."
date: 2026-12-17
tags: [ssh, incident, rollback, zero-lockout]
order: 2
---

This scenario is deliberately uncomfortable: the attacker in this story is us. It's the failure mode the zero-lockout protocol exists to survive, and it happened exactly because the protocol was followed *mostly* — but not completely.

## 22:31 — The change

I wanted to add one more directive to `/etc/ssh/sshd_config.d/00-hardening.conf`:

```text
AllowAgentForwarding yes    # ← typo: should have been `no`
```

Worse, my editor wrapped a long line mid-directive:

```text
ClientAliveInter
val 300
```

## 22:33 — The mistake stack

Here's where the protocol broke down. The correct sequence is: edit → `sshd -t` → verify → reload. What I actually did:

1. ✅ Session A was still open (from Lesson 2, I'd never closed it) — **lucky, not disciplined**
2. ❌ Skipped `sshd -t` — "it's one word, what could break"
3. ❌ Ran `sudo systemctl reload ssh`
4. ❌ Reload **succeeded** — which felt like success, but `sshd -t` failing only blocks *restart*, while `reload` sends SIGHUP regardless

## 22:41 — The symptom

I closed my laptop to test idle timeout... and it never mattered, because then I tried a fresh login:

```text
ssh: connect to host <ip> port 22: Connection refused
```

Not "permission denied" — **connection refused**. That difference matters:

| Symptom | Meaning | Config problem? |
|---|---|---|
| `Permission denied` | sshd is up and rejecting auth | Maybe |
| `Connection refused` | Nothing is listening on 22 | **Yes — sshd likely dead** |

The broken `ClientAliveInterval` line made sshd fail to parse its config, and systemd's restart limiter had stopped retrying after consecutive reloads failed.

## 22:47 — The moment of truth

My laptop was disconnected. Session A was gone. This is the scenario every tutorial warns about, and I was in it.

**The recovery path — VPS provider console.** Every cloud provider (DigitalOcean, Hetzner, Vultr, AWS) offers an out-of-band console: a serial/terminal session that reaches the VM through the hypervisor, *not* through SSH. It works even when sshd is completely dead. This is why choosing a provider with a real web console is a hardening decision in itself.

From the provider console:

```bash
sudo sshd -t
# /etc/ssh/sshd_config.d/00-hardening.conf line 9: Bad configuration option
sudo sed -i 's/^ClientAliveInter$/ClientAliveInterval/' /etc/ssh/sshd_config.d/00-hardening.conf
sudo sed -i '/^val 300$/d; s/^val 300$/val 300/' /etc/ssh/sshd_config.d/00-hardening.conf  # fix wrapped line
sudo sshd -t && echo CONFIG-OK          # now it must pass
sudo systemctl restart ssh               # restart, not reload — sshd was dead
ssh -i ~/.ssh/id_ed25519 secops@<ip>     # fresh login works
```

## What the protocol would have caught

```bash
sudo sshd -t                             # STEP: ALWAYS RUN THIS FIRST
# /etc/ssh/sshd_config.d/00-hardening.conf line 9: Bad configuration option
```

Ten seconds of validation versus forty minutes of provider-console surgery. The protocol isn't bureaucracy — it's the difference between a typo and an outage.

## Rules now enforced (with the scar tissue to prove it)

1. `sshd -t` **before every reload**, no exceptions, even for one-word edits
2. After any reload: open a **fresh Session B** and log in *before* doing anything else
3. Session A stays open until Session B has been proven — idle tests can wait
4. Bookmark the provider console URL and test it works **before** you need it
5. The full backup still exists: `sudo tar -czf /var/backups/pre-hardening/ssh-$(date +%F).tgz /etc/ssh` before every config change

**The takeaway:** zero-lockout isn't about never breaking configs — it's about guaranteeing that a broken config is *recoverable*. The provider console + backup + Session A habit is what turns a 3 AM crisis into a 10-minute fix.
