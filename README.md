# Linux-server-hardening
Ubuntu Server security hardening: firewall, fail2ban, SSH keys. Lynis score 56 to 77
# Ubuntu Server Hardening

Hardened a fresh Ubuntu Server 26.04 install and measured the result with the Lynis security audit.

## Result

| | Hardening index |
|---|---|
| Before | 56 |
| After | **77** |

## What I did

1. **Updated all packages** to fix known vulnerabilities
2. **Firewall (UFW):** deny all incoming traffic by default, allow only SSH
3. **fail2ban:** bans an address for 1 hour after 5 failed logins
4. **SSH hardening:** root login off, limited login attempts and sessions, forwarding disabled, verbose logging
5. **SSH key authentication** and password login disabled
6. **Extra hardening:** auditd, process accounting, rkhunter malware scanner, login banners, stricter default umask, kernel network settings (sysctl)

## Tools
Ubuntu Server 26.04, UFW, fail2ban, OpenSSH, Lynis, auditd, rkhunter, VirtualBox

## What I'd do next
Separate partitions for /home and /var, disk encryption, remote log forwarding, GRUB password.
