# Linux, Security Tools & Reconnaissance

## Module 02

**Duration:** 10 December 2026 – 14 December 2026  
**Level:** Beginner  
**Domain:** Cybersecurity, Linux Administration, Network Security and Ethical Hacking

## About This Repository

This repository documents my learning journey in Linux fundamentals, cybersecurity tools, network reconnaissance, network analysis, and basic security auditing.

The purpose of this module was to understand Linux commands, explore essential security tools, perform controlled reconnaissance, examine network traffic, and learn how to identify and document potential security weaknesses.

All security testing activities are intended for personal learning, local labs, and systems for which permission has been granted.

## Key Learning Objectives

1. Learn Linux fundamentals, including files, directories, permissions, users, groups, processes, and basic security.
2. Understand passive and active reconnaissance.
3. Learn DNS and domain information gathering and network enumeration.
4. Explore essential cybersecurity tools such as Nmap, Wireshark, Burp Suite, and OWASP ZAP.
5. Build an understanding of a controlled reconnaissance and security testing lab.
6. Identify, analyze, and document potential security findings.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Ubuntu Linux | Linux command-line environment |
| Terminal | Executing Linux commands |
| Nmap | Network discovery and port scanning |
| Wireshark | Network traffic capture and analysis |
| Burp Suite | Web application security testing |
| OWASP ZAP | Web application vulnerability assessment |
| OWASP Juice Shop | Intentionally vulnerable application for security practice |
| Git and GitHub | Version control and project documentation |

## Practical Topics Covered

### 1. Linux Fundamentals

- Linux directory and file management.
- Basic terminal commands.
- File permissions and ownership.
- Users and groups.
- Process management.
- System and network information.
- Basic Linux security concepts.

### 2. Reconnaissance

- Introduction to cybersecurity reconnaissance.
- Passive and active reconnaissance.
- DNS and domain information gathering.
- Network enumeration.
- Information collection and documentation.
- Understanding authorized reconnaissance.

### 3. Network Scanning with Nmap

- Introduction to Nmap.
- Checking Nmap installation and version.
- Localhost scanning.
- Port scanning.
- Service and version detection.
- Understanding scan results.

Example commands:

```bash
nmap --version
nmap 127.0.0.1
nmap -sV 127.0.0.1
nmap -p 1-1000 127.0.0.1
```

### 4. Network Traffic Analysis with Wireshark

- Introduction to packet analysis.
- Capturing network traffic.
- Understanding network protocols.
- Examining packet information.
- Applying display filters.
- Identifying basic network communication patterns.

### 5. Web Application Security Testing

- Introduction to web application security.
- Understanding HTTP requests and responses.
- Exploring Burp Suite.
- Intercepting and examining web requests.
- Introduction to OWASP ZAP.
- Understanding common web application security weaknesses.
- Practicing in the local OWASP Juice Shop environment.

### 6. Network Security Auditing

- Checking network interfaces and routing information.
- Identifying listening ports and services.
- Examining firewall status using UFW.
- Checking running system services.
- Identifying available software updates.
- Understanding vulnerability assessment.
- Learning about Greenbone/OpenVAS.
- Understanding security findings and risk severity.
- Preparing a security audit report.

## Learning Environment

**Operating System:** Ubuntu 26.04.1 LTS  
**Environment:** Windows Subsystem for Linux 2 (WSL2)  
**Architecture:** x86-64

The practical exercises were performed in an Ubuntu environment using Linux command-line tools and authorized local testing environments.


## Key Learning Outcomes

After completing this module, I gained practical familiarity with:

- Working with the Linux terminal.
- Managing files, directories, users, and permissions.
- Understanding passive and active reconnaissance.
- Using Nmap for basic network scanning.
- Analyzing network packets using Wireshark.
- Understanding web traffic interception with Burp Suite.
- Exploring web application security testing with OWASP ZAP.
- Inspecting network services, ports, and firewall configurations.
- Understanding vulnerability assessment and security reporting.
- Documenting cybersecurity learning through GitHub.

## Security and Ethical Usage

Cybersecurity tools must be used responsibly.

- Perform scans only on systems you own or have explicit permission to test.
- Use intentionally vulnerable applications for security practice.
- Do not access or modify unauthorized systems.
- Avoid collecting or sharing sensitive information.
- Follow responsible disclosure practices when reporting vulnerabilities.

## Conclusion

This module provided a foundation in Linux, reconnaissance, network security, and essential cybersecurity tools.

Through practical exercises and documentation, I developed an understanding of how security professionals inspect systems, analyze network activity, explore web application security, and document potential security issues.

This repository serves as a record of my learning progress and a foundation for further cybersecurity studies.

---

## Module 03 – Reconnaissance & Information Gathering

This module focuses on understanding reconnaissance techniques used to collect information about target systems, networks, and organisations during the initial stages of security assessment.

**Key Topics Covered:**
- Introduction to reconnaissance.
- Passive and active reconnaissance.
- Information gathering techniques.
- OSINT (Open-Source Intelligence).
- Domain and DNS information gathering.
- WHOIS lookup.
- IP address and network information.
- Subdomain discovery.
- Identifying publicly available information.
- Reconnaissance tools and techniques.

**Learning Outcome:** Understand how information is collected and analysed to identify potential security weaknesses before conducting further security assessments.

---

##  Module 04 – Ethical Hacking & Vulnerability Assessment

This module focuses on identifying, analysing, evaluating, and prioritising security vulnerabilities using ethical hacking methodologies.

**Key Topics Covered:**
- Ethical hacking fundamentals.
- Ethical hacking lifecycle.
- Asset discovery.
- Vulnerability assessment.
- Threat modelling.
- CVE (Common Vulnerabilities and Exposures).
- CVSS (Common Vulnerability Scoring System).
- Credential testing and password security.
- Vulnerability prioritisation.
- Vulnerability scanning vs penetration testing.
- Practical vulnerability assessment lab.
- Security assessment reporting.
- Risk classification and remediation planning.

**Learning Outcome:** Understand how to identify vulnerabilities, assess security risks, prioritise weaknesses, and recommend appropriate remediation measures.

---

##  Module 05 – Defensive Security & Incident Response

This module focuses on protecting systems, detecting cyber threats, monitoring security activities, and responding to cybersecurity incidents.

**Key Topics Covered:**
- Defensive security fundamentals.
- CIA Triad and Defence in Depth.
- Security Operations Center (SOC).
- Security events, alerts, incidents, and breaches.
- Incident Response Lifecycle (NIST and SANS).
- Security logs and monitoring.
- SIEM fundamentals.
- Event correlation.
- Threat detection and Indicators of Compromise (IoCs).
- MITRE ATT&CK Framework.
- Cyber Kill Chain and Threat Intelligence.
- Endpoint security and hardening.
- Firewalls and Access Control Lists (ACLs).
- IDS and IPS.
- Identity and Access Management (IAM).
- Security incident investigation lab.
- Incident response playbooks.
- Security incident reporting and documentation.

**Learning Outcome:** Understand how to monitor systems, investigate suspicious activities, identify security threats, analyse logs, and implement appropriate incident response procedures.

---

## Skills & Knowledge Developed

- Cybersecurity Fundamentals
- Reconnaissance and Information Gathering
- Ethical Hacking Methodologies
- Vulnerability Identification and Assessment
- Security Risk Analysis
- Defensive Security
- Security Monitoring and Log Analysis
- SIEM and Threat Detection
- Incident Investigation and Response
- Security Documentation and Reporting

## Overall Learning Objective

Develop practical cybersecurity knowledge by understanding how security information is gathered, vulnerabilities are identified, risks are assessed, and security incidents are detected and handled.

**Repository Purpose:** To maintain organised cybersecurity learning notes, practical exercises, command references, and documentation for future learning and revision.

---

*Documentation maintained as part of cybersecurity training and hands-on learning.*

