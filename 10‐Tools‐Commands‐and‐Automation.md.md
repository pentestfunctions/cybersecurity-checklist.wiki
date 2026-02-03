# 🏢 SECTION 10: COMPLIANCE, GOVERNANCE & BUSINESS SECURITY

---

## PART 1: INFORMATION SECURITY VS CYBERSECURITY

### Distinguishing Key Terms

| Term | Definition | Scope | Examples |
|------|-----------|-------|----------|
| **Information Security** | Protecting **all information** (digital AND physical) | Broader | Encrypted files, locked filing cabinets, paper shredding |
| **Cybersecurity** | Protecting **digital systems and networks** | Narrower | Firewalls, EDR, intrusion detection, encryption |
| **Data Security** | Protecting data specifically | Very specific | Database encryption, access controls |

**Key Insight:** Cybersecurity is a **subset** of Information Security.

**Example Scenario:**
- **Information Security perspective**: Protect company trade secrets whether stored digitally or in physical filing cabinets
- **Cybersecurity perspective**: Protect those trade secrets from digital attacks (malware, hacking, data exfiltration)

---

## PART 2: CIA TRIAD - INFORMATION SECURITY FOUNDATION

### The Three Pillars

| Pillar | Full Name | Definition | Violation Example | Protection Method |
|--------|-----------|-----------|-------------------|------------------|
| **C** | Confidentiality | Only authorized people can access information | Unauthorized employee reading customer data | Encryption, access controls, authentication |
| **I** | Integrity | Data cannot be altered without authorization | Attacker modifies financial records | Hash verification, digital signatures, logging |
| **A** | Availability | Systems and data are accessible when needed | DDoS attack takes server offline | Redundancy, backup systems, load balancing |

### Real-World Examples

#### Confidentiality Breach
```
Attacker accesses customer database containing:
- Names
- Email addresses
- Home addresses
- Payment information

Confidentiality is violated (data is now public)
Integrity might be intact (data not modified)
Availability is intact (system still online)
```

#### Integrity Breach
```
Attacker intercepts wire transfer and modifies:
Amount: $10,000 → $100,000
Recipient: Company A → Company B

Confidentiality might be intact (data was visible, but transfer amount was hidden)
Integrity is violated (data was altered)
Availability is intact (system still working)
```

#### Availability Breach
```
DDoS attack floods server with traffic:
Legitimate users cannot access the website
Data is still encrypted (confidentiality intact)
Data is not modified (integrity intact)
Availability is violated (system unreachable)
```

#### All Three Violated
```
Patient medical records:
Confidentiality: Records leaked to news media (unauthorized access)
Integrity: A record was modified to show wrong medication (altered without permission)
Availability: System went offline for 3 days (service interrupted)

All three pillars of CIA Triad are violated
```

---

## PART 3: THREAT VS VULNERABILITY VS RISK

### Clear Definitions

| Term | Definition | Actor | Example |
|------|-----------|-------|---------|
| **Threat** | A potential cause of harm or loss; something that could happen | External (attacker, nature) | Hacker, natural disaster, malware |
| **Vulnerability** | A weakness that can be exploited to cause harm | Inherent in system | Unpatched server, weak password, missing firewall rule |
| **Risk** | The probability and impact of a threat exploiting a vulnerability | Combination | Probability of breach × Impact if breached |

### Relationship Between the Three

```
THREAT + VULNERABILITY = RISK

Example 1 (High Risk):
- Threat: Skilled hacker trying to steal data (present)
- Vulnerability: Unpatched SQL injection bug (exists)
- Risk: HIGH (threat can exploit vulnerability)

Example 2 (No Risk):
- Threat: Skilled hacker (present)
- Vulnerability: Fully patched, secure server (doesn't exist)
- Risk: LOW (threat cannot exploit vulnerability)

Example 3 (No Risk):
- Threat: No known threats (doesn't exist)
- Vulnerability: Old unpatched server (exists)
- Risk: LOW (vulnerability with no threat)
```

### Risk Calculation

**Risk = Likelihood × Impact**

```
Likelihood = Probability threat will exploit vulnerability (0-100%)
Impact = Business damage if breach occurs ($, reputation, legal)

Example:
- Likelihood of ransomware: 5% per year
- Impact if ransomware: $500,000 (downtime + recovery)
- Risk = 5% × $500,000 = $25,000 equivalent risk

This helps prioritize: Fix vulnerabilities with highest risk first
```

---

## PART 4: TYPES OF SECURITY CONTROLS

### Control Categories

| Control Type | Purpose | Action | Example |
|---|---|---|---|
| **Preventive** | Stop incidents before they happen | Prevent | Firewall, strong password policy, encryption |
| **Detective** | Detect incidents as they happen or shortly after | Detect | Intrusion Detection System (IDS), logging, alerts |
| **Corrective** | Fix/restore systems after incident occurs | Correct | Backups, incident response, patching |
| **Compensating** | Alternative control when primary is unavailable | Replace | Manual monitoring if automated system fails |

### Control Effectiveness Timeline

```
Timeline: →

Preventive Control:
├─ Stops breach BEFORE it happens
├─ Best outcome: breach never occurs
├─ Example: Firewall blocks malicious traffic
└─ Cost: Lower (prevention)

Detective Control:
├─ Discovers breach DURING or shortly AFTER
├─ Alerts team to respond
├─ Example: IDS detects malware after infection
└─ Cost: Medium (requires monitoring)

Corrective Control:
├─ Fixes damage AFTER breach
├─ Restores systems to normal state
├─ Example: Restore from backup after ransomware
└─ Cost: Higher (cleanup required)
```

### Best Practice: Layered Controls

```
Layer 1: Preventive    (stop the attack)
         ├─ Firewall
         ├─ Strong passwords
         └─ Encryption

Layer 2: Detective     (if Layer 1 fails, detect it)
         ├─ IDS/IPS
         ├─ SIEM logging
         └─ Anomaly detection

Layer 3: Corrective    (if Layers 1-2 fail, recover)
         ├─ Backups
         ├─ Incident response
         └─ Disaster recovery
```

---

## PART 5: DEFENSE IN DEPTH

### The Multi-Layer Strategy

**Definition:** Multiple layers of security controls so that if one fails, others protect the system.

### Seven Layers of Defense in Depth

| Layer | Focus | Examples | Goal |
|-------|-------|----------|------|
| **1. Physical Security** | Facility access control | Locked doors, security guards, CCTV | Prevent unauthorized physical access to equipment |
| **2. Perimeter** | Network boundary | Firewall, DMZ, intrusion prevention | Block malicious traffic from entering network |
| **3. Network** | Internal network segmentation | VLANs, network access control | Prevent lateral movement if breach occurs |
| **4. Endpoint** | Individual computers/devices | Antivirus, EDR, patches, device control | Protect user devices from malware |
| **5. Application** | Software vulnerabilities | Input validation, code review, WAF | Prevent exploitation of application flaws |
| **6. Data** | Information protection | Encryption, access controls, DLP | Protect data even if system compromised |
| **7. User** | Human factors | MFA, training, least privilege | Prevent social engineering and human error |

### Defense in Depth Example: Protecting Email

```
Layer 1 - Physical: Locked server room
          └─ Prevents attacker physical access to email server

Layer 2 - Perimeter: Email filtering at network edge
          └─ Blocks spam, malware-laden emails

Layer 3 - Network: Email server on isolated VLAN
          └─ Limits lateral movement if breached

Layer 4 - Endpoint: Antivirus on user computers
          └─ Stops email attachment malware

Layer 5 - Application: Email client sandboxing
          └─ Isolates dangerous attachments

Layer 6 - Data: Email encryption end-to-end
          └─ Protects email content even if server breached

Layer 7 - User: MFA, phishing training
          └─ Prevents user from opening malicious email

Result: Even if ONE layer fails, others still protect
```

---

## PART 6: PRINCIPLE OF LEAST PRIVILEGE (PoLP)

### What Is Least Privilege?

**Definition:** Users and systems get **only the minimum access** needed to perform their job functions.

### Why It Matters

```
Without Least Privilege:
Employee = read files = admin access
└─ If employee's account compromised
   └─ Attacker has admin access to entire system
   └─ Can delete files, modify configs, install malware
   └─ MASSIVE damage

With Least Privilege:
Employee = read files = limited access
└─ If employee's account compromised
   └─ Attacker can only read files
   └─ Cannot delete, modify, or install anything
   └─ Damage limited to files they could already see
```

### Implementation Examples

#### Example 1: Junior Developer

```
Without PoLP:
- Can read, write, execute all code
- Can modify production database
- Can deploy to production
- Can delete repositories
RISK: Accidentally (or maliciously) breaks everything

With PoLP:
- Can read, write, execute ONLY their code
- Can modify development database (not production)
- Can deploy to staging (not production)
- Cannot delete repositories
RESULT: Safe for learning, limited damage from mistakes
```

#### Example 2: HR Employee

```
Without PoLP:
- Can access all employee files
- Can access payroll system
- Can modify compensation
- Can modify hiring records
RISK: Fraud, privacy violations, unfair employment

With PoLP:
- Can access only their department's employee info
- Can view (not modify) payroll
- Cannot modify compensation
- Cannot modify hiring records
RESULT: Proper access for HR duties, prevents fraud
```

#### Example 3: Database Administrator

```
Without PoLP:
- Admin access to all databases
- Can drop tables accidentally
- Can access highly sensitive data (medical, financial)
- Can modify audit logs
RISK: Data loss, privacy violations, evidence tampering

With PoLP:
- Admin access only to development/staging databases
- Production databases require multiple approvals
- Access to sensitive data logged and monitored
- Cannot modify audit logs (different admin required)
RESULT: DBA can do job while preventing accidental damage
```

### PoLP Best Practices

```
1. Default to NO access
   - Only grant what's needed
   - Deny everything by default

2. Use roles, not individual permissions
   - "Junior Developer" role instead of per-person access
   - Easier to manage at scale

3. Regularly review access
   - Remove access when employee changes roles
   - Audit access quarterly

4. Separate sensitive duties
   - One person cannot approve AND execute
   - Multiple approvals for critical changes

5. Monitor privilege escalation
   - Alert when user requests higher access
   - Approve elevated access requests
```

---

## PART 7: AAA MODEL (Authentication, Authorization, Accounting)

### The Three A's

| A | Full Name | Definition | Example |
|---|-----------|-----------|---------|
| **1st A** | **Authentication** | Verify that you are who you claim to be (Identity) | Username + password prove you're "alice" |
| **2nd A** | **Authorization** | Determine what you can access (Permissions) | alice can read files but not delete them |
| **3rd A** | **Accounting** | Log what you did (Audit Trail) | SIEM records "alice logged in at 9:05 AM from 192.168.1.100" |

### How They Work Together

```
User "alice" logging into system:

Step 1 - AUTHENTICATION (Are you really alice?)
├─ User enters: username = "alice", password = "MyP@ssw0rd"
├─ System verifies password against stored hash
├─ If correct: alice is AUTHENTICATED ✓
└─ If wrong: Access DENIED ✗

Step 2 - AUTHORIZATION (What can alice access?)
├─ System checks alice's role: "Developer"
├─ Developer role permissions:
│  ├─ Can read source code ✓
│  ├─ Can modify development files ✓
│  ├─ Cannot delete production data ✗
│  └─ Cannot access payroll system ✗
└─ System grants appropriate access

Step 3 - ACCOUNTING (Log what alice did)
├─ 09:05:23 - alice authenticated (password login)
├─ 09:05:25 - alice accessed /home/alice/code/
├─ 09:06:12 - alice modified file "main.py"
├─ 09:06:45 - alice attempted to access payroll system (DENIED)
└─ 09:30:00 - alice logged out

Result: Complete audit trail of alice's actions
```

### Real-World Example: Hospital System

```
Nurse Jessica accessing patient records:

AUTHENTICATION:
- Jessica's ID card + PIN (2-factor)
- System verifies she is Jessica ✓

AUTHORIZATION:
- Jessica is a nurse, can view patients' medical records
- Can see: vital signs, medications, diagnosis
- Cannot see: billing information, other nurses' login history
- Cannot modify: medication doses without doctor approval

ACCOUNTING:
- Log: "2024-01-15 09:30:45 - jessica accessed patient ID 54321"
- Log: "2024-01-15 09:31:02 - jessica viewed medications"
- Log: "2024-01-15 09:31:15 - jessica attempted to access billing (DENIED)"
- Log: "2024-01-15 09:32:00 - jessica logged out"

Result: Patient privacy protected, audit trail for compliance
```

---

## PART 8: RISK ASSESSMENT PROCESS

### Seven-Step Risk Assessment Framework

#### Step 1: Identify Assets

**Definition:** What do we need to protect?

```
Examples:
- Data: Customer information, trade secrets, source code
- Systems: Servers, databases, applications, networks
- Infrastructure: Facilities, power systems, backup systems
- People: Employees, contractors, executives
- Processes: Critical business operations

For each asset, determine:
- Value: How much would losing it cost?
- Sensitivity: Who shouldn't access it?
- Criticality: How important is it to business?

Example:
Asset: Customer database
├─ Value: $10 million (revenue impact of breach)
├─ Sensitivity: Very high (personal information)
└─ Criticality: Critical (business depends on it)
```

#### Step 2: Identify Threats

**Definition:** What could happen to our assets?

```
Threat Categories:
1. Natural Threats
   ├─ Hurricane, earthquake, tornado
   ├─ Flooding, wildfire
   └─ Severe weather

2. Human Threats
   ├─ Disgruntled employee
   ├─ Hacker, competitor
   ├─ Careless employee
   └─ Malicious insider

3. Environmental Threats
   ├─ Power outage
   ├─ Network failure
   ├─ Hardware failure
   └─ Data center fire

4. Cyber Threats
   ├─ Ransomware
   ├─ Data exfiltration
   ├─ DDoS attack
   ├─ SQL injection
   └─ Insider threat

Example:
Asset: Customer database
├─ Threat 1: Ransomware attack encrypts database
├─ Threat 2: Insider steals customer data
├─ Threat 3: Data center fire destroys servers
└─ Threat 4: Network failure makes data inaccessible
```

#### Step 3: Identify Vulnerabilities

**Definition:** What weaknesses could threats exploit?

```
For each threat, find vulnerabilities:

Threat: Ransomware attack
├─ Vulnerability 1: Unpatched servers (malware can infect)
├─ Vulnerability 2: No network segmentation (spreads to all systems)
├─ Vulnerability 3: No immutable backups (attacker encrypts backups too)
└─ Vulnerability 4: No endpoint detection (malware runs undetected)

Threat: Insider steals customer data
├─ Vulnerability 1: No DLP (data leakage prevention) system
├─ Vulnerability 2: Excessive access permissions (all employees can access data)
├─ Vulnerability 3: No audit logging (theft goes undetected)
└─ Vulnerability 4: No encryption (data readable if stolen)

Note: Vulnerability without threat = No risk
      Threat without vulnerability = No risk
      Threat + Vulnerability = Risk
```

#### Step 4: Analyze Impact

**Definition:** What's the business impact if threat occurs?

```
For each threat, estimate impact:

CONFIDENTIALITY Impact: Unauthorized access to data
├─ Data breach costs: $4.35 million average (2023)
├─ Regulatory fines: Up to 4% of revenue (GDPR)
├─ Customer loss: Estimated 10% of customers leave
├─ Reputation damage: Unquantifiable but significant
└─ Total estimated impact: $15 million

INTEGRITY Impact: Data modification/corruption
├─ Customer data shows wrong amounts: Lawsuits
├─ Medical records modified: Patient harm, legal liability
├─ Financial records altered: Regulatory violation
└─ Total estimated impact: $10 million

AVAILABILITY Impact: System downtime
├─ Per hour downtime: $50,000 in lost revenue
├─ Expected duration: 72 hours (3 days) for recovery
├─ Opportunity cost: $3.6 million
├─ Employee productivity loss: $500,000
└─ Total estimated impact: $4 million

Combined Estimated Impact: $29 million+
```

#### Step 5: Determine Likelihood

**Definition:** How probable is the threat to occur?

```
Estimation Methods:

1. Historical Data
   ├─ How many times has this threat occurred?
   ├─ "We've had 2 ransomware incidents in 5 years"
   └─ Probability: ~40% per year

2. Industry Statistics
   ├─ Data breach reports: 45% of companies per year
   ├─ Ransomware: Growing 50% per year
   └─ DDoS attacks: Increase annually

3. Threat Intelligence
   ├─ Are we a target? (Check threat intel feeds)
   ├─ Are similar companies targeted?
   └─ What's the attacker skill level?

4. Expert Assessment
   ├─ Ask security team: "How likely is ransomware?"
   ├─ Consider our controls (robust = lower likelihood)
   └─ Consider our visibility (exposed = higher likelihood)

Example Likelihood Assessment:
Threat: Ransomware
├─ Historical: 1 incident in 5 years (20% annually)
├─ Industry: 45% of companies hit annually
├─ Intelligence: Ransomware gangs targeting our industry
├─ Assessment: We're a medium target with some defenses
└─ Final Estimate: 25% probability in next year

Scale:
- 1-25%: Low
- 26-50%: Medium
- 51-75%: High
- 76-100%: Very High
```

#### Step 6: Calculate Risk

**Definition:** Combine likelihood and impact to determine risk level.

```
Risk = Likelihood × Impact

Example 1 - High Risk:
Threat: Ransomware attack
├─ Likelihood: 25% (probable)
├─ Impact: $4 million (downtime + recovery)
├─ Risk Score: 0.25 × $4M = $1 million equivalent risk
└─ Priority: Address immediately

Example 2 - Medium Risk:
Threat: Employee accidentally deletes backup
├─ Likelihood: 5% (uncommon)
├─ Impact: $2 million (data recovery + downtime)
├─ Risk Score: 0.05 × $2M = $100,000 equivalent risk
└─ Priority: Address after high-risk items

Example 3 - Low Risk:
Threat: 50-year flood destroys data center
├─ Likelihood: 0.1% (extremely rare)
├─ Impact: $50 million (total business loss)
├─ Risk Score: 0.001 × $50M = $50,000 equivalent risk
└─ Priority: Accept or transfer (insurance)

Risk Matrix:
           Impact
           Low    Medium   High
Likelihood
High       Medium High     Critical
Medium     Low    Medium   High
Low        Low    Low      Medium
```

#### Step 7: Risk Treatment

**Definition:** Decide how to handle each identified risk.

```
Four Risk Treatment Options:

1. ACCEPT
   ├─ Keep the risk and accept consequences
   ├─ Use when: Risk is low, cost of mitigation > cost of risk
   ├─ Example: Accept 0.001% chance of 50-year flood
   └─ Action: Document decision, monitor

2. MITIGATE
   ├─ Reduce the risk by implementing controls
   ├─ Use when: Risk is moderate to high, can be reduced
   ├─ Example: Deploy ransomware protection (reduce 25% to 5%)
   └─ Cost: $50,000 in tools/training reduces $1M risk

3. TRANSFER
   ├─ Shift risk to another party (insurance, outsourcing)
   ├─ Use when: Too expensive to mitigate internally
   ├─ Example: Cyber insurance covers $10M breach losses
   └─ Cost: $100,000 annual insurance premium

4. AVOID
   ├─ Eliminate the risk by not doing activity
   ├─ Use when: Activity isn't essential
   ├─ Example: Avoid cloud storage entirely (no cloud risk)
   └─ Trade-off: Lose benefits of that activity

Example Treatment Plan:
Risk 1 (Ransomware) - HIGH:
├─ Action: MITIGATE
├─ Controls: Deploy EDR, backup system, incident response training
└─ Cost: $200,000/year (less than $1M risk)

Risk 2 (Data breach) - HIGH:
├─ Action: MITIGATE + TRANSFER
├─ Controls: Encrypt data, access controls, DLP
├─ Insurance: Cyber liability policy for $10M coverage
└─ Cost: $300,000 controls + $50,000 insurance

Risk 3 (Insider theft) - MEDIUM:
├─ Action: MITIGATE
├─ Controls: Least privilege, monitoring, background checks
└─ Cost: $100,000

Risk 4 (50-year flood) - LOW:
├─ Action: ACCEPT
├─ Reason: Cost of mitigation ($500K/year) > Risk ($50K)
└─ Decision: Documented and approved
```

---

## PART 9: SECURITY POLICIES

### What Is a Security Policy?

**Definition:** Written rules and guidelines for how to handle security in the organization.

### Essential Security Policies

| Policy | Purpose | Typical Contents | Audience |
|--------|---------|------------------|----------|
| **AUP (Acceptable Use Policy)** | Define permitted system use | Internet use, email, personal devices, prohibitions | All employees |
| **Password Policy** | Password requirements | Minimum length, complexity, expiration, history | All employees |
| **Incident Response Policy** | Handle security incidents | Reporting, investigation, escalation, communication | IT, Security team |
| **Data Classification Policy** | Label data by sensitivity | Public, Internal, Confidential, Restricted | All employees |
| **Remote Access Policy** | Rules for off-site work | VPN requirements, device security, MFA | Remote workers |
| **Access Control Policy** | Who can access what | Least privilege, approval, review, deprovisioning | IT, Security |
| **Incident Response Policy** | How to handle breaches | Detection, investigation, containment, recovery | All |
| **Bring Your Own Device (BYOD)** | Personal device policy | Approved devices, encryption, security settings | Remote workers |

### Example: Password Policy

```
PASSWORD POLICY - ACME Corporation

1. REQUIREMENTS
   - Minimum 12 characters
   - Mix of uppercase, lowercase, numbers, symbols
   - No dictionary words
   - Not same as last 5 passwords

2. EXPIRATION
   - Change every 90 days (controversial, NIST says every 2 years now)
   - Force change on account creation
   - Force change after security incident

3. ACCOUNT LOCKOUT
   - Lock after 5 failed attempts
   - Lockout duration: 30 minutes
   - Admins can unlock before timeout

4. STORAGE
   - Never write passwords down
   - Use password manager
   - Never share passwords

5. ENFORCEMENT
   - Violators subject to disciplinary action
   - Training required for violations
   - Audits quarterly

6. EXCEPTIONS
   - Service accounts can be longer-lived (with encryption)
   - System accounts have different rules
   - Requires security approval
```

### Policy Lifecycle

```
1. CREATE
   └─ Security team drafts policy
   
2. REVIEW
   └─ Legal, HR, management review
   
3. APPROVE
   └─ C-level executive approval
   
4. COMMUNICATE
   └─ Announce to all employees
   
5. TRAIN
   └─ Ensure understanding
   
6. ENFORCE
   └─ Monitor compliance
   
7. AUDIT
   └─ Annual review and update
   
8. IMPROVE
   └─ Incorporate feedback and changes
```

---

## PART 10: SECURITY BASELINES

### What Is a Security Baseline?

**Definition:** The **minimum security configuration** that all systems must meet.

**Analogy:** Like building code (all houses must have certain features for safety).

### Example: Server Security Baseline

```
LINUX SERVER SECURITY BASELINE

1. PATCHING
   ├─ All security patches applied
   ├─ OS updated to current version
   └─ Checked monthly, critical updates within 48 hours

2. AUTHENTICATION
   ├─ Root login disabled
   ├─ SSH key-based only (no password)
   ├─ Non-standard SSH port (not 22)
   └─ MFA required for sensitive systems

3. FIREWALL
   ├─ Firewall enabled
   ├─ Only necessary ports open
   └─ Documented rules

4. ENCRYPTION
   ├─ Data at rest: Full disk encryption
   ├─ Data in transit: TLS 1.2+ for all connections
   └─ Passwords: SHA-256 or better

5. MONITORING
   ├─ Logging enabled
   ├─ Logs sent to centralized SIEM
   ├─ Failed logins logged
   └─ File integrity monitoring enabled

6. HARDENING
   ├─ Unnecessary services disabled
   ├─ Unnecessary packages removed
   ├─ File permissions hardened
   └─ Sudo access restricted

7. COMPLIANCE
   ├─ Configuration verified annually
   ├─ Deviations require approval
   └─ Remediation tracked
```

### Why Baselines Matter

```
Without baseline:
- Server A: Patches up to date, encryption enabled, firewall off
- Server B: Old patches, no encryption, firewall on
- Server C: Default config, vulnerable, easily exploitable
Result: Inconsistent security, blind spots

With baseline:
- All servers: Same minimum security
- Deviations documented and approved
- Audits verify compliance
- Vulnerabilities reduced
Result: Predictable, auditable security posture
```

---

## PART 11: PATCH MANAGEMENT

### What Is Patching?

**Definition:** The process of updating software to fix vulnerabilities, bugs, and improve functionality.

### Types of Patches

| Patch Type | Timing | Urgency | Deployment |
|---|---|---|---|
| **Routine Patching** | Monthly/Quarterly | Normal | Scheduled maintenance windows |
| **Out-of-Band (OOB) Patches** | Unscheduled | Emergency | Deployed immediately |
| **Critical Patches** | ASAP | Highest | Deploy within 24-48 hours |
| **Security Patches** | Scheduled | High | Deploy within 1-2 weeks |
| **Bug Fix Patches** | Scheduled | Medium | Deploy within 1-2 months |

### Patch Management Process

```
Step 1: IDENTIFICATION
├─ Identify available patches
├─ Prioritize by severity (Critical, High, Medium, Low)
└─ Track CVEs (Common Vulnerabilities & Exposures)

Step 2: TESTING
├─ Test patches in development environment
├─ Verify no conflicts or breakage
├─ Test on representative systems
└─ Document any issues

Step 3: PLANNING
├─ Create deployment schedule
├─ Plan rollback procedure
├─ Communicate to stakeholders
└─ Backup systems before patching

Step 4: DEPLOYMENT
├─ Apply patches in non-critical systems first
├─ Monitor for issues
├─ Gradual rollout (not all at once)
└─ Be ready to rollback if problems

Step 5: VERIFICATION
├─ Verify patches applied successfully
├─ Confirm vulnerability fixed (use scanner)
├─ Test system functionality
└─ Document completion

Step 6: DOCUMENTATION
├─ Record what was patched
├─ Record when and by whom
├─ Record any issues encountered
└─ Update security baseline

Step 7: REVIEW
├─ Monthly review of patch compliance
├─ Track missed patches
├─ Remediate non-compliant systems
└─ Report metrics to management
```

### Patch Management Metrics

```
Key Performance Indicators (KPIs):

1. Patch Compliance Rate
   = (Systems with all patches / Total systems) × 100%
   Target: 95%+ compliance within SLA

2. Time to Patch
   = Days from patch release to deployment
   Target: Critical=24h, High=7d, Medium=30d

3. Critical Vulnerability Coverage
   = (Critical CVEs patched / Total critical CVEs) × 100%
   Target: 100% within SLA

4. Patch Testing Pass Rate
   = (Patches that don't break systems / Total patches) × 100%
   Target: 99%+ success rate
```

---

## PART 12: ZERO TRUST MODEL

### What Is Zero Trust?

**Definition:** **"Never trust, always verify"** - Assume every user and device is untrusted until verified.

### Traditional Model vs Zero Trust

#### Traditional Network Perimeter Model

```
┌─────────────────────────┐
│  Inside firewall = safe │
│  Outside firewall = bad │
└──────────┬──────────────┘
           │
      ┌────▼─────────────────────────┐
      │   Inside network             │
      │ - All users trusted          │
      │ - All devices trusted        │
      │ - Lateral movement possible  │
      └──────────────────────────────┘

Problem: If attacker gets inside, full access
- No verification of users after login
- No verification of devices
- Can move freely within network (lateral movement)
```

#### Zero Trust Model

```
Every Access Point Requires:
✓ Authentication (Who are you?)
✓ Authorization (What can you access?)
✓ Verification (Is your device secure?)

Every Connection:
✓ Encrypted (TLS/VPN)
✓ Logged (audit trail)
✓ Monitored (anomaly detection)

Result:
- Attacker inside network still blocked
- Each access point independently verified
- Micro-segmentation limits damage
- Continuous monitoring detects threats
```

### Zero Trust Principles

| Principle | Description | Implementation |
|---|---|---|
| **Assume Breach** | Assume attacker is already inside | Design defenses for internal threats |
| **Least Privilege** | Minimum access needed | Micro-segmentation, restricted permissions |
| **Continuous Verification** | Verify at every access point | MFA, device posture checks |
| **Encrypted Communication** | All traffic encrypted | TLS 1.3, VPN, encrypted tunnels |
| **Microsegmentation** | Network divided into small zones | VLANs, firewalls between segments |
| **Threat Prevention** | Detect and prevent attacks | EDR, behavioral analytics, threat intelligence |

### Zero Trust Implementation

```
Component 1: IDENTITY & ACCESS
├─ MFA for all users
├─ Passwordless authentication (FIDO2)
├─ Continuous user verification
└─ Role-based access control (RBAC)

Component 2: DEVICE SECURITY
├─ Mobile Device Management (MDM)
├─ Endpoint Detection & Response (EDR)
├─ Device posture check (patched, encrypted, healthy)
└─ Boot integrity verification

Component 3: NETWORK SECURITY
├─ Zero trust network access (ZTNA)
├─ Microsegmentation
├─ Encrypted DNS
└─ VPN for all remote access

Component 4: DATA SECURITY
├─ Data classification
├─ Data loss prevention (DLP)
├─ Encryption (at rest and in transit)
└─ Database activity monitoring

Component 5: VISIBILITY & ANALYTICS
├─ Logging everything
├─ SIEM for correlation
├─ Behavioral analytics
└─ Threat intelligence feeds
```

---

## PART 13: SECURITY FRAMEWORKS

### What Is a Security Framework?

**Definition:** A standardized set of guidelines, best practices, and procedures for managing cybersecurity.

### Major Security Frameworks

#### 1. NIST CSF (National Institute of Standards and Technology Cybersecurity Framework)

**Purpose:** Risk-based security guidance used by organizations worldwide.

**Five Core Functions:**

| Function | Purpose | Activities |
|---|---|---|
| **IDENTIFY** | Know what you're protecting | Asset management, business goals, risk assessment |
| **PROTECT** | Implement safeguards | Access control, training, encryption, backups |
| **DETECT** | Discover incidents | Monitoring, log analysis, intrusion detection |
| **RESPOND** | React to incidents | Incident response plan, communication, containment |
| **RECOVER** | Restore normal operations | Recovery procedures, testing, improvement |

**Example NIST CSF Implementation:**
```
IDENTIFY Phase:
- What data do we have? (Inventory)
- Where is it stored? (Locations)
- Who can access it? (Permissions)
- What's the business impact if breached? (Risk assessment)

PROTECT Phase:
- Encrypt sensitive data
- Implement access controls
- Deploy firewalls and intrusion prevention
- Conduct security training
- Regular backups

DETECT Phase:
- Deploy IDS/IPS systems
- Set up SIEM
- Implement logging
- Configure alerting

RESPOND Phase:
- Have incident response plan
- Define roles and responsibilities
- Establish communication procedures
- Know escalation chain

RECOVER Phase:
- Test disaster recovery
- Maintain backups
- Document lessons learned
- Improve defenses
```

#### 2. ISO 27001 (International Information Security Standard)

**Purpose:** Information security management system (ISMS) certification.

**Focus Areas:**
- Information security policies
- Organization of information security
- Human resources security
- Asset management
- Access control
- Cryptography
- Physical and environmental security
- Operations security
- Communications security
- System acquisition, development, maintenance
- Supplier relationships
- Information security incident management
- Business continuity management
- Compliance

**Certification Process:**
1. Document all security controls
2. Implement controls across organization
3. Audit internal compliance
4. External audit by accredited body
5. Certification granted for 3 years
6. Annual reviews required

#### 3. CIS Controls (Center for Internet Security)

**Purpose:** Practical, prioritized security best practices.

**20 Controls (grouped into 3 tiers):**

**Tier 1 (Basic, quick wins):**
1. Asset inventory
2. Software inventory
3. Data protection
4. Secure configuration
5. Account management
6. Access control management

**Tier 2 (Advanced):**
7. Continuous vulnerability management
8. Controlled use of administrative privileges
9. Maintenance, monitoring, and analysis of audit logs
10. Incident response management

**Tier 3 (Sophisticated):**
11. Information and communications technology (ICT) supply chain security
12. Secure software development
13. Incident detection and analysis
14. Secure configuration management
15. Controlled access based on need to know
16. Account monitoring and control
... (20 total controls)

#### 4. COBIT (Control Objectives for Information Technology)

**Purpose:** IT governance and management framework.

**Focus:** Aligning IT with business objectives through governance.

**Process Groups:**
- Plan and Organize
- Acquire and Implement
- Deliver and Support
- Monitor and Evaluate

#### 5. PCI DSS (Payment Card Industry Data Security Standard)

**Purpose:** Protect cardholder data and prevent fraud.

**Scope:** Any organization that processes, stores, or transmits credit card data.

**12 Main Requirements:**
1. Install firewall configuration
2. Don't use default passwords
3. Protect stored cardholder data
4. Encrypt transmission of cardholder data
5. Use anti-malware protection
6. Maintain secure systems and applications
7. Implement access control measures
8. Identify and authenticate users
9. Restrict access to cardholder data by business need
10. Implement logging
11. Test security regularly
12. Maintain information security policy

**Compliance:**
- Annual assessment required
- Quarterly network scanning
- Fines: $5,000 - $100,000+ per month for non-compliance

---

## PART 14: MITRE ATT&CK FRAMEWORK

### What Is MITRE ATT&CK?

**Definition:** Globally accessible knowledge base of adversary tactics and techniques based on real-world observations.

**URL:** https://attack.mitre.org

### MITRE ATT&CK Components

| Component | Definition | Example |
|---|---|---|
| **Tactics** | Adversary's objective/goal | Initial Access, Execution, Persistence |
| **Techniques** | Methods to achieve tactic | T1566.001: Phishing |
| **Sub-techniques** | Specific variations | T1566.001: Phishing - Email Attachment |
| **Procedures** | Group-specific implementation | APT28 uses specially crafted Word documents |
| **Groups** | Threat actors | APT28 (Russian military), Lazarus (North Korea) |
| **Software** | Tools and malware | Mimikatz, Cobalt Strike, Emotet |
| **Mitigations** | Defensive measures | MFA blocks credential dumping |

### MITRE ATT&CK Tactics (Lifecycle)

```
Adversary Kill Chain:

1. RECONNAISSANCE (T1592-T1598)
   ├─ Gather information about target
   ├─ Identify users, systems, defenses
   └─ Example: OSINT, social media research

2. RESOURCE DEVELOPMENT (T1583-T1598)
   ├─ Set up infrastructure
   ├─ Acquire tools and access
   └─ Example: Register domain, set up C2 server

3. INITIAL ACCESS (T1189-T1566)
   ├─ Get first foothold
   ├─ Bypass external defenses
   └─ Example: Phishing email, unpatched server

4. EXECUTION (T1059-T1651)
   ├─ Run malicious code
   ├─ Execute commands
   └─ Example: Malware execution, PowerShell script

5. PERSISTENCE (T1098-T1547)
   ├─ Maintain access
   ├─ Survive reboots
   └─ Example: Backdoor, scheduled task, rootkit

6. PRIVILEGE ESCALATION (T1134-T1556)
   ├─ Get higher privileges
   ├─ Go from user → admin
   └─ Example: UAC bypass, kernel exploit

7. DEFENSE EVASION (T1548-T1652)
   ├─ Avoid detection
   ├─ Bypass security controls
   └─ Example: Disable antivirus, code obfuscation

8. CREDENTIAL ACCESS (T1110-T1621)
   ├─ Steal credentials
   ├─ Extract passwords/hashes
   └─ Example: Credential dumping, brute force

9. DISCOVERY (T1087-T1538)
   ├─ Learn about the environment
   ├─ Find targets to move toward
   └─ Example: System enumeration, network mapping

10. LATERAL MOVEMENT (T1210-T1570)
    ├─ Move through network
    ├─ Spread from one system to another
    └─ Example: Pass-the-hash, stolen credentials

11. COLLECTION (T1557-T1123)
    ├─ Gather target data
    ├─ Prepare for exfiltration
    └─ Example: Email, documents, screenshots

12. EXFILTRATION (T1020-T1567)
    ├─ Steal data
    ├─ Move data out of network
    └─ Example: HTTPS, DNS tunneling, FTP

13. COMMAND & CONTROL (T1071-T1571)
    ├─ Communicate with attacker
    ├─ Receive commands
    └─ Example: C2 server, DNS beaconing

14. IMPACT (T1531-T1659)
    ├─ Achieve objective
    ├─ Cause damage
    └─ Example: Ransomware, data destruction, DDoS
```

### Using MITRE ATT&CK for Defense

```
1. THREAT INTELLIGENCE
   - Identify threat group tactics/techniques
   - Understand what attacks you should defend against
   - Example: "APT28 uses T1566 (Phishing), T1059 (PowerShell)"

2. DETECTION ENGINEERING
   - Build detections for specific techniques
   - Create alerts for behavioral patterns
   - Example: "Alert on PowerShell with encoded commands (T1059.001)"

3. VULNERABILITY ASSESSMENT
   - Map CVEs to ATT&CK techniques
   - Prioritize patching by threat
   - Example: "This CVE enables T1134.002 (Privilege Escalation)"

4. PURPLE TEAM EXERCISES
   - Red team uses ATT&CK techniques
   - Blue team builds defenses
   - Measure gaps

5. TESTING & VALIDATION
   - Use frameworks like Atomic Red Team
   - Simulate adversary techniques
   - Validate your defenses work
```

---

## PART 15: INCIDENT RESPONSE (IR)

### What Is Incident Response?

**Definition:** The process of managing and recovering from a security incident.

### Six Phases of Incident Response

#### Phase 1: PREPARATION

**Goal:** Be ready for incidents before they happen.

```
Activities:
✓ Incident response plan (documented)
✓ IR team designated and trained
✓ Contact list (escalation, law enforcement)
✓ Tools ready (forensics software, monitoring)
✓ Monitoring systems in place
✓ Baseline established (know normal activity)
✓ Tabletop exercises (practice response)

Outcome: When incident occurs, team is ready
```

#### Phase 2: IDENTIFICATION (Detection)

**Goal:** Detect that an incident is occurring.

```
Detection Methods:
- IDS/IPS alert (unauthorized access)
- Antivirus alert (malware detected)
- Employee report (suspicious email)
- User complaint (can't access system)
- Log analysis (unusual activity)
- External report (law enforcement, security researcher)

Example:
10:45 AM - EDR system alerts: "Mimikatz execution detected"
10:46 AM - Security team investigates alert
10:50 AM - Confirms real incident (not false positive)
10:51 AM - Incident Response Plan activated

Goal: Time to Detect (TTD) - Minimize this
Industry average: 200+ days before detection
Target: 24 hours or less
```

#### Phase 3: CONTAINMENT

**Goal:** Stop the attack, prevent spread.

**Short-term Containment (Immediate):**
```
Actions:
1. Isolate affected system(s)
   - Disconnect network cable
   - Disable wireless
   - Preserve for investigation

2. Reset compromised credentials
   - Force password reset
   - Revoke sessions
   - Disable accounts if necessary

3. Block C2 communication
   - Block attacker's IP at firewall
   - Block malicious domain in DNS
   - Kill malware processes

4. Patch vulnerability
   - Apply security update
   - Block exploitation technique

Timeline: Minutes to hours
Goal: Prevent attacker from doing more damage
```

**Long-term Containment (Hours/Days):**
```
Actions:
1. Segment network
   - Isolate affected departments
   - Implement firewall rules

2. Enhanced monitoring
   - Alert on similar behavior
   - Watch for lateral movement

3. User communication
   - Inform affected users
   - Reset passwords

4. Preparedness
   - Identify vulnerable systems
   - Prioritize patching
```

#### Phase 4: ERADICATION

**Goal:** Remove the attacker completely.

```
Activities:
1. Find all compromised systems
   - Scan network for malware
   - Review logs for compromise
   - Check persistence mechanisms

2. Remove malware/backdoors
   - Delete malicious files
   - Remove registry entries (Windows)
   - Disable malicious services

3. Patch vulnerabilities
   - Apply fixes to prevent re-infection
   - Close all attack vectors

4. Close unauthorized access
   - Revoke credentials
   - Close access points
   - Remove backdoors

5. Verification
   - Scan to confirm malware removed
   - Logs show no active compromise
   - Baseline restored
```

#### Phase 5: RECOVERY

**Goal:** Restore systems to normal operation safely.

```
Activities:
1. Restore from clean backups
   - Use backup from BEFORE compromise
   - Not from during compromise (might have malware)

2. Boot system
   - Restore OS and applications
   - Verify functionality

3. Restore data
   - Restore user files
   - Verify data integrity (checksums)

4. Reconnnect to network
   - Gradually bring systems online
   - Monitor for any issues

5. Validate recovery
   - Functional testing
   - Security scanning
   - User validation

Timeline: Hours to days depending on system complexity
```

#### Phase 6: LESSONS LEARNED

**Goal:** Learn from incident, prevent recurrence.

```
Activities:
1. Complete incident timeline
   - When was system compromised?
   - How was attacker in for so long?
   - What was the attack path?

2. Root cause analysis
   - What vulnerability was exploited?
   - Why wasn't it detected sooner?
   - Why did containment take so long?

3. Identify gaps
   - Monitoring gaps
   - Detection gaps
   - Response gaps

4. Implement improvements
   - Patch similar vulnerabilities
   - Upgrade monitoring
   - Improve playbooks
   - Update incident response plan

5. Document lessons
   - Share across organization
   - Update security baselines
   - Train team

6. Metrics
   - MTTD: How fast did we detect?
   - MTTR: How fast did we respond?
   - Cost: Impact to business
   - Prevention: Did improvements work?
```

### Incident Response Metrics

| Metric | Definition | Target |
|---|---|---|
| **MTTD (Mean Time To Detect)** | Average time from compromise to detection | < 24 hours (industry: 200+ days) |
| **MTTR (Mean Time To Respond)** | Average time from detection to containment | < 4 hours |
| **TTM (Time To Mitigate)** | Time from detection to full eradication | < 48 hours |
| **False Positive Rate** | Invalid alerts wasting resources | < 10% |
| **Cost per Incident** | Total business impact | Minimize |

---

## PART 16: BUSINESS CONTINUITY VS DISASTER RECOVERY

### Key Differences

| Aspect | Business Continuity (BC) | Disaster Recovery (DR) |
|---|---|---|
| **Goal** | Keep business running during disaster | Restore IT systems after disaster |
| **Scope** | Entire business operations | IT systems only |
| **Timeline** | Prevents downtime | Minimizes downtime |
| **Focus** | Critical functions | Critical systems |
| **Example** | Temporarily relocate office to other building | Restore databases from backup |

### Business Continuity Planning

```
Step 1: BUSINESS IMPACT ANALYSIS
├─ Identify critical processes
├─ Assess impact if unavailable
├─ Prioritize by criticality
└─ Example: Payment processing > marketing website

Step 2: CONTINUITY STRATEGY
├─ Backup locations
├─ Redundant systems
├─ Resource stockpiling
└─ Example: Backup office location, backup internet provider

Step 3: PLAN DEVELOPMENT
├─ Procedures for each critical function
├─ Communication procedures
├─ Escalation chains
└─ Document everything

Step 4: TESTING & DRILLS
├─ Tabletop exercises (discussion)
├─ Functional exercises (partial activation)
├─ Full-scale exercises (complete activation)
└─ Annual testing required

Step 5: TRAINING
├─ All staff understand their roles
├─ Drills to practice
├─ Updates when plan changes
└─ New hires trained
```

### Disaster Recovery Planning

```
RECOVERY TIME OBJECTIVE (RTO)
├─ Maximum acceptable downtime
├─ Example: "System must be back online within 4 hours"
├─ Shorter RTO = more expensive recovery options
└─ Cost increases exponentially for shorter RTOs

RECOVERY POINT OBJECTIVE (RPO)
├─ Maximum acceptable data loss
├─ Example: "Can lose no more than 1 hour of data"
├─ RPO relates to backup frequency
├─ Example: Hourly backups = 1-hour RPO

Example DR Plan:
System: Customer database
├─ RTO: 2 hours
├─ RPO: 15 minutes (backups every 15 min)
├─ Recovery method: Failover to backup data center
├─ Cost: $500K/year for 99.9% uptime SLA
```

### BC/DR Implementation

```
HOT SITE (Most expensive)
├─ Exact replica of production environment
├─ Real-time synchronization
├─ Can failover in minutes
├─ Cost: Very high
├─ RTO: < 1 hour
└─ Use for: Mission-critical systems

WARM SITE (Medium cost)
├─ Backup equipment, not fully configured
├─ Data synchronized daily
├─ Takes hours to activate
├─ Cost: Medium
├─ RTO: 4-8 hours
└─ Use for: Important systems

COLD SITE (Least expensive)
├─ Empty facility with basic infrastructure
├─ Manual setup required
├─ Takes days to activate
├─ Cost: Low
├─ RTO: 24+ hours
└─ Use for: Less critical systems
```

---

## PART 17: DATA PRIVACY REGULATIONS

### Major Data Privacy Laws

| Law | Region | Year | Focus | Penalties |
|---|---|---|---|---|
| **GDPR** | European Union | 2018 | Personal data protection | 4% of revenue or €20M |
| **CCPA** | California | 2020 | Consumer privacy | $2,500-$7,500 per violation |
| **HIPAA** | United States | 1996 | Health data | $100-$50,000 per violation |
| **PCI DSS** | International | 1996 | Credit card data | $5,000-$100,000+/month |
| **SOX** | United States | 2002 | Financial data | Criminal penalties |

### GDPR (General Data Protection Regulation)

**Scope:** Any organization processing EU residents' data (even if company not in EU).

**Key Principles:**
```
1. LAWFULNESS
   └─ Must have legal basis to process data

2. PURPOSE LIMITATION
   └─ Only use data for stated purpose

3. DATA MINIMIZATION
   └─ Only collect what's needed

4. ACCURACY
   └─ Keep data accurate and updated

5. STORAGE LIMITATION
   └─ Don't keep longer than necessary

6. INTEGRITY & CONFIDENTIALITY
   └─ Protect against unauthorized access

7. ACCOUNTABILITY
   └─ Demonstrate compliance
```

**Rights:**
- Right to access: Know what data is held
- Right to rectification: Correct inaccurate data
- Right to erasure ("Right to be forgotten"): Delete data
- Right to restrict processing: Limit use
- Right to data portability: Export data in standard format
- Right to object: Opt out of processing
- Rights related to automated decision making

**Penalties:**
- Up to 4% of global annual revenue
- Or €20 million (whichever is higher)
- Example: Meta fined $1.3 billion for violations

### CCPA (California Consumer Privacy Act)

**Scope:** Businesses collecting California residents' personal information.

**Key Rights:**
- Know what data is collected
- Delete collected data
- Opt-out of data sale
- Non-discrimination for exercising rights

**Penalties:**
- $2,500 per violation
- $7,500 per intentional violation
- Private right of action for data breaches

### HIPAA (Health Insurance Portability and Accountability Act)

**Scope:** Healthcare providers, health plans, healthcare clearinghouses.

**Protected Health Information (PHI):**
```
Cannot be disclosed without authorization:
- Medical records
- Billing information
- Mental health information
- Substance abuse treatment
- Genetic information

Permitted uses:
- Treatment
- Payment
- Healthcare operations
- Required by law
```

**Security Rule Requirements:**
- Administrative safeguards (policies, training)
- Physical safeguards (locks, cameras)
- Technical safeguards (encryption, access controls)

**Penalties:**
- $100-$50,000 per violation
- Up to $1.5 million per violation category per year

### PCI DSS (Payment Card Industry Data Security Standard)

**Scope:** Anyone processing, storing, or transmitting credit card information.

**Requirements (Simplified):**
1. Firewall
2. Strong credentials
3. Protect cardholder data
4. Encrypt transmission
5. Malware protection
6. Secure systems/applications
7. Access control
8. User identification
9. Restrict physical access
10. Logging and monitoring
11. Regular security testing
12. Information security policy

**Penalties:**
- Non-compliance fines: $5,000-$100,000 per month
- Card brand penalties: Up to $25,000 per month
- Individual assessments: $25-$100 per assessment
- Credit card company assessments

---

## PART 18: COMPLIANCE VS SECURITY

### Critical Distinction

| Aspect | Compliance | Security |
|---|---|---|
| **Definition** | Meeting legal/regulatory requirements | Actually reducing risk/preventing attacks |
| **Driven By** | Legal/regulatory mandates | Threat landscape, risk assessment |
| **Motivation** | Avoid fines, lawsuits | Protect organization |
| **Can you be compliant but insecure?** | YES - Comply with baseline but still vulnerable | No - Security includes defense |
| **Can you be secure but non-compliant?** | Technically yes, but risky legally | Yes - Go beyond minimum requirements |

### The Gap Between Compliance and Security

```
COMPLIANCE (Minimum Requirement):
├─ Follow regulations
├─ Meet audit requirements
├─ Document controls
└─ Pass external audit
Result: Technically compliant, may still be vulnerable

SECURITY (Risk-Based):
├─ Understand threat landscape
├─ Implement controls for actual threats
├─ Continuously monitor and adapt
└─ Go beyond minimum if needed
Result: Protected against realistic threats

Example:
Compliance says: 90-day password expiration
Research says: Long passwords, no expiration better
Secure organization: Ignores compliance guideline, uses longer password no expiration
Risk: Non-compliant but more secure

Example 2:
Compliance says: Annual security training
Secure organization: Quarterly training + simulated phishing + incident drills
Result: More secure, possibly non-compliant with minimum
```

### Best Practice: Compliance + Security

```
Goal: Be both compliant AND secure

Strategy:
1. Meet compliance minimums
2. Assess actual threats
3. Implement security for threats
4. Document everything
5. Exceed compliance if needed for security
6. Annual review and improvement

Result:
- Compliant: Pass audits
- Secure: Protected against threats
- Auditable: Documented justification for controls
```

---

## PART 19: DATA CLASSIFICATION

### Data Classification Levels

| Level | Sensitivity | Access | Protection | Example |
|---|---|---|---|---|
| **Public** | Low | Unrestricted | Minimal | Company website, marketing materials |
| **Internal** | Medium | Employees only | Moderate | Internal policies, internal communications |
| **Confidential** | High | Need-to-know | Strong | Customer data, financial records, plans |
| **Restricted** | Very High | Very limited | Maximum | Trade secrets, source code, security plans |

### Data Classification Implementation

```
Step 1: CREATE CLASSIFICATION POLICY
├─ Define levels and criteria
├─ Determine who can classify data
├─ Set protection requirements per level
└─ Establish review schedule

Step 2: IDENTIFY AND CLASSIFY DATA
├─ Inventory all data
├─ Classify by sensitivity
├─ Document location
└─ Track ownership

Step 3: IMPLEMENT PROTECTION
└─ For each level, implement:
   ├─ Encryption (at rest and in transit)
   ├─ Access controls
   ├─ Monitoring
   └─ Retention policies

Step 4: TRAIN EMPLOYEES
├─ How to classify data
├─ How to handle each level
├─ What not to do
└─ Annual refresh training

Step 5: AUDIT & MONITOR
├─ Verify proper classification
├─ Check compliance
├─ Update classifications as needed
└─ Report to management
```

---

## PART 20: AUDIT & ACCOUNTABILITY

### Types of Audits

| Audit Type | Conductor | Purpose | Frequency |
|---|---|---|---|
| **Internal Audit** | Internal team | Assess own controls | Annual/Quarterly |
| **External Audit** | Third-party | Independent assessment | Annual |
| **Compliance Audit** | Regulator/auditor | Verify regulatory compliance | Annually or per regulation |
| **Penetration Test** | Security firm | Test actual vulnerabilities | Annual/Quarterly |
| **Vulnerability Scan** | Automated tools | Find weaknesses | Continuous/Monthly |

### Audit Process

```
Step 1: PLANNING
├─ Define scope
├─ Identify systems to audit
├─ Schedule audit
└─ Communicate with stakeholders

Step 2: INFORMATION GATHERING
├─ Review policies
├─ Interview staff
├─ Examine logs
└─ Test controls

Step 3: TESTING
├─ Verify controls are operating
├─ Assess control effectiveness
├─ Identify gaps
└─ Document findings

Step 4: REPORTING
├─ Findings summary
├─ Risk assessment
├─ Remediation recommendations
└─ Executive summary

Step 5: REMEDIATION
├─ Fix identified issues
├─ Implement recommendations
├─ Verify fixes
└─ Report completion
```

---

## PART 21: VENDOR RISK MANAGEMENT

### What Is Vendor Risk?

**Definition:** Risk from third-party vendors and service providers.

### Vendor Risk Management Process

```
Step 1: IDENTIFY VENDORS
├─ Cloud providers
├─ SaaS applications
├─ Hardware suppliers
├─ Consulting firms
└─ Any external service provider

Step 2: ASSESS RISK
├─ What data do they access?
├─ How critical is their service?
├─ What's their security posture?
├─ What's their compliance status?
└─ Determine risk level: High, Medium, Low

Step 3: EVALUATE VENDOR SECURITY
├─ Request security questionnaire
├─ Review SOC 2 reports
├─ Verify certifications (ISO 27001, etc.)
├─ Check compliance (HIPAA, PCI DSS)
├─ On-site assessment for critical vendors
└─ Reference checks with current customers

Step 4: IMPLEMENT CONTROLS
├─ Contracts with security requirements
├─ Data processing agreements
├─ NDA (Non-Disclosure Agreement)
├─ SLA (Service Level Agreement) with uptime requirements
├─ Audit rights in contract
└─ Incident notification requirements

Step 5: CONTINUOUS MONITORING
├─ Annual risk reassessment
├─ Monitor vendor news (breaches, downtime)
├─ Security audits
├─ Review vendor compliance
└─ Update vendor list quarterly

Step 6: INCIDENT MANAGEMENT
├─ Vendor security incident procedures
├─ Notification requirements
├─ Remediation timelines
└─ Backup vendor if needed
```

---

## PART 22: CAREER PATHS & CERTIFICATIONS

### Security Career Paths

| Career Path | Focus | Skills | Salary |
|---|---|---|---|
| **Penetration Tester** | Offensive testing | Hacking, exploitation, tools | $100K-$180K |
| **Security Analyst** | Defensive monitoring | Log analysis, SIEM, detection | $80K-$140K |
| **Incident Responder** | Breach response | Forensics, malware, response | $90K-$160K |
| **Security Architect** | System design | Architecture, frameworks, risk | $120K-$200K |
| **Malware Analyst** | Reverse engineering | Assembly, debugging, tools | $100K-$170K |
| **Forensic Analyst** | Digital investigations | Disk forensics, memory, timeline | $90K-$150K |
| **DevSecOps Engineer** | Security in development | CI/CD, SAST, containerization | $110K-$190K |
| **CISO/Security Manager** | Leadership | Strategy, risk, budget, compliance | $150K-$300K+ |

### Certifications by Level

#### Entry Level (No prerequisites, assumes foundational knowledge)

| Cert | Provider | Focus | Prerequisites | Cost |
|---|---|---|---|---|
| **CompTIA Security+** | CompTIA | Foundational security | Network+ recommended | $400 exam |
| **CompTIA CySA+** | CompTIA | Cybersecurity analyst | Security+ | $400 exam |
| **CompTIA Network+** | CompTIA | Networking fundamentals | A+ | $400 exam |

#### Intermediate (Requires some experience)

| Cert | Provider | Focus | Prerequisites | Cost |
|---|---|---|---|---|
| **CEH (Certified Ethical Hacker)** | EC-Council | Offensive security basics | 2 years experience | $1,000 exam + course |
| **GCIH (GIAC Incident Handler)** | SANS/GIAC | Incident response | Security+ or equivalent | $3,000+ course + exam |
| **GPEN (GIAC Penetration Tester)** | SANS/GIAC | Penetration testing | Security experience | $3,000+ course + exam |

#### Advanced (Requires significant experience)

| Cert | Provider | Focus | Prerequisites | Cost | Value |
|---|---|---|---|---|---|
| **OSCP (Offensive Security Certified Professional)** | Offensive Security | Hands-on pentesting | Basic security knowledge | $999 course/exam | Highly respected |
| **CISSP (Certified Information Systems Security Professional)** | ISC2 | Information security management | 5 years experience | $749 exam | Executive level |
| **GXPN (GIAC Exploit Researcher)** | SANS/GIAC | Advanced exploitation | GPEN or equivalent | $3,000+ | Very specialized |

#### Specialized

| Cert | Provider | Focus | Cost |
|---|---|---|---|
| **GCFA (GIAC Forensic Analyst)** | SANS/GIAC | Digital forensics | $3,000+ |
| **GREM (GIAC Reverse Engineering Malware)** | SANS/GIAC | Malware analysis | $3,000+ |
| **GWEB (GIAC Web Penetration Tester)** | SANS/GIAC | Web security | $3,000+ |
| **GMOB (GIAC Mobile Device Security)** | SANS/GIAC | Mobile security | $3,000+ |

### Certification Path Recommendations

```
Security+ → CEH → OSCP
(Foundation) (Intermediate) (Hands-on)

OR

Security+ → GCIH → GXPN
(Foundation) (Incident Response) (Advanced Exploitation)

OR

Security+ → CySA+ → CISSP
(Foundation) (Analysis) (Management)
```

---

## PART 23: HOME LAB SETUP

### Why Build a Lab?

```
Benefits:
✓ Hands-on experience with tools
✓ Practice attacks in safe environment
✓ Test defenses before production
✓ Learn by doing
✓ Affordable way to build skills
✓ Experiment without breaking anything
```

### Lab Hardware Options

| Option | Cost | Power | Complexity |
|---|---|---|---|
| **Old Laptop/PC** | $100-500 | Low | Simple |
| **Raspberry Pi** | $35-100 | Very low | Simple |
| **Mini PC/NUC** | $200-600 | Medium | Medium |
| **Used Server** | $300-1000 | High | Complex |
| **Cloud (AWS/Azure)** | $20-100/month | Flexible | Medium |

### Lab Software Stack

```
HYPERVISOR (Virtual machine manager):
├─ VMware ESXi (free license available)
├─ Proxmox (open source, Linux)
├─ VirtualBox (free, personal use)
├─ Hyper-V (Windows)
└─ KVM (Linux)

VULNERABLE MACHINES (Practice targets):
├─ Metasploitable 2/3 (intentionally vulnerable Linux)
├─ DVWA (Damn Vulnerable Web Application)
├─ WebGoat (OWASP web security training)
├─ VulnHub (Free vulnerable VMs)
├─ HackTheBox (Online platform, free and paid)
└─ TryHackMe (Beginner-friendly challenges)

ATTACKER TOOLS:
├─ Metasploit (exploitation framework)
├─ Burp Suite Community (web testing)
├─ Wireshark (packet analysis)
├─ Kali Linux (pre-installed tools)
└─ ParrotOS (alternative pentesting OS)

INFRASTRUCTURE:
├─ pfSense (firewall/router, free)
├─ Security Onion (IDS/NSM, free)
├─ ELK Stack (logging/SIEM, free)
├─ Splunk (SIEM, free trial)
└─ Active Directory lab (Windows domain)
```

### Recommended Lab Architecture

```
┌─────────────────────────────────────┐
│      Host Machine (Your PC)         │
│      Running Hypervisor             │
└────────────────────┬────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
    ┌────────┐  ┌────────┐  ┌────────┐
    │ Kali   │  │ Metasploit │ DVWA │
    │(Attacker)│ (Target) │(Web Target)
    └────────┘  └────────┘  └────────┘
        │            │            │
        └────────────┼────────────┘
                     │
                  (Network)
                     │
            ┌────────┴────────┐
            │                 │
          ▼                 ▼
      ┌─────────┐      ┌─────────┐
      │ pfSense │      │Security │
      │(Firewall)│     │Onion(IDS)
      └─────────┘      └─────────┘

Note: All on same host machine
Using virtual network (no real hardware needed)
```

---

## PART 24: LEARNING RESOURCES

### Online Practice Platforms

| Platform | Focus | Cost | Best For |
|---|---|---|---|
| **HackTheBox** | Realistic pentesting | Free tier available | Realistic labs |
| **TryHackMe** | Guided learning paths | Free with ads | Beginners |
| **PentesterLab** | Web application security | Paid ($50-200/year) | Web security |
| **OverTheWire** | Wargames & CTFs | Free | Fundamentals |
| **VulnHub** | Vulnerable VMs | Free | Practice enumeration |

### Conferences & Events

| Event | Type | Focus | Attendance |
|---|---|---|---|
| **DEF CON** | Conference | Largest hacker conference | 20,000+ |
| **Black Hat** | Conference | Professional security | 8,000+ |
| **SANS Cyber Aces** | Training | Free online tutorials | Online |
| **BSides** | Local events | Community-driven | Varies by city |
| **RSA Conference** | Conference | Enterprise security | 40,000+ |

### Recommended Books

```
1. "The Art of Exploitation" - Jon Erickson
   └─ Learn exploitation fundamentals

2. "The Web Application Hacker's Handbook" - Stuttard & Pinto
   └─ Comprehensive web security guide

3. "The Hacker Playbook 3" - Peter Kim
   └─ Practical pentesting scenarios

4. "Metasploit: The Penetration Tester's Guide"
   └─ Metasploit framework mastery

5. "Practical Malware Analysis" - Sikorski & Honig
   └─ Reverse engineering malware

6. "The Cyber Skill Gap" - Various
   └─ Career advice for security
```

---

## PART 25: ETHICAL CONSIDERATIONS & BEST PRACTICES

### Legal & Ethical Requirements

```
CRITICAL RULES:

1. AUTHORIZATION
   ✓ Always have written permission
   ✓ Know scope and boundaries
   ✓ Stay within authorized testing
   ✗ Never test without approval
   ✗ Never exceed scope

2. CONFIDENTIALITY
   ✓ Protect client data and findings
   ✓ Sign NDA (Non-Disclosure Agreement)
   ✓ Secure reports and findings
   ✗ Never share findings with others
   ✗ Never disclose vulnerabilities publicly

3. RESPONSIBLE DISCLOSURE
   ✓ Report vulnerabilities to vendor first
   ✓ Give time to patch (90 days typical)
   ✓ Then public disclosure if not fixed
   ✗ Never exploit for personal gain
   ✗ Never public "zero-day" before vendor fix

4. LEGAL COMPLIANCE
   ✓ Understand laws in your jurisdiction
   ✓ Comply with regulations (GDPR, CCPA)
   ✓ Document everything
   ✗ Never break laws, even for security
   ✗ Never exceed your legal authority
```

### Professional Documentation Standards

```
Every engagement should document:

1. SCREENSHOTS
   └─ Evidence of findings with timestamps

2. COMMANDS USED
   └─ Exact syntax for reproducibility

3. TIMESTAMPS
   └─ When each action occurred

4. IMPACT ASSESSMENT
   └─ Business risk of vulnerability

5. REMEDIATION STEPS
   └─ Clear, actionable fix instructions

6. EXECUTIVE SUMMARY
   └─ Non-technical overview for leadership

7. DETAILED FINDINGS
   └─ Technical details for IT team
```

---

## PART 26: CONTINUOUS IMPROVEMENT & CULTURE

### After Action Reviews (AARs)

```
After incident/test/exercise:

1. GATHER TEAM
   └─ All involved parties

2. DISCUSS WHAT HAPPENED
   ├─ Factual timeline
   ├─ Actions taken
   └─ Timeline of events

3. DISCUSS WHAT WENT WELL
   ├─ Effective actions
   ├─ Good coordination
   └─ Positive outcomes

4. DISCUSS WHAT COULD IMPROVE
   ├─ Gaps in response
   ├─ Communication issues
   └─ Tools or training needed

5. ACTION ITEMS
   ├─ Assign responsibility
   ├─ Set deadlines
   └─ Track completion

6. DOCUMENT & SHARE
   └─ Organizational learning
```

### Purple Team Exercises

```
PURPLE TEAM = Red Team + Blue Team

Red Team: Attacks (offensive)
Blue Team: Defends (defensive)
Purple Team: Collaborate to improve

Benefits:
✓ Red learns defensive thinking
✓ Blue learns attack thinking
✓ Builds communication
✓ Practical learning
✓ Finds real gaps

Process:
1. Plan exercise
2. Red team attacks
3. Blue team defends
4. Debrief together
5. Improve defenses
6. Repeat to verify fixes
```

### Building a Security Culture

```
Goal: Security mindset across organization

Steps:
1. LEADERSHIP COMMITMENT
   └─ Security budget and support from top

2. TRAINING & AWARENESS
   ├─ Annual security training
   ├─ Quarterly simulated phishing
   ├─ Regular updates on threats
   └─ Certification paths for staff

3. PSYCHOLOGICAL SAFETY
   ├─ Encourage reporting of issues
   ├─ No blame for honest mistakes
   ├─ Reward security mindset
   └─ Learn from failures

4. POLICIES & ENFORCEMENT
   ├─ Clear security policies
   ├─ Consistent enforcement
   ├─ Consequences for violations
   └─ Regular review & updates

5. METRICS & REPORTING
   ├─ Track KPIs
   ├─ Report to leadership
   ├─ Show trends over time
   └─ Celebrate improvements
```

---

## PART 27: INTELLIGENCE AGENCIES & THREAT ACTORS

### Five Eyes Alliance

**Definition:** Intelligence sharing agreement between five major English-speaking countries.

**Members:**
1. **United States** (NSA)
2. **United Kingdom** (GCHQ)
3. **Canada** (CSE)
4. **Australia** (ASD)
5. **New Zealand** (GCSB)

**Purpose:** Share signals intelligence, cybersecurity threats, threat actor information.

**Impact on Cybersecurity:**
- Coordinated response to threats
- Shared threat intelligence
- Joint cyber operations
- Common standards and practices

---

### GRU (Main Intelligence Directorate) - Russian Military Intelligence

**Full Name:** Glavnoye Razvedyvatelnoye Upravleniye

**Focus:** Military intelligence and cyber operations.

#### GRU Cyber Units

**Unit 26165 (Fancy Bear / APT28)**
```
Known for:
- Spear phishing campaigns
- Targeting government, military, defense contractors
- Advanced social engineering
- Attribution: DNC hack (2016), Ukraine operations
- Tools: Poison Ivy, X-Agent
```

**Unit 74455 (Sandworm / APT74)**
```
Known for:
- Destructive attacks
- Targeting critical infrastructure
- Power grid attacks (Ukraine 2015/2016)
- Notpetya ransomware
- Tools: NotPetya, BlackEnergy, VPNFilter
- Extremely sophisticated operations
```

**DUNE**
- Codename for GRU cyber operations
- Umbrella organization for cyber attacks
- Highly classified

---

### APT Group Naming Conventions

**How APT Groups Get Names:**

```
APT groups don't name themselves
Security companies assign names

NAMING SCHEMES:

FireEye / Mandiant:
├─ APT1 (Comment Crew, China)
├─ APT28 (Fancy Bear, Russia)
├─ APT29 (Cozy Bear, Russia)
└─ APT41 (Wizard Spider, China)

CrowdStrike:
├─ Bears = Russia
│  ├─ Fancy Bear (APT28)
│  └─ Cozy Bear (APT29)
├─ Pandas = China
│  ├─ Eager Panda
│  └─ Samurai Panda
└─ Kittens = Iran
   ├─ Gorgon Kittens
   └─ Persian Kittens
```

**Important:** APT groups don't call themselves these names. Names are **assigned** by security companies based on observed behavior and attribution.

---

## PART 28: LOGGING & ACCOUNTABILITY (EXPANDED)

### What to Log

```
AUTHENTICATION LOGS:
├─ Login attempts (successful and failed)
├─ Login source IP address
├─ Login timestamp
├─ Failed login attempts
└─ Account lockouts

AUTHORIZATION LOGS:
├─ Access to sensitive files
├─ Changes to permissions
├─ Grant/revoke of roles
└─ Privilege escalation attempts

ACTION LOGS:
├─ File modifications
├─ Configuration changes
├─ Database queries
├─ System command execution
└─ Data export/download

SECURITY LOGS:
├─ Firewall blocks
├─ IDS/IPS alerts
├─ Antivirus detections
├─ Account disables
└─ Password changes
```

### SIEM (Security Information & Event Management)

**Definition:** Central system that collects, analyzes, and correlates logs from across the organization.

```
Logging without SIEM:
- Logs on each system
- Attacker can delete local logs
- No correlation
- No real-time alerts
- Manual analysis

Logging with SIEM:
- Logs sent to central location
- Immutable storage
- Automatic correlation
- Real-time alerts
- Forensics possible
```

---

## PART 29: SEPARATION OF DUTIES (EXPANDED)

### What Is Separation of Duties?

**Definition:** Critical functions are divided among multiple people so no single person can cause major damage.

### Implementation Examples

#### Financial Controls

```
FRAUD PREVENTION:

Without SoD:
Accountant = Write check + Approve check + Sign check
└─ Can embezzle by writing check to self

With SoD:
Person A = Request payment
Person B = Approve payment (manager verifies)
Person C = Process payment (write check)
Person D = Sign check (requires second signature)
Person E = Reconcile (auditor verifies)

Result: Fraud requires 5 people to collude
```

#### IT System Access

```
PRODUCTION DEPLOYMENT:

Without SoD:
DevOps = write code + review + deploy
└─ Can inject malicious code

With SoD:
Developer = write code
Code reviewer = different person reviews
Test engineer = run tests
DevOps = deploy to staging
Manager = approve production
Operations = execute production

Result: Multiple validation steps
```

---

## PART 30: ACCEPTABLE RISK

### What Is Acceptable Risk?

**Definition:** The level of risk an organization is willing to tolerate.

### Risk Acceptance Examples

#### Example 1: DDoS Attack

```
Risk Assessment:
├─ Likelihood: 10% annually
├─ Impact: $100,000 (4 hours downtime)
├─ Risk: 0.1 × $100K = $10K equivalent

Mitigation Options:
1. DDoS protection ($50K/year) - Reduces to 1%
2. Do nothing and accept risk
3. Transfer via insurance

Decision: Accept risk (mitigation too expensive)
```

#### Example 2: Lightning Strike

```
Risk Assessment:
├─ Likelihood: 0.01% (once per 10,000 years)
├─ Impact: $50 million (complete loss)
├─ Risk: 0.0001 × $50M = $5K equivalent

Decision: Accept risk
Reasoning: Likelihood extremely low, mitigation not cost-effective
```

---

## PART 31: SECURITY AWARENESS TRAINING

### What Is Security Awareness Training?

**Definition:** Education program to reduce human error and security mistakes.

### Why Training Matters

```
Statistics:
- 88% of breaches involve human factor
- Phishing success rate: 3-10%
- Social engineering: Works 70% of time
- Training reduces phishing click rate: 10% → 3%
```

### Training Topics

#### 1. Phishing Awareness

```
Red Flags:
✓ Sender email doesn't match company domain
✓ Urgent language ("Immediate action required!")
✓ Generic greeting ("Dear User")
✓ Request for passwords
✓ Suspicious links
✓ Too good to be true offers

Simulated Phishing:
- Send fake emails monthly
- Track who clicks/enters credentials
- Train those who fail
- Measure improvement
```

#### 2. Password Safety

```
What NOT to do:
✗ Write passwords on sticky notes
✗ Share passwords
✗ Use same password everywhere
✗ Use simple passwords

What TO do:
✓ Use password manager
✓ Create unique, complex passwords
✓ Enable MFA
✓ Never share
```

#### 3. Social Engineering

```
Techniques:
- Pretexting ("I'm IT, need your password")
- Tailgating (follow through door)
- Baiting (USB drive in parking lot)
- Quid pro quo ("Fix your computer for password")

Defense:
✓ Verify identity directly
✓ Never give password
✓ Report suspicious calls
```

---

## PART 32: CHANGE MANAGEMENT

### What Is Change Management?

**Definition:** Controlled process for making system changes.

### Change Management Process

```
Step 1: REQUEST
- What change?
- Why needed?
- When needed?

Step 2: IMPACT ANALYSIS
- What systems affected?
- What could break?
- How to rollback?

Step 3: APPROVAL
- Technical review
- Manager approval
- Security review
- Final approval

Step 4: SCHEDULING
- Pick maintenance window
- Notify stakeholders
- Backup existing state
- Prepare rollback

Step 5: EXECUTION
- Apply change
- Verify functionality
- Verify security

Step 6: DOCUMENTATION
- Record what changed
- Document issues
- Update baseline
```

### Emergency Changes

```
NORMAL: 72 hours, full approval
EMERGENCY: Immediate, verbal approval

Use When:
✓ Security incident occurring now
✓ System critical and down
✓ Vulnerability actively exploited
```

---

## PART 33: GOVERNANCE

### What Is Security Governance?

**Definition:** How security is directed, managed, and overseen at leadership level.

**Key Difference:**
- **Management:** Day-to-day operations (tactics)
- **Governance:** Strategic decisions (strategy)

### Governance Components

#### 1. Policies & Procedures

```
Policies (What):
- Written rules and guidelines
- Approved by leadership
- Enforced consistently

Procedures (How):
- Step-by-step instructions
- Who is responsible
- Timeline
```

#### 2. Strategy

```
3-5 year vision:
- Goals and objectives
- Priorities
- Budget allocation
- Roadmap
```

#### 3. Risk Oversight

```
Board/Leadership Reports (Quarterly):
✓ Patch compliance rate
✓ Critical vulnerabilities
✓ Security incidents
✓ Training completion
✓ Audit findings
✓ Compliance status
```

#### 4. CISO Role

**CISO = Chief Information Security Officer**

```
Responsibilities:
- Develop security strategy
- Manage security budget
- Oversee security team
- Report to board/CEO
- Risk assessment
- Compliance oversight
- Incident response authorization
```

---

## KEY TAKEAWAYS

### Fundamental Principles

1. **Security is a journey, not a destination**
   - Threats continuously evolve
   - Must continuously improve

2. **Defense in Depth - No single control is perfect**
   - Layer multiple controls
   - If one fails, others protect

3. **Think like an attacker to defend effectively**
   - Understand attacker motivation
   - Anticipate attack paths
   - Test your defenses

4. **People are often the weakest link**
   - Social engineering works
   - Training is critical
   - Culture matters

5. **Compliance ≠ Security**
   - Meet minimums but go beyond
   - Risk-based approach
   - Security should exceed compliance

6. **Assume breach mentality**
   - Act as if already compromised
   - Design for rapid detection/recovery
   - Zero trust architecture

7. **Document everything**
   - Evidence for audits
   - Knowledge for future
   - Proof of diligence

8. **Never stop learning**
   - Field evolves quickly
   - New threats emerge
   - Certification paths exist

### Action Items

```
FOR INDIVIDUALS:
□ Understand CIA Triad
□ Know risk assessment process
□ Get first certification (Security+)
□ Build a home lab
□ Practice on HackTheBox/TryHackMe
□ Read security books
□ Follow threat intelligence feeds
□ Join local BSides community

FOR ORGANIZATIONS:
□ Risk assessment
□ Implement defense in depth
□ Create security policies
□ Security awareness training
□ Incident response plan
□ Establish metrics/KPIs
□ Regular audits
□ Vendor risk management
□ Continuous improvement culture
```

---

## STUDY CHECKLIST - SECTION 10: COMPLIANCE, GOVERNANCE & BUSINESS SECURITY

### Fundamentals
- [ ] What is the difference between information security and cybersecurity?
- [ ] What are the three pillars of CIA Triad?
- [ ] What is the difference between threat, vulnerability, and risk?
- [ ] What is the formula for risk calculation?
- [ ] What are preventive, detective, and corrective controls?
- [ ] What is defense in depth?
- [ ] What is principle of least privilege (PoLP)?
- [ ] What is the AAA model?

### Frameworks & Standards
- [ ] What is NIST Cybersecurity Framework?
- [ ] What are the 5 NIST CSF functions?
- [ ] What is ISO 27001?
- [ ] What are CIS Controls?
- [ ] What is COBIT?
- [ ] What is PCI DSS and who needs it?
- [ ] What is MITRE ATT&CK?
- [ ] What are MITRE tactics vs techniques?
- [ ] What are threat groups and APTs?

### Risk Management
- [ ] What is risk assessment process?
- [ ] How do you identify assets?
- [ ] How do you identify threats?
- [ ] How do you identify vulnerabilities?
- [ ] How do you analyze impact?
- [ ] How do you determine likelihood?
- [ ] What are 4 risk treatment options?
- [ ] What is a security baseline?

### Governance & Policy
- [ ] What is a security policy?
- [ ] What is Acceptable Use Policy (AUP)?
- [ ] What is password policy?
- [ ] What is incident response policy?
- [ ] What is data classification policy?
- [ ] What is access control policy?
- [ ] What is patch management?
- [ ] What is change management?

### Incident Response
- [ ] What are 6 phases of incident response?
- [ ] What is preparation phase?
- [ ] What is identification/detection?
- [ ] What is containment?
- [ ] What is eradication?
- [ ] What is recovery?
- [ ] What is lessons learned phase?
- [ ] What is MTTD (Mean Time To Detect)?
- [ ] What is MTTR (Mean Time To Respond)?

### Business Continuity & DR
- [ ] What is business continuity?
- [ ] What is disaster recovery?
- [ ] What is RTO (Recovery Time Objective)?
- [ ] What is RPO (Recovery Point Objective)?
- [ ] What is hot site vs warm site vs cold site?
- [ ] What is BCDR plan?

### Compliance & Privacy
- [ ] What is difference between compliance and security?
- [ ] What is GDPR?
- [ ] What is CCPA?
- [ ] What is HIPAA?
- [ ] What is SOX?
- [ ] What are GDPR fines?
- [ ] What is data privacy?
- [ ] What is data classification?
- [ ] What are vendor risk management?

### Zero Trust & Modern Security
- [ ] What is zero trust model?
- [ ] What are zero trust principles?
- [ ] What is "assume breach"?
- [ ] What is microsegmentation?
- [ ] What is ZTNA (Zero Trust Network Access)?

### Career & Learning
- [ ] What are security career paths?
- [ ] What is CompTIA Security+?
- [ ] What is OSCP?
- [ ] What is CEH?
- [ ] What is CISSP?
- [ ] What are learning platforms (HackTheBox, TryHackMe)?
- [ ] What are security conferences?
- [ ] How do you build a home lab?

### Audit & Accountability
- [ ] What is internal audit?
- [ ] What is external audit?
- [ ] What is compliance audit?
- [ ] What is logging and accountability?
- [ ] What is separation of duties?
- [ ] What is audit process?

### Ethics & Best Practices
- [ ] What are ethical hacking requirements?
- [ ] What is responsible disclosure?
- [ ] What is authorization requirement?
- [ ] What are documentation standards?
- [ ] What is after action review (AAR)?
- [ ] What is purple team?

---

**Total Study Questions:** 200+ concepts to master