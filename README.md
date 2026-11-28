Vulnerability Scanning and Analysis

1. Objective

The objective was to scan Metasploitable 2 using Nessus Essentials and identify the security vulnerabilities found on the system.

2. Lab Setup

| Item             | Details            |
| ---------------- | ------------------ |
| Scanner          | Nessus Essentials  |
| Operating System | Kali Linux         |
| Target           | Metasploitable 2   |
| Target IP        | 192.168.56.103     |
| Platform         | Oracle VirtualBox  |
| Scan Type        | Basic Network Scan |
| Port Scan        | Common Ports       |

3. Scan

The target `192.168.56.103` was reachable from Kali Linux. A Basic Network Scan was performed using Nessus Essentials.

The scan completed successfully and identified vulnerabilities ranging from Critical to Low severity, along with several informational findings.

 4. Vulnerability Summary

| Severity      | Findings |
| ------------- | -------: |
| Critical      |        5 |
| High          |        3 |
| Medium        |       13 |
| Low           |        5 |
| Informational |       74 |
| **Total**     |  **100** |
The Nessus vulnerability page displayed 68 vulnerability entries. Some entries such as **SSL (Multiple Issues), SSH (Multiple Issues), HTTP (Multiple Issues), SMB (Multiple Issues)** group several individual issues together.



5. Critical Vulnerabilities

| No. | Vulnerability                                            | CVSS |
| --: | -------------------------------------------------------- | ---: |
|   1 | Canonical Ubuntu Linux SEoL (8.04.x)                     | 10.0 |
|   2 | VNC Server 'password' Password                           | 10.0 |
|   3 | SSL Version 2 and 3 Protocol Detection                   |  9.8 |
|   4 | Apache Tomcat AJP Connector Request Injection (Ghostcat) |  9.8 |
|   5 | Bind Shell Backdoor Detection                            |  9.8 |
|   6 | SSL (Multiple Issues)                                    |    — |

These findings represent the most serious weaknesses found during the scan. The old operating system, weak VNC configuration, outdated SSL protocols, vulnerable Tomcat AJP connector, and detected backdoor are the main issues requiring attention.


6. High Vulnerabilities

| No. | Vulnerability               | CVSS |
| --: | --------------------------- | ---: |
|   1 | NFS Shares World Readable   |  7.5 |
|   2 | rlogin Service Detection    |  7.5 |
|   3 | Samba Badlock Vulnerability |  7.5 |
|   4 | SSL (Multiple Issues)       |    — |

The High findings mainly involve insecure network services and weaknesses in Samba and SSL configuration.

 7. Medium Vulnerabilities

| No. | Vulnerability                         | CVSS |
| --: | ------------------------------------- | ---: |
|   1 | ISC Bind (Multiple Issues)            |    — |
|   2 | TLS Version 1.0 Protocol Detection    |  6.5 |
|   3 | Unencrypted Telnet Server             |  6.5 |
|   4 | SSL Anonymous Cipher Suites Supported |  5.9 |
|   5 | SSL DROWN Attack Vulnerability        |  5.9 |
|   6 | SSH (Multiple Issues)                 |    — |
|   7 | HTTP (Multiple Issues)                |    — |
|   8 | SMB (Multiple Issues)                 |    — |
|   9 | TLS (Multiple Issues)                 |    — |
|  10 | TLS (Multiple Issues)                 |    — |

8. Low Vulnerabilities

The following Low findings are visible in the screenshots:

| No. | Vulnerability                                       | CVSS |
| --: | --------------------------------------------------- | ---: |
|   1 | SSL/TLS Diffie-Hellman Modulus < 1024 Bits (Logjam) |  3.7 |
|   2 | X Server Detection                                  |  2.6 |
|   3 | ICMP Timestamp Request Remote Date Disclosure       |  2.1 |

Nessus identified 5 Low findings in total. The remaining Low entries are not clearly readable in the provided screenshots, so they should be taken directly from the Nessus page rather than guessed.



9. Informational Findings

The scan also reported **74 Informational findings**. These are mainly related to service and system detection rather than directly exploitable vulnerabilities.

Examples visible in the Nessus report include:

| Informational Finding                               |
| --------------------------------------------------- |
| SMB (Multiple Issues)                               |
| TLS (Multiple Issues)                               |
| DNS (Multiple Issues)                               |
| FTP (Multiple Issues)                               |
| VNC (Multiple Issues)                               |
| Apache HTTP Server (Multiple Issues)                |
| PHP (Multiple Issues)                               |
| RPC (Multiple Issues)                               |
| SSH (Multiple Issues)                               |
| RPC Services Enumeration                            |
| Service Detection                                   |
| Unknown Service Detection: Banner Retrieval         |
| Remote Services Not Using Post-Quantum Ciphers      |
| MySQL Server Detection                              |
| OpenSSL Detection                                   |
| RMI Registry Detection                              |
| AJP Connector Detection                             |
| Backported Security Patch Detection (FTP)           |
| Backported Security Patch Detection (WWW)           |
| Common Platform Enumeration (CPE)                   |
| Device Type                                         |
| Ethernet Card Manufacturer Detection                |
| Ethernet MAC Address                                |
| Network Scan Information                            |
| NFS Server Export List                              |
| OpenSSH Detection                                   |
| OS Fingerprints Detected                            |
| OS Identification                                   |
| OS Security Patch Assessment Not Available          |
| Patch Report                                        |
| PostgreSQL Server Detection                         |
| PostgreSQL STARTTLS Support                         |
| Samba Server Detection                              |
| Samba Version                                       |
| Service Detection (HELP Request)                    |
| Short's Harvest Now Decrypt Later                   |
| SMTP Server Detection                               |
| Target Credential Status by Authentication Protocol |
| TCP/IP Timestamps Supported                         |
| Telnet Server Detection                             |
| Traceroute Information                              |
| vsftpd Detection                                    |
| WebDAV Detection                                    |

10. Analysis

The scan shows that Metasploitable 2 contains several serious security weaknesses.

The most important findings are the **Critical and High vulnerabilities**. In particular, the outdated Ubuntu version, VNC password issue, SSL/TLS weaknesses, Apache Tomcat AJP vulnerability, Bind Shell backdoor, NFS permissions, rlogin, and Samba vulnerability increase the exposure of the system.

The Medium and Low findings mainly involve older protocols, insecure services, encryption weaknesses, and information disclosure.

The large number of Informational findings is expected because Nessus also records the services, operating system information, protocols, and technologies detected during the scan.

 
11. Conclusion

The Nessus scan of Metasploitable 2 was completed successfully. The scan reported **5 Critical, 3 High, 13 Medium, 5 Low, and 74 Informational findings**.

The results show that the target has a high number of security weaknesses, which is expected because Metasploitable 2 is intentionally designed as a vulnerable system for security testing. The Critical and High findings should receive the highest priority, followed by the Medium and Low findings.
