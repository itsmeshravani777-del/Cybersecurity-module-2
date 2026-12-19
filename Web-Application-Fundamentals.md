# MODULE 03 – WEB APPLICATION SECURITY

# DAY 01 – WEB APPLICATION FUNDAMENTALS

**Level:** Beginner to Advanced  
**Operating System:** Ubuntu Linux  
**Practical Environment:** Ubuntu Terminal, Firefox Browser, curl, Python 3  
**Domain:** Web Application Security  
**Practical Type:** Theory + Hands-on Implementation

---

# 1. INTRODUCTION TO WEB APPLICATION SECURITY

## 1.1 What is a Web Application?

A web application is a software application that runs on a web server and can be accessed by users through a web browser or another client application. Unlike traditional desktop applications, web applications generally do not require users to install the complete application on their computers.

Users interact with web applications through an internet or local network connection. The application processes user requests, communicates with servers and databases, and returns the requested information.

Web applications are widely used in different areas, including education, banking, business, healthcare, entertainment, communication, and e-commerce.

### Examples of Web Applications

1. Online Banking Applications – Used for money transfers, account management, and financial transactions.
2. E-commerce Applications – Used for online shopping, product searches, payments, and order management.
3. Social Media Applications – Used for communication, sharing content, and interacting with other users.
4. Educational Portals – Used for accessing study materials, submitting assignments, and checking academic information.
5. Email Applications – Used for sending, receiving, and managing electronic messages.
6. Cloud Applications – Used for storing, processing, and sharing information online.

### Real-World Example

Consider an online shopping application.

A user opens the website, searches for a product, adds the product to the shopping cart, and completes the purchase.

During this process:

- The browser sends requests to the web server.
- The server processes the requested operations.
- The application retrieves product information from a database.
- The payment service processes the transaction.
- The server returns the appropriate response.
- The browser displays the updated information.

This entire process involves communication between multiple application components.

## 1.2 What is Web Application Security?

Web Application Security refers to the techniques, technologies, and practices used to protect web applications from security threats, unauthorized access, data theft, and malicious activities.

Web applications may contain sensitive information such as usernames, passwords, personal details, financial records, and business information. Therefore, protecting application data and functionality is extremely important.

### Main Objectives of Web Application Security

**1. Confidentiality**

Confidentiality ensures that sensitive information is accessible only to authorized users.

Example: A student's academic records should not be accessible to other unauthorized students.

**2. Integrity**

Integrity ensures that information remains accurate and is not modified without proper authorization.

Example: An unauthorized user should not be able to modify examination marks.

**3. Availability**

Availability ensures that applications and their services remain accessible to authorized users whenever required.

Example: An online banking application should remain available to customers during normal operating conditions.

These three principles are commonly known as the CIA Triad.

## 1.3 Why is Web Application Security Important?

Web applications are continuously exposed to network-based threats and application-level attacks.

Common security problems include:

- SQL Injection
- Cross-Site Scripting (XSS)
- Broken Access Control
- Authentication Failures
- Security Misconfiguration
- Insecure Session Management
- Sensitive Information Exposure
- Server-Side Request Forgery (SSRF)

If these vulnerabilities are not properly identified and corrected, attackers may gain unauthorized access, modify application information, steal sensitive data, or disrupt services.

Web application security testing helps developers and security professionals identify weaknesses before they can be exploited.

---

# 2. UNDERSTANDING WEB APPLICATION ARCHITECTURE

## 2.1 What is Web Application Architecture?

Web application architecture describes how different components of a web application are organized and communicate with one another.

A typical web application contains the following components:

1. Client
2. Web Server
3. Application Server or Backend
4. Database
5. Network Communication Protocols

Each component performs a specific function in processing user requests.

## 2.2 Client

The client is the device or software application that sends requests to a web server.

A web browser is one of the most common examples of a client.

Examples:

- Mozilla Firefox
- Google Chrome
- Microsoft Edge
- Safari

When a user opens a website, the browser sends a request to the appropriate server to retrieve the required resources.

The client is generally responsible for:

- Displaying webpages.
- Accepting user input.
- Sending HTTP requests.
- Receiving server responses.
- Executing client-side JavaScript.
- Displaying application content.

## 2.3 Web Server

A web server is a software system that receives HTTP requests and returns HTTP responses.

It may serve static resources such as:

- HTML files
- CSS files
- JavaScript files
- Images
- Documents

It can also forward dynamic requests to backend application services.

Examples of web server software include:

- Apache HTTP Server
- Nginx
- Microsoft IIS

## 2.4 Application Server

The application server or backend processes the business logic of a web application.

For example, when a user logs into a website, the backend may:

1. Receive the submitted login information.
2. Validate the input.
3. Check the user's credentials.
4. Communicate with the database.
5. Create an authenticated session if login succeeds.
6. Return an appropriate response.

Common backend technologies include Python, Java, PHP, JavaScript with Node.js, and other server-side programming technologies.

## 2.5 Database

A database stores and manages application information.

Examples of information stored in databases include:

- User account information.
- Product details.
- Transaction records.
- Application settings.
- Student information.
- Order details.

Common database technologies include:

- MySQL
- PostgreSQL
- SQLite
- MongoDB
- Microsoft SQL Server

Databases should be protected through proper authentication, access controls, secure configuration, and safe query handling.

## 2.6 Working of Client-Server Architecture

The client-server communication process generally follows these steps:

**Step 1: User Request**

The user enters a website address into a browser.

**Step 2: DNS Resolution**

The browser or operating system resolves the domain name into an IP address using the Domain Name System (DNS).

**Step 3: Connection Establishment**

The browser establishes a network connection with the destination server.

For HTTPS, a TLS handshake is performed to establish secure communication.

**Step 4: HTTP Request**

The browser sends an HTTP request to the server.

**Step 5: Server Processing**

The web server receives the request and processes it or forwards it to the backend application.

**Step 6: Database Communication**

If necessary, the application communicates with a database to retrieve or modify information.

**Step 7: HTTP Response**

The server returns the appropriate response.

**Step 8: Browser Rendering**

The browser processes the response and displays the webpage.

### Example

When opening an online shopping website:

- The client requests product information.
- The web server receives the request.
- The backend retrieves product records.
- The database returns the requested information.
- The server sends the response.
- The browser displays the products.

### Security Importance

Every component of web application architecture can introduce security risks.

Examples:

- Client-side weaknesses may allow malicious scripts.
- Web server misconfiguration may expose sensitive files.
- Backend vulnerabilities may allow unauthorized operations.
- Database vulnerabilities may expose stored information.
- Insecure network communication may expose transmitted data.

Understanding this architecture is essential for identifying and assessing web application vulnerabilities.

---

# 3. INTRODUCTION TO HTTP PROTOCOL

## 3.1 What is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between web clients and web servers.

HTTP defines how requests and responses are structured and exchanged.

When a user opens a website, the browser uses HTTP communication to request resources such as webpages, images, scripts, and other application data.

Example:

http://example.com

In this example:

- HTTP represents the communication protocol.
- example.com represents the domain name.

HTTP is a stateless protocol. This means that each request is generally treated independently, unless the application uses additional mechanisms such as cookies, sessions, or tokens to maintain user state.

## 3.2 Characteristics of HTTP

1. Client-Server Communication: A client sends requests and a server returns responses.
2. Stateless Nature: HTTP does not automatically maintain application session state between requests.
3. Request-Response Model: Communication generally follows a request and response structure.
4. Multiple Methods: HTTP supports methods such as GET, POST, PUT, PATCH, and DELETE.
5. Resource Identification: Resources are identified using URLs.
6. Extensible Headers: Additional information can be communicated through HTTP headers.

## 3.3 Common HTTP Versions

**HTTP/1.0**

An earlier version of HTTP that generally used separate connections for individual requests.

**HTTP/1.1**

Introduced persistent connections by default and is widely supported.

**HTTP/2**

Introduced binary framing, multiplexing, and header compression to improve communication efficiency.

**HTTP/3**

Uses QUIC over UDP instead of TCP as its transport foundation.

HTTP versions differ in their transport and message handling mechanisms, but the fundamental concepts of requests, responses, methods, and status codes remain important.

## 3.4 Default HTTP Port

HTTP commonly uses TCP port 80.

A port number identifies a communication endpoint associated with a network service.

Example:

http://example.com:80

The port can be omitted when the default port is used.

---

# 4. INTRODUCTION TO HTTPS

## 4.1 What is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

It is HTTP communication protected using Transport Layer Security (TLS).

HTTPS helps protect information exchanged between a client and a server from unauthorized reading and modification while it travels across the network.

Example:

https://example.com

HTTPS is especially important when applications transmit:

- Login credentials.
- Personal information.
- Payment information.
- Authentication tokens.
- Confidential business information.

## 4.2 How HTTPS Works

HTTPS uses TLS to establish a protected communication channel.

The general process is:

1. The browser connects to the server.
2. The client and server perform a TLS handshake.
3. The server presents its digital certificate.
4. The browser validates the certificate and server identity.
5. The client and server establish shared cryptographic session keys.
6. Application data is exchanged through the protected connection.

The exact handshake details depend on the TLS version and configuration.

## 4.3 Benefits of HTTPS

**1. Confidentiality**

Encryption protects transmitted information from being easily read by unauthorized parties.

**2. Integrity**

TLS helps detect unauthorized modification of transmitted data.

**3. Authentication**

The server's certificate helps the browser verify the identity of the website.

## 4.4 Difference Between HTTP and HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Full Form | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Security | No TLS protection by itself | Uses TLS |
| Encryption | Not provided by HTTP itself | Protects communication in transit |
| Default Port | 80 | 443 |
| Certificate | Not required by HTTP | Uses TLS certificates |
| Suitable for Sensitive Data | No, without additional protection | Yes, when properly configured |

**Important Security Note:**

HTTPS does not guarantee that a website is completely secure.

A website may use HTTPS and still contain vulnerabilities such as SQL Injection, Cross-Site Scripting, Broken Access Control, and insecure authentication.

HTTPS protects communication in transit; application security requires additional controls.

---

# 5. UNDERSTANDING HTTP REQUESTS

## 5.1 What is an HTTP Request?

An HTTP request is a message sent by a client to a server to request information or perform an operation.

For example, when a user opens a webpage, the browser sends a GET request to retrieve the required resource.

An HTTP request may contain:

1. Request Line
2. Request Headers
3. Blank Line
4. Optional Request Body

## 5.2 Structure of an HTTP Request

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

### Explanation

**GET**

Specifies the HTTP method.

**/index.html**

Identifies the requested resource.

**HTTP/1.1**

Specifies the HTTP version.

**Host**

Identifies the target host.

**User-Agent**

Provides information about the client application.

**Accept**

Indicates which response content formats the client can process.

**Connection**

Provides connection-related information for HTTP/1.x communication.

## 5.3 HTTP Request Body

Some HTTP requests contain a message body.

For example, a POST request may submit form information to a server.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=student&password=example
```

This is an illustrative request structure only.

The request body contains the submitted form fields.

Sensitive credentials should never be included in real demonstration data or exposed in screenshots.

---

# 6. UNDERSTANDING HTTP RESPONSES

## 6.1 What is an HTTP Response?

An HTTP response is a message returned by a server after receiving and processing a client request.

The response informs the client whether the request was successful, redirected, rejected, or affected by a server-side problem.

## 6.2 Structure of an HTTP Response

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256
Cache-Control: no-cache

<html>
<body>
<h1>Welcome</h1>
</body>
</html>
```

### Explanation

**HTTP/1.1**

Indicates the HTTP version.

**200 OK**

Indicates that the request was successful.

**Content-Type**

Specifies the format of the response body.

**Content-Length**

Indicates the size of the response body in bytes.

**Cache-Control**

Provides caching instructions.

**Response Body**

Contains the actual information returned by the server, such as HTML content.

## 6.3 Request and Response Comparison

| HTTP Request | HTTP Response |
|---|---|
| Sent by the client | Sent by the server |
| Requests a resource or operation | Returns the processing result |
| Contains a request method | Contains a status code |
| May contain request headers | May contain response headers |
| May contain a request body | May contain a response body |

Understanding requests and responses is essential when using web security tools such as Burp Suite.

---

# 7. HTTP METHODS

## 7.1 What are HTTP Methods?

HTTP methods indicate the intended action that a client wants the server to perform on a resource.

Different methods are used for retrieving, submitting, updating, and deleting information.

## 7.2 Common HTTP Methods

### 1. GET

GET is used to retrieve information from a server.

Example:

```http
GET /products HTTP/1.1
Host: example.com
```

Purpose:

- Retrieve product information.
- Display webpages.
- Access public resources.

GET requests should not be used to perform operations that change application state.

### 2. POST

POST is used to submit information to a server for processing.

Example:

```http
POST /login HTTP/1.1
Host: example.com
Content-Type: application/json
```

Purpose:

- Submit forms.
- Create resources.
- Process application operations.

### 3. PUT

PUT is generally used to create or replace a resource at a specified target location.

Example:

```http
PUT /users/101 HTTP/1.1
```

### 4. PATCH

PATCH is used to apply partial modifications to an existing resource.

Example:

```http
PATCH /users/101 HTTP/1.1
```

### 5. DELETE

DELETE requests the removal of a specified resource.

Example:

```http
DELETE /users/101 HTTP/1.1
```

### 6. HEAD

HEAD works similarly to GET, but the server returns response headers without the response body.

It is useful for checking resource metadata.

### 7. OPTIONS

OPTIONS is used to identify communication options supported by a server or resource.

It may be used to discover supported methods and is also relevant to CORS preflight requests.

## 7.3 HTTP Method Security

Incorrectly configured HTTP methods may expose sensitive functionality.

For example:

- An unauthorized user may access administrative operations.
- A server may allow methods that should be restricted.
- An application may fail to verify user permissions for update or delete operations.

Security testing should verify that every method is appropriately restricted and authorized.

---

# 8. HTTP STATUS CODES

## 8.1 What are HTTP Status Codes?

HTTP status codes are three-digit numbers returned by a server to indicate the result of an HTTP request.

They are divided into five major categories.

### 1xx – Informational Responses

Indicate that the request has been received and processing is continuing.

Examples:

- 100 – Continue
- 101 – Switching Protocols

### 2xx – Successful Responses

Indicate that the request was successfully received and processed.

Examples:

- 200 – OK
- 201 – Created
- 202 – Accepted
- 204 – No Content

### 3xx – Redirection Responses

Indicate that additional action is required to complete the request.

Examples:

- 301 – Moved Permanently
- 302 – Found
- 304 – Not Modified
- 307 – Temporary Redirect
- 308 – Permanent Redirect

### 4xx – Client Error Responses

Indicate that the request contains an error or cannot be fulfilled.

Examples:

- 400 – Bad Request
- 401 – Unauthorized
- 403 – Forbidden
- 404 – Not Found
- 405 – Method Not Allowed
- 408 – Request Timeout
- 429 – Too Many Requests

### 5xx – Server Error Responses

Indicate that the server failed to fulfill a valid request.

Examples:

- 500 – Internal Server Error
- 501 – Not Implemented
- 502 – Bad Gateway
- 503 – Service Unavailable
- 504 – Gateway Timeout

## 8.2 Difference Between 401 and 403

**401 Unauthorized**

The request lacks valid authentication credentials or requires authentication.

**403 Forbidden**

The server understands the request but refuses to authorize access.

Example:

A user who has not logged in may receive a 401 response.

An authenticated student attempting to access a restricted administrator function may receive a 403 response.

The actual response depends on application implementation.

---

# 9. HTTP HEADERS

## 9.1 What are HTTP Headers?

HTTP headers are key-value pairs included in HTTP requests and responses.

They provide additional information about the communication process, including content type, authentication information, caching instructions, and security policies.

## 9.2 Important Request Headers

**Host**

Identifies the target host in HTTP/1.1 requests.

**User-Agent**

Provides information about the client application.

**Accept**

Indicates the response formats accepted by the client.

**Authorization**

Carries authentication credentials or tokens according to the authentication scheme.

**Cookie**

Sends cookies previously stored for the website.

**Content-Type**

Specifies the format of the request body.

**Referer**

May indicate the page from which the current request originated.

## 9.3 Important Response Headers

**Content-Type**

Identifies the response body format.

**Set-Cookie**

Instructs the browser to store a cookie.

**Cache-Control**

Defines caching behavior.

**Server**

May identify the server software.

**Location**

Specifies a redirection destination or another resource location.

**Strict-Transport-Security**

Instructs browsers to access the website using HTTPS for the specified period.

**Content-Security-Policy**

Defines rules for permitted content sources and helps reduce certain content-injection risks.

**X-Content-Type-Options**

Helps prevent browsers from interpreting content as a different MIME type than declared.

**Referrer-Policy**

Controls how much referrer information is included in outgoing requests.

## 9.4 Importance of Security Headers

Security headers provide additional browser-enforced protection.

For example, Content-Security-Policy can restrict the sources from which scripts and other resources may load.

Strict-Transport-Security helps enforce HTTPS after a browser has received and accepted the policy over a secure connection.

However, security headers are not a replacement for secure application development and proper server-side validation.

---

# 10. COOKIES AND SESSION MANAGEMENT

## 10.1 What are Cookies?

Cookies are small pieces of information stored by a web browser for a particular website.

They allow web applications to maintain information across multiple HTTP requests.

Since HTTP is stateless, cookies help applications maintain continuity between requests.

### Common Uses of Cookies

1. Maintaining login sessions.
2. Remembering user preferences.
3. Storing shopping cart identifiers.
4. Supporting website personalization.
5. Managing application state.

## 10.2 How Cookies Work

The general cookie process is:

1. A browser sends a request to a website.
2. The server generates a cookie.
3. The server includes a Set-Cookie header in the response.
4. The browser stores the cookie according to its attributes.
5. The browser sends the applicable cookie in later requests.
6. The server uses the cookie information to process the request.

Example:

```http
Set-Cookie: sessionid=example123; HttpOnly; Secure; SameSite=Lax
```

This is an illustrative example, not a real authentication token.

## 10.3 Important Cookie Attributes

**HttpOnly**

Prevents JavaScript running in the browser from accessing the cookie through ordinary script APIs.

It helps reduce cookie theft through certain XSS scenarios.

**Secure**

Restricts cookie transmission to secure HTTPS connections.

**SameSite**

Controls whether a cookie is sent with cross-site requests.

Common values:

- Strict
- Lax
- None

The None value requires Secure in modern browsers.

**Expires**

Defines an expiration date for a persistent cookie.

**Max-Age**

Specifies the cookie lifetime in seconds.

**Domain**

Defines which domain can receive the cookie.

**Path**

Restricts the URL paths for which the cookie is applicable.

## 10.4 What is a Session?

A session is a mechanism used by an application to maintain information about a user's interaction with the system.

For example, after a successful login, a server may create a session and associate it with a unique session identifier.

The browser stores the identifier, often in a cookie, and sends it with subsequent requests.

The server uses the identifier to retrieve the associated session information.

## 10.5 Cookie vs Session

| Cookies | Sessions |
|---|---|
| Stored in the browser | Commonly maintained on the server |
| Can contain preferences or identifiers | Maintain application session state |
| Have attributes such as Secure and HttpOnly | Have server-side expiration and lifecycle controls |
| Can be persistent | Often expire after inactivity or a defined lifetime |

A session identifier is not necessarily the complete session information. It generally acts as a reference to server-side session data.

## 10.6 Session Security Risks

**Session Hijacking**

An attacker obtains or misuses a valid session identifier to impersonate a user.

**Session Fixation**

An attacker attempts to make a victim use a session identifier known to the attacker.

**Cookie Theft**

An attacker obtains sensitive cookie information through an insecure environment or vulnerability.

**Insecure Session Management**

Poor session expiration, weak identifiers, missing cookie protections, or improper session invalidation may expose user accounts.

## 10.7 Session Security Best Practices

- Generate unpredictable session identifiers.
- Regenerate session identifiers after authentication and privilege changes.
- Use HTTPS.
- Set Secure and HttpOnly attributes where appropriate.
- Configure an appropriate SameSite policy.
- Implement idle and absolute session timeouts.
- Invalidate sessions after logout.
- Avoid storing passwords or sensitive authentication data in ordinary cookies.

---

# 11. AUTHENTICATION AND AUTHORIZATION

## 11.1 What is Authentication?

Authentication is the process of verifying the identity of a user or system.

It determines whether the person attempting to access an application is actually who they claim to be.

Common authentication methods include:

- Username and password.
- Multi-Factor Authentication (MFA).
- One-Time Passwords (OTP).
- Security keys.
- Digital certificates.
- Token-based authentication.

Example:

A student enters a username and password to log into a college portal.

The application verifies the credentials before establishing an authenticated session.

## 11.2 What is Authorization?

Authorization determines which resources and operations an authenticated user is allowed to access.

Example:

In a college management system:

- Students can view their marks.
- Teachers can update student marks.
- Administrators can manage user accounts.

Authorization should be checked by the server for every protected operation.

## 11.3 Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Determines permissions |
| Answers: Who are you? | Answers: What can you access? |
| Usually happens before protected access | Happens when access is requested |
| Example: Login verification | Example: Role-based access control |

## 11.4 Common Authentication Security Issues

- Weak passwords.
- Password reuse.
- Missing multi-factor authentication.
- Improper password reset mechanisms.
- Brute-force exposure.
- Insecure credential storage.
- Weak session management.

## 11.5 Authentication Security Best Practices

1. Enforce suitable password policies.
2. Store passwords using secure password hashing algorithms such as Argon2id, bcrypt, or scrypt.
3. Implement multi-factor authentication where appropriate.
4. Use rate limiting and monitoring for login attempts.
5. Protect password reset functionality.
6. Avoid revealing whether a particular username exists.
7. Use secure session management.
8. Protect credentials through HTTPS.

---

# 12. INTRODUCTION TO URL STRUCTURE

## 12.1 What is a URL?

URL stands for Uniform Resource Locator.

A URL identifies the location of a resource on the internet or another network.

Example:

```text
https://example.com:443/products?id=101#details
```

### URL Components

**Scheme:** https

Identifies the protocol.

**Domain:** example.com

Identifies the host.

**Port:** 443

Identifies the communication port.

**Path:** /products

Identifies the requested resource path.

**Query String:** ?id=101

Contains additional parameters.

**Fragment:** #details

Identifies a section within the resource.

## 12.2 Why URL Analysis is Important

URLs can reveal useful information during web application security testing.

Security professionals examine:

- Application endpoints.
- Query parameters.
- Resource paths.
- Administrative routes.
- Redirect destinations.
- Exposed information in URLs.

Sensitive information such as passwords, access tokens, and private data should not be placed in URLs because URLs may appear in browser history, server logs, and referrer information.

---

# 13. DNS AND BASIC NETWORK COMMUNICATION

## 13.1 What is DNS?

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses that computers use to communicate across networks.

For example:

A user enters:

```text
example.com
```

DNS resolution helps the system discover the IP address associated with that domain.

## 13.2 Basic DNS Resolution Process

1. The user enters a domain name.
2. The operating system or browser checks available caches.
3. If necessary, a DNS resolver is contacted.
4. The resolver obtains the appropriate DNS record.
5. The IP address is returned.
6. The browser can use the IP address to connect to the server.

## 13.3 Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Defines an alias for another domain |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text-based DNS information |

DNS understanding is important during web application reconnaissance and network analysis.

---

# 14. INTRODUCTION TO WEB APPLICATION SECURITY TOOLS

Several tools help security professionals inspect, analyze, and test web applications.

## 14.1 curl

curl is a command-line tool used to transfer data and communicate with servers using different network protocols.

It is useful for:

- Sending HTTP requests.
- Inspecting response headers.
- Checking HTTP status codes.
- Examining redirects.
- Testing server connectivity.
- Understanding HTTP communication.

## 14.2 Firefox Developer Tools

Firefox Developer Tools provide built-in browser tools for examining webpages and network activity.

Important sections include:

**Inspector:** Examines HTML elements and CSS.

**Console:** Displays JavaScript messages and errors.

**Network:** Displays HTTP requests and responses.

**Storage:** Allows inspection of cookies, local storage, and session storage.

**Debugger:** Helps inspect JavaScript execution.

## 14.3 Burp Suite

Burp Suite is a web application security testing platform.

It is commonly used by penetration testers and security professionals.

Important features include:

- Proxy
- HTTP history
- Repeater
- Intruder
- Decoder
- Comparer

Burp Suite will be studied in a later practical using an authorized lab environment.

## 14.4 OWASP

OWASP stands for Open Worldwide Application Security Project.

It is a nonprofit organization that provides resources, tools, documentation, and guidance for improving software and web application security.

The OWASP Top 10 is a widely recognized awareness document describing important web application security risk categories.

It will be covered in detail in Day 2.

---

# 15. PRACTICAL IMPLEMENTATION – UBUNTU ENVIRONMENT SETUP

This section contains the actual practical exercises performed using Ubuntu.

All commands should be executed in the Ubuntu terminal unless otherwise mentioned.

## PRACTICAL 01: CHECKING THE SYSTEM ENVIRONMENT

### Objective

To verify the Ubuntu environment and check whether the required tools are installed.

### Step 1: Open Ubuntu Terminal

Open the Ubuntu terminal using the application menu or the keyboard shortcut:

```text
CTRL + ALT + T
```

### Step 2: Check the current username

Execute:

```bash
whoami
```

**Explanation:**

The whoami command displays the username of the currently logged-in user.

**Expected Output:**

```text
your-username
```

The actual output depends on the system.

### Step 3: Check the current directory

Execute:

```bash
pwd
```

**Explanation:**

The pwd command stands for Print Working Directory.

It displays the complete path of the current directory.

### Step 4: Check Python installation

Execute:

```bash
python3 --version
```

**Explanation:**

This command displays the installed Python 3 version.

Python will be used to create a local HTTP server.

**Expected Output:**

```text
Python 3.x.x
```

The exact version may differ.

### Step 5: Check curl installation

Execute:

```bash
curl --version
```

**Explanation:**

This command displays curl version and supported features.

curl will be used to send HTTP requests and inspect server responses.

### Step 6: Check Git installation

Execute:

```bash
git --version
```

**Explanation:**

This command verifies that Git is installed.

Git is used for version control and uploading practical documentation to GitHub.

### Step 7: Check Firefox

Open Firefox from the Ubuntu application menu.

Verify that the browser opens successfully.

### Result

The system environment was checked, and the required tools were verified for web application security practicals.

---

# 16. PRACTICAL 02 – ANALYZING HTTP RESPONSE HEADERS USING CURL

## Objective

To send an HTTP request to a publicly accessible example website and inspect the response headers returned by the server.

## Requirements

- Ubuntu Linux
- Internet connection
- curl utility
- Terminal

## Step 1: Open Terminal

Press:

```text
CTRL + ALT + T
```

## Step 2: Verify curl

Execute:

```bash
curl --version
```

If curl is not installed, install it using:

```bash
sudo apt update
sudo apt install curl -y
```

**Explanation:**

- sudo: Executes the command with administrative privileges.
- apt update: Refreshes package information.
- apt install: Installs the requested package.
- curl: The package being installed.
- -y: Automatically confirms the installation prompt.

## Step 3: Send an HTTP HEAD request

Execute:

```bash
curl -I https://example.com
```

**Explanation:**

- curl: Starts the curl utility.
- -I: Requests response headers without the response body.
- https://example.com: Specifies the destination website.

## Step 4: Analyze the output

The output may look similar to:

```http
HTTP/2 200
content-type: text/html
content-length: 513
```

The actual headers and status may change.

Observe:

1. HTTP status code.
2. Content type.
3. Content length, if provided.
4. Cache-related headers.
5. Other server response information.

## Step 5: Display detailed communication information

Execute:

```bash
curl -v https://example.com
```

**Explanation:**

The -v option enables verbose output.

It displays additional information about the connection, TLS negotiation, request headers, and response headers.

This is useful for understanding how the client communicates with a server.

**Security Note:**

Do not share verbose output from authenticated requests because it may expose cookies, tokens, or other sensitive information.

## Step 6: Display only the HTTP response status

Execute:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

**Explanation:**

- -s: Enables silent mode.
- -o /dev/null: Discards the response body.
- -w: Specifies the information to display after the request.
- %{http_code}: Displays the HTTP response status code.
- \n: Adds a new line.

**Expected Output:**

```text
200
```

The actual status depends on the website response.

## Step 7: Analyze HTTP to HTTPS redirection

Execute:

```bash
curl -I http://example.com
```

Observe whether the website redirects the HTTP request to HTTPS.

Look for status codes such as 301, 302, 307, or 308 and a Location header.

Not every website necessarily uses the same redirect behavior.

## Step 8: Follow redirects

Execute:

```bash
curl -IL http://example.com
```

**Explanation:**

- -I: Requests response headers.
- -L: Follows HTTP redirects.

This helps identify the sequence of responses during redirection.

### Observation Table

| Experiment | Command | Observation |
|---|---|---|
| Response headers | curl -I https://example.com | Displays response headers |
| Verbose communication | curl -v https://example.com | Displays connection and HTTP details |
| Status code | curl -s -o /dev/null -w "%{http_code}\n" https://example.com | Displays status |
| HTTP request | curl -I http://example.com | Checks HTTP behavior |
| Redirect analysis | curl -IL http://example.com | Follows redirects |

### Result

HTTP and HTTPS response headers were analyzed using curl. The practical demonstrated how to inspect response codes, connection information, and redirection behavior from the Ubuntu terminal.

---

# 17. PRACTICAL 03 – CREATING A LOCAL WEB SERVER USING PYTHON

## Objective

To create a simple local web server using Python and understand how clients communicate with a server through HTTP.

## Requirements

- Ubuntu Linux
- Python 3
- Terminal
- Web browser

## Step 1: Open Terminal

Press:

```text
CTRL + ALT + T
```

## Step 2: Navigate to the practical directory

Execute:

```bash
cd ~/Cybersecurity/"Module 03 - Web Application Security"/Day-01
```

**Explanation:**

- cd: Changes the current directory.
- ~: Represents the home directory.
- The remaining path identifies the Day-01 practical folder.

If your repository is stored in a different location, use its actual path.

## Step 3: Verify Python

Execute:

```bash
python3 --version
```

If Python 3 is available, continue.

## Step 4: Start the local HTTP server

Execute:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

**Explanation:**

- python3: Executes Python 3.
- -m: Runs a Python module.
- http.server: Starts Python's built-in HTTP server.
- 8000: Specifies the server port.
- --bind 127.0.0.1: Restricts listening to the local machine.

**Expected Output:**

```text
Serving HTTP on 127.0.0.1 port 8000
```

Keep this terminal window open.

The server is now running locally.

## Step 5: Open a second terminal

Open another terminal window using:

```text
CTRL + ALT + T
```

The first terminal continues running the server.

The second terminal will act as the client.

## Step 6: Send a request using curl

Execute:

```bash
curl -I http://127.0.0.1:8000/
```

**Explanation:**

- curl: Sends the request.
- -I: Requests response headers.
- 127.0.0.1: Refers to the local computer.
- 8000: Identifies the local server port.
- /: Requests the root directory.

**Expected Output:**

```http
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.x
Content-type: text/html; charset=utf-8
```

The exact output may vary depending on the Python version.

## Step 7: Open the local website in Firefox

Open Firefox and enter:

```text
http://127.0.0.1:8000/
```

The browser displays a directory listing of the current practical folder.

## Step 8: Observe the server terminal

Return to the first terminal window.

You should see a log entry showing the request received by the Python server.

For example:

```text
127.0.0.1 - - "HEAD / HTTP/1.1" 200 -
```

The exact request may differ depending on the client.

This confirms that the server received and processed the client's request.

## Step 9: Stop the server

Return to the first terminal and press:

```text
CTRL + C
```

The local server will stop.

### Understanding the Experiment

| Component | Used In Practical |
|---|---|
| Client | Firefox or curl |
| Server | Python HTTP server |
| IP Address | 127.0.0.1 |
| Port | 8000 |
| Protocol | HTTP |
| Request | GET or HEAD |
| Response | HTTP status and content |

### Security Importance

The practical demonstrates client-server communication in a controlled local environment.

The Python HTTP server is intended for basic testing and should not be treated as a production-ready web server.

The directory listing may expose files in the served directory. Therefore, only use a dedicated folder containing non-sensitive test files.

### Result

A local HTTP server was successfully created using Python. Communication between the browser or curl client and the local server was tested, demonstrating the HTTP request-response process.

---

# 18. PRACTICAL 04 – ANALYZING HTTP REQUESTS USING FIREFOX DEVELOPER TOOLS

## Objective

To inspect HTTP requests and responses using the built-in Network Monitor in Mozilla Firefox.

## Requirements

- Ubuntu Linux
- Mozilla Firefox
- Internet connection

## Step 1: Open Firefox

Launch Mozilla Firefox.

## Step 2: Open a website

Enter:

```text
https://example.com
```

Wait for the webpage to load.

## Step 3: Open Developer Tools

Press:

```text
F12
```

Alternatively:

Right-click the webpage and select Inspect.

## Step 4: Open the Network tab

Select the Network tab in Developer Tools.

The Network Monitor displays requests made by the webpage.

## Step 5: Reload the webpage

Press:

```text
CTRL + R
```

The browser sends requests to retrieve webpage resources.

Observe the requests appearing in the Network Monitor.

## Step 6: Select a request

Click the main document request.

Examine the Headers section.

Observe:

- Request URL
- Request Method
- Status Code
- Remote Address
- Request Headers
- Response Headers

## Step 7: Examine the response

Open the Response section if available.

It displays the content returned by the server.

For a webpage, this may include HTML content.

## Step 8: Inspect cookies

If the selected request uses cookies, examine the Cookies section.

Observe cookie names and attributes without copying or sharing actual authentication values.

## Step 9: Inspect timing information

Open the Timing section.

It provides information about different stages of the network request.

Examples include:

- DNS lookup
- Connection establishment
- TLS negotiation
- Waiting for response
- Content download

The exact fields depend on the protocol and browser.

### Observation Table

| Parameter | Observation |
|---|---|
| Request URL | Record the requested webpage URL |
| Method | Identify GET, POST, or another method |
| Status Code | Record the response code |
| Protocol | Identify HTTP version if shown |
| Content Type | Identify response format |
| Response Headers | Record relevant headers |
| Timing | Observe request timing |

### Result

HTTP requests and responses were inspected using Firefox Developer Tools. The practical provided an understanding of browser-server communication and network request analysis.

---

# 19. PRACTICAL 05 – UNDERSTANDING HTTP REQUEST METHODS

## Objective

To understand how different HTTP methods are used when communicating with a web server.

For this practical, the local Python HTTP server will be used.

## Step 1: Start the local server

Execute:

```bash
cd ~/Cybersecurity/"Module 03 - Web Application Security"/Day-01
```

Then execute:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Keep the server running.

## Step 2: Open another terminal

Open a second terminal window.

## Step 3: Send a GET request

Execute:

```bash
curl -i http://127.0.0.1:8000/
```

**Explanation:**

The GET request retrieves the directory listing or requested resource.

The -i option displays response headers along with the response body.

## Step 4: Send a HEAD request

Execute:

```bash
curl -I http://127.0.0.1:8000/
```

This retrieves response headers without displaying the response body.

## Step 5: Send an OPTIONS request

Execute:

```bash
curl -i -X OPTIONS http://127.0.0.1:8000/
```

**Explanation:**

- -X: Specifies the HTTP method.
- OPTIONS: Requests information about supported communication options.

The response depends on the server implementation.

## Step 6: Understand POST, PUT, PATCH, and DELETE

These methods are important in web applications, but the Python SimpleHTTPServer is not a complete REST API.

To understand their actual behavior, study the following examples:

```http
POST /users
PUT /users/101
PATCH /users/101
DELETE /users/101
```

These examples represent common API operations. They are not commands to execute against an arbitrary website.

A server must implement these operations and enforce appropriate authentication and authorization.

## Result

Different HTTP methods were studied, and GET, HEAD, and OPTIONS requests were tested against a local HTTP server.

---

# 20. PRACTICAL 06 – UNDERSTANDING COOKIES AND SESSION INFORMATION

## Objective

To understand how browsers store cookies and how cookies are used in session management.

## Step 1: Open Firefox

Launch Firefox and visit:

```text
https://example.com
```

## Step 2: Open Developer Tools

Press:

```text
F12
```

## Step 3: Open the Storage Inspector

Select the Storage tab.

If it is not visible, open the Developer Tools settings or additional tools menu.

## Step 4: Select Cookies

Expand the Cookies section and select the website's domain if cookie information is available.

## Step 5: Examine cookie attributes

Observe fields such as:

- Name
- Domain
- Path
- Expires
- Secure
- HttpOnly
- SameSite

Not every website uses cookies, so the presence and number of entries may vary.

## Step 6: Understand session identifiers

A website may store a session identifier in a cookie.

The browser sends the applicable cookie with subsequent requests.

The server uses the identifier to associate requests with a session.

Do not copy, publish, or share real session identifiers.

### Result

Browser cookie storage and cookie security attributes were examined using Firefox Developer Tools.

---

# 21. WEB APPLICATION SECURITY RISKS

Understanding web application fundamentals helps identify common security risks.

## 21.1 SQL Injection

SQL Injection occurs when an application handles untrusted input in an unsafe way, allowing input to alter the intended structure of a database query.

Potential impact:

- Unauthorized database access.
- Data exposure.
- Data modification.
- Authentication bypass in vulnerable applications.

Prevention:

- Use parameterized queries.
- Validate input appropriately.
- Apply least-privilege database permissions.
- Avoid constructing SQL queries through unsafe string concatenation.

## 21.2 Cross-Site Scripting (XSS)

Cross-Site Scripting occurs when an application includes untrusted content in a webpage in a way that allows unintended script execution in a user's browser.

Types include:

- Reflected XSS.
- Stored XSS.
- DOM-based XSS.

Potential impact:

- Unauthorized actions through a victim's browser.
- Exposure of accessible browser information.
- Manipulation of webpage content.

Prevention:

- Context-aware output encoding.
- Safe HTML sanitization where necessary.
- Content Security Policy.
- Secure JavaScript and DOM handling.

## 21.3 Broken Access Control

Broken Access Control occurs when an application does not correctly enforce restrictions on what authenticated users are allowed to access.

Example:

A student modifies a resource identifier and gains access to another student's records.

Prevention:

- Enforce server-side authorization.
- Check permissions for every protected resource.
- Apply least privilege.
- Test horizontal and vertical access restrictions.

## 21.4 Authentication Failures

Authentication-related weaknesses can allow unauthorized users to access accounts.

Examples:

- Weak password policies.
- Insecure password recovery.
- Missing multi-factor authentication.
- Improper session handling.

Prevention:

- Secure password hashing.
- MFA.
- Rate limiting.
- Secure session management.
- Monitoring suspicious login activity.

## 21.5 Security Misconfiguration

Security misconfiguration occurs when application components are not securely configured.

Examples:

- Default credentials.
- Unnecessary services.
- Exposed debugging information.
- Unprotected administrative interfaces.
- Missing security headers.

Prevention:

- Secure configuration baselines.
- Disable unnecessary services.
- Remove default accounts and credentials.
- Apply security updates.
- Review server and application configurations.

---

# 22. BEST PRACTICES FOR WEB APPLICATION SECURITY

1. Always use HTTPS for sensitive application communication.
2. Validate untrusted input on the server.
3. Use parameterized database queries.
4. Implement secure authentication.
5. Enforce authorization checks for every protected operation.
6. Use secure cookie attributes.
7. Apply suitable session expiration policies.
8. Configure appropriate security headers.
9. Avoid exposing sensitive information in error messages.
10. Keep application frameworks and dependencies updated.
11. Disable unnecessary services and features.
12. Maintain application logs and monitor suspicious activity.
13. Apply least-privilege access controls.
14. Perform regular security testing.
15. Maintain secure backups and recovery procedures.

---

# 23. TROUBLESHOOTING COMMON PROBLEMS

## Problem 1: curl command not found

**Cause:** curl may not be installed.

**Solution:**

```bash
sudo apt update
sudo apt install curl -y
```

## Problem 2: Python command not found

**Cause:** Python 3 may not be installed or configured.

**Solution:**

```bash
python3 --version
```

If unavailable:

```bash
sudo apt update
sudo apt install python3 -y
```

## Problem 3: Address already in use

**Cause:** Another service may already be using port 8000.

**Solution:**

Use another port:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8080/
```

## Problem 4: Connection refused

**Possible causes:**

- The local server is not running.
- The wrong port was used.
- The server has already stopped.

**Solution:**

Start the Python server again and verify the correct port.

## Problem 5: Website cannot be reached

**Possible causes:**

- Internet connection problems.
- DNS resolution failure.
- Server unavailable.
- Network restrictions.

**Solution:**

Check the network connection and retry.

---

# 24. PRACTICAL OBSERVATIONS AND LEARNING OUTCOMES

## Observations

During the practical exercises, the following concepts were demonstrated:

1. A web application follows a client-server communication model.
2. HTTP is used to exchange requests and responses.
3. HTTPS uses TLS to protect communication.
4. HTTP methods define the intended operation.
5. HTTP status codes indicate request results.
6. Headers provide additional communication information.
7. Cookies help maintain information across requests.
8. Sessions help applications maintain user state.
9. curl can be used to analyze HTTP responses.
10. Python can create a simple local HTTP server.
11. Firefox Developer Tools can inspect browser network activity.
12. Authentication and authorization perform different security functions.

## Learning Outcomes

After completing Day 01, the following skills and concepts were understood:

- Fundamentals of web applications.
- Client-server architecture.
- Web server and database communication.
- HTTP and HTTPS protocols.
- HTTP request and response structures.
- Common HTTP methods.
- HTTP status codes.
- Request and response headers.
- URL structure and DNS.
- Cookies and session management.
- Authentication and authorization.
- Basic HTTP analysis using curl.
- Local server creation using Python.
- Network inspection using Firefox Developer Tools.
- Basic web application security risks.

---

# 25. CONCLUSION

Day 01 focused on understanding the fundamental concepts of web applications and their communication mechanisms.

The practical covered client-server architecture, web servers, application servers, databases, HTTP and HTTPS protocols, request and response structures, HTTP methods, status codes, headers, cookies, sessions, authentication, and authorization.

Hands-on exercises were performed using Ubuntu Terminal, curl, Python's built-in HTTP server, and Firefox Developer Tools.

These exercises demonstrated how a browser communicates with a server, how HTTP responses can be analyzed, and how different application components interact.

The knowledge gained in this practical provides a foundation for understanding web application vulnerabilities and conducting security assessments.

The concepts covered in Day 01 will be applied in upcoming practicals involving OWASP vulnerabilities, Burp Suite, web application testing, and vulnerability assessment.

