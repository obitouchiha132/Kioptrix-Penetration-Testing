# Kioptrix Level 1, 2 & 3 – Penetration Testing

## Project Overview

This project documents hands-on penetration testing performed on Kioptrix Level 1, Level 2, and Level 3 vulnerable machines in a controlled local lab environment.

The objective was to identify security vulnerabilities, perform reconnaissance and enumeration, exploit vulnerable services, and obtain root-level access.

## Lab Environment

- Attacker Machine: Kali Linux
- Target Machines: Kioptrix Level 1, 2, and 3
- Environment: Local Virtual Lab

## Tools Used

- Nmap
- Netdiscover
- Gobuster
- Netcat
- SSH
- CrackStation
- HT Editor
- Firefox
- Kali Linux

## Kioptrix Level 1

### Vulnerabilities Identified
- Outdated Apache HTTP Server and OpenSSL services.
- Vulnerable Samba 2.2.1a service.
- Samba trans2open Remote Code Execution.

### Result
Successfully exploited the vulnerable Samba service and obtained remote root shell access.

## Kioptrix Level 2

### Vulnerabilities Identified
- SQL Injection in the authentication mechanism.
- Command Injection in the administrative console.
- Outdated Linux kernel vulnerable to local privilege escalation.

### Result
Chained SQL Injection and Command Injection to obtain remote shell access as the Apache user. Further exploitation of the outdated kernel resulted in root access.

## Kioptrix Level 3

### Vulnerabilities Identified
- LotusCMS Remote Command Execution.
- Sensitive credentials stored in plaintext.
- Weak MD5 password hashing.
- Weak user passwords.
- Misconfigured sudo permissions.

### Result
Obtained shell access through the vulnerable application, identified exposed credentials, gained SSH access, and escalated privileges to root.

## Methodology

1. Reconnaissance and Host Discovery
2. Port Scanning and Service Enumeration
3. Vulnerability Identification
4. Exploitation
5. Credential Discovery
6. SSH and Shell Access
7. Privilege Escalation
8. Root Access
9. Documentation and Remediation

## Key Learning Outcomes

- Practical experience with network reconnaissance and enumeration.
- Identifying outdated and vulnerable services.
- Understanding SQL Injection and Command Injection.
- Exploiting vulnerable services in controlled lab environments.
- Understanding credential security and Linux privilege escalation.
- Documenting penetration testing findings and remediation recommendations.

## Project Report

[View Complete Kioptrix Penetration Testing Report (PDF)](kioptrix-Report.pdf)

## Disclaimer

All testing was performed against intentionally vulnerable Kioptrix machines in an isolated local lab environment for educational purposes only.
