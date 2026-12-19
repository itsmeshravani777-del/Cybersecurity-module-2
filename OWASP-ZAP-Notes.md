# PRACTICAL 07: OWASP ZAP – WEB APPLICATION SECURITY TESTING

## 1. AIM

To install, configure and explore OWASP ZAP (Zed Attack Proxy) on Ubuntu and understand its use in web application security testing, HTTP traffic inspection, vulnerability detection, passive scanning, active scanning and security analysis.

## 2. INTRODUCTION

OWASP ZAP stands for OWASP Zed Attack Proxy. It is a free and open-source web application security testing tool developed under the Open Worldwide Application Security Project (OWASP).

It is widely used by cybersecurity professionals, ethical hackers, penetration testers and developers to identify potential security weaknesses in web applications.

When a user visits a website, the browser communicates with the web server through HTTP or HTTPS requests and responses. OWASP ZAP works as an intercepting proxy between the browser and the server, allowing testers to inspect and analyze this communication.

ZAP provides both manual and automated testing capabilities. It can examine website traffic, identify potential vulnerabilities, analyze security configurations and generate reports.

It is especially useful for understanding how web applications handle user input, authentication, sessions, cookies and server responses.

## 3. OBJECTIVES

1. Understand the purpose and working of OWASP ZAP.
2. Install and configure OWASP ZAP on Ubuntu.
3. Understand the ZAP graphical interface.
4. Learn how an intercepting proxy works.
5. Understand HTTP and HTTPS communication.
6. Inspect HTTP requests and responses.
7. Understand passive and active scanning.
8. Identify potential web application vulnerabilities.
9. Analyze security alerts and risk levels.
10. Understand authentication, cookies and session handling.
11. Learn vulnerability verification and reporting.
12. Follow ethical and authorized security testing practices.

## 4. REQUIREMENTS

### 4.1 Hardware Requirements

- Computer or laptop.
- Minimum 4 GB RAM recommended.
- Sufficient storage space.
- Internet connection for downloading software and accessing authorized testing environments.

### 4.2 Software Requirements

- Ubuntu Linux operating system.
- OWASP ZAP.
- Java 17 or higher when required by the selected installer.
- Web browser.
- Authorized test website or intentionally vulnerable training application.

## 5. UNDERSTANDING WEB APPLICATION SECURITY

A web application is software that runs through a web browser and communicates with a web server.

Examples include:
- Online shopping websites.
- Banking applications.
- Student management portals.
- Social media platforms.
- Online learning platforms.
- Content management systems.

Web applications process different types of information, including usernames, passwords, form inputs, cookies and session data.

If an application does not properly validate user input, manage sessions or configure security controls, attackers may be able to exploit weaknesses.

Web application security testing helps identify these weaknesses before they can be misused.

### 5.1 Client and Server

**Client:** The application or browser used by the user to access a website.

**Server:** The system that receives requests, processes information and sends responses.

### 5.2 How Web Communication Works

The basic communication process is:

1. A user enters a website address in a browser.
2. The browser sends an HTTP or HTTPS request.
3. The web server receives the request.
4. The server processes the request.
5. The server sends an HTTP response.
6. The browser displays the received information.

### 5.3 Role of OWASP ZAP

Without a proxy, the browser communicates directly with the server.

When ZAP is configured as a proxy, the communication passes through ZAP.

Basic communication flow:

    Browser
       |
       v
    OWASP ZAP Proxy
       |
       v
    Web Server
       |
       v
    OWASP ZAP Proxy
       |
       v
    Browser

This allows the tester to inspect requests and responses and understand how the application behaves.

## 6. INSTALLATION OF OWASP ZAP ON UBUNTU

### 6.1 Update Ubuntu Package Information

Command:

    sudo apt update

Explanation:

- `sudo` executes a command with administrator privileges.
- `apt` is Ubuntu's package management tool.
- `update` refreshes the local package information.
- It helps Ubuntu identify available software packages and updates.

This command updates package information. It does not upgrade all installed software.

### 6.2 Check System Architecture

Command:

    uname -m

Explanation:

- `uname` displays system information.
- `-m` displays the machine hardware architecture.
- `x86_64` indicates a 64-bit Intel or AMD system.
- `aarch64` indicates a 64-bit ARM system.

The correct installer should be selected according to the system architecture.

### 6.3 Check Java Version

Command:

    java -version

Explanation:

- `java` runs the Java runtime command.
- `-version` displays the installed Java version.
- The current ZAP Linux installer requires Java 17 or higher.

If Java is not installed, it can be installed using:

    sudo apt update
    sudo apt install openjdk-17-jre -y

Explanation:

- `apt install` installs a software package.
- `openjdk-17-jre` provides the Java 17 runtime environment.
- `-y` automatically confirms the installation.

### 6.4 Download OWASP ZAP

1. Open the official OWASP ZAP website.
2. Navigate to the Download section.
3. Select the Linux installer.
4. Choose the version that matches your system architecture.
5. Download the installer file.

Official download page:

https://www.zaproxy.org/download/

### 6.5 Open the Downloads Directory

Command:

    cd ~/Downloads

Explanation:

- `cd` means change directory.
- `~` represents the current user's home directory.
- `Downloads` is the directory where downloaded files are stored.

### 6.6 List Downloaded Files

Command:

    ls -lh

Explanation:

- `ls` displays files and directories.
- `-l` displays detailed information.
- `-h` displays file sizes in a human-readable format.

Locate the downloaded ZAP installer.

### 6.7 Give Execute Permission

Command:

    chmod +x filename.sh

Replace `filename.sh` with the actual downloaded installer filename.

Explanation:

- `chmod` changes file permissions.
- `+x` adds execute permission.
- This allows Ubuntu to execute the installer.

### 6.8 Run the Installer

Command:

    ./filename.sh

Explanation:

- `./` tells Ubuntu to execute a file from the current directory.
- `filename.sh` represents the downloaded installer.

Follow the installation wizard and complete the installation.

### 6.9 Launch OWASP ZAP

1. Open the Ubuntu applications menu.
2. Search for OWASP ZAP.
3. Click to launch it.
4. Accept the license terms if prompted.
5. Choose whether to persist the session or use a temporary session.
6. Wait for the main interface to appear.

**Observation:** OWASP ZAP is successfully installed and its graphical interface is available for web application security testing.

## 7. UNDERSTANDING THE OWASP ZAP INTERFACE

The ZAP interface contains several important sections used during security testing.

### 7.1 Quick Start

Quick Start provides options to begin testing a web application.

It can be used to:
- Access automated scanning.
- Start manual exploration.
- Begin testing an authorized target.
- Learn the available testing workflows.

### 7.2 Sites Tree

The Sites Tree displays websites and resources discovered by ZAP.

It helps testers understand:
- Website structure.
- Discovered pages.
- Directories and resources.
- Application endpoints.

### 7.3 History

The History section stores previously captured HTTP requests and responses.

It helps testers:
- Review earlier requests.
- Identify visited pages.
- Examine response status codes.
- Compare communication between browser and server.

### 7.4 Request Panel

The Request panel displays information sent by the browser to the server.

It may contain:
- HTTP method.
- Request URL.
- Headers.
- Cookies.
- Parameters.
- Request body.

### 7.5 Response Panel

The Response panel displays information returned by the server.

It may contain:
- HTTP status code.
- Response headers.
- Cookies.
- HTML content.
- JSON data.
- Other response information.

### 7.6 Alerts

The Alerts section displays potential security weaknesses detected by ZAP.

Each alert can provide:
- Alert name.
- Risk level.
- Confidence level.
- Description.
- Affected URL.
- Evidence.
- Suggested solution.

## 8. UNDERSTANDING HTTP AND HTTPS

HTTP stands for Hypertext Transfer Protocol. It is used for communication between web browsers and web servers.

HTTPS stands for Hypertext Transfer Protocol Secure. It uses encryption through TLS to protect communication between the client and server.

### 8.1 HTTP Methods

HTTP methods describe the action requested by a client.

| Method | Purpose |
|---|---|
| GET | Requests information from a server |
| POST | Sends data to a server |
| PUT | Creates or replaces a resource |
| DELETE | Requests deletion of a resource |
| PATCH | Requests partial modification of a resource |
| HEAD | Requests response headers without the response body |

### 8.2 URL

A URL identifies a resource on the internet.

Example:

    https://example.com/login

Main URL components:

- `https` – Protocol.
- `example.com` – Domain name.
- `/login` – Resource path.

### 8.3 HTTP Headers

Headers provide additional information about HTTP requests and responses.

Common request headers:

- Host – Identifies the destination host.
- User-Agent – Describes the browser or client.
- Accept – Indicates acceptable response formats.
- Cookie – Sends applicable cookies to the server.
- Content-Type – Describes the format of the request body.

Common response headers:

- Content-Type – Describes the response content format.
- Content-Length – Indicates the response body size.
- Set-Cookie – Instructs the browser to store a cookie.
- Cache-Control – Controls caching behavior.
- Strict-Transport-Security – Communicates HTTPS enforcement policy to supporting browsers.

### 8.4 HTTP Status Codes

HTTP status codes indicate the result of a request.

| Status Code | Meaning |
|---|---|
| 200 | OK – Request successful |
| 201 | Created – Resource created |
| 301 | Moved Permanently |
| 302 | Temporary redirection |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

Understanding status codes helps testers determine how an application responds to different requests.

## 9. UNDERSTANDING THE PROXY FUNCTION

An intercepting proxy acts as an intermediary between a browser and a web server.

OWASP ZAP uses a local proxy to capture and analyze web communication.

### 9.1 Purpose of the Proxy

The proxy helps testers:

1. Capture HTTP and HTTPS requests.
2. Inspect request headers.
3. Examine response headers.
4. Analyze cookies and parameters.
5. Understand application behavior.
6. Investigate potential security weaknesses.

### 9.2 Browser Configuration

ZAP provides a built-in browser for convenient testing.

When using an external browser, its proxy settings may need to be configured to use ZAP's local proxy address and port.

The default local proxy commonly uses:

    127.0.0.1:8080

Explanation:

- `127.0.0.1` refers to the local computer.
- `8080` is the commonly used default proxy port.
- The actual port can be checked in ZAP's local proxy settings.

### 9.3 HTTPS Inspection

HTTPS encrypts communication between the browser and the server.

To inspect HTTPS traffic through an intercepting proxy, the browser must trust ZAP's certificate authority certificate.

Important considerations:

- Only install a proxy certificate in a controlled testing browser.
- Do not disable certificate validation globally.
- Never install untrusted certificates on systems without understanding the security implications.
- Remove test certificates when they are no longer required.

## 10. PASSIVE SCANNING

Passive scanning analyzes captured HTTP requests and responses without actively sending attack payloads to the application.

It is useful for identifying configuration issues and other weaknesses visible in normal traffic.

### Common Passive Scan Findings

1. Missing security headers.
2. Insecure cookie attributes.
3. Information disclosure.
4. Potentially sensitive information in responses.
5. Missing or weak security configurations.

### Advantages

- Generally less intrusive than active scanning.
- Can operate while browsing an application.
- Helps identify issues in normal web communication.
- Useful during initial security assessment.

### Limitations

- It cannot detect every vulnerability.
- It depends on the traffic and application functionality discovered.
- Some issues require additional manual verification.

## 11. ACTIVE SCANNING

Active scanning sends specially constructed test requests to an application to identify possible vulnerabilities.

It is more intrusive than passive scanning.

### Common Issues Active Scanning May Investigate

- Injection vulnerabilities.
- Cross-Site Scripting.
- Input validation weaknesses.
- Certain server configuration problems.
- Other common web application vulnerabilities.

### Important Considerations

1. Active scanning can modify application behavior.
2. It may create or change test data.
3. It can generate significant traffic.
4. It may affect availability or application performance.
5. It must only be performed on authorized targets.

An active scan result is not automatic proof of a vulnerability. The finding must be examined and verified.

## 12. UNDERSTANDING ZAP ALERTS

Alerts are findings generated by ZAP during scanning and analysis.

Each alert includes information that helps a tester understand the possible security issue.

### 12.1 Risk Levels

**High Risk**

A finding that may have a serious security impact and requires prompt investigation.

**Medium Risk**

A finding that may create a meaningful security risk depending on the application and its configuration.

**Low Risk**

A finding with a comparatively limited security impact.

**Informational**

A notice that provides useful information but does not necessarily represent a vulnerability.

### 12.2 Confidence Levels

Confidence indicates how certain ZAP is that a finding is valid.

Common confidence levels include:
- High.
- Medium.
- Low.
- False Positive.

### 12.3 Risk vs Confidence

Risk and confidence are different concepts.

- Risk describes the potential impact of a finding.
- Confidence describes how certain the tool is that the finding exists.

A high-risk alert with low confidence still requires careful investigation.

## 13. WEB APPLICATION AUTHENTICATION AND SESSION MANAGEMENT

Authentication verifies the identity of a user.

Examples:
- Username and password login.
- Multi-factor authentication.
- One-time passwords.
- Authentication tokens.

Session management maintains a user's authenticated state between requests.

### 13.1 Cookies

Cookies are small pieces of data stored by a browser and exchanged with websites.

They may be used for:
- Session management.
- User preferences.
- Authentication state.
- Website functionality.

### 13.2 Important Cookie Security Attributes

**Secure**

Instructs the browser to send the cookie only over secure connections.

**HttpOnly**

Prevents ordinary client-side JavaScript from accessing the cookie.

**SameSite**

Controls when cookies are included in cross-site requests and helps reduce certain cross-site request risks.

### 13.3 Session Security

Testers should examine whether:
- Session identifiers are protected.
- Sessions expire appropriately.
- Logout invalidates the session.
- Authentication is required for protected resources.
- Session cookies use suitable security attributes.

Never expose real session tokens or authentication cookies in public notes or screenshots.

## 14. COMMON WEB APPLICATION VULNERABILITIES

### 14.1 SQL Injection

SQL Injection occurs when an application handles untrusted input in a way that allows it to interfere with database queries.

Potential impact:
- Unauthorized access to information.
- Data modification.
- Authentication bypass.
- Database compromise.

Prevention:
- Use parameterized queries.
- Validate input.
- Apply least-privilege database permissions.
- Avoid constructing SQL queries through unsafe string concatenation.

### 14.2 Cross-Site Scripting (XSS)

XSS occurs when an application includes untrusted content in a web page without appropriate handling.

Potential impact:
- Unauthorized actions in a user's browser.
- Exposure of information accessible to page scripts.
- Manipulation of page content.

Prevention:
- Context-aware output encoding.
- Input validation.
- Content Security Policy.
- Safe handling of user-generated content.

### 14.3 Broken Access Control

Broken access control occurs when users can access resources or perform actions beyond their authorized permissions.

Prevention:
- Enforce authorization on the server.
- Check permissions for every protected resource.
- Apply least privilege.
- Do not rely only on hiding interface elements.

### 14.4 Security Misconfiguration

Security misconfiguration occurs when an application or server uses insecure or unnecessary settings.

Examples:
- Unnecessary services enabled.
- Default credentials.
- Missing security headers.
- Excessive error details.
- Incorrect access permissions.

Prevention:
- Apply secure configuration.
- Remove unnecessary services.
- Disable default accounts and credentials.
- Review security settings regularly.

### 14.5 Information Disclosure

Information disclosure occurs when an application unintentionally reveals sensitive information.

Examples:
- Internal server paths.
- Debug information.
- Detailed error messages.
- Sensitive data in responses.

Prevention:
- Use safe error messages.
- Avoid exposing internal details.
- Remove unnecessary debugging information.
- Protect sensitive information.

## 15. ADVANCED SCANNING CONCEPTS

### 15.1 Scope Management

Scope defines which applications, domains and resources are included in a security assessment.

Proper scope management helps prevent testing outside the authorized target.

A tester should:
1. Identify the authorized target.
2. Define permitted domains and paths.
3. Exclude unrelated systems.
4. Review scan settings before starting.
5. Stop testing if the target is outside the approved scope.

### 15.2 Context Configuration

A ZAP context groups information about an application.

It can be used to define:
- Included URLs.
- Excluded URLs.
- Authentication details.
- Session handling.
- User information.

Context configuration helps organize testing of complex applications.

### 15.3 Authentication Testing

Some applications require users to log in before accessing protected pages.

During authorized testing, ZAP may require authentication configuration to discover those pages.

Testers should verify:
- Whether login is required.
- Whether protected pages are discovered.
- Whether sessions remain valid.
- Whether logout works correctly.
- Whether unauthorized users are denied access.

### 15.4 API Security Testing

Modern web applications frequently communicate through APIs.

An API allows different software components to exchange information.

ZAP can help examine API requests and responses, including:
- HTTP methods.
- Headers.
- Authentication tokens.
- Parameters.
- JSON request bodies.
- Response status codes.

API testing should also consider authorization, input validation and sensitive information exposure.

### 15.5 Manual Verification

Automated scanners can produce false positives and may miss vulnerabilities.

Manual verification involves:
1. Reviewing the alert description.
2. Identifying the affected URL.
3. Understanding the evidence.
4. Reproducing the behavior in an authorized environment.
5. Evaluating the actual impact.
6. Recording the result accurately.

## 16. VULNERABILITY REPORTING

A security assessment should include a clear report of the findings.

A useful vulnerability report contains:

1. Vulnerability title.
2. Affected URL or endpoint.
3. Risk level.
4. Description of the issue.
5. Evidence supporting the finding.
6. Potential impact.
7. Steps to reproduce safely.
8. Recommended solution.
9. Verification status.

### Example Report Structure

**Title:** Missing Security Header

**Affected Area:** Authorized test application.

**Risk:** Depends on the application and the specific header.

**Description:** The response does not include a particular recommended security header.

**Impact:** The absence of a security header may reduce protection against certain browser-based attacks.

**Recommendation:** Configure an appropriate security header based on the application's requirements.

## 17. ADVANTAGES OF OWASP ZAP

1. Free and open-source software.
2. Beginner-friendly graphical interface.
3. Supports manual and automated testing.
4. Provides HTTP and HTTPS traffic inspection.
5. Includes passive and active scanning.
6. Helps identify common web application weaknesses.
7. Supports security testing of web applications and APIs.
8. Provides alerts and reports.
9. Useful for cybersecurity education and practice.
10. Can be integrated into certain development and testing workflows.

## 18. LIMITATIONS OF OWASP ZAP

1. Automated scans may generate false positives.
2. Some vulnerabilities require manual investigation.
3. Authentication-dependent pages may require additional configuration.
4. Complex applications may take time to scan.
5. Active scanning can affect application behavior.
6. Results depend on the resources discovered by the scanner.
7. Some security weaknesses cannot be reliably detected through automated scanning alone.
8. Incorrect configuration can produce incomplete results.

## 19. ETHICAL AND SAFETY CONSIDERATIONS

1. Test only applications you own or have explicit permission to assess.
2. Use intentionally vulnerable training applications for learning.
3. Never scan unauthorized public websites.
4. Avoid changing or deleting real user data.
5. Protect captured cookies, credentials and session tokens.
6. Do not upload sensitive request or response captures to public repositories.
7. Review scan results before reporting vulnerabilities.
8. Avoid disruptive testing unless explicitly authorized.
9. Follow responsible disclosure procedures.
10. Keep testing within the approved scope.

## 20. OBSERVATIONS

The following concepts are covered in this practical:

1. OWASP ZAP is a free and open-source web application security testing tool.
2. It can operate as an intercepting proxy.
3. It can capture HTTP and HTTPS communication.
4. The Sites Tree displays discovered application resources.
5. History stores captured requests and responses.
6. Passive scanning analyzes normal application traffic.
7. Active scanning sends test requests to an authorized application.
8. Alerts display potential security weaknesses.
9. Risk and confidence help classify scan findings.
10. Context and scope management help organize authorized testing.
11. Manual verification is necessary to confirm findings.
12. ZAP can help analyze web applications and APIs.

## 21. RESULT

OWASP ZAP was installed and studied as a web application security testing tool. Its interface, proxy functionality, HTTP request and response analysis, passive scanning, active scanning, alert system and advanced testing concepts were explored.

## 22. CONCLUSION

This practical provided an introduction to OWASP ZAP and its role in web application security testing.

The study covered installation, configuration, HTTP communication, proxy functionality, passive and active scanning, security alerts, authentication, session management and vulnerability reporting.

It also explained how security weaknesses such as SQL Injection, Cross-Site Scripting, broken access control and security misconfiguration can be investigated.

OWASP ZAP provides an important foundation for learning web application penetration testing and performing authorized security assessments. Automated findings should always be reviewed and verified before being treated as confirmed vulnerabilities.

## 23. IMPORTANT COMMANDS SUMMARY

| Command | Purpose |
|---|---|
| `sudo apt update` | Refreshes Ubuntu package information |
| `uname -m` | Checks system architecture |
| `java -version` | Checks installed Java version |
| `sudo apt install openjdk-17-jre -y` | Installs Java 17 runtime |
| `cd ~/Downloads` | Opens Downloads folder |
| `ls -lh` | Lists downloaded files with details |
| `chmod +x filename.sh` | Adds execute permission |
| `./filename.sh` | Runs the installer |

Note: Replace `filename.sh` with the actual downloaded installer filename.

## 24. REFERENCES

1. Official OWASP ZAP Website: https://www.zaproxy.org/
2. OWASP ZAP Download Page: https://www.zaproxy.org/download/
3. OWASP ZAP Documentation: https://www.zaproxy.org/docs/
4. OWASP Top 10: https://owasp.org/www-project-top-ten/
5. OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/

--------------------------------------------------------------------------------------------

Step-by-Step Execution

## Step 1: Navigate to the Cybersecurity Directory

### Command
```bash
cd ~/Cybersecurity
```

### Execution
Moves into the main Cybersecurity project directory.

### Output
```text
shravani@ubuntu:~/Cybersecurity$
```

## Step 2: Create the Practical 07 Folder

### Command
```bash
mkdir -p OWASP-ZAP/Practical-07
```

### Execution
Creates the OWASP-ZAP folder and its Practical-07 subfolder.

### Explanation
- `mkdir` creates a directory.
- `-p` creates parent directories if they do not exist.

## Step 3: Navigate to the Practical Folder

### Command
```bash
cd OWASP-ZAP/Practical-07
```

### Execution
Moves into the Practical-07 directory.

## Step 4: Update Ubuntu Packages

### Command
```bash
sudo apt update
```

### Execution
Refreshes the available package information from Ubuntu repositories.

### Explanation
- `sudo` runs the command with administrator privileges.
- `apt` is Ubuntu's package manager.
- `update` refreshes package information.

## Step 5: Install Java

### Command
```bash
sudo apt install default-jre
```

### Execution
Installs the Java Runtime Environment.

### Explanation
Java is required for running the OWASP ZAP cross-platform package when using its Java-based distribution.

## Step 6: Verify Java Installation

### Command
```bash
java -version
```

### Execution
Displays the installed Java version.

### Expected Output
```text
openjdk version "..."
```

The exact version depends on the installed package.

## Step 7: Download OWASP ZAP

### Website
https://www.zaproxy.org/download/

### Execution
1. Open the official OWASP ZAP download page.
2. Select the Linux installation option.
3. Download the appropriate installer.
4. Save it in the Downloads directory.

### Explanation
OWASP ZAP (Zed Attack Proxy) is an open-source web application security testing tool used to inspect web traffic and identify potential security issues.

## Step 8: Navigate to Downloads

### Command
```bash
cd ~/Downloads
```

### Execution
Moves into the Downloads directory.

### Command
```bash
ls -lh
```

### Execution
Displays downloaded files and their sizes.

### Explanation
Use this command to identify the downloaded OWASP ZAP installer.

## Step 9: Run the Installer

### Execution
If you downloaded the Linux installer with a `.sh` extension, first identify its exact filename using `ls -lh`.

### Command
```bash
chmod +x ZAP_*_unix.sh
```

### Execution
Adds executable permission to the installer.

### Explanation
- `chmod` changes file permissions.
- `+x` adds executable permission.
- `*` matches the version-specific filename.

### Command
```bash
./ZAP_*_unix.sh
```

### Execution
Starts the OWASP ZAP installation wizard.

Follow the installation instructions and complete the setup.

**Note:** If you downloaded a different package format, follow the instructions for that package rather than using these commands.

## Step 10: Launch OWASP ZAP

### Execution
1. Open the Ubuntu application menu.
2. Search for OWASP ZAP or ZAP.
3. Click the application to launch it.

### Expected Output
The OWASP ZAP startup window appears.

## Step 11: Create a ZAP Session

### Execution
1. Select whether to persist the session.
2. For a basic practical, choose a temporary session if available.
3. Click Start or Continue.

### Explanation
A ZAP session stores information collected during testing, including sites, requests, responses and alerts.

## Step 12: Understand the ZAP Interface

### Execution
Explore the main interface.

Important sections include:

- Quick Start
- Sites
- History
- Alerts
- Request
- Response
- HUD

### Explanation
These sections help testers navigate websites, inspect traffic and review potential security findings.

## Step 13: Open the Quick Start Section

### Execution
1. Select **Quick Start**.
2. Review the available testing options.
3. Locate the automated scan option.

### Explanation
Quick Start provides shortcuts for accessing common ZAP functions.

## Step 14: Open an Authorized Test Application

### Test Application
```text
http://localhost:3000
```

### Execution
Use a deliberately vulnerable local training application, such as OWASP Juice Shop, running on your own machine.

If the application is not installed or running, do not proceed with scanning until it is available.

### Explanation
A local training application provides a controlled environment for learning web application security testing.

## Step 15: Configure the ZAP Proxy

### Execution
1. Open ZAP settings.
2. Locate the local proxy configuration.
3. Check the proxy address and port.
4. Use the configured ZAP proxy in a separate test browser profile.

### Typical Proxy Details
```text
Proxy Host: 127.0.0.1
Proxy Port: 8080
```

### Explanation
ZAP acts as an intermediary between the browser and the web application, allowing requests and responses to be inspected.

The port may differ if another application is already using 8080.

## Step 16: Browse the Test Application

### Execution
1. Open the configured test browser.
2. Navigate to the local training application.
3. Browse its available pages.
4. Observe the requests in ZAP's History section.

### Explanation
Browsing generates HTTP requests that ZAP can capture and organize.

## Step 17: Perform a Passive Scan

### Execution
1. Browse the authorized local application through ZAP.
2. Open the **Alerts** section.
3. Review alerts generated during browsing.
4. Inspect the details of each alert.

### Explanation
Passive scanning analyzes observed traffic without intentionally sending additional attack requests.

It can identify potential issues such as:
- Missing security headers.
- Cookie configuration concerns.
- Information disclosure.
- Other observable security weaknesses.

## Step 18: Explore the Sites Section

### Execution
1. Open the **Sites** panel.
2. Expand the local test application.
3. Review the discovered pages and endpoints.

### Explanation
The Sites panel organizes the application structure discovered by ZAP.

## Step 19: Explore the History Section

### Execution
1. Open **History**.
2. Select a captured request.
3. Review the request and response details.

### Explanation
History stores HTTP communication observed during browsing.

Important details include:
- Request method.
- URL.
- HTTP status code.
- Request headers.
- Response headers.
- Response body.

## Step 20: Review Security Alerts

### Execution
1. Open the **Alerts** panel.
2. Select an alert.
3. Review its risk level.
4. Read the description and evidence.
5. Review the suggested solution.

### Explanation
ZAP groups potential security findings into alerts.

Common risk categories include:
- High
- Medium
- Low
- Informational

An alert is an indication that something may require investigation, not automatic proof of an exploitable vulnerability.

## Step 21: Explore Active Scan

### Execution
1. Use only your local training application.
2. Select the authorized target in the Sites panel.
3. Open the active scan option.
4. Review the scan configuration.
5. Do not start the scan until you have confirmed that the target is your own lab application.

### Explanation
Active scanning sends additional test requests to identify possible vulnerabilities.

Unlike passive scanning, active scanning can affect the target application. It should only be performed in an authorized lab environment.

## Step 22: Save or Export the Report

### Execution
1. Open the **Report** menu or reporting option.
2. Select an available report format.
3. Choose HTML or another supported format.
4. Save the report in the Practical-07 Reports directory.

### Explanation
ZAP reports help document alerts, risk levels, evidence and recommendations.

Report formats depend on the installed ZAP version and available reporting features.

## Step 23: Create the Reports Directory

### Command
```bash
cd ~/Cybersecurity/OWASP-ZAP/Practical-07
mkdir -p Reports
```

### Execution
Creates a directory for storing ZAP reports.

## Step 24: Create the Practical Execution Report

### Command
```bash
nano Reports/OWASP-ZAP-Execution-Report.md
```

### Execution
Opens Nano to create the practical report.

### Content to Paste
```text
Practical 07: OWASP ZAP Web Application Security Testing

1. Installed OWASP ZAP.
2. Created a ZAP session.
3. Explored the ZAP interface.
4. Configured the local proxy.
5. Connected a test browser.
6. Browsed an authorized local training application.
7. Observed HTTP requests in History.
8. Reviewed passive scan alerts.
9. Explored the Sites panel.
10. Reviewed security findings and recommendations.
11. Explored active scan configuration in the local lab.
12. Exported or reviewed the security report.
```

### Save and Exit
- Press `Ctrl + O` to save.
- Press `Enter` to confirm.
- Press `Ctrl + X` to exit.

## Step 25: Verify Created Files

### Command
```bash
find . -maxdepth 3 -type f
```

### Execution
Lists the files created inside the Practical-07 directory.

### Expected Structure
```text
Practical-07/
├── Reports/
│   ├── OWASP-ZAP-Execution-Report.md
│   └── ZAP-Report.html
└── OWASP-ZAP-Notes.md
```

The HTML report appears only after exporting it from ZAP.

## Conclusion

In this practical, OWASP ZAP was used to understand web application security testing.

The execution covered installation, session creation, proxy configuration, browsing an authorized test application, passive scanning, reviewing alerts, exploring active scan configuration and exporting reports.

OWASP ZAP is an important web security testing tool used by authorized security testers to identify and investigate potential weaknesses in web applications.

**Security Note:** Perform active scans only against applications you own or have explicit permission to test.
