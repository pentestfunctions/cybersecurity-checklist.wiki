# 🔐 SECTION 8: AUTHENTICATION SYSTEMS

---

## PART 1: AUTHENTICATION FUNDAMENTALS

### What Is Authentication?

**Authentication** is the process of verifying that someone or something is who or what it claims to be. It answers the question: "Who are you?"

**Key Distinction:**
- **Authentication:** Verifying identity (who you are)
- **Authorization:** Granting permissions (what you can do)
- **Accounting:** Tracking what was done (audit trail)

---

## PART 2: AUTHENTICATION FACTORS

### What Are Authentication Factors?

**Authentication factors** are methods used to prove identity. Strong security uses multiple factors.

### Single-Factor Examples (Weak)

| Factor Type | Example | Vulnerabilities |
|-------------|---------|-----------------|
| Password only | "MyPassword123" | Guessing, phishing, brute force |
| PIN only | "1234" | Limited character space; easily guessed |
| Security question | "What's your mother's maiden name?" | Public information; easy to guess |

---

## PART 3: FIVE AUTHENTICATION FACTORS

### Authentication Factors (Original Reference)

| Factor Type | Example |
|-------------|---------|
| **Something you know** | Password, PIN, security question |
| **Something you have** | Phone, hardware token, smart card |
| **Something you are** | Fingerprint, facial recognition, iris scan |
| **Somewhere you are** | GPS location, IP address geolocation |
| **Something you do** | Behavior patterns, typing speed |

### The Five Categories of Authentication Factors (Expanded)

| Factor Type | Category | Example | Strength |
|-------------|----------|---------|----------|
| **Knowledge Factor** | Something you **know** | Password, PIN, security question, passphrase | ⚠️ Weak alone |
| **Possession Factor** | Something you **have** | Phone, security key, smart card, hardware token | ✅ Stronger |
| **Inherence Factor** | Something you **are** | Fingerprint, facial recognition, iris scan, voice pattern | ✅ Strongest |
| **Location Factor** | Somewhere you **are** | GPS location, IP address, geolocation | ⚠️ Can be spoofed |
| **Behavior Factor** | Something you **do** | Typing speed, mouse movement, keystroke dynamics, behavioral patterns | ⚠️ Emerging |

### Factor Details

#### Knowledge Factor (Something You Know)
**Definition:** Information only you should know.

**Examples:**
- Passwords (preferred: 16+ characters, mixed case, numbers, symbols)
- PIN codes (4-6 digits, longer is better)
- Security questions ("What's your first pet's name?")
- Passphrase (multiple words connected)

**Vulnerabilities:**
- Phishing attacks
- Dictionary attacks
- Brute force attacks
- Shoulder surfing
- Keylogging malware
- Weak passwords
- Password reuse across sites

**Best Practices:**
- Use unique, complex passwords
- Change passwords regularly
- Never share passwords
- Use password managers
- Enable password recovery options

---

#### Possession Factor (Something You Have)
**Definition:** A physical or digital object only you possess.

**Physical Examples:**
- Hardware security key (YubiKey, Google Titan)
- Smart card
- Contactless card
- RSA SecurID token
- Hardware token generator

**Digital Examples:**
- Mobile phone (SMS, authenticator app)
- Email account
- Backup codes
- Certificate stored on device

**Vulnerabilities:**
- Loss or theft of device
- SIM swapping (phone number takeover)
- Malware on device
- Phishing for codes
- Interception during transmission

**Advantages:**
- Cannot be guessed
- Cannot be phished (hardware keys)
- Portable and convenient
- Works offline (some methods)

---

#### Inherence Factor (Something You Are)
**Definition:** Biometric characteristics unique to you.

**Biometric Types:**

| Biometric | How It Works | Accuracy | Spoofing Risk |
|-----------|------------|----------|---------------|
| **Fingerprint** | Scan ridge patterns on fingertips | High (99%+) | Medium (fake fingerprints, silicone molds) |
| **Facial Recognition** | Map facial features (distance between eyes, nose shape, etc.) | High (98%+) | Medium (photos, deepfakes, masks) |
| **Iris/Retina Scan** | Map blood vessel patterns in eye | Very High (99.9%+) | Low (difficult to fake) |
| **Voice Recognition** | Analyze voice patterns and characteristics | Medium-High (95%+) | Medium-High (voice cloning, recordings) |
| **Palm Vein** | Map vein patterns in palm | Very High (99.8%+) | Very Low (subsurface, difficult to replicate) |
| **Gait Recognition** | Analyze walking patterns | Medium (85-95%) | Low (difficult to replicate gait) |

**Vulnerabilities:**
- Biometrics cannot be changed (unlike passwords)
- Spoofing attacks (fake fingerprints, deepfakes)
- Privacy concerns (tracking, storage)
- Liveness detection bypass
- Presentation attacks (dummy fingers, video replay)

**Advantages:**
- Cannot be forgotten
- Difficult to guess or brute force
- User-friendly (no memorization)
- Difficult to impersonate
- Cannot be shared

---

#### Location Factor (Somewhere You Are)
**Definition:** Authenticating based on physical or network location.

**Location Methods:**

| Method | How It Works | Accuracy |
|--------|------------|----------|
| **GPS** | Global Positioning System coordinates | Medium (5-30 meters accuracy) |
| **IP Geolocation** | Map IP address to location | Low-Medium (can be spoofed, VPN) |
| **Cell Tower Triangulation** | Calculate position from nearby towers | Medium (varies) |
| **WiFi Positioning** | Use nearby WiFi networks for location | Medium (within building) |

**Example:**
- "Login only from USA-based IP addresses"
- "Approve login from detected location"

**Vulnerabilities:**
- GPS spoofing (fake GPS signals)
- VPN bypass
- IP spoofing
- Legitimate travel (false rejection)

**Use Cases:**
- Conditional access policies
- Geographic access controls
- Unusual location detection

---

#### Behavior Factor (Something You Do)
**Definition:** Authenticating based on behavioral patterns.

**Behavior Methods:**

| Behavior | How It Works | Accuracy |
|----------|------------|----------|
| **Keystroke Dynamics** | Analyze typing speed, rhythm, pauses between keys | Medium (70-95%) |
| **Mouse Movement** | Track mouse speed, acceleration, patterns | Medium (varies) |
| **Swipe Pattern** | Analyze pattern on touchscreen unlock | Medium (varies) |
| **Walking Gait** | Analyze how person walks | Medium (85-95%) |
| **Typing Pressure** | Measure pressure while typing on touchscreen | Medium (varies) |

**Example:**
- Anomaly detection: If user suddenly types 50% slower than usual, request additional verification

**Vulnerabilities:**
- False positives (legitimate variation in behavior)
- False negatives (impersonator mimics behavior)
- Behavioral changes over time
- Stress affects behavior

**Advantages:**
- Passive authentication (no user action required)
- Continuous verification possible
- Difficult to impersonate
- Non-intrusive

**Use Cases:**
- Continuous authentication
- Fraud detection
- Anomaly detection
- Supplementary factor

---

## PART 4: MULTI-FACTOR AUTHENTICATION (MFA)

### What Is Multi-Factor Authentication?

**MFA (Multi-Factor Authentication)** requires two or more authentication factors, significantly increasing security beyond single-factor authentication.

**Security Increase:**
- 1 factor: Easy to compromise (guessing, theft, etc.)
- 2 factors: Exponentially harder (attacker needs both)
- 3+ factors: Even more difficult to compromise

### Why MFA Matters

**Statistics:**
- 99.9% of account breaches have no MFA
- MFA blocks 99.9% of automated attacks
- Even weak MFA (like SMS) is vastly better than no MFA

---

### 2FA (Two-Factor Authentication)

**2FA** requires exactly two factors from different categories.

#### Common 2FA Combinations

| Combination | Factors | Example | Security Level |
|-------------|---------|---------|-----------------|
| **Know + Have** | Password + Phone code | Password + SMS code | ⚠️ Medium |
| **Know + Have** | Password + Security key | Password + YubiKey | ✅ Very Strong |
| **Know + Are** | Password + Fingerprint | Password + fingerprint unlock | ✅ Strong |
| **Have + Are** | Security key + Fingerprint | Phone + biometric unlock | ✅ Strong |
| **Know + Know** | Password + PIN | Login credentials + PIN | ⚠️ Weak (same factor type) |

**Best Combination:** Know + Have (password + hardware key) = strongest practical security

---

### 3FA (Three-Factor Authentication)

**3FA** requires three factors from different categories.

#### 3FA Example
```
Login to banking system:
1. Enter password (Know)
2. Insert smartcard (Have)
3. Scan fingerprint (Are)
```

**Use Cases:**
- High-security government facilities
- Financial institutions
- Military systems
- Healthcare (HIPAA compliance)

**Tradeoff:** Security vs. convenience (more factors = more friction)

---

## PART 5: COMMON 2FA METHODS

### SMS OTP (One-Time Password)

**How It Works:**
```
1. User enters username and password
2. Server generates random 6-digit code
3. Server sends code via SMS to registered phone
4. User receives text message
5. User enters code in login form
6. Server verifies code matches
7. Access granted (if code correct and not expired)
```

**Implementation:**
- Code expires after 5-10 minutes
- Code is single-use (cannot reuse same code)
- Code is 6-8 digits (1 million to 100 million possibilities)

**Advantages:**
- ✅ Works on any phone (no app needed)
- ✅ Widely supported
- ✅ User-friendly
- ✅ Cost-effective for providers

**Vulnerabilities:**
- ⚠️ **SIM Swapping:** Attacker convinces carrier to move your number to their SIM
- ⚠️ **SMS Interception:** Attacker intercepts SMS on network (rare but possible)
- ⚠️ **Phishing:** User enters code on fake phishing site
- ⚠️ **Malware:** Malware reads SMS messages
- ⚠️ **SS7 Attacks:** Exploit cellular network vulnerabilities to intercept SMS
- ⚠️ **Social Engineering:** Attacker tricks carrier into swapping SIM

**Security Rating:** ⚠️ Weak

**NIST Recommendation:** Deprecated for security-critical applications; acceptable for general use with other controls.

**Real-World Attack - SIM Swap:**
```
1. Attacker finds your phone number
2. Attacker calls mobile carrier (social engineering)
3. Attacker claims to be you, says phone is lost
4. Carrier transfers your number to attacker's SIM
5. Your number now routes to attacker's phone
6. Attacker receives SMS codes for your accounts
7. Attacker logs in to your accounts
8. You're locked out of your accounts
```

---

### Email OTP

**How It Works:**
```
1. User enters username and password
2. Server generates random code
3. Server sends code via email
4. User checks email inbox
5. User enters code in login form
6. Server verifies code matches
7. Access granted
```

**Advantages:**
- ✅ Widely supported
- ✅ Familiar to users
- ✅ Works on any device with email
- ✅ Usually no time limit (or longer than SMS)

**Vulnerabilities:**
- ⚠️ **Email Account Compromise:** If email hacked, attacker sees code
- ⚠️ **Phishing:** Attacker phishes email credentials
- ⚠️ **Malware:** Keylogger steals email password
- ⚠️ **Email Forwarding:** Attacker sets up forwarding rule
- ⚠️ **Delayed Delivery:** Email might not arrive quickly
- ⚠️ **Account Recovery:** If email recoverable, attacker can access it

**Security Rating:** ⚠️ Medium (depends on email security)

**Best Practice:** Email OTP should require additional verification (not just email access).

---

### TOTP (Time-based One-Time Password)

**TOTP Standard:** RFC 6238

**How It Works:**

```
1. Shared secret between server and user (encoded in QR code)
2. Authenticator app on user's phone
3. App generates 6-digit code based on current time
4. Code changes every 30 seconds
5. User enters current code during login
6. Server generates same code using current time and secret
7. If codes match, access granted
8. Code expires after 30 seconds
```

**Time Synchronization:**
- Both server and phone must have accurate time (within 30 seconds)
- Usually syncs automatically via NTP (Network Time Protocol)

**Implementation Example:**

```
Shared Secret: JBSWY3DPEBLW64TMMQ======

Time Window 1 (0:00-0:30): Code = 123456
Time Window 2 (0:30-1:00): Code = 234567
Time Window 3 (1:00-1:30): Code = 345678
```

**Popular TOTP Applications:**
- Google Authenticator (free, offline)
- Microsoft Authenticator (sync across devices)
- Authy (backup codes, device sync)
- FreeOTP (open source)
- 1Password (password manager with TOTP)
- LastPass (password manager with TOTP)

**Advantages:**
- ✅ **Strongest common 2FA method**
- ✅ Offline (no internet needed)
- ✅ Phone-based (always have it)
- ✅ No SMS interception risk
- ✅ No SIM swap risk
- ✅ Works on any phone
- ✅ Fast and convenient

**Vulnerabilities:**
- ⚠️ **Phone Loss:** If phone lost, cannot login (mitigated with backup codes)
- ⚠️ **Malware on Phone:** Malware can read TOTP codes in real-time
- ⚠️ **Account Recovery:** If phone lost and backup codes lost, account recovery is difficult
- ⚠️ **Time Skew:** If phone time very wrong, codes don't match
- ⚠️ **QR Code Phishing:** Attacker replaces QR code with their own secret
- ⚠️ **Screen Sharing:** If user shares screen while entering code, attacker sees code

**Security Rating:** ✅ Strong

**NIST Recommendation:** Approved for security-critical applications.

**Backup Codes:**
- Server generates 10 backup codes when setting up TOTP
- User stores in secure location
- Each code is single-use
- If phone lost, use backup code to regain access

**Example Backup Code:**
```
ABC-DEF-GHI-JKL-MNO
Each code = single use
Cannot be reused
```

**TOTP Setup Process:**
```
1. Service generates shared secret (random 20-byte value)
2. Service encodes secret in QR code
3. User opens authenticator app
4. User scans QR code
5. App stores shared secret
6. App starts generating 6-digit codes
7. User is shown 10 backup codes
8. User stores backup codes securely
9. TOTP is now active
10. Next login requires TOTP code
```

---

### HOTP (HMAC-based One-Time Password)

**HOTP Standard:** RFC 4226

**How It Works:**

```
1. Shared secret between server and user
2. Hardware token (or app) has counter = 0
3. Token generates: HMAC(secret, counter) = 6-digit code
4. User enters code during login
5. Server generates same code: HMAC(secret, counter)
6. If codes match, both server and token increment counter
7. Counter = 1, next code uses different counter
8. Code is valid once per counter increment
```

**Counter-Based vs. Time-Based:**
```
TOTP:  Same code for 30 seconds (time-based)
HOTP:  New code each time (counter-based)
```

**Hardware Tokens:**
- Display 6-8 digit code
- Counter increments with button press or automatically
- No battery (some models) or long battery life (years)
- Never connects to internet
- Physically harder to compromise than phone

**Advantages:**
- ✅ Works offline indefinitely
- ✅ Physical token cannot be remotely compromised
- ✅ No time synchronization needed
- ✅ Very reliable

**Disadvantages:**
- ⚠️ Must carry separate device
- ⚠️ If lost, need recovery codes
- ⚠️ Higher cost than TOTP
- ⚠️ Replacement if damaged/broken
- ⚠️ Requires dedicated hardware

**Use Cases:**
- High-security environments (banks, government)
- Organizations with capital budget
- Users requiring highest security level

**Comparison: TOTP vs HOTP**

| Aspect | TOTP | HOTP |
|--------|------|------|
| **Time Dependency** | Yes (30s windows) | No (counter-based) |
| **Requires Network** | No | No |
| **Device Type** | Phone app | Hardware token |
| **Cost** | Free | $20-50 per token |
| **Portability** | Phone (likely with you) | Separate device |
| **Security** | ✅ Very Strong | ✅ Extremely Strong |
| **Synchronization** | Time sync needed | Counter sync |
| **Complexity** | Simple | Simpler (no time) |
| **Common Use** | General security | Enterprise security |

---

## PART 6: HARDWARE SECURITY KEYS

### What Are Hardware Security Keys?

**Hardware security key** is a physical USB device that stores cryptographic credentials and performs authentication operations.

**Key Principle:** 
- Stores private key securely on device
- Never exposes private key to computer
- Requires physical interaction (cannot be remotely compromised)

### Popular Hardware Keys

#### YubiKey (Yubico)

**What It Is:**
- Small USB or USB-C device
- Size of a thumb drive
- Works on Windows, Mac, Linux

**Supported Protocols:**
- FIDO2 (phishing-resistant)
- U2F (second factor)
- WebAuthn (web authentication)
- OTP (one-time password)
- Kerberos (PKI)
- CCID/Smart card

**Setup Example:**
```
1. Insert YubiKey into USB port
2. Website prompts for key
3. Touch gold contact on key (3-4 seconds)
4. Key generates response
5. Website verifies and approves login
6. Authentication complete
```

**Cost:** $20-60 per key (depending on model)

**Models:**
- YubiKey 5 (USB-A, NFC)
- YubiKey 5C (USB-C)
- YubiKey 5 Nano (compact)
- YubiKey 5 Nano C (USB-C compact)

#### Google Titan (Google)

**What It Is:**
- Google's hardware security key
- USB-A or Bluetooth variants
- Designed for Google accounts
- Also works with other FIDO2 services

**Features:**
- Firmware updates (unique to Titan)
- Works with Android phones (Bluetooth model)
- Same security as YubiKey

**Cost:** $30-50 per key

**Setup Example:**
```
1. Insert Titan into USB port
2. Visit myaccount.google.com/security
3. Add security key
4. Touch button on key
5. Key is now registered
6. Future logins require key
```

#### Other Hardware Keys

| Manufacturer | Model | Features |
|--------------|-------|----------|
| **Solokeys** | Solo | Open source; USB-A/C |
| **Ledger** | Nano S/X | Cryptocurrency wallet + 2FA |
| **Feitian** | ePass | Enterprise-grade |
| **OnlyKey** | Universal | Open source; multi-factor |

---

### FIDO2 / U2F

**FIDO2 & U2F Standards:** Open standards for strong authentication.

#### U2F (Universal 2nd Factor)

**Standard:** Designed by Google, Yubico, Facebook

**Purpose:** Second factor authentication for existing passwords

**How It Works:**
```
1. User has password
2. User registers security key
3. At login:
   a. User enters username and password
   b. Browser prompts for security key
   c. User inserts key or touches button
   d. Key signs challenge with private key
   e. Server verifies signature
   f. Access granted
```

**Key Features:**
- Phishing-resistant (key only works for registered domain)
- No need to enter codes
- Works on most browsers and devices
- Open standard

**Browsers Supporting U2F:**
- Chrome / Chromium-based (Edge, Brave)
- Firefox
- Safari (limited)

#### FIDO2

**Standard:** Evolution of U2F; approved by W3C and FIDO Alliance

**Purpose:** Passwordless authentication + second factor

**Major Improvement:** **Passwordless**

**How FIDO2 Works (Passwordless):**
```
1. User visits website
2. Website prompts for security key
3. No password required
4. User inserts key or touches button
5. Key signs challenge
6. Server verifies signature
7. Access granted (no password needed)
```

**WebAuthn API:**
- Web standard for FIDO2
- JavaScript API for web apps
- Supported in modern browsers

**Advantages:**
- ✅ **Phishing-resistant** (key bound to domain)
- ✅ **Cannot be intercepted** (no codes transmitted)
- ✅ **Cannot be brute forced** (cryptographic signature)
- ✅ **No password to guess** (with passwordless FIDO2)
- ✅ **Hardware-based** (cannot be remotely compromised)
- ✅ **Fast** (touch button = instant authentication)
- ✅ **User-friendly** (no codes to remember/enter)

**Vulnerabilities:**
- ⚠️ **Device Loss:** If lost, need recovery method (backup keys, backup codes)
- ⚠️ **Device Theft:** Physical theft could allow attacker to use key (depends on implementation)
- ⚠️ **Liveness Detection Bypass:** Some vulnerabilities in fingerprint-based models

---

## PART 7: BIOMETRIC AUTHENTICATION

### Overview of Biometric Methods

Already covered in detail in "Authentication Factors" section above. See:
- Fingerprint recognition
- Facial recognition
- Iris/Retina scan
- Voice recognition
- Palm vein recognition
- Gait recognition

### Biometric Vulnerabilities

#### Presentation Attacks (Spoofing)

| Biometric | Attack | Defense |
|-----------|--------|---------|
| **Fingerprint** | Fake silicone finger, printed image | Liveness detection (heat, blood flow) |
| **Face** | Photo, deepfake video, mask | Liveness detection (eye movement, head movement) |
| **Iris** | Printed iris image, contact lens with iris | Retina scanning (blood vessel patterns) |
| **Voice** | Voice cloning, recorded audio | Liveness detection (random phrase) |

#### Biometric Template Attacks

**Biometric Template:** Digital representation of biometric (fingerprint pattern, face geometry, iris codes).

**Attacks:**
- **Template Extraction:** Extract template from device
- **Template Inversion:** Reverse engineer biometric from template
- **Cross-Modal Attacks:** Use template from one biometric to spoof another
- **Aging & Changes:** Biometric changes over time (age, injury, disease)

#### Privacy Concerns

- Biometrics cannot be changed (unlike passwords)
- Biometrics can be used for tracking
- Storage of biometric data is sensitive
- Regulatory requirements (GDPR, HIPAA)

---

## PART 8: AUTHENTICATION IN PRACTICE

### Authentication Flow Examples

#### Example 1: Password + TOTP Login
```
1. User visits login page
2. User enters username: "alice@example.com"
3. User enters password: "SecureP@ssw0rd123"
4. Server validates password against stored hash
5. Password correct → Server prompts for 2FA
6. User opens Google Authenticator app
7. Current TOTP code: 456789
8. User enters: 456789
9. Server computes: HMAC(secret, time) = 456789
10. Codes match → Server creates session
11. Browser receives session cookie
12. User is logged in ✓
```

#### Example 2: Password + Hardware Key (FIDO2)
```
1. User visits login page
2. User enters username: "bob@example.com"
3. User enters password: "AnotherP@ss123"
4. Server validates password
5. Password correct → Server prompts for security key
6. Server generates random challenge
7. User inserts YubiKey
8. Browser displays "Touch your security key"
9. User touches gold contact on key
10. Key signs challenge: Signature = sign(private_key, challenge)
11. Browser sends signature to server
12. Server verifies: verify(public_key, signature, challenge) = valid
13. Signature valid → Server creates session
14. User is logged in ✓
```

#### Example 3: Passwordless FIDO2
```
1. User visits login page
2. Server prompts: "Insert security key"
3. No password field
4. User inserts YubiKey
5. Server generates challenge
6. Browser displays "Touch your security key"
7. User touches key
8. Key signs challenge
9. Signature verified
10. User is logged in ✓ (No password needed)
```

---

## PART 9: AUTHENTICATION VULNERABILITIES

### Common Authentication Attacks

#### 1. Brute Force Attack

**Definition:** Try many password combinations until one works.

**Example:**
```bash
# Attempting to guess password
For each password in wordlist:
  Try: password123 → FAILED
  Try: Password123 → FAILED
  Try: P@ssword123 → FAILED
  Try: MyP@ssw0rd → SUCCESS ✓
```

**Attack Tools:**
- Hashcat (offline hash cracking)
- John the Ripper
- Hydra (online password cracking)
- Custom scripts

**Defense:**
- Strong passwords (16+ characters)
- Account lockout (after 5 failed attempts)
- Rate limiting (delay after failed attempts)
- CAPTCHAs (prove human)
- MFA (requires additional factor)

#### 2. Dictionary Attack

**Definition:** Use common words from dictionary.

**Example:**
```bash
Wordlist:
password
123456
letmein
monkey
dragon
iloveyou

Try each word from wordlist against hashes
```

**Common Words:**
- Passwords: "password", "123456", "qwerty", "letmein"
- Names: "john", "admin", "root"
- Phrases: "iloveyou", "sunshine", "princess"

**Defense:**
- Reject common passwords
- Use password managers to create unique passwords
- Enforce password complexity requirements

#### 3. Rainbow Table Attack

**Definition:** Pre-computed hash-to-password database.

**How It Works:**
```
Before attack:
1. Attacker computes: SHA256("password") = 5e88a98e61ed2a4e3984dc6ff6db1e69c3a4284b...
2. Attacker stores millions of hash→password mappings
3. Attacker creates "rainbow table" (optimized table)

During attack:
1. Attacker gains hash database
2. Attacker looks up hash in rainbow table
3. Rainbow table instantly returns password
4. No computation needed (pre-computed)
```

**Attack Tools:**
- CrackStation.net (free online lookup)
- RainbowTables (pre-computed hashes)
- Hashkiller.io (online hash lookup)

**Defense:**
- **Salting:** Add random salt to password before hashing
- Salt prevents rainbow tables (each password has unique salt)
- Each hash must be cracked individually

**Example with Salt:**
```
Without salt:
password → SHA256 → always same hash

With salt:
salt1 = "kQ9mPx2L"
password + salt1 → SHA256 → unique hash1

salt2 = "aB3nMq7R"
password + salt2 → SHA256 → unique hash2

Rainbow table useless (would need infinite table)
```

#### 4. Credential Stuffing

**Definition:** Use leaked credentials from one breach to access other sites.

**How It Works:**
```
1. Breach at Site A: 1 million passwords leaked
2. Attacker obtains: username:password pairs
3. Attacker tries same credentials on Site B
4. Many users reuse passwords across sites
5. Attacker gains access to Site B accounts
```

**Why It Works:**
- 65% of people reuse passwords across sites
- People use same email on multiple sites
- Attackers automate the process

**Defense:**
- Use unique passwords for every site
- Use password manager
- Monitor for leaked credentials (HaveIBeenPwned.com)
- Implement account lockout
- Implement CAPTCHAs
- Monitor for suspicious login patterns

#### 5. Phishing Attack

**Definition:** Trick user into revealing credentials.

**Examples:**
- Fake login page that looks like real site
- Email asking user to "verify account"
- Fake support calls ("We need to verify your password")
- Fake text messages ("Click to confirm your payment")

**How Phishing Works:**
```
1. Attacker creates fake login page: fake-bank.com (looks like bank.com)
2. Attacker sends email: "Your account has suspicious activity. Click here to verify."
3. Link goes to fake-bank.com
4. User thinks it's real site, enters username and password
5. User's credentials sent to attacker
6. Attacker logs in to real account
```

**Defense Against Phishing:**
- Check URL carefully (fake-bank.com ≠ bank.com)
- Hover over links to see true URL
- Look for HTTPS and lock icon
- Never trust links in emails (go directly to site)
- Use browser security warnings
- Enable 2FA (even if password compromised, attacker blocked)
- Browser password managers don't fill on wrong domain (Chrome, Firefox)

**FIDO2 Defense:**
- FIDO2 keys are **phishing-resistant**
- Key only works for registered domain (bank.com)
- Key will NOT work on fake-bank.com
- Even if user tries to authenticate on phishing site, it fails

#### 6. SIM Swap Attack

**Definition:** Attacker convinces mobile carrier to switch phone number to their SIM.

**How SIM Swap Works:**
```
1. Attacker finds your phone number (public info)
2. Attacker calls your mobile carrier
3. Attacker impersonates you: "I lost my phone, please move my number to new SIM"
4. Attacker provides last 4 SSN, birthdate (found online)
5. Carrier verifies and moves number to attacker's SIM
6. Your phone loses service
7. SMS texts now go to attacker's phone
8. Attacker receives SMS 2FA codes
9. Attacker logs in to your accounts
10. You cannot access accounts (locked out)
```

**Accounts at Risk:**
- Email (primary account recovery method)
- Banking
- Cryptocurrency wallets
- Social media
- Any account using SMS 2FA

**Defense Against SIM Swap:**
- Use TOTP or hardware key instead of SMS 2FA (preferred)
- Call mobile carrier, ask for "port lock" or "SIM PIN"
- SIM PIN prevents unauthorized SIM swaps
- Setup account recovery options (backup email, backup phone)
- Monitor for unexpected service interruptions
- Use strong password + hardware key (ultimate defense)

#### 7. Man-in-the-Middle (MITM) Attack

**Definition:** Attacker intercepts communication between user and server.

**How MITM Works:**
```
User → (SSL/TLS) → Server

If no HTTPS:
User → (plaintext) → Attacker (intercepts) → Server
Attacker can:
- Read all traffic
- Modify responses
- Steal credentials
- Inject malware
```

**Defense:**
- Always use HTTPS (not HTTP)
- Check SSL certificate is valid
- Use HSTS header (force HTTPS)
- Use VPN on untrusted networks
- Use certificate pinning

#### 8. Keylogger Attack

**Definition:** Malware records every keystroke user types.

**How Keylogger Works:**
```
1. Keylogger installed on user's computer
2. User types password: "MyP@ssw0rd"
3. Keylogger captures: M-y-P-@-s-s-w-0-r-d
4. Keylogger sends to attacker
5. Attacker has password
```

**Defense:**
- Keep antivirus updated (detect keyloggers)
- Use on-screen keyboard (prevents keystroke capture)
- Use password manager (auto-fills, avoids typing)
- Use hardware key (no typing needed)
- Keep OS and software updated
- Don't download from untrusted sources

#### 9. Account Enumeration

**Definition:** Attacker determines if username exists on system.

**Example:**
```
Scenario A: "Username does not exist"
- Attacker knows alice@example.com doesn't have account
- Attacker skips this user

Scenario B: "Password is incorrect"
- Attacker knows bob@example.com has account
- Attacker focuses on bob's account
- Attacker can now attempt password cracking
```

**Defense:**
- Use same message for username and password errors
- Better: "Username or password incorrect" (doesn't reveal which is wrong)
- Add delay to both responses (timing attack)
- Implement rate limiting

#### 10. Account Lockout Bypass

**Definition:** Attacker bypasses lockout protection.

**Example:**
```
Normal flow:
- User fails login 5 times
- Account locked for 30 minutes

Bypass:
- Attacker knows password might be "password123"
- Attacker logs in and fails 3 times (under limit)
- Attacker waits, tries again
- Attacker tries 3 more times (5 total, below 5)
- Attacker waits, tries 2 more times (hits 5)
- Account locked, but attacker didn't fill it alone

Alternative bypass:
- Attacker tries different usernames
- For each username: 4 attempts (under limit)
- No single account locked
- Attacker tries across many accounts
```

**Defense:**
- Global rate limiting (block IP after many failed attempts)
- Progressive delays (each attempt slower)
- CAPTCHAs
- Account lockout (reasonable: 30 min, not permanent)
- Notify user of failed login attempts
- IP-based blocking (repeated failures from same IP)

---

## PART 10: BEST PRACTICES FOR AUTHENTICATION

### Password Management Best Practices

#### Strong Password Guidelines

**NIST SP 800-63B Recommendations:**

1. **Minimum Length:** 8 characters (user-chosen), 12 characters recommended
2. **No Complexity Requirements:** Length matters more than complexity
   - Old rule: "Must have uppercase, lowercase, number, symbol"
   - New rule: Just make it long
3. **No Forced Changes:** Don't require password changes every 90 days
   - Leads to weak passwords (Password123 → Password124)
4. **Comparison with Dictionary:** Check against compromised password list
5. **Allow All Characters:** Don't restrict special characters

**Recommended Formula:**
- 4 random words + numbers + symbols
- "Correct Horse Battery Staple 123!"
- Length: 20+ characters
- Easy to remember
- Extremely strong

**Example Strong Password:**
```
MyGol denRetriever2023! = 23 characters
Contains: uppercase, lowercase, number, symbol, readable phrase
Estimated time to crack: 100+ years (with modern GPUs)
```

**Example Weak Password:**
```
P@ssw0rd = Only 8 characters
Common pattern (Password variant)
No numbers or symbols add entropy
Estimated time to crack: Minutes
```

#### Password Manager Benefits

**Password Managers (1Password, LastPass, Bitwarden, KeePass):**

Benefits:
- ✅ Generate strong random passwords
- ✅ Store passwords securely (encrypted)
- ✅ Autofill passwords (avoid typing = avoid keyloggers)
- ✅ Auto-sync across devices
- ✅ Organize credentials
- ✅ Password sharing (team features)
- ✅ Breach notifications (warn if password compromised)

**Recommended Password Managers:**
- **1Password:** $3/month, all features, iOS/Android/Mac/Windows
- **Bitwarden:** Free or $10/year, open source, self-hosted option
- **LastPass:** Free or $3/month, browser extension, cloud sync
- **KeePass:** Free, open source, local database (no cloud)

**Password Manager Master Password:**
```
Password Manager contains all passwords
Protected by ONE master password
Master password must be:
- Very strong (20+ characters)
- Memorized (not written down)
- Not reused anywhere else

If master password compromised → all passwords compromised
If master password forgotten → all passwords lost (cannot recover)
```

---

### Multi-Factor Authentication Best Practices

#### Recommendations by Scenario

| Scenario | MFA Method | Security |
|----------|-----------|----------|
| **General Use (Social Media, Email)** | TOTP (app) or SMS | ✅ Good |
| **Financial Accounts (Banking)** | Hardware key or TOTP | ✅ Very Good |
| **High-Security (Government, Admin)** | Hardware key + TOTP + Backup codes | ✅ Excellent |
| **Casual Use (Forum, Blog)** | SMS or Email | ⚠️ Acceptable |

#### What NOT to Do

- ❌ Don't use SMS alone (vulnerable to SIM swap)
- ❌ Don't use security questions (publicly available answers)
- ❌ Don't disable 2FA (even if inconvenient)
- ❌ Don't share recovery codes
- ❌ Don't ignore MFA setup prompt
- ❌ Don't use same phone for TOTP as your daily phone (too risky)

#### Backup Codes

**What They Are:**
- 10 single-use codes
- Generated when enabling MFA
- Allows account access if phone lost
- Can only be used if other MFA unavailable

**Backup Code Best Practices:**
- Store in secure location (password manager, safe, printed)
- NOT in the same place as phone
- NOT emailed to yourself
- NOT stored in cloud notes
- Print and store in safe
- Test one code to verify they work
- Consider storing one copy offline (printed)

**Example Backup Codes:**
```
ABC-DEF-GHI-123
DEF-GHI-JKL-456
GHI-JKL-MNO-789
JKL-MNO-PQR-012
MNO-PQR-STU-345
PQR-STU-VWX-678
STU-VWX-YZA-901
VWX-YZA-BCD-234
YZA-BCD-EFG-567
BCD-EFG-HIJ-890
```

---

### Hardware Key Best Practices

#### Setup Process

```
1. Purchase hardware key(s) (buy 2-3 for redundancy)
2. Register first key with all important accounts
3. Register second key as backup on same accounts
4. Store spare keys securely (home safe, offsite)
5. Keep one key with you, one at home
```

#### Account Recovery

**If Your Key Is Lost:**
```
1. Use backup key to access account
2. If no backup key: Use backup codes
3. If no backup codes: Account recovery process (security questions, email, etc.)

Best practice: Have 2 hardware keys + backup codes
```

#### Password + Hardware Key

**Strongest Practical Security:**
```
Authentication factors:
1. Password (something you know)
2. Hardware key (something you have)
3. If using biometric unlock: (something you are)
```

**Setup Example:**
```
1. Register YubiKey with Google account
2. Set strong password
3. At login:
   a. Enter password
   b. Insert YubiKey
   c. Touch button
   d. Access granted
```

---

### Account Recovery Best Practices

#### Multi-Level Recovery

**Level 1 (Primary MFA Unavailable):**
- Use backup codes

**Level 2 (Backup Codes Exhausted):**
- Use recovery email (secondary email address)
- Verify identity via email link

**Level 3 (Email Compromised):**
- Security questions (answers only known to you)
- Identity verification (government ID scan)
- Phone call verification

**Level 4 (All Above Fail):**
- Support ticket with company
- 30-day waiting period for security
- Company verifies identity
- Account restored

#### Recovery Email Address

**Best Practices:**
- Use different email address (not primary)
- Example: primary = alice@gmail.com, recovery = alice.recover@protonmail.com
- Keep recovery email secure
- Don't access recovery email frequently (reduces compromise risk)
- Verify recovery email works (test it periodically)

---

## PART 11: AUTHENTICATION SECURITY CHECKLIST

### Minimum Requirements

- [ ] All accounts have password protection
- [ ] Passwords are 12+ characters (or longer)
- [ ] Password manager is used
- [ ] MFA is enabled on critical accounts (email, banking, social media)
- [ ] MFA uses TOTP or hardware key (not SMS)
- [ ] Backup codes are stored securely
- [ ] Backup email is set up and tested
- [ ] Security questions are answered (without personal info)
- [ ] Recovery phone number is current
- [ ] No password sharing
- [ ] No writing passwords on sticky notes
- [ ] Passwords changed after potential breach

### Recommended (Higher Security)

- [ ] Hardware security key is purchased and registered
- [ ] 2+ hardware keys are registered (redundancy)
- [ ] TOTP + hardware key (defense in depth)
- [ ] Backup codes printed and stored in safe
- [ ] Email recovery address monitored for access
- [ ] Monthly security checkup (HaveIBeenPwned.com)
- [ ] Unused accounts are closed or deactivated
- [ ] Old devices are wiped and disposed securely

### Advanced (Maximum Security)

- [ ] 3+ authentication factors are used
- [ ] Hardware keys stored in multiple locations
- [ ] Decoy accounts created (honeypot)
- [ ] Account activity is monitored regularly
- [ ] Login notifications are reviewed
- [ ] Trusted devices are managed (revoked as needed)
- [ ] Public records about you are minimized
- [ ] SIM card has PIN lock with mobile carrier

---

## KEY TAKEAWAYS

**Authentication Factors:**
- Knowledge (password) - Easy to guess
- Possession (phone, key) - Difficult to steal
- Inherence (fingerprint) - Impossible to duplicate
- Location - Can be spoofed with VPN
- Behavior - Emerging, not reliable alone

**2FA/MFA:**
- Dramatically increases security (99.9% blocks attacks)
- Best methods: TOTP + hardware key
- SMS is weakest 2FA (SIM swap risk)

**Strong Passwords:**
- 12+ characters (length > complexity)
- Mix of uppercase, lowercase, numbers, symbols
- Use password manager to generate/store
- Unique password per site

**Hardware Keys:**
- FIDO2/U2F keys are phishing-resistant
- YubiKey and Google Titan most popular
- Cannot be compromised remotely
- Require physical interaction

**Common Attacks:**
- Phishing - Prevented by FIDO2 keys
- SIM Swap - Prevented by TOTP or hardware key
- Credential Stuffing - Prevented by unique passwords
- Rainbow Tables - Prevented by salting
- Brute Force - Prevented by lockout and MFA

**Best Practices:**
- Enable MFA everywhere
- Use password manager
- Use hardware key for critical accounts
- Store backup codes securely
- Monitor for breaches (HaveIBeenPwned.com)
- Never reuse passwords
- Update recovery options

---

## STUDY CHECKLIST - SECTION 8: AUTHENTICATION SYSTEMS

Use this checklist to verify mastery of key concepts:

### Authentication Fundamentals
- [ ] What is authentication?
- [ ] What is the difference between authentication and authorization?
- [ ] What is the difference between authentication and identification?

### Five Authentication Factors
- [ ] What are the five authentication factors?
- [ ] Give an example of each factor
- [ ] Which factor is strongest? Weakest?
- [ ] What is knowledge factor? Possession factor? Inherence factor?
- [ ] What is location factor? Behavior factor?

### Knowledge Factor
- [ ] What are types of knowledge factors (password, PIN, security questions)?
- [ ] What are vulnerabilities of knowledge factors?
- [ ] What is a strong password?
- [ ] How long should a password be?
- [ ] Should passwords require uppercase, lowercase, numbers, symbols?

### Possession Factor
- [ ] What are examples of possession factors?
- [ ] What is a hardware security key?
- [ ] What is SIM swapping?
- [ ] What are advantages and disadvantages of possession factors?

### Inherence Factor
- [ ] What are examples of biometric authentication?
- [ ] What is fingerprint recognition?
- [ ] What is facial recognition?
- [ ] What is iris/retina scan?
- [ ] What is the difference between iris and retina scanning?
- [ ] What are vulnerabilities of biometric authentication?
- [ ] What is liveness detection?
- [ ] What is a presentation attack (spoofing)?
- [ ] Can biometrics be changed?
- [ ] Can biometrics be shared?

### Location Factor
- [ ] What is location-based authentication?
- [ ] How can location be spoofed?
- [ ] What is geofencing?

### Behavior Factor
- [ ] What is behavioral authentication?
- [ ] What are examples of behavioral factors?
- [ ] What is keystroke dynamics?
- [ ] What is mouse movement authentication?

### Multi-Factor Authentication (MFA)
- [ ] What is MFA?
- [ ] What is 2FA?
- [ ] What is 3FA?
- [ ] Why is MFA important?
- [ ] What is the security increase from adding MFA?
- [ ] What are recommended MFA combinations?
- [ ] What is the strongest 2FA combination?

### SMS OTP
- [ ] How does SMS OTP work?
- [ ] What are advantages of SMS OTP?
- [ ] What are vulnerabilities of SMS OTP?
- [ ] What is SIM swapping?
- [ ] Why does NIST deprecate SMS for security-critical apps?
- [ ] What is SS7 attack?

### Email OTP
- [ ] How does email OTP work?
- [ ] What are advantages and vulnerabilities?
- [ ] Can email compromise lead to account compromise?

### TOTP (Time-based OTP)
- [ ] What is TOTP?
- [ ] How does TOTP work?
- [ ] What is the time window for TOTP codes?
- [ ] What is the difference between TOTP and SMS OTP?
- [ ] What are TOTP applications (Google Authenticator, Authy)?
- [ ] What are advantages and vulnerabilities of TOTP?
- [ ] What are backup codes?
- [ ] Why should backup codes be stored securely?
- [ ] What if TOTP phone is lost?
- [ ] How do you set up TOTP?
- [ ] What is time synchronization in TOTP?

### HOTP (HMAC-based OTP)
- [ ] What is HOTP?
- [ ] How does HOTP work?
- [ ] What is the difference between HOTP and TOTP?
- [ ] How is HOTP counter-based instead of time-based?
- [ ] What are HOTP hardware tokens?
- [ ] What are advantages and disadvantages of HOTP?
- [ ] When is HOTP used (banks, government)?

### Hardware Security Keys
- [ ] What is a hardware security key?
- [ ] What are popular hardware keys (YubiKey, Google Titan)?
- [ ] How does a hardware key work?
- [ ] What is the difference between YubiKey and Google Titan?
- [ ] Can hardware keys be remotely compromised?
- [ ] What protocols do hardware keys support?
- [ ] What should you do if hardware key is lost?

### FIDO2 / U2F
- [ ] What is FIDO2?
- [ ] What is U2F?
- [ ] What is WebAuthn?
- [ ] What is the difference between FIDO2 and U2F?
- [ ] How does FIDO2 make authentication phishing-resistant?
- [ ] Why can't FIDO2 key work on phishing site?
- [ ] What is the difference between passwordless FIDO2 and 2FA FIDO2?
- [ ] What are advantages of FIDO2?
- [ ] What are disadvantages of FIDO2?

### Biometric Authentication
- [ ] What are types of biometric authentication?
- [ ] What is fingerprint recognition? Facial recognition? Iris scan?
- [ ] What is liveness detection?
- [ ] What is a presentation attack?
- [ ] What are vulnerabilities of biometrics?
- [ ] Can biometrics be reversed?
- [ ] Why can't biometrics be changed?

### Authentication Vulnerabilities & Attacks
- [ ] What is a brute force attack?
- [ ] What is a dictionary attack?
- [ ] What is a rainbow table attack?
- [ ] What is credential stuffing?
- [ ] What is a phishing attack?
- [ ] How does phishing work?
- [ ] Why are FIDO2 keys phishing-resistant?
- [ ] What is a SIM swap attack?
- [ ] How does SIM swap work?
- [ ] What is a man-in-the-middle (MITM) attack?
- [ ] How do you prevent MITM attacks?
- [ ] What is a keylogger attack?
- [ ] What is account enumeration?
- [ ] What is account lockout bypass?

### Password Management
- [ ] What is a strong password?
- [ ] How long should passwords be (NIST recommendations)?
- [ ] Should passwords require complexity (uppercase, lowercase, numbers, symbols)?
- [ ] What is a password manager?
- [ ] What are popular password managers (1Password, LastPass, Bitwarden)?
- [ ] Should master password be strong?
- [ ] What if master password is forgotten?
- [ ] What if master password is compromised?

### Best Practices
- [ ] What are password best practices?
- [ ] What are MFA best practices?
- [ ] Why use hardware keys?
- [ ] How many hardware keys should you have?
- [ ] Where should backup codes be stored?
- [ ] What is a recovery email?
- [ ] Why have backup authentication methods?
- [ ] How often should you review account security?
- [ ] What is HaveIBeenPwned.com?
- [ ] How do you know if your password was compromised?

---

**Total Study Questions:** 150+ concepts to master