

# Detection Coverage Matrix (MITRE ATT&CK)

**Objective:** To serve as a cheat sheet mapping attack steps to MITRE ATT&CK techniques, identifying the telemetry source, whether an alert was seen, and highlighting any detection gaps.

**Total Techniques Mapped:** 16 Rows

| Attack Step | ATT&CK Technique | Telemetry Source | Alert Seen? | Detection Gap |
| :--- | :--- | :--- | :--- | :--- |
| **1. Active Network Scanning (Nmap)** | T1595 - Active Scanning | Snort / Firewall | ❌ No | **Yes** - Snort 3 syntax failed to load custom rule. |
| **2. SSH Brute Force (Hydra)** | T1110 - Brute Force | Splunk (`auth.log`) | ✅ Yes | **No** - 504 failed login events successfully detected and alerted. |
| **3. Command Execution (Echo)** | T1059 - Command & Scripting Interpreter | Splunk (`audit.log`) | ✅ Yes | **No** - `test_attack` rule triggered and logged in Splunk. |
| **4. Service Enumeration** | T1046 - Network Service Scanning | Nmap / Snort | ❌ No | **Yes** - No specific alert for service banners. |
| **5. Exploiting vsftpd 2.3.4** | T1190 - Exploit Public-Facing App | Snort / IDS | ❌ No | **Yes** - No custom IDS signature for vsftpd backdoor. |
| **6. Samba usermap_script Exploit** | T1210 - Exploitation of Remote Services | Snort / IDS | ❌ No | **Yes** - No custom IDS signature for Samba RCE. |
| **7. FTP Anonymous Login** | T1078 - Valid Accounts | Splunk (`auth.log`) | ❌ No | **Yes** - No alert for anonymous FTP logins. |
| **8. SSH Login (Valid User)** | T1021 - Remote Services | Splunk (`auth.log`) | ✅ Yes | **No** - Successful login logged (Context for brute force). |
| **9. Data Exfiltration (Simulated)** | T1041 - Exfiltration Over C2 Channel | Network / Proxy | ❌ No | **Yes** - No DLP or traffic anomaly rules. |
| **10. Local Account Discovery** | T1087 - Account Discovery | auditd / Sysmon | ❌ No | **Yes** - auditd rules not configured for `cat /etc/passwd`. |
| **11. SUID Binary Enumeration** | T1548 - Abuse Elevation Control | auditd / Sysmon | ❌ No | **Yes** - No rule to monitor `find -perm -4000`. |
| **12. Cron Job Modification** | T1053 - Scheduled Task/Job | auditd / File Integrity | ❌ No | **Yes** - No file integrity monitoring on `/etc/cron.d`. |
| **13. Password Hash Dumping** | T1003 - OS Credential Dumping | auditd / Sysmon | ❌ No | **Yes** - No rule to monitor `/etc/shadow` access. |
| **14. Nmap UDP Scan** | T1595 - Active Scanning | Snort / Firewall | ❌ No | **Yes** - Snort rule only covers TCP SYN scans. |
| **15. Meterpreter Session Established** | T1071 - Application Layer Protocol | Network / IDS | ❌ No | **Yes** - No rule to detect Meterpreter reverse TCP shells. |
| **16. PHP Reverse Shell Upload** | T1505 - Server Software Component | File Integrity Monitoring | ❌ No | **Yes** - No rule to monitor `/var/www/html` for new files. |

## Conclusion
This matrix highlights the detection coverage for the environment. While the SSH Brute Force (T1110) and Command Execution (T1059) were successfully detected via Splunk, several critical gaps remain, particularly around network scanning (T1595), exploit detection (T1190), and privilege escalation discovery (T1548). Addressing these gaps by writing new Snort and Wazuh/Splunk rules will be a priority for future iterations.