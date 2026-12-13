# Hands-On Task 1: Enumerate Metasploitable 2

## 1. Execution Details
- **Command Run:** `nmap -sV -sC -p- 192.168.56.102 -oN nmap_scan.txt`
- **Target IP:** `192.168.56.102`
- **Date:** 2026-12-11
- **Tool Used:** Nmap 7.99 (Kali Linux)
- **Scan Duration:** 159.13 seconds

## 2. Nmap Output Screenshots

 ![Nmap Scan Part 1](nmap_output_1.png)
![Nmap Scan Part 1](nmap_output_2.png)
![Nmap Scan Part 1](nmap_output_3.png)
![Nmap Scan Part 1](nmap_output_4.png)
## 3. Findings Table

Below is the comprehensive table of discovered services, versions, suspected CVEs, and Metasploit module availability based on the scan results.

| Port | Service Name | Version | Suspected CVE(s) | Metasploit Module? |
| :--- | :--- | :--- | :--- | :--- |
| **21/tcp** | ftp | vsftpd 2.3.4 | CVE-2011-2523 (Backdoor command execution) | Yes (`exploit/unix/ftp/vsftpd_234_backdoor`) |
| **22/tcp** | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 | CVE-2008-0166 (Weak PRNG / Predictable Keys) | Yes (`auxiliary/scanner/ssh/ssh_login`) |
| **23/tcp** | telnet | Linux telnetd | Cleartext credentials (No specific CVE, but severe misconfiguration) | Yes (`auxiliary/scanner/telnet/telnet_login`) |
| **25/tcp** | smtp | Postfix smtpd | CVE-1999-0524 (Information Disclosure) | Yes (`auxiliary/scanner/smtp/smtp_enum`) |
| **53/tcp** | domain | ISC BIND 9.4.2 | CVE-2008-1447 (DNS Cache Poisoning) | Yes (`auxiliary/gather/dns_enum`) |
| **80/tcp** | http | Apache httpd 2.2.8 (Ubuntu) DAV/2 | CVE-2017-15715 (Filename bypass) / Various | Yes (`exploit/multi/http/php_cgi_arg_injection`) |
| **111/tcp** | rpcbind | 2 (RPC #100000) | N/A (Usually used for enumeration) | Yes (`auxiliary/scanner/portscan/rpc_scan`) |
| **139/tcp** | netbios-ssn | Samba smbd 3.X - 4.X | CVE-2007-2447 (Username map script command injection) | Yes (`exploit/multi/samba/usermap_script`) |
| **445/tcp** | netbios-ssn | Samba smbd 3.0.20-Debian | CVE-2017-7494 (SambaCry - Remote Code Execution) | Yes (`exploit/linux/samba/is_known_pipename`) |
| **512/tcp** | exec | netkit-rsh rexecd | Trusts `.rhosts` (Misconfiguration) | Yes (`auxiliary/scanner/rsh/rsh_login`) |
| **513/tcp** | login | rlogind | Cleartext credentials | Yes (`auxiliary/scanner/rlogin/rlogin_login`) |
| **514/tcp** | shell | Netkit rshd | Cleartext credentials | Yes (`auxiliary/scanner/rsh/rsh_login`) |
| **1099/tcp** | java-rmi | GNU Classpath grmiregistry | CVE-2011-3556 (RMI Registry Bypass) | Yes (`exploit/multi/misc/java_rmi_server`) |
| **1524/tcp** | bindshell | Metasploitable root shell | Misconfiguration (Root shell left open) | Yes (`exploit/multi/handler` - just use `nc`) |
| **2049/tcp** | nfs | 2-4 (RPC #100003) | Misconfigured exports (Unauthenticated mount) | Yes (`auxiliary/scanner/nfs/nfsmount`) |
| **2121/tcp** | ftp | ProFTPD 1.3.1 | CVE-2010-4221 (Remote Code Execution) | Yes (`exploit/unix/ftp/proftpd_133c_backdoor`) |
| **3306/tcp** | mysql | MySQL 5.0.51a-3ubuntu5 | CVE-2012-2122 (Authentication bypass) | Yes (`auxiliary/scanner/mysql/mysql_login`) |
| **3632/tcp** | distccd | distccd v1 ((GNU) 4.2.4) | CVE-2004-2687 (Arbitrary command execution) | Yes (`exploit/unix/misc/distcc_exec`) |
| **5432/tcp** | postgresql | PostgreSQL DB 8.3.0 - 8.3.7 | CVE-2007-3280 (Command injection via `dbname`) | Yes (`exploit/linux/postgres/postgres_payload`) |
| **5900/tcp** | vnc | VNC (protocol 3.3) | Weak/No password (VNC Authentication 2) | Yes (`auxiliary/scanner/vnc/vnc_login`) |
| **6000/tcp** | X11 | (access denied) | Misconfigured X11 access | Yes (`auxiliary/gather/x11_enum`) |
| **6667/tcp** | irc | UnrealIRCd | CVE-2010-2075 (Backdoor command execution) | Yes (`exploit/unix/irc/unreal_ircd_3281_backdoor`) |
| **6697/tcp** | irc | UnrealIRCd | (Same as above) | Yes (`exploit/unix/irc/unreal_ircd_3281_backdoor`) |
| **8009/tcp** | ajp13 | Apache Jserv (Protocol v1.3) | CVE-2020-1938 (Ghostcat - File Read/Inclusion) | Yes (`auxiliary/admin/http/tomcat_ghostcat`) |
| **8180/tcp** | http | Apache Tomcat/Coyote JSP engine 1.1 | CVE-2007-0450 (Directory Traversal) | Yes (`exploit/multi/http/tomcat_mgr_deploy`) |
| **8787/tcp** | drb | Ruby DRb RMI (Ruby 1.8) | CVE-2007-1558 (Command execution) | Yes (`exploit/multi/misc/ruby_imap_server`) |
| **33941/tcp**| mountd | 1-3 (RPC #100005) | N/A | Yes (`auxiliary/scanner/nfs/nfsmount`) |
| **46791/tcp**| java-rmi | GNU Classpath grmiregistry | N/A | Yes (`exploit/multi/misc/java_rmi_server`) |
| **50075/tcp**| status | 1 (RPC #100024) | N/A | N/A |
| **55778/tcp**| nlockmgr | 1-4 (RPC #100021) | N/A | N/A |

## 4. Key Observations from Nmap Scripts (`-sC`)

- **FTP (Port 21):** Nmap explicitly identified `vsftpd 2.3.4`. The script also confirmed `ftp-anon: Anonymous FTP login allowed (FTP code 230)`. This version is notoriously known for a malicious backdoor (CVE-2011-2523).
- **SMB (Ports 139/445):** Nmap script `smb-os-discovery` identified:
  - `OS: Unix (Samba 3.0.20-Debian)`
  - `NetBIOS computer name: metasploitable`
  - `Domain name: localdomain`
  - Message signing is `disabled (dangerous, but default)`. This makes it vulnerable to SMB relay attacks and specific Samba exploits.
- **MySQL (Port 3306):** The `mysql-info` script revealed:
  - `Protocol: 10`
  - `Version: 5.0.51a-3ubuntu5`
  - `Salt: MESR$Wl8pP}G3g/Q*zK` (Information leaked).
- **VNC (Port 5900):** The `vnc-info` script confirmed `Protocol version: 3.3` and `Security types: VNC Authentication (2)`. Often this can be brute-forced if weak credentials are set.
- **Tomcat (Port 8180):** The `http-title` script revealed `Apache Tomcat/5.5`. This older version may have default credentials (e.g., `tomcat:tomcat`) allowing deployment of a malicious WAR file.
- **Distccd (Port 3632):** Found running `distccd v1 ((GNU) 4.2.4 (Ubuntu 4.2.4-1ubuntu4))`. This is highly susceptible to command execution vulnerabilities.

## 5. Conclusion
The Metasploitable 2 machine is intentionally vulnerable. Almost every open port presents a direct path to remote code execution, information disclosure, or privilege escalation. 

The most critical immediate targets for exploitation (which have highly reliable Metasploit modules) are:
1. **vsftpd 2.3.4 (Port 21)** - Backdoor.
2. **Samba (Ports 139/445)** - `usermap_script` exploit.
3. **UnrealIRCd (Port 6667)** - Backdoor.
4. **distccd (Port 3632)** - Remote command execution.