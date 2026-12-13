# Linux Privilege Escalation Concepts

## Overview

- **Privilege escalation** is the process of moving from a lower-privileged account (e.g., a normal user or `www-data`) to a higher-privileged one (e.g., `root`).
- It is a **post-exploitation** step: you already have a foothold and want to expand control.
- This document covers **concepts only** — *why* misconfigurations are dangerous — so they can be **found in audits and fixed**. No exploitation steps are provided.
- Common escalation paths on Linux:
  - **SUID / SGID binaries**
  - **Sudo misconfiguration**
  - **Cron jobs**
  - (Also: kernel exploits, weak file permissions, exposed credentials, PATH hijacking, capabilities — touched on briefly.)

---

## 1. SUID / SGID Binaries

### 1.1 What They Are

- **SUID (Set User ID):** a file permission bit that makes a program run with the **owner's** privileges, not the caller's. If owned by `root`, it runs as `root`.
- **SGID (Set Group ID):** the program runs with the **group's** privileges of the file owner.
- Represented in `ls -l` output as:
  - SUID: `-rwsr-xr-x` (the `s` in the owner execute position)
  - SGID: `-rwxr-sr-x` (the `s` in the group execute position)
- Numeric permission examples:
  - `4755` = SUID + `rwxr-xr-x`
  - `2755` = SGID + `rwxr-xr-x`

### 1.2 Why They Are Risky

- A SUID-root binary runs as **root** no matter who executes it.
- If the binary:
  - allows **shell escapes** (e.g., `vi`, `less`, `find`, `awk`),
  - reads/writes **arbitrary files** (e.g., `cp`, `mv`, `tar`),
  - loads **shared libraries** from writable paths,
  - or has a **buffer overflow / logic flaw**,
  then a low-privileged user can obtain **root-level actions**.

### 1.3 Conceptual Check (Audit Perspective)

- Enumerate SUID binaries:
  ```bash
  find / -perm -4000 -type f 2>/dev/null
  ```
- Enumerate SGID binaries:
  ```bash
  find / -perm -2000 -type f 2>/dev/null
  ```
- Compare the list against **known-safe defaults** for the OS/distro.
- Cross-reference unusual binaries with **GTFOBins** (a public list of binaries that can be abused for escalation when SUID/sudo is misconfigured).
- Look for SUID binaries in **world-writable or user-writable directories** (a red flag).

### 1.4 Defense

- **Remove** unnecessary SUID/SGID bits: `chmod u-s <file>`.
- Mount user-writable filesystems with **`nosuid`**.
- **Audit** SUID binaries regularly and alert on new ones (file integrity monitoring).
- Prefer **least privilege** — most tools do not need SUID.
- Keep packages patched (SUID exploits often rely on outdated binaries).

---

## 2. Sudo Misconfiguration

### 2.1 What It Is

- **`sudo`** allows a permitted user to execute a command as another user (often `root`), as defined in **`/etc/sudoers`** and `/etc/sudoers.d/`.
- Rules can allow **specific commands**, **specific arguments**, or **everything** (`ALL`).
- Options like `NOPASSWD:` allow execution **without a password**.

### 2.2 Why It Is Risky

Misconfigured sudo rules can give a low-privileged user a path to root:

| Misconfiguration | Why It's Dangerous |
|------------------|--------------------|
| `NOPASSWD: ALL` | No password barrier at all — full root access |
| Allowing **editors** (`vi`, `nano`, `vim`) | Editors can spawn a shell (`:!sh`) |
| Allowing **interpreters** (`python`, `perl`, `ruby`) | Can execute arbitrary code as root |
| Allowing **pagers** (`less`, `more`) | Shell escape via `!sh` |
| Allowing **file tools** (`cp`, `mv`, `tar`, `find`) | Can read/write protected files or execute commands |
| **Wildcard abuse** in command paths | Attacker can place a malicious file matching the wildcard |
| Allowing **environment variables** (`LD_PRELOAD`, `PYTHONPATH`) | Library/code injection into a root process |
| **Relative paths** in sudoers | PATH hijacking |

### 2.3 Conceptual Check (Audit Perspective)

- Review what the current user can run:
  ```bash
  sudo -l
  ```
- For each allowed command, check whether it can:
  - spawn a shell,
  - read/write arbitrary files,
  - load code from user-controlled paths.
- Cross-reference with **GTFOBins** (sudo section).
- Review `/etc/sudoers` and `/etc/sudoers.d/*` directly (as root/auditor) for overly broad rules.

### 2.4 Defense

- **Principle of least privilege** — allow only specific commands and arguments.
- Avoid `NOPASSWD` unless strictly required.
- Never allow **editors, pagers, interpreters, or file tools** as root without tight restrictions.
- Avoid **wildcards** in sudoers rules; use explicit paths.
- Restrict **environment variables** (`env_reset`, `secure_path`).
- **Log and alert** on sudo usage (`/var/log/auth.log`, `journalctl`, auditd).
- **Review sudoers** regularly and after any change.

---

## 3. Cron Jobs

### 3.1 What They Are

- **`cron`** is the Linux scheduler that runs commands/scripts at defined times or intervals.
- Defined in:
  - **System crontabs:** `/etc/crontab`, `/etc/cron.d/`, `/etc/cron.hourly/`, `/etc/cron.daily/`, etc.
  - **User crontabs:** managed with `crontab -e`, stored in `/var/spool/cron/` (or `/var/spool/cron/crontabs/`).
- Jobs can run as **root** (system cron) or as a specific user.

### 3.2 Why They Are Risky

Cron jobs often run as **root** and execute **scripts**. If the script or its environment is writable by a low-privileged user, that user can influence what root executes.

| Misconfiguration | Why It's Dangerous |
|------------------|--------------------|
| Script in a **world-writable** directory | Any user can modify the script root will run |
| **Relative paths** in the script | Attacker can place a malicious binary earlier in `PATH` |
| **Wildcards** in cron commands (e.g., `tar *`) | Attacker can create files whose names are interpreted as options (argument injection) |
| **Writable directory** used by the cron script | Attacker can replace a file the script calls |
| **Missing quotes** on variables | Word splitting / command injection |
| **Writable PATH** directories used by root cron | PATH hijacking |
| **Weak permissions** on `/etc/cron.*` or `/var/spool/cron` | Tampering with scheduled tasks |

### 3.3 Conceptual Check (Audit Perspective)

- List system cron jobs:
  ```bash
  cat /etc/crontab
  ls -la /etc/cron.* /etc/cron.d/
  ```
- List user cron jobs:
  ```bash
  crontab -l
  ```
- For each referenced **script or binary**, check:
  - **ownership** (should be root),
  - **permissions** (should not be world-writable),
  - **directory permissions**,
  - **absolute vs relative paths**,
  - **wildcard usage**.
- Check for **writable directories** used by root-run scripts.

### 3.4 Defense

- **Strict file permissions** — root-owned, not world-writable (`chmod 755` or stricter).
- Use **absolute paths** in scripts and crontabs.
- **Avoid wildcards**; use explicit file lists or safe patterns.
- Run cron jobs as a **dedicated, least-privileged user** where possible.
- Use **`flock`** / locking to prevent overlap and race conditions.
- **Monitor** changes to crontabs and cron scripts (auditd, file integrity monitoring).
- Restrict who can edit `/etc/cron.*` and `/var/spool/cron`.

---

## 4. Related Concepts (Brief)

| Concept | Why It Matters |
|---------|----------------|
| **Kernel exploits** | Outdated kernels can have local privesc vulnerabilities; patch management is key. |
| **World-writable files/dirs** | Can be modified by any user; often lead to code injection. |
| **Exposed credentials** | Passwords/keys in config files, history, or environment variables. |
| **PATH hijacking** | A script calls a command without a full path; attacker places a malicious binary earlier in `PATH`. |
| **Linux capabilities** | Fine-grained privileges (e.g., `cap_setuid`) can be as powerful as root if misassigned. |
| **Weak file permissions on `/etc/passwd`, `/etc/shadow`** | Direct credential or account manipulation. |
| **SSH keys with weak permissions** | Unauthorized access via stolen keys. |
| **Services running as root** | A vulnerability in the service gives root. |

---

## 5. Defense Themes (Summary)

| Theme | Action |
|-------|--------|
| **Least privilege** | Users, services, and files should have only the permissions they need. |
| **Regular auditing** | Review SUID/SGID, sudoers, cron, capabilities, and file permissions on a schedule. |
| **Monitoring** | Use auditd and file integrity monitoring (AIDE, Tripwire) on privileged paths. |
| **Patch management** | Keep the kernel and userland patched to remove known local privesc bugs. |
| **Configuration hardening** | Apply CIS Benchmarks / DISA STIGs; remove unnecessary SUID bits; tighten sudoers. |
| **Change control** | Alert on new SUID binaries, new cron jobs, and sudoers changes. |
| **Credential hygiene** | No secrets in world-readable files; rotate keys; use a vault. |

---

## 6. Conceptual Audit Checklist

- [ ] SUID/SGID binaries enumerated and compared to a known-good baseline.
- [ ] No SUID binaries in world-writable or user-writable directories.
- [ ] `sudo -l` reviewed; no overly broad or shell-escape-capable rules.
- [ ] `/etc/sudoers` and `/etc/sudoers.d/*` reviewed for `NOPASSWD`, wildcards, and interpreters.
- [ ] System and user cron jobs reviewed for writable scripts and relative paths.
- [ ] Cron scripts are root-owned and not world-writable.
- [ ] No wildcards in root-run cron commands.
- [ ] Kernel and packages up to date.
- [ ] No world-writable files in sensitive directories.
- [ ] Linux capabilities reviewed for risky assignments.
- [ ] Monitoring and alerting in place for privileged file changes.

---

## 7. Key Takeaways

- **SUID/SGID** binaries run with elevated privileges — any flaw becomes a privesc path.
- **Sudo misconfigurations** (broad rules, `NOPASSWD`, interpreters/editors) are one of the most common Linux privesc causes.
- **Cron jobs** run as root and execute scripts — writable scripts, relative paths, and wildcards are the danger.
- The defense is **least privilege + auditing + monitoring + patching**.
- Understanding the *concept* lets auditors find these issues **before** an attacker does.