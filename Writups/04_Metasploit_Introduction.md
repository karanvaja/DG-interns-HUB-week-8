# TryHackMe: Metasploit: Introduction Writeup

**Room Link:** [https://tryhackme.com/room/metasploitintro](https://tryhackme.com/room/metasploitintro)  
**Difficulty:** Easy  
**Tags:** Metasploit, Exploitation, Frameworks

---

## Task 1: Introduction to Metasploit

**Question:** I have started the machine.  
**Answer:** `No answer needed`

---

## Task 2: Main Components of Metasploit

**Question 1:** What is the name of the code taking advantage of a flaw on the target system?  
**Answer:** `Exploit`

**Question 2:** What is the name of the code that runs on the target system to achieve the attacker's goal?  
**Answer:** `Payload`

**Question 3:** What are self-contained payloads called?  
**Answer:** `Singles`

**Question 4:** Is "windows/x64/pingback_reverse_tcp" among singles or staged payload?  
**Answer:** `Singles`

---

## Task 3: Msfconsole

**Question 1:** How would you search for a module related to Apache?  
**Answer:** `search apache`

**Question 2:** Who provided the auxiliary/scanner/ssh/ssh_login module?  
**Answer:** `todb`

---

## Task 4: Working with modules

**Question 1:** How would you set the LPORT value to 6666?  
**Answer:** `set LPORT 6666`

**Question 2:** How would you set the global value for RHOSTS to 10.10.19.23?  
**Answer:** `setg RHOSTS 10.10.19.23`

**Question 3:** What command would you use to clear a set payload?  
**Answer:** `unset PAYLOAD`

**Question 4:** What command do you use to proceed with the exploitation phase?  
**Answer:** `exploit`

---

## Task 5: Summary

**Question:** No answer needed.  
**Answer:** `No answer needed`

---

## 🧠 Summary of Key Learnings

- **Metasploit Framework:** The open-source tool used for penetration testing, vulnerability research, and exploit development.
- **Module Types:**
  - **Exploit:** The code that takes advantage of the vulnerability.
  - **Payload:** The code that runs on the target (e.g., reverse shell, Meterpreter).
  - **Auxiliary:** Scanning, fuzzing, and enumeration tools.
  - **Post:** Modules used after gaining access (e.g., privilege escalation, dumping hashes).
  - **Encoders:** Used to bypass antivirus signatures.
  - **NOPs:** No-operation generators.
- **Payload Types:**
  - **Singles:** Self-contained payloads (e.g., `shell_reverse_tcp`).
  - **Stagers:** Sets up the connection.
  - **Stages:** The main payload downloaded by the stager (e.g., `meterpreter/reverse_tcp`).
- **Prompts:** Understanding the context is crucial. The prompt changes when you select a module (`msf6 exploit(...) >`), enter a Meterpreter session (`meterpreter >`), or drop into a target shell (`C:\Windows\system32>`).
- **Variables:**
  - `set`: Sets a variable for the current module only.
  - `setg`: Sets a global variable that persists across different modules.
  - `unset`: Clears a specific variable.
  - `unset all`: Clears all variables in the current context.
- **Commands:** `search`, `use`, `show options`, `set`, `exploit`, `back`, and `info` are the core commands for navigating the framework.
- **Sessions:** Once a target is exploited, a session is created. You can background it (`background` or `Ctrl+Z`), list them (`sessions`), and interact with them (`sessions -i <ID>`).