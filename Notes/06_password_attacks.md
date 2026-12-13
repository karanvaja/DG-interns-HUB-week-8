# Password Attacks: Online vs Offline + Defenses

## Overview

- Password attacks target the **weakest link** in authentication — the human-chosen secret.
- Two broad categories:
  - **Online attacks** — guess credentials against a **live service** (SSH, FTP, HTTP login, RDP, SMB).
  - **Offline attacks** — crack **captured password hashes** without touching the live service.
- The **defenses are different** for each type:
  - Online → **lockout, rate limiting, MFA**.
  - Offline → **strong slow hashing, salting, protecting the hash store**.
- This document is conceptual and lab-oriented; only use these techniques on systems you own or are **authorized** to test.

---

## 1. Online Password Attacks (Hydra)

### 1.1 What They Are

- Guessing credentials against a **live, running service**.
- Each attempt is sent over the network and the service responds (success/failure).
- The attack is **limited by network speed, service response time, and defenses** (lockout, rate limiting, CAPTCHA).

### 1.2 Common Targets

| Service | Port | Tool Example |
|---------|------|--------------|
| SSH | 22 | `hydra -l user -P pass.txt ssh://<target>` |
| FTP | 21 | `hydra -l user -P pass.txt ftp://<target>` |
| HTTP (Basic/Form) | 80/443 | `hydra -l user -P pass.txt http-get://<target>` |
| RDP | 3389 | `hydra -l user -P pass.txt rdp://<target>` |
| SMB | 445 | `hydra -l user -P pass.txt smb://<target>` |
| MySQL | 3306 | `hydra -l root -P pass.txt mysql://<target>` |

### 1.3 Tool: Hydra

- **Purpose:** Fast network login cracker supporting many protocols.
- **Common options:**

| Option | Meaning |
|--------|---------|
| `-l <user>` | Single username |
| `-L <file>` | Username list |
| `-p <pass>` | Single password |
| `-P <file>` | Password list (e.g., `rockyou.txt`) |
| `-t <n>` | Parallel tasks (default 16; lower for stability) |
| `-f` | Stop after first valid credential |
| `-V` | Verbose (show each attempt) |
| `-s <port>` | Non-default port |
| `-o <file>` | Save output to file |

- **Example (authorized lab only):**
  ```bash
  hydra -l admin -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.101 -t 4 -f -V
  ```

### 1.4 Characteristics

- **Noisy** — generates many failed-login events on the target.
- **Slow** relative to offline attacks.
- **Detectable** via authentication logs, lockouts, and IDS.
- **Defeated by** account lockout, MFA, rate limiting, CAPTCHA, and IP reputation.

### 1.5 Detection Signals

- Spike in **failed logins** for one or many accounts.
- Logins from **unusual source IPs** or geographies.
- **Account lockouts** in a short window.
- Repeated attempts across **many usernames** (password spraying).

---

## 2. Offline Password Attacks (hashcat, John the Ripper)

### 2.1 What They Are

- Attacking **captured password hashes** — no interaction with the live service.
- The attacker obtains hashes (e.g., `/etc/shadow`, SAM database, application DB) and cracks them locally.
- **Speed depends on hashing algorithm and hardware** (GPU vs CPU).

### 2.2 Common Hash Types

| Hash Type | Where Found | Hashcat Mode |
|-----------|-------------|--------------|
| MD5 | Web apps, legacy systems | `0` |
| SHA-1 | Legacy systems | `100` |
| SHA-256 | Modern apps | `1400` |
| NTLM | Windows SAM | `1000` |
| NetNTLMv2 | Windows network captures | `5600` |
| bcrypt | Modern web apps | `3200` |
| SHA-512 crypt | Linux `/etc/shadow` | `1800` |
| Argon2 | Modern apps | `34000` (varies) |

### 2.3 Tools

#### Hashcat

- **GPU-accelerated** password cracker; extremely fast for fast hashes (MD5, NTLM).
- **Attack modes:**

| Mode | Name | Description |
|------|------|-------------|
| `0` | Straight (dictionary) | Try each word from a list |
| `1` | Combination | Combine words from two lists |
| `3` | Brute-force / Mask | Try all combinations of a character set |
| `6` | Hybrid (wordlist + mask) | Wordlist + appended characters |
| `7` | Hybrid (mask + wordlist) | Prepended characters + wordlist |
| `9` | Association | Rule-based association |

- **Example (lab only):**
  ```bash
  hashcat -m 1000 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt
  hashcat -m 1800 -a 3 hashes.txt ?a?a?a?a?a?a?a?a
  ```

#### John the Ripper (JtR)

- **CPU-focused** (with GPU support in some builds); good for many hash types.
- **Modes:** single, wordlist, incremental, rule-based.
- **Example (lab only):**
  ```bash
  john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
  john --format=NT hashes.txt
  ```

### 2.4 Characteristics

- **Fast** — billions of guesses per second for fast hashes on GPUs.
- **Silent on the target** — no logs on the victim service (the hash store is already stolen).
- **Defeated by** strong slow hashing (bcrypt, scrypt, Argon2), salting, and protecting the hash store.

### 2.5 Attack Modes (Conceptual)

| Mode | Description | Best Against |
|------|-------------|--------------|
| **Dictionary** | Try words from a list | Weak, common passwords |
| **Rule-based** | Apply mutations (capitalize, append digits) to dictionary words | Human-chosen passwords |
| **Brute-force / Mask** | Try all combinations of a character set | Short passwords |
| **Combinator** | Combine multiple wordlists | Multi-word passphrases |
| **Hybrid** | Wordlist + mask | Passwords with predictable suffixes |

---

## 3. Attack Type | Tool | Defense (Main Table)

| Attack Type | Tool | Defense |
|-------------|------|---------|
| Online password guessing (SSH/FTP/HTTP) | Hydra, Medusa, Ncrack | Account lockout / throttling, MFA, strong password policy, fail2ban, IP allowlists, CAPTCHA, monitoring |
| Online credential stuffing | Burp Intruder, Hydra, custom scripts | MFA, breached-password checks, device fingerprinting, rate limits, anomaly detection |
| Password spraying (few passwords, many users) | Hydra, Spray, CrackMapExec | Lockout thresholds, MFA, banned-password lists, impossible-travel detection |
| Offline hash cracking (dictionary) | hashcat, John the Ripper | Strong slow hashing (bcrypt/scrypt/Argon2), salting, protect hash stores, long passphrases |
| Offline hash cracking (brute/mask) | hashcat, John the Ripper | High-entropy passwords/passphrases, key stretching, hardware cost, MFA as backstop |
| Pass-the-hash / relay | Impacket, CrackMapExec | Disable NTLM where possible, tiered admin, Credential Guard, SMB signing, least privilege |
| Default/weak service credentials | Hydra, Nmap NSE `*-brute` | Change defaults, unique per-service credentials, secrets management, MFA |
| Hash capture via network (NTLMv2) | Responder, mitm6 | SMB signing, disable LLMNR/NBT-NS, EPA, LDAP signing, network segmentation |

---

## 4. Detailed Defenses

### 4.1 Defenses Against Online Attacks

| Defense | How It Works |
|---------|--------------|
| **Account lockout** | Lock account after N failed attempts (e.g., 5 in 10 min) |
| **Rate limiting / throttling** | Slow down repeated login attempts |
| **MFA** | Require a second factor — a stolen password alone is insufficient |
| **Strong password policy** | Minimum length, complexity, banned-password lists |
| **fail2ban / IPS** | Automatically block IPs after repeated failures |
| **CAPTCHA** | Blocks automated tools |
| **IP allowlists / geo-fencing** | Restrict where logins can originate |
| **Monitoring & alerting** | SIEM rules for failed-login spikes and lockouts |
| **Impossible-travel detection** | Flag logins from distant locations in a short time |

### 4.2 Defenses Against Offline Attacks

| Defense | How It Works |
|---------|--------------|
| **Strong slow hashing** | bcrypt, scrypt, Argon2 — intentionally slow, resistant to GPU cracking |
| **Salting** | Unique random salt per password — defeats rainbow tables and identical-hash detection |
| **Key stretching** | Iterate the hash many times to increase cost per guess |
| **Protect the hash store** | Strict file permissions, encryption at rest, least privilege, no backups in the clear |
| **Long passphrases** | Increase search space; length beats complexity |
| **MFA as backstop** | Even if a hash is cracked, MFA blocks login |
| **Password managers** | Generate and store high-entropy passwords |
| **Breached-password checks** | Reject passwords known to be in breaches |

### 4.3 Hash Algorithm Comparison

| Algorithm | Speed | GPU Resistance | Recommended? |
|-----------|-------|----------------|--------------|
| MD5 | Very fast | None | ❌ No |
| SHA-1 | Very fast | None | ❌ No |
| SHA-256 (plain) | Fast | Low | ⚠️ Only with salt + iterations |
| bcrypt | Slow | High | ✅ Yes |
| scrypt | Slow, memory-hard | Very high | ✅ Yes |
| Argon2id | Slow, memory-hard | Very high | ✅ Best practice |

---

## 5. Online vs Offline — Comparison Table

| Aspect | Online Attack | Offline Attack |
|--------|---------------|----------------|
| **Target** | Live service | Captured hash file |
| **Speed** | Slow (network-bound) | Fast (hardware-bound) |
| **Noise on target** | High (logs, lockouts) | None (target unaware) |
| **Detection** | Easy via auth logs | Impossible on target |
| **Defense focus** | Lockout, MFA, rate limiting | Strong hashing, salting, protect hashes |
| **Tools** | Hydra, Medusa, Ncrack | hashcat, John the Ripper |
| **Risk of lockout** | Yes | No |
| **Prerequisite** | Reachable service | Access to hash store |

---

## 6. Key Takeaways

- **Online** attacks are **slow and noisy** → **lockout + MFA** are strong defenses.
- **Offline** attacks are **fast and silent on the target** → **hashing algorithm and hash protection** are the defense.
- **MFA** defeats most password-only attacks even if the password is known.
- **Rate limiting + monitoring** turn online attacks into **detectable events**.
- **Length beats complexity** for password strength; use **password managers** and **breached-password checks**.
- **Hash choice matters**: use **bcrypt, scrypt, or Argon2id** — never MD5/SHA-1 for passwords.
- Only perform these attacks on systems you **own or are authorized to test**.