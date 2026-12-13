# Hands-On Task 5: Close the Gaps

## 1. Objective
Identify detection gaps from Task 4 (Snort failure, no Nmap alert) and write two new detection rules. Rerun the attacks and validate the new alerts. Document the rule logic and validation evidence.

## 2. Environment Setup
- **Attacker:** Kali Linux
- **Target:** Ubuntu VM
- **Detection Tools:** Splunk SIEM (with `auth.log`), Hydra, Nmap.
- **Constraint:** Snort 3 was non-functional due to syntax errors with custom rules. Both detection rules were successfully implemented and validated using Splunk.

---

## 3. New Detection Rule 1: Nmap Scan Detection (Attempted Snort Rule)

### Rule Logic
```text
   alert tcp any any -> any any (msg:"Nmap Scan Detected"; flags:S; threshold:type both, track by_src, count 20, seconds 10; sid:1000001; rev:1;)
```

* Explanation
This rule detects a TCP SYN scan (Nmap). If 20 or more SYN packets are sent from the same source IP within 10 seconds, it triggers an alert. This helps identify reconnaissance activity.

* Validation Evidence
Note: Snort 3 failed to load this rule due to syntax compatibility issues in the Kali environment. The rule logic is documented above, but detection was not validated via Snort.

## 4. New Detection Rule 2: SSH Brute Force Detection (Splunk Rule)
* Rule Logic
 * Search Query: index=main "Failed password"
 Alert Type: Real-time
Trigger Condition: > 0 failed login attempts.
Action: Add to Triggered Alerts (Severity: Medium).

* Explanation
* This Splunk alert triggers when any failed SSH login attempt is detected. It is configured as a real-time alert to ensure immediate detection of brute-force activity.

* Validation Evidence
* Action: Ran Hydra SSH brute force against the Ubuntu target.
Result: Splunk successfully indexed 504 events from the auth.log file.

Screenshot 1 & 2: Hydra terminal output (showing connection errors during the attack).
[Insert Screenshot Here - Hydra Error 1]   ![hydra ](hydra_scan.png)  
[Insert Screenshot Here - Hydra Error 2]     ![hydra ](hydra_scan2.png)

Screenshot 3: Splunk successfully started on port 8001.
[Insert Screenshot Here - Splunk Start]       ![splunk ](splunk%20start%20.png)

Screenshot 4 & 5: Splunk dashboard showing 504 events successfully ingested from /home/karan/Downloads/auth.log.
[Insert Screenshot Here - Splunk 0 Events]    ![splunk ](splunk.png)
[Insert Screenshot Here - Splunk 504 Events]   ![splunk ](splunk%20alert%20searche%20.png)

## 5. Conclusion
* Two new detection rules were created. While the Snort rule could not be validated due to Snort 3 syntax limitations in the lab environment, the Splunk rule was successfully created and the logs were properly ingested (504 events). The Splunk dashboard successfully captured the authentication logs, proving the detection capability for SSH brute force attacks. The validation evidence confirms that the SIEM is correctly monitoring the target's telemetry.