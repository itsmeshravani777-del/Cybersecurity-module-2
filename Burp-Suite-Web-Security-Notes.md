# PRACTICAL 06: BURP SUITE – WEB APPLICATION SECURITY TESTING

## 1. Aim

To study and perform basic web application security testing using Burp Suite, understand how HTTP requests and responses work, intercept browser traffic, and analyze web application communication in an authorized testing environment.

## 2. Introduction

Burp Suite is an integrated platform used by cybersecurity professionals and penetration testers to identify and analyze security weaknesses in web applications. It acts as an intercepting proxy between a web browser and a web server, allowing testers to inspect and understand the communication taking place between them.

Whenever a user visits a website, the browser sends HTTP or HTTPS requests to the server. The server processes these requests and sends responses containing information such as HTML pages, images, scripts, and other resources.

Burp Suite allows testers to capture, inspect, modify, and forward these requests and responses in a controlled testing environment. It provides several tools that help analyze web application behavior and identify possible security issues.

Burp Suite is commonly used for:

- Web application security testing.
- HTTP request and response analysis.
- Identifying input validation weaknesses.
- Session and cookie analysis.
- Authentication and authorization testing.
- Understanding application communication.
- Learning web security concepts in authorized laboratories.

## 3. Objectives

1. To understand the purpose and working of Burp Suite.
2. To learn how an intercepting proxy works.
3. To configure a browser to communicate through Burp Suite.
4. To capture and analyze HTTP and HTTPS traffic.
5. To understand HTTP requests and responses.
6. To study important Burp Suite tools.
7. To understand cookies, headers, parameters, and sessions.
8. To learn the importance of web application security testing.
9. To understand how security weaknesses can be identified in authorized environments.

## 4. Requirements

### Hardware Requirements

- Computer or laptop.
- Minimum 4 GB RAM recommended.
- Stable internet connection.
- Sufficient storage space.

### Software Requirements

- Ubuntu Linux operating system.
- Burp Suite Community Edition or Professional Edition.
- Modern web browser such as Firefox or Chromium.
- Java Runtime Environment, if required by the selected Burp Suite installation package.
- Authorized practice website or local testing application.

### Testing Environment

Testing should be performed only on applications that you own or have explicit permission to test.

Suitable learning environments include:

- Localhost-based web applications.
- PortSwigger Web Security Academy labs.
- Intentionally vulnerable applications designed for security education.

## 5. Theory and Important Concepts

### 5.1 What is Burp Suite?

Burp Suite is a web application security testing platform developed by PortSwigger.

It provides multiple tools that work together to help security testers examine the communication between browsers and web servers.

Its most important feature is the Proxy tool, which allows testers to intercept requests and responses before they reach their destination.

### 5.2 What is a Proxy Server?

A proxy server acts as an intermediary between a client and a server.

Normally, when a user opens a website, the browser communicates directly with the web server.

When Burp Suite is configured as a proxy, communication passes through Burp Suite first.

**Normal communication:**

Browser → Web Server

**Communication through Burp Suite:**

Browser → Burp Suite Proxy → Web Server

The response follows the reverse path.

Browser ← Burp Suite Proxy ← Web Server

This allows a tester to inspect the information exchanged between the browser and the server.

### 5.3 What is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between web browsers and web servers.

An HTTP request is sent by the client, and the server returns an HTTP response.

Common HTTP methods include:

| Method | Purpose |
|---|---|
| GET | Retrieves information from a server. |
| POST | Sends data to a server. |
| PUT | Creates or replaces a resource, depending on the application. |
| PATCH | Partially updates a resource. |
| DELETE | Requests deletion of a resource. |
| HEAD | Requests response headers without the response body. |

### 5.4 What is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

It uses TLS (Transport Layer Security) to protect communication between a browser and a web server.

HTTPS provides:

- Encryption of transmitted data.
- Authentication of the server.
- Protection against unauthorized modification of data during transmission.

When Burp Suite inspects HTTPS traffic, it uses a trusted testing certificate so that the browser can establish a connection through the proxy.

The Burp CA certificate should only be installed in a browser profile used for authorized testing. It should not be shared publicly or installed unnecessarily on a personal or production system.

### 5.5 HTTP Request

An HTTP request is a message sent by a browser or client to a web server.

A typical request contains:

1. Request line.
2. Request headers.
3. Optional request body.

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

Explanation:

- `GET`: Specifies the HTTP method.
- `/index.html`: Specifies the requested resource.
- `HTTP/1.1`: Specifies the HTTP version.
- `Host`: Identifies the destination website.
- `User-Agent`: Identifies information about the client.
- `Accept`: Indicates the type of content the client can accept.

### 5.6 HTTP Response

An HTTP response is the message returned by a web server after processing a request.

A typical response contains:

1. Status line.
2. Response headers.
3. Response body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 120

<html>
<body>
<h1>Welcome</h1>
</body>
</html>
```

Explanation:

- `HTTP/1.1`: HTTP protocol version.
- `200 OK`: Indicates that the request was successful.
- `Content-Type`: Specifies the type of returned content.
- `Content-Length`: Indicates the response body size.
- HTML content: Contains the actual webpage information.

### 5.7 HTTP Status Codes

HTTP status codes indicate the result of a client's request.

| Status Code | Meaning | Description |
|---|---|---|
| 200 | OK | Request completed successfully. |
| 201 | Created | A resource was successfully created. |
| 301 | Moved Permanently | Resource has a new permanent location. |
| 302 | Found | Temporary redirection. |
| 400 | Bad Request | Server could not process the request. |
| 401 | Unauthorized | Authentication is required or unsuccessful. |
| 403 | Forbidden | Access to the resource is denied. |
| 404 | Not Found | Requested resource does not exist. |
| 500 | Internal Server Error | An unexpected server-side error occurred. |

### 5.8 Cookies and Sessions

**Cookies:** Small pieces of information stored by a browser and associated with a website.

Cookies may contain session identifiers, preferences, and other application information.

**Sessions:** A mechanism used by web applications to maintain information about a user's interaction across multiple requests.

Burp Suite allows testers to inspect cookies and session-related headers in authorized testing environments.

Sensitive cookie values and session tokens must never be published in screenshots or GitHub repositories.

### 5.9 Parameters

Parameters are values sent to a web application as part of a request.

Common types include:

- URL query parameters.
- Form parameters.
- JSON parameters.
- Cookie parameters.

Example:

```http
GET /search?q=security HTTP/1.1
Host: example.com
```

Here, `q` is the parameter name and `security` is its value.

Understanding parameters helps testers examine how applications receive and process user input.

## 6. Important Components of Burp Suite

### 6.1 Proxy

The Proxy tool acts as an intermediary between the browser and the web server.

Main functions:

- Intercepts browser requests.
- Displays HTTP requests and responses.
- Allows inspection of headers and parameters.
- Supports controlled forwarding of requests.
- Helps understand application communication.

### 6.2 Target

The Target tool provides an organized view of the websites and resources encountered during testing.

Important features:

- Displays the site map.
- Organizes discovered application resources.
- Helps identify application structure.
- Supports defining the scope of testing.

### 6.3 Repeater

Repeater allows a tester to send an individual request repeatedly and examine the resulting responses.

It is useful for:

- Understanding server behavior.
- Comparing responses.
- Examining application parameters.
- Testing changes in a controlled environment.

### 6.4 Intruder

Intruder is used for controlled, automated testing of requests.

It supports different attack configurations and payload processing.

Common uses include authorized input validation testing and controlled parameter analysis.

Automated testing should be limited to permitted environments and configured carefully to avoid excessive requests or service disruption.

### 6.5 Decoder

Decoder helps encode and decode data into different formats.

Common formats include:

- URL encoding.
- HTML encoding.
- Base64.
- Hexadecimal.

It is useful when analyzing encoded values found in web requests and responses.

### 6.6 Comparer

Comparer helps compare two pieces of data.

It can be used to identify differences between:

- HTTP requests.
- HTTP responses.
- Application outputs.
- Data captured during different test conditions.

### 6.7 Sequencer

Sequencer analyzes the quality and randomness of session-related tokens generated by an application.

It helps security testers study whether tokens appear sufficiently unpredictable.

## 7. Step-by-Step Procedure

### Step 1: Update Ubuntu

Open the terminal and execute:

```bash
sudo apt update
```

**Explanation:**

- `sudo`: Executes the command with administrative privileges.
- `apt`: Ubuntu's package management tool.
- `update`: Refreshes the available package information.

This command updates package information. It does not itself upgrade installed software.

### Step 2: Download Burp Suite

1. Open a web browser.
2. Visit the official PortSwigger website.
3. Navigate to the Burp Suite download section.
4. Select the Community Edition for Linux.
5. Download the Linux installer.
6. Save the installer in the Downloads directory.

Official website:

https://portswigger.net/burp

Always download Burp Suite from the official source.

### Step 3: Open the Downloads Directory

```bash
cd ~/Downloads
```

**Explanation:**

- `cd`: Changes the current working directory.
- `~`: Represents the current user's home directory.
- `Downloads`: Specifies the Downloads folder.

This command moves the terminal into the folder containing the downloaded installer.

### Step 4: Check the Downloaded File

```bash
ls
```

**Explanation:**

- `ls`: Lists files and directories in the current location.

Identify the downloaded Burp Suite installer.

### Step 5: Make the Installer Executable

Use the following command, replacing the filename with the exact installer name:

```bash
chmod +x burpsuite_community_linux_*.sh
```

**Explanation:**

- `chmod`: Changes file permissions.
- `+x`: Adds execute permission.
- `burpsuite_community_linux_*.sh`: Represents the matching installer filename.

The wildcard `*` matches the remaining characters in the filename.

### Step 6: Run the Installer

```bash
./burpsuite_community_linux_*.sh
```

**Explanation:**

- `./`: Runs a file located in the current directory.
- The remaining part identifies the installer.

Follow the installation wizard and complete the installation.

If the wildcard matches multiple files, use the exact filename instead.

### Step 7: Launch Burp Suite

After installation, open Burp Suite from the Ubuntu applications menu.

Alternatively, use the installed application launcher if available.

When Burp Suite starts:

1. Select Temporary Project for a basic practice session.
2. Select the default configuration.
3. Click Start Burp.

The main Burp Suite interface will appear.

### Step 8: Understand the Burp Suite Interface

Explore the following tabs:

- Dashboard
- Target
- Proxy
- Intruder
- Repeater
- Sequencer
- Decoder
- Comparer

Read the available options and understand the purpose of each tool.

### Step 9: Configure the Browser Proxy

Burp Suite needs browser traffic to pass through its proxy listener.

For a standard local setup:

- Proxy address: `127.0.0.1`
- Proxy port: `8080`

Procedure:

1. Open Burp Suite.
2. Select Proxy.
3. Open Proxy settings.
4. Check the proxy listener configuration.
5. Confirm that the listener is active on the local interface and selected port.
6. Open the browser's network or proxy settings.
7. Configure the browser to use the same local proxy address and port.

The browser and Burp Suite must use matching proxy settings.

### Step 10: Intercept Browser Traffic

1. Open Burp Suite.
2. Navigate to Proxy.
3. Open the Intercept section.
4. Turn interception on.
5. Open the configured browser.
6. Visit an authorized test website.
7. Observe the captured request in Burp Suite.

When interception is enabled, Burp Suite can pause a request before forwarding it to the server.

Use Forward to continue the request.

Use Drop to discard a request.

Use Intercept off when you want traffic to pass without being paused.

### Step 11: Analyze the HTTP Request

When a request is captured, examine:

- HTTP method.
- Requested URL.
- Host header.
- User-Agent header.
- Accept header.
- Cookies, if present.
- Query or form parameters.

Observe how the browser communicates with the server.

Do not copy or publish sensitive authentication information.

### Step 12: Analyze the HTTP Response

After forwarding the request:

1. Open the HTTP history section.
2. Select the captured request.
3. View its corresponding response.
4. Examine the status code.
5. Read the response headers.
6. Inspect the response body.

This helps understand how the server processes requests and returns information.

### Step 13: Use Repeater

1. Select a request from HTTP history.
2. Send it to Repeater using the available context-menu option.
3. Open the Repeater tab.
4. Review the request.
5. Send the request to the authorized test application.
6. Observe the response.

Repeater allows the same request to be examined multiple times in a controlled manner.

### Step 14: Explore Decoder

1. Open the Decoder tab.
2. Enter a sample non-sensitive value.
3. Select an encoding or decoding operation.
4. Observe the resulting output.

For example, a sample Base64 value can be decoded to understand how encoded data is represented.

### Step 15: Explore Comparer

1. Open Comparer.
2. Add two sample request or response messages.
3. Select the comparison option.
4. Examine the differences highlighted by the tool.

This helps identify changes between two versions of a message.

### Step 16: Save the Project or Testing Information

Save the project where the selected Burp Suite edition and project configuration support it.

Before saving or sharing evidence:

- Remove passwords.
- Remove session cookies.
- Remove authentication tokens.
- Remove private personal information.
- Avoid uploading sensitive application data.

## 8. Working and Implementation

Burp Suite works by routing browser communication through an intercepting proxy.

The complete working process can be understood through the following stages:

### Stage 1: Browser Request

The user enters a website address in the browser.

The browser prepares an HTTP or HTTPS request.

### Stage 2: Proxy Interception

The request reaches the Burp Suite Proxy instead of going directly to the web server.

Burp Suite captures the request when interception is enabled.

### Stage 3: Request Inspection

The tester examines the request details, including:

- Request method.
- URL.
- Headers.
- Parameters.
- Cookies.

### Stage 4: Request Forwarding

The tester forwards the request to the destination server.

### Stage 5: Server Processing

The web server processes the request and generates a response.

### Stage 6: Response Analysis

Burp Suite receives and displays the response.

The tester can inspect the status code, headers, and response body.

### Stage 7: Security Assessment

The tester analyzes the observed behavior to understand possible security weaknesses.

**Overall Working Flow:**

```text
User
  |
  v
Web Browser
  |
  v
Burp Suite Proxy
  |
  v
Request Inspection
  |
  v
Web Server
  |
  v
Server Response
  |
  v
Burp Suite Proxy
  |
  v
Response Analysis
  |
  v
Security Assessment
```

## 9. Observations and Output

During the practical, the following observations can be made:

1. Burp Suite acts as an intermediary between the browser and the web server.
2. Browser requests can be captured through the Proxy tool.
3. HTTP requests contain methods, headers, and sometimes request bodies.
4. HTTP responses contain status codes, headers, and response bodies.
5. The Forward option allows an intercepted request to continue.
6. The Drop option discards an intercepted request.
7. HTTP history stores information about captured communication.
8. Repeater allows individual requests to be examined repeatedly.
9. Decoder helps analyze encoded information.
10. Comparer identifies differences between two messages.

### Sample Observation Table

| Component | Observation |
|---|---|
| Proxy | Captures browser communication. |
| Intercept | Pauses requests for inspection. |
| HTTP History | Displays captured requests and responses. |
| Target | Displays the application site map. |
| Repeater | Allows repeated request analysis. |
| Decoder | Performs encoding and decoding operations. |
| Comparer | Identifies differences between messages. |
| Intruder | Supports controlled automated testing. |
| Sequencer | Analyzes token randomness. |

## 10. Real-World Applications

Burp Suite is widely used in web application security assessments.

### 10.1 Web Application Penetration Testing

Security professionals use Burp Suite to inspect application communication and identify potential vulnerabilities in authorized environments.

### 10.2 HTTP Traffic Analysis

It helps understand the structure of requests and responses exchanged between browsers and servers.

### 10.3 Authentication Testing

It helps examine authentication-related requests, cookies, and session behavior.

### 10.4 Input Validation Testing

It supports the examination of how web applications receive and process user-supplied parameters.

### 10.5 Session Management Analysis

It helps security testers study how applications maintain sessions and handle session-related information.

### 10.6 Security Education

Students use Burp Suite to understand web technologies, HTTP communication, and common web application security concepts.

## 11. Advantages and Limitations

### Advantages

1. Provides an integrated platform for web application security testing.
2. Makes HTTP and HTTPS communication easier to inspect.
3. Helps identify potential application weaknesses.
4. Supports manual and controlled automated testing.
5. Provides multiple tools in a single interface.
6. Helps understand browser-server communication.
7. Useful for cybersecurity education and practical training.
8. Supports detailed request and response analysis.

### Limitations

1. Requires basic knowledge of HTTP and web technologies.
2. Initial browser proxy configuration may be confusing for beginners.
3. HTTPS inspection requires correct certificate configuration.
4. Burp Suite Community Edition has fewer features than Professional Edition.
5. Automated testing may generate unwanted traffic if configured incorrectly.
6. Results require manual interpretation and verification.
7. It cannot guarantee that every vulnerability in an application will be detected.
8. Testing must be performed with appropriate authorization.

## 12. Precautions and Ethical Considerations

1. Perform testing only on systems you own or have permission to assess.
2. Do not intercept other people's private communication.
3. Do not test public websites without authorization.
4. Use intentionally vulnerable applications for learning.
5. Do not expose passwords, cookies, or session tokens.
6. Keep the Burp CA certificate restricted to the testing browser profile.
7. Avoid excessive automated requests that could affect application availability.
8. Do not upload confidential requests, responses, or personal information to public repositories.
9. Remove sensitive information before sharing screenshots.
10. Follow responsible disclosure practices when reporting security weaknesses.

## 13. Troubleshooting

### Problem 1: Burp Suite Does Not Start

**Possible reasons:**

- Installation was incomplete.
- Incorrect installer permissions.
- Missing dependencies.
- Insufficient system resources.

**Solution:**

- Verify that the installer completed successfully.
- Check whether the installed application is available.
- Review any error message displayed during startup.
- Install only dependencies required by the official installer.

### Problem 2: Browser Traffic Is Not Appearing in Burp Suite

**Possible reasons:**

- Proxy is disabled.
- Browser proxy settings are incorrect.
- Burp listener is inactive.
- Proxy address or port does not match.

**Solution:**

- Confirm that the Burp proxy listener is running.
- Check that the browser uses `127.0.0.1` and the configured listener port.
- Verify that the browser is using the intended proxy profile.

### Problem 3: Website Does Not Load When Interception Is Enabled

**Reason:**

Burp Suite may be holding the browser request until it is forwarded.

**Solution:**

- Open Proxy → Intercept.
- Review the paused request.
- Select Forward to continue.
- Turn interception off if you do not need to pause requests.

### Problem 4: HTTPS Certificate Warning

**Possible reason:**

The browser does not trust the certificate used by Burp Suite to inspect HTTPS traffic.

**Solution:**

- Use a dedicated browser profile for authorized testing.
- Follow PortSwigger's official instructions for installing and trusting the Burp CA certificate in that profile.
- Verify that the certificate is installed in the correct browser trust store.

### Problem 5: Burp Suite Shows an Unexpected Response

**Possible reasons:**

- The request contains incorrect parameters.
- The application requires authentication.
- The server returned an error.
- The application has changed its behavior.

**Solution:**

- Examine the request and response carefully.
- Check the HTTP status code.
- Review the request headers and parameters.
- Confirm that the testing application is working correctly.

## 14. Important Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `sudo apt update` | Refreshes Ubuntu package information. |
| `cd ~/Downloads` | Opens the Downloads directory. |
| `ls` | Lists files and directories. |
| `chmod +x filename.sh` | Adds execute permission to an installer. |
| `./filename.sh` | Runs an executable file in the current directory. |
| `pwd` | Displays the current working directory. |
| `clear` | Clears the terminal screen. |

**Important Note:** Replace `filename.sh` with the actual downloaded installer filename.

## 15. Result

Burp Suite was studied and used to understand web application security testing. The practical demonstrated how to configure a browser proxy, intercept HTTP requests, inspect server responses, and explore important Burp Suite tools such as Proxy, Target, Repeater, Decoder, Comparer, Intruder, and Sequencer.

The practical helped develop an understanding of browser-server communication and the role of intercepting proxies in web application security assessment.

## 16. Conclusion

Burp Suite is an important tool used in web application security testing. It provides different features to capture, inspect, analyze, and understand HTTP and HTTPS communication between web browsers and servers.

Through this practical, the working of an intercepting proxy and the purpose of major Burp Suite components were studied. The practical also demonstrated how requests and responses can be analyzed to understand application behavior.

Burp Suite helps cybersecurity professionals identify and investigate potential web application security weaknesses. It is an essential tool for learning and performing authorized web application security assessments.

-----------------------------------------------------------------------------------------

Step-by-Step Execution

## Step 1: Update Ubuntu Packages

### Command
```bash
sudo apt update
```

### Execution
Updates the package information from Ubuntu repositories.

### Explanation
- `sudo` runs the command with administrator privileges.
- `apt` is Ubuntu's package manager.
- `update` refreshes package information.

## Step 2: Install Java

### Command
```bash
sudo apt install default-jre
```

### Execution
Installs the Java Runtime Environment if it is not already installed.

### Explanation
Burp Suite Community Edition requires Java when using its standalone JAR distribution.

## Step 3: Verify Java Installation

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

## Step 4: Download Burp Suite Community Edition

### Command
Open the official PortSwigger download page:

https://portswigger.net/burp/communitydownload

### Execution
1. Select Burp Suite Community Edition.
2. Choose the Linux installer.
3. Download the installer.
4. Save it in your Downloads directory.

### Explanation
Burp Suite Community Edition is a free web security testing tool used to inspect and analyze HTTP/HTTPS traffic.

## Step 5: Navigate to the Downloads Directory

### Command
```bash
cd ~/Downloads
```

### Execution
Moves to the Downloads directory.

### Command
```bash
ls -lh
```

### Execution
Lists downloaded files and their sizes.

### Explanation
Use this command to identify the downloaded Burp Suite installer.

## Step 6: Run the Burp Suite Installer

### Command
```bash
chmod +x ./burpsuite_community_linux_*.sh
```

### Execution
Gives the downloaded installer executable permission.

### Explanation
- `chmod` changes file permissions.
- `+x` adds executable permission.
- The wildcard `*` matches the version-specific part of the filename.

### Command
```bash
./burpsuite_community_linux_*.sh
```

### Execution
Starts the Burp Suite installation wizard.

### Instructions
1. Follow the installation wizard.
2. Accept the license agreement.
3. Choose the installation location.
4. Complete the installation.

**Note:** If the downloaded file has a different name or is a `.jar` file, use the instructions provided for that download instead.

## Step 7: Launch Burp Suite

### Execution
1. Open the Ubuntu application menu.
2. Search for **Burp Suite Community Edition**.
3. Click the application to launch it.

Alternatively, launch it from the terminal using its installed launcher if available.

### Expected Output
The Burp Suite startup window appears.

## Step 8: Configure Burp Suite

### Execution
1. Select **Temporary project**.
2. Click **Next**.
3. Select **Use Burp defaults**.
4. Click **Start Burp**.

### Explanation
A temporary project is suitable for basic practical exercises. Burp defaults provide the standard configuration.

### Expected Output
The main Burp Suite interface opens.

## Step 9: Open the Proxy Tool

### Execution
1. Select the **Proxy** tab.
2. Open **Proxy settings**.
3. Find the Proxy listeners section.
4. Check that a listener is running on `127.0.0.1:8080`.

### Explanation
Burp Proxy acts as an intermediary between the browser and a web application, allowing HTTP/HTTPS requests and responses to be inspected.

## Step 10: Configure Browser Proxy

### Execution
Configure a browser or a separate browser profile to use the following proxy:

```text
Proxy Host: 127.0.0.1
Proxy Port: 8080
```

### Explanation
This routes browser traffic through Burp Suite.

Use a separate testing browser profile to avoid interfering with normal browsing.

## Step 11: Enable Intercept

### Execution
1. Open Burp Suite.
2. Select **Proxy**.
3. Open **Intercept**.
4. Click **Intercept is off** to turn interception on.

### Explanation
When interception is enabled, Burp pauses matching requests so they can be inspected before forwarding.

## Step 12: Open a Test Website

### Test Website
```text
http://httpbin.org
```

### Execution
1. Open the configured browser.
2. Enter the test website address.
3. Observe the request in Burp Suite.

### Expected Output
Burp Proxy displays the intercepted HTTP request if the browser is configured correctly.

**Note:** Use only test services and applications you are authorized to access.

## Step 13: Inspect an HTTP Request

### Execution
When a request is intercepted, inspect the following:

- Request method
- URL
- Host header
- User-Agent header
- Accept header
- Other request headers

### Explanation
An HTTP request contains information sent by the browser to the web server.

Common request methods include:

- `GET` – retrieves information.
- `POST` – submits information.
- `PUT` – creates or replaces a resource.
- `DELETE` – requests resource deletion.

## Step 14: Forward an Intercepted Request

### Execution
1. Review the intercepted request.
2. Click **Forward**.
3. Observe the browser response.

### Explanation
The Forward option sends the intercepted request to the destination server.

To allow requests to pass without pausing, switch interception off.

## Step 15: Inspect HTTP Responses

### Execution
1. Open **Proxy → HTTP history**.
2. Select a captured request.
3. Inspect its response.

### Explanation
An HTTP response contains information returned by the server.

Important response details include:

- Status code
- Response headers
- Content type
- Response body

Common status codes:

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found / Redirect |
| 400 | Bad Request |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## Step 16: Use the Repeater Tool

### Execution
1. Open **Proxy → HTTP history**.
2. Select a captured request.
3. Right-click the request.
4. Select **Send to Repeater**.
5. Open the **Repeater** tab.
6. Click **Send**.
7. Inspect the response.

### Explanation
Repeater allows a captured request to be sent repeatedly after making controlled changes.

It is useful for understanding how a web application responds to different requests.

Only modify requests sent to an authorized test application.

## Step 17: Understand the Intruder Tool

### Execution
1. Select a captured request from HTTP history.
2. Right-click it.
3. Select **Send to Intruder**.
4. Open the **Intruder** tab.
5. Inspect the request and its available configuration.

### Explanation
Intruder automates sending requests with different payload values.

It can help authorized testers evaluate input handling and application behavior.

Use only a local lab or an application where automated testing is explicitly permitted. Do not launch an attack against a public website.

## Step 18: Review Site Map

### Execution
1. Open the **Target** tab.
2. Select **Site map**.
3. Review the hosts and application paths collected during browsing.

### Explanation
The Site map organizes the application structure and resources observed by Burp Suite.

It helps testers understand which pages and endpoints have been accessed.

## Step 19: Save Burp Suite Project

### Execution
For a temporary project, save any required observations separately before closing Burp Suite.

For a project that must be retained, create a disk-based project when starting Burp Suite, if supported by your edition.

### Explanation
Saving project data helps preserve captured traffic and testing observations for future analysis.

Avoid uploading raw project files containing cookies, authentication tokens, or private traffic to a public GitHub repository.

## Step 20: Document Practical Results

### Command
```bash
cd ~/Cybersecurity
mkdir -p Burp-Suite/Practical-06/Reports
cd Burp-Suite/Practical-06
```

### Execution
Creates the Practical-06 directory and its Reports subdirectory.

### Command
```bash
nano Burp-Suite-Execution-Report.md
```

### Execution
Opens Nano to create a report describing the practical.

### Suggested Report Content

```text
Practical 06: Burp Suite Web Security Testing

1. Burp Suite Community Edition was installed.
2. The Burp Proxy listener was configured.
3. Browser traffic was routed through Burp Suite.
4. HTTP requests and responses were inspected.
5. Requests were forwarded using Proxy.
6. Repeater was used to resend a test request.
7. Intruder and Site map features were explored.
8. Observations were documented.
```

### Save and Exit
- Press `Ctrl + O` to save.
- Press `Enter` to confirm.
- Press `Ctrl + X` to exit.

## Step 21: Verify Created Files

### Command
```bash
find . -maxdepth 2 -type f
```

### Execution
Lists the files created inside the Practical-06 folder.

### Expected Structure
```text
Practical-06/
├── Burp-Suite-Execution-Report.md
└── Reports/
```

## Conclusion

In this practical, Burp Suite Community Edition was used to understand web application traffic inspection and basic web security testing.

The practical covered installation, proxy configuration, HTTP request and response analysis, forwarding requests, Repeater, Intruder, and Site map.

Burp Suite is an important web security testing tool because it helps authorized testers understand how web applications communicate and identify potential security weaknesses.
