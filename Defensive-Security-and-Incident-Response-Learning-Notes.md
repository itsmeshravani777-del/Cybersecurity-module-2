# Module 05 – Defensive Security & Incident Response: Learning Notes

## 1. Defensive Security Fundamentals

### What is Defensive Security?

Defensive Security (Blue Team) is the practice of protecting systems, networks, and data by preventing, detecting, and responding to cyberattacks.

- **Offensive Security:** Finds vulnerabilities and weaknesses.
- **Defensive Security:** Protects systems, monitors activities, detects threats, and responds to attacks.

### Core Goals of Defensive Security

1. Protect the CIA Triad.
2. Reduce the attack surface.
3. Detect attacks quickly.
4. Limit damage caused by attacks.
5. Reduce recovery time.

### CIA Triad

| Principle | Meaning | Example |
|---|---|---|
| Confidentiality | Only authorised people can access information. | Passwords and encryption |
| Integrity | Information must remain accurate and unchanged. | File integrity checks |
| Availability | Systems and data must remain accessible. | Backups and redundancy |

### Defence in Depth

Defence in Depth means using multiple security layers because no single security control can protect a system completely.

| Security Layer | Example Controls |
|---|---|
| Physical | Locks, badges, CCTV, secure server rooms |
| Perimeter / Network | Firewalls, IDS/IPS, network segmentation, VPN |
| Host / Endpoint | Antivirus, EDR, patching, host firewall |
| Application | Secure coding, WAF, input validation |
| Data | Encryption, backups, data loss prevention |
| Identity | MFA, least privilege, access reviews |
| People and Process | Security awareness training, policies, incident response plans |

### Types of Security Controls

1. **Preventive Controls:** Stop security incidents before they happen.
   - Example: Firewall rules, MFA, security patching.

2. **Detective Controls:** Identify suspicious activities and attacks.
   - Example: SIEM alerts, IDS, log monitoring.

3. **Corrective Controls:** Fix problems after an incident.
   - Example: Restoring backups, patching vulnerabilities, reimaging systems.

4. **Deterrent Controls:** Discourage attackers from attempting attacks.
   - Example: Warning banners and legal notices.

5. **Compensating Controls:** Provide alternative protection when the ideal security control is unavailable.

### Categories of Security Controls

- **Technical:** Software and hardware security controls.
- **Administrative:** Policies, procedures, and employee training.
- **Physical:** Locks, security guards, and CCTV.

### NIST Cybersecurity Framework

The NIST Cybersecurity Framework provides guidelines for managing cybersecurity risks.

Its six functions in version 2.0 are:

1. **Identify:** Understand assets, systems, and security risks.
2. **Protect:** Implement safeguards to prevent attacks.
3. **Detect:** Identify suspicious activities and security incidents.
4. **Respond:** Take action to contain and manage incidents.
5. **Recover:** Restore affected systems and services.
6. **Govern:** Establish cybersecurity strategy, policies, and responsibilities.

This module mainly focuses on Detect, Respond, and Recover.

### Security Operations Center (SOC)

A Security Operations Center (SOC) is a team and facility responsible for continuously monitoring, detecting, analysing, and responding to cybersecurity threats.

#### SOC Team Roles

| Role | Responsibility |
|---|---|
| Tier 1 Analyst | Monitors alerts, performs initial investigation, and closes false positives. |
| Tier 2 Analyst | Performs deeper investigation and provides containment recommendations. |
| Tier 3 Analyst / Threat Hunter | Conducts advanced analysis, proactive threat hunting, and detection engineering. |
| SOC Manager | Manages SOC operations and security teams. |
| Incident Responder | Handles cybersecurity incidents. |
| Forensic Analyst | Collects and analyses digital evidence. |
| Threat Intelligence Analyst | Studies attacker behaviour and threat information. |

#### Common SOC Tools

- SIEM – Security Information and Event Management.
- EDR – Endpoint Detection and Response.
- Ticketing Systems.
- Threat Intelligence Platforms.
- SOAR – Security Orchestration, Automation and Response.

#### Important SOC Metrics

- **MTTD:** Mean Time to Detect.
- **MTTR:** Mean Time to Respond or Recover.
- **False Positive Rate:** Percentage of alerts that are harmless.
- **Incident Severity:** Classification of incidents according to their impact.

---

## 2. Security Events, Incidents and Alerts

### Event

An event is any observable activity occurring in a system or network.

Examples:
- User login.
- File modification.
- Network connection.
- Software installation.

### Alert

An alert is a notification generated when an event matches a security detection rule.

### Incident

A security incident is an event or group of events that harms or threatens the confidentiality, integrity, or availability of information or violates security policies.

### Breach

A breach is an incident in which information is confirmed to have been accessed or disclosed without authorisation.

### Difference Between Event, Alert, Incident and Breach

| Term | Meaning |
|---|---|
| Event | Any observable system activity. |
| Alert | Notification generated by a detection rule. |
| Incident | Activity that harms or threatens security. |
| Breach | Confirmed unauthorised access or disclosure of data. |

### Alert Outcomes

| Outcome | Meaning | Action |
|---|---|---|
| True Positive | Real malicious activity detected. | Investigate and respond. |
| False Positive | Alert generated for harmless activity. | Close and tune the detection rule. |
| True Negative | No attack occurred and no alert was generated. | Normal operation. |
| False Negative | Real attack occurred but no alert was generated. | Improve detection mechanisms. |

**Important:** False negatives are particularly dangerous because actual attacks remain undetected.

### Common Types of Security Incidents

1. Malware and ransomware.
2. Phishing attacks.
3. Business Email Compromise (BEC).
4. Brute-force attacks.
5. Account takeover.
6. Insider misuse.
7. Data exfiltration.
8. Web application attacks.
9. Denial of Service (DoS).
10. Lost or stolen devices.
11. Supply chain compromise.

---

## 3. Incident Response Lifecycle

### What is Incident Response?

Incident Response (IR) is an organised process used to identify, investigate, contain, eliminate, and recover from cybersecurity incidents.

Its main purpose is to reduce damage and restore normal operations as quickly as possible.

### NIST and SANS Incident Response Models

The NIST SP 800-61 model contains four phases, while the SANS model divides the process into six steps.

| NIST Phases | SANS Steps |
|---|---|
| 1. Preparation | 1. Preparation |
| 2. Detection and Analysis | 2. Identification |
| 3. Containment, Eradication and Recovery | 3. Containment |
| | 4. Eradication |
| | 5. Recovery |
| 4. Post-Incident Activity | 6. Lessons Learned |

### Phase 1: Preparation

Preparation involves creating everything necessary to handle security incidents effectively.

Important activities:

- Create a written incident response policy and plan.
- Define incident response team roles and responsibilities.
- Maintain contact lists and escalation procedures.
- Prepare playbooks for phishing, ransomware, and lost devices.
- Keep security tools ready, including SIEM, EDR, and forensic tools.
- Maintain asset inventories and network diagrams.
- Maintain tested backups.
- Keep backups offline or immutable where possible.
- Conduct security awareness training and tabletop exercises.

### Phase 2: Detection and Analysis (Identification)

This phase identifies suspicious activities and determines whether an actual security incident has occurred.

Activities:

1. Collect alerts from SIEM, EDR, IDS, user reports, and threat intelligence.
2. Perform alert triage.
3. Identify affected systems and data.
4. Validate suspicious activities using logs and endpoint information.
5. Assign severity and priority.
6. Create an incident record.
7. Preserve digital evidence.

An incident record should include:

- Detection time.
- Reporter information.
- Affected systems.
- Actions taken.
- Investigation findings.

### Incident Severity Levels

| Severity | Description | Example | Response Target |
|---|---|---|---|
| Critical | Major business impact or confirmed data breach. | Ransomware on production servers. | Immediate, 24x7 |
| High | Significant security risk with limited spread. | Compromised administrator account. | Within 1 hour |
| Medium | Contained incident or low-value target. | Malware on one user laptop. | Same day |
| Low | Minor security policy violation. | Single failed phishing click without execution. | Within 1–2 days |

### Phase 3: Containment, Eradication and Recovery

This phase focuses on stopping the attack, removing its cause, and restoring normal operations.

#### A. Containment

Containment prevents the attack from spreading and limits damage.

**Short-Term Containment:**

- Isolate infected hosts from the network.
- Disable compromised accounts.
- Block malicious IP addresses and domains.
- Revoke compromised authentication tokens.

**Long-Term Containment:**

- Apply temporary security fixes.
- Rebuild affected systems.
- Separate affected network segments.
- Maintain business operations safely.

**Important:** Preserve evidence before wiping or rebuilding systems.

#### B. Eradication

Eradication removes the cause of the security incident.

Activities:

- Remove malware.
- Close exploited vulnerabilities.
- Remove malicious scheduled tasks and startup items.
- Remove unauthorised accounts.
- Patch vulnerable systems.
- Reset affected credentials.

#### C. Recovery

Recovery restores affected systems to normal operation.

Activities:

1. Restore systems from clean backups.
2. Rebuild systems using trusted images.
3. Test restored systems.
4. Bring systems back gradually.
5. Monitor systems for repeated suspicious activity.

### Phase 4: Post-Incident Activity (Lessons Learned)

This phase evaluates the incident and improves future security.

Activities:

- Conduct a review meeting within a few days.
- Document the incident timeline.
- Identify the root cause.
- Evaluate what worked and what failed.
- Update incident response playbooks.
- Improve detection rules and security controls.
- Provide reports to management.
- Notify regulators or customers where required.

### Incident Response Team Roles

- Incident Manager / Lead.
- Security Analysts.
- System Administrators.
- Network Administrators.
- Digital Forensic Specialists.
- Legal Team.
- HR Team for insider incidents.
- Communications / PR Team.
- Management Sponsor.

### Incident Communication Rules

1. Use an out-of-band communication channel if the network may be compromised.
2. Share information only with authorised people.
3. Maintain a single source of truth for incident records.

### Indian Cybersecurity Context

Under CERT-In directions issued in 2022:

- Certain cyber incidents must be reported to CERT-In within 6 hours of noticing them.
- Logs must be maintained for 180 days within India.

Always verify current requirements on the official CERT-In website.

---

## 4. Logs and Monitoring

### What are Security Logs?

Logs are records of activities occurring within computer systems, networks, applications, and security devices.

They provide an evidence trail that helps security analysts detect, investigate, and understand cybersecurity incidents.

### Why are Logs Important?

- Detect suspicious activities.
- Investigate security incidents.
- Identify unauthorised access.
- Reconstruct attack timelines.
- Monitor user activities.
- Support forensic investigations.
- Maintain compliance requirements.

### What Should Be Logged?

| Log Category | Information Recorded |
|---|---|
| Authentication | Successful and failed logins, logouts, password changes, MFA events |
| Authorisation | Privilege changes and access to sensitive files |
| System | Startup, shutdown, service changes, software installation |
| Network | Firewall activity, DNS queries, proxy and VPN activity |
| Application | Errors, user actions, API calls |
| Security Tools | Antivirus, EDR and IDS alerts |

### Main Sources of Security Logs

| Log Source | Information Available |
|---|---|
| Windows Event Logs | Logins, process creation, service installations, PowerShell usage |
| Linux Logs | SSH activity, sudo usage, system events |
| Web Server Logs | HTTP requests, status codes, user agents |
| Firewall Logs | Allowed and blocked connections |
| IDS/IPS Logs | Suspicious traffic and signature matches |
| DNS and Proxy Logs | Visited domains and possible malicious connections |
| Cloud Logs | AWS CloudTrail, Azure Activity Log, Google Cloud Audit Logs |
| Email Gateway Logs | Phishing attempts and suspicious attachments |
| Database Logs | Database queries, failed access and privilege usage |

### Important Linux Log Files

| File | Purpose |
|---|---|
| `/var/log/auth.log` | Authentication and SSH activity on systems using this log configuration |
| `/var/log/secure` | Authentication-related events on systems using this log configuration |
| `/var/log/syslog` | General system logs |
| `/var/log/messages` | General system messages on systems using this log configuration |

### Important Windows Security Event IDs

| Event ID | Meaning | Why It Matters |
|---|---|---|
| 4624 | Successful logon | Check logon type, time and source. |
| 4625 | Failed logon | Multiple failures may indicate brute force. |
| 4634 / 4647 | Logoff | Helps build session timelines. |
| 4648 | Logon with explicit credentials | May indicate lateral movement. |
| 4672 | Special privileges assigned | Identifies administrator logons. |
| 4688 | New process created | Helps detect suspicious programs. |
| 4697 / 7045 | Service installed | May indicate persistence. |
| 4720 | User account created | May indicate a rogue account. |
| 4728 / 4732 | User added to privileged group | May indicate privilege escalation. |
| 1102 | Audit log cleared | May indicate attempts to hide activity. |

### Windows Logon Types (Event ID 4624)

| Logon Type | Meaning |
|---|---|
| 2 | Interactive login (at keyboard) |
| 3 | Network login (file share) |
| 4 | Batch login |
| 5 | Service login |
| 7 | Unlock |
| 10 | Remote Desktop (RDP) |

### Linux Log Examples

**Failed SSH Login:**

```text
Failed password for invalid user admin from 203.0.113.45 port 51234 ssh2
```

Meaning: An unsuccessful SSH authentication attempt occurred from the specified IP address.

**Successful SSH Login:**

```text
Accepted password for ubuntu from 203.0.113.45 port 51240 ssh2
```

Meaning: The user `ubuntu` successfully authenticated through SSH.

**Sudo Activity:**

```text
sudo: ubuntu : TTY=pts/0 ; COMMAND=/bin/bash
```

Meaning: The user executed a command with elevated privileges.

### Web Access Log Example

Apache combined log format:

```text
203.0.113.45 - - [25/Dec/2026:10:14:32 +0530] "GET /login.php?id=1' OR '1'='1 HTTP/1.1" 200 5123 "-" "sqlmap/1.7"
```

#### Understanding the Log Fields

| Field | Meaning |
|---|---|
| 203.0.113.45 | Client IP address |
| Timestamp | Date and time of request |
| GET | HTTP request method |
| `/login.php` | Requested resource |
| HTTP/1.1 | HTTP protocol version |
| 200 | HTTP response status code |
| 5123 | Response size |
| `-` | Referrer field |
| sqlmap/1.7 | User-agent information |

**Suspicious Indicators:**

- SQL injection pattern in the request.
- `sqlmap` tool identified in the user-agent field.

### Log Management Best Practices

1. Centralise logs to prevent attackers from deleting all evidence from a single machine.
2. Synchronise system clocks using NTP.
3. Use a consistent time zone, preferably UTC, in SIEM.
4. Protect log integrity using restricted access, hashing, and write-once storage.
5. Set retention periods according to organisational policy and legal requirements.
6. Avoid recording passwords or sensitive personal information.
7. Review and tune collected logs to reduce unnecessary noise.

### Security Monitoring

Security monitoring involves continuously reviewing logs, network traffic, and endpoint behaviour.

It helps identify activities that differ from normal system behaviour.

**Baseline:** A baseline represents normal system behaviour.

Examples:

- Normal working hours.
- Usual login locations.
- Typical network traffic volume.
- Regular user activity.

Baselines help security analysts identify unusual behaviour.

---

## 5. SIEM Fundamentals

### What is SIEM?

SIEM stands for Security Information and Event Management.

It is a cybersecurity platform that collects logs from multiple sources, normalises information, correlates events, generates alerts, and stores data for investigations and compliance.

### How SIEM Works

SIEM generally follows seven stages:

**1. Collection**

Collects logs through agents, syslog, APIs, and connectors.

**2. Parsing and Normalisation**

Converts different log formats into common fields such as:

- Timestamp.
- Source IP.
- Username.
- Action.

**3. Enrichment**

Adds additional context such as:

- Asset owner.
- Geolocation.
- Threat intelligence information.

**4. Correlation and Detection**

Connects related events using detection rules and analytics.

**5. Alerting**

Generates alerts when suspicious patterns are identified.

**6. Investigation**

Allows analysts to search, analyse, and visualise security events.

**7. Retention and Reporting**

Stores logs and generates dashboards and compliance reports.

### Popular SIEM Tools

| SIEM Tool | Description |
|---|---|
| Splunk | Security monitoring and log analysis platform |
| Elastic Security (ELK) | Log collection, searching and security analytics |
| IBM QRadar | Enterprise security information and event management |
| Microsoft Sentinel | Cloud-based SIEM platform |
| Wazuh | Open-source security monitoring platform |
| Graylog | Centralised log management |
| Security Onion | Open-source network security monitoring platform |
| ArcSight | Enterprise security monitoring platform |

### SIEM Components

1. Log Collectors / Forwarders.
2. Indexer / Data Store.
3. Search and Analytics Engine.
4. Correlation Engine.
5. Dashboards.
6. Case Management.
7. Integrations with SOAR, threat intelligence, and EDR.

### Typical SIEM Use Cases

- Brute-force and password-spraying detection.
- Impossible travel detection.
- Malware communication with malicious domains.
- Privilege escalation detection.
- New administrator account detection.
- Data exfiltration detection.
- Compliance reporting.

### Example SIEM Correlation Rules

**Rule 1: Brute-Force Detection**

10 or more failed Windows logins (4625) for one account within 5 minutes, followed by a successful login (4624) from the same IP address.

**Rule 2: Impossible Travel**

A user logs in from India and then logs in from another country within 30 minutes.

**Rule 3: Suspicious PowerShell Activity**

An Office document launches PowerShell, which may indicate a malicious macro.

**Rule 4: Audit Log Clearing**

Windows Event ID 1102 occurs outside an approved maintenance window.

### Sample SIEM Search Queries

#### Splunk SPL – Failed Windows Logins

Find failed Windows logons by source over the last 24 hours.

```spl
index=wineventlog EventCode=4625 earliest=-24h
| stats count by Account_Name, Source_Network_Address
| sort - count
```

Explanation:

- `index=wineventlog`: Searches Windows event logs.
- `EventCode=4625`: Filters failed login events.
- `earliest=-24h`: Searches the last 24 hours.
- `stats count`: Counts matching events.
- `sort - count`: Sorts results from highest to lowest.

#### Splunk SPL – SSH Login Failures

```spl
index=linux sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count > 10
```

Explanation:

- Searches Linux authentication logs.
- Identifies failed password attempts.
- Extracts source IP addresses.
- Counts attempts from each IP.
- Displays IP addresses with more than 10 failures.

#### Microsoft Sentinel KQL – Repeated Failed Sign-ins

```kql
SecurityEvent
| where EventID == 4625
| summarize Attempts=count() by Account, IpAddress, bin(TimeGenerated, 5m)
| where Attempts > 10
```

Explanation:

- Searches Windows security events.
- Filters failed login events.
- Groups events by account and IP address.
- Uses 5-minute time intervals.
- Displays accounts with more than 10 failed attempts.

### Alert Tuning

Alert tuning reduces unnecessary alerts and false positives.

Too many false positives create **Alert Fatigue**, making analysts more likely to miss actual attacks.

Ways to improve alert accuracy:

- Whitelist known-good behaviour where appropriate.
- Adjust detection thresholds.
- Add additional context.
- Remove noisy detection rules.
- Document every detection rule change.

### Alert Triage – The 5 W's

When investigating an alert, ask:

1. **What:** What happened?
2. **Who:** Which user or account was involved?
3. **Where:** Which host, system, or IP address was involved?
4. **When:** When did the activity occur?
5. **Why:** Why does the activity matter?

After investigation, decide whether to close, escalate, or contain the alert.

---

## 6. Event Correlation

### What is Event Correlation?

Event correlation is the process of connecting multiple security events to identify meaningful patterns and possible attacks.

A single failed login may not indicate an attack.

However, thousands of failed logins followed by a successful login and the creation of a new administrator account may indicate a successful compromise.

### Event Correlation Techniques

| Technique | Explanation |
|---|---|
| Rule-Based | Generates an alert when specific events occur together within a time window. |
| Threshold-Based | Detects when the number of events exceeds a defined limit. |
| Sequence-Based | Identifies events occurring in a particular order. |
| Statistical / Anomaly-Based | Identifies deviations from normal behaviour. |
| Threat Intelligence-Based | Matches events against known malicious IPs, domains, and hashes. |
| Cross-Source | Combines firewall, endpoint, authentication, and DNS logs. |

### Worked Example: Reconstructing an Attack

Consider the following security event timeline:

| Time | Source | Event | Meaning |
|---|---|---|---|
| 10:01 | Firewall | Multiple connection attempts to port 22 from 203.0.113.45 | Scanning |
| 10:03 | Linux Auth Log | 250 failed SSH logins for root | Brute force |
| 10:07 | Linux Auth Log | Accepted password for ubuntu from the same IP | Successful compromise |
| 10:09 | Linux Auth Log | sudo bash by ubuntu | Privilege escalation |
| 10:12 | EDR | New cron job created | Persistence |
| 10:15 | Firewall | Large outbound transfer to unknown IP | Possible data exfiltration |

### Understanding the Attack Chain

1. The attacker scans the server.
2. The attacker performs repeated SSH login attempts.
3. A successful login occurs.
4. The attacker uses sudo to gain elevated privileges.
5. A scheduled cron job is created to maintain access.
6. Large amounts of data are transferred externally.

**Conclusion:** Individual events may appear harmless, but correlating them reveals a possible complete attack chain.

This timeline approach is useful during security incident investigations.

---

## 7. Threat Detection and Indicators of Compromise (IoCs)

### What is Threat Detection?

Threat detection is the process of identifying malicious activity that has bypassed or is attempting to bypass preventive security controls.

### Threat Detection Methods

| Method | How It Works | Strength | Weakness |
|---|---|---|---|
| Signature-Based | Matches known malicious patterns, hashes, or rules. | Fast and usually produces fewer false positives. | May miss new or modified threats. |
| Anomaly-Based | Identifies deviations from normal behaviour. | Can detect unknown attacks. | May generate more false positives. |
| Behaviour-Based | Analyses suspicious actions such as mass file encryption. | Useful for detecting malware and ransomware. | Requires tuning. |
| Heuristic | Uses rules of thumb to identify suspicious characteristics. | Can detect modified malware variants. | Can generate incorrect alerts. |
| Threat Intelligence | Matches activity against known malicious IPs, domains, and hashes. | Provides quick detection opportunities. | Depends on the quality of intelligence feeds. |

### What is an Indicator of Compromise (IoC)?

An Indicator of Compromise (IoC) is evidence that a system has been compromised or is currently experiencing a security attack.

IoCs are digital artefacts that may remain after an attack.

### Common Types of IoCs

**1. File-Based IoCs**

- Malicious file hashes.
- MD5, SHA-1, SHA-256 hashes.
- Suspicious filenames.
- Unusual file paths.

**2. Network-Based IoCs**

- Malicious IP addresses.
- Suspicious domains.
- Malicious URLs.
- Unusual ports.
- Beaconing patterns.

**3. Host-Based IoCs**

- New or modified registry keys.
- Unknown services.
- Scheduled tasks.
- Unauthorised user accounts.

**4. Email-Based IoCs**

- Suspicious sender addresses.
- Unusual subject lines.
- Malicious attachments.
- Suspicious links.

**5. Behavioural IoCs**

- Login activity at unusual hours.
- Large unexpected data transfers.
- Disabled security tools.
- Cleared security logs.

### IoC vs IoA

**IoC – Indicator of Compromise**

Focuses on evidence or artefacts showing that a compromise has occurred.

Examples:
- Malicious file hashes.
- Suspicious IP addresses.
- Unknown files.

**IoA – Indicator of Attack**

Focuses on attacker intentions and behaviours during an attack.

Example:
- A process attempting to inject code into another process.

**Key Difference:** IoCs help identify evidence that an attacker was present, while IoAs help detect suspicious attacker behaviour as it happens.

### Suspicious Activities to Recognise

- Multiple failed logins followed by a successful login.
- Login from an unusual country or at an unexpected hour.
- PowerShell launched by Microsoft Word or Excel.
- Unexpected outbound connections to rare external IP addresses.
- Regular small connections at fixed intervals.
- Large archives created and sent outside the organisation.
- Security software disabled.
- Security logs cleared.
- New administrator account created.
- Sudden mass file renaming or encryption.

### Pyramid of Pain

The Pyramid of Pain, introduced by David Bianco, explains how difficult it is for attackers to change different types of indicators when defenders detect and block them.

| Level | Difficulty for Attacker |
|---|---|
| Hash Values | Trivial – changing one byte can change a hash. |
| IP Addresses | Easy |
| Domain Names | Simple |
| Network / Host Artefacts | Annoying |
| Tools | Challenging |
| TTPs (Tactics, Techniques and Procedures) | Tough – attacker behaviour is harder to change. |

**Important:** Good defenders aim to detect attacker TTPs instead of relying only on hashes and IP addresses.

### MITRE ATT&CK Framework

MITRE ATT&CK is a public knowledge base containing attacker tactics and techniques.

It helps security analysts understand attack behaviour and map security detections to known techniques.

| Tactic | Goal | Example Technique |
|---|---|---|
| Initial Access | Gain entry into a system. | Phishing, exploiting public applications |
| Execution | Run malicious code. | PowerShell, scripts |
| Persistence | Maintain access. | Scheduled tasks, new accounts |
| Privilege Escalation | Gain higher privileges. | Exploiting misconfigurations |
| Defence Evasion | Avoid detection. | Disabling security tools, clearing logs |
| Credential Access | Steal credentials. | Brute force, credential dumping |
| Discovery | Learn about the environment. | Network and account scanning |
| Lateral Movement | Move between systems. | Remote services, stolen credentials |
| Collection | Gather information. | Archiving files |
| Command and Control | Communicate with attackers. | Encrypted web traffic, beaconing |
| Exfiltration | Steal data. | Transfer to cloud storage |
| Impact | Disrupt or destroy systems. | Ransomware, data wiping |

### Cyber Kill Chain

The Cyber Kill Chain was developed by Lockheed Martin to describe stages of a cyberattack.

Its seven stages are:

1. Reconnaissance.
2. Weaponisation.
3. Delivery.
4. Exploitation.
5. Installation.
6. Command and Control.
7. Actions on Objectives.

**Key Concept:** Defenders can interrupt an attack by identifying and stopping it at any stage.

### Threat Intelligence

Threat intelligence is information about cyber threats, attackers, and their methods.

#### Types of Threat Intelligence

| Type | Purpose |
|---|---|
| Strategic | Information for management and long-term decisions. |
| Tactical | Information about attacker TTPs. |
| Operational | Information about specific attack campaigns. |
| Technical | Technical indicators such as IP addresses, domains, and hashes. |

#### Threat Intelligence Sources

- MISP.
- AlienVault OTX.
- VirusTotal.
- AbuseIPDB.
- CERT-In Advisories.
- Security Vendor Reports.

### Threat Hunting

Threat hunting is the proactive process of searching for hidden threats inside systems and networks.

Instead of waiting for alerts, analysts investigate possible attack behaviours using hypotheses.

Example:

"An attacker may be using scheduled tasks to maintain persistence."

The analyst then investigates scheduled tasks and related system activity to identify suspicious behaviour.

---

## 8. Endpoint Security

### What are Endpoints?

Endpoints are devices connected to a network that users interact with.

Examples:

- Laptops.
- Desktop computers.
- Servers.
- Smartphones.
- Tablets.

Endpoints are common attack targets because users run applications, browse websites, and open emails on these devices.

### Endpoint Protection Tools

| Tool | Meaning | Purpose |
|---|---|---|
| AV | Antivirus | Detects malware using signatures and heuristics. |
| NGAV | Next-Generation Antivirus | Adds behaviour analysis and machine learning. |
| EDR | Endpoint Detection and Response | Records endpoint activity, detects threats, and supports investigation and containment. |
| XDR | Extended Detection and Response | Extends detection across endpoints, email, network, cloud, and identity. |
| Host-Based Firewall | Device-level firewall | Controls network traffic for a specific machine. |
| HIDS | Host-Based Intrusion Detection System | Monitors suspicious activities on a host. |
| MDM | Mobile Device Management | Manages and secures mobile devices. |
| Disk Encryption | Storage protection | Protects stored information from unauthorised access. |

### Endpoint Hardening Checklist

Endpoint hardening reduces the attack surface and improves device security.

- Keep operating systems and applications updated.
- Remove unnecessary software and services.
- Close unused ports.
- Enforce strong passwords and MFA.
- Avoid shared administrator accounts.
- Use standard user accounts instead of administrator accounts for regular activities.
- Enable full-disk encryption.
- Enable host firewalls.
- Enable automatic security updates.
- Use application allow-listing.
- Disable macros from the internet.
- Block risky file types in emails.
- Restrict USB storage where possible.
- Enable process creation and PowerShell logging.
- Use Sysmon where appropriate.
- Maintain regular backups.
- Follow CIS Benchmarks.

### Useful Endpoint Investigation Data

Security analysts should examine:

- Running processes.
- Parent-child process relationships.
- Network connections.
- Startup items.
- Installed software.
- File hashes.
- Recent login activities.

### Windows Commands Useful in Security Triage

**1. Display Running Processes**

```cmd
tasklist /v
```

Purpose: Displays running processes with detailed information.

**2. Display Network Connections**

```cmd
netstat -ano
```

Purpose: Displays network connections, listening ports, and associated process IDs.

**3. Display Scheduled Tasks**

```cmd
schtasks /query /fo LIST
```

Purpose: Lists scheduled tasks that may be used for persistence.

**4. Display Local User Accounts**

```cmd
net user
```

Purpose: Displays local user accounts.

**5. Display Local Administrator Group Members**

```cmd
net localgroup administrators
```

Purpose: Identifies accounts with administrator privileges.

**6. Display Recent Windows Security Events**

```cmd
wevtutil qe Security /c:20 /f:text
```

Purpose: Displays the latest 20 security events in text format.

### Linux Commands Useful in Security Triage

**1. Display Running Processes**

```bash
ps aux
```

Purpose: Displays running processes and their resource usage.

**2. Display Listening Ports and Processes**

```bash
ss -tulpn
```

Purpose: Displays listening TCP/UDP ports and associated processes.

**3. Display Login History**

```bash
last -a
```

Purpose: Displays previous login sessions and source information.

**4. Display User Accounts**

```bash
cat /etc/passwd
```

Purpose: Displays system user account information.

**5. Display Scheduled Jobs**

```bash
crontab -l
```

Purpose: Lists scheduled jobs for the current user.

**6. Search Failed SSH Login Attempts**

```bash
grep "Failed password" /var/log/auth.log | tail
```

Purpose: Displays recent failed SSH authentication attempts.

---

## 9. Firewalls and Access Control Lists (ACLs)

### What is a Firewall?

A firewall is a network security control that allows or blocks network traffic based on predefined rules.

It protects systems from unauthorised network access.

### Types of Firewalls

| Firewall Type | Works At | What It Checks |
|---|---|---|
| Packet Filtering | Network / Transport | Source IP, destination IP, port, and protocol |
| Stateful Inspection | Network / Transport | Traffic and connection state |
| Proxy / Application Gateway | Application | Application request content |
| Next-Generation Firewall (NGFW) | Multiple layers | Application awareness, IPS, user identity, TLS inspection |
| Web Application Firewall (WAF) | Application (HTTP) | SQL injection, XSS, and similar web attacks |
| Host-Based Firewall | Individual device | Incoming and outgoing traffic for one machine |

### Firewall Design Principles

**1. Default Deny**

Block all traffic by default and allow only required connections.

**2. Least Privilege**

Allow only the minimum required network access.

**3. Network Segmentation**

Separate networks into different security zones, such as:

- User network.
- Server network.
- Guest network.
- Management network.

**4. DMZ (Demilitarised Zone)**

A separate network area used for public-facing servers, isolated from the internal network.

**5. Logging**

Record allowed and denied traffic and review the logs.

**6. Regular Rule Review**

Remove unused and overly broad rules, such as unnecessary any-any rules.

**7. Change Management**

Document and approve firewall rule changes.

### Firewall Rule Order

Firewall rules are generally checked from top to bottom.

The first matching rule is applied.

Therefore, specific rules should be placed before general rules.

### Sample Firewall Rule Table

| No. | Source | Destination | Port | Action | Purpose |
|---|---|---|---|---|---|
| 1 | Admin subnet | Servers | 22 (SSH) | Allow | Server administration |
| 2 | Any | Web server (DMZ) | 443 | Allow | Public HTTPS |
| 3 | Internal users | Internet | 80, 443 | Allow | Web browsing |
| 4 | Any | Database server | 3306 | Deny | Block direct database access |
| 5 | Any | Any | Any | Deny | Default deny |

### What is an ACL?

ACL stands for Access Control List.

It is an ordered collection of permit and deny statements used on:

- Routers.
- Switches.
- Firewalls.
- Operating systems.

#### Types of ACLs

**Standard ACL**

Filters traffic mainly using source IP addresses.

**Extended ACL**

Filters traffic using:

- Source IP.
- Destination IP.
- Protocol.
- Port number.

Every ACL ends with an implicit deny unless traffic is explicitly permitted.

### Cisco-Style Extended ACL Example

```cisco
access-list 101 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.5 eq 443

access-list 101 permit tcp 192.168.10.0 0.0.0.255 host 10.0.0.5 eq 22

access-list 101 deny ip any any log

interface GigabitEthernet0/1
 ip access-group 101 in
```

Explanation:

- First rule allows HTTPS traffic.
- Second rule allows SSH traffic.
- Third rule denies all other IP traffic and logs it.
- Final commands apply ACL 101 inbound on the specified interface.

### Linux iptables Example

Default deny with SSH and HTTPS allowed:

```bash
iptables -P INPUT DROP

iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

iptables -A INPUT -p tcp --dport 22 -s 192.168.56.0/24 -j ACCEPT

iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

Explanation:

- `-P INPUT DROP`: Blocks incoming traffic by default.
- `ESTABLISHED,RELATED`: Allows established and related connections.
- `--dport 22`: Allows SSH connections.
- `-s 192.168.56.0/24`: Restricts SSH access to the specified subnet.
- `--dport 443`: Allows HTTPS connections.

**Important:** These rules are illustrative. Applying a default-deny firewall remotely without first allowing required management traffic can lock you out.

### IDS and IPS

**IDS – Intrusion Detection System**

- Monitors network or system activities.
- Detects suspicious traffic.
- Generates alerts.
- Does not normally block traffic automatically.

**IPS – Intrusion Prevention System**

- Monitors network traffic.
- Detects malicious activity.
- Can actively block suspicious traffic.
- Usually operates inline.

### IDS vs IPS

| Feature | IDS | IPS |
|---|---|---|
| Full Form | Intrusion Detection System | Intrusion Prevention System |
| Function | Detects attacks | Detects and blocks attacks |
| Operation | Passive monitoring | Active prevention |
| Action | Generates alerts | Blocks suspicious traffic |

### Types of IDS/IPS

- NIDS – Network-Based Intrusion Detection System.
- NIPS – Network-Based Intrusion Prevention System.
- HIDS – Host-Based Intrusion Detection System.
- HIPS – Host-Based Intrusion Prevention System.

### Examples of IDS/IPS Tools

- Snort.
- Suricata.
- Zeek (network analysis).
- OSSEC.
- Wazuh.

### Detection Modes

1. Signature-Based Detection.
2. Anomaly-Based Detection.

### Other Network Defences

- VPN.
- Network Access Control (NAC).
- DNS Filtering.
- Email Security Gateway.
- Proxy Servers.
- Honeypots.
- Network Segmentation.
- VLANs.
- Zero Trust Security.

**Zero Trust:** Never trust automatically; always verify every access request.

---

## 10. Access Control

### What is Access Control?

Access Control is the process of deciding who can access specific resources and what actions they are allowed to perform.

It protects information and systems from unauthorised access.

### Four Main Steps of Access Control

**1. Identification**

The user claims an identity.

Example: Entering a username.

**2. Authentication**

The system verifies the user's identity.

Example: Entering a password or using MFA.

**3. Authorisation**

The system determines what resources the user is allowed to access.

Example: Permission to access a particular folder.

**4. Accounting / Auditing**

The system records user activities.

Example: Recording login and file access history.

### Access Control Models

| Model | How Access Is Decided | Example |
|---|---|---|
| DAC (Discretionary Access Control) | Resource owner decides access. | File owner shares a document. |
| MAC (Mandatory Access Control) | System enforces security labels. | Military systems and SELinux. |
| RBAC (Role-Based Access Control) | Permissions are assigned according to job roles. | HR Manager can view payroll. |
| ABAC (Attribute-Based Access Control) | Access depends on user, resource, and context attributes. | Access allowed only from a managed device during office hours. |
| Rule-Based Access Control | Fixed rules apply to users. | Firewall and time-of-day rules. |

### Important Access Control Principles

**1. Least Privilege**

Users receive only the permissions required to perform their work.

**2. Separation of Duties**

Critical responsibilities are divided among multiple people.

**3. Need to Know**

Users access information only when required.

**4. Zero Trust**

Every access request must be verified regardless of network location.

### Identity and Access Management (IAM) Practices

- Use unique accounts for every person.
- Avoid account sharing.
- Enable MFA, especially for administrator, remote, and email access.
- Follow the Joiner-Mover-Leaver process.
- Conduct regular access reviews.
- Use Privileged Access Management (PAM).
- Store and rotate administrator credentials.
- Use just-in-time privileged access.
- Implement Single Sign-On (SSO).
- Maintain strong password and account lockout policies.

### Joiner-Mover-Leaver Process

| Stage | Meaning |
|---|---|
| Joiner | Grant access when a new employee joins. |
| Mover | Modify permissions when an employee changes roles. |
| Leaver | Remove access when an employee leaves. |

### Privileged Access Management (PAM)

PAM is used to control, monitor, and secure privileged accounts.

It helps organisations:

- Store administrator credentials securely.
- Rotate passwords.
- Monitor privileged sessions.
- Provide just-in-time access.

### Linux File Permissions Refresher

Linux permissions are represented using:

- `r` – Read.
- `w` – Write.
- `x` – Execute.

Permissions are assigned to:

1. Owner.
2. Group.
3. Others.

Example:

```bash
chmod 640 file
```

Meaning:

- Owner: Read and write.
- Group: Read only.
- Others: No permissions.

Change file ownership:

```bash
chown username file
```

Sudo rules can also be configured to provide limited administrative permissions.

### Windows Access Control

Important Windows access control mechanisms include:

- NTFS Permissions.
- Shared Folder Permissions.
- Active Directory Groups.
- Group Policy.
- User Account Control (UAC).

---

## 11. Security Incident Investigation Lab

### Lab Objective

The objective of this practical lab is to:

- Analyse security logs.
- Detect suspicious activities.
- Investigate security alerts.
- Identify possible attacks.
- Recommend appropriate response actions.

### Suggested Lab Environment

Use an isolated lab environment such as:

- Your own Linux Virtual Machine.
- Windows Virtual Machine with Sysmon.
- Wazuh.
- Elastic Stack.
- Public practice datasets.
- TryHackMe.
- Blue Team Labs.

### Suggested Lab Setup

1. Create one Linux VM for SSH and web server logs.
2. Create one Windows VM.
3. Set up a SIEM such as Wazuh, Security Onion, or Elastic Stack.
4. Generate normal login activities.
5. Generate a few failed login attempts yourself.
6. Take virtual machine snapshots.
7. Keep the lab network isolated.

### Investigation Workflow

**Step 1: Receive and Record the Alert**

Record:

- Time.
- Source.
- Rule name.
- Severity.

**Step 2: Validate the Alert**

Check whether the alert represents a real security incident.

Examine the raw logs behind the alert.

**Step 3: Scope the Incident**

Identify:

- Affected hosts.
- User accounts.
- Data involved.
- Related suspicious IP addresses.

**Step 4: Build an Event Timeline**

Combine events from different sources to understand the attack sequence.

**Step 5: Identify the Attack Stage**

Map suspicious activity to the MITRE ATT&CK framework.

**Step 6: Determine Impact and Severity**

Evaluate the damage and risk.

**Step 7: Contain the Incident**

Recommend actions to stop the attack and prevent further damage.

**Step 8: Document Findings**

Record evidence, investigation results, response actions, and lessons learned.

### Example Investigation 1: SSH Brute-Force Attack on Linux

**Alert:**

Multiple failed SSH login attempts detected from a single IP address.

#### Step 1: Count Failed SSH Logins

```bash
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head
```

Purpose:

Counts failed login attempts grouped by source IP address.

#### Step 2: Check Whether Any Login Succeeded

```bash
grep "Accepted" /var/log/auth.log | grep 203.0.113.45
```

Purpose:

Checks whether the suspicious IP address successfully authenticated.

#### Step 3: Check Sudo Activity

```bash
grep "sudo" /var/log/auth.log | tail -20
```

Purpose:

Displays recent sudo activity to identify possible privilege escalation.

#### Step 4: Check for New Users and Cron Jobs

```bash
grep "useradd\|new user" /var/log/auth.log

crontab -l
```

Purpose:

Checks for suspicious account creation and scheduled jobs.

### Example Investigation Findings

- 250 failed login attempts in 4 minutes.
- Attempts originated from `203.0.113.45`.
- A successful login occurred for account `ubuntu`.
- Sudo activity was detected.
- A new cron job was created.

**Conclusion:** The example indicates a successful brute-force compromise followed by a persistence attempt.

**Severity:** High.

### Recommended Response Actions

#### Containment

- Block the suspicious IP address at the firewall.
- Disable or lock the compromised account.
- Isolate the affected server.

#### Eradication

- Remove malicious cron jobs.
- Remove unauthorised users and SSH keys.
- Investigate other unauthorised system changes.

#### Recovery

- Reset affected credentials.
- Restore from a clean backup if system integrity is doubtful.

#### Prevention

- Disable SSH password authentication.
- Use SSH keys.
- Enable Fail2ban and rate limiting.
- Restrict SSH access to a management subnet.
- Enable MFA where supported.
- Add SIEM rules for repeated failed logins followed by successful authentication.

### Example Investigation 2: Suspicious Windows Activity

**Alert:**

Multiple failed login events (4625) followed by a successful login event (4624) with logon type 10 (RDP) from an external IP address.

#### Important Event IDs to Investigate

| Event ID | Investigation Purpose |
|---|---|
| 4625 | Identify failed login attempts. |
| 4624 | Identify successful login attempts. |
| 4672 | Check administrator privileges. |
| 4688 | Investigate newly created processes. |
| 4720 | Check for newly created accounts. |
| 7045 | Investigate newly installed services. |
| 1102 | Check whether audit logs were cleared. |

#### Additional Investigation

- Examine process parent-child relationships.
- Look for suspicious PowerShell activity.
- Investigate `cmd.exe`.
- Identify unknown executables.
- Check for suspicious process chains.

Example:

```text
winword.exe → powershell.exe
```

This may indicate a malicious Office document launching PowerShell.

#### Response Actions

- Isolate the host using EDR.
- Disable the compromised account.
- Block the suspicious IP.
- Collect digital evidence.
- Reset affected credentials.
- Search other systems for the same IoCs.

### Example Investigation 3: Phishing Email

Phishing emails attempt to trick users into revealing information or performing malicious actions.

#### Investigation Steps

1. Collect the email with complete headers.
2. Do not click suspicious links.
3. Check sender address and reply-to address.
4. Examine SPF, DKIM, and DMARC results.
5. Look for lookalike domains.
6. Analyse URLs and attachments in a sandbox or reputation tool.
7. Search email logs for other recipients.
8. Remove the malicious email from affected mailboxes.
9. Check whether users clicked links or entered credentials.
10. Reset affected passwords and revoke sessions.
11. Block malicious sender domains and URLs.
12. Add IoCs to SIEM watchlists.
13. Notify users and conduct security awareness training.

### Evidence Handling and Chain of Custody

Chain of custody is the documented process of collecting, handling, storing, and transferring digital evidence.

Important practices:

- Collect volatile information first, including memory, network connections, and running processes.
- Collect disk images and logs afterward, as appropriate.
- Work on copies of evidence.
- Calculate SHA-256 hashes to verify file integrity.
- Record who collected the evidence.
- Record when and where evidence was collected.
- Store evidence securely.
- Restrict evidence access.
- Document every investigation action with timestamps.

### Incident Triage Matrix

| Question | Why It Matters |
|---|---|
| What is the asset's value? | Helps prioritise the incident. |
| Is sensitive or personal data involved? | Determines legal and breach reporting requirements. |
| Is the activity still ongoing? | Determines urgency of containment. |
| Is there lateral movement? | Helps determine incident scope. |
| Is it a known IoC or threat actor? | Provides context and helps determine next steps. |

---

## 12. Common Incident Response Playbooks

### What is an Incident Response Playbook?

An incident response playbook is a documented set of procedures that explains how to detect, investigate, contain, eradicate, and recover from a particular type of security incident.

### Common Incident Response Playbooks

| Incident Type | Detection | Containment | Eradication / Recovery | Prevention |
|---|---|---|---|---|
| Phishing | Email gateway alerts and user reports | Delete emails, reset credentials, block sender | Revoke sessions and scan endpoints | Training, email filtering, MFA |
| Ransomware | Mass file changes, EDR alerts, ransom notes | Isolate hosts, disable shares, stop spread | Rebuild and restore from clean backups, identify entry point | Offline backups, patching, segmentation, EDR |
| Brute Force | Multiple 4625 or SSH failures | Block IP, lock account | Reset credentials and investigate access | MFA, lockout, rate limits, SSH keys |
| Malware Infection | AV/EDR alerts and unusual processes | Isolate infected host | Remove malware or reimage system | Patching, allow-listing, security awareness |
| Data Exfiltration | Large outbound traffic and DLP alerts | Block destination and revoke access | Identify lost data and notify where required | DLP, egress filtering, least privilege |
| DDoS | Traffic spikes and service slowdown | Rate limiting, CDN/scrubbing, ISP contact | Restore services and review capacity | DDoS protection and redundancy |
| Insider Misuse | Abnormal access and off-hours activity | Suspend access with HR/legal coordination | Preserve evidence and review controls | Access reviews, monitoring, separation of duties |
| Web Application Attack | WAF alerts and suspicious requests | Block source and enable WAF rules | Patch application and investigate affected data | Secure coding, WAF, security testing |

### Ransomware Response Note

Do not rely on paying the ransom.

Payment does not guarantee data recovery and may be unlawful in some situations.

Prioritise:

- Isolating affected systems.
- Protecting backups.
- Preventing further spread.
- Seeking expert assistance.

---

## 13. Security Incident Report Template

### What is a Security Incident Report?

A Security Incident Report is a formal document that records the details of a cybersecurity incident, investigation findings, evidence, response actions, impact, and recommendations.

### Incident Report Structure

**1. Title and Identification**

- Incident title.
- Incident ID.
- Date.
- Analyst name.
- Report version.

**2. Executive Summary**

- What happened?
- What was the impact?
- What is the current status?
- What actions were taken?

**3. Incident Details**

- Detection time.
- Detection method.
- Affected systems.
- Affected accounts.
- Incident type.
- Severity.

**4. Incident Timeline**

| Time | Source | Event | Meaning |
|---|---|---|---|
| | | | |

**5. Analysis**

- Attack path.
- IoCs identified.
- MITRE ATT&CK mapping.
- Root cause.

**6. Impact Assessment**

- Affected data.
- Affected systems.
- Business impact.
- Whether notification is required.

**7. Response Actions Taken**

- Containment.
- Eradication.
- Recovery.

**8. Recommendations**

- Short-term security improvements.
- Long-term security controls.
- Detection improvements.
- Responsible owners.
- Implementation dates.

**9. Lessons Learned**

Document what was learned and how future incidents can be prevented.

**10. Appendices**

- Log excerpts.
- Screenshots.
- File hashes.
- Security tool outputs.
- Supporting evidence.

### Sample IoC Table

| Type | Value | Source | Action |
|---|---|---|---|
| IP Address | 203.0.113.45 | Firewall, auth.log | Blocked |
| Account | ubuntu | auth.log | Disabled, password reset |
| File | /tmp/.update.sh | EDR | Removed |
| Scheduled Job | */5 * * * * /tmp/.update.sh | crontab | Deleted |

### Sample Response Recommendations Table

| Priority | Action | Owner | Timeline |
|---|---|---|---|
| 1 | Block attacker IP and disable compromised account | SOC | Immediate |
| 2 | Remove persistence and rebuild host if needed | IT Operations | 24 hours |
| 3 | Enforce MFA and disable SSH password login | System Administrator | 3 days |
| 4 | Add SIEM rule for repeated failed logins followed by success | Detection Engineer | 1 week |
| 5 | Conduct phishing and security awareness refresher | Security Team | 2 weeks |

### Security Incident Report Writing Tips

- Write factual information.
- Include timestamps for important events.
- Separate confirmed facts from assumptions.
- Keep the executive summary understandable to non-technical readers.
- Always include supporting evidence.

---

## 14. Glossary

| Term | Meaning |
|---|---|
| ACL | Ordered list of permit and deny rules controlling access. |
| Alert Fatigue | Analysts becoming overwhelmed by too many low-value alerts. |
| Baseline | Record of normal system or user behaviour. |
| Beaconing | Regular, repeated connections from malware to its controller. |
| Blue Team | Cybersecurity defenders responsible for protecting systems. |
| C2 / C&C | Command and Control channel used by attackers. |
| Chain of Custody | Documented handling and tracking of digital evidence. |
| Containment | Limiting the spread and damage of a security incident. |
| Correlation | Connecting multiple events to identify meaningful patterns. |
| EDR | Endpoint Detection and Response. |
| False Positive | An alert generated for harmless activity. |
| Hardening | Securing systems by reducing their attack surface. |
| IoC | Indicator of Compromise; evidence of a possible or confirmed compromise. |
| IDS | Intrusion Detection System. |
| IPS | Intrusion Prevention System. |
| Lateral Movement | Attacker moving from one system to another. |
| MTTD | Mean Time to Detect. |
| MTTR | Mean Time to Respond or Recover. |
| Persistence | Methods attackers use to maintain access to compromised systems. |
| Playbook | Documented step-by-step incident response procedure. |
| SIEM | Security Information and Event Management. |
| SOAR | Security Orchestration, Automation and Response. |
| SOC | Security Operations Center. |
| Syslog | Standard protocol for sending system log messages. |
| TTP | Tactics, Techniques and Procedures used by attackers. |
| Threat Hunting | Proactive searching for hidden threats in systems and networks. |
