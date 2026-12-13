# Custom Detection Rules (Close the Gaps)

**Objective:** To remediate the detection gaps identified during the Purple Team exercise (Task 4 & 5). The following rules were created to ensure that failed login attempts and reconnaissance activities are logged and alerted.

---

## 1. Splunk Alert Rule (SIEM Detection)

**Rule Name:** SSH Brute Force Detection  
**Telemetry Source:** `auth.log` (Ingested into Splunk via `index=main`)  
**Gap Identified:** While logs were being collected, no automated alert was triggered for multiple failed login attempts.

**Rule Logic (SPL Query):**
```splunk
index=main "Failed password"
```
* Configuration Details:
Alert Type: Real-time
Trigger Condition: Number of Results > 0
Action: Add to Triggered Alerts (Severity: Medium)
* Validation: Successfully validated. Splunk ingested 504 events and triggered the alert immediately upon running the Hydra brute force attack.


## 2. Snort Rule (IDS Detection Attempt)
Rule Name: Nmap Scan Detected
Telemetry Source: Network Traffic (Interface eth0)
Gap Identified: Snort was not detecting the Nmap SYN scans.

Rule Logic (Snort Rule Syntax):
```text 
   alert tcp any any -> any any (msg:"Nmap Scan Detected"; flags:S; threshold:type both, track by_src, count 20, seconds 10; sid:1000001; rev:1;)
```
* Configuration Details:
Action: Alert (Logged to alert_fast)
Threshold: 20 SYN packets from the same source IP within 10 seconds.

* Validation: The rule was written and added to /etc/snort/rules/local.rules. However, validation was limited because Snort 3 (Kali) encountered syntax compatibility errors with the rule. The logic is documented for future implementation on a compatible IDS.

## 3. Wazuh/Splunk Rule (Windows Detection) - Optional/Future

* Rule Name: Suspicious Process Execution (Sysmon)
* Telemetry Source: Sysmon (Event ID 1) / Windows Event Logs
Gap Identified: No alert was configured for command execution on the Windows target.

Rule Logic (Splunk Query for Sysmon):

```text 
  index=main sourcetype="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 Image="*\\cmd.exe"
```
* Configuration Details:
Alert Type: Scheduled (Every 5 minutes)
Trigger Condition: Number of Results > 0
Action: Add to Triggered Alerts (Severity: High)

* Validation: Logically designed to detect command prompt execution. To be validated when Windows telemetry is forwarded.

 


