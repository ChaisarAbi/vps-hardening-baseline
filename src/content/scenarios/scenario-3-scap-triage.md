---
title: "Scenario 3 — The 130 Fails That Weren't All Real"
description: "Reading an OpenSCAP report like an engineer: three 'fails' that need three completely different responses — a fix, a design change, and a documented decision."
date: 2026-12-18
tags: [openscap, compliance, accepted-risk, triage]
order: 3
---

The Day 1 scan came back: **130 failures**. A junior reaction is panic or, worse, "let's fix all of them." Neither is engineering. This is the triage pass over three representative fails, showing that a compliance report is a *conversation starter*, not a to-do list.

## Fail #1 — `Ensure SSH root login is disabled` (Severity: high)

**Scanner evidence:** the rule's OVAL check read `sshd_config` drop-ins and found no effective `PermitRootLogin no`.

**Response: fix it.** Straightforward, high severity, matches a real threat (Scenario 1: bots try `root` first). The fix already happened in Lesson 2. Verification isn't "I edited the file" — it's:

```bash
sudo sshd -T | grep permitrootlogin
permitrootlogin no          # ← the truth, not the file
```

**Category: fix.** Real risk, cheap remediation, verifiable.

## Fail #2 — `Ensure password creation retry is limited` (Severity: low)

**Scanner evidence:** PAM wants `pam_pwquality` retry=3; our server had a different value.

**Response: check if the rule's threat model matches our machine.** This rule assumes an interactive multi-user system where humans pick passwords. Our server now has **password auth disabled entirely** — there are no passwords to govern. The brute-force threat is already dead upstream.

**Category: notapplicable-in-spirit.** Here's the honest nuance Lesson 1 drilled: the *scanner* may still record `fail` because the PAM check is technically unmet, and that's fine — the scanner reports the rule, not our risk model. We don't force the fix to make a dashboard green when the attack path it guards is already closed.

## Fail #3 — `Ensure auditing for processes that start prior to auditd` (Severity: medium)

**Scanner evidence:** early-boot process auditing (auditd + grub `audit=1`) not enabled.

**Response: this one needed a real decision.** Enabling it means editing GRUB config and rebooting — on the **same VPS hosting a live web app**. Reboot risk: webapp downtime, and if the kernel args are wrong, a boot failure on a machine we can only reach via provider console.

Options considered:

| Option | Effect | Cost |
|---|---|---|
| Fix now | Closes medium-severity audit gap | Reboot of production host, boot risk |
| Fix during maintenance window | Same, but planned | Requires scheduling + backup |
| Accept risk, document | Audit gap remains (it's *detection*, not prevention) | Zero downtime |

**The decision:** schedule it for the next maintenance window alongside the Lesson 3 UFW enable (which also deserves a supervised session with console access). Until then it's documented in `docs/02-hardening-design.md`:

```markdown
## Accepted risk: auditd early-boot audit (CIS 4.1.x)
- Date: 2026-12-18
- Rule: Ensure auditing for processes that start prior to auditd
- Why: requires GRUB change + reboot on production web host
- Mitigation: sshd LogLevel VERBOSE active; unattended-upgrades active;
  fail-risk limited to detection latency, not prevention
- Review: next maintenance window (with UFW enable)
- Accepted by: secops
```

**Category: accepted risk — a human decision, with reasoning, date, and review trigger.**

## The pattern

| Fail | Category | Why |
|---|---|---|
| Root login | **Fix** | Real threat, cheap, verifiable with `sshd -T` |
| PAM retry | **Not applicable in spirit** | Threat path already closed upstream |
| Early-boot audit | **Accepted risk** | Real but detection-only; fix cost = production reboot |

130 fails sorted into these three buckets shrinks to roughly: **~60–80 fixable**, a handful of true `notapplicable`, and a dozen deliberate accepted risks. That matches the target we set in Lesson 1 — and every "accepted" line has a review date, because an accepted risk without a review trigger is just a postponed failure.
