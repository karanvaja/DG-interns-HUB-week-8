# Reporting for Two Audiences + Risk-Based Prioritization

## Overview

- A penetration test is only as valuable as its **report**.
- The report must serve **two very different audiences**:
  - **Executive / business leaders** — need risk in business language.
  - **Technical teams** — need evidence, reproduction steps, and fixes.
- Findings must be **prioritized** so remediation effort goes where it matters most.
- A **risk matrix** (Likelihood × Impact) is the standard tool for prioritization.

---

## 1. Two Audiences, Two Reports (or Two Sections)

### 1.1 Executive Report (Non-Technical)

| Aspect | Detail |
|--------|--------|
| **Audience** | C-level, board, business owners, compliance officers |
| **Focus** | Business risk — not packets, CVEs, or commands |
| **Length** | Short (2–5 pages) |
| **Tone** | Plain language, no jargon |

**Contents:**

- **Executive summary** (2–3 paragraphs): overall posture, key risks, trend vs previous assessment.
- **Overall risk rating** (e.g., High / Medium / Low) with justification.
- **Top findings in business language:**
  - Impact: data loss, downtime, financial loss, regulatory fines, reputation damage.
- **Risk heat map** (visual matrix of findings).
- **Prioritized remediation roadmap** (what to fix first, effort vs risk reduction).
- **Compliance implications** (ISO 27001, PCI-DSS, GDPR, HIPAA, SOC 2).
- **Investment recommendations** (budget, tools, staffing).
- **Strategic recommendations** (process improvements, training, architecture).

**Avoid in executive report:**

- ❌ Raw command output
- ❌ CVE numbers without context
- ❌ Tool names as the story
- ❌ Technical jargon (exploit chain, payload, shell)

**Use in executive report:**

- ✅ Charts and heat maps
- ✅ Simple tables
- ✅ Plain language
- ✅ Business impact statements

---

### 1.2 Technical Report (Engineers, Sysadmins, SOC)

| Aspect | Detail |
|--------|--------|
| **Audience** | IT engineers, system admins, security analysts, SOC, DevOps |
| **Focus** | Technical detail — how to reproduce, fix, and detect |
| **Length** | Detailed (can be 20+ pages with appendices) |
| **Tone** | Precise, evidence-backed, reproducible |

**Contents:**

- **Finding details** for each issue:
  - Title and severity
  - Affected asset(s) — IP, hostname, service, version
  - **Description** — what the issue is
  - **Evidence** — commands, screenshots, logs, packet captures
  - **CVE / CWE references** and **CVSS score**
  - **ATT&CK technique** mapping
  - **Reproduction steps** (sanitized where needed)
  - **Proof of impact** (what an attacker could achieve)
  - **Remediation steps** — specific, actionable, with references
  - **Detection guidance** — what to log/alert on
  - **References** — vendor advisories, OWASP, NIST, etc.
- **Appendices:**
  - Scope and methodology
  - Tool versions and commands used
  - Raw scan output
  - Timeline of testing
  - Glossary

**Use in technical report:**

- ✅ Precise commands and output
- ✅ Screenshots with annotations
- ✅ Log excerpts
- ✅ Code snippets / config changes
- ✅ Links to authoritative references

---

### 1.3 Comparison Table

| Aspect | Executive Report | Technical Report |
|--------|------------------|------------------|
| **Audience** | Business leaders | Engineers / SOC |
| **Language** | Plain, non-technical | Technical, precise |
| **Length** | 2–5 pages | 20+ pages |
| **Focus** | Business risk | Technical detail |
| **Findings** | Top risks in business terms | All findings with evidence |
| **Remediation** | Strategic roadmap | Specific steps |
| **Visuals** | Heat maps, charts | Screenshots, logs |
| **Metrics** | Risk posture, trend | CVSS, CVE, ATT&CK |
| **Goal** | Informed decision-making | Fix and detect |

---

## 2. Risk Matrix for Prioritization

### 2.1 The Likelihood × Impact Matrix

Each finding is rated on **Likelihood** (how easily it can be exploited) and **Impact** (how bad it would be if exploited). The combination gives a **Risk level**.

| Likelihood ↓ / Impact → | **Low** | **Medium** | **High** | **Critical** |
|--------------------------|---------|------------|----------|--------------|
| **High** | Medium | High | Critical | Critical |
| **Medium** | Low | Medium | High | Critical |
| **Low** | Low | Low | Medium | High |

### 2.2 Defining Likelihood

| Level | Criteria |
|-------|----------|
| **High** | Public exploit available; no authentication needed; trivial to execute; actively exploited in the wild |
| **Medium** | Exploit requires some skill or specific conditions; authenticated access needed |
| **Low** | Difficult to exploit; requires chaining multiple issues; unusual conditions |

### 2.3 Defining Impact

| Level | Criteria |
|-------|----------|
| **Critical** | Full system compromise; sensitive data breach; regulatory violation; business shutdown |
| **High** | Significant data exposure; privilege escalation; lateral movement potential |
| **Medium** | Limited data exposure; service disruption; limited privilege gain |
| **Low** | Minor information disclosure; low-value asset; no direct business impact |

---

## 3. Prioritization Guidance

### 3.1 Priority Levels

| Priority | Typical Risk | Action Window | Examples |
|----------|--------------|---------------|----------|
| **P1 (Critical)** | Critical | Immediate (0–72 hrs) — emergency change | Internet-facing RCE, default admin creds, active exploitation |
| **P2 (High)** | High | Short term (1–2 weeks) | Authenticated RCE, privilege escalation, sensitive data exposure |
| **P3 (Medium)** | Medium | Planned (30–90 days) | Information disclosure, missing patches (non-critical), weak configs |
| **P4 (Low)** | Low | Backlog / next cycle | Best-practice improvements, low-risk misconfigs |

### 3.2 Factors Beyond the Matrix

The risk matrix is a **starting point**, not the final answer. Also consider:

| Factor | Why It Matters |
|--------|----------------|
| **Exploitability** | Is there a public exploit? Is it being actively exploited? |
| **Exposure** | Internet-facing vs internal-only |
| **Data sensitivity** | PII, PHI, payment data, intellectual property |
| **Business criticality** | Is this a core revenue system? |
| **Compensating controls** | WAF, segmentation, monitoring may reduce real risk |
| **Regulatory impact** | GDPR, PCI-DSS, HIPAA implications |
| **Ease of remediation** | Quick wins should be prioritized |
| **Dependency** | Does fixing this unblock other fixes? |

### 3.3 Prioritization Workflow

```text
List all validated findings
        |
        v
Assign Likelihood + Impact to each
        |
        v
Calculate Risk level (matrix)
        |
        v
Adjust for context (exposure, data, controls)
        |
        v
Assign Priority (P1–P4)
        |
        v
Assign owner + deadline
        |
        v
Add to remediation roadmap
```

---

## 4. Remediation Roadmap

### 4.1 Structure

| Column | Content |
|--------|---------|
| **Finding ID** | Unique identifier (e.g., F-001) |
| **Title** | Short description |
| **Risk** | Critical / High / Medium / Low |
| **Priority** | P1–P4 |
| **Affected assets** | IPs / hostnames |
| **Remediation** | Specific fix |
| **Owner** | Team responsible |
| **Deadline** | Target date |
| **Status** | Open / In progress / Fixed / Accepted risk |
| **Verification** | How fix will be confirmed |

### 4.2 Example Roadmap Table

| ID | Finding | Risk | Priority | Owner | Deadline | Status |
|----|---------|------|----------|-------|----------|--------|
| F-001 | vsftpd 2.3.4 backdoor (CVE-2011-2523) | Critical | P1 | Linux Admin | 72 hrs | Open |
| F-002 | Sudo NOPASSWD: ALL for dev group | Critical | P1 | Linux Admin | 72 hrs | Open |
| F-003 | Weak SSH credentials | High | P2 | Sysadmin | 2 weeks | Open |
| F-004 | Missing patches on web server | High | P2 | Web Team | 2 weeks | In progress |
| F-005 | Information disclosure in headers | Medium | P3 | Web Team | 30 days | Open |
| F-006 | Outdated TLS configuration | Medium | P3 | Network Sec | 60 days | Open |
| F-007 | Verbose error messages | Low | P4 | Dev Team | Next cycle | Open |

---

## 5. Report Quality Checklist

### 5.1 Executive Report Checklist

- [ ] Executive summary is readable by a non-technical person.
- [ ] Overall risk posture is stated clearly.
- [ ] Top findings are in business language (impact, not CVE).
- [ ] Risk heat map is included.
- [ ] Remediation roadmap is prioritized and realistic.
- [ ] Compliance implications are mentioned.
- [ ] No jargon or raw technical data.

### 5.2 Technical Report Checklist

- [ ] Every finding has evidence (commands, screenshots, logs).
- [ ] Affected assets are precisely identified.
- [ ] CVSS / CVE / CWE references are included.
- [ ] ATT&CK technique is mapped (where relevant).
- [ ] Reproduction steps are clear and sanitized.
- [ ] Remediation is specific and actionable.
- [ ] Detection guidance is provided.
- [ ] Appendices include scope, methodology, and raw data.

### 5.3 Both Reports Checklist

- [ ] Findings are **validated** (no unverified scanner noise).
- [ ] Risk ratings are **consistent** and **justified**.
- [ ] **Owners** are assigned to every finding.
- [ ] **Deadlines** are realistic.
- [ ] **Accepted risks** are documented with sign-off.
- [ ] Report is **version-controlled** and dated.
- [ ] **Retest** plan is included.

---

## 6. Common Reporting Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| Dumping raw scanner output | Unreadable, noisy | Validate and consolidate |
| Using jargon in executive summary | Leadership disengages | Plain language |
| No business impact | Findings seem abstract | Tie to data, money, compliance |
| Inconsistent risk ratings | Erodes trust | Use a consistent matrix |
| No remediation steps | Client can't act | Provide specific fixes |
| No owners/deadlines | Nothing gets fixed | Assign responsibility |
| Ignoring compensating controls | Overstates risk | Note existing controls |
| No retest plan | No proof of fix | Include verification steps |

---

## 7. Key Takeaways

- **Two audiences, two reports** — executive (business risk) and technical (evidence + fixes).
- The **executive report** answers: *"What is our risk, and what should we do first?"*
- The **technical report** answers: *"What exactly is wrong, how do we reproduce it, and how do we fix and detect it?"*
- Use a **Likelihood × Impact risk matrix** to prioritize, then adjust for **context** (exposure, data, controls).
- Assign **owners and deadlines** — a finding without an owner is not a finding, it's a wish.
- A good report is **validated, prioritized, business-aware, and actionable**.