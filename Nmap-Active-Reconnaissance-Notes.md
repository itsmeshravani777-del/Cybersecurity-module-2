# MODULE 02: LINUX, SECURITY TOOLS & RECONNAISSANCE

# PRACTICAL 04: ACTIVE RECONNAISSANCE AND NETWORK ENUMERATION USING NMAP

## 1. AIM

To understand active reconnaissance and network enumeration using Nmap. The practical focuses on identifying hosts, scanning ports, detecting running services, identifying service versions and understanding basic operating system detection techniques.

## 2. INTRODUCTION

Active reconnaissance is a cybersecurity information-gathering technique that involves directly interacting with a target system or network to collect information.

Unlike passive reconnaissance, active reconnaissance sends network requests or probes to the target to identify available hosts, open ports and running services.

Nmap (Network Mapper) is an open-source network discovery and security auditing tool widely used by cybersecurity professionals.

It helps security analysts understand network configurations, discover exposed services and identify potential security weaknesses.

For this practical, localhost (127.0.0.1) is used as the authorized testing environment.

## 3. NETWORK FUNDAMENTALS

### 3.1 IP Address

An IP address is a numerical identifier assigned to a device on a network. It helps devices communicate with each other.

### 3.2 IPv4

IPv4 uses a 32-bit addressing system and is commonly represented in decimal notation.

Example: 192.168.1.10

### 3.3 IPv6

IPv6 uses a 128-bit addressing system and provides a much larger address space than IPv4.

### 3.4 Port

A port is a communication endpoint used by network services and applications.

Common ports include:

- Port 22: SSH
- Port 53: DNS
- Port 80: HTTP
- Port 443: HTTPS
- Port 3306: MySQL

### 3.5 TCP

TCP stands for Transmission Control Protocol. It is a connection-oriented transport protocol that provides reliable data transmission.

### 3.6 UDP

UDP stands for User Datagram Protocol. It is a connectionless transport protocol that sends data without establishing a connection in the same way as TCP.

### 3.7 Host

A host is a device or system connected to a network that can communicate using network protocols.

## 4. TOOL USED: NMAP

Nmap stands for Network Mapper.

It is an open-source tool used for network discovery and security auditing.

Main capabilities:

- Host discovery.
- Port scanning.
- Service detection.
- Service version detection.
- Operating system detection.
- Network enumeration.
- Scan report generation.

Security importance:

Nmap helps cybersecurity professionals understand network exposure and identify potentially vulnerable or unnecessarily exposed services during authorized assessments.

## 5. INSTALLATION OF NMAP

### 5.1 Update Package Information

Command:

sudo apt update

Purpose:

Refreshes the available software package information from configured Ubuntu repositories.

### 5.2 Install Nmap

Command:

sudo apt install nmap -y

Purpose:

Installs the Nmap network scanning utility.

The -y option automatically confirms the installation prompt.

### 5.3 Verify Installation

Command:

nmap --version

Purpose:

Displays the installed Nmap version and confirms that the installation was successful.

### 5.4 View Nmap Help

Command:

nmap --help

Purpose:

Displays available Nmap commands, scanning techniques and options.

### 5.5 View the Manual

Command:

man nmap

Purpose:

Opens the detailed Nmap manual containing descriptions of scanning options and features.

Press q to exit the manual.

## 6. LINUX NETWORKING COMMANDS

### 6.1 ip addr

Command:

ip addr

Purpose:

Displays network interfaces and their assigned IP addresses.

It helps identify IPv4 and IPv6 addresses configured on the Linux system.

### 6.2 hostname -I

Command:

hostname -I

Purpose:

Displays IP addresses associated with the current system.

### 6.3 ip route

Command:

ip route

Purpose:

Displays the system's routing table and available network routes.

### 6.4 ping

Command:

ping -c 4 127.0.0.1

Purpose:

Tests network connectivity by sending four ICMP echo requests to the loopback address.

### 6.5 Loopback Address

The IP address 127.0.0.1 is known as the IPv4 loopback address.

It refers to the local computer and allows network applications to communicate within the same system.

## 7. BASIC NMAP SCANNING COMMANDS

### 7.1 Basic Port Scan

Command:

nmap 127.0.0.1

Purpose:

Performs a basic scan against localhost to identify commonly scanned TCP ports and their states.

### 7.2 Specific Port Scan

Command:

nmap -p 22,80,443 127.0.0.1

Purpose:

Scans only the specified ports.

The -p option allows users to select individual ports or port ranges.

### 7.3 Port Range Scan

Command:

nmap -p 1-100 127.0.0.1

Purpose:

Scans TCP ports numbered 1 through 100.

### 7.4 All TCP Port Scan

Command:

nmap -p- 127.0.0.1

Purpose:

Scans all TCP ports from 1 to 65535.

This provides more extensive port coverage than the default scan.

## 8. TYPES OF PORT STATES

Nmap identifies different port states based on the responses received during scanning.

### 8.1 Open

A service is listening and accepting connections on the port.

### 8.2 Closed

The port is reachable, but no application is listening on it.

### 8.3 Filtered

Nmap cannot determine whether the port is open because network filtering prevents it from receiving a clear response.

### 8.4 Open|Filtered

Nmap cannot distinguish whether the port is open or filtered.

### 8.5 Closed|Filtered

Nmap cannot determine whether the port is closed or filtered.

## 9. ADVANCED NMAP SCANNING TECHNIQUES

### 9.1 Service Version Detection

Command:

nmap -sV 127.0.0.1

Purpose:

Identifies services running on discovered open ports and attempts to determine their software versions.

### 9.2 Operating System Detection

Command:

sudo nmap -O 127.0.0.1

Purpose:

Attempts to identify the operating system of the target by analyzing network responses.

OS detection may require administrator privileges and may not always produce an accurate result.

### 9.3 TCP SYN Scan

Command:

sudo nmap -sS 127.0.0.1

Purpose:

Performs a TCP SYN scan to identify port states using TCP handshake responses.

It is commonly known as a half-open scan.

### 9.4 TCP Connect Scan

Command:

nmap -sT 127.0.0.1

Purpose:

Uses the operating system's connection mechanism to perform a TCP connection scan.

It is useful when SYN scanning is unavailable.

### 9.5 UDP Scan

Command:

sudo nmap -sU -p 53,123,161 127.0.0.1

Purpose:

Scans selected UDP ports.

Common UDP ports:

- 53: DNS
- 123: NTP
- 161: SNMP

UDP scans can take longer and may return open|filtered results when no definitive response is received.

### 9.6 Default Script Scan

Command:

nmap -sC 127.0.0.1

Purpose:

Runs Nmap's default script set against discovered services to collect additional information.

### 9.7 Combined Service and OS Detection

Command:

sudo nmap -sV -O 127.0.0.1

Purpose:

Combines service version detection and operating system detection in one scan.

## 10. LOCAL WEB SERVER TESTING

A local HTTP server was created to understand how Nmap identifies active services.

### 10.1 Start a Python HTTP Server

Command:

python3 -m http.server 8000 --bind 127.0.0.1

Purpose:

Starts a basic HTTP server on port 8000.

The server listens only on the local loopback interface.

### 10.2 Scan the Local Port

Command:

nmap -p 8000 127.0.0.1

Purpose:

Checks whether port 8000 is open on localhost.

### 10.3 Detect the Running Service

Command:

nmap -sV -p 8000 127.0.0.1

Purpose:

Attempts to identify the service running on port 8000.

### 10.4 Test the HTTP Server

Command:

curl http://127.0.0.1:8000

Purpose:

Sends an HTTP request to the local web server and displays its response.

### 10.5 Stop the Server

Press Ctrl + C in the terminal running the Python HTTP server.

Purpose:

Stops the local HTTP server.

A subsequent scan can be performed to observe the change in port state.

## 11. SAVING NMAP SCAN RESULTS

### 11.1 Normal Output

Command:

nmap 127.0.0.1 -oN basic-scan.txt

Purpose:

Saves scan results in normal human-readable text format.

### 11.2 XML Output

Command:

nmap 127.0.0.1 -oX scan-results.xml

Purpose:

Saves scan results in XML format for structured analysis and integration with other tools.

### 11.3 All Output Formats

Command:

nmap 127.0.0.1 -oA final-scan

Purpose:

Saves scan results in three formats:

- final-scan.nmap: Normal output.
- final-scan.xml: XML output.
- final-scan.gnmap: Grepable output.

### 11.4 View Saved Reports

Command:

cat basic-scan.txt

Purpose:

Displays the saved Nmap report.

### 11.5 List Generated Files

Command:

ls -lh

Purpose:

Displays files with detailed information and human-readable file sizes.

## 12. IMPORTANT NMAP OPTIONS

| Option | Description |
|---|---|
| -p | Specifies ports to scan |
| -p- | Scans all TCP ports |
| -sV | Detects service versions |
| -O | Attempts OS detection |
| -sS | Performs TCP SYN scanning |
| -sT | Performs TCP connect scanning |
| -sU | Performs UDP scanning |
| -sC | Runs default scripts |
| -oN | Saves normal output |
| -oX | Saves XML output |
| -oA | Saves all major output formats |

## 13. PRACTICAL PROCEDURE

1. Open the Ubuntu terminal.
2. Navigate to the Cybersecurity/Nmap directory.
3. Create a folder named Practical-04.
4. Update Ubuntu package information.
5. Install Nmap using the apt package manager.
6. Verify the installation using nmap --version.
7. Study network interfaces using ip addr.
8. Check the routing table using ip route.
9. Test localhost connectivity using ping.
10. Perform a basic Nmap scan against 127.0.0.1.
11. Scan selected ports and port ranges.
12. Perform service version detection.
13. Attempt operating system detection.
14. Perform TCP SYN and TCP connect scans.
15. Perform a selected UDP port scan.
16. Run the default Nmap script scan.
17. Create a local HTTP server using Python.
18. Scan port 8000 to identify the running service.
19. Stop the server and observe the port state again.
20. Save Nmap scan results in normal, XML and combined formats.
21. Verify the generated report files.

## 14. OBSERVATIONS

- Successfully installed and verified Nmap.
- Identified network interfaces and IP addresses.
- Examined network routing information.
- Tested local network connectivity.
- Performed basic port scanning against localhost.
- Identified different port states.
- Practised scanning selected ports and port ranges.
- Studied TCP SYN and TCP connect scanning.
- Performed UDP port scanning.
- Attempted service version and operating system detection.
- Created a local HTTP server on port 8000.
- Observed the open port while the service was running.
- Observed the port state after stopping the service.
- Saved scan reports in different formats.

Actual scan results depend on the services running and the network environment.

## 15. SECURITY IMPORTANCE

Active reconnaissance is an important part of authorized network security assessments.

It helps security professionals:

- Identify exposed network services.
- Discover open ports.
- Understand network configurations.
- Identify outdated software versions.
- Review unnecessary services.
- Understand potential attack surfaces.
- Document network security findings.

Organizations use authorized network scanning to identify and reduce unnecessary exposure.

## 16. SECURITY PRECAUTIONS

- Perform scans only against systems you own or have permission to test.
- Use localhost for basic scanning exercises.
- Do not scan public IP addresses or third-party networks without authorization.
- Understand the effect of scanning options before using them.
- Avoid aggressive or intrusive scans on production systems.
- Store scan reports securely.
- Do not assume that an open port automatically indicates a vulnerability.

## 17. RESULT

Successfully studied active reconnaissance and network enumeration using Nmap.

Performed basic and advanced scanning techniques, examined port states, attempted service and operating system detection, tested a local HTTP service and generated scan reports.

## 18. CONCLUSION

This practical provided an understanding of active reconnaissance and the use of Nmap for network discovery and security auditing.

The exercises demonstrated how open ports and running services can be identified and analyzed using different scanning techniques.

The practical established a foundation for further cybersecurity activities, including network traffic analysis, vulnerability assessment and web application security testing.

-------------------------------------------------------------------------------------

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

## Step 2: Create the Practical 04 Folder

### Command
```bash
mkdir -p Nmap/Practical-04
```

### Execution
Creates the Nmap folder and its Practical-04 subfolder.

### Explanation
- `mkdir` creates a directory.
- `-p` creates parent directories if they do not exist.

## Step 3: Navigate to the Practical Folder

### Command
```bash
cd Nmap/Practical-04
```

### Execution
Moves into the Practical-04 directory.

## Step 4: Update Ubuntu Packages

### Command
```bash
sudo apt update
```

### Execution
Refreshes the package information from Ubuntu repositories.

### Explanation
- `sudo` runs the command with administrator privileges.
- `apt` is Ubuntu's package manager.
- `update` refreshes available package information.

### Expected Output
Ubuntu displays package information and repository update status.

## Step 5: Install Nmap

### Command
```bash
sudo apt install nmap
```

### Execution
Installs the Nmap network scanning tool.

### Explanation
Nmap is used to discover hosts, identify open ports, and detect services running on network systems.

### Expected Output
Ubuntu downloads and installs Nmap and its required dependencies.

## Step 6: Verify Nmap Installation

### Command
```bash
nmap --version
```

### Execution
Displays the installed Nmap version.

### Expected Output
```text
Nmap version ...
```

The version number may differ depending on the installed package.

## Step 7: Display Nmap Help

### Command
```bash
nmap --help
```

### Execution
Displays available Nmap commands, options, and scanning techniques.

### Explanation
This command helps understand the different options supported by Nmap.

## Step 8: Scan the Localhost

### Command
```bash
nmap localhost
```

### Execution
Scans the local Ubuntu machine for commonly scanned TCP ports.

### Explanation
- `localhost` refers to the current computer.
- Nmap checks the selected ports and reports their states.

### Expected Output
```text
Starting Nmap ...
Nmap scan report for localhost
Host is up.
PORT     STATE    SERVICE
...
Nmap done
```

Actual port results may vary depending on the services running on the system.

## Step 9: Perform Host Discovery

### Command
```bash
nmap -sn 127.0.0.1
```

### Execution
Checks whether the local host is reachable without performing a port scan.

### Explanation
- `-sn` performs host discovery only.
- `127.0.0.1` is the loopback IP address of the local machine.

### Expected Output
```text
Nmap scan report for localhost
Host is up.
```

## Step 10: Scan a Specific Port

### Command
```bash
nmap -p 80 scanme.nmap.org
```

### Execution
Checks port 80 on Nmap's authorized testing server.

### Explanation
- `-p` specifies the port to scan.
- `80` is commonly used for HTTP communication.
- `scanme.nmap.org` is a host provided by the Nmap project for testing.

### Expected Output
Nmap displays the target's status and the state of port 80, if it can determine it.

## Step 11: Scan Multiple Ports

### Command
```bash
nmap -p 22,80,443 scanme.nmap.org
```

### Execution
Scans ports 22, 80, and 443.

### Explanation
- `22` – commonly used for SSH.
- `80` – commonly used for HTTP.
- `443` – commonly used for HTTPS.

### Expected Output
Nmap displays the state and commonly associated service for each scanned port.

## Step 12: Scan a Range of Ports

### Command
```bash
nmap -p 1-100 scanme.nmap.org
```

### Execution
Scans TCP ports from 1 to 100.

### Explanation
The `-p 1-100` option specifies a range of ports instead of scanning only one port.

### Expected Output
Nmap displays the ports it identifies as open, closed, or filtered.

## Step 13: Perform Service Version Detection

### Command
```bash
nmap -sV scanme.nmap.org
```

### Execution
Attempts to identify services and their versions on detected open ports.

### Explanation
- `-sV` enables service and version detection.
- Nmap sends additional probes to identify the services running on open ports.

### Expected Output
The output may include:
- Port number
- Port state
- Service name
- Detected service version, if available

## Step 14: Perform Operating System Detection

### Command
```bash
sudo nmap -O 127.0.0.1
```

### Execution
Attempts to identify the operating system of the local machine.

### Explanation
- `sudo` provides the privileges required for this scan.
- `-O` enables operating system detection.
- `127.0.0.1` specifies the local machine.

### Expected Output
Nmap may display an operating system guess or report that it could not identify the operating system.

## Step 15: Create a Reports Folder

### Command
```bash
mkdir -p Reports
```

### Execution
Creates a directory to store Nmap scan results.

### Explanation
The `Reports` directory keeps scan output organized for documentation and later analysis.

## Step 16: Save a Basic Scan Result

### Command
```bash
nmap scanme.nmap.org -oN Reports/basic-scan.txt
```

### Execution
Performs a basic scan and saves the output in a text file.

### Explanation
- `-oN` saves output in normal readable format.
- `Reports/basic-scan.txt` is the destination file.

## Step 17: Save Service Detection Results

### Command
```bash
nmap -sV scanme.nmap.org -oN Reports/service-scan.txt
```

### Execution
Performs service version detection and saves the result.

### Explanation
The output is stored in `service-scan.txt` for future reference.

## Step 18: Save Scan Results in XML Format

### Command
```bash
nmap scanme.nmap.org -oX Reports/scan-results.xml
```

### Execution
Saves the scan results in XML format.

### Explanation
- `-oX` exports the scan output as XML.
- XML output can be used by other tools for processing and analysis.

## Step 19: Verify Report Files

### Command
```bash
ls -l Reports
```

### Execution
Displays the files created inside the Reports directory.

### Expected Output
```text
basic-scan.txt
service-scan.txt
scan-results.xml
```

The files appear only after their corresponding scan commands complete successfully.

## Step 20: View the Saved Scan Results

### Command
```bash
cat Reports/basic-scan.txt
```

### Execution
Displays the saved basic scan report in the terminal.

### Command
```bash
cat Reports/service-scan.txt
```

### Execution
Displays the saved service detection report.

### Command
```bash
cat Reports/scan-results.xml
```

### Execution
Displays the XML scan results.

## Step 21: Verify the Final Folder Structure

### Command
```bash
find . -maxdepth 2 -type f
```

### Execution
Lists the files created inside the Practical-04 folder and its Reports directory.

### Expected Structure
```text
Practical-04/
├── Reports/
│   ├── basic-scan.txt
│   ├── service-scan.txt
│   └── scan-results.xml
└── Nmap-Active-Reconnaissance-Notes.md
```

## Step 22: Save the Practical Notes

### Command
```bash
nano Nmap-Active-Reconnaissance-Notes.md
```

### Execution
Opens the Nano text editor to create or edit the practical notes.

Paste the practical execution notes into the file.

### Save and Exit
- Press `Ctrl + O` to save.
- Press `Enter` to confirm.
- Press `Ctrl + X` to exit.

## Conclusion

In this practical, Nmap was installed and used for active network reconnaissance. The execution covered host discovery, port scanning, service version detection, operating system detection, and saving scan results in text and XML formats.

**Security Note:** Perform scans only on systems you own or have explicit permission to test. Use `scanme.nmap.org` as the authorized practice target.

