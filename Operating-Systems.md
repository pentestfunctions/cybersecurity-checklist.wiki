# 🌐 PART 2 — NETWORKING FUNDAMENTALS & INFRASTRUCTURE

---

## SECTION 1: NETWORK BASICS

### What is a Network?

A **network** is a group of connected devices that share data and resources. Networks form the foundation of modern communication systems and are essential for any cybersecurity professional to understand.

**Common devices found on networks include:**

- Computers and laptops
- Phones and mobile devices
- Servers
- Routers and switches
- Internet of Things (IoT) devices (Chromecast, cameras, smart televisions)
- Network printers

---

### What Are the Main Types of Networks?

| Acronym  | Full Name                   | Definition                                    | Real-World Example                  |
|----------|-----------------------------|-------------------------------------------------|-------------------------------------|
| **LAN**  | Local Area Network          | Small network contained within one physical location | Home or office network              |
| **WAN**  | Wide Area Network           | Large geographically distributed network       | The Internet                        |
| **WLAN** | Wireless Local Area Network | LAN connectivity provided over Wi-Fi           | Home Wi-Fi network                  |
| **MAN**  | Metropolitan Area Network   | City-scale network infrastructure              | City-wide fiber optic network       |
| **PAN**  | Personal Area Network       | Very small personal network for individual use | Bluetooth connection between phone and headphones |

---

## SECTION 2: CORE NETWORK DEVICES

### What Are the Main Network Devices and Their Functions?

| Device                    | Primary Function                                      | Typical Use Case                          |
|---------------------------|-------------------------------------------------------|-------------------------------------------|
| **Router**                | Routes packets between different networks; manages traffic flow | Home router connecting LAN to ISP connection |
| **Switch**                | Forwards data frames within a LAN using Media Access Control (MAC) addresses | Office network connecting multiple computers |
| **Firewall**              | Filters network traffic based on predefined security rules | Blocks unauthorized incoming connections on port 3389 |
| **Access Point (AP)**     | Provides wireless connectivity to devices              | Wireless router enabling Wi-Fi access      |
| **Modem**                 | Converts Internet Service Provider (ISP) signal to network format | Fiber ONT (Optical Network Terminal) or cable modem |

---

### What Is the Difference Between a Router, Switch, Modem, and Access Point?

| Device       | Primary Role                                       | Network Layer | Key Distinction                           |
|--------------|------------------------------------------------------|----------------|-------------------------------------------|
| Router       | Routes packets between networks; makes forwarding decisions | Layer 3 (Network) | Determines where packets travel between networks |
| Switch       | Forwards frames within the same network              | Layer 2 (Data Link) | Keeps traffic local; uses MAC addresses  |
| Modem        | Converts ISP signal to network-compatible format     | Layer 1/2 | Translation device between ISP and your network |
| Access Point | Extends wireless coverage; connects devices wirelessly | Layer 2 (Data Link) | Enables Wi-Fi connectivity for devices |

---

## SECTION 3: ADDRESSING & IDENTIFICATION

### What Is a Media Access Control (MAC) Address?

A **MAC address** (Media Access Control address) is a unique Layer 2 hardware identifier assigned to each network interface card (Network Interface Card).

**Key Characteristics:**

- **Format:** `00:1A:2B:3C:4D:5E` (hexadecimal notation with colons)
- **Length:** 48 bits (6 bytes)
- **Purpose:** Identifies devices on the same local network for switching and delivery
- **Scope:** Used only for communication on the Local Area Network (LAN)
- **Security Risk:** MAC addresses can be spoofed (changed) to bypass MAC filtering controls

---

### What Is an Internet Protocol (IP) Address?

An **IP address** is a logical network address that uniquely identifies a device on a network or the internet.

**IP Address Types:**

| Type     | Bit Length | Example         | Purpose                                    |
|----------|------------|-----------------|---------------------------------------------|
| **IPv4** | 32-bit     | 192.168.1.10    | Standard addressing; most widely used      |
| **IPv6** | 128-bit    | 2001:0db8::1    | Next-generation addressing; much larger address space |

**What is the difference between Public and Private IP Addresses?**

| Type           | Routable on Internet? | Definition                                    | Example Ranges                              |
|----------------|----------------------|-----------------------------------------------|---------------------------------------------|
| **Public IP**  | Yes                  | Globally routable; can be reached from internet | 8.8.8.8, 1.1.1.1                            |
| **Private IP** | No                   | Reserved for use within private networks only | 192.168.x.x, 10.x.x.x, 172.16–31.x.x       |

---

### What Are the Reserved Private IP Address Ranges?

Per RFC 1918, the following ranges are reserved for private use and are not routable on the public internet:

| Class | CIDR Notation | IP Range                              | Number of Addresses |
|-------|---------------|---------------------------------------|----------------------|
| A     | 10.0.0.0/8   | 10.0.0.0 – 10.255.255.255           | 16,777,214          |
| B     | 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255         | 1,048,574           |
| C     | 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255       | 65,534              |

**Special-Use Ranges:**

| IP Range                          | Purpose                                    |
|-----------------------------------|--------------------------------------------|
| 127.0.0.0/8                      | Loopback (localhost); used for local testing |
| 169.254.0.0/16                   | APIPA (Automatic Private IP Addressing); link-local addresses |
| 100.64.0.0/10                    | Carrier-Grade NAT (CGN) range              |
| 192.0.0.0/24                     | IETF Protocol assignments                  |
| 198.18.0.0/15                    | Network benchmark testing range            |

---

## SECTION 4: SUBNETTING & CIDR NOTATION

### What Is Subnetting?

**Subnetting** is the process of dividing a network into smaller, more manageable sub-networks (subnets). This improves network efficiency, security, and organization.

**Example:** The network `192.168.1.0/24` contains 256 individual IP addresses (192.168.1.0 through 192.168.1.255).

**Tools for Subnetting:**
- `ipcalc` – Calculate subnet ranges and host information
- `nmap` – Network discovery and enumeration
- `prips` – Print IP addresses within a given range

**Common CIDR Notation Reference:**

| CIDR | Subnet Mask      | Number of Usable Hosts | Notes                          |
|------|------------------|------------------------|--------------------------------|
| /8   | 255.0.0.0       | 16,777,214            | Entire Class A network         |
| /16  | 255.255.0.0     | 65,534                | Entire Class B network         |
| /24  | 255.255.255.0   | 254                   | Most common for small networks  |
| /25  | 255.255.255.128 | 126                   | Half of a /24                  |
| /26  | 255.255.255.192 | 62                    | Quarter of a /24               |
| /27  | 255.255.255.224 | 30                    | Eighth of a /24                |
| /28  | 255.255.255.240 | 14                    | Commonly used for small subnets |
| /29  | 255.255.255.248 | 6                     | Point-to-point links           |
| /30  | 255.255.255.252 | 2                     | Router-to-router links         |

**Command Examples:**

```bash
# List all IP addresses in a subnet range
prips 192.168.0.0/24

# List all IP addresses between two IPs
prips 10.0.0.1 10.0.0.100

# Calculate subnet information
ipcalc 192.168.1.0/24
```

---

## SECTION 5: CORE NETWORK PROTOCOLS

### What Is the Transmission Control Protocol (TCP)?

**TCP (Transmission Control Protocol)** is a connection-oriented protocol that ensures reliable, ordered delivery of data.

**Key Characteristics:**

- **Connection-Oriented:** Establishes a connection before sending data
- **Reliable Delivery:** Guarantees all data arrives intact and in order
- **Three-Way Handshake:** Uses SYN, SYN-ACK, ACK sequence to establish connection
- **Four-Way Termination:** Uses FIN, ACK, FIN, ACK sequence to close connection
- **Error Checking:** Detects and retransmits lost or corrupted packets

**TCP Flags (Control Bits):**

| Flag | Full Name  | Purpose                                         |
|------|------------|-------------------------------------------------|
| URG  | Urgent     | Marks data as urgent; urgent pointer field is significant |
| ACK  | Acknowledge | Acknowledges receipt of data; acknowledgment field is significant |
| PSH  | Push       | Requests immediate delivery of data            |
| RST  | Reset      | Abruptly terminates connection                 |
| SYN  | Synchronize | Initiates connection; synchronizes sequence numbers |
| FIN  | Finish     | Indicates no more data from sender; gracefully closes connection |

**TCP Three-Way Handshake (Connection Setup):**

```
Client → Server: SYN (sequence number = X)
Server → Client: SYN-ACK (acknowledge X+1, sequence = Y)
Client → Server: ACK (acknowledge Y+1)
```

**TCP Four-Way Termination (Connection Teardown):**

```
Client → Server: FIN (finished sending data)
Server → Client: ACK (acknowledges FIN)
Server → Client: FIN (server finished too)
Client → Server: ACK (final acknowledgment)
```

**Security Implications:**

- **SYN Flood Attack:** Attacker sends numerous SYN packets without completing the handshake, exhausting server resources
- **Man-in-the-Middle (MITM):** Attacker intercepts TCP communication to eavesdrop or modify data
- **TCP Hijacking:** Attacker takes over an established TCP connection

---

### What Is the User Datagram Protocol (UDP)?

**UDP (User Datagram Protocol)** is a connectionless protocol that prioritizes speed over reliability.

**Key Characteristics:**

- **Connectionless:** Sends data without establishing a connection
- **No Guarantee:** Packets may be lost, duplicated, or delivered out of order
- **Lower Overhead:** Faster than TCP due to minimal error checking
- **Stateless:** Each packet is independent with no session tracking
- **Simple Header:** Minimal protocol overhead

**Comparison with TCP:**

| Aspect              | TCP                        | UDP                        |
|---------------------|----------------------------|----------------------------|
| Connection          | Requires handshake         | No connection setup        |
| Reliability         | Guaranteed delivery        | Best-effort delivery       |
| Ordering            | In-order delivery          | No ordering guarantee      |
| Speed               | Slower (more overhead)     | Faster (minimal overhead)  |
| Use Cases           | Web, email, file transfer  | Video, gaming, DNS, streaming |
| Error Checking      | Extensive                  | Minimal                    |

**Common UDP Applications:**

- Domain Name System (DNS) queries
- Video and audio streaming
- Online gaming
- VoIP (Voice over IP)
- Live broadcasts

---

### What Is the Internet Control Message Protocol (ICMP)?

**ICMP (Internet Control Message Protocol)** is a network utility protocol used for diagnostics and error reporting.

**Key Uses:**

| ICMP Function      | Purpose                                              | Tool              |
|--------------------|------------------------------------------------------|-------------------|
| **Echo Request/Reply** | Tests connectivity to a remote host               | ping              |
| **Time Exceeded**  | Reports when Time To Live (TTL) reaches zero        | traceroute        |
| **Destination Unreachable** | Notifies sender that target cannot be reached | ping response     |
| **Redirect**       | Suggests a better route for packets                 | Router optimization |

**Security Implications:**

- ICMP can be used for reconnaissance (ICMP scanning)
- ICMP flooding can cause Denial of Service (DoS) attacks
- Ping sweeps discover active hosts on a network

---

## SECTION 6: NETWORK SERVICES & PROTOCOLS

### What Is the Default Gateway?

The **default gateway** is the network device (usually a router) that handles traffic destined for networks outside the local area network.

**Characteristics:**

- Acts as the exit point for traffic leaving the local subnet
- Forwards packets to remote networks
- Typically the lowest or first IP address in a subnet
- **Example:** Home router at `192.168.1.1` serves as the default gateway for computers on `192.168.1.0/24`

---

### What Is the Dynamic Host Configuration Protocol (DHCP)?

**DHCP (Dynamic Host Configuration Protocol)** automatically assigns network configuration (IP address, subnet mask, gateway, DNS servers) to devices on a network.

**DHCP Process (DORA):**

| Step    | Name         | Action                                                    |
|---------|--------------|-----------------------------------------------------------|
| D       | Discover     | Client broadcasts request for IP configuration           |
| O       | Offer        | DHCP server responds with available IP address and settings |
| R       | Request      | Client confirms it accepts the offered configuration     |
| A       | Acknowledge  | Server confirms assignment; lease period begins          |

**Key Characteristics:**

- Eliminates manual IP address configuration
- Assigns temporary IP leases with expiration times
- Automatically reclaims unused IP addresses
- Simplifies network management in large environments

---

### What Is the Domain Name System (DNS)?

**DNS (Domain Name System)** translates human-readable domain names into IP addresses, enabling internet users to access websites by name rather than memorizing numeric IP addresses.

**Key Functions:**

- **Name Resolution:** Converts `google.com` to `142.250.x.x`
- **Hierarchical Structure:** Root nameservers, Top-Level Domain (TLD) servers, authoritative nameservers
- **Recursive Queries:** Client queries resolver, which queries other servers if needed
- **Caching:** DNS responses are cached to reduce query times

**DNS Security Concerns:**

| Security Issue        | Description                                          |
|-----------------------|------------------------------------------------------|
| **DNS Spoofing**      | Attacker returns fake IP address; redirects to malicious site |
| **DNS Poisoning**     | Cache poisoning; corrupts DNS server's cached records |
| **DNS Amplification** | Attackers use DNS servers to launch amplified DDoS attacks |
| **DNSSEC (Extension)** | Adds cryptographic signatures to verify DNS responses |

---

### What Is the Address Resolution Protocol (ARP)?

**ARP (Address Resolution Protocol)** is a Layer 2 protocol that maps IP addresses to MAC addresses within a Local Area Network.

**How ARP Works:**

1. Device A wants to send data to Device B (knows IP, but not MAC)
2. Device A broadcasts ARP Request: "Who has IP 192.168.1.100?"
3. Device B responds with ARP Reply: "I have 192.168.1.100, my MAC is 00:1A:2B:3C:4D:5E"
4. Device A caches the MAC-to-IP mapping and sends data

**ARP Security Vulnerabilities:**

| Attack Type       | Description                                      | Impact                                |
|-------------------|--------------------------------------------------|---------------------------------------|
| **ARP Spoofing**  | Attacker sends false ARP replies with their MAC | Attacker becomes Man-in-the-Middle; intercepts traffic |
| **Gratuitous ARP** | Unsolicited ARP announcement; updates ARP caches | Can redirect traffic for attacks     |
| **ARP Poisoning** | Corrupts ARP cache with false entries           | Session hijacking; traffic interception |

**Mitigation Strategies:**

- Static ARP entries for critical devices
- ARP spoofing detection tools
- Implement Dynamic ARP Inspection (DAI) on switches
- Network segmentation and VLANs (Virtual Local Area Networks)

---

### What Is the Simple Mail Transfer Protocol (SMTP)?

**SMTP (Simple Mail Transfer Protocol)** is the protocol responsible for sending email messages from a client to a mail server, or between mail servers.

**Key Characteristics:**

- **Direction:** Outbound (sending only)
- **Default Port:** 25 (standard), 587 (TLS), 465 (SSL)
- **Function:** Routes mail to recipients' mail servers
- **Not for Retrieval:** SMTP does not download or retrieve emails

---

### What Is the Internet Message Access Protocol (IMAP)?

**IMAP (Internet Message Access Protocol)** allows users to retrieve and manage emails while keeping them stored on the mail server.

**Key Characteristics:**

- **Direction:** Inbound (receiving)
- **Default Port:** 143 (standard), 993 (IMAPS – secure)
- **Server-Centric:** Emails remain on the server, not downloaded
- **Multi-Device:** Multiple clients can access the same mailbox simultaneously
- **Synchronization:** Email state (read/unread, folders) syncs across devices

**Use Case:** Professional environments where users access email from multiple devices and need synchronized mailboxes.

---

### What Is the Post Office Protocol Version 3 (POP3)?

**POP3 (Post Office Protocol Version 3)** is an older email retrieval protocol where emails are downloaded from the server to a single device.

**Key Characteristics:**

- **Direction:** Inbound (receiving)
- **Default Port:** 110 (standard), 995 (POP3S – secure)
- **Download Model:** Emails typically deleted from server after download
- **Single-Device:** Usually accessed from one primary computer
- **Offline Access:** Can read emails offline after downloading
- **Optional Retention:** Can be configured to keep copies on server

**Use Case:** Older systems or users who prefer local email storage and offline access.

---

### What Is the Difference Between IMAP, POP3, and SMTP?

| Protocol | Direction | Function                               | Multiple Devices | Server Storage | Port         |
|----------|-----------|----------------------------------------|------------------|----------------|--------------|
| **IMAP** | Incoming  | Retrieves and syncs emails             | Yes              | Permanent      | 143, 993     |
| **POP3** | Incoming  | Downloads emails to local device       | No               | Usually deleted | 110, 995     |
| **SMTP** | Outgoing  | Sends emails from client to server     | N/A              | Not applicable | 25, 587, 465 |

---

## SECTION 7: NETWORK LAYER OPERATIONS

### What Is Network Address Translation (NAT)?

**NAT (Network Address Translation)** is a technique that translates private IP addresses into public IP addresses for internet communication, while hiding internal network details.

**Key Benefits:**

- Conserves public IP addresses (multiple devices share one public IP)
- Provides basic security by hiding internal IP structure
- Enables communication between private networks and the internet

**Types of NAT:**

| Type | Full Name                    | Function                                          | Typical Use       |
|------|------------------------------|---------------------------------------------------|-------------------|
| **SNAT** | Source Network Address Translation | Changes source IP address; hides internal IPs    | Outbound masquerading |
| **DNAT** | Destination Network Address Translation | Changes destination IP; redirects to internal server | Port forwarding |
| **PAT**  | Port Address Translation     | Maps many internal IPs to one external IP using ports | Home routers |

**NAT Types for Gaming and Peer-to-Peer (P2P) Applications:**

| NAT Type    | Port Forwarding | Speed | Security | Use Case                    |
|-------------|-----------------|-------|----------|----------------------------|
| **Open NAT** | All ports forwarded | Best | Lower | Optimal for gaming/P2P    |
| **Moderate NAT** | Some ports restricted | Good | Medium | Most home networks        |
| **Strict NAT** | Only known connections | Worse | Higher | Behind double NAT or corporate firewalls |

---

### What Is a Virtual Local Area Network (VLAN)?

A **VLAN (Virtual Local Area Network)** is a logical segmentation of a physical network switch into multiple isolated networks, allowing devices to be grouped regardless of physical location.

**Key Benefits:**

- Network segmentation without physical cable separation
- Improved security through traffic isolation
- Better network management and organization
- Reduced broadcast domain size

**Example Use Case:**

- VLAN 10 = Staff (sensitive data access)
- VLAN 20 = Guests (limited internet access)
- VLAN 30 = IoT Devices (restricted functionality)

---

### What Is the Difference Between an Access Port and a Trunk Port?

| Port Type      | VLAN Traffic | Purpose                                       | Typical Use     |
|----------------|------------|-----------------------------------------------|-----------------|
| **Access Port** | Single VLAN | Carries traffic for one VLAN only             | End devices     |
| **Trunk Port**  | Multiple VLANs | Carries tagged traffic for multiple VLANs    | Switch-to-switch |

---

## SECTION 8: NETWORK SECURITY DEVICES

### What Are the Different Types of Firewalls?

A **firewall** is a network security device that monitors and filters incoming and outgoing network traffic based on predefined security rules.

**Firewall Types:**

| Firewall Type           | Layer | Function                                              | Strengths | Limitations |
|-------------------------|-------|-------------------------------------------------------|-----------|-------------|
| **Packet Filter**       | 3-4   | Filters packets by IP, port, and protocol            | Simple, fast | Stateless; limited visibility |
| **Stateful Firewall**   | 3-4   | Tracks connection state; allows return traffic automatically | Understands sessions | Still limited on application layer |
| **Application Layer Gateway** | 7 | Inspects application layer data; proxies connections | Deep packet inspection | Slower; more resource-intensive |
| **Next-Generation Firewall (NGFW)** | 3-7 | Combines multiple technologies; includes IDS/IPS, application awareness | Comprehensive protection | Complex to manage |
| **Unified Threat Management (UTM)** | 3-7 | All-in-one security device combining multiple functions | Centralized management | Less flexibility than best-of-breed |
| **Web Application Firewall (WAF)** | 7 | Specifically protects HTTP/HTTPS traffic and web applications | Application-specific | Only protects web services |

---

### What Is the Difference Between Stateless and Stateful Firewalls?

| Characteristic      | Stateless Firewall        | Stateful Firewall              |
|---------------------|---------------------------|--------------------------------|
| **How It Works**    | Evaluates each packet independently | Tracks connection state         |
| **Decision Making** | Based only on header rules | Based on entire connection context |
| **Return Traffic**  | Must explicitly allow return packets | Automatically allows return traffic |
| **Performance**     | Faster; less overhead     | Slightly slower; more memory use |
| **Security Level**  | Lower; easier to bypass   | Higher; harder to spoof        |
| **Memory Usage**    | Minimal                   | Requires state table            |

**Simple Analogy:** A stateless firewall checks each visitor's ID independently; a stateful firewall remembers previous visitors and their purpose.

---

### What Is the Difference Between an Intrusion Detection System (IDS) and an Intrusion Prevention System (IPS)?

| System | Function                              | Action Upon Detection      | Placement          | Impact on Traffic |
|--------|---------------------------------------|----------------------------|-------------------|-------------------|
| **IDS (Intrusion Detection System)** | Detects attacks and alerts administrators | Passive; sends alerts only | Out-of-band monitoring | None (non-blocking) |
| **IPS (Intrusion Prevention System)** | Detects attacks and actively blocks them | Active; blocks malicious traffic | In-line (blocking) | May block legitimate traffic |

**Key Difference:** IDS is a detective control (tells you an attack happened); IPS is a preventive control (stops attacks in progress).

---

### What Is Network Detection and Response (NDR)?

**NDR (Network Detection and Response)** is an advanced monitoring and analytics platform that detects suspicious network behavior by analyzing traffic patterns using machine learning and behavioral analytics.

**Key Capabilities:**

- Detects advanced threats missed by traditional tools
- Identifies abnormal network behavior and anomalies
- Responds automatically or manually to detected incidents
- Provides visibility into encrypted traffic patterns
- Correlates multiple indicators of compromise

---

## SECTION 9: NETWORK MONITORING & TOOLS

### What Are the Main Network Monitoring Tools?

| Tool       | Type              | Purpose                                         | Use Case                    |
|------------|-------------------|-------------------------------------------------|-----------------------------|
| **Wireshark** | GUI packet analyzer | Real-time packet capture and detailed analysis | Detailed protocol analysis  |
| **tcpdump** | CLI packet capture | Command-line packet capture to files           | Automated scripting, servers |
| **Tshark** | CLI packet analyzer | Command-line version of Wireshark             | Server environments, scripting |
| **EtherApe** | Graphical tool | Visual representation of network traffic flows | Quick traffic overview      |

**Common Packet Capture Commands:**

```bash
# tcpdump - Capture all traffic on interface eth0
tcpdump -i eth0 -w capture.pcap

# tcpdump - Read captured file
tcpdump -r capture.pcap -n

# tcpdump - Filter by specific host
tcpdump -r capture.pcap 'host 192.168.1.100'

# tshark - Capture and write to file
tshark -i eth0 -w capture.pcap

# tshark - Filter for HTTP requests
tshark -r capture.pcap -Y "http.request"

# tshark - Extract specific fields
tshark -r capture.pcap -T fields -e ip.src -e ip.dst

# Wireshark Display Filters
ip.addr == 192.168.1.100
tcp.port == 80
http.request.method == "POST"
frame contains "password"
```

---

### What Is Packet Sniffing?

**Packet sniffing** is the process of capturing and analyzing network traffic traveling across a network.

**Security Implications:**

| Risk                          | Description                                      |
|-------------------------------|--------------------------------------------------|
| **Unencrypted Credentials**   | Passwords and usernames captured from plaintext protocols |
| **Session Hijacking**         | Session tokens captured and reused              |
| **Reconnaissance**            | Network structure and services enumerated       |
| **Data Theft**                | Sensitive information exfiltrated               |
| **Privilege Escalation**      | LDAP credentials captured for lateral movement  |

**Mitigation:**

- Use encryption (HTTPS, SSH, VPN)
- Implement network segmentation
- Monitor for unauthorized sniffing tools
- Use encryption for sensitive protocols

---

### What Is Deep Packet Inspection (DPI)?

**DPI (Deep Packet Inspection)** examines not only packet headers but also the actual payload data contained within packets, enabling detection of malware, intrusions, and policy violations.

**Capabilities:**

- Inspects application layer data (Layer 7)
- Detects malware and exploits within traffic
- Enforces bandwidth policies
- Performs URL filtering and content blocking
- Enables encrypted traffic analysis (with decryption)

**Privacy Considerations:**

Deep Packet Inspection raises privacy concerns as it inspects actual content, not just headers. Many jurisdictions have regulations governing its use.

---

### What Is Network-Based Detection and Monitoring?

**Key Monitoring Techniques:**

| Technique | Description                                         | Purpose                        |
|-----------|-----------------------------------------------------|--------------------------------|
| **SPAN/Mirror Ports** | Switch copies traffic to analyzer port           | Monitor network without disruption |
| **Network Taps (TAPs)** | Physical device that copies all traffic              | Passive, non-intrusive monitoring |
| **NetFlow/sFlow** | Export flow statistics to collector                  | Summarized traffic analysis    |
| **Full Packet Capture** | Records complete packets to disk                     | Detailed forensic analysis     |
| **Signature-Based IDS** | Detects known attack patterns                        | Known threat detection        |
| **Anomaly-Based IDS** | Detects deviations from normal behavior               | Zero-day threat detection     |

---

## SECTION 10: WIRELESS NETWORKING

### What Are the Main Wi-Fi Standards and Their Speeds?

| Standard            | Release Year | Speed       | Frequency Band     | Key Improvement                |
|---------------------|--------------|-------------|--------------------|--------------------------------|
| **802.11a**         | 1999         | 54 Mbps     | 5 GHz              | First 5 GHz standard           |
| **802.11b**         | 1999         | 11 Mbps     | 2.4 GHz            | First standard (slow)          |
| **802.11g**         | 2003         | 54 Mbps     | 2.4 GHz            | Same speed as 802.11a at 2.4 GHz |
| **802.11n**         | 2009         | 600 Mbps    | 2.4 GHz / 5 GHz    | Multiple-Input Multiple-Output (MIMO) |
| **802.11ac**        | 2013         | 1.3 Gbps    | 5 GHz              | Wider channels (80/160 MHz)   |
| **802.11ax (Wi-Fi 6)** | 2021         | 2.4+ Gbps   | 2.4/5/6 GHz        | Latest standard; very high efficiency |

---

### What Are the Wi-Fi Security Protocols and Their Evolution?

| Protocol | Release | Encryption | Strength | Status       |
|----------|---------|------------|----------|--------------|
| **WEP** (Wired Equivalent Privacy) | 2003 | RC4 (40-bit/104-bit) | Weak | Deprecated; easily cracked |
| **WPA** (Wi-Fi Protected Access) | 2003 | Temporal Key Integrity Protocol (TKIP) | Medium | Transitional; vulnerable |
| **WPA2** | 2004 | Advanced Encryption Standard (AES) | Strong | Current standard; still secure |
| **WPA3** | 2018 | AES; Simultaneous Authentication of Equals (SAE) | Very Strong | Latest; forward secrecy |

---

### What Is the WPA/WPA2 Four-Way Handshake?

The **WPA/WPA2 four-way handshake** is the process by which a wireless client and access point establish a secure connection and derive session encryption keys.

**Handshake Process:**

```
1. Access Point → Client: EAPOL Key Message 1 (ANonce)
2. Client → Access Point: EAPOL Key Message 2 (SNonce + MIC)
3. Access Point → Client: EAPOL Key Message 3 (GTK + MIC)
4. Client → Access Point: EAPOL Key Message 4 (Acknowledgment)
```

**Security Implications:**

- PMKID (Pairwise Master Key Identifier) attacks can crack WPA2 without full handshake
- Handshake must be captured for offline cracking attempts
- WPA3 uses Simultaneous Authentication of Equals (SAE) to prevent dictionary attacks

---

### What Are Common Wireless Attacks?

| Attack Type        | Description                                            | Impact                                    |
|--------------------|--------------------------------------------------------|-------------------------------------------|
| **Evil Twin**      | Attacker creates fake AP with legitimate SSID          | User connects to attacker's network       |
| **Deauthentication Attack** | Forces clients to disconnect from AP         | Denial of Service; forces reconnection    |
| **WPS Attack**     | Brute forces 8-digit WPS PIN                          | Gains network access                      |
| **PMKID Attack**   | Extracts PMKID without full handshake needed          | Faster WPA2 cracking without handshake    |
| **Karma Attack**   | Responds to probe requests for any SSID               | Hosts hidden networks; evil twin variation |

---

### What Are Important Wireless Terminology and Concepts?

| Term/Concept | Definition                                           |
|--------------|------------------------------------------------------|
| **ESSID/SSID** | Extended Service Set Identifier / Service Set Identifier; network name |
| **BSSID**    | Basic Service Set Identifier; Media Access Control (MAC) address of access point |
| **Channel**  | Frequency subdivision (typically channels 1–14 in 2.4 GHz) |
| **Power/RSSI** | Received Signal Strength Indicator; signal strength measurement |
| **dBm**      | Decibel-milliwatts; logarithmic measurement of signal power |

---

## SECTION 11: NETWORK CABLES & CONNECTORS

### What Are Common Network Cables and Connectors?

| Type            | Use Case                                  | Characteristics          | Typical Application      |
|-----------------|-------------------------------------------|--------------------------|--------------------------|
| **RJ45 (Ethernet)** | Standard copper networking               | 8-pin connector; 1000 Mbps+ | Office networks, home LAN |
| **ST Fiber**    | Older fiber optic connections             | Bayonet connector        | Legacy long-distance links |
| **LC/SC Fiber** | Modern fiber optic connections            | Small form factor        | Modern data centers      |
| **SMA/RMA**     | Radio Frequency (RF) antenna connectors   | Precision RF connections | Wireless equipment       |

---

## SECTION 12: ENCRYPTION & SECURE TRANSMISSION

### What Is Secure Sockets Layer (SSL) / Transport Layer Security (TLS)?

**SSL/TLS (Secure Sockets Layer / Transport Layer Security)** is the cryptographic protocol that encrypts web traffic and provides authentication.

**Key Information:**

- **Purpose:** Encrypts HTTP traffic (creating HTTPS)
- **Certificates:** Uses public key certificates for authentication
- **Versions:** SSL (deprecated), TLS 1.0–1.3 (current)
- **Handshake:** Negotiates encryption algorithm and exchanges keys

**Security Concerns:**

| Threat             | Description                                       |
|--------------------|---------------------------------------------------|
| **SSL Stripping**  | Attacker removes HTTPS requirement; downgrades to HTTP |
| **Certificate Spoofing** | Attacker presents fake certificate         |
| **Man-in-the-Middle** | Attacker intercepts SSL/TLS connection      |

**Advanced Concepts:**

- **Certificate Pinning:** Client validates specific certificate fingerprints
- **Perfect Forward Secrecy (PFS):** Session keys cannot be decrypted even if long-term key is compromised
- **Out-of-Band Patches:** Updates for SSL/TLS vulnerabilities delivered separately

---

## SECTION 13: NETWORK INFRASTRUCTURE & OPTIMIZATION

### What Is a Content Delivery Network (CDN)?

A **CDN (Content Delivery Network)** is a geographically distributed network of servers designed to deliver content to users with optimal performance and availability.

**Key Benefits:**

- Delivers content from servers closest to the user (reduced latency)
- Reduces load on origin servers
- Provides caching for static content
- Improves resilience to Distributed Denial of Service (DDoS) attacks
- Hides the real server IP address (security through obscurity)

---

### What Is Load Balancing?

**Load balancing** is the technique of distributing network traffic across multiple servers to optimize resource utilization, maximize throughput, minimize response time, and avoid overload on any single server.

**Methods:**

- Round-robin distribution
- Least-connection algorithm
- IP hash-based routing
- Geographic distribution

---

### What Is Rate Limiting?

**Rate limiting** is a technique that restricts the number of requests a user or client can make within a specified time period.

**Purposes:**

- Prevents abuse and denial of service attacks
- Protects APIs from overload
- Controls bandwidth consumption
- Enforces fair usage policies

---

### What Is Network Forensics?

**Network forensics** is the process of investigating network traffic to identify the source and nature of security incidents, gather evidence, and reconstruct the sequence of events.

**Key Activities:**

- Packet capture analysis
- Traffic flow reconstruction
- Timeline establishment
- Evidence preservation and chain of custody

---

## SECTION 14: SECURE NETWORK DESIGN

### What Are the Principles of Secure Network Design?

Secure network design implements multiple defensive strategies to protect organizational assets and maintain business continuity.

**Core Principles:**

| Principle | Description                                          |
|-----------|------------------------------------------------------|
| **Segmentation** | Divide network into smaller subnets and VLANs; limit lateral movement |
| **Least Privilege** | Grant minimal necessary access; deny by default   |
| **Monitoring** | Continuously observe network activity and detect anomalies |
| **Redundancy** | Implement failover systems and backup paths        |
| **Defense in Depth** | Multiple layers of security controls              |

---

### What Is Network Segmentation and Why Does It Matter?

**Network segmentation** divides a network into smaller, isolated segments to limit the spread of breaches and contain damage.

**Benefits:**

- Limits attacker lateral movement
- Contains malware propagation
- Isolates sensitive systems
- Simplifies compliance and monitoring
- Improves performance by reducing broadcast domains

**Common Segments:**

- DMZ (Demilitarized Zone) – Public-facing systems
- Internal Network – Employee workstations
- Management Network – Administrative access only
- Guest Network – Temporary user access
- IoT Network – Connected devices with restricted permissions

---

### What Is a Network Baseline?

A **network baseline** is a snapshot of normal network traffic patterns, performance metrics, and behavior used as a reference point to detect anomalies and security incidents.

**Components:**

- Traffic volume and patterns
- Typical protocols in use
- Bandwidth consumption
- Device communication patterns
- Peak usage times
- Normal data flows

**Purpose:** Deviations from baseline indicate potential security incidents, equipment failures, or unauthorized activity.

---

### What Is Network Access Control (NAC)?

**NAC (Network Access Control)** is a security solution that controls which devices can access a network based on their security posture and compliance with organizational policies.

**Key Functions:**

- Pre-admission scanning of devices
- Enforcement of security policies (antivirus, patches)
- Quarantine of non-compliant devices
- Role-based access control
- Continuous monitoring and remediation

---

### What Are Firewall Zones?

Firewalls typically divide networks into distinct security zones with different access rules.

| Zone       | Security Level | Contents                      | Access Control          |
|------------|----------------|-------------------------------|-------------------------|
| **Inside Zone** | Highest | Internal corporate systems    | Most trusted; least restricted |
| **DMZ (Demilitarized Zone)** | Medium | Web servers, mail servers     | Limited access from both sides |
| **Outside Zone** | Lowest | Internet and external networks | Least trusted; most restricted |

**Rules Flow:** Inside → Outside (usually allowed); Outside → Inside (heavily restricted); Inside ↔ DMZ (carefully controlled).

---

### What Is a Virtual Private Network (VPN)?

A **VPN (Virtual Private Network)** is an encrypted tunnel that allows secure communication over untrusted networks (like the internet).

**Key Characteristics:**

- Encrypts all traffic between client and VPN server
- Masks user's IP address (appears to come from VPN server)
- Provides authentication and integrity checking
- Can create site-to-site encrypted connections
- Enables remote workers to access corporate network securely

**Types:**

- **Remote-Access VPN:** Individual users connect to corporate network
- **Site-to-Site VPN:** Entire networks connected securely
- **Client-to-Site VPN:** Single client connects to network
- **VPN-to-VPN:** Two VPN gateways establish encrypted tunnel

---

### What Is a Proxy Server and How Does It Differ From a VPN?

| Aspect              | Proxy Server                      | VPN                               |
|---------------------|-----------------------------------|-----------------------------------|
| **Encryption**      | Usually no encryption             | Full encryption required           |
| **Authentication**  | Optional; proxy controls access   | Mutual authentication              |
| **Scope**           | Application-level or HTTP/HTTPS | Full system/all applications       |
| **Speed**           | Usually faster                    | Slightly slower (encryption overhead) |
| **Use Case**        | Content filtering, anonymity     | Secure remote access, privacy     |
| **IP Masking**      | Partial (your IP visible to some) | Complete (all traffic routed through VPN) |

---

### What Is a Web Application Firewall (WAF)?

A **WAF (Web Application Firewall)** is a specialized firewall that protects web applications by filtering and monitoring HTTP/HTTPS traffic for malicious requests.

**Common Protections:**

- Cross-Site Scripting (XSS) prevention
- SQL Injection blocking
- Cross-Site Request Forgery (CSRF) protection
- DDoS attack mitigation
- Bot detection and management
- Geolocation-based access control

---

## SECTION 15: ADVANCED NETWORK ATTACKS

### What Are Common Infrastructure-Level Network Attacks?

| Attack Type    | Target     | Method                                     | Impact                          |
|----------------|----------|--------------------------------------------|----------------------------------|
| **ARP Spoofing** | Layer 2 | Poison ARP cache with false MAC mappings   | Man-in-the-Middle; traffic interception |
| **VLAN Hopping** | VLANs | Exploit trunking to access other VLANs     | Breach network segmentation     |
| **STP Attacks** | Spanning Tree | Manipulate Spanning Tree Protocol         | Change network topology         |
| **CDP/LLDP Disclosure** | Discovery | Extract information via Cisco Discovery Protocol / Link Layer Discovery Protocol | Information gathering for further attacks |
| **HSRP/VRRP Attacks** | Redundancy | Hijack Hot Standby Router Protocol / Virtual Router Redundancy Protocol | Redirect traffic to attacker device |

---

### What Are IPv6 Network Attacks?

While IPv6 offers improved security features, it introduces new attack vectors:

| Attack Type | Description                                      | Impact                        |
|-------------|--------------------------------------------------|-------------------------------|
| **Neighbor Poisoning** | IPv6 equivalent of ARP spoofing                | Man-in-the-Middle attacks     |
| **SLAAC Spoofing** | Fake router advertisement for IPv6 autoconfiguration | Redirect traffic; rogue gateway |
| **Router Advertisement Spoofing** | Send malicious IPv6 router advertisements     | Default route hijacking       |
| **DHCPv6 Attacks** | Similar to IPv4 DHCP attacks                    | IP address assignment hijacking |

---

### What Are Bluetooth and BLE Attacks?

| Protocol  | Attack Type | Description                                | Impact                    |
|-----------|-----|-----|----|
| **Bluetooth** | Protocol Downgrade | Force connection to older Bluetooth versions | Reduced encryption strength |
| **Bluetooth** | Device Impersonation | Attacker claims to be known device         | Unauthorized access        |
| **BLE** | Man-in-the-Middle | Intercept Bluetooth Low Energy communications | Eavesdropping on IoT devices |

---

## SECTION 16: NETWORK HARDENING

### What Are Best Practices for Network Hardening?

Network hardening involves implementing multiple controls to reduce the attack surface and improve resilience to attacks.

**Key Hardening Measures:**

- Disable unused network ports and services
- Change default credentials on all network devices
- Enable firewall rules and intrusion prevention
- Implement network segmentation and VLANs
- Apply security patches and firmware updates regularly
- Disable dangerous protocols (Telnet, FTP, unencrypted SNMP)
- Configure strong authentication and encryption
- Monitor and log all network activities
- Implement bandwidth limits and rate limiting
- Document network topology and create baseline

---

## KEY TAKEAWAYS

- **Networks** connect devices to share resources; understanding network types (LAN, WAN, VLAN, etc.) is essential
- **Network Devices** (routers, switches, firewalls) each serve specific functions in traffic management and security
- **Addressing** (MAC and IP) identifies devices; spoofing these addresses is a major security concern
- **TCP vs UDP** represent different reliability/speed tradeoffs; TCP is ordered and reliable; UDP is fast but unreliable
- **DNS, DHCP, ARP** are foundational protocols; each has associated vulnerabilities
- **Firewalls** exist in multiple types (stateless, stateful, application-layer); stateful firewalls track connection state
- **IDS vs IPS:** IDS detects; IPS prevents
- **Wireless Security** has evolved from WEP → WPA → WPA2 → WPA3; always use WPA3 when available
- **Network Segmentation** (VLANs, DMZ) limits lateral movement and contains incidents
- **Monitoring Tools** (Wireshark, tcpdump) capture traffic for analysis; must protect from packet sniffing with encryption
- **Encryption** (SSL/TLS, VPN) protects data in transit; certificate pinning and perfect forward secrecy add additional layers

---

## STUDY CHECKLIST - PART 2 NETWORKING FUNDAMENTALS & INFRASTRUCTURE

Use this checklist to verify your mastery of key concepts:

### Network Basics
- [ ] What is a network and what devices can be found on networks?
- [ ] What are the five main types of networks (LAN, WAN, WLAN, MAN, PAN)?
- [ ] What is the difference between a Local Area Network and a Wide Area Network?
- [ ] Can you define a Wireless Local Area Network and provide examples?

### Core Network Devices
- [ ] What does a router do and how does it differ from a switch?
- [ ] How does a firewall protect a network?
- [ ] What is an Access Point and what purpose does it serve?
- [ ] What does a modem do and how does it connect your network to the Internet Service Provider?
- [ ] What is the Layer 2 and Layer 3 difference between switches and routers?

### Addressing & Identification
- [ ] What is a Media Access Control address and what is its format?
- [ ] Why can Media Access Control addresses be spoofed and what are the implications?
- [ ] What is an Internet Protocol address and what purpose does it serve?
- [ ] What is the difference between IPv4 and IPv6?
- [ ] What is the difference between a public IP address and a private IP address?
- [ ] Can you list the three Private IP Address ranges per RFC 1918?
- [ ] What are special-use IP ranges (loopback, APIPA, Carrier-Grade NAT)?

### Subnetting & CIDR Notation
- [ ] What is subnetting and why is it important?
- [ ] What is Classless Inter-Domain Routing (CIDR) notation?
- [ ] Can you calculate the number of hosts in a subnet given CIDR notation (/24, /25, /26, etc.)?
- [ ] What are common tools for calculating subnets (ipcalc, nmap, prips)?
- [ ] How many usable host addresses are in a /24 network and a /30 network?

### TCP and Network Protocols
- [ ] What is the Transmission Control Protocol and what makes it connection-oriented?
- [ ] Can you explain the three-way handshake (SYN, SYN-ACK, ACK)?
- [ ] Can you explain the four-way termination (FIN, ACK, FIN, ACK)?
- [ ] What are the TCP flags and what does each one do?
- [ ] What is a SYN flood attack and how does it work?
- [ ] What is the User Datagram Protocol and how does it differ from TCP?
- [ ] When would UDP be preferable to TCP?
- [ ] What is the Internet Control Message Protocol and what are its uses?
- [ ] What does "ping" do and which protocol does it use?

### Network Services
- [ ] What is the Default Gateway and what role does it play?
- [ ] How does the Dynamic Host Configuration Protocol (DHCP) work?
- [ ] Can you explain the DORA process (Discover, Offer, Request, Acknowledge)?
- [ ] What does the Domain Name System do and why is it important?
- [ ] How can Domain Name System be exploited (spoofing, poisoning)?
- [ ] What does the Address Resolution Protocol do?
- [ ] How does ARP spoofing work and what is its impact?
- [ ] What is Gratuitous Address Resolution Protocol and why is it a security concern?

### Email Protocols
- [ ] What is the Simple Mail Transfer Protocol and what direction does it operate?
- [ ] What is the Internet Message Access Protocol and how does it differ from Post Office Protocol Version 3?
- [ ] Why would a user choose IMAP over POP3?
- [ ] What are the default ports for SMTP, IMAP, and POP3?
- [ ] What is the difference between IMAPS, POP3S, and SMTPS?

### Network Address Translation
- [ ] What is Network Address Translation and why is it used?
- [ ] What is the difference between SNAT and DNAT?
- [ ] What is Port Address Translation and how does it work?
- [ ] What do Open NAT, Moderate NAT, and Strict NAT mean?

### Virtual Local Area Networks
- [ ] What is a Virtual Local Area Network and what are its benefits?
- [ ] What is the difference between an Access Port and a Trunk Port?
- [ ] How does Virtual Local Area Network provide segmentation?
- [ ] What is Virtual Local Area Network hopping and how does it work?

### Firewalls & Security Devices
- [ ] What are the five main types of firewalls?
- [ ] What is a packet-filtering firewall and what are its limitations?
- [ ] What is a stateful firewall and how does it differ from a stateless firewall?
- [ ] What is an Application Layer Gateway and what layer does it operate on?
- [ ] What is a Next-Generation Firewall and what additional features does it provide?
- [ ] What is Unified Threat Management and how does it differ from a traditional firewall?
- [ ] What is a Web Application Firewall and what specific threats does it protect against?

### Intrusion Detection & Prevention
- [ ] What is an Intrusion Detection System and what is its primary function?
- [ ] What is an Intrusion Prevention System and how does it differ from an IDS?
- [ ] What is Network Detection and Response and what advanced capabilities does it provide?
- [ ] What is the difference between signature-based and anomaly-based intrusion detection?

### Network Monitoring
- [ ] What does Wireshark do and how is it used?
- [ ] What is tcpdump and when would you use it instead of Wireshark?
- [ ] What is Tshark and how does it relate to Wireshark?
- [ ] What is Deep Packet Inspection and what can it detect?
- [ ] What are SPAN/Mirror Ports and Network Taps used for?
- [ ] What is packet sniffing and what security risks does it pose?

### Wireless Networking
- [ ] What are the main Wi-Fi standards (802.11a, b, g, n, ac, ax) and their speeds?
- [ ] What frequency bands do 802.11a, 802.11ac, and 802.11ax operate on?
- [ ] What is the evolution of Wi-Fi security from Wired Equivalent Privacy to WPA3?
- [ ] What is the difference between Wired Equivalent Privacy, WPA, WPA2, and WPA3?
- [ ] Can you explain the WPA/WPA2 four-way handshake process?
- [ ] What is PMKID and how is it exploited?
- [ ] What is an Evil Twin attack and how can it be detected?
- [ ] What is a deauthentication attack and what impact does it have?
- [ ] What is WPS and what is a WPS attack?
- [ ] What does ESSID/SSID, BSSID, Channel, and dBm mean?

### Network Cabling & Infrastructure
- [ ] What is the difference between RJ45 Ethernet and fiber optic cables?
- [ ] What are ST, LC, and SC fiber connectors used for?
- [ ] What are SMA/RMA connectors and what are they used for?

### Encryption & Secure Transmission
- [ ] What is Secure Sockets Layer / Transport Layer Security and what does it protect?
- [ ] What is the difference between SSL and TLS?
- [ ] What is an SSL stripping attack?
- [ ] What is Certificate Pinning and why is it important?
- [ ] What is Perfect Forward Secrecy?

### Network Infrastructure & Optimization
- [ ] What is a Content Delivery Network and what are its security benefits?
- [ ] What is load balancing and what are its benefits?
- [ ] What is rate limiting and why is it important for security?

### Network Forensics & Analysis
- [ ] What is network forensics and what are its key activities?
- [ ] How would you preserve evidence during network forensics investigation?

### Secure Network Design
- [ ] What are the core principles of secure network design?
- [ ] What is network segmentation and why does it limit lateral movement?
- [ ] What is a network baseline and how is it used to detect anomalies?
- [ ] What is Network Access Control and what functions does it provide?
- [ ] What are the three firewall zones (Inside, DMZ, Outside) and their purposes?
- [ ] What is a Virtual Private Network and how does it protect communication?
- [ ] What is the difference between a proxy server and a VPN?
- [ ] What is a Web Application Firewall and what attacks does it prevent?

### Advanced Network Attacks
- [ ] What is ARP spoofing and what is its impact?
- [ ] What is Virtual Local Area Network hopping?
- [ ] What are Spanning Tree Protocol attacks?
- [ ] What information can be extracted via Cisco Discovery Protocol and Link Layer Discovery Protocol?
- [ ] What is IPv6 neighbor poisoning?
- [ ] What are Stateless Address Auto-Configuration spoofing attacks?
- [ ] What Bluetooth attacks exist and how do they work?

### Network Hardening
- [ ] What are best practices for network hardening?
- [ ] What unused services and ports should be disabled?
- [ ] What protocols are dangerous and should be disabled?

---