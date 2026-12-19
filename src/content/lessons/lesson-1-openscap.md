---
title: "Lesson 1 — OpenSCAP Compliance Scanning"
description: "Automated compliance scanning against CIS Ubuntu 24.04 Level 1 Server, XML parsing, and Git evidence hygiene."
date: 2026-12-01
status: complete
tags: [openscap, compliance, cis, git]
order: 1
---

## The problem

You have a live VPS and want to harden it. But **how do you know what is insecure on your machine right now?** Reading every config file manually is error-prone; running random scripts from the internet is blind. A senior engineer uses standardized, automated compliance scanning — that is what OpenSCAP is.

## What is OpenSCAP?

> OpenSCAP is an automated checklist runner that checks your machine against a published security standard (CIS Ubuntu 24.04 Level 1 Server) and produces a report of what passes and what fails.

## The anatomy of a scan — 4 moving parts

| Exam concept | OpenSCAP concept | On our machine |
|---|---|---|
| The question bank | SCAP datastream | `compliance/ssg-ubuntu2404-ds.xml` (8.6 MB, from ComplianceAsCode) |
| The exam section | Profile | `cis_level1_server` |
| Your answers | Rule results | `pass` / `fail` / `notapplicable` / … |
| The score report | Results + HTML report | `oscap-results.xml`, `oscap-report.html` |

The datastream contains hundreds of rules — each with an OVAL definition (machine-checkable logic), a remediation snippet, severity, and references. A **profile** selects which rules apply to a given scenario; Level 1 is the realistic baseline for a live server.

The scan itself:

```bash
sudo oscap xccdf eval \
  --profile cis_level1_server \
  --results oscap-results.xml \
  --report oscap-report.html \
  compliance/ssg-ubuntu2404-ds.xml
```

## Result meanings

| Result | Meaning |
|---|---|
| `pass` | Your system satisfies the rule |
| `fail` | Your system violates the rule — candidate for hardening |
| `notapplicable` | The rule doesn't apply (e.g., GUI rule on a headless server) |
| `notselected` | Rule exists in the datastream but not in the profile |
| `notchecked` | Scanner couldn't verify (missing dependency, etc.) |

## Key lesson: notapplicable ≠ accepted risk

- **`notapplicable`** is a *scanner fact* — no human judgment involved.
- **Accepted risk** is a *human decision* — we reviewed a `fail`, decided the cost of fixing outweighs the risk, and documented it in `docs/02-hardening-design.md`.

## Git as a museum

- **Exhibits (commit):** evidence unique to your machine — scan results, summaries, config snapshots.
- **Raw materials (ignore):** public files anyone can re-download — the 8.6 MB datastream.
- **Secrets (never commit):** keys, tokens, `.env`, DB passwords.

This is why `compliance/` is gitignored but `reports/before/oscap-results.xml` is committed: the datastream is a reproducible public artifact, the results are *your* evidence.

## Baselines

- OpenSCAP fails: **130**
- Lynis hardening index: **61**

Realistic targets after hardening: ~60–80 OpenSCAP fails (rest documented as accepted risk) and Lynis index 75–85. We are not trying to hit zero.

## Scenario walkthrough — the first scan, narrated

You SSH in, upload the 8.6 MB datastream, and run the eval. Ten minutes later the terminal prints the summary and your stomach drops a little:

```text
Title    Ensure SSH root login is disabled.
Rule     xccdf_org.ssgproject.content_rule_sshd_disable_root_login
Result   fail

Title    Ensure TCP SYN Cookies is enabled.
Result   pass

Title    Ensure GDM login screen is disabled.
Result   notapplicable
```

First instinct: *130 fails = 130 broken things.* Wrong, and the report itself proves it. Working through it:

1. **`notapplicable` is free.** GDM rules target a graphical desktop; this server is headless. The scanner already knows that — those rows cost us nothing.
2. **`pass` is debt already paid.** SYN cookies, some sysctl entries — Ubuntu 24.04's defaults carry us partway.
3. **`fail` is the only number that matters** — and even those split three ways: fix / not-applicable-in-spirit / accepted risk (see [Scenario 3](/scenarios/scenario-3-scap-triage)).

The scan takes the panic out of hardening: 130 stops being "everything is broken" and becomes "roughly 60–80 real fixes, in priority order."

## Scenario walkthrough — the interviewer version

> **"You scanned your server and got 130 failures. What did you do?"**

Weak answer: "Started fixing them."

The answer this lesson teaches:

1. **Profile choice:** CIS Level 1 *Server* on purpose — Level 2 would flag rules that don't survive a live web host, and workstation profiles are irrelevant.
2. **Triage, not fixing:** each fail goes into fix / not-applicable-in-spirit / accepted-risk, with the reasoning documented.
3. **Evidence discipline:** the raw results XML and HTML report are committed — that *specific* Day-1 snapshot is the proof and the baseline. The 8.6 MB datastream is gitignored: anyone can re-download it; no one can re-scan your yesterday.
4. **A target, not zero:** 60–80 fails by design, because "zero fails" on a real server means breaking real things or lying on the report.

