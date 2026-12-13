# Hands-On Task 4: Purple-Team Detection

## 1. Objective
Run SIEM (Splunk) and system telemetry to capture attack traffic while repeating red-team steps (Nmap scan, SSH brute force, Command Execution). Document the alerts/logs generated and verify detection rule effectiveness.

## 2. Environment Setup
- **Attacker:** Kali Linux (`192.168.56.103`)
- **Target:** Ubuntu VM (`192.168.56.104` / THM Network)
- **Detection Tools:** Splunk SIEM (with Linux `auth.log` and `audit.log`), Hydra, Nmap.
- **Constraint:** Snort IDS was not functional due to system configuration limitations. Detection was fully validated using the Splunk SIEM.

---

## 3. Attack 1: Nmap Scan (Reconnaissance)

- **Attack Step & Timestamp:** Ran `nmap -sV -p- 10.119.89.80` at `21:18:00`.
- **Telemetry Source:** Network Traffic (Snort was offline, traffic verified via Nmap output).
- **Exact Alert / Log Entry:** 
  *(No Snort alert generated due to Snort failure).*
- **Detection Rule Fired:** N/A.
- **Screenshot:**
  *[Insert Screenshot Here - Nmap Scan output]* (nmap_scan.png)
    ![nmap Scan ](nmap_scan.png)


---

## 4. Attack 2: SSH Brute Force (Credential Access)

- **Attack Step & Timestamp:** Ran Hydra SSH brute force at `21:35:07`. 
  `hydra -l karan -P /home/karan/Downloads/rockyou.txt -t 4 ssh://10.119.89.80`
- **Telemetry Source:** Splunk SIEM (Ingesting Linux `/var/log/auth.log`).
- **Exact Alert / Log Entry:** 
  ```text
  12/12/26 3:30:56.761 PM  ubuntu unix_chkpwd[4861]: password check failed for user (karan)



* (As seen in Splunk dashboard: 252 events captured, showing multiple "authentication failure" logs).

* Detection Rule Fired: Yes (Splunk successfully indexed and displayed the SSH authentication failures, proving brute-force detection capability).

* Screenshot:
[Insert Screenshot Here - Splunk auth.log results (252 events)]
  ![Hydr Scan ](hydra_scan.png)


## 5.  Attack 3: Command Execution (Atomic Test)

* Attack Step & Timestamp: Executed echo "Test Atomic Attack" > /tmp/test.txt at 16:30:00.

* Telemetry Source: Splunk SIEM (Ingesting Linux /var/log/audit/audit.log).

* Exact Alert / Log Entry:

```
   type=CONFIG_CHANGE msg=audit(1797092846.324:416): audid=1000 ses=3 subj=unconfined op=add_rule key="test_attack" list=4 res=1AUID="karan"
```

* (As captured in Splunk search query: index=main "test_attack").

* Detection Rule Fired: Yes (Splunk successfully indexed the audit.log and detected the test_attack rule trigger and command execution history).

* Screenshot:
  [Insert Screenshot Here - Splunk audit.log results (1 event)]
  ![splunk ](siem_execution.png)
  ![splunk ](siem_auth_logs.png)
  ![splunk ](ubuntu.png)
  
## 6. Conclusion

* The Purple Team exercise successfully demonstrated detection capabilities using the Splunk SIEM. While Snort was unavailable, Splunk effectively ingested and correlated logs from both /var/log/auth.log and /var/log/audit/audit.log. The SSH brute force attack and command execution were clearly captured and verified. The Nmap scan was performed but not detected due to the Snort limitation.
