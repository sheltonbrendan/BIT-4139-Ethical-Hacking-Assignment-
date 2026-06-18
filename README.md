# BIT4139 — Ethical Hacking and Countermeasures: Network Penetration Testing Fundamentals

**Student:** Brendan Shelton Onyango
**Admission Number:** BSCCS/2024/55872
**Course:** Bachelor of Science in Computer Science
**Unit Code:** BIT4139
**Lecturer:** Michael Nyoro
**Semester:** Year 3, Semester 2

---

## Overview

This repository documents the practical assignments completed for the **Ethical Hacking and Countermeasures** unit. The activities cover the fundamental phases of penetration testing, including reconnaissance, footprinting, scanning, enumeration, vulnerability assessment, and web application security testing. All practical exercises were conducted in a controlled and authorized laboratory environment for educational purposes.

---

## Week 1–4: Network Fundamentals & Footprinting

### Installation and Setup

* Installed and configured Nmap/Zenmap on a local network.
* Connected through a Tenda router with IP address **192.168.0.1**.

### Host Discovery

* Performed network discovery using Nmap.
* Identified **14 active devices** on the network.
* Located the host machine at **192.168.0.102**.

### Port Scanning

* Conducted port scans on discovered devices.
* Identified **Port 80 (HTTP)** running a **GoAhead WebServer**.

### Service Detection

* Detected **VxWorks Operating System** on the router.
* Confirmed the router was one hop away from the host machine.

### Vulnerability Scanning

* Executed a full Nmap vulnerability assessment.
* No Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF), or file upload vulnerabilities were identified.

---

## Week 5: Information Gathering

### Target

**Kenya Revenue Authority (KRA) – kra.go.ke**
(Passive reconnaissance and OSINT techniques only)

### Tools Used

* WHOIS
* NSLOOKUP
* Wappalyzer
* crt.sh
* Have I Been Pwned
* Maltego

### Key Findings

* Gathered DNS and domain registration information.
* Identified multiple subdomains through Certificate Transparency records using crt.sh.
* IntelligenceX searches revealed:

  * 487 text files
  * 191 HTML files
  * 123 PDF documents
  * Database files containing credentials associated with the domain
* Verified a KRA email address appearing in six publicly known data breaches through Have I Been Pwned.
* Conducted an Nmap ACK scan which reported all 1000 scanned ports as filtered, indicating the presence of an active firewall.

---

## Week 6: Scanning, Enumeration and Vulnerability Assessment

### Network Configuration

* Documented the host machine's network adapter configuration.

### Port and Service Scanning

* Performed service version detection on the network.
* Detected Port 53 (DNS) in a filtered state.

### Operating System Detection

* Device identified as a Wireless Access Point (WAP) or printer.
* Possible operating systems included:

  * D-Link Embedded OS
  * HP Embedded OS
  * Linux Kernel 5.x

### SMB Enumeration

* Investigated SMB-related services.
* Ports 53/TCP and 10778/TCP were filtered.
* No accessible shared folders were identified.

### CVE Research

* Investigated vulnerabilities through the National Vulnerability Database (NVD), including:

  * **CVE-2026-4193** – High Severity (D-Link Access Control Vulnerability)
  * **CVE-2024-9194** – Critical Severity (SQL Injection Vulnerability in Octopus Server)

### Vulnerability Assessment Planning

Developed a structured assessment plan covering:

* Student and staff workstations
* Servers
* Learning Management Systems (LMS)
* Network infrastructure devices
* Wireless networks

### Vulnerability Management Framework

Established a framework consisting of:

1. Asset Inventory
2. Vulnerability Scanning
3. Risk Assessment
4. Patch Management
5. Reporting
6. Continuous Monitoring

### Vulnerability Tracking

* Created an Excel-based vulnerability tracking spreadsheet.
* Categorized findings using CVSS severity ratings.

---

## Week 7: Web Application Security & OWASP Top 10

### DVWA Setup

* Installed and configured Damn Vulnerable Web Application (DVWA) using XAMPP.
* Set the application security level to **Low** for testing purposes.

### OWASP Top 10 Research

* Studied and documented all ten OWASP Top 10 security risks.
* Included:

  * Definitions
  * Real-world examples
  * Potential impacts
  * Mitigation strategies

### OWASP ZAP Assessment

* Performed a web application security scan using OWASP ZAP.
* Identified missing security headers, including Content Security Policy (CSP), and other web security issues.

### Security Improvement Proposal

Recommended:

* Multi-Factor Authentication (MFA)
* Strong password policies
* Account lockout mechanisms
* Input validation controls
* Security logging and monitoring
* Patch management procedures

### Web Security Checklist

Created a 14-point checklist covering:

* Authentication
* Authorization
* Input Validation
* Session Management
* Encryption
* Logging
* Secure Configuration

### Secure Web Application Design Framework

Developed a six-phase secure development framework:

1. Security Requirements Analysis
2. Threat Modelling
3. Secure Coding Practices
4. Security Testing
5. Deployment Hardening
6. Continuous Monitoring

---

## Tools Used

| Tool              | Purpose                                                                |
| ----------------- | ---------------------------------------------------------------------- |
| Nmap / Zenmap     | Network discovery, port scanning, OS detection, vulnerability scanning |
| WHOIS / NSLOOKUP  | Passive DNS and domain reconnaissance                                  |
| Wappalyzer        | Technology fingerprinting                                              |
| crt.sh            | Certificate Transparency and subdomain enumeration                     |
| Have I Been Pwned | Credential breach verification                                         |
| IntelligenceX     | OSINT data leak investigations                                         |
| Maltego           | Link analysis and OSINT visualization                                  |
| DVWA              | Vulnerable web application testing                                     |
| OWASP ZAP         | Web application security scanning                                      |
| OpenVAS / Nikto   | Vulnerability assessment and security testing                          |

---

## Ethical Disclaimer

All scanning and testing activities documented in this repository were conducted in controlled laboratory environments, on authorized systems, or through passive Open-Source Intelligence (OSINT) techniques. No unauthorized access attempts were made against live production systems. This work was completed solely for academic and educational purposes as part of the BIT4139 coursework.

---

## Key Takeaways

* Passive reconnaissance can reveal significant organizational exposure without directly interacting with target systems.
* Firewalls provide an important first layer of defense but cannot eliminate risks associated with exposed credentials and leaked information.
* Continuous vulnerability scanning, CVE monitoring, and timely patch management are critical to maintaining a secure security posture.
* Effective web application security relies on multiple layers of protection rather than a single defensive control.
* Ethical hacking methodologies provide valuable insight into identifying, assessing, and mitigating cybersecurity risks before they can be exploited by malicious actors.
