# TryHackMe: Nmap Basic Port Scans Writeup

**Room Link:** [https://tryhackme.com/room/nmap02](https://tryhackme.com/room/nmap02)  
**Difficulty:** Easy  
**Tags:** Port Scanning, Nmap, TCP, UDP

---

## Task 1: Introduction

**Question:** I have started the machine.  
**Answer:** `No answer needed`

---

## Task 2: TCP and UDP Ports

**Question 1:** Which service uses UDP port 53 by default?  
**Answer:** `DNS`

**Question 2:** Which service uses TCP port 22 by default?  
**Answer:** `SSH`

**Question 3:** How many port states does Nmap consider?  
**Answer:** `6`

**Question 4:** Which port state is the most interesting to discover as a pentester?  
**Answer:** `Open`

---

## Task 3: TCP Flags

**Question 1:** What 3 letters represent the Reset flag?  
**Answer:** `RST`

**Question 2:** Which flag needs to be set when you initiate a TCP connection (first packet of TCP 3-way handshake)?  
**Answer:** `SYN`

---

## Task 4: TCP Connect Scan

**Question 1:** What is the state of the FTP service running on port 21?  
**Answer:** `open`

**Question 2:** What is Nmap's guess about the service running on port 53?  
**Answer:** `domain`

---

## Task 5: TCP SYN Scan

**Question 1:** After launching a TCP SYN scan, how many SYN-ACK packets are successfully received in AttackBox?  
**Answer:** `4`

**Question 2:** How many ports are open on the target machine?  
**Answer:** `4`

---

## Task 6: UDP Scan

**Question 1:** What is the state of port number 161 over UDP in the target machine?  
**Answer:** `closed`

**Question 2:** What is the service name according to Nmap on port 161?  
**Answer:** `snmp`

---

## Task 7: Fine-Tuning Scope and Performance

**Question 1:** What is the option to scan all the TCP ports between 5000 and 5500?  
**Answer:** `-p5000-5500`

**Question 2:** How can you ensure that Nmap will run at least 64 probes in parallel?  
**Answer:** `--min-parallelism=64`

**Question 3:** What option would you add to make Nmap very slow and paranoid?  
**Answer:** `-T0`

---

## Task 8: Summary

**Question:** Ensure you have noted all the scan options covered in this room. It is time to learn advanced port-scanning techniques by joining the Nmap Advanced Port Scans room.  
**Answer:** `No answer needed`

---

## 🧠 Summary of Key Learnings

- **Port States:** Nmap categorizes ports into six states: `open`, `closed`, `filtered`, `unfiltered`, `open|filtered`, and `closed|filtered`.
- **TCP Connect Scan (`-sT`):** Completes the full TCP 3-way handshake. Does not require root privileges. Slower and noisier (logged by target).
- **TCP SYN Scan (`-sS`):** "Half-open" scan. Sends SYN, receives SYN/ACK, then sends RST. Requires root privileges. Faster, stealthier, and the default when running as root.
- **UDP Scan (`-sU`):** Connectionless. Sends UDP packets. Open ports usually give no response, closed ports respond with an ICMP port unreachable (Type 3, Code 3).
- **Scan Optimization:** 
  - Target specific ports with `-p` (e.g., `-p22,80,443` or `-p5000-5500`).
  - Use `-F` to scan the top 100 ports quickly.
  - Use `-T0` to `-T5` for timing templates (`-T0` is paranoid/slow, `-T5` is insane/fast).
  - Control parallelism with `--min-parallelism` and `--max-rate`.