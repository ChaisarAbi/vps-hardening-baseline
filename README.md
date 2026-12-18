# VPS Hardening Baseline

Security baseline, hardening automation, and compliance evidence for an Ubuntu 24.04 production VPS.

## Scope
- Baseline inventory (before hardening)
- Lynis + OpenSCAP compliance scans
- Ansible baseline hardening role (Phase 1)
- Backup & restore validation
- Accepted risks documentation

## Structure
- `ansible/` — reproducible hardening playbooks
- `scripts/` — backup and verification helpers
- `reports/before/` — pre-hardening scan evidence
- `reports/after/` — post-hardening scan evidence
- `docs/` — design decisions and learning logs

## Status
Week 1 — Baseline collection in progress.
