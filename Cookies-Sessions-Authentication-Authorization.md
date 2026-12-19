# MODULE 03 – WEB APPLICATION SECURITY

# DAY 01 – PRACTICAL 03: COOKIES, SESSIONS, AUTHENTICATION AND AUTHORIZATION ANALYSIS

**Level:** Beginner to Advanced  
**Operating System:** Ubuntu Linux  
**Tools Used:** Firefox, curl, Python, Terminal  
**Practical Type:** Theory + Hands-on Implementation

---

# 1. INTRODUCTION

Cookies, sessions, authentication, and authorization are important components of modern web application security.

Web applications use these mechanisms to identify users, maintain login states, manage access permissions, and protect sensitive resources.

When a user logs into a website, the application needs a way to recognize that user during subsequent requests. HTTP is a stateless protocol, so it does not automatically remember previous interactions.

Cookies and sessions help applications maintain user state across multiple HTTP requests.

Authentication verifies the identity of a user, whereas authorization determines what an authenticated user is permitted to access.

Understanding these concepts is essential for identifying common web application security vulnerabilities.

## 1.1 Objectives

The main objectives of this practical are:

1. Understand the concept of HTTP cookies.
2. Learn how web applications maintain user sessions.
3. Understand authentication and authorization.
4. Identify different types of cookies.
5. Inspect cookies using Firefox Developer Tools.
6. Analyze cookie attributes using curl.
7. Understand session identifiers.
8. Learn the importance of secure session management.
9. Understand common authentication vulnerabilities.
10. Identify authorization weaknesses.
11. Perform basic cookie and session analysis using a local test application.

## 1.2 Requirements

- Ubuntu Linux operating system.
- Internet connection.
- Mozilla Firefox browser.
- curl utility.
- Python 3.
- Terminal access.
- Basic understanding of HTTP and HTTPS.

---

# 2. UNDERSTANDING COOKIES

## 2.1 What is a Cookie?

A cookie is a small piece of information stored by a web browser on behalf of a website.

Cookies allow web applications to remember certain information between requests.

They are commonly used for:

- Maintaining login sessions.
- Remembering user preferences.
- Storing language settings.
- Managing shopping carts.
- Tracking user interactions.
- Supporting authentication workflows.

Example:

When a user logs into a website, the server may generate a session identifier and send it to the browser through a Set-Cookie response header.

The browser stores the cookie and sends it back in subsequent requests when its scope and attributes permit.

## 2.2 How Cookies Work

The cookie communication process generally follows these steps:

**Step 1: User Visits a Website**

The browser sends an HTTP request to the web server.

**Step 2: Server Generates a Cookie**

The server may create a cookie containing a session identifier or another value.

**Step 3: Server Sends Set-Cookie Header**

The server sends a response containing a Set-Cookie header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

**Step 4: Browser Stores the Cookie**

The browser stores the cookie according to its attributes and policies.

**Step 5: Browser Sends Cookie**

During eligible subsequent requests, the browser sends the cookie using the Cookie request header.

Example:

```http
Cookie: session_id=abc123
```

**Step 6: Server Identifies the Session**

The server reads the session identifier and retrieves the associated session information.

This allows the application to maintain continuity between requests.

## 2.3 Types of Cookies

### 1. Session Cookies

Session cookies are generally temporary cookies that expire when the browser session ends, depending on browser behavior and configuration.

They are commonly used for temporary authentication sessions.

### 2. Persistent Cookies

Persistent cookies contain an expiration date or maximum age.

They can remain stored in the browser until their expiration or deletion.

They are commonly used for remembering preferences.

### 3. First-Party Cookies

These cookies are associated with the website the user is directly visiting.

### 4. Third-Party Cookies

These cookies are associated with a different site or domain from the one the user is visiting.

Their availability is increasingly restricted by modern browser privacy controls.

### 5. Authentication Cookies

These cookies may contain session identifiers or authentication-related information used to maintain a user's login state.

Sensitive authentication cookies must be properly protected.

---

# 3. COOKIE SECURITY ATTRIBUTES

Cookie attributes help control how browsers store and transmit cookies.

## 3.1 Secure Attribute

The Secure attribute instructs the browser to send the cookie only over secure HTTPS connections, subject to browser rules.

Example:

```http
Set-Cookie: session_id=abc123; Secure
```

Security benefit:

It helps prevent the cookie from being transmitted over an unencrypted HTTP connection.

## 3.2 HttpOnly Attribute

The HttpOnly attribute prevents ordinary JavaScript access to the cookie through browser APIs such as document.cookie.

Example:

```http
Set-Cookie: session_id=abc123; HttpOnly
```

Security benefit:

It helps reduce the risk of session cookie theft through certain cross-site scripting attacks.

It does not prevent all consequences of XSS.

## 3.3 SameSite Attribute

SameSite controls when browsers send cookies with cross-site requests.

Common values include:

**Strict**

Restricts cookie transmission in cross-site contexts.

**Lax**

Allows cookies in certain cross-site navigation situations while restricting many cross-site subrequests.

**None**

Allows cross-site cookie use, generally requiring the Secure attribute.

Example:

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly; SameSite=Lax
```

Security benefit:

SameSite can help reduce Cross-Site Request Forgery (CSRF) risks.

It should be combined with appropriate CSRF protections.

## 3.4 Expires Attribute

The Expires attribute specifies an absolute expiration date for a cookie.

Example:

```http
Set-Cookie: preference=dark; Expires=Wed, 31 Dec 2030 23:59:59 GMT
```

## 3.5 Max-Age Attribute

Max-Age specifies how long a cookie should remain valid in seconds.

Example:

```http
Set-Cookie: preference=dark; Max-Age=3600
```

This example sets a maximum age of one hour.

## 3.6 Domain Attribute

The Domain attribute determines which domains may receive a cookie.

Example:

```http
Set-Cookie: preference=dark; Domain=example.com
```

## 3.7 Path Attribute

The Path attribute controls which URL paths are eligible to receive a cookie.

Example:

```http
Set-Cookie: preference=dark; Path=/
```

## 3.8 Importance of Cookie Attributes

| Attribute | Main Purpose |
|---|---|
| Secure | Restricts transmission to secure connections |
| HttpOnly | Prevents ordinary JavaScript access |
| SameSite | Controls cross-site cookie transmission |
| Expires | Sets an expiration date |
| Max-Age | Sets cookie lifetime in seconds |
| Domain | Controls domain scope |
| Path | Controls URL path scope |

---

# 4. UNDERSTANDING WEB SESSIONS

## 4.1 What is a Session?

A session is a mechanism used by a web application to maintain information about a user's interaction across multiple requests.

Since HTTP is stateless, applications use sessions to recognize users and maintain login states.

A session may store information such as:

- User identity.
- Login status.
- User preferences.
- Shopping cart information.
- Temporary application data.
- Access-related information.

Session information is commonly stored on the server, while the browser holds a session identifier.

## 4.2 How Sessions Work

**Step 1: User Logs In**

The user submits valid login credentials.

**Step 2: Server Verifies Credentials**

The server checks the submitted credentials against its authentication records.

**Step 3: Server Creates a Session**

After successful authentication, the application creates a new session.

**Step 4: Server Generates a Session Identifier**

The server generates a random, unpredictable identifier.

**Step 5: Browser Receives the Session Cookie**

The server sends the session identifier through a Set-Cookie response header.

**Step 6: Browser Sends Session Identifier**

The browser includes the cookie in eligible subsequent requests.

**Step 7: Server Retrieves Session Information**

The server uses the identifier to locate the corresponding session.

**Step 8: User Logs Out**

The application invalidates the session and clears the corresponding browser cookie where appropriate.

## 4.3 Session ID

A Session ID is a unique identifier associated with a user's session.

Example:

```text
session_id=7f9a2c81b4d6e3f0
```

The example is illustrative and should not be used as a real authentication token.

A secure session identifier should be:

- Randomly generated.
- Difficult to predict.
- Sufficiently long.
- Protected during transmission.
- Invalidated after logout.
- Regenerated after important authentication changes.

## 4.4 Session Management

Session management refers to the process of creating, maintaining, protecting, and terminating user sessions.

Important practices include:

1. Generate unpredictable session identifiers.
2. Use HTTPS for authenticated communication.
3. Apply Secure and HttpOnly cookie attributes.
4. Configure suitable SameSite behavior.
5. Regenerate session identifiers after login.
6. Implement idle and absolute session timeouts.
7. Invalidate sessions during logout.
8. Avoid exposing session identifiers in URLs.
9. Protect against session fixation.
10. Monitor suspicious session activity.

---

# 5. AUTHENTICATION

## 5.1 What is Authentication?

Authentication is the process of verifying the identity of a user, device, or system.

It answers the question:

**Who are you?**

A web application generally authenticates users before allowing access to protected account information.

Examples:

- Username and password login.
- One-Time Password (OTP).
- Multi-Factor Authentication (MFA).
- Biometric authentication.
- Security keys.

## 5.2 Authentication Factors

Authentication factors are commonly divided into three categories.

### 1. Something You Know

Examples:

- Password.
- PIN.
- Security answer.

### 2. Something You Have

Examples:

- Mobile phone.
- Hardware security key.
- Authentication token.

### 3. Something You Are

Examples:

- Fingerprint.
- Facial biometric characteristic.

Using more than one independent authentication factor provides stronger protection.

## 5.3 Multi-Factor Authentication

Multi-Factor Authentication (MFA) requires two or more different authentication factors.

Example:

1. User enters a password.
2. User completes an additional authentication step.
3. Application verifies both factors.
4. Access is granted if verification succeeds.

MFA helps reduce the impact of stolen passwords.

## 5.4 Password Security

Web applications must handle passwords securely.

Important practices include:

- Never store passwords in plaintext.
- Use established password-hashing algorithms such as Argon2id, scrypt, or appropriately configured bcrypt.
- Use unique salts.
- Enforce reasonable password policies.
- Implement rate limiting.
- Avoid revealing whether a username or password was incorrect.
- Protect login communication using HTTPS.

---

# 6. AUTHORIZATION

## 6.1 What is Authorization?

Authorization is the process of determining what an authenticated user is allowed to access or perform.

It answers the question:

**What are you allowed to do?**

Examples:

- A normal user can view their own profile.
- An administrator can manage application users.
- A customer can view their own orders.
- A staff member can access specific administrative functions.

## 6.2 Difference Between Authentication and Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Determines permissions |
| Answers who the user is | Answers what the user can access |
| Usually occurs before authorization | Follows successful authentication in protected workflows |
| Example: Login | Example: Accessing an admin page |

Authentication and authorization are separate security processes.

A user may be successfully authenticated but still lack permission to access a particular resource.

## 6.3 Role-Based Access Control (RBAC)

Role-Based Access Control assigns permissions according to user roles.

Example:

| Role | Permissions |
|---|---|
| Guest | View public pages |
| User | Manage personal profile |
| Moderator | Moderate selected content |
| Administrator | Manage application settings and users |

RBAC simplifies permission management in larger applications.

## 6.4 Principle of Least Privilege

The principle of least privilege means that each user should receive only the permissions necessary to perform their responsibilities.

For example:

A regular user should not receive administrative permissions simply because they have logged into the application.

---

# 7. COMMON COOKIE AND SESSION VULNERABILITIES

## 7.1 Session Hijacking

Session hijacking occurs when an attacker obtains a valid session identifier and uses it to impersonate the legitimate user.

Possible causes:

- Exposure of session cookies.
- Insecure HTTP communication.
- Cross-site scripting.
- Malware.
- Improper session management.

Prevention:

- Use HTTPS.
- Protect cookies with Secure and HttpOnly attributes.
- Implement session expiration.
- Regenerate session IDs after authentication.
- Monitor unusual session activity.

## 7.2 Session Fixation

Session fixation occurs when an attacker causes a victim to authenticate using a session identifier already known to the attacker.

Prevention:

- Regenerate session identifiers after successful authentication.
- Invalidate previous session identifiers.
- Use secure session management frameworks.

## 7.3 Cross-Site Request Forgery (CSRF)

CSRF is an attack in which an attacker tricks an authenticated user's browser into submitting an unwanted request to a vulnerable application.

Prevention:

- Use CSRF tokens.
- Configure SameSite cookies appropriately.
- Validate request origin where appropriate.
- Require additional verification for sensitive operations.

## 7.4 Cross-Site Scripting (XSS)

XSS occurs when an application allows malicious scripts to execute in another user's browser.

Potential consequences include:

- Unauthorized actions.
- Access to information available to page scripts.
- Modification of page content.
- Abuse of authenticated browser sessions.

Prevention:

- Validate and safely handle input.
- Apply context-aware output encoding.
- Use Content Security Policy.
- Avoid unsafe DOM operations.
- Set authentication cookies as HttpOnly.

## 7.5 Broken Access Control

Broken access control occurs when users can perform actions or access resources beyond their intended permissions.

Examples:

- A normal user accessing administrative functions.
- A user viewing another user's private records.
- Accessing protected API endpoints without proper authorization.

Prevention:

- Verify authorization on the server.
- Apply least privilege.
- Check resource ownership.
- Deny access by default.
- Test access control for every sensitive operation.

## 7.6 Insecure Direct Object Reference (IDOR)

IDOR is an access control weakness in which an application exposes references to objects without correctly verifying whether the current user is authorized to access them.

Example:

```text
https://example.com/profile?id=100
```

Changing an object identifier must never be enough to gain access to another user's information.

The server must verify ownership and authorization for every requested object.

---

# 8. PRACTICAL 01 – INSPECTING COOKIES USING FIREFOX

## Objective

To examine cookies stored by a website and understand their security attributes using Firefox Developer Tools.

## Step 1: Open Firefox

Launch Mozilla Firefox from the Ubuntu application menu.

## Step 2: Visit a test website

Open:

```text
https://example.com
```

Use a website you are authorized to inspect.

## Step 3: Open Developer Tools

Press:

```text
F12
```

## Step 4: Open the Storage tab

Select the Storage tab in Firefox Developer Tools.

If the tab is not visible, open the Developer Tools settings or additional tools menu and enable the Storage Inspector.

## Step 5: Locate Cookies

Expand the Cookies section.

Select the website domain.

## Step 6: Examine Cookie Information

Observe the available fields:

- Name.
- Value.
- Domain.
- Path.
- Expires or Max-Age.
- Secure.
- HttpOnly.
- SameSite.

## Step 7: Record Observations

Create a table containing the cookie name, domain, expiration, and security attributes.

Do not copy or publish actual session cookie values.

### Result

Cookies stored by the browser were inspected using Firefox Developer Tools. Their attributes and security properties were examined.

---

# 9. PRACTICAL 02 – ANALYZING SET-COOKIE AND COOKIE HEADERS USING CURL

## Objective

To inspect how web servers send cookies to clients and how clients return cookies in subsequent requests.

## Step 1: Open Terminal

Press:

```text
CTRL + ALT + T
```

## Step 2: Check curl installation

```bash
curl --version
```

If unavailable:

```bash
sudo apt update
sudo apt install curl -y
```

## Step 3: Inspect response headers

Execute:

```bash
curl -s -D - -o /dev/null https://example.com
```

### Explanation

- curl sends a request.
- -s enables silent mode.
- -D - displays response headers.
- -o /dev/null discards the response body.

Observe whether the response includes a Set-Cookie header.

A public website may not set a cookie for this particular request.

## Step 4: Display only Set-Cookie headers

Execute:

```bash
curl -s -D - -o /dev/null https://example.com | grep -i '^set-cookie:'
```

### Explanation

- grep searches for matching text.
- -i makes the search case-insensitive.
- ^set-cookie: matches headers beginning with Set-Cookie.

If there is no output, the response did not contain a matching Set-Cookie header.

## Step 5: Send a request with a sample cookie

Execute:

```bash
curl -v https://example.com -H "Cookie: demo_session=sample123"
```

### Explanation

- -v enables verbose output.
- -H adds a custom HTTP request header.
- Cookie specifies the sample cookie being sent.

This is a demonstration using a non-authentication test value.

Do not use real session identifiers belonging to another user.

## Step 6: Understand the Result

Observe the outgoing Cookie header in the verbose output.

The command demonstrates how a client can send cookie information to a server.

### Result

Cookie-related HTTP headers were examined using curl. The Set-Cookie response header and Cookie request header were studied.

---

# 10. PRACTICAL 03 – CREATING A LOCAL COOKIE AND SESSION TEST ENVIRONMENT

## Objective

To create a simple local web application and understand how cookies and server-side sessions work.

This practical uses a local Python test application. It does not require testing another person's account or website.

## Step 1: Check Python Installation

Execute:

```bash
python3 --version
```

If Python 3 is unavailable:

```bash
sudo apt update
sudo apt install python3 -y
```

## Step 2: Create a Practical Directory

Execute:

```bash
mkdir -p ~/cookie-session-lab
```

Move into the directory:

```bash
cd ~/cookie-session-lab
```

## Step 3: Create the Python Application

Execute:

```bash
nano app.py
```

Paste the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from http.cookies import SimpleCookie
from urllib.parse import urlparse
import secrets

sessions = {}

class Handler(BaseHTTPRequestHandler):

    def do_GET(self):
        path = urlparse(self.path).path

        if path == "/login":
            session_id = secrets.token_urlsafe(32)

            sessions[session_id] = {
                "username": "testuser"
            }

            self.send_response(200)

            self.send_header(
                "Set-Cookie",
                f"session_id={session_id}; HttpOnly; SameSite=Lax; Path=/"
            )

            self.end_headers()

            self.wfile.write(
                b"Login successful. Session created."
            )

        elif path == "/profile":
            cookie = SimpleCookie()
            cookie.load(self.headers.get("Cookie", ""))

            if "session_id" not in cookie:
                self.send_response(401)
                self.end_headers()
                self.wfile.write(b"Authentication required.")
                return

            session_id = cookie["session_id"].value
            session = sessions.get(session_id)

            if session is None:
                self.send_response(401)
                self.end_headers()
                self.wfile.write(b"Invalid or expired session.")
                return

            self.send_response(200)
            self.end_headers()

            message = (
                "Welcome, " + session["username"]
            )

            self.wfile.write(message.encode())

        elif path == "/logout":
            cookie = SimpleCookie()
            cookie.load(self.headers.get("Cookie", ""))

            if "session_id" in cookie:
                session_id = cookie["session_id"].value
                sessions.pop(session_id, None)

            self.send_response(200)

            self.send_header(
                "Set-Cookie",
                "session_id=; Max-Age=0; HttpOnly; Path=/"
            )

            self.end_headers()
            self.wfile.write(b"Logged out.")

        else:
            self.send_response(200)
            self.end_headers()

            self.wfile.write(
                b"Cookie and Session Security Lab"
            )

server = HTTPServer(("127.0.0.1", 8000), Handler)

print("Server running at http://127.0.0.1:8000")

server.serve_forever()
```

Save the file:

- Press CTRL + O.
- Press Enter.
- Press CTRL + X.

## Step 4: Understand the Python Code

### Import Statements

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
```

Imports Python classes required to create a basic HTTP server.

```python
from http.cookies import SimpleCookie
```

Provides functionality for parsing cookies.

```python
import secrets
```

Provides secure random generation for session identifiers.

### Session Storage

```python
sessions = {}
```

Creates a Python dictionary to store active session information.

In this experiment, session information is stored in memory.

### Login Endpoint

```python
if path == "/login":
```

Checks whether the client requested the login endpoint.

```python
session_id = secrets.token_urlsafe(32)
```

Generates a random session identifier.

```python
sessions[session_id] = {
    "username": "testuser"
}
```

Associates the generated identifier with the demonstration user.

```python
self.send_header(
    "Set-Cookie",
    f"session_id={session_id}; HttpOnly; SameSite=Lax; Path=/"
)
```

Sends a session cookie to the client.

### Profile Endpoint

```python
elif path == "/profile":
```

Handles requests to the profile endpoint.

The application reads the session cookie and checks whether the session exists.

If the session is valid, the application displays the username.

### Logout Endpoint

```python
elif path == "/logout":
```

Removes the session from the in-memory session dictionary.

It also sends a cookie expiration instruction to the browser.

## Step 5: Start the Local Server

Execute:

```bash
python3 app.py
```

Expected terminal output:

```text
Server running at http://127.0.0.1:8000
```

Keep this terminal open while performing the remaining steps.

## Step 6: Test the Application

Open another terminal using:

```text
CTRL + ALT + T
```

Check the application:

```bash
curl http://127.0.0.1:8000/
```

Expected output:

```text
Cookie and Session Security Lab
```

## Step 7: Perform Login

Execute:

```bash
curl -i -c cookies.txt http://127.0.0.1:8000/login
```

### Explanation

- -i displays response headers and body.
- -c cookies.txt saves received cookies to a file.
- The login endpoint creates a session.

Observe the Set-Cookie response header.

The cookie file stores the session cookie for later testing.

## Step 8: Access the Profile Without a Session

Execute:

```bash
curl -i http://127.0.0.1:8000/profile
```

Expected response:

```text
HTTP/1.0 401 Unauthorized
Authentication required.
```

This demonstrates that the application requires a valid session.

## Step 9: Access the Profile With a Session

Execute:

```bash
curl -i -b cookies.txt http://127.0.0.1:8000/profile
```

### Explanation

- -b cookies.txt reads cookies from the specified file.
- The session cookie is included in the request.
- The server validates the session identifier.

Expected output:

```text
HTTP/1.0 200 OK
Welcome, testuser
```

## Step 10: Test Logout

Execute:

```bash
curl -i -b cookies.txt http://127.0.0.1:8000/logout
```

Expected output:

```text
Logged out.
```

The server removes the session and sends a cookie expiration instruction.

## Step 11: Verify Session Invalidation

Execute:

```bash
curl -i -b cookies.txt http://127.0.0.1:8000/profile
```

Expected output:

```text
HTTP/1.0 401 Unauthorized
Invalid or expired session.
```

This demonstrates that a previously issued session identifier is no longer accepted after logout.

## Step 12: Stop the Server

Return to the first terminal and press:

```text
CTRL + C
```

### Important Security Limitations

This is a learning-only demonstration.

The application:

- Uses HTTP on localhost.
- Does not implement real password authentication.
- Stores sessions only in memory.
- Does not implement production-grade session expiration.
- Does not implement CSRF protection.
- Does not include a production HTTPS configuration.

Do not deploy this application publicly or use it for real accounts.

### Result

A local Python application was created to demonstrate cookie generation, session creation, session validation, profile access, and session invalidation during logout.

---

# 11. PRACTICAL 04 – UNDERSTANDING AUTHENTICATION AND AUTHORIZATION

## Objective

To understand how authentication and authorization differ and how access permissions are applied in web applications.

## Step 1: Understand the Login Process

A user submits credentials to an authentication endpoint.

The application verifies the credentials against its user database.

## Step 2: Understand Session Creation

After successful authentication, the server creates a session or issues another secure authentication mechanism.

## Step 3: Understand Protected Resources

Protected resources require authentication.

For example:

```text
/profile
/dashboard
/account/settings
```

## Step 4: Understand Authorization

After authentication, the server checks whether the user has permission to access the requested resource.

For example:

```text
/user/dashboard
/admin/dashboard
```

A normal user should not be able to access administrator resources without appropriate permission.

## Step 5: Understand Server-Side Validation

Authorization must be enforced by the server for every protected operation.

Hiding an administrator button in the browser is not sufficient security.

## Step 6: Record Observations

Record the difference between:

- Unauthenticated access.
- Authenticated access.
- Authorized access.
- Unauthorized access.

### Result

Authentication and authorization workflows were studied. The importance of server-side access control was understood.

---

# 12. PRACTICAL 05 – INSPECTING SESSION AND COOKIE INFORMATION

## Objective

To examine session-related cookie information and understand how browsers and servers maintain user sessions.

## Step 1: Start the Local Application

Move into the practical directory:

```bash
cd ~/cookie-session-lab
```

Start the server:

```bash
python3 app.py
```

## Step 2: Open Firefox

Visit:

```text
http://127.0.0.1:8000/login
```

The browser should receive a session cookie.

## Step 3: Open Developer Tools

Press:

```text
F12
```

## Step 4: Open Storage Inspector

Select the Storage tab.

Expand Cookies and select:

```text
http://127.0.0.1:8000
```

## Step 5: Examine Cookie Attributes

Inspect:

- Cookie name.
- Cookie domain.
- Cookie path.
- HttpOnly status.
- SameSite value.
- Expiration information.

The local example sets HttpOnly and SameSite=Lax.

It does not set Secure because it uses plain HTTP on localhost for demonstration.

## Step 6: Open the Profile Endpoint

Visit:

```text
http://127.0.0.1:8000/profile
```

The application should identify the session and display the demonstration username.

## Step 7: Perform Logout

Visit:

```text
http://127.0.0.1:8000/logout
```

The server invalidates the session.

### Result

The session cookie was examined in Firefox. The practical demonstrated how cookies connect browser requests with server-side session information.

---

# 13. SECURITY BEST PRACTICES

## 13.1 Secure Cookie Configuration

Authentication cookies should generally use:

- Secure.
- HttpOnly.
- SameSite.
- Appropriate Path and Domain scope.
- Suitable expiration settings.

## 13.2 Secure Session Management

Applications should:

1. Generate cryptographically secure session identifiers.
2. Regenerate identifiers after authentication.
3. Implement session expiration.
4. Invalidate sessions after logout.
5. Protect session identifiers.
6. Monitor suspicious activity.
7. Avoid placing session tokens in URLs.

## 13.3 Strong Authentication

Applications should:

- Use secure password hashing.
- Support MFA.
- Implement rate limiting.
- Protect password reset processes.
- Avoid revealing sensitive login information.

## 13.4 Strong Authorization

Applications should:

- Apply role-based access control where appropriate.
- Verify resource ownership.
- Enforce permissions server-side.
- Follow least privilege.
- Deny access by default.
- Test every sensitive endpoint.

---

# 14. TROUBLESHOOTING

## Problem 1: Python command not found

Check:

```bash
python3 --version
```

Install:

```bash
sudo apt update
sudo apt install python3 -y
```

## Problem 2: Address already in use

This means another process is already using port 8000.

Check:

```bash
ss -ltnp | grep 8000
```

Stop the process that you own or select another unused port in the Python application.

## Problem 3: Connection refused

Possible causes:

- The local server is not running.
- Incorrect port number.
- The server stopped unexpectedly.

Restart:

```bash
python3 app.py
```

## Problem 4: Profile returns 401 Unauthorized

Possible causes:

- Login was not performed.
- Cookie file was not created.
- Incorrect cookie file path.
- Session was invalidated.
- Server was restarted and its in-memory sessions were lost.

Perform login again:

```bash
curl -i -c cookies.txt http://127.0.0.1:8000/login
```

Then retry:

```bash
curl -i -b cookies.txt http://127.0.0.1:8000/profile
```

## Problem 5: Cookie not visible in Firefox

Check:

- Whether the login endpoint was accessed.
- Whether the server returned Set-Cookie.
- Whether the correct domain is selected.
- Whether browser privacy settings affected storage.

---

# 15. PRACTICAL OBSERVATIONS

The following observations were made during this practical:

1. Cookies help browsers retain information between requests.
2. The Set-Cookie header allows servers to send cookies to browsers.
3. The Cookie header allows browsers to return eligible cookies.
4. Session identifiers help servers recognize user sessions.
5. Session information can be maintained on the server.
6. Authentication verifies a user's identity.
7. Authorization determines the user's access permissions.
8. HttpOnly helps prevent ordinary JavaScript access to cookies.
9. Secure restricts cookie transmission to secure connections.
10. SameSite helps control cross-site cookie transmission.
11. Session invalidation is an important part of logout.
12. Server-side authorization is essential for protecting sensitive resources.

---

# 16. LEARNING OUTCOMES

After completing this practical, the following concepts and skills were understood:

- Cookie fundamentals.
- Session management.
- Cookie security attributes.
- Session identifiers.
- HTTP Set-Cookie and Cookie headers.
- Authentication mechanisms.
- Authorization mechanisms.
- Multi-Factor Authentication.
- Role-Based Access Control.
- Session hijacking.
- Session fixation.
- Cross-Site Request Forgery.
- Cross-Site Scripting.
- Broken access control.
- Insecure Direct Object References.
- Browser-based cookie inspection.
- curl-based cookie analysis.
- Local Python session implementation.
- Secure session management practices.

---

# 17. CONCLUSION

This practical focused on understanding cookies, sessions, authentication, and authorization in web applications.

The practical exercises demonstrated how cookies are generated, stored, and transmitted between browsers and servers.

A local Python application was implemented to understand session creation, session validation, profile access, and logout functionality.

Firefox Developer Tools and curl were used to inspect cookie information and HTTP communication.

The practical also explained important security attributes such as Secure, HttpOnly, and SameSite, along with common vulnerabilities including session hijacking, session fixation, CSRF, XSS, and broken access control.

Overall, this practical provided a foundation for understanding how web applications manage user identity, maintain sessions, and enforce access permissions securely.
