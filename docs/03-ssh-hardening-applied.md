# SSH Hardening Applied — Week 1 Day 2

## What changed
Created `/etc/ssh/sshd_config.d/00-hardening.conf`:

    PermitRootLogin no
    PasswordAuthentication no
    PubkeyAuthentication yes
    MaxAuthTries 3
    MaxSessions 4
    X11Forwarding no
    AllowTcpForwarding no
    AllowAgentForwarding no
    LogLevel VERBOSE
    ClientAliveInterval 300
    ClientAliveCountMax 12
    PermitEmptyPasswords no

## Verification (before/after)

| Test | Before | After |
|------|--------|-------|
| ssh root@VPS | succeeded | Permission denied (publickey) |
| ssh secops@VPS (password) | succeeded | Permission denied (publickey) |
| ssh -i <key> secops@VPS | succeeded | succeeded |
| sudo whoami as secops | root | root |

## Notes
- `sshd_config` uses `Include /etc/ssh/sshd_config.d/*.conf` at top
- SSH config: first match wins → `00-hardening.conf` loads before cloud-init files
- Used `systemctl reload ssh` (not restart) to preserve active sessions
- Rollback: delete `00-hardening.conf` and reload ssh
