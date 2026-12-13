# TryHackMe: Vulnversity Writeup

**Room Link:** [https://tryhackme.com/room/vulnversity](https://tryhackme.com/room/vulnversity)  
**Difficulty:** Easy  
**Tags:** Reconnaissance, Web App Attacks, Privilege Escalation, SUID

---

## Task 1: Deploy the machine

**Question:** Deploy the machine.  
**Answer:** `No answer needed`

---

## Task 2: Reconnaissance

**Question 1:** There are many Nmap "cheatsheets" online that you can use too.  
**Answer:** `No answer needed`

**Question 2:** Scan the box; how many ports are open?  
**Answer:** `6`

**Question 3:** What version of the squid proxy is running on the machine?  
**Answer:** `4.10`

**Question 4:** How many ports will Nmap scan if the flag `-p400` was used?  
**Answer:** `400`

**Question 5:** What is the most likely operating system this machine is running?  
**Answer:** `Ubuntu`

**Question 6:** What port is the web server running on?  
**Answer:** `3333`

**Question 7:** It's essential to ensure you are always doing your reconnaissance thoroughly before progressing. Knowing all open services (which can all be points of exploitation) is very important, don't forget that ports on a higher range might be open, so constantly scan ports after 1000 (even if you leave checking in the background).  
**Answer:** `No answer needed`

**Question 8:** What is the flag for enabling verbose mode using Nmap?  
**Answer:** `-v`

---

## Task 3: Locating directories using Gobuster

**Question 1:** I have successfully configured Gobuster.  
**Answer:** `No answer needed`

**Question 2:** What is the directory that has an upload form page?  
**Answer:** `/internal/`

---

## Task 4: Compromise the Webserver

**Question 1:** What common file type you'd want to upload to exploit the server is blocked? Try a couple to find out.  
**Answer:** `.php`

**Question 2:** I understand the Burpsuite tool and its purpose during pentesting.  
**Answer:** `No answer needed`

**Question 3:** What extension is allowed after running the above exercise?  
**Answer:** `.phtml`

**Question 4:** While completing the above exercise, I have successfully downloaded the PHP reverse shell.  
**Answer:** `No answer needed`

**Question 5:** What is the name of the user who manages the webserver?  
**Answer:** `bill`

**Question 6:** What is the user flag?  
**Answer:** `8bd7992fbe8a6ad22a63361004cfcedb`

---

## Task 5: Privilege Escalation

**Question 1:** On the system, search for all SUID files. Which file stands out?  
**Answer:** `/bin/systemctl`

**Question 2:** What is the root flag value?  
**Answer:** `a58ff8579f0a9270368d33a9966c7fd5`

---

## 🧠 Summary of Key Learnings

- **Reconnaissance:** Using Nmap (`-p- -sV`) to find all open ports and services. Discovered a web server on port 3333 and a Squid proxy on port 3128.
- **Directory Brute-forcing:** Using Gobuster to find hidden directories. Discovered `/internal/` which contained a file upload form.
- **Web Exploitation:** 
  - Intercepted the file upload request using Burp Suite.
  - Fuzzed file extensions (`.php`, `.php3`, `.php4`, `.php5`, `.phtml`).
  - Found that `.php` was blocked, but `.phtml` was allowed.
  - Uploaded a PHP reverse shell as `.phtml` and caught the connection using Netcat, gaining access as the `www-data` user.
- **Privilege Escalation (SUID):** 
  - Searched for SUID binaries using `find / -perm -u=s -type f 2>/dev/null`.
  - Found `/bin/systemctl` had the SUID bit set (this is a known GTFOBin).
  - Exploited it by creating a malicious service file that executed a reverse shell as root, allowing us to read `/root/root.txt`.