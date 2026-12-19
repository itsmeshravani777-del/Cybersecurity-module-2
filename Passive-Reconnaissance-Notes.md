MODULE 02: LINUX, SECURITY TOOLS & RECONNAISSANCE
PRACTICAL 03: PASSIVE RECONNAISSANCE – WHOIS AND DNS ENUMERATION
1. AIM
To understand and perform passive reconnaissance using Linux command-line tools such as WHOIS, NSLOOKUP, DIG and HOST. The objective is to collect, examine, interpret and document publicly available domain registration and DNS information. This practical also explains how the collected information can support the initial stages of an authorized cybersecurity assessment.
2. INTRODUCTION
Reconnaissance is one of the first phases of cybersecurity assessment and ethical hacking. Before assessing the security of a system, a security professional needs to understand the target's publicly visible digital footprint. This initial information-gathering stage is known as reconnaissance.

Reconnaissance helps an analyst learn about a domain, its registration details, DNS records, associated IP addresses, name servers and mail infrastructure. The information collected can help build an initial picture of how a domain is configured and which publicly visible services or systems may be associated with it.
2.1 Passive Reconnaissance
Passive reconnaissance is the process of collecting information from publicly available sources without directly scanning, probing or testing the target's systems and services.

In this practical, WHOIS and DNS lookup utilities are used to request information that is publicly available through domain registration databases and DNS infrastructure. These commands do not attempt to log in to a target, exploit a vulnerability or access private data.

Passive reconnaissance is useful because it allows security professionals to understand a target's public information before deciding whether any further, authorized assessment is required.
2.2 Information Collected During Passive Reconnaissance
The main information that may be collected includes:
- Domain registration details: Information about the registration of a domain name.
- Domain registrar: The organization through which the domain was registered.
- Creation and expiry dates: Dates that indicate when the domain was registered and when its current registration period may expire.
- Domain status: Status codes that describe the domain's registration or transfer state.
- IP addresses: IPv4 or IPv6 addresses returned for a domain.
- DNS name servers: Servers responsible for providing authoritative DNS information for a domain.
- Mail exchange servers: Servers designated to receive email for a domain.
- DNS text records: Public text-based information, which may include email-security policies or domain-verification values.
- DNS zone information: Technical information about the domain's DNS zone.
Not every field is always visible. Registration privacy services, registry policies, DNS configuration and the domain owner's settings can affect the information returned.
2.3 Demonstration Domain
For this practical, example.com is used as the demonstration domain. It is a reserved example domain intended for documentation and learning. Replace it only with a domain that you own or are explicitly authorized to examine.

Important: DNS answers and registration information can change over time. Your terminal output may therefore differ from another person's output or from screenshots in a guide.
3. TOOLS USED
3.1 WHOIS
WHOIS is a command-line domain lookup utility used to retrieve publicly available domain registration information from a WHOIS service.

It may provide:
- Domain name being queried.
- Registrar name and registrar contact information.
- Domain creation or registration date.
- Domain expiry date.
- Last-updated date.
- Domain status codes.
- Name server information.
- Registrant or administrative information, when it is publicly available.
How it works: When a WHOIS query is submitted, the utility contacts an appropriate WHOIS server and requests registration information for the specified domain. The returned information depends on the registry, registrar and privacy settings.

Security importance: WHOIS can help an analyst understand when a domain was registered, which registrar manages it and which name servers are associated with it. This information can be useful during domain investigations and authorized security assessments.

Limitations: Some ownership details may be hidden by privacy protection. WHOIS output may also be incomplete or formatted differently across registries. Modern registration lookup services may use RDAP (Registration Data Access Protocol), which is a structured alternative to the traditional WHOIS protocol.
3.2 NSLOOKUP
NSLOOKUP (Name Server Lookup) is a command-line utility used to query the Domain Name System (DNS). It can retrieve information that connects domain names with IP addresses and other DNS records.

It can be used to identify:
- IPv4 address records (A).
- IPv6 address records (AAAA).
- Mail exchange records (MX).
- Name server records (NS).
- Other supported DNS record types.
How it works: NSLOOKUP sends a DNS query to a configured DNS resolver or to a DNS server specified by the user. The resolver returns the information available for the requested name and record type.

Security importance: NSLOOKUP helps analysts understand how a domain is connected to DNS infrastructure. It can reveal publicly returned IP addresses, mail servers and name servers.
3.3 DIG
DIG stands for Domain Information Groper. It is a command-line DNS lookup utility that provides detailed information about DNS queries and responses.

It can retrieve:
- A records.
- AAAA records.
- MX records.
- NS records.
- TXT records.
- SOA records.
- PTR records through reverse lookup.
- DNSSEC-related information when requested.
How it works: DIG sends a DNS query and displays the question, answer and other available response sections. It also displays technical details such as the response status, query time and responding DNS server.

Security importance: DIG is useful for inspecting DNS configuration in detail. It helps analysts understand what information a DNS server returns and whether the expected records are present.
3.4 HOST
HOST is a command-line DNS lookup utility used to retrieve IP addresses and DNS record information for a domain or IP address.

It provides a simpler output than DIG and is useful for quick checks.

It can be used to:
- Find the IP address associated with a domain.
- Retrieve MX records.
- Retrieve NS records.
- Retrieve TXT records.
- Perform reverse DNS lookups.
Security importance: HOST offers a quick way to check publicly available DNS information. It is especially useful when a detailed DIG response is not required.
3.5 Comparison of the Tools
Tool	Main purpose	Typical use
WHOIS	Domain registration lookup	Registrar, registration dates and domain status
NSLOOKUP	DNS query utility	Quick DNS queries for different record types
DIG	Detailed DNS query utility	Inspecting DNS answers and response sections
HOST	Simple DNS lookup utility	Quickly checking addresses and common DNS records


4. DNS RECORD TYPES
The Domain Name System (DNS) translates human-readable domain names into information that computers use to locate internet services. DNS stores different types of records, and each record has a specific purpose.
4.1 A Record
An A (Address) record maps a domain name or hostname to an IPv4 address.

Example purpose: When a user requests a domain, an A record can provide the IPv4 address associated with that name.

Security relevance: It helps an analyst identify the IPv4 address publicly associated with a domain at the time of the query.
4.2 AAAA Record
An AAAA record maps a domain name or hostname to an IPv6 address.

IPv6 is the newer internet addressing system and provides a much larger address space than IPv4.

Security relevance: Checking AAAA records helps determine whether a domain also publishes an IPv6 address. Looking only at A records may leave out publicly configured IPv6 information.
4.3 MX Record
An MX (Mail Exchange) record identifies the mail servers responsible for receiving email for a domain.

MX records normally include a preference value. A lower preference number indicates a higher-priority mail server when multiple MX records are configured.

Security relevance: MX records help analysts understand which mail infrastructure is publicly associated with a domain. They may also support a review of email-security configuration.
4.4 NS Record
An NS (Name Server) record identifies the name servers responsible for a domain's DNS information.

These servers provide authoritative DNS answers for the relevant zone.

Security relevance: NS records help identify the DNS providers or name-server infrastructure used by a domain.
4.5 TXT Record
A TXT (Text) record stores text-based information associated with a domain.

TXT records may contain:
- SPF information used in email-sender authorization.
- Domain ownership verification values.
- Other service or configuration information.
Security relevance: TXT records may help analysts understand publicly published domain and email-security configuration. The presence of a TXT record alone does not prove that a policy is correctly configured.
4.6 SOA Record
SOA stands for Start of Authority. An SOA record contains administrative and timing information about a DNS zone.

It commonly includes:
- Primary name server for the zone.
- Responsible-party information in DNS format.
- Serial number of the zone data.
- Refresh interval.
- Retry interval.
- Expiry interval.
- Minimum or negative-caching time value.
Security relevance: SOA information helps analysts understand basic DNS zone administration and update-related parameters.
4.7 PTR Record
A PTR (Pointer) record is used for reverse DNS lookup. It maps an IP address to a hostname when a corresponding PTR record exists.

A normal forward lookup asks, “Which IP address belongs to this domain?” A reverse lookup asks, “Which hostname is associated with this IP address?”

Security relevance: Reverse DNS can provide additional context about an IP address. However, a PTR record may be missing, and the returned hostname should not automatically be treated as proof of ownership.
5. COMMANDS USED AND THEIR EXPLANATIONS
Note: Run the commands in the Ubuntu terminal one at a time. Commands are shown in code format so they can be copied. Commands that contain example.com use the demonstration domain.
5.1 pwd – Display Current Working Directory
Command:
pwd
Purpose: Displays the full path of the directory in which the terminal is currently working.

Explanation:
- pwd means Print Working Directory.
- Linux commands that create or save files normally use the current directory unless a different path is provided.
- Running pwd before starting helps confirm where practical files will be stored.
What to observe: The terminal displays a path such as /home/username. The actual username and path will depend on your Ubuntu setup.
5.2 cd – Change Directory
Command:
cd ~/Cybersecurity/Reconnaissance
Purpose: Moves the terminal from the current directory into the Reconnaissance directory.

Explanation:
- cd means Change Directory.
- ~ represents the current user's home directory.
- /Cybersecurity/Reconnaissance identifies the folders to enter below the home directory.
- The command assumes that the directory already exists.
Useful related commands:
cd ..
cd ~
- cd .. moves one directory level upward.
- cd ~ returns to the user's home directory.
What to observe: The prompt may show the new directory name. Use pwd to confirm the exact location.
5.3 mkdir – Create a Directory
Command:
mkdir -p Passive-Recon
Purpose: Creates a directory named Passive-Recon for storing the files generated during this practical.

Explanation:
- mkdir means Make Directory.
- Passive-Recon is the name of the new directory.
- -p creates missing parent directories when necessary and does not report an error if the requested directory already exists.
Why it is useful: Keeping practical output in a separate directory makes it easier to organize, locate and upload the notes and result files later.

What to observe: The command normally produces no output when it succeeds. Use ls to confirm that the directory exists.
5.4 cd – Enter the Practical Directory
Command:
cd Passive-Recon
Purpose: Moves into the newly created directory.

Explanation: After entering this directory, files saved using names such as whois-results.txt or dns-a-record.txt will be created here.

Verification command:
pwd
The displayed path should end in /Passive-Recon.
5.5 apt update – Refresh Package Information
Command:
sudo apt update
Purpose: Refreshes the package information available from the software repositories configured on Ubuntu.

Explanation:
- apt is Ubuntu's package-management command-line tool.
- update downloads the latest package lists and information about available software versions.
- sudo runs the command with administrator privileges because updating system package information requires elevated permission.
- Ubuntu may ask for your account password. While typing a password in the terminal, characters may not appear; this is normal.
Important distinction: apt update refreshes package lists. It does not itself install or upgrade all software packages.
5.6 apt install – Install WHOIS and DNS Utilities
Command:
sudo apt install whois dnsutils -y
Purpose: Installs the tools required for the practical.

Explanation:
- sudo runs the installation with administrator privileges.
- apt install tells Ubuntu to install the requested packages.
- whois provides the WHOIS lookup utility.
- dnsutils provides DNS tools such as dig and nslookup on Ubuntu versions where this package name is used.
- -y automatically answers yes to package-manager confirmation prompts.
Why installation is required: A command cannot be used if its corresponding utility is not installed. Installing the packages prepares the Ubuntu environment for the practical.

Verification commands:
whois --version
dig -v
nslookup -version
Some utilities may display version information or usage information differently. If a command is not recognized, check the installation output and package availability for your Ubuntu version.
5.7 WHOIS Lookup – Retrieve Domain Registration Information
Command:
whois example.com
Purpose: Requests publicly available registration information for example.com.

Explanation:
- whois starts the domain registration lookup utility.
- example.com is the domain being investigated.
- The utility contacts a WHOIS service and displays the response it receives.
Information to look for:
- Registrar name.
- Domain creation date.
- Domain expiry date.
- Last-updated date.
- Domain status.
- Name server entries.
What to observe: The output may contain several lines of registration data. Some fields may be missing or hidden because of privacy settings or registry policies.
5.8 Save WHOIS Output – Store Results in a File
Command:
whois example.com > whois-results.txt
Purpose: Saves the WHOIS response in a text file instead of displaying the full response only in the terminal.

Explanation:
- > is the output-redirection operator.
- whois example.com performs the lookup.
- whois-results.txt is the file that receives the command's standard output.
- If a file with the same name already exists, > overwrites its previous contents.
Why it is useful: Saving output allows the analyst to review, compare and document information later without repeating the lookup.

Important: Redirection with > captures standard output. Error messages may still appear in the terminal.
5.9 cat – Display Saved WHOIS Results
Command:
cat whois-results.txt
Purpose: Displays the contents of the saved WHOIS results file.

Explanation:
- cat is commonly used to display or combine file contents.
- whois-results.txt is the file being read.
- This command does not modify the file.
What to observe: The WHOIS information saved in the previous step should appear in the terminal.
5.10 grep – Search for Registrar Information
Command:
grep -i "registrar" whois-results.txt
Purpose: Searches the saved WHOIS file for lines containing the word registrar.

Explanation:
- grep searches text for a matching pattern.
- -i makes the search case-insensitive, so it can match Registrar, REGISTRAR or registrar.
- "registrar" is the search term.
- whois-results.txt is the file being searched.
Why it is useful: WHOIS output can be lengthy. grep helps locate specific information without reading every line manually.

Additional examples:
grep -i "creation" whois-results.txt
grep -i "expiry" whois-results.txt
grep -i "name server" whois-results.txt
These commands search for lines related to creation dates, expiry information and name servers. The exact field wording may differ between WHOIS services.
5.11 NSLOOKUP – Perform a Basic DNS Lookup
Command:
nslookup example.com
Purpose: Queries DNS for information about the specified domain.

Explanation:
- nslookup starts the DNS lookup utility.
- example.com is the domain being queried.
- The command normally uses the DNS resolver configured for the Ubuntu environment.
What to observe:
- The DNS server used to answer the query.
- The domain name being queried.
- The IP address or addresses returned, if available.
Security relevance: This provides an initial view of the IP address information publicly returned for the domain.
5.12 NSLOOKUP A Record – Retrieve IPv4 Information
Command:
nslookup -type=A example.com
Purpose: Requests the A record for the domain.

Explanation:
- -type=A specifies that the query should request an A record.
- An A record contains IPv4 address information.
- The result may contain one or more IPv4 addresses, depending on the domain's DNS configuration.
What to observe: Look for the returned IPv4 address or addresses.
5.13 NSLOOKUP MX Record – Identify Mail Servers
Command:
nslookup -type=MX example.com
Purpose: Requests the MX records associated with the domain.

Explanation:
- -type=MX specifies a mail exchange record query.
- MX records identify the mail servers responsible for receiving email for the domain.
- If multiple records are returned, their preference values indicate their relative priority.
What to observe: Look for the mail server hostnames and their preference values.
5.14 NSLOOKUP NS Record – Identify Name Servers
Command:
nslookup -type=NS example.com
Purpose: Requests the NS records associated with the domain.

Explanation:
- -type=NS specifies a name-server record query.
- The response may list the authoritative name servers for the domain.
What to observe: Record the returned name-server hostnames. These indicate which servers are listed for DNS authority.
5.15 DIG – Perform a Basic Detailed DNS Lookup
Command:
dig example.com
Purpose: Performs a DNS query and displays detailed information about the request and response.

Explanation: DIG normally requests an A record when no record type is specified. It displays more technical detail than a basic HOST lookup.

Important output sections:
- HEADER: Displays response details, including the DNS status.
- QUESTION SECTION: Shows the name and record type requested.
- ANSWER SECTION: Shows the answer returned, if one is available.
- AUTHORITY SECTION: May show information about the authoritative zone or servers.
- ADDITIONAL SECTION: May contain extra information relevant to the response.
- Query time: Shows how long the DNS query took.
- SERVER: Identifies the DNS server that responded.
- WHEN: Shows the time at which the query was performed.
- MSG SIZE: Shows the DNS message size.
What to observe: Check whether the query completed successfully, whether an answer was returned and which DNS server responded.
5.16 DIG A Record – Retrieve IPv4 Address
Command:
dig example.com A
Purpose: Requests the A record for example.com.

Explanation:
- dig performs the DNS query.
- example.com is the domain name.
- A specifies the IPv4 address record type.
What to observe: The ANSWER SECTION may display the domain name, record type, time-to-live (TTL) value and IPv4 address.
5.17 DIG AAAA Record – Retrieve IPv6 Address
Command:
dig example.com AAAA
Purpose: Requests the AAAA record for the domain.

Explanation: The AAAA record type is used for IPv6 address information. The response may contain an IPv6 address, or it may contain no answer if the domain does not publish an AAAA record for the queried name.

What to observe: Check the ANSWER SECTION for an IPv6 address. An empty answer does not necessarily mean that the domain is unavailable; it may simply mean that no matching AAAA record was returned.
5.18 DIG MX Record – Retrieve Mail Exchange Information
Command:
dig example.com MX
Purpose: Requests the MX records for the domain.

Explanation: The query asks DNS for the mail server hostnames responsible for receiving email for the domain.

What to observe: Look for the preference number and mail server hostname in the ANSWER SECTION. A lower preference number represents a higher-priority MX destination.
5.19 DIG NS Record – Retrieve Name Server Information
Command:
dig example.com NS
Purpose: Requests the NS records for the domain.

Explanation: The query identifies the name servers listed for the domain's DNS zone.

What to observe: Check the ANSWER SECTION for name-server hostnames. These entries help describe the domain's DNS infrastructure.
5.20 DIG TXT Record – Retrieve Text-Based DNS Information
Command:
dig example.com TXT
Purpose: Requests TXT records associated with the domain.

Explanation: TXT records store public text values. These may include SPF-related information, domain-verification values and other service configuration data.

What to observe: Review the returned text values. If an SPF value is present, it commonly begins with v=spf1. Do not assume that the presence of a TXT record alone means the domain's email configuration is secure.
5.21 DIG SOA Record – Retrieve DNS Zone Information
Command:
dig example.com SOA
Purpose: Requests the Start of Authority record for the DNS zone.

Explanation: The SOA record contains administrative and timing information used in DNS zone management.

What to observe: The response may include the primary name server, responsible-party field, serial number, refresh, retry, expiry and minimum values.
5.22 DIG Short Output – Display a Simplified Result
Command:
dig +short example.com
Purpose: Displays a shorter DNS response, commonly showing only the returned address value for the default A query.

Explanation:
- +short tells DIG to use a simplified output format.
- It removes most of the detailed sections displayed by a normal DIG query.
Why it is useful: It is convenient when the analyst only needs the returned address and does not need to inspect the complete DNS response.
5.23 Reverse DNS Lookup – Find a Hostname from an IP Address
Command:
dig -x IP_ADDRESS
Purpose: Performs a reverse DNS query for an IP address.

Explanation:
- -x tells DIG to perform a reverse lookup.
- IP_ADDRESS is a placeholder and must be replaced with an actual IP address obtained from a previous lookup.
- The query checks whether a PTR record is available for that address.
Example format:
dig -x 93.184.216.34
The address above is only an example of command syntax; use the address returned by your own lookup when carrying out the practical.

What to observe: If a PTR record exists, the response may show a hostname. If no PTR record is configured, a matching hostname may not be returned.
5.24 HOST – Perform a Basic Domain Lookup
Command:
host example.com
Purpose: Retrieves DNS information for the specified domain using the HOST utility.

Explanation: HOST performs a straightforward DNS lookup and normally displays the address information returned for the domain.

What to observe: Check the hostname and any returned IP address information.
5.25 HOST MX Lookup – Retrieve Mail Server Records
Command:
host -t MX example.com
Purpose: Retrieves the MX records associated with the domain.

Explanation:
- host starts the HOST utility.
- -t MX specifies that the query should request MX records.
- example.com is the domain being examined.
What to observe: Note the mail server hostnames and any preference values returned.
5.26 HOST NS Lookup – Retrieve Name Server Records
Command:
host -t NS example.com
Purpose: Retrieves the NS records for the domain.

Explanation: The -t NS option requests name-server information rather than the default address lookup.

What to observe: Note the name-server hostnames returned by DNS.
5.27 HOST TXT Lookup – Retrieve Text Records
Command:
host -t TXT example.com
Purpose: Requests TXT records associated with the domain.

Explanation: The -t TXT option tells HOST to query text records. The response may contain domain-verification or email-related configuration values.

What to observe: Review the text returned and identify any recognizable configuration values without assuming that they are correct or secure.
5.28 DNSSEC Information – Request DNSSEC-Related Data
Command:
dig +dnssec example.com
Purpose: Requests DNSSEC-related information in the DNS response.

Explanation:
- +dnssec sets the DNSSEC OK (DO) bit in the query, asking the responding DNS infrastructure to include DNSSEC-related records when available.
- DNSSEC (Domain Name System Security Extensions) uses digital signatures to help authenticate DNS data and protect against certain forms of DNS data manipulation.
- This option requests DNSSEC-related data; it does not, by itself, prove that the complete DNSSEC validation process succeeded.
What to observe: Look for DNSSEC-related records such as RRSIG when they are returned. The exact output depends on the domain and DNS resolver.
5.29 DNS Resolver Configuration – Inspect the Configured Resolver
Command:
cat /etc/resolv.conf
Purpose: Displays the resolver configuration file used by the Linux environment.

Explanation:
- cat displays the file contents.
- /etc/resolv.conf is a standard location for DNS resolver configuration.
- A nameserver entry indicates a DNS server address that applications may use for name resolution.
- Other entries may specify search domains or resolver options.
What to observe: Identify any nameserver entries. On systems using NetworkManager or systemd-resolved, this file may be generated or linked to another configuration, so its contents can vary.
5.30 Save DNS Results – Store Query Output in Separate Files
Commands:
dig example.com A > dns-a-record.txt
dig example.com MX > dns-mx-record.txt
dig example.com NS > dns-ns-record.txt
dig example.com TXT > dns-txt-record.txt
Purpose: Saves the output of different DNS queries into separate text files.

Explanation:
- Each dig command requests a different DNS record type.
- > redirects the command's standard output to a file.
- Each filename describes the type of DNS information stored.
- If a file already exists with the same name, > replaces its previous contents.
Why separate files are useful: Keeping A, MX, NS and TXT results separately makes it easier to review each record type, compare results and include evidence in practical documentation.

Optional: To add new output to the end of an existing file instead of replacing it, use >>:
dig example.com A >> dns-a-record.txt
5.31 ls -lh – Verify Saved Files
Command:
ls -lh
Purpose: Lists the files and directories in the current directory using a detailed, human-readable format.

Explanation:
- ls lists directory contents.
- -l displays a long listing, including permissions, owner, group, size and modification time.
- -h displays file sizes in a human-readable form such as KB or MB.
What to observe: Confirm that the WHOIS and DNS result files are present and that their sizes are not unexpectedly zero.
5.32 less – Read Long Output One Screen at a Time (Optional)
Command:
less whois-results.txt
Purpose: Opens a text file in a viewer that allows long output to be read one screen at a time.

Explanation: This is useful when WHOIS output contains many lines. Use the arrow keys or Page Up/Page Down to move through the file. Press q to exit the viewer.
5.33 wc -l – Count Lines in a Result File (Optional)
Command:
wc -l whois-results.txt
Purpose: Counts the number of lines in the specified file.

Explanation:
- wc means Word Count.
- -l tells it to count lines.
- The filename identifies the file to examine.
Why it is useful: It provides a quick indication of how much text was saved. A line count does not indicate whether the information is correct or complete.
6. PRACTICAL PROCEDURE
Follow these steps in order:
1. Open the Ubuntu terminal.
2. Run pwd to identify the current working directory.
3. Navigate to the Cybersecurity/Reconnaissance directory using cd.
4. Create the Passive-Recon directory using mkdir -p Passive-Recon.
5. Enter the practical directory using cd Passive-Recon.
6. Run pwd again to confirm that the terminal is inside the correct directory.
7. Refresh Ubuntu's package information using sudo apt update.
8. Install the WHOIS and DNS utilities using sudo apt install whois dnsutils -y.
9. Verify that the utilities are available.
10. Perform a WHOIS lookup on example.com.
11. Examine the registrar, registration dates, domain status and name-server information returned.
12. Save the WHOIS output using whois example.com > whois-results.txt.
13. Display the saved output using cat whois-results.txt or less whois-results.txt.
14. Use grep -i to search for registrar and other relevant fields.
15. Perform a basic DNS lookup using nslookup example.com.
16. Retrieve the A record using nslookup -type=A example.com.
17. Retrieve the MX record using nslookup -type=MX example.com.
18. Retrieve the NS record using nslookup -type=NS example.com.
19. Perform a detailed DNS lookup using dig example.com.
20. Retrieve the A and AAAA records using DIG.
21. Retrieve the MX and NS records using DIG.
22. Retrieve TXT and SOA records using DIG.
23. Use dig +short example.com to view simplified output.
24. Select an IP address returned by your lookup and perform a reverse lookup using dig -x IP_ADDRESS.
25. Use HOST to perform a basic domain lookup.
26. Retrieve MX, NS and TXT records using HOST.
27. Request DNSSEC-related information using dig +dnssec example.com.
28. Inspect the DNS resolver configuration using cat /etc/resolv.conf.
29. Save important DNS query results into separate text files using output redirection.
30. Run ls -lh to verify the saved files.
31. Review the files and confirm that the collected information is documented.
7. OBSERVATIONS
During the practical, record the actual output returned by your Ubuntu system. The following points describe the types of observations that can be made; they are not fixed output values.
- WHOIS was used to request publicly available domain registration information.
- The registrar and registration-related fields could be examined when they were included in the response.
- Some registrant information may be hidden or unavailable because of privacy protection or registry policies.
- NSLOOKUP was used to retrieve DNS information associated with the demonstration domain.
- A records were used to identify IPv4 address information returned by DNS.
- AAAA records were queried to check for IPv6 address information.
- MX records were used to identify mail server hostnames and preference values.
- NS records were used to identify the name servers listed for the domain.
- TXT records were queried to inspect publicly available text-based DNS information.
- SOA records were queried to examine DNS zone administration and timing information.
- Reverse DNS lookup was used to check whether a PTR record mapped an IP address to a hostname.
- DIG displayed detailed DNS response sections and query metadata.
- HOST provided a simpler way to check common DNS information.
- DNSSEC-related information was requested using the +dnssec option.
- The DNS resolver configuration was inspected through /etc/resolv.conf.
- Selected DNS query results were redirected into text files for documentation.
- The saved files were checked using ls -lh.
Observation note: Actual results may vary depending on current DNS records, the resolver being used, network connectivity, registry responses and changes made by the domain owner. Record the output you actually receive rather than copying example values from another system.
8. DIFFERENCE BETWEEN PASSIVE AND ACTIVE RECONNAISSANCE
8.1 Passive Reconnaissance
Passive reconnaissance collects information from publicly available sources without directly scanning or testing the target's systems and services.

Examples:
- WHOIS domain registration lookup.
- Queries for publicly available DNS records.
- Public domain registration research.
- Reviewing publicly available websites and documentation.
- Examining other information published openly by an organization.
Main characteristic: The activity focuses on information already made available through public sources. DNS queries still generate requests to DNS infrastructure, but they are not the same as port scanning or direct service testing.
8.2 Active Reconnaissance
Active reconnaissance involves directly interacting with target systems or network services to discover additional information.

Examples:
- Port scanning.
- Network scanning.
- Service enumeration.
- Direct host discovery.
- Sending probes to target systems.
Main characteristic: The analyst actively sends traffic to target systems or services to learn how they respond. This activity may be logged or detected by security monitoring systems and must only be performed with appropriate authorization.
8.3 Key Differences
Passive reconnaissance	Active reconnaissance
Uses publicly available information and indirect sources.	Directly interacts with target systems or services.
Generally avoids probing the target's services.	Sends probes or requests to target systems.
Examples include WHOIS and public DNS research.	Examples include port scanning and service enumeration.
Often has a lower chance of being noticed by the target system.	More likely to be recorded by monitoring systems.
Useful for initial information gathering.	Useful for authorized technical discovery and validation.


9. CYBERSECURITY IMPORTANCE
Passive reconnaissance is important because it helps security professionals understand the publicly exposed information associated with a domain before conducting further authorized security work.

It can help identify:
- Domain registration information: Helps establish which registrar manages a domain and what registration details are publicly visible.
- Public IP address information: Shows the IP addresses returned by DNS for a domain.
- DNS infrastructure: Identifies name servers associated with the domain.
- Mail server configuration: Shows which mail servers are listed in MX records.
- Public DNS records: Provides insight into address, text and zone-related information.
- Potential information exposure: Helps an organization review what technical details are visible publicly.
- Initial investigation context: Provides background information that can guide later authorized assessment activities.
Security professionals use this information during the initial stages of authorized security assessments. Public information should be interpreted carefully: a DNS record does not, by itself, prove that a service is active, vulnerable or owned by a particular organization.
10. SECURITY PRECAUTIONS
- Perform reconnaissance only for authorized educational, research or security purposes.
- Use reserved example domains or domains for which permission has been granted.
- Do not attempt unauthorized access to systems discovered during information gathering.
- Do not use collected information to harass, impersonate or target domain owners or users.
- Avoid collecting unnecessary personal or sensitive information.
- Store collected results responsibly and share them only with authorized people.
- Remember that publicly available information should still be handled responsibly.
- DNS queries generate requests to DNS infrastructure, even when they are used for passive information gathering.
- Do not interpret an IP address or hostname as proof that a system is vulnerable.
- Do not proceed to port scanning, exploitation or other active testing without explicit authorization.
11. RESULT
Passive reconnaissance was performed using the WHOIS, NSLOOKUP, DIG and HOST utilities in the Ubuntu Linux environment.

Publicly available domain registration information was requested and examined using WHOIS. DNS information was queried using NSLOOKUP, DIG and HOST, including A, AAAA, MX, NS, TXT and SOA record types. A reverse DNS query and a DNSSEC-related query were also demonstrated.

Selected WHOIS and DNS query outputs were saved into text files and checked using Linux file-listing commands. The actual information returned depended on the domain's current public records and the DNS services used.
12. CONCLUSION
This practical provided an understanding of passive reconnaissance and its importance in cybersecurity. It demonstrated how publicly available domain registration and DNS information can be collected, examined and documented using Linux command-line utilities.

The use of WHOIS helped explain domain registration information, while NSLOOKUP, DIG and HOST demonstrated how different DNS records can be queried. The practical also introduced output redirection, text searching and file verification, which are useful Linux skills for organizing investigation results.

Overall, the practical established a foundation for further reconnaissance activities and helped distinguish passive information gathering from active reconnaissance. These skills are useful during the initial stages of an authorized cybersecurity assessment.

----------------------------------------------------------------------------------------------

# Practical 03: Passive Reconnaissance – Step-by-Step Execution

## Step 1: Open Ubuntu Terminal

Open the Ubuntu terminal and check the current user.

```bash
whoami
```

**Explanation:**
- `whoami` displays the currently logged-in Linux username.
- It confirms which account is executing the commands.

## Step 2: Navigate to the Cybersecurity Repository

```bash
cd ~/Cybersecurity
```

**Explanation:**
- `cd` changes the current directory.
- `~` represents the home directory.
- `Cybersecurity` is the project repository folder.

Verify the current location:

```bash
pwd
```

**Expected Output:**

```text
/home/shravani/Cybersecurity
```

## Step 3: Create the Passive Reconnaissance Directory

```bash
mkdir -p Reconnaissance/Passive-Recon
```

**Explanation:**
- `mkdir` creates directories.
- `-p` creates parent directories if they do not exist.
- `Reconnaissance/Passive-Recon` defines the directory structure.

Enter the directory:

```bash
cd Reconnaissance/Passive-Recon
```

Verify:

```bash
pwd
```

## Step 4: Update Ubuntu Package Information

```bash
sudo apt update
```

**Explanation:**
- `sudo` executes a command with administrator privileges.
- `apt` is Ubuntu's package management utility.
- `update` refreshes available package information.

## Step 5: Install WHOIS and DNS Utilities

```bash
sudo apt install whois dnsutils
```

**Explanation:**
- `whois` provides domain registration lookup functionality.
- `dnsutils` provides DNS tools such as `dig` and `nslookup`.

Verify installation:

```bash
whois --version
dig -v
nslookup -version
```

## Step 6: Perform WHOIS Lookup

```bash
whois example.com
```

**Explanation:**
- `whois` retrieves publicly available domain registration information.
- `example.com` is the domain being investigated.

Information to observe:
- Domain name.
- Registrar.
- Registration date.
- Expiration date.
- Name servers.
- Domain status.

Search for registrar information:

```bash
whois example.com | grep -i "registrar"
```

**Explanation:**
- `grep` searches for specific text.
- `-i` ignores uppercase and lowercase differences.
- `|` passes the output of WHOIS to grep.

## Step 7: Perform DNS Lookup Using nslookup

Basic DNS lookup:

```bash
nslookup example.com
```

**Explanation:**

Displays DNS resolver information and the IP addresses associated with the domain.

Find IPv4 records:

```bash
nslookup -type=A example.com
```

Find IPv6 records:

```bash
nslookup -type=AAAA example.com
```

Find mail servers:

```bash
nslookup -type=MX example.com
```

Find name servers:

```bash
nslookup -type=NS example.com
```

Find TXT records:

```bash
nslookup -type=TXT example.com
```

**Explanation:**

The `-type` option specifies which DNS record type should be queried.

## Step 8: Perform Advanced DNS Lookup Using dig

Basic DNS lookup:

```bash
dig example.com
```

**Explanation:**

Displays detailed DNS query information, including the question, answer, query status and DNS server information.

Display only the answer:

```bash
dig +short example.com
```

Retrieve IPv4 records:

```bash
dig example.com A
```

Retrieve IPv6 records:

```bash
dig example.com AAAA
```

Retrieve mail server records:

```bash
dig example.com MX
```

Retrieve name server records:

```bash
dig example.com NS
```

Retrieve TXT records:

```bash
dig example.com TXT
```

Retrieve SOA records:

```bash
dig example.com SOA
```

**Explanation:**

- `A` retrieves IPv4 information.
- `AAAA` retrieves IPv6 information.
- `MX` retrieves mail server information.
- `NS` retrieves name server information.
- `TXT` retrieves text records.
- `SOA` retrieves DNS zone administrative information.

## Step 9: Perform Reverse DNS Lookup

```bash
dig -x 8.8.8.8
```

**Explanation:**
- `-x` performs a reverse DNS lookup.
- `8.8.8.8` is the IP address being investigated.
- The command attempts to retrieve its PTR record.

## Step 10: Understand DNS Resolution Using Trace

```bash
dig +trace example.com
```

**Explanation:**

Displays the DNS resolution process through the DNS hierarchy, including root, top-level domain and authoritative name servers.

## Step 11: Perform DNS Lookup Using host

Basic lookup:

```bash
host example.com
```

Mail server lookup:

```bash
host -t MX example.com
```

Name server lookup:

```bash
host -t NS example.com
```

TXT record lookup:

```bash
host -t TXT example.com
```

Reverse lookup:

```bash
host 8.8.8.8
```

**Explanation:**

The `host` command provides a simple way to retrieve DNS information.

## Step 12: Create a Reports Directory

```bash
mkdir Reports
```

**Explanation:**

Creates a directory to store the reconnaissance results.

## Step 13: Save DNS Results

```bash
dig example.com > Reports/dns-results.txt
```

**Explanation:**
- `>` redirects command output into a file.
- `Reports/dns-results.txt` specifies the output file.

## Step 14: Save WHOIS Results

```bash
whois example.com > Reports/whois-results.txt
```

**Explanation:**

Saves the publicly available WHOIS information into a text file.

## Step 15: Save Name Server Results

```bash
dig example.com NS > Reports/nameserver-results.txt
```

**Explanation:**

Saves the DNS name server query results into a separate file.

## Step 16: Verify Saved Reports

```bash
ls -l Reports
```

**Explanation:**

Displays the files stored in the Reports directory.

Expected directory contents:

```text
dns-results.txt
whois-results.txt
nameserver-results.txt
```

Display the DNS report:

```bash
cat Reports/dns-results.txt
```

Display the WHOIS report:

```bash
cat Reports/whois-results.txt
```

## Step 17: Create a Practical Execution Summary

```bash
nano Reports/recon-summary.txt
```

Enter the following information:

```text
PRACTICAL 03: PASSIVE RECONNAISSANCE

Target Domain: example.com

Tools Used:
1. WHOIS
2. nslookup
3. dig
4. host

Activities Performed:
1. Domain registration lookup.
2. DNS information gathering.
3. IPv4 and IPv6 record lookup.
4. Mail server identification.
5. Name server identification.
6. TXT and SOA record lookup.
7. Reverse DNS lookup.
8. DNS resolution tracing.
9. Saving reconnaissance results.

Result:
Successfully performed passive reconnaissance
and collected publicly available domain and DNS information.
```

Save using `Ctrl + O`, press `Enter`, and exit using `Ctrl + X`.

## Step 18: Verify the Complete Directory Structure

```bash
tree
```

**Expected Structure:**

```text
Passive-Recon/
├── Passive-Reconnaissance-Notes.md
└── Reports/
    ├── dns-results.txt
    ├── whois-results.txt
    ├── nameserver-results.txt
    └── recon-summary.txt
```

## Step 19: Final Verification

Run:

```bash
pwd
ls -la
ls -la Reports
```

These commands verify the current location, practical notes and generated report files.

## Step 20: Practical Result

Successfully performed passive reconnaissance using WHOIS, nslookup, dig and host.

Collected domain registration and DNS information, examined different DNS record types and saved the results in text files for documentation.

## Important Precautions

1. Use authorized domains for reconnaissance.
2. DNS queries may be logged by the DNS resolver.
3. Public domain registration information may be hidden by privacy protection.
4. DNS records may change over time.
5. Do not perform unauthorized scanning or testing.
6. Verify saved reports before uploading them publicly.
