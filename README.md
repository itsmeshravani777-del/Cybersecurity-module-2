# Cybersecurity Learning Repository

A structured collection of cybersecurity learning notes, practical exercises, command references, security tools, and technical documentation developed through hands-on learning.

---

## About This Repository

This repository documents my learning journey in **Linux fundamentals, reconnaissance, network security, ethical hacking, vulnerability assessment, defensive security, and incident response**.

The objective is to develop a practical understanding of cybersecurity concepts, explore industry-relevant tools, perform security assessments in authorised environments, and document the techniques used to identify, analyse, and address potential security weaknesses.

The repository is organised into learning modules containing theoretical notes, practical exercises, command examples, tool references, and key learning outcomes. It also serves as a reference for revision and continued development of cybersecurity skills.

All practical activities are intended for personal learning, controlled lab environments, and systems for which explicit permission has been granted.

---

## Modules Overview

| Module | Title | Main Focus |
|---|---|---|
| Module 02 | Linux, Security Tools & Reconnaissance | Linux fundamentals, reconnaissance, network analysis, and security tools |
| Module 03 | Reconnaissance & Information Gathering | Passive and active reconnaissance, OSINT, and information collection |
| Module 04 | Ethical Hacking & Vulnerability Assessment | Ethical hacking methodologies, vulnerability identification, and risk assessment |
| Module 05 | Defensive Security & Incident Response | Security monitoring, threat detection, incident investigation, and response |

---

## Module 02 – Linux, Security Tools & Reconnaissance

### Overview

This module establishes a foundation in Linux administration, cybersecurity tools, network reconnaissance, network traffic analysis, and basic security auditing.

It introduces essential Linux commands and security utilities while providing practical experience in inspecting network activity, exploring web application security, and identifying potential security weaknesses in authorised environments.

### Key Topics Covered

**1. Linux Fundamentals**
- Linux directory and file management.
- Basic terminal commands.
- File permissions and ownership.
- User and group management.
- Process management.
- System and network information.
- Basic Linux security concepts.

**2. Reconnaissance**
- Introduction to cybersecurity reconnaissance.
- Passive and active reconnaissance.
- DNS and domain information gathering.
- Network enumeration.
- Information collection and documentation.
- Understanding authorised reconnaissance.

**3. Network Scanning with Nmap**
- Introduction to Nmap.
- Installation and version verification.
- Localhost scanning.
- Port scanning.
- Service and version detection.
- Understanding and interpreting scan results.

Example commands:

```bash
nmap --version
nmap 127.0.0.1
nmap -sV 127.0.0.1
nmap -p 1-1000 127.0.0.1
```

**4. Network Traffic Analysis with Wireshark**
- Introduction to packet analysis.
- Network traffic capture.
- Understanding network protocols.
- Examining packet information.
- Applying display filters.
- Identifying basic network communication patterns.

**5. Web Application Security Testing**
- Introduction to web application security.
- Understanding HTTP requests and responses.
- Exploring Burp Suite.
- Intercepting and examining web requests.
- Introduction to OWASP ZAP.
- Understanding common web application security weaknesses.
- Practising in the OWASP Juice Shop environment.

**6. Network Security Auditing**
- Inspecting network interfaces and routing information.
- Identifying listening ports and services.
- Checking firewall status using UFW.
- Examining running system services.
- Checking available software updates.
- Introduction to vulnerability assessment.
- Exploring Greenbone/OpenVAS.
- Understanding security findings and risk severity.
- Preparing a basic security audit report.

### Learning Environment

- **Operating System:** Ubuntu 26.04.1 LTS
- **Environment:** Windows Subsystem for Linux 2 (WSL2)
- **Architecture:** x86-64

### Learning Outcomes

- Gained familiarity with Linux commands and system administration.
- Understood file permissions, users, groups, and processes.
- Learned the fundamentals of passive and active reconnaissance.
- Used Nmap for basic network scanning.
- Explored packet capture and analysis using Wireshark.
- Understood HTTP traffic interception using Burp Suite.
- Explored web application security testing with OWASP ZAP.
- Learned basic network inspection and security auditing.
- Developed an understanding of vulnerability assessment and reporting.

---

## Module 03 – Reconnaissance & Information Gathering

### Overview

This module focuses on reconnaissance techniques used to collect information about target systems, networks, and organisations during the initial stages of a security assessment.

It introduces methods of gathering publicly available information and examining domain, DNS, IP address, and network-related details to understand a target's potential exposure.

### Key Topics Covered

- Introduction to reconnaissance.
- Passive and active reconnaissance.
- Information-gathering techniques.
- OSINT (Open-Source Intelligence).
- Domain and DNS information gathering.
- WHOIS lookup.
- IP address and network information.
- Subdomain discovery.
- Identification of publicly available information.
- Reconnaissance tools and techniques.

### Learning Outcomes

- Understood the purpose of reconnaissance in cybersecurity.
- Differentiated between passive and active reconnaissance.
- Learned how OSINT supports information gathering.
- Explored domain, DNS, WHOIS, and IP-related information.
- Developed an understanding of how collected information can reveal potential security weaknesses.

---

## Module 04 – Ethical Hacking & Vulnerability Assessment

### Overview

This module introduces ethical hacking methodologies and vulnerability assessment techniques used to identify, analyse, evaluate, and prioritise security weaknesses.

It focuses on understanding the ethical hacking lifecycle, discovering assets, evaluating vulnerabilities, assessing risks, and preparing appropriate remediation recommendations.

### Key Topics Covered

- Ethical hacking fundamentals.
- Ethical hacking lifecycle.
- Asset discovery.
- Vulnerability assessment.
- Threat modelling.
- CVE (Common Vulnerabilities and Exposures).
- CVSS (Common Vulnerability Scoring System).
- Credential testing and password security.
- Vulnerability prioritisation.
- Vulnerability scanning versus penetration testing.
- Practical vulnerability assessment lab.
- Security assessment reporting.
- Risk classification and remediation planning.

### Learning Outcomes

- Understood the fundamentals and lifecycle of ethical hacking.
- Learned how assets and vulnerabilities are identified.
- Explored threat modelling and vulnerability classification.
- Understood CVE and CVSS.
- Learned the importance of secure credentials and password practices.
- Differentiated vulnerability scanning from penetration testing.
- Developed an understanding of risk prioritisation and remediation.
- Learned how to document and communicate security assessment findings.

---

## Module 05 – Defensive Security & Incident Response

### Overview

This module focuses on protecting systems and networks, monitoring security activities, detecting potential cyber threats, investigating suspicious behaviour, and responding to cybersecurity incidents.

It introduces defensive security practices, security monitoring technologies, threat detection concepts, and structured incident response procedures used to improve an organisation's security posture.

### Key Topics Covered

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
- Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS).
- Identity and Access Management (IAM).
- Security incident investigation lab.
- Incident response playbooks.
- Security incident reporting and documentation.

### Learning Outcomes

- Understood defensive security principles and security operations.
- Learned how security events, alerts, and incidents are distinguished.
- Explored security logs, monitoring, and SIEM fundamentals.
- Developed an understanding of threat detection and IoCs.
- Learned about common defensive technologies and access controls.
- Explored structured incident investigation and response procedures.
- Understood the importance of incident documentation and reporting.

---

## Tools & Technologies

The following tools and technologies are explored throughout the learning modules:

| Tool / Technology | Purpose |
|---|---|
| Ubuntu Linux | Linux command-line and system administration environment |
| Terminal | Executing commands and managing the system |
| Nmap | Network discovery and port scanning |
| Wireshark | Network traffic capture and packet analysis |
| Burp Suite | Web application security testing |
| OWASP ZAP | Web application vulnerability assessment |
| OWASP Juice Shop | Intentionally vulnerable web application for security practice |
| Greenbone/OpenVAS | Vulnerability scanning and assessment |
| UFW | Linux firewall management |
| Git | Version control |
| GitHub | Source code and learning documentation management |

---

## Skills & Knowledge Developed

Through these modules and practical exercises, I am developing knowledge and practical familiarity in:

- Linux Fundamentals and System Administration
- Cybersecurity Fundamentals
- Reconnaissance and Information Gathering
- OSINT Techniques
- Network Scanning and Enumeration
- Network Traffic and Packet Analysis
- Web Application Security Testing
- Ethical Hacking Methodologies
- Vulnerability Identification and Assessment
- Security Risk Analysis and Prioritisation
- Defensive Security Principles
- Security Monitoring and Log Analysis
- SIEM Fundamentals and Threat Detection
- Incident Investigation and Response
- Security Auditing and Documentation
- Technical Reporting and GitHub Version Control

---

## Security and Ethical Usage

Cybersecurity knowledge and tools must be used responsibly and ethically.

- Perform scans and security tests only on systems you own or have explicit permission to assess.
- Use intentionally vulnerable applications and controlled labs for practical exercises.
- Do not access, modify, disrupt, or exploit unauthorised systems.
- Avoid collecting, exposing, or sharing sensitive information.
- Follow responsible disclosure practices when reporting vulnerabilities.
- Comply with applicable laws, policies, and security guidelines.

---

## Overall Learning Objective

The overall objective of this repository is to build a strong foundation in cybersecurity by understanding how systems and networks operate, how information is gathered, how vulnerabilities are identified and assessed, and how security threats are detected and handled.

Through structured learning modules and hands-on practice, this repository supports the development of technical knowledge, practical problem-solving skills, responsible security practices, and professional documentation habits.

---

## Repository Purpose

This repository serves as a central record of my cybersecurity learning journey. It contains organised module notes, practical exercises, command references, security tool documentation, and important concepts for future learning and revision.

**Documentation is maintained as part of ongoing cybersecurity training and hands-on learning.**
