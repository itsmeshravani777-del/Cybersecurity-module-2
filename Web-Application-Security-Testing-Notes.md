# PRACTICAL 08 – WEB APPLICATION SECURITY TESTING

## 1. Introduction to Web Application Security

Web application security is the process of identifying, analyzing, preventing and fixing security weaknesses in websites and web-based applications.

Web applications are commonly used for online shopping, banking, education, communication, social networking and business operations. Since these applications process user information, passwords, payment details and other sensitive data, they must be protected against unauthorized access and attacks.

Web application security testing helps security professionals identify weaknesses before attackers can exploit them.

The purpose of this practical is to understand how web applications communicate with servers, how common vulnerabilities occur, and how security testing tools can be used to identify potential weaknesses.

Testing in this practical is performed using OWASP Juice Shop, an intentionally vulnerable web application designed for security education and authorized practice.

## 2. Objectives of Web Application Security Testing

The main objectives are:

- Understand how web applications communicate with servers.
- Learn the basics of HTTP requests and responses.
- Identify common web application vulnerabilities.
- Understand SQL Injection and Cross-Site Scripting.
- Study authentication and authorization mechanisms.
- Learn how to intercept and analyze web traffic.
- Understand passive and active vulnerability scanning.
- Use Burp Suite and OWASP ZAP for security analysis.
- Learn vulnerability documentation and reporting.
- Understand methods for preventing common web attacks.

## 3. Introduction to Web Applications

A web application is software that runs on a web server and can be accessed through a web browser.

Examples include:

- Online shopping websites.
- Banking applications.
- Social media platforms.
- Learning management systems.
- Email services.
- Online booking systems.

### 3.1 How a Web Application Works

A typical web application contains three major components:

**1. Client**

The client is usually a web browser such as Firefox or Chrome. It sends requests to the server and displays the returned information.

**2. Server**

The server receives client requests, processes application logic, communicates with databases and sends responses.

**3. Database**

The database stores application information such as user accounts, product details, transaction records and other data.

### 3.2 Basic Communication Process

1. The user opens a website in a browser.
2. The browser sends an HTTP or HTTPS request.
3. The web server receives and processes the request.
4. The server may communicate with a database.
5. The server generates a response.
6. The browser displays the returned content.

This communication process is important because web security testing examines how requests and responses are handled.

## 4. Understanding HTTP and HTTPS

HTTP stands for Hypertext Transfer Protocol. It is a communication protocol used to transfer information between web browsers and web servers.

HTTPS stands for Hypertext Transfer Protocol Secure. It uses TLS encryption to protect communication between the client and server.

### 4.1 Difference Between HTTP and HTTPS

| HTTP | HTTPS |
|---|---|
| Communication is not encrypted by HTTP itself. | Communication is protected using TLS. |
| Data may be exposed if transmitted without additional protection. | Helps protect data confidentiality and integrity. |
| Uses port 80 by default. | Uses port 443 by default. |
| Does not provide TLS server authentication. | Uses TLS certificates for server authentication. |

HTTPS is important when handling passwords, personal information, payment information and session tokens.

### 4.2 Common HTTP Methods

HTTP methods describe the action requested by the client.

| Method | Description |
|---|---|
| GET | Retrieves information from a server. |
| POST | Submits data to a server. |
| PUT | Creates or replaces a resource. |
| PATCH | Updates part of an existing resource. |
| DELETE | Requests deletion of a resource. |
| HEAD | Retrieves response headers without the response body. |
| OPTIONS | Requests information about supported communication options. |

### 4.3 HTTP Status Codes

HTTP status codes indicate the result of a request.

| Status Code | Meaning |
|---|---|
| 200 OK | Request completed successfully. |
| 201 Created | A resource was created successfully. |
| 301 Moved Permanently | Resource has a permanent new location. |
| 302 Found | Temporary redirection. |
| 400 Bad Request | The request contains invalid information. |
| 401 Unauthorized | Authentication is required or has failed. |
| 403 Forbidden | Access to the requested resource is denied. |
| 404 Not Found | Requested resource does not exist. |
| 405 Method Not Allowed | HTTP method is not supported for the resource. |
| 500 Internal Server Error | Server encountered an unexpected error. |

## 5. Understanding HTTP Requests and Responses

An HTTP request is a message sent by a browser or client to a web server.

An HTTP response is the message returned by the server after processing the request.

### 5.1 Example HTTP Request

    GET / HTTP/1.1
    Host: localhost:3000
    User-Agent: Mozilla/5.0
    Accept: text/html

Explanation:

- GET: Requests information from the server.
- /: Represents the homepage path.
- HTTP/1.1: Specifies the HTTP protocol version.
- Host: Identifies the destination server.
- User-Agent: Provides information about the client.
- Accept: Specifies the content types accepted by the browser.

### 5.2 Example HTTP Response

    HTTP/1.1 200 OK
    Content-Type: text/html

The server returns a status code and response headers, followed by the response body when applicable.

### 5.3 HTTP Headers

HTTP headers provide additional information about requests and responses.

Common headers include:

- Host: Identifies the destination server.
- User-Agent: Identifies the browser or client.
- Content-Type: Specifies the format of the message body.
- Authorization: Carries authentication credentials or tokens.
- Cookie: Sends stored cookies to the server.
- Set-Cookie: Allows the server to create or update cookies.
- Content-Length: Indicates the size of the message body.

Understanding headers helps security testers identify configuration problems and analyze how applications manage sessions and authentication.

## 6. Common Web Application Vulnerabilities

A vulnerability is a weakness in an application that may allow unauthorized actions, data exposure or other security problems.

Common web application vulnerabilities include:

- SQL Injection.
- Cross-Site Scripting.
- Broken Access Control.
- Authentication weaknesses.
- Security misconfiguration.
- Sensitive information exposure.
- Insecure session management.
- Cross-Site Request Forgery.
- Server-Side Request Forgery.

The OWASP Top 10 is a widely used awareness document that describes important categories of web application security risks.

Reference: https://owasp.org/www-project-top-ten/

## 7. SQL Injection (SQLi)

SQL Injection is a web application vulnerability that occurs when untrusted user input is incorrectly included in database queries.

It may allow an attacker to interfere with database operations.

### 7.1 How SQL Injection Occurs

Web applications often use SQL queries to retrieve or modify information in a database.

Example of an unsafe SQL query:

    SELECT * FROM users
    WHERE username = 'USER_INPUT';

If an application directly inserts user input into a SQL query without proper handling, the input may change the intended query logic.

### 7.2 Possible Effects of SQL Injection

- Unauthorized access to database records.
- Exposure of sensitive information.
- Authentication bypass.
- Modification of stored information.
- Deletion of database records.
- Compromise of application data.

### 7.3 How to Identify SQL Injection

Security testers can:

1. Identify application fields that accept user input.
2. Observe how input is transmitted to the server.
3. Inspect requests using Burp Suite.
4. Review application responses for unexpected database errors.
5. Use authorized Juice Shop training challenges.
6. Verify findings without accessing unrelated data.

### 7.4 Prevention of SQL Injection

- Use parameterized queries.
- Avoid direct string concatenation when constructing SQL statements.
- Validate input according to expected data types.
- Apply least-privilege database permissions.
- Avoid exposing detailed database errors to users.
- Use secure database access libraries.

Parameterized queries separate SQL instructions from user-supplied data and are one of the most important protections against SQL Injection.

## 8. Cross-Site Scripting (XSS)

Cross-Site Scripting is a vulnerability that occurs when an application handles untrusted content in an unsafe way, allowing browser-side scripts to execute.

It can affect users who visit vulnerable application pages.

### 8.1 Types of XSS

**1. Reflected XSS**

Occurs when malicious input is included in a server response and executed by the browser.

**2. Stored XSS**

Occurs when unsafe content is stored by an application and later displayed to other users.

**3. DOM-Based XSS**

Occurs when client-side JavaScript processes untrusted data and inserts it into the page unsafely.

### 8.2 Possible Effects of XSS

- Unauthorized actions performed through a victim's browser.
- Exposure of sensitive information accessible to scripts.
- Manipulation of webpage content.
- Phishing and misleading content.
- Abuse of authenticated browser sessions.

### 8.3 How to Identify XSS

1. Identify application input fields.
2. Observe how submitted data is displayed.
3. Inspect related requests and responses.
4. Study the application's handling of special characters.
5. Use Juice Shop's designated XSS training challenges.
6. Verify the result in the local test environment.

### 8.4 Prevention of XSS

- Apply context-aware output encoding.
- Sanitize untrusted HTML when HTML input is required.
- Avoid unsafe DOM manipulation.
- Use safe JavaScript APIs.
- Implement an appropriate Content Security Policy.
- Validate input as an additional security measure.

## 9. Authentication Testing

Authentication is the process of verifying the identity of a user.

Most web applications use authentication to protect private pages and user information.

Common authentication methods include:

- Username and password.
- Multi-factor authentication.
- One-time passwords.
- Authentication tokens.
- Biometric authentication.

### 9.1 Common Authentication Weaknesses

- Weak password requirements.
- Improper password reset mechanisms.
- Missing multi-factor authentication where appropriate.
- Insecure credential transmission.
- Poor session management.
- Improper handling of failed login attempts.

### 9.2 Authentication Testing Procedure

1. Open the local Juice Shop application.
2. Navigate to its login page.
3. Submit valid test credentials if available.
4. Observe the login request in Burp Suite.
5. Examine the response and authentication-related headers.
6. Observe the application's behavior after logout.
7. Review whether protected functionality requires authentication.

### 9.3 Authentication Security Recommendations

- Enforce strong password policies.
- Store passwords using secure password hashing algorithms.
- Use HTTPS.
- Implement multi-factor authentication where appropriate.
- Apply rate limiting to login attempts.
- Protect password reset functionality.
- Manage sessions securely.

## 10. Authorization and Access Control Testing

Authorization determines what an authenticated user is allowed to access.

Authentication verifies identity, whereas authorization determines permissions.

### 10.1 Common Access Control Problems

**1. Broken Access Control**

Occurs when users can perform actions or access information beyond their assigned permissions.

**2. Insecure Direct Object Reference (IDOR)**

Occurs when an application exposes references to internal objects and does not properly verify whether the user is allowed to access them.

**3. Privilege Escalation**

Occurs when a user gains permissions beyond the level assigned to their account.

### 10.2 Access Control Testing Procedure

1. Understand the application's available user roles.
2. Identify pages and functions requiring authentication.
3. Observe requests made by authenticated and unauthenticated users.
4. Review how the application handles unauthorized requests.
5. Study relevant Juice Shop training challenges.
6. Document any verified authorization weakness.

### 10.3 Prevention

- Enforce authorization checks on the server.
- Verify resource ownership.
- Apply role-based access control.
- Follow the principle of least privilege.
- Do not rely only on frontend restrictions.
- Deny access by default unless explicitly permitted.

## 11. Introduction to OWASP Juice Shop

OWASP Juice Shop is an intentionally vulnerable web application developed for security training and educational purposes.

It provides a safe environment for learning about common web vulnerabilities and security testing techniques.

### 11.1 Features

- Interactive web application.
- Vulnerability training challenges.
- Authentication and authorization scenarios.
- SQL Injection exercises.
- Cross-Site Scripting exercises.
- Security testing practice.
- Integration with tools such as Burp Suite and OWASP ZAP.

Official website:

https://owasp.org/www-project-juice-shop/

### 11.2 Running Juice Shop Using Docker

Docker allows applications to run inside isolated containers.

First, check Docker installation:

    docker --version

Explanation:

- docker: Runs the Docker command-line tool.
- --version: Displays the installed Docker version.

Check running containers:

    docker ps

Explanation:

- ps: Displays currently running containers.
- An empty list means no containers are currently running.

Download the Juice Shop image:

    docker pull bkimminich/juice-shop

Explanation:

- pull: Downloads an image.
- bkimminich/juice-shop: The Juice Shop container image.

Start Juice Shop:

    docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop

Explanation:

- docker run: Creates and starts a container.
- -d: Runs the container in the background.
- --name juice-shop: Assigns a container name.
- -p 3000:3000: Maps host port 3000 to container port 3000.
- bkimminich/juice-shop: Specifies the image to run.

Verify the container:

    docker ps

Open the application:

    http://localhost:3000

The Juice Shop homepage should now be accessible through the browser.

### 11.3 Stopping and Restarting Juice Shop

Stop the container:

    docker stop juice-shop

Restart the existing container:

    docker start juice-shop

Remove the container when no longer needed:

    docker rm juice-shop

The container must be stopped before it can be removed. Removing a container does not automatically remove its downloaded image.

Remove the image if it is no longer needed:

    docker rmi bkimminich/juice-shop

## 12. Introduction to Burp Suite

Burp Suite is a web application security testing platform used to inspect, intercept and modify HTTP requests and responses.

It is widely used by penetration testers and application security professionals.

Burp Suite Community Edition provides basic manual testing capabilities.

Official website:

https://portswigger.net/burp

### 12.1 Important Burp Suite Components

**1. Proxy**

Intercepts communication between a browser and a web server.

**2. HTTP History**

Stores a history of HTTP requests and responses observed by Burp.

**3. Repeater**

Allows testers to resend and manually modify requests in an authorized testing environment.

**4. Intruder**

Supports automated request testing using configured payloads. Its capabilities vary by edition.

**5. Decoder**

Helps encode and decode common data formats.

**6. Comparer**

Compares two pieces of data to identify differences.

### 12.2 Configuring Burp Suite

1. Open Burp Suite Community Edition.
2. Select Temporary Project.
3. Choose Use Burp Defaults.
4. Click Start Burp.
5. Open Proxy settings.
6. Check the proxy listener configuration.

The common local proxy address is:

    127.0.0.1:8080

### 12.3 Configuring Firefox Proxy

1. Open Firefox.
2. Go to Settings.
3. Search for Network Settings.
4. Open the connection settings.
5. Select Manual Proxy Configuration.
6. Enter 127.0.0.1 as the HTTP proxy.
7. Enter 8080 as the port.
8. Configure the proxy for all protocols if required.
9. Save the settings.

The browser can now send traffic through Burp Suite.

For HTTPS inspection, configure Burp's certificate in a dedicated testing browser profile when needed. Do not disable certificate verification globally.

### 12.4 Intercepting HTTP Requests

1. Open Burp Suite.
2. Select Proxy.
3. Open the Intercept tab.
4. Turn Intercept on.
5. Open Juice Shop in Firefox.
6. Observe the intercepted request.
7. Review its method, URL and headers.
8. Click Forward to send the request.
9. Turn interception off when normal browsing is required.

### 12.5 Analyzing HTTP History

1. Open Proxy.
2. Select HTTP History.
3. Browse Juice Shop.
4. Select an observed request.
5. Review the Request and Response panels.
6. Examine headers, parameters, status codes and response content.

HTTP History helps testers understand how an application communicates with its server.

## 13. Introduction to OWASP ZAP

OWASP ZAP stands for OWASP Zed Attack Proxy.

It is an open-source web application security testing tool used to identify potential security vulnerabilities.

Official website:

https://www.zaproxy.org/

### 13.1 Important Features

- Intercepting HTTP and HTTPS traffic.
- Passive vulnerability scanning.
- Active vulnerability scanning.
- Website exploration.
- Request and response analysis.
- Security alert generation.
- Vulnerability reporting.
- Automated security testing.

### 13.2 Main ZAP Interface Components

**1. Sites Tree**

Displays websites and resources discovered during browsing.

**2. History**

Shows HTTP requests and responses recorded by ZAP.

**3. Alerts**

Displays potential security findings.

**4. Request and Response Panels**

Show the details of selected HTTP communication.

**5. Active Scan**

Runs active security tests against an authorized target.

### 13.3 Configuring ZAP

1. Open OWASP ZAP.
2. Select a temporary session if prompted.
3. Start the application.
4. Use the manual exploration or automated scan option.
5. Enter the local Juice Shop address:

    http://localhost:3000

6. Browse the application through ZAP.
7. Review the Sites tree and History panels.

## 14. Passive Vulnerability Scanning

Passive scanning analyzes HTTP requests and responses without deliberately sending attack payloads to the target.

It helps identify potential security problems in observed traffic.

### 14.1 Examples of Passive Scan Findings

- Missing security headers.
- Insecure cookie configuration.
- Information disclosure.
- Potentially unsafe server configuration.
- Other security-related response issues.

### 14.2 Passive Scanning Procedure

1. Open OWASP ZAP.
2. Configure it to observe the local Juice Shop application.
3. Browse different pages.
4. Allow ZAP to analyze the observed traffic.
5. Open the Alerts tab.
6. Select an alert.
7. Read the description and evidence.
8. Review the recommended solution.

Passive scanning is generally a good starting point because it does not intentionally attack the application.

## 15. Active Vulnerability Scanning

Active scanning sends specially constructed requests to test how an application responds to potential attacks.

It may identify vulnerabilities that cannot be detected through passive analysis alone.

### 15.1 Active Scanning Procedure

1. Confirm the authorized target is the local Juice Shop application.
2. Review the target scope.
3. Select the intended target.
4. Open the Active Scan feature.
5. Configure the scan appropriately.
6. Start the scan.
7. Wait for completion.
8. Review the generated alerts.
9. Investigate and verify important findings.

### 15.2 Important Safety Considerations

- Only scan applications you own or have permission to test.
- Active scanning may modify application data.
- Use a disposable local test environment.
- Avoid scanning real websites without authorization.
- Do not assume every alert represents a confirmed vulnerability.

## 16. Understanding Vulnerability Severity

Security tools assign risk levels to findings.

| Severity | Description |
|---|---|
| Informational | Provides useful security information. |
| Low | Represents a limited security concern. |
| Medium | Indicates a vulnerability with moderate potential impact. |
| High | Represents a serious security weakness. |
| Critical | Represents a severe vulnerability that may cause significant damage. |

Severity should be assessed using actual impact, exploitability and application context rather than relying only on the scanner's label.

## 17. Analyzing Security Alerts

An alert is a notification generated by a security tool when it identifies a possible security issue.

### 17.1 Information to Examine

- Alert name.
- Risk level.
- Affected URL.
- Vulnerability description.
- Evidence.
- Request and response details.
- Possible impact.
- Recommended solution.

### 17.2 False Positives

A false positive occurs when a security tool reports a possible vulnerability that does not actually exist.

For example, a scanner may report a missing header even though the application does not require that particular header for its security design.

Therefore, findings must be manually reviewed and verified.

### 17.3 False Negatives

A false negative occurs when a real vulnerability exists but the security tool does not detect it.

Automated scanners cannot identify every vulnerability. Manual testing and source-code review may also be necessary.

## 18. Comparing Burp Suite and OWASP ZAP

| Feature | Burp Suite | OWASP ZAP |
|---|---|---|
| HTTP interception | Yes | Yes |
| HTTP history | Yes | Yes |
| Manual request testing | Yes | Yes |
| Passive scanning | Available | Available |
| Active scanning | Available | Available |
| Request modification | Yes | Yes |
| Automated reporting | Available | Available |
| Open-source | Community Edition is not fully open-source | Yes |

### 18.1 When to Use Burp Suite

Burp Suite is useful for:

- Manual request analysis.
- Intercepting browser traffic.
- Authentication testing.
- Request modification.
- Investigating application behavior.

### 18.2 When to Use OWASP ZAP

OWASP ZAP is useful for:

- Automated vulnerability scanning.
- Passive traffic analysis.
- Website exploration.
- Security alert generation.
- Automated testing workflows.

Both tools can complement each other during web application security assessments.

## 19. Web Application Security Best Practices

Developers should follow security practices to reduce the risk of web application attacks.

Important practices include:

1. Use HTTPS for communication.
2. Validate input on the server.
3. Use parameterized SQL queries.
4. Apply output encoding to prevent XSS.
5. Implement secure authentication.
6. Enforce authorization checks on the server.
7. Protect session cookies using appropriate security attributes.
8. Configure suitable security headers.
9. Keep software and dependencies updated.
10. Avoid exposing sensitive error information.
11. Follow the principle of least privilege.
12. Perform regular security assessments.
13. Maintain secure logging and monitoring.
14. Protect sensitive data through appropriate encryption.

## 20. Vulnerability Assessment and Reporting

A vulnerability report documents the security problems discovered during testing.

Professional reports help developers understand the issue and apply appropriate fixes.

### 20.1 Important Report Sections

**1. Vulnerability Title**

A short name describing the security issue.

**2. Severity**

Indicates the estimated risk level.

**3. Affected Component**

Identifies the application page, endpoint or functionality.

**4. Description**

Explains the vulnerability and how it occurs.

**5. Evidence**

Includes relevant screenshots, request details or scanner findings.

**6. Impact**

Describes the possible consequences.

**7. Recommendation**

Explains how the issue can be corrected.

**8. Verification**

Records whether the vulnerability was successfully fixed and retested.

### 20.2 Example Vulnerability Report

| Field | Example |
|---|---|
| Application | Local OWASP Juice Shop |
| Finding | Missing security header |
| Testing Tool | OWASP ZAP |
| Severity | Based on verified impact |
| Affected Component | HTTP response |
| Evidence | ZAP alert and response headers |
| Recommendation | Configure appropriate security headers |
| Status | Requires verification |

## 21. Limitations of Automated Security Testing

Automated security tools are useful, but they have limitations.

- They may produce false positives.
- They may fail to detect complex vulnerabilities.
- They cannot always understand application business logic.
- Authentication-dependent areas may require configuration.
- Some vulnerabilities require manual verification.
- Results depend on the scan configuration and application coverage.
- Active scans may affect application data.

For these reasons, professional security assessments combine automated tools with manual testing and code review.

## 22. Conclusion

Web application security testing is an important part of cybersecurity because web applications frequently process sensitive user information and business data.

In this practical, the concepts of HTTP requests and responses, common web vulnerabilities, SQL Injection, Cross-Site Scripting, authentication, authorization and access control were studied.

OWASP Juice Shop provides a controlled environment for understanding common web application security weaknesses. Burp Suite helps inspect and analyze web traffic, while OWASP ZAP provides passive and active vulnerability scanning capabilities.

By understanding these tools and techniques, beginners can develop the knowledge required to identify, analyze, document and help prevent web application security vulnerabilities.

## 23. References

1. OWASP Top 10: https://owasp.org/www-project-top-ten/
2. OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
3. Burp Suite Documentation: https://portswigger.net/burp/documentation
4. OWASP ZAP Documentation: https://www.zaproxy.org/docs/
5. HTTP Semantics – RFC 9110: https://www.rfc-editor.org/rfc/rfc9110
6. MDN Web Docs – HTTP: https://developer.mozilla.org/en-US/docs/Web/HTTP
7. OWASP SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
8. OWASP Cross Site Scripting Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
9. OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
10. Docker Documentation: https://docs.docker.com/

------------------------------------------------------------------------------------------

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

## Step 2: Create the Practical 08 Folder

### Command
```bash
mkdir -p Web-Application-Security/Practical-08
```

### Execution
Creates the Web-Application-Security folder and its Practical-08 subfolder.

### Explanation
- `mkdir` creates a directory.
- `-p` creates parent directories if they do not exist.

## Step 3: Navigate to the Practical Folder

### Command
```bash
cd Web-Application-Security/Practical-08
```

### Execution
Moves into the Practical-08 directory.

## Step 4: Check Docker Installation

### Command
```bash
docker --version
```

### Execution
Checks whether Docker is installed.

### Expected Output
```text
Docker version ...
```

If Docker is not installed, continue with the next steps.

## Step 5: Update Ubuntu Packages

### Command
```bash
sudo apt update
```

### Execution
Refreshes package information from Ubuntu repositories.

### Explanation
- `sudo` runs the command with administrator privileges.
- `apt` is Ubuntu's package manager.
- `update` refreshes package information.

## Step 6: Install Docker

### Command
```bash
sudo apt install docker.io
```

### Execution
Installs Docker Engine from Ubuntu repositories.

### Explanation
Docker allows applications to run inside isolated containers.

## Step 7: Verify Docker Installation

### Command
```bash
docker --version
```

### Execution
Displays the installed Docker version.

### Expected Output
```text
Docker version ...
```

## Step 8: Start Docker Service

### Command
```bash
sudo service docker start
```

### Execution
Starts the Docker service.

### Explanation
Docker needs to be running before containers can be launched.

If your Ubuntu environment uses Docker Desktop integration, start Docker Desktop on Windows instead.

## Step 9: Check Docker Status

### Command
```bash
sudo docker ps
```

### Execution
Displays currently running Docker containers.

### Expected Output
```text
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
```

An empty list is normal if no containers are running yet.

## Step 10: Download OWASP Juice Shop

### Command
```bash
sudo docker pull bkimminich/juice-shop
```

### Execution
Downloads the OWASP Juice Shop Docker image.

### Explanation
OWASP Juice Shop is an intentionally vulnerable web application designed for learning and practicing web application security testing.

## Step 11: Run OWASP Juice Shop

### Command
```bash
sudo docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop
```

### Execution
Starts the Juice Shop application inside a Docker container.

### Explanation
- `docker run` creates and starts a container.
- `-d` runs it in the background.
- `--name juice-shop` assigns a container name.
- `-p 3000:3000` maps port 3000 on the computer to port 3000 inside the container.
- `bkimminich/juice-shop` specifies the Docker image.

## Step 12: Verify the Container

### Command
```bash
sudo docker ps
```

### Execution
Checks whether the Juice Shop container is running.

### Expected Output
The output should contain a container named:

```text
juice-shop
```

Its status should show that it is running.

## Step 13: Open OWASP Juice Shop

### Website
```text
http://localhost:3000
```

### Execution
1. Open your browser.
2. Enter the above address.
3. Wait for the Juice Shop application to load.

### Expected Output
The OWASP Juice Shop homepage appears.

### Explanation
The application provides a controlled environment for practicing web application security testing.

## Step 14: Understand the Juice Shop Interface

### Execution
Explore the following application sections:

- Homepage
- Product listings
- Search functionality
- Login page
- Registration page
- Shopping cart

### Explanation
These features provide examples of common web application functionality that can be examined during security testing.

## Step 15: Configure Burp Suite Proxy

### Execution
1. Launch Burp Suite Community Edition.
2. Open the Proxy tab.
3. Check the Proxy listener settings.
4. Confirm that the listener is running on `127.0.0.1:8080`.
5. Configure a separate testing browser profile to use this proxy.

### Proxy Details
```text
Proxy Host: 127.0.0.1
Proxy Port: 8080
```

### Explanation
Burp Suite acts as an intermediary between the browser and Juice Shop, allowing HTTP requests and responses to be inspected.

## Step 16: Capture HTTP Requests Using Burp Suite

### Execution
1. Open Burp Suite.
2. Select Proxy → Intercept.
3. Enable interception.
4. Open Juice Shop in the configured browser.
5. Observe the intercepted requests.

### Explanation
Burp Suite captures requests sent by the browser to the web application.

Important request details include:
- HTTP method
- URL
- Host header
- Request headers
- Parameters

## Step 17: Inspect HTTP History

### Execution
1. Open Burp Suite.
2. Select Proxy → HTTP history.
3. Select a captured request.
4. Inspect the request and response.

### Explanation
HTTP history stores captured communication between the browser and the web application.

It helps understand how application features communicate with the server.

## Step 18: Use Burp Suite Repeater

### Execution
1. Select a Juice Shop request from HTTP history.
2. Right-click the request.
3. Select Send to Repeater.
4. Open the Repeater tab.
5. Click Send.
6. Review the server response.

### Explanation
Repeater allows requests to be resent and modified for controlled testing.

Only test requests belonging to your local Juice Shop application.

## Step 19: Configure OWASP ZAP

### Execution
1. Launch OWASP ZAP.
2. Create a temporary session.
3. Open the Quick Start section.
4. Check the local proxy configuration.
5. Configure a separate testing browser profile to use the ZAP proxy.

### Typical Proxy Details
```text
Proxy Host: 127.0.0.1
Proxy Port: 8080
```

If Burp Suite is already using port 8080, stop its listener or configure ZAP to use another available port.

### Explanation
OWASP ZAP intercepts and analyzes web application traffic to identify potential security issues.

## Step 20: Browse Juice Shop Through ZAP

### Website
```text
http://localhost:3000
```

### Execution
1. Open the browser configured for ZAP.
2. Visit the Juice Shop homepage.
3. Browse different application pages.
4. Observe captured requests in the History panel.

### Explanation
Browsing the application generates HTTP traffic that ZAP can inspect.

## Step 21: Perform Passive Scanning

### Execution
1. Browse the Juice Shop application through ZAP.
2. Open the Alerts section.
3. Review the alerts generated during browsing.
4. Select individual alerts.
5. Read their descriptions and recommendations.

### Explanation
Passive scanning analyzes observed traffic without intentionally sending additional attack requests.

It may identify:
- Missing security headers.
- Cookie configuration issues.
- Information disclosure.
- Other observable security concerns.

## Step 22: Explore SQL Injection Testing

### Execution
1. Open Juice Shop.
2. Locate its login or search functionality.
3. Review how the application accepts user input.
4. Use the local training application's guided challenges to understand SQL injection.
5. Observe the HTTP requests and responses using Burp Suite or ZAP.

### Example Test Input
```text
' OR '1'='1
```

### Explanation
SQL injection occurs when untrusted user input is incorrectly included in database queries.

The example is a commonly used training input. Use it only in the local Juice Shop lab.

Do not assume that a response indicates a vulnerability without investigating the evidence.

## Step 23: Explore Cross-Site Scripting (XSS)

### Execution
1. Open the Juice Shop search functionality.
2. Examine how user input is displayed.
3. Use a guided XSS training challenge.
4. Observe how the application handles the supplied input.

### Example Test Input
```html
<script>alert('XSS')</script>
```

### Explanation
Cross-Site Scripting occurs when an application improperly handles untrusted content that is rendered in a browser.

It may allow attacker-controlled scripts to execute in another user's browser.

Use this test only in your local training application.

## Step 24: Explore Authentication Testing

### Execution
1. Open the Juice Shop login page.
2. Review the login request using Burp Suite or ZAP.
3. Inspect the request parameters and response.
4. Review how the application handles authentication errors.
5. Observe whether session-related information is returned.

### Explanation
Authentication testing examines how an application verifies user identity and manages login sessions.

Never use real account credentials during practice.

## Step 25: Explore Access Control

### Execution
1. Browse the application's available pages.
2. Observe which features are accessible without logging in.
3. Review the requests made when accessing protected features.
4. Use Juice Shop's guided access-control challenges.
5. Document any observed differences in application responses.

### Explanation
Access control determines which resources and operations a user is allowed to access.

Incorrect access control may allow unauthorized users to access restricted information or functionality.

## Step 26: Explore ZAP Active Scan

### Execution
1. Open OWASP ZAP.
2. Select the local Juice Shop target.
3. Locate the Active Scan option.
4. Review the target and scan configuration.
5. Start the scan only against your local Juice Shop instance.
6. Observe the progress and resulting alerts.

### Explanation
Active scanning sends additional test requests to identify potential security weaknesses.

Unlike passive scanning, it can affect the target application. Use it only in your isolated training environment.

## Step 27: Review Security Findings

### Execution
1. Open the Alerts panel in ZAP.
2. Select each finding.
3. Review its risk level.
4. Read the evidence and description.
5. Review the recommended solution.

### Explanation
Security findings may be grouped into different risk categories:

- High
- Medium
- Low
- Informational

An alert is a potential finding and must be verified before being treated as a confirmed vulnerability.

## Step 28: Create the Reports Directory

### Command
```bash
cd ~/Cybersecurity/Web-Application-Security/Practical-08
mkdir -p Reports
```

### Execution
Creates a Reports directory for storing practical documentation.

## Step 29: Create the Practical Execution Report

### Command
```bash
nano Reports/Web-Application-Security-Report.md
```

### Execution
Opens Nano to create a report describing the practical.

### Content to Paste
```text
Practical 08: Web Application Security Testing

1. Installed and verified Docker.
2. Downloaded the OWASP Juice Shop image.
3. Launched Juice Shop locally.
4. Verified the running container.
5. Explored the Juice Shop interface.
6. Configured Burp Suite Proxy.
7. Captured and inspected HTTP requests.
8. Used Burp Suite Repeater.
9. Configured OWASP ZAP.
10. Performed passive scanning.
11. Explored SQL injection and XSS concepts.
12. Examined authentication and access control.
13. Explored active scanning in the local lab.
14. Reviewed and documented security findings.
```

### Save and Exit
- Press `Ctrl + O` to save.
- Press `Enter` to confirm.
- Press `Ctrl + X` to exit.

## Step 30: Verify Created Files

### Command
```bash
find . -maxdepth 3 -type f
```

### Execution
Lists files created inside the Practical-08 directory.

### Expected Structure
```text
Practical-08/
├── Reports/
│   └── Web-Application-Security-Report.md
└── Web-Application-Security-Notes.md
```

The notes file should also be present after saving it.

## Step 31: Stop the Juice Shop Container

### Command
```bash
sudo docker stop juice-shop
```

### Execution
Stops the running Juice Shop container after completing the practical.

### Explanation
Stopping the container releases the resources used by the running application.

### Optional: Remove the Container

```bash
sudo docker rm juice-shop
```

This removes the stopped container. The downloaded Docker image remains available.

## Conclusion

In this practical, OWASP Juice Shop was used as a local training application for web application security testing.

The practical covered Docker setup, application deployment, Burp Suite traffic interception, OWASP ZAP scanning, SQL injection concepts, XSS, authentication, access control, and security report documentation.

These tools help security testers understand web application communication and identify potential vulnerabilities in authorized testing environments.

**Security Note:** Perform security testing only on applications you own or have explicit permission to test. Keep Juice Shop local and do not expose the vulnerable application publicly.
