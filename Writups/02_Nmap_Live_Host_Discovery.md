# TryHackMe: Nmap Live Host Discovery Writeup

**Room Link:** [https://tryhackme.com/room/nmap01](https://tryhackme.com/room/nmap01)  
**Difficulty:** Easy  
**Tags:** Network Discovery, Nmap, ARP, ICMP, TCP, UDP

---

## Task 1: Introduction

**Question:** Some of these questions will require a static site to answer the task questions, while others will require the AttackBox.  
**Answer:** `No answer needed`

---

## Task 2: Subnetworks

**Question 1:** How many devices can see the ARP Request?  
**Answer:** `4`

**Question 2:** Did computer6 receive the ARP Request? (yea/nay)  
**Answer:** `nay`

**Question 3:** How many devices can see the ARP Request? (Second scenario)  
**Answer:** `4`

**Question 4:** Did computer6 reply to the ARP Request? (yea/nay)  
**Answer:** `yea`

---

## Task 3: Understanding Hosts Discovery Through TCP/IP Layer

**Question 1:** What type of packet did computer1 send before the ping?  
**Answer:** `ARP Request`

**Question 2:** What type of packet did computer1 receive before it was able to send the ping?  
**Answer:** `ARP Response`

**Question 3:** How many computers responded to the ping request?  
**Answer:** `1`

**Question 4:** What is the name of the first device that responded to the first ARP Request?  
**Answer:** `router`

**Question 5:** What is the name of the first device that responded to the second ARP Request?  
**Answer:** `computer5`

**Question 6:** Send another Ping Request. Did it require new ARP Requests? (yea/nay)  
**Answer:** `nay`

---

## Task 4: Enumerating Targets

**Question 1:** What is the first IP address Nmap would scan if you provided `10.10.12.13/29` as your target?  
**Answer:** `10.10.12.8`

**Question 2:** How many IP addresses will Nmap scan if you provide the following range: `10.10.0-255.101-125`?  
**Answer:** `6400`

---

## Task 5: Nmap Host Discovery Using ARP

**Question:** How many hosts are found alive after scanning the CONNECTION_IP/24?  
**Answer:** `1`

---

## Task 6: Nmap Host Discovery Using ICMP

**Question 1:** What is the option required to tell Nmap to use ICMP Timestamp to discover live hosts?  
**Answer:** `-PP`

**Question 2:** What is the option required to tell Nmap to use ICMP Address Mask to discover live hosts?  
**Answer:** `-PM`

**Question 3:** What is the option required to tell Nmap to use ICMP Echo to discover live hosts?  
**Answer:** `-PE`

---

## Task 7: Nmap Host Discovery Using TCP and UDP

**Question 1:** Which TCP ping scan still sends the packet type it is named after when run from an unprivileged account?  
**Answer:** `TCP SYN Ping`

**Question 2:** Which TCP ping scan needs a privileged account to send the packet type it is named after?  
**Answer:** `TCP ACK Ping`

**Question 3:** What option do you need to add to Nmap to run a TCP SYN ping scan on the telnet port?  
**Answer:** `-PS23`

---

## Task 8: Using Reverse-DNS Lookup

**Question:** We want Nmap to issue a reverse DNS lookup for every address in the target subnet, including hosts that don’t respond to host discovery, hoping the names reveal something about each system. Which option forces this? (Answer format: one Nmap option, including its leading dash.)  
**Answer:** `-R`

---

## Task 9: Summary

**Question:** Ensure you have noted all the Nmap options explained in this room. To continue learning about Nmap, please join the room Nmap Basic Port Scans, which introduces the basic types of port scans.  
**Answer:** `No answer needed`

---

## 🧠 Summary of Key Learnings

- **Host Discovery Layers:** Learned how Nmap uses different layers to find live hosts (Layer 2 ARP, Layer 3 ICMP, Layer 4 TCP/UDP).
- **ARP Scanning (`-PR`):** The fastest and most reliable method for local subnets. Cannot be blocked by firewalls because it operates at Layer 2.
- **ICMP Scanning:** 
  - `-PE`: Echo request (standard ping, easily blocked).
  - `-PP`: Timestamp request.
  - `-PM`: Address mask request.
- **TCP/UDP Scanning:**
  - `-PS`: TCP SYN Ping (default port 80). Works unprivileged by doing a full connect.
  - `-PA`: TCP ACK Ping. Requires root privileges.
  - `-PU`: UDP Ping. Relies on ICMP port unreachable replies for closed ports.
- **Target Specification:** Learned how to use CIDR (`/24`), ranges (`1-254`), and lists to specify targets.
- **Reverse DNS (`-R`):** Learned how to force DNS lookups for all targets to gather more intelligence, even for offline hosts.