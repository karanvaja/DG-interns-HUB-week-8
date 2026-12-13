# TryHackMe: Nmap Writeup

**Room Link:** [https://tryhackme.com/room/furthernmap](https://tryhackme.com/room/furthernmap)  
**Difficulty:** Easy  
**Tags:** Enumeration, Nmap, Network Scanning, Reconnaissance  

---

## Task 1: Deploy

**Question:** Deploy the attached VM.  
**Answer:** *No answer needed (Machine started).*

> **Note:** Started both the AttackBox and the Lab Machine to prepare for the practical tasks.

---

## Task 2: Introduction

**Question 1:** What networking constructs are used to direct traffic to the right application on a server?  
**Answer:** `Ports`

**Question 2:** How many of these are available on any network-enabled computer?  
**Answer:** `65535`

**Question 3:** [Research] How many of these are considered "well-known"? (These are the "standard" numbers mentioned in the task)  
**Answer:** `1024`

---

## Task 3: Nmap Switches

**Question 1:** What is the first switch listed in the help menu for a 'Syn Scan'?  
**Answer:** `-sS`

**Question 2:** Which switch would you use for a "UDP scan"?  
**Answer:** `-sU`

**Question 3:** If you wanted to detect which operating system the target is running on, which switch would you use?  
**Answer:** `-O`

**Question 4:** Nmap provides a switch to detect the version of the services running on the target. What is this switch?  
**Answer:** `-sV`

**Question 5:** The default output provided by nmap often does not provide enough information for a pentester. How would you increase the verbosity?  
**Answer:** `-v`

**Question 6:** Verbosity level one is good, but verbosity level two is better! How would you set the verbosity level to two?  
*(Note: it's highly advisable to always use at least this option)*  
**Answer:** `-vv`

**Question 7:** What switch would you use to save the nmap results in three major formats?  
**Answer:** `-oA`

**Question 8:** What switch would you use to save the nmap results in a "normal" format?  
**Answer:** `-oN`

**Question 9:** A very useful output format: how would you save results in a "grepable" format?  
**Answer:** `-oG`

**Question 10:** Sometimes the results we're getting just aren't enough. If we don't care about how loud we are, we can enable "aggressive" mode. How would you activate this setting?  
**Answer:** `-A`

**Question 11:** Nmap offers five levels of "timing" template. How would you set the timing template to level 5?  
**Answer:** `-T5`

**Question 12:** How would you tell nmap to only scan port 80?  
**Answer:** `-p 80`

**Question 13:** How would you tell nmap to scan ports 1000-1500?  
**Answer:** `-p 1000-1500`

**Question 14:** How would you tell nmap to scan *all* ports?  
**Answer:** `-p-`

**Question 15:** How would you activate a script from the nmap scripting library?  
**Answer:** `--script`

**Question 16:** How would you activate all of the scripts in the "vuln" category?  
**Answer:** `--script=vuln`

---

## Task 4: Scan Types Overview

**Question:** Read the Scan Types Introduction.  
**Answer:** *No answer needed.*

---

## Task 5: TCP Connect Scans

**Question 1:** Which RFC defines the appropriate behaviour for the TCP protocol?  
**Answer:** `RFC 9293`

**Question 2:** If a port is closed, which flag should the server send back to indicate this?  
**Answer:** `RST`

---

## Task 6: SYN Scans

**Question 1:** There are two other names for a SYN scan, what are they?  
**Answer:** `Half-Open, Stealth`

**Question 2:** Can Nmap use a SYN scan without Sudo permissions (Y/N)?  
**Answer:** `N`

---

## Task 7: UDP Scans

**Question 1:** If a UDP port doesn't respond to an Nmap scan, what will it be marked as?  
**Answer:** `open|filtered`

**Question 2:** When a UDP port is closed, by convention the target should send back a "port unreachable" message. Which protocol would it use to do so?  
**Answer:** `ICMP`

---

## Task 8: NULL, FIN and Xmas

**Question 1:** Which of the three shown scan types uses the URG flag?  
**Answer:** `xmas`

**Question 2:** Why are NULL, FIN and Xmas scans generally used?  
**Answer:** `Firewall Evasion`

**Question 3:** Which common OS may respond to a NULL, FIN or Xmas scan with a RST for every port?  
**Answer:** `Microsoft Windows`

---

## Task 9: ICMP Network Scanning

**Question:** How would you perform a ping sweep on the 172.16.x.x network (Netmask: 255.255.0.0) using Nmap? (CIDR notation)  
**Answer:** `nmap -sn 172.16.0.0/16`

---

## Task 10: NSE Scripts Overview

**Question 1:** What language are NSE scripts written in?  
**Answer:** `Lua`

**Question 2:** Which category of scripts would be a very bad idea to run in a production environment?  
**Answer:** `intrusive`

---

## Task 11: Working with the NSE

**Question:** What optional argument can the `ftp-anon.nse` script take?  
**Answer:** `maxlist`

---

## Task 12: Searching for Scripts

**Question 1:** Search for "smb" scripts in the `/usr/share/nmap/scripts/` directory using either of the demonstrated methods. What is the filename of the script which determines the underlying OS of the SMB server?  
**Answer:** `smb-os-discovery.nse`

**Question 2:** Read through this script. What does it depend on?  
**Answer:** `smb-brute`

---

## Task 13: Firewall Evasion

**Question 1:** Which simple (and frequently relied upon) protocol is often blocked, requiring the use of the `-Pn` switch?  
**Answer:** `ICMP`

**Question 2:** [Research] Which Nmap switch allows you to append an arbitrary length of random data to the end of packets?  
**Answer:** `--data-length`

---

## Task 14: Practical

**Question 1:** Does the target IP respond to ICMP echo (ping) requests (Y/N)?  
**Answer:** `N`

**Question 2:** Perform an Xmas scan on the first 999 ports of the target -- how many ports are shown to be open or filtered?  
**Answer:** `999`

**Question 3:** There is a reason given for this -- what is it?  
*(Note: The answer will be in your scan results. Think carefully about which switches to use -- and read the hint before asking for help!)*  
**Answer:** `No Response`

**Question 4:** Perform a TCP SYN scan on the first 5000 ports of the target -- how many ports are shown to be open?  
**Answer:** `5`

**Question 5:** Open Wireshark and perform a TCP Connect scan against port 80 on the target, monitoring the results. Make sure you understand what's going on. Deploy the `ftp-anon` script against the box. Can Nmap login successfully to the FTP server on port 21? (Y/N)  
**Answer:** `Y`

---

## Task 15: Conclusion

**Question:** Read the conclusion.  
**Answer:** *No answer needed.*

---

## 🧠 Summary of Key Learnings

- **Port Scanning Basics:** Understood the difference between TCP Connect (`-sT`), SYN "Stealth" (`-sS`), and UDP (`-sU`) scans.
- **Firewall Evasion:** Learned how to bypass ICMP blocks using `-Pn` and how to use malformed packets (NULL, FIN, Xmas) or packet fragmentation (`-f`, `--data-length`) to evade IDS/firewalls.
- **NSE (Nmap Scripting Engine):** Learned that scripts are written in Lua, how to find them locally (`/usr/share/nmap/scripts/`), and how to run them by category (`--script=vuln`, `--script=safe`) or by name.
- **Output Management:** Emphasized the importance of saving scans using `-oA`, `-oN`, and `-oG` to avoid re-scanning and to keep records for reporting.