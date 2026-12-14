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

