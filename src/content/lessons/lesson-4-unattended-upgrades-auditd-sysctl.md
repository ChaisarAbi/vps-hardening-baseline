---
title: "Lesson 4 — Unattended-Upgrades, Auditd & Sysctl"
description: "Automatic security patching, system-call auditing, and kernel hardening via sysctl — closing the patching and detection gaps from the CIS scan."
date: 2027-01-05
status: planned
tags: [unattended-upgrades, auditd, sysctl, cis]
order: 4
---

## Scope (from the CIS scan triage)

- **unattended-upgrades** — closes the patching gap flagged in Scenario 1 (pre-auth OpenSSH CVEs like regreSSHion die by patching, not config)
- **auditd** — including the early-boot auditing rule triaged as accepted risk in Scenario 3, scheduled for the maintenance window
- **sysctl** — kernel network hardening (SYN cookies, anti-spoofing, etc.) — the pass/fail review of what Ubuntu 24.04 defaults already give us

*To be written after execution.*
