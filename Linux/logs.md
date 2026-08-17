# DAY 4 — Logs + Authentication Evidence

## 1. Why logs matter
Logs record events happening on a Linux system.

In cybersecurity, logs help us determine:
- When something happened
- Which user was involved
- Where it came from
- What action was performed
- Whether it succeeded or failed

Main investigation fields:

**Timestamp → User → Source → Action → Result**

---

## 2. systemd and services

### systemd
systemd is the system and service manager in Linux.

### Service
A service is a background program managed by systemd that provides a function to the system or other processes.

### Process
A process is a running instance of a program.

Example:

```bash
systemctl status cron