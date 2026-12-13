# MITRE ATT&CK Mapping (Capstone Attack Chain → Detections)

## Overview

- **MITRE ATT&CK** is a globally recognized knowledge base of **adversary tactics and techniques** based on real-world observations.
- It provides a **common language** between red teams (who attack) and blue teams (who defend).
- Every step in a penetration test or capstone can be mapped to an **ATT&CK technique**.
- Mapping enables:
  - **Coverage measurement** — which techniques are detected?
  - **Threat-informed defense** — prioritize defenses against real threats.
  - **Comparable reporting** — findings are consistent across engagements.
  - **Gap analysis** — where are the blind spots?

---

## 1. ATT&CK Structure

### 1.1 Tactics (The "Why")

Tactics represent the **adversary's goal** at each stage of an attack. There are **14 enterprise tactics**:

| # | Tactic | Goal |
|---|--------|------|
| 1 | **Reconnaissance** | Gather information to plan the attack |
| 2 | **Resource Development** | Acquire infrastructure, tools, and capabilities |
| 3 | **Initial Access** | Get a foothold in the target network |
| 4 | **Execution** | Run malicious code |
| 5 | **Persistence** | Maintain access across restarts |
| 6 | **Privilege Escalation** | Gain higher-level permissions |
| 7 | **Defense Evasion** | Avoid detection |
| 8 | **Credential Access** | Steal credentials |
| 9 | **Discovery** | Explore the environment |
| 10 | **Lateral Movement** | Move through the network |
| 11 | **Collection** | Gather data of interest |
| 12 | **Command and Control (C2)** | Communicate with compromised systems |
| 13 | **Exfiltration** | Steal data out of the network |
| 14 | **Impact** | Disrupt, destroy, or manipulate |

### 1.2 Techniques (The "How")

- Techniques are **specific methods** used to achieve a tactic.
- Each technique has an **ID** (e.g., `T1595`) and a **name** (e.g., `Active Scanning`).
- Techniques can have **sub-techniques** (e.g., `T1003.001` — LSASS Memory).
- Techniques are mapped to **detection** and **mitigation** guidance.

### 1.3 The ATT&CK Matrix

```text
        TACTICS (columns) -------->
+----------+----------+----------+----------+----------+
| Recon    | Initial  | Execution| Persist  | Priv Esc | ...
|          | Access   |          |          |          |
+----------+----------+----------+----------+----------+
| T1595    | T1190    | T1059    | T1053    | T1548    |  <- Techniques
| T1592    | T1078    | T1203    | T1136    | T1068    |  <- (rows)
| ...      | ...      | ...      | ...      | ...      |
+----------+----------+----------+----------+----------+
```

---

## 2. How to Map Each Attack Step

For every step in the capstone, record the following:

| Field | Description |
|-------|-------------|
| **#** | Step number |
| **Attack Step** | What the red team did |
| **Tactic** | The adversary's goal (why) |
| **Technique ID + Name** | The specific method (how) |
| **Telemetry Source** | Where the activity would be logged |
| **Detection Rule** | The rule that alerts on it (existing or new) |
| **Status** | ✅ Covered / ⚠️ Partial / ❌ Gap |

### 2.1 Mapping Workflow

```text
Red team action
       |
       v
Identify Tactic (why did they do it?)
       |
       v
Identify Technique (how did they do it?)
       |
       v
Find ATT&CK ID (T#### or T####.###)
       |
       v
Identify telemetry source (log/EDR/network)
       |
       v
Check existing detection rule
       |
       v
Rate status (Covered / Partial / Gap)
       |
       v
If Gap: write rule + add log source
```

---

## 3. Example Capstone Mapping Table

Below is an example mapping for a typical capstone attack chain (Metasploitable-style lab):

| # | Attack Step | Tactic | Technique (ID) | Telemetry | Detection Rule | Status |
|---|-------------|--------|----------------|-----------|----------------|--------|
| 1 | Port and service scan of target | Discovery | **T1595** Active Scanning | Firewall / IDS logs | Alert on scan threshold (>N ports/min from one source) | ✅ |
| 2 | Exploit vsftpd 2.3.4 backdoor | Initial Access | **T1190** Exploit Public-Facing Application | IDS / NetFlow / FTP logs | Alert on port 6200 shell + `:)` username pattern | ✅ |
| 3 | Command execution via shell | Execution | **T1059** Command and Scripting Interpreter | EDR / Sysmon (process creation) | Suspicious parent-child process rule | ⚠️ |
| 4 | Local enumeration (users, SUID) | Discovery | **T1087** Account Discovery / **T1548** Abuse Elevation Control | EDR / auditd | Alert on `id`, `whoami`, `find -perm -4000` | ⚠️ |
| 5 | Privilege escalation via sudo misconfig | Privilege Escalation | **T1548** Abuse Elevation Control Mechanism | auditd / sudo logs | Alert on sudo to shell/editor (e.g., `sudo vi`, `sudo python`) | ❌ Gap |
| 6 | Credential dumping (hashes) | Credential Access | **T1003** OS Credential Dumping | EDR / Sysmon | LSASS access / `/etc/shadow` access rule | ⚠️ |
| 7 | Lateral movement via SSH | Lateral Movement | **T1021** Remote Services | Auth logs / EDR | Anomalous SSH source / new SSH login rule | ✅ |
| 8 | Persistence via cron | Persistence | **T1053** Scheduled Task/Job | auditd / FIM | Cron file modification alert | ❌ Gap |
| 9 | C2 beacon over HTTP | Command and Control | **T1071** Application Layer Protocol | Proxy / Zeek | Beaconing / jitter heuristic | ❌ Gap |
| 10 | Data staging / exfiltration | Exfiltration | **T1041** Exfiltration Over C2 Channel | Proxy / NetFlow | Large outbound transfer alert | ⚠️ |

**Legend:** ✅ Covered • ⚠️ Partial • ❌ Gap

---

## 4. Detailed Technique Explanations

### 4.1 T1595 — Active Scanning (Discovery)

| Field | Detail |
|-------|--------|
| **What** | Adversary probes target networks/services to discover open ports and versions |
| **Capstone step** | Initial Nmap scan |
| **Telemetry** | Firewall logs, IDS alerts, NetFlow |
| **Detection** | Threshold rule: >N connection attempts from one source in a time window |
| **Gap closure** | Tune threshold, add source-IP reputation, alert on sequential port scans |

### 4.2 T1190 — Exploit Public-Facing Application (Initial Access)

| Field | Detail |
|-------|--------|
| **What** | Adversary exploits a vulnerability in an internet-facing service |
| **Capstone step** | vsftpd 2.3.4 backdoor exploitation |
| **Telemetry** | IDS signatures, FTP logs, NetFlow |
| **Detection** | Alert on known exploit patterns (e.g., `:)` in FTP username, port 6200 connection) |
| **Gap closure** | Keep IDS signatures updated; add custom rule for this specific exploit |

### 4.3 T1059 — Command and Scripting Interpreter (Execution)

| Field | Detail |
|-------|--------|
| **What** | Adversary executes commands via shell, PowerShell, Python, etc. |
| **Capstone step** | Running commands in the obtained shell |
| **Telemetry** | Sysmon Event ID 1 (Process Creation), EDR |
| **Detection** | Suspicious parent-child process relationships (e.g., `vsftpd` spawning `bash`) |
| **Gap closure** | Build behavioral rules for unusual process trees |

### 4.4 T1087 — Account Discovery (Discovery)

| Field | Detail |
|-------|--------|
| **What** | Adversary enumerates local/domain accounts |
| **Capstone step** | `id`, `whoami`, `cat /etc/passwd`, `net user` |
| **Telemetry** | Sysmon, auditd, EDR |
| **Detection** | Alert on execution of discovery commands from unusual parent processes |
| **Gap closure** | Add command-line monitoring for `id`, `whoami`, `net user`, `net group` |

### 4.5 T1548 — Abuse Elevation Control Mechanism (Privilege Escalation)

| Field | Detail |
|-------|--------|
| **What** | Adversary abuses sudo, SUID, or UAC to gain higher privileges |
| **Capstone step** | Sudo misconfiguration exploitation |
| **Telemetry** | `/var/log/auth.log`, auditd, sudo logs |
| **Detection** | Alert on `sudo` to shell-capable commands (vi, python, less, find, tar) |
| **Gap closure** | Enable sudo logging; build rule for dangerous sudo commands |

### 4.6 T1003 — OS Credential Dumping (Credential Access)

| Field | Detail |
|-------|--------|
| **What** | Adversary extracts credentials from memory or files (LSASS, SAM, `/etc/shadow`) |
| **Capstone step** | `hashdump` via Meterpreter or reading `/etc/shadow` |
| **Telemetry** | Sysmon Event ID 10 (ProcessAccess), EDR, auditd |
| **Detection** | Alert on non-whitelisted process opening LSASS with read access |
| **Gap closure** | Enable Sysmon; create LSASS access rule with allowlist for EDR/backup |

### 4.7 T1021 — Remote Services (Lateral Movement)

| Field | Detail |
|-------|--------|
| **What** | Adversary uses SSH, RDP, SMB, WinRM to move laterally |
| **Capstone step** | SSH to another host using stolen credentials |
| **Telemetry** | Auth logs, Windows Event 4624, EDR |
| **Detection** | Anomalous SSH source / new login from unusual host |
| **Gap closure** | Baseline normal SSH patterns; alert on deviations |

### 4.8 T1053 — Scheduled Task/Job (Persistence)

| Field | Detail |
|-------|--------|
| **What** | Adversary creates cron jobs or scheduled tasks for persistence |
| **Capstone step** | Adding a cron job to re-establish access |
| **Telemetry** | auditd, file integrity monitoring (AIDE/Tripwire) |
| **Detection** | Alert on `/etc/cron.*` or `crontab` modification |
| **Gap closure** | Enable auditd rules for cron directories; FIM alerts |

### 4.9 T1071 — Application Layer Protocol (Command and Control)

| Field | Detail |
|-------|--------|
| **What** | Adversary uses HTTP/HTTPS/DNS for C2 communication |
| **Capstone step** | Meterpreter beacon over HTTP |
| **Telemetry** | Proxy logs, Zeek, NetFlow |
| **Detection** | Beaconing heuristic (regular intervals, jitter, small payloads) |
| **Gap closure** | Build beaconing detection; baseline normal HTTP traffic |

### 4.10 T1041 — Exfiltration Over C2 Channel (Exfiltration)

| Field | Detail |
|-------|--------|
| **What** | Adversary steals data over the existing C2 channel |
| **Capstone step** | Downloading `/etc/passwd` or database dump |
| **Telemetry** | Proxy, NetFlow, DLP |
| **Detection** | Alert on large outbound transfers to unusual destinations |
| **Gap closure** | Baseline egress volume; alert on anomalies |

---

## 5. How Detection Rules Close the Gap

### 5.1 The Gap-Closure Process

```text
Gap identified (❌)
       |
       v
Add log source (enable auditd, Sysmon, proxy logging)
       |
       v
Write detection rule (Sigma / KQL / SPL / EDR rule)
       |
       v
Test with red team (re-run technique)
       |
       v
Tune to reduce false positives (allowlists, thresholds)
       |
       v
Document in coverage matrix (move to ✅)
       |
       v
Periodically re-test (maintain coverage)
```

### 5.2 Example: Closing the Sudo Gap (T1548)

| Step | Action |
|------|--------|
| **Gap** | No alert when sudo is used to run a shell-capable command |
| **Log source** | Enable auditd rule: `-a always,exit -F arch=b64 -S execve -F euid=0 -k sudo_exec` |
| **Rule (Sigma-like)** | Alert when `sudo` executes `vi`, `vim`, `python`, `perl`, `less`, `find`, `tar`, `awk` |
| **Test** | Red runs `sudo vi` → blue confirms alert fires |
| **Tune** | Allowlist known admin scripts; set severity to High |
| **Result** | T1548 moves from ❌ Gap to ✅ Covered |

### 5.3 Example: Closing the Cron Gap (T1053)

| Step | Action |
|------|--------|
| **Gap** | No alert on cron file modification |
| **Log source** | Enable auditd watch: `-w /etc/cron.d/ -p wa -k cron_changes` |
| **Rule** | Alert on any write to `/etc/cron.*`, `/var/spool/cron/`, or `crontab` execution |
| **Test** | Red adds a cron job → blue confirms alert |
| **Tune** | Allowlist legitimate config management (Ansible/Puppet) |
| **Result** | T1053 moves from ❌ Gap to ✅ Covered |

---

## 6. ATT&CK Navigator

### 6.1 What It Is

- A **free web tool** (MITRE) for **visualizing** ATT&CK coverage.
- You create a **layer** (JSON file) that colors techniques by status:
  - 🟢 Green = Covered
  - 🟡 Yellow = Partial
  - 🔴 Red = Gap
- Layers can be shared, compared, and updated over time.

### 6.2 How to Use It

1. Go to **https://mitre-attack.github.io/attack-navigator/**
2. Create a new layer.
3. Select techniques used in the capstone.
4. Color them by status (covered/partial/gap).
5. Add comments (detection rule, owner).
6. Export the layer as JSON for the report.

### 6.3 Example Layer (Conceptual)

```json
{
  "name": "Capstone Coverage",
  "versions": { "attack": "14", "navigator": "4.9" },
  "domain": "enterprise-attack",
  "techniques": [
    { "techniqueID": "T1595", "color": "#00ff00", "comment": "Covered - scan threshold rule" },
    { "techniqueID": "T1190", "color": "#00ff00", "comment": "Covered - IDS signature" },
    { "techniqueID": "T1059", "color": "#ffff00", "comment": "Partial - needs tuning" },
    { "techniqueID": "T1548", "color": "#ff0000", "comment": "Gap - build sudo rule" },
    { "techniqueID": "T1003", "color": "#ffff00", "comment": "Partial - LSASS rule needs tuning" },
    { "techniqueID": "T1053", "color": "#ff0000", "comment": "Gap - enable auditd cron watch" },
    { "techniqueID": "T1071", "color": "#ff0000", "comment": "Gap - build beaconing rule" }
  ]
}
```

---

## 7. Capstone Deliverables

| Deliverable | Description |
|-------------|-------------|
| **ATT&CK Mapping Table** | Every attack step mapped to tactic + technique + telemetry + detection |
| **ATT&CK Navigator Layer (JSON)** | Visual coverage map (covered/partial/gap) |
| **Detection Coverage Matrix** | Table linking techniques to rules, owners, and status |
| **Gap Remediation Plan** | For each gap: proposed rule + log source + owner + deadline |
| **Validation Evidence** | Screenshots/logs proving each detection fires |

---

## 8. Mapping Best Practices

| Practice | Why |
|----------|-----|
| **Map every step** | Don't skip "small" steps — they may be gaps |
| **Use sub-techniques** | More precise (e.g., T1003.001 vs T1003) |
| **Be honest about status** | "Partial" is not "Covered" |
| **Include telemetry source** | A rule without logs is useless |
| **Document the detection rule** | Future analysts need to understand it |
| **Assign owners** | Gaps need responsible parties |
| **Set deadlines** | Gaps don't close themselves |
| **Re-test periodically** | Coverage degrades over time |
| **Share the Navigator layer** | Common view for red and blue |

---

## 9. Key Takeaways

- **MITRE ATT&CK** is the common language between red and blue teams.
- Every capstone attack step maps to a **Tactic** (why) and **Technique** (how).
- The mapping table links each step to **telemetry** and a **detection rule**.
- **Gaps** (❌) become **backlog items** with owners and deadlines.
- A detection rule **closes the gap** when it is tested, tuned, and validated.
- The **ATT&CK Navigator** visualizes coverage and communicates it to management.
- The capstone deliverable is a **complete mapping + coverage matrix + remediation plan** that proves the blue team can detect what the red team did.