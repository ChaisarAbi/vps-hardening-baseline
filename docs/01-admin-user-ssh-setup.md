# Step 1: Dedicated Admin User & SSH Key Authentication

## Summary
- Created non-root admin user `secops` with `sudo` privileges.
- Generated Ed25519 SSH key pair on Windows workstation.
- Installed public key to `/home/secops/.ssh/authorized_keys` (`chmod 600`).
- Verified passwordless SSH login and `sudo whoami` -> root.

## Key Concepts
- `adduser` vs `useradd`
- `.ssh` must be `700`, `authorized_keys` must be `600`
- Never run daily admin work as `root`
- Keep existing root `authorized_keys` / GitHub Actions keys intact until audited

## Lesson Learned
- Match shell syntax to environment: Ubuntu Bash (`$HOME`, `cat`) vs Windows CMD (`%USERPROFILE%`, `type`) vs PowerShell (`$env:USERPROFILE`, `Get-Content`).
