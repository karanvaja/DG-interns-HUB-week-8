# Nmap NSE and Service/Version Enumeration → Suspected Vulnerabilities

## Turning Scan Output into Suspected Vulnerabilities

- **Step 1 – Discover live hosts & open ports:** `nmap -sn` and `nmap -p-` establish the attack surface.
- **Step 2 – Service/version detection:** `nmap -sV` fingerprints the service and version (e.g., `vsftpd 2.3.4`, `Apache 2.2.8`).
- **Step 3 – Run targeted NSE scripts:** use categories such as `vuln`, `safe`, `default`, `auth`, `discovery` to probe for known weaknesses and misconfigurations.
- **Step 4 – Correlate version → CVE:** match the detected version against public vulnerability databases (NVD, CVE, Exploit-DB) using `searchsploit` or manual lookups.
- **Step 5 – Validate, don't assume:** a version banner is a *lead*, not proof. Confirm with a safe script, config check, or manual test before marking it a real vulnerability.
- **Step 6 – Prioritize:** rank by CVSS/exploitability, exposure (internet-facing vs internal), and business context.

## Useful NSE Commands
```bash
# Default safe scripts + version detection
nmap -sV -sC -p- <target>

# Vulnerability category scripts
nmap --script vuln -sV <target>

# Specific service enumeration
nmap --script ftp-vsftpd-backdoor,ftp-anon -p 21 <target>
nmap --script smb-enum-shares,smb-vuln-ms17-010 -p 445 <target>
nmap --script http-enum,http-headers -p 80,443 <target>

Example: Metasploitable Service
Target service: FTP on port 21 running vsftpd 2.3.4 (a classic Metasploitable 2 service).

1 Scan: nmap -sV -p 21 --script ftp-vsftpd-backdoor 192.168.56.101

2 Output (abridged):   
    21/tcp open  ftp  vsftpd 2.3.4
| ftp-vsftpd-backdoor:
|   VULNERABLE:
|   vsftpd 2.3.4 backdoor command execution
|     State: VULNERABLE
|     IDs: CVE:CVE-2011-2523

3 Interpretation: The version banner vsftpd 2.3.4 is associated with CVE-2011-2523, a malicious backdoor in the distributed source that opens a shell on port 6200 when a username containing :) is sent.

4 Lead → finding: The NSE script confirms the backdoor behavior, so this moves from "suspected" to "validated vulnerability" and can be included in the report with a remediation (upgrade/replace vsftpd).

```
## Why This Matters
* NSE turns raw port data into actionable intelligence (misconfigs, default creds, known CVEs).

* Always use --script safe or --script vuln carefully; some scripts are intrusive and may crash services.