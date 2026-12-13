# Purple Teaming: From Red Findings to Blue Detections

## Overview

- **Purple teaming** is a collaborative approach where **red team** (offensive) and **blue team** (defensive) work **together** to improve detection and response.
- The goal is **not** for red to "win" or blue to "lose" — the goal is to **close detection gaps**.
- Every attack technique should either be **detected** or produce a **new detection** to cover the gap.
- It creates a **feedback loop**: attack → observe → detect → tune → repeat.

---

## 1. Red Team vs Blue Team vs Purple Team

| Team | Role | Focus |
|------|------|-------|
| **Red Team** | Offensive | Simulate real attackers; find weaknesses and gaps |
| **Blue Team** | Defensive | Monitor, detect, respond, and contain attacks |
| **Purple Team** | Collaborative | Bridge red and blue; turn findings into detections |

- Purple teaming is **not a separate team** — it is a **function/process** that connects the two.
- It can be **continuous** (ongoing exercises) or **event-driven** (after a red-team engagement).

---

## 2. Why Purple Teaming Matters

| Benefit | Explanation |
|---------|-------------|
| **Objective detection measurement** | Proves whether a technique is actually detected, not just "we have a SIEM" |
| **Faster remediation** | Red findings become blue backlog items with owners and deadlines |
| **Reduced false positives** | Blue tunes rules with red's help using real attack traffic |
| **Better incident response** | Playbooks are validated against real techniques |
| **Improved metrics** | MTTD (Mean Time To Detect) and MTTR (Mean Time To Respond) improve |
| **Shared language** | ATT&CK provides a common vocabulary |
| **Continuous improvement** | Each exercise closes gaps and raises the baseline |

---

## 3. How Red-Team Findings Become Blue-Team Detections

### 3.1 The Feedback Loop

```text
+------------------+      +------------------+      +------------------+
|  Red Team        |      |  Telemetry       |      |  Blue Team       |
|  Executes        |----->|  Collected       |----->|  Reviews Logs    |
|  Technique       |      |  (EDR, SIEM,     |      |  & Existing      |
|                  |      |   Network, AD)   |      |  Rules           |
+------------------+      +------------------+      +------------------+
         ^                                                  |
         |                                                  v
+------------------+      +------------------+      +------------------+
|  Validate &      |<-----|  Write / Tune    |<-----|  Identify Gaps   |
|  Re-test         |      |  Detection Rule  |      |  (No Alert?)     |
+------------------+      +------------------+      +------------------+
         |
         v
+------------------+
|  Document in     |
|  Coverage Matrix |
+------------------+
```

### 3.2 Step-by-Step Process

| Step | Action | Owner |
|------|--------|-------|
| 1 | **Red executes a technique** in a controlled, authorized way | Red |
| 2 | **Capture telemetry** — endpoint (Sysmon, EDR), network (Zeek/Suricata), identity (AD/Entra), cloud | Blue |
| 3 | **Map the technique to ATT&CK** (e.g., T1003 OS Credential Dumping) | Purple |
| 4 | **Check current coverage** — does any existing rule alert on this activity? | Blue |
| 5 | **If not detected:** write a **detection rule** (Sigma, KQL, SPL, YARA, EDR rule) or add a missing log source | Blue |
| 6 | **Validate:** red re-runs the technique; blue confirms the alert fires | Red + Blue |
| 7 | **Tune:** reduce false positives (allowlists, thresholds, context) | Blue |
| 8 | **Document:** add to the detection coverage matrix and runbook | Purple |
| 9 | **Repeat** for each technique → coverage grows | All |

### 3.3 Example: Credential Dumping (T1003)

| Step | Detail |
|------|--------|
| **Red action** | Runs a credential-dumping tool against LSASS on a lab host |
| **Telemetry** | Sysmon Event ID 10 (ProcessAccess) targeting `lsass.exe` |
| **ATT&CK mapping** | T1003.001 — LSASS Memory |
| **Current coverage** | No alert — gap |
| **New rule** | Alert when a non-whitelisted process opens `lsass.exe` with `PROCESS_VM_READ` |
| **Validation** | Red re-runs the tool; blue confirms alert fires |
| **Tuning** | Allowlist known EDR/backup processes to reduce noise |
| **Result** | Technique moves from ❌ Gap to ✅ Covered |

---

## 4. Detection Coverage Matrix

### 4.1 What It Is

- A **table** that shows, for each relevant ATT&CK technique, whether you have:
  - **Visibility** (is the log source available?),
  - **Detection** (is there a rule that alerts?),
  - **Response** (is there a playbook?),
  - **Status** (covered / partial / gap),
  - **Owner** and **notes**.

### 4.2 Why It Is Useful

- Measures **detection efficacy** objectively.
- Turns red findings into a **prioritized blue backlog**.
- Shows **where to invest** (log sources, rules, staff).
- Tracks **progress over time**.
- Communicates status to **management** in a simple table.

### 4.3 Example Detection Coverage Matrix

| ATT&CK Technique | ID | Log Source | Detection Rule | Status | Owner | Notes |
|------------------|----|-----------|----------------|--------|-------|-------|
| Active Scanning | T1595 | Firewall / IDS | Port scan threshold (>N ports/min) | ✅ Covered | Network Sec | Tune threshold |
| Brute Force | T1110 | Auth logs | Failed-login spike (>10 in 1 min) | ✅ Covered | SOC | MFA in place |
| Exploit Public-Facing App | T1190 | IDS / WAF | Known exploit signature | ✅ Covered | Network Sec | Keep signatures updated |
| Command Interpreter | T1059 | EDR / Sysmon | Suspicious parent-child process | ✅ Covered | Endpoint | — |
| Credential Dumping | T1003 | Sysmon / EDR | LSASS access rule | ⚠️ Partial | Endpoint | Needs tuning |
| Account Discovery | T1087 | EDR / auditd | `id`, `whoami`, `net user` command-line | ⚠️ Partial | Endpoint | Add more commands |
| Abuse Elevation Control (sudo) | T1548 | auditd / sudo logs | Sudo to shell/editor | ❌ Gap | Linux Admin | Build rule |
| Scheduled Task/Job (cron) | T1053 | auditd / FIM | Cron file modification | ❌ Gap | Linux Admin | Enable auditd |
| Remote Services (SSH) | T1021 | Auth logs / EDR | Anomalous SSH source | ✅ Covered | SOC | — |
| Application Layer Protocol (C2) | T1071 | Proxy / Zeek | Beaconing / jitter heuristic | ❌ Gap | Network Sec | Build rule |
| Exfiltration Over C2 | T1041 | Proxy / NetFlow | Large outbound transfer | ⚠️ Partial | Network Sec | Threshold tuning |

**Legend:** ✅ Covered • ⚠️ Partial • ❌ Gap

### 4.4 Status Definitions

| Status | Meaning | Action |
|--------|---------|--------|
| ✅ **Covered** | Log source + rule + response exist and are validated | Maintain and periodically re-test |
| ⚠️ **Partial** | Some visibility/rule exists but is incomplete or noisy | Tune and expand |
| ❌ **Gap** | No visibility or no rule | Prioritize as backlog item |

---

## 5. Detection Engineering (Conceptual)

### 5.1 Rule Types

| Rule Type | Purpose | Example |
|-----------|---------|---------|
| **Signature** | Match known bad patterns | Known exploit string in HTTP request |
| **Behavioral** | Match suspicious behavior | Process opening LSASS memory |
| **Anomaly** | Detect deviation from baseline | Login from new country |
| **Threshold** | Detect volume-based attacks | >10 failed logins/min |
| **Correlation** | Combine events across sources | Port scan followed by exploit attempt |

### 5.2 Rule Formats

| Format | Used By |
|--------|---------|
| **Sigma** | Vendor-neutral; converts to SIEM queries |
| **KQL** | Microsoft Sentinel / Defender |
| **SPL** | Splunk |
| **YARA** | File/memory pattern matching |
| **EDR custom rules** | CrowdStrike, Defender for Endpoint, etc. |
| **Suricata/Zeek signatures** | Network detection |

### 5.3 Rule Quality Criteria

- **True positive rate** — does it catch real attacks?
- **False positive rate** — how noisy is it?
- **Coverage** — which ATT&CK techniques does it address?
- **Maintainability** — is it easy to update?
- **Performance** — does it slow the SIEM?

---

## 6. Purple Team Exercise Workflow

```text
1. Scope & authorize
        |
        v
2. Select ATT&CK techniques to test
        |
        v
3. Red executes technique (controlled)
        |
        v
4. Blue observes telemetry
        |
        v
5. Was it detected?
   /            \
  Yes            No
   |              |
   v              v
6a. Tune rule   6b. Write new rule / add log source
   \              /
    \            /
     v          v
7. Re-test until detected
        |
        v
8. Update coverage matrix
        |
        v
9. Report & improve
```

---

## 7. Metrics for Purple Teaming

| Metric | What It Measures |
|--------|------------------|
| **Detection rate** | % of tested techniques detected |
| **MTTD (Mean Time To Detect)** | Average time from attack to alert |
| **MTTR (Mean Time To Respond)** | Average time from alert to containment |
| **False positive rate** | Noise level of detection rules |
| **Coverage %** | % of relevant ATT&CK techniques covered |
| **Gap closure rate** | Gaps closed per exercise/quarter |

---

## 8. Common Challenges

| Challenge | Mitigation |
|-----------|------------|
| **Red and blue don't communicate** | Regular purple team syncs; shared ATT&CK mapping |
| **Too many false positives** | Tune with red's real attack traffic; allowlists |
| **Missing log sources** | Prioritize telemetry gaps; enable auditd/Sysmon/proxy logs |
| **No time for detection engineering** | Dedicated purple exercises; backlog with owners |
| **Scope creep** | Focus on high-risk ATT&CK techniques first |
| **Tool sprawl** | Standardize on Sigma + SIEM; avoid duplicate rules |

---

## 9. Key Takeaways

- **Purple teaming** converts **offensive knowledge** into **defensive value**.
- The goal is **detection coverage**, not "winning."
- A **detection coverage matrix** shows exactly where you are covered, partial, or exposed.
- Every red finding should result in either a **validated existing detection** or a **new rule + log source**.
- **ATT&CK** is the common language that makes mapping and measurement possible.
- Purple teaming is **continuous** — each exercise raises the baseline.
- Metrics like **detection rate, MTTD, and MTTR** prove progress to management.