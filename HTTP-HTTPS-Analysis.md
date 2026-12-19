# MODULE 03 – WEB APPLICATION SECURITY

# DAY 01 – PRACTICAL 02: HTTP AND HTTPS ANALYSIS

**Level:** Beginner to Advanced  
**Operating System:** Ubuntu Linux  
**Tools Used:** curl, OpenSSL, Firefox, Terminal  
**Practical Type:** Theory + Hands-on Implementation

---

# 1. INTRODUCTION

HTTP and HTTPS are fundamental communication protocols used by web applications to exchange information between clients and servers.

Whenever a user visits a website, submits a form, logs into an account, or accesses an online service, HTTP-based communication is involved.

Understanding these protocols is important in web application security because sensitive information may be transmitted between browsers and servers.

Security professionals analyze HTTP and HTTPS communication to understand how applications exchange information, identify insecure configurations, and detect possible security weaknesses.

## 1.1 Objectives

The main objectives of this practical are:

1. Understand HTTP and HTTPS protocols.
2. Identify the differences between HTTP and HTTPS.
3. Analyze HTTP response headers using curl.
4. Examine HTTP request and response information.
5. Understand HTTP status codes.
6. Identify HTTP redirection behavior.
7. Understand TLS encryption and certificate verification.
8. Inspect SSL/TLS certificates using OpenSSL.
9. Analyze HTTPS communication using Firefox Developer Tools.
10. Understand common HTTP and HTTPS security weaknesses.

## 1.2 Requirements

- Ubuntu Linux operating system.
- Internet connection.
- curl utility.
- OpenSSL utility.
- Mozilla Firefox browser.
- Basic understanding of web applications.
- Access to a publicly accessible test website.

---

# 2. UNDERSTANDING HTTP

## 2.1 What is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between web clients and web servers.

HTTP allows a browser to request resources from a web server and receive responses containing information such as HTML documents, images, scripts, and other resources.

Example:

```text
http://example.com
```

Here:

- `http` represents the communication protocol.
- `example.com` represents the domain name.

HTTP follows a request-response communication model.

The client sends a request, and the server processes it and returns a response.

## 2.2 Characteristics of HTTP

**1. Client-Server Communication**

HTTP allows clients and servers to exchange information.

**2. Stateless Protocol**

HTTP is stateless, meaning each request is generally independent of previous requests. Applications can maintain state using cookies, sessions, and tokens.

**3. Request-Response Model**

The client sends an HTTP request, and the server returns an HTTP response.

**4. Resource-Based Communication**

Resources are identified using URLs.

**5. Multiple Request Methods**

HTTP supports methods such as GET, POST, PUT, PATCH, and DELETE.

## 2.3 Limitations of HTTP

HTTP does not provide encryption or integrity protection by itself.

This means that information transmitted over an unprotected HTTP connection may be exposed to interception or modification by an attacker who can access the communication path.

Possible risks include:

- Exposure of sensitive information.
- Interception of login credentials.
- Session information exposure.
- Modification of transmitted content.
- Man-in-the-Middle attacks.

For this reason, HTTPS is essential for protecting modern web application communication.

---

# 3. UNDERSTANDING HTTPS

## 3.1 What is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

It is HTTP communication protected using Transport Layer Security (TLS).

HTTPS establishes an encrypted communication channel between a client and a server.

Example:

```text
https://example.com
```

HTTPS is commonly used for websites that process:

- Login credentials.
- Personal information.
- Payment details.
- Authentication tokens.
- Confidential business information.

## 3.2 How HTTPS Works

HTTPS uses TLS to protect information exchanged between a browser and a server.

The general process is:

**Step 1: Client Connection**

The browser attempts to connect to the destination web server.

**Step 2: TLS Handshake**

The client and server perform a TLS handshake to establish secure communication parameters.

**Step 3: Certificate Verification**

The server presents its digital certificate.

The browser checks whether the certificate is valid, trusted, and appropriate for the requested domain.

**Step 4: Cryptographic Key Establishment**

The client and server establish shared cryptographic session keys.

**Step 5: Secure Communication**

HTTP application data is exchanged through the encrypted TLS connection.

**Step 6: Server Response**

The browser receives and processes the server's response.

## 3.3 Benefits of HTTPS

### Confidentiality

Encryption prevents unauthorized parties from easily reading transmitted information.

### Integrity

TLS protects against undetected modification of data during transmission.

### Authentication

Digital certificates help verify the identity of the server.

## 3.4 Difference Between HTTP and HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Full Form | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Encryption | Not provided by HTTP itself | Uses TLS encryption |
| Default Port | 80 | 443 |
| Certificate | Not required by HTTP | Uses TLS certificates |
| Data Protection | No TLS protection | Confidentiality and integrity protection |
| Suitable for Sensitive Data | Not without additional protection | Yes, when properly configured |

**Important:** HTTPS protects data in transit. It does not guarantee that the website itself is free from vulnerabilities.

---

# 4. UNDERSTANDING HTTP REQUESTS AND RESPONSES

## 4.1 HTTP Request

An HTTP request is a message sent by a client to a server to retrieve information or perform an operation.

Example:

```http
GET / HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

### Components

- GET: Request method.
- /: Requested resource.
- HTTP/1.1: HTTP version.
- Host: Destination hostname.
- User-Agent: Client information.
- Accept: Accepted response content types.

## 4.2 HTTP Response

An HTTP response is a message returned by a server after processing a request.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256
```

### Components

- HTTP/1.1: Protocol version.
- 200: Status code.
- OK: Status description.
- Content-Type: Response content format.
- Content-Length: Response body size in bytes, when supplied.

## 4.3 Request and Response Headers

Request headers provide information about the client and requested resource.

Response headers provide information about the server response and its handling.

Examples of request headers:

- Host
- User-Agent
- Accept
- Authorization
- Cookie

Examples of response headers:

- Content-Type
- Content-Length
- Set-Cookie
- Cache-Control
- Strict-Transport-Security
- Content-Security-Policy

These headers can be inspected using curl and browser Developer Tools.

---

# 5. HTTP STATUS CODES

HTTP status codes indicate the result of a request.

## 5.1 Main Categories

**1xx – Informational**

The request has been received and processing continues.

**2xx – Successful**

The request was successfully received and processed.

**3xx – Redirection**

Additional action or redirection is required.

**4xx – Client Error**

The request contains an error or cannot be fulfilled.

**5xx – Server Error**

The server encountered an error while processing the request.

## 5.2 Important Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Understanding status codes helps security professionals identify how a web application handles different requests and errors.

---

# 6. HTTP REDIRECTION

## 6.1 What is Redirection?

HTTP redirection occurs when a server informs a client that a resource is available at another location or that another request should be made.

A server uses a 3xx status code to indicate redirection.

## 6.2 Common Redirect Status Codes

**301 – Moved Permanently**

Indicates that a resource has permanently moved to another URL.

**302 – Found**

Indicates a temporary redirection.

**307 – Temporary Redirect**

Indicates a temporary redirection while preserving the request method.

**308 – Permanent Redirect**

Indicates a permanent redirection while preserving the request method.

## 6.3 Location Header

The Location header specifies the destination URL during a redirect.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/
```

The browser can use this information to request the new location.

## 6.4 Security Importance

Improper redirect handling may introduce security risks.

Examples:

- Open redirect vulnerabilities.
- Untrusted redirect destinations.
- Insecure HTTP-to-HTTPS redirection.
- Authentication redirect problems.

Applications should validate redirect destinations and avoid allowing arbitrary external redirects.

---

# 7. UNDERSTANDING TLS AND DIGITAL CERTIFICATES

## 7.1 What is TLS?

TLS stands for Transport Layer Security.

It is a cryptographic protocol designed to protect communication between applications over a network.

TLS provides:

- Confidentiality.
- Integrity.
- Authentication.

HTTPS uses TLS to protect HTTP communication.

## 7.2 What is an SSL/TLS Certificate?

A digital certificate is an electronic document used to establish the identity of a website or server.

TLS certificates are generally issued by Certificate Authorities (CAs).

A certificate commonly contains:

- Subject information.
- Subject Alternative Names.
- Issuer information.
- Public key information.
- Validity period.
- Digital signature.
- Certificate serial number.

## 7.3 Certificate Authority

A Certificate Authority is an organization trusted to issue and sign digital certificates.

Browsers maintain trusted root certificates and use certificate chains to verify server certificates.

## 7.4 Certificate Validation

During HTTPS communication, the browser performs certificate validation.

It checks aspects such as:

1. Whether the certificate is trusted.
2. Whether the certificate is within its validity period.
3. Whether the requested hostname matches the certificate.
4. Whether the certificate chain is valid.
5. Whether the certificate has been revoked, where revocation checking is performed.

Certificate errors may indicate a configuration problem or a possible security risk.

## 7.5 TLS Handshake

The TLS handshake is the process through which a client and server establish secure communication.

In TLS 1.3, the handshake generally includes:

1. ClientHello message.
2. ServerHello message.
3. Server certificate and related authentication information.
4. Key establishment.
5. Finished messages.
6. Protected application data exchange.

The handshake negotiates cryptographic parameters and establishes shared secrets.

TLS 1.2 has a different handshake structure.

## 7.6 Common TLS Security Problems

- Expired certificates.
- Hostname mismatches.
- Untrusted certificates.
- Outdated TLS versions.
- Weak cryptographic configurations.
- Incorrect certificate chain installation.
- Improper certificate management.

Security professionals inspect TLS configuration to ensure that secure communication is correctly implemented.

---

# 8. PRACTICAL 01 – CHECKING HTTP AND HTTPS RESPONSE HEADERS USING CURL

## Objective

To send HTTP and HTTPS requests and inspect the response headers returned by a web server.

## Requirements

- Ubuntu Linux.
- curl.
- Internet connection.
- Terminal.

## Step 1: Open Ubuntu Terminal

Press:

```text
CTRL + ALT + T
```

This opens the Ubuntu terminal.

## Step 2: Check curl installation

Execute:

```bash
curl --version
```

### Explanation

The curl --version command displays the installed curl version and its supported features.

If curl is not installed, execute:

```bash
sudo apt update
sudo apt install curl -y
```

Explanation:

- sudo provides administrative privileges.
- apt update refreshes package information.
- apt install installs the requested package.
- curl is the package being installed.
- -y automatically confirms the installation.

## Step 3: Send an HTTPS request

Execute:

```bash
curl -I https://example.com
```

### Explanation

- curl starts the curl utility.
- -I requests response headers only.
- https://example.com specifies the destination website.

### Expected Observation

The output may contain:

```http
HTTP/2 200
content-type: text/html
content-length: 513
```

The exact output may differ.

Observe the HTTP status, content type, and other response headers.

## Step 4: Inspect detailed communication information

Execute:

```bash
curl -v https://example.com
```

### Explanation

The -v option enables verbose output.

It displays additional connection information, TLS negotiation details, request headers, and response headers.

This helps understand how the browser or command-line client communicates securely with a server.

**Security Note:** Do not share verbose output from authenticated requests because it may expose sensitive cookies or authentication information.

## Step 5: Display only the response status code

Execute:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

### Explanation

- -s enables silent mode.
- -o /dev/null discards the response body.
- -w specifies the information to display.
- %{http_code} displays the response status code.

### Expected Output

```text
200
```

The actual status depends on the server response.

## Step 6: Inspect HTTP communication

Execute:

```bash
curl -I http://example.com
```

Observe the response.

Check whether the server redirects the request to HTTPS.

Look for:

- HTTP status code.
- Location header.
- Other response headers.

### Result

HTTP and HTTPS response headers were inspected using curl. The experiment demonstrated how to identify server responses and examine basic communication behavior.

---

# 9. PRACTICAL 02 – ANALYZING HTTP REDIRECTS

## Objective

To understand how HTTP redirection works and examine whether an HTTP website redirects users to HTTPS.

## Step 1: Open Terminal

Press:

```text
CTRL + ALT + T
```

## Step 2: Send an HTTP HEAD request

Execute:

```bash
curl -I http://example.com
```

Observe the response.

## Step 3: Identify redirection

If the server returns a redirect response, examine the status code and Location header.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/
```

This indicates that the server has redirected the resource to HTTPS.

The actual result may vary.

## Step 4: Follow redirects

Execute:

```bash
curl -IL http://example.com
```

### Explanation

- -I requests response headers.
- -L follows redirects.

The output displays the response headers from the redirect sequence.

## Step 5: Display the final URL

Execute:

```bash
curl -s -L -o /dev/null -w "%{url_effective}\n" http://example.com
```

### Explanation

- -s enables silent mode.
- -L follows redirects.
- -o /dev/null discards the response body.
- -w displays selected information.
- %{url_effective} displays the final URL after redirects.

### Expected Observation

If the server redirects to HTTPS, the final URL may be:

```text
https://example.com/
```

### Result

The redirection behavior of a website was examined using curl. The practical demonstrated how to identify redirects and determine the final destination URL.

---

# 10. PRACTICAL 03 – ANALYZING TLS CERTIFICATES USING OPENSSL

## Objective

To inspect the TLS certificate presented by a web server and understand its validity, issuer, subject, and expiration information.

## Requirements

- Ubuntu Linux.
- OpenSSL utility.
- Internet connection.

## Step 1: Check OpenSSL installation

Execute:

```bash
openssl version
```

### Explanation

This command displays the installed OpenSSL version.

OpenSSL is a cryptographic toolkit that provides utilities for certificate inspection, TLS communication, and cryptographic operations.

If OpenSSL is unavailable, install it using:

```bash
sudo apt update
sudo apt install openssl -y
```

## Step 2: Connect to a TLS-enabled website

Execute:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

### Explanation

- openssl: Starts the OpenSSL utility.
- s_client: Runs the TLS client.
- -connect: Specifies the server hostname and port.
- example.com:443: Connects to the HTTPS service.
- -servername: Supplies the Server Name Indication (SNI) hostname.

SNI allows a server to identify which hostname the client is requesting when multiple websites share the same IP address.

The command may display certificate information, TLS negotiation details, and connection results.

To exit, press:

```text
CTRL + C
```

## Step 3: Display the certificate in readable form

Execute:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -text
```

### Explanation

- openssl s_client establishes the TLS connection.
- -connect specifies the server and port.
- -servername supplies the requested hostname.
- </dev/null closes standard input after connection setup.
- 2>/dev/null suppresses diagnostic output.
- The pipe operator sends certificate data to the next command.
- openssl x509 processes the certificate.
- -noout prevents printing the encoded certificate.
- -text displays the certificate information in readable form.

## Step 4: Inspect the certificate subject

Execute:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject
```

### Explanation

The -subject option displays information identifying the certificate subject.

## Step 5: Inspect the certificate issuer

Execute:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -issuer
```

### Explanation

The -issuer option displays the Certificate Authority or entity that issued the certificate.

## Step 6: Check certificate validity dates

Execute:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -dates
```

### Explanation

The -dates option displays:

- notBefore: Certificate validity start date.
- notAfter: Certificate expiration date.

## Step 7: Check certificate subject alternative names

Execute:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -ext subjectAltName
```

### Explanation

Subject Alternative Names identify the hostnames or other identities covered by a certificate.

A certificate may contain multiple domain names.

### Result

The TLS certificate was inspected using OpenSSL. The certificate subject, issuer, validity dates, and subject alternative names were examined.

---

# 11. PRACTICAL 04 – ANALYZING HTTPS COMMUNICATION USING FIREFOX

## Objective

To inspect HTTPS communication and examine browser security information using Mozilla Firefox Developer Tools.

## Step 1: Open Firefox

Launch Mozilla Firefox from the Ubuntu application menu.

## Step 2: Visit a website

Enter:

```text
https://example.com
```

Wait for the website to load.

## Step 3: Open Developer Tools

Press:

```text
F12
```

Select the Network tab.

## Step 4: Reload the webpage

Press:

```text
CTRL + R
```

Observe the network requests generated by the browser.

## Step 5: Select the main document request

Click the main webpage request.

Open the Headers section.

Observe:

- Request URL.
- Request method.
- Status code.
- Request headers.
- Response headers.

## Step 6: Examine the protocol

Look for protocol information in the Network Monitor.

Depending on browser display and server configuration, the request may use HTTP/1.1, HTTP/2, or HTTP/3.

## Step 7: Inspect certificate information

Open the site's security information using the site information icon near the address bar.

Depending on the Firefox version, open the connection security or certificate information panel.

Examine:

- Connection security.
- Certificate information.
- Certificate issuer.
- Certificate validity.
- Website identity.

## Step 8: Examine response security headers

Return to the Network tab and inspect the response headers.

Look for:

- Strict-Transport-Security.
- Content-Security-Policy.
- X-Content-Type-Options.
- Referrer-Policy.

Not all websites will have every security header.

### Result

HTTPS communication and browser security information were inspected using Firefox. The practical demonstrated how browsers display connection and certificate information.

---

# 12. PRACTICAL 05 – ANALYZING SECURITY HEADERS

## Objective

To identify and understand important HTTP response security headers.

## Step 1: Open Ubuntu Terminal

Press:

```text
CTRL + ALT + T
```

## Step 2: Retrieve website response headers

Execute:

```bash
curl -I https://example.com
```

## Step 3: Identify security headers

Examine whether the response contains:

**Strict-Transport-Security**

Helps enforce HTTPS connections for future requests after the browser receives the policy over a secure connection.

**Content-Security-Policy**

Restricts the sources from which different types of content may be loaded.

**X-Content-Type-Options**

Helps prevent MIME-type sniffing.

**Referrer-Policy**

Controls the amount of referrer information sent with requests.

**Set-Cookie**

Instructs the browser to store a cookie.

## Step 4: Display selected headers

Execute:

```bash
curl -s -D - -o /dev/null https://example.com
```

### Explanation

- -s enables silent mode.
- -D - prints response headers to standard output.
- -o /dev/null discards the response body.

This displays the response headers without printing the webpage content.

## Step 5: Filter important security headers

Execute:

```bash
curl -s -D - -o /dev/null https://example.com | grep -iE 'strict-transport-security|content-security-policy|x-content-type-options|referrer-policy|set-cookie'
```

### Explanation

- grep searches text for matching patterns.
- -i makes the search case-insensitive.
- -E enables extended regular expressions.
- The listed header names are the patterns being searched.

If the command displays no output, the selected headers were not found in the response.

This does not automatically prove that the website is vulnerable.

Some security controls may be implemented elsewhere or through different mechanisms.

### Result

Important HTTP security headers were examined using curl. Their role in improving browser-side security was studied.

---

# 13. PRACTICAL 06 – COMPARING HTTP AND HTTPS

## Objective

To compare HTTP and HTTPS behavior using curl and identify the differences in connection security.

## Step 1: Check HTTP response

Execute:

```bash
curl -I http://example.com
```

Record the response status and headers.

## Step 2: Check HTTPS response

Execute:

```bash
curl -I https://example.com
```

Record the response status and headers.

## Step 3: Display verbose HTTPS information

Execute:

```bash
curl -v https://example.com
```

Observe the TLS connection details.

## Step 4: Compare the results

| Parameter | HTTP | HTTPS |
|---|---|---|
| Protocol | HTTP | HTTP over TLS |
| Default Port | 80 | 443 |
| Encryption | Not provided by HTTP itself | TLS encryption |
| Certificate | Not required | TLS certificate used |
| Data Integrity | No TLS protection | Protected by TLS |
| Server Authentication | Not provided by HTTP itself | Certificate-based authentication |

## Step 5: Record your observations

Record:

- Whether HTTP redirects to HTTPS.
- The response status code.
- The response headers.
- Whether TLS negotiation succeeds.
- The certificate information.
- The final URL after redirection.

### Result

HTTP and HTTPS behavior was compared using curl. The practical demonstrated how TLS provides security to HTTP communication.

---

# 14. COMMON SECURITY RISKS IN HTTP AND HTTPS

## 14.1 Man-in-the-Middle Attack

A Man-in-the-Middle (MitM) attack occurs when an attacker intercepts or interferes with communication between two parties.

Potential impact:

- Exposure of sensitive information.
- Modification of transmitted information.
- Impersonation of communication endpoints.

Prevention:

- Use correctly configured HTTPS.
- Validate TLS certificates.
- Avoid disabling certificate verification.
- Use secure network configurations.

## 14.2 Insecure HTTP Communication

Applications that transmit sensitive information through unprotected HTTP may expose information to network interception.

Prevention:

- Enforce HTTPS.
- Redirect HTTP requests appropriately.
- Use HSTS.
- Avoid transmitting credentials over unprotected connections.

## 14.3 Certificate Validation Problems

Certificate problems may occur because of:

- Expired certificates.
- Hostname mismatches.
- Untrusted Certificate Authorities.
- Incomplete certificate chains.

Prevention:

- Use valid certificates.
- Maintain proper certificate chains.
- Renew certificates before expiration.
- Ensure domain names match certificate identities.

## 14.4 Insecure Redirects

An application may redirect users to an untrusted or malicious destination if redirect targets are not validated.

Prevention:

- Validate redirect destinations.
- Prefer approved destination allowlists.
- Avoid accepting arbitrary external redirect URLs.

## 14.5 Missing Security Headers

Applications may lack important response security headers.

This can reduce browser-side protection.

Prevention:

- Configure suitable security headers.
- Review Content Security Policy.
- Configure HSTS correctly.
- Review cookie security attributes.

---

# 15. TROUBLESHOOTING

## Problem 1: curl command not found

Check:

```bash
curl --version
```

Install:

```bash
sudo apt update
sudo apt install curl -y
```

## Problem 2: OpenSSL command not found

Check:

```bash
openssl version
```

Install:

```bash
sudo apt update
sudo apt install openssl -y
```

## Problem 3: Could not resolve host

Possible causes:

- DNS resolution failure.
- Internet connectivity problem.
- Incorrect domain name.
- Network restrictions.

Check the connection and try again.

## Problem 4: TLS certificate verification failure

Possible causes:

- Expired certificate.
- Incorrect system date.
- Untrusted certificate chain.
- Hostname mismatch.
- Missing CA certificates.

Check the certificate and system configuration.

Do not disable certificate verification as a workaround in real applications.

## Problem 5: Connection timed out

Possible causes:

- Server unavailable.
- Network restrictions.
- Firewall filtering.
- Connectivity problems.

Retry after checking the network connection.

---

# 16. PRACTICAL OBSERVATIONS

The following observations were made during the exercises:

1. HTTP is used for communication between clients and servers.
2. HTTPS uses TLS to protect HTTP communication.
3. curl can inspect response headers and status codes.
4. HTTP redirects can be examined through Location headers.
5. OpenSSL can inspect TLS certificates.
6. Certificates contain identity and validity information.
7. Firefox provides browser-based security and network inspection.
8. Security headers help browsers enforce additional protection.
9. Certificate validation is an important part of HTTPS security.
10. Secure configuration is necessary to maintain reliable web communication.

---

# 17. LEARNING OUTCOMES

After completing this practical, the following concepts and skills were understood:

- Difference between HTTP and HTTPS.
- HTTP request and response analysis.
- HTTP response headers.
- HTTP status codes.
- HTTP redirection.
- TLS handshake fundamentals.
- Digital certificates.
- Certificate Authorities.
- Certificate validity checking.
- OpenSSL certificate inspection.
- curl-based communication analysis.
- Firefox HTTPS inspection.
- Important security headers.
- Common HTTP and HTTPS security risks.
- Basic methods of identifying insecure configurations.

---

# 18. CONCLUSION

This practical focused on understanding and analyzing HTTP and HTTPS communication using Ubuntu-based tools.

The practical exercises demonstrated how curl can be used to inspect HTTP responses, identify status codes, examine response headers, and analyze redirection behavior.

OpenSSL was used to inspect TLS certificates, including certificate subjects, issuers, validity periods, and domain information.

Firefox Developer Tools were used to examine browser network communication and website security information.

The practical also explained the importance of TLS encryption, certificate verification, secure redirection, and HTTP security headers.

These concepts are essential for web application security testing because they help security professionals understand how applications communicate and identify possible weaknesses in communication security.
