# 01 — Linux Hardening

## Goal
Harden a fresh Linux VM and document security improvements.

## Environment
- OS: Ubuntu Server (VM)
- Access: SSH
- Notes: all work is done in a local lab

## Tasks
- [ ] Update system, remove unnecessary packages
- [ ] Create non-root user, disable root SSH login
- [ ] SSH key auth + basic hardening
- [ ] Enable firewall (ufw) with minimal rules
- [ ] Install and configure fail2ban
- [ ] Audit before/after (Lynis)
- [ ] Evidence: screenshots + logs

## Deliverables
- `report.md` (what changed + why)
- `commands.sh` (commands used)
- `screenshots/` (before/after)
