# 🔐 PART 5 — CRYPTOGRAPHY, ENCRYPTION & AUTHENTICATION

---

## SECTION 1: CRYPTOGRAPHY FUNDAMENTALS

### What Is Cryptography?

**Cryptography** is the practice and science of protecting information by transforming it into an unreadable format so that only authorized parties can access and read it.

**Core Goals of Cryptography (CIA Triad + Authenticity):**

| Goal | Definition | Example |
|------|-----------|---------|
| **Confidentiality** | Only intended recipients can read data | Encrypted email messages |
| **Integrity** | Data cannot be altered without detection | Hashing for file verification |
| **Authenticity** | Verify the identity of the sender | Digital signatures |
| **Non-Repudiation** | Sender cannot deny having sent data | Email with digital signature |

---

### What Are the Main Types of Encryption?

**Encryption** is the transformation of plaintext (readable data) into ciphertext (unreadable data) using cryptographic algorithms and keys.

---

## SECTION 2: SYMMETRIC ENCRYPTION

### What Is Symmetric Encryption?

**Symmetric encryption** uses the **same secret key** for both encrypting and decrypting data.

**Characteristics:**

- Both parties must securely share the key
- Fast and efficient for large data volumes
- Key distribution is a challenge
- Suitable for data at rest (file/disk encryption)

**Common Symmetric Algorithms:**

| Algorithm | Key Size | Status | Notes |
|-----------|----------|--------|-------|
| **AES (Advanced Encryption Standard)** | 128, 192, 256 bits | ✅ Secure | Modern standard; NIST approved |
| **DES (Data Encryption Standard)** | 56 bits | ❌ Broken | Too small; cracked in 1997 |
| **3DES (Triple DES)** | 168 bits | ⚠️ Legacy | Three iterations of DES; slow |
| **Blowfish** | 32-448 bits | ✅ Secure | Still used but outdated |
| **ChaCha20** | 256 bits | ✅ Secure | Modern alternative to AES |

**Real-World Example:**

```bash
# Encrypt a file with AES-256-CBC
openssl enc -aes-256-cbc -salt -in secret.txt -out secret.enc

# Decrypt the file
openssl enc -aes-256-cbc -d -in secret.enc -out secret.txt
```

---

### What Are AES Modes of Operation?

**Modes** determine how encryption is applied to plaintext data in blocks.

| Mode | Full Name | Characteristics | Use Case |
|------|-----------|-----------------|----------|
| **ECB (Electronic Codebook)** | Electronic Codebook | ❌ INSECURE: Same plaintext produces same ciphertext | Should never be used |
| **CBC (Cipher Block Chaining)** | Cipher Block Chaining | Requires Initialization Vector (IV); each block depends on previous | Older systems; secure with random IV |
| **CTR (Counter Mode)** | Counter Mode | Turns block cipher into stream cipher; parallelizable | Good for parallel processing |
| **GCM (Galois/Counter Mode)** | Galois/Counter Mode | ✅ Provides confidentiality AND integrity; authenticated encryption | Modern standard; TLS 1.3 default |
| **XTS (XOR Encrypt XOR Tweakable)** | XTS Mode | Designed for disk encryption; tweakable | Full-disk encryption (BitLocker, FileVault) |

**Why ECB Is Dangerous:**

```
Plaintext block 1: AAAAAAAAAAAAAAAA → Ciphertext: X7K9pQm2
Plaintext block 2: AAAAAAAAAAAAAAAA → Ciphertext: X7K9pQm2  ← SAME!

In ECB mode, identical plaintext blocks produce identical ciphertext,
revealing patterns. This is why ECB should never be used.
```

---

## SECTION 3: ASYMMETRIC ENCRYPTION

### What Is Asymmetric Encryption?

**Asymmetric encryption** (also called public-key cryptography) uses **two mathematically related keys**:

| Key | Purpose | Distribution |
|-----|---------|--------------|
| **Public Key** | Encrypts data; verifies signatures | Shared openly with everyone |
| **Private Key** | Decrypts data; creates signatures | Kept secret by owner only |

**How It Works:**

```
Alice encrypts message with Bob's PUBLIC key
→ Only Bob's PRIVATE key can decrypt it
→ Only Bob can read the message
```

**Characteristics:**

- Solves key distribution problem
- Slower than symmetric encryption
- Suitable for key exchange and digital signatures

**Common Asymmetric Algorithms:**

| Algorithm | Key Size | Status | Use |
|-----------|----------|--------|-----|
| **RSA (Rivest-Shamir-Adleman)** | 2048, 4096 bits | ✅ Secure | Encryption, digital signatures, key exchange |
| **ECC (Elliptic Curve Cryptography)** | 256, 384, 521 bits | ✅ Secure & Modern | Smaller keys, same security; TLS, SSH |
| **ECDSA (Elliptic Curve Digital Signature Algorithm)** | 256-521 bits | ✅ Secure | Digital signatures; Bitcoin uses ECDSA |
| **DSA (Digital Signature Algorithm)** | 1024-3072 bits | ⚠️ Legacy | Deprecated; use ECDSA instead |

---

### What Is the Difference Between Encryption and Digital Signatures?

| Operation | Purpose | Process | Use Case |
|-----------|---------|---------|----------|
| **Encryption** | Confidentiality | Hash message → Encrypt hash with PRIVATE key | Sender signs; recipient verifies |
| **Decryption** | Confidentiality | Decrypt ciphertext with PRIVATE key | Recipient receives encrypted message |
| **Signing** | Authenticity & Non-repudiation | Hash message → Encrypt hash with PRIVATE key | Prove sender identity |
| **Signature Verification** | Authenticity & Non-repudiation | Decrypt signature with PUBLIC key → Compare hashes | Verify sender legitimacy |

---

## SECTION 4: HASHING

### What Is Hashing?

**Hashing** is a one-way cryptographic function that transforms any amount of data into a fixed-length value called a **hash digest** or **hash output**.

**Key Characteristics:**

- **One-way:** Impossible to reverse (no decryption)
- **Deterministic:** Same input always produces same output
- **Fast:** Quick computation
- **Collision-resistant:** Extremely difficult to find two inputs with same hash
- **Avalanche effect:** Small input change completely changes output

**Common Hash Algorithms:**

| Algorithm | Output Size | Status | Notes |
|-----------|-------------|--------|-------|
| **MD5 (Message Digest 5)** | 128 bits | ❌ Broken | Collision attacks known; do not use for security |
| **SHA-1 (Secure Hash Algorithm 1)** | 160 bits | ⚠️ Weak | Collision attacks possible; deprecated for signatures |
| **SHA-256 (SHA-2 family)** | 256 bits | ✅ Secure | Current standard for most applications |
| **SHA-512 (SHA-2 family)** | 512 bits | ✅ Secure | Larger output; extra security margin |
| **SHA-3** | 256, 512 bits | ✅ Modern | Latest standard; more efficient than SHA-2 |
| **BLAKE2** | 256, 512 bits | ✅ Modern | Faster than MD5, as secure as SHA-3 |

**Uses of Hashing:**

| Use Case | Example |
|----------|---------|
| **Password storage** | Hash password; store hash in database |
| **File integrity** | Hash file; compare later to detect tampering |
| **Digital signatures** | Hash document; encrypt hash with private key |
| **Blockchain** | Hash previous block; chain together |
| **Checksums** | Verify file downloaded without corruption |

**Example - File Integrity Check:**

```bash
# Create hash of original file
sha256sum important_file.txt > file.hash

# Later, verify file hasn't changed
sha256sum -c file.hash
```

---

### What Is Salting?

**Salting** is adding random data (the "salt") to a password before hashing it.

**Purpose:** Prevent **rainbow table attacks** (pre-computed hash-to-password databases).

**Example:**

```
Without salt:
password "admin" always hashes to: 8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918

With salt (random string added):
salt = "kQ9mPx2L"
hash("admin" + "kQ9mPx2L") = 3a7d8f2b9c4e1f5a6d7e8f9a0b1c2d3e

Different salt = different hash, even for same password
```

**Best Practices:**

- Use cryptographically secure random salt
- Store salt alongside hash (not secret; prevents rainbow tables)
- Use proper key derivation functions (PBKDF2, bcrypt, scrypt, Argon2)

---

### What Are Password Cracking Tools?

**Password cracking tools** attempt to recover passwords from encrypted hashes or through brute force.

| Tool | Purpose | Type |
|------|---------|------|
| **Hashcat** | GPU-accelerated password cracking | Offline hash cracking |
| **John the Ripper** | Password cracking tool | Offline hash cracking |
| **Crunch** | Wordlist generation | Dictionary generation |
| **CeWL** | Website wordlist maker | Scrape website for custom wordlists |

**Usage Example:**

```bash
# Crack MD5 hash with John the Ripper
john --format=raw-md5 hashes.txt

# Generate wordlist with Crunch
crunch 8 8 abcdefghijklmnopqrstuvwxyz -o wordlist.txt

# Scrape website for wordlist
cewl https://example.com -m 5 -w wordlist.txt
```

---

### What Is OpenSSL?

**OpenSSL** is a comprehensive cryptography toolkit and library used for:

- Generating cryptographic keys and certificates
- Encrypting and decrypting files
- Creating and verifying digital signatures
- Testing SSL/TLS connections

**Common OpenSSL Commands:**

```bash
# Generate RSA private key (2048 bits)
openssl genrsa -out private_key.pem 2048

# Generate public key from private key
openssl rsa -in private_key.pem -pubout -out public_key.pem

# Encrypt file with AES-256
openssl enc -aes-256-cbc -in plaintext.txt -out ciphertext.enc

# Decrypt file
openssl enc -aes-256-cbc -d -in ciphertext.enc -out plaintext.txt

# Generate certificate signing request
openssl req -new -key private_key.pem -out request.csr

# Self-sign certificate for testing
openssl req -x509 -key private_key.pem -out certificate.crt -days 365

# View certificate details
openssl x509 -in certificate.crt -text -noout

# Test TLS connection
openssl s_client -connect example.com:443
```

---

### What Is GPG (GNU Privacy Guard)?

**GPG (GNU Privacy Guard)** implements the OpenPGP standard for encrypting and signing data and communications.

**Uses:**

- Encrypt files and emails
- Sign files to prove authenticity
- Verify signed files
- Key management

**Basic GPG Commands:**

```bash
# Generate GPG key pair
gpg --gen-key

# List keys
gpg --list-keys

# Encrypt file (symmetric)
gpg -c secret.txt  # Creates secret.txt.gpg

# Decrypt file
gpg -d secret.txt.gpg > secret.txt

# Encrypt for specific recipient (asymmetric)
gpg --encrypt --recipient "John Doe" document.txt

# Sign document
gpg --sign document.txt

# Verify signed document
gpg --verify document.txt.gpg
```

---

### What Are File Integrity Tools?

**File integrity tools** verify that files have not been modified or corrupted.

| Tool | Output Size | Typical Use |
|------|------------|------------|
| **SHA-256** | 64 hex characters | Verifying downloads; file integrity |
| **MD5** | 32 hex characters | Legacy; not secure for cryptographic purposes |
| **BLAKE2** | 64 hex characters | Fast, modern alternative to SHA-256 |

**Example - Verifying Downloaded Software:**

```bash
# Check if downloaded file matches published hash
sha256sum ubuntu-20.04-desktop-amd64.iso
# Expected: 7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d

# Match? File is legitimate and not corrupted
```

---

### What Is Folder/Disk Encryption?

**Disk encryption** protects sensitive data on storage devices by encrypting the entire filesystem.

| Tool | Operating System | Use Case | Strength |
|------|------------------|----------|----------|
| **BitLocker** | Windows | Full-disk encryption; enterprise | ✅ Strong; integrated with TPM |
| **FileVault 2** | macOS | Full-disk encryption; seamless | ✅ Strong; uses XTS-AES |
| **LUKS (Linux Unified Key Setup)** | Linux | Full-disk encryption; open-source | ✅ Strong; industry standard |
| **gocryptfs** | Linux/macOS/Windows | Per-folder encryption; fine-grained | ✅ Modern; easy to use |
| **VeraCrypt** | Cross-platform | Encrypted containers and hidden volumes | ✅ Successor to TrueCrypt |
| **TrueCrypt** | Cross-platform | Encrypted containers | ⚠️ Abandoned; use VeraCrypt |

---

## SECTION 6: CERTIFICATES & PUBLIC KEY INFRASTRUCTURE

### What Is a Digital Certificate?

**Digital certificate** is a digital document that binds a public key to an identity (person, organization, or device).

**Certificate Contents:**

```
Subject: example.com
Issuer: Let's Encrypt Authority
Public Key: [RSA 2048-bit key]
Serial Number: 1234567890
Valid From: 2024-01-01
Valid Until: 2025-01-01
Signature: [Issuer's digital signature]
```

**Issued By:**
**Certificate Authorities (CAs)** - trusted organizations that verify identities and issue certificates.

---

### What Is PKI (Public Key Infrastructure)?

**PKI** is a system for creating, distributing, and managing digital certificates and public-private key pairs.

**PKI Components:**

| Component | Role |
|-----------|------|
| **Root CA (Root Certificate Authority)** | Self-signed certificate; highest trust; offline |
| **Intermediate CA** | Subordinate to Root CA; issues end-entity certificates |
| **End-Entity Certificate** | Issued to websites, users, devices |
| **CRL (Certificate Revocation List)** | List of revoked certificates |
| **OCSP (Online Certificate Status Protocol)** | Real-time revocation checking |

**Certificate Chain of Trust:**

```
End-user certificate
    ↓ Signed by
Intermediate CA
    ↓ Signed by
Root CA (Self-signed)
```

**Example - HTTPS Certificate Chain:**

```
www.google.com certificate
    ↓ Issued by
Google Internet Authority G3
    ↓ Issued by
GlobalSign Root CA
```

---

### What Is Certificate Pinning?

**Certificate pinning** restricts application acceptance to specific trusted certificates, preventing Man-in-the-Middle (MITM) attacks.

**Implementation:**

- **Pin the certificate itself**
- **Pin the public key**
- **Pin the CA certificate**

**Example - Bypassing Certificate Pinning:**

- Install custom Certificate Authority (CA) on device
- Use MITM proxy tools (Burp Suite, mitmproxy)
- App will trust proxy certificate if CA is installed
- Inspect encrypted traffic

---

## SECTION 7: TLS/SSL & HTTPS

### What Is TLS (Transport Layer Security)?

**TLS (Transport Layer Security)** is the cryptographic protocol that secures internet communications.

**History:**

- **SSL (Secure Sockets Layer):** Original protocol (deprecated)
- **TLS 1.0-1.2:** Evolution; TLS 1.2 still widely used
- **TLS 1.3:** Latest; most secure; simplified handshake

**TLS Versions Security Status:**

| Version | Released | Status | Notes |
|---------|----------|--------|-------|
| **SSL 3.0** | 1996 | ❌ Insecure | Poodle attack; deprecated |
| **TLS 1.0** | 1999 | ⚠️ Weak | No longer recommended |
| **TLS 1.1** | 2006 | ⚠️ Weak | No longer recommended |
| **TLS 1.2** | 2008 | ✅ Secure | Current standard; widely used |
| **TLS 1.3** | 2018 | ✅ Modern | Faster; fewer round-trips; improved security |

---

### How Does TLS Handshake Work?

**TLS Handshake** is the initial negotiation between client and server to establish an encrypted connection.

**TLS 1.2 Handshake (Simplified):**

```
Client → Server: Client Hello
  - Supported cipher suites
  - Random number
  - Supported TLS versions

Server → Client: Server Hello
  - Selected cipher suite
  - Certificate
  - Server's random number
  - Server's public key (implicit in cert)

Client → Server: Pre-master Secret
  - Encrypted with server's public key

Both compute: Session Key (derived from randoms + pre-master secret)

Server → Client: Finished (encrypted with session key)
Client → Server: Finished (encrypted with session key)

✓ Encrypted connection established
```

**TLS 1.3 Improvements:**

- **Faster:** Only 1 round-trip (vs 2 in TLS 1.2)
- **Stronger:** Weak ciphers removed
- **More Private:** Handshake encrypted

---

### What Ciphers Are Used in HTTPS?

**HTTPS** uses multiple algorithms for different purposes:

| Purpose | Algorithm | Example |
|---------|-----------|---------|
| **Key Exchange** | RSA or ECDH | RSA-2048, ECDH-256 |
| **Session Encryption** | Symmetric cipher | AES-256-GCM, ChaCha20-Poly1305 |
| **Integrity** | Hash algorithm | SHA-256, SHA-384 |
| **Digital Signature** | Public-key signature | RSA-2048, ECDSA |

**Example Modern TLS Cipher Suite:**

```
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384

ECDHE = Key exchange algorithm
RSA = Signature algorithm
AES_256_GCM = Symmetric encryption (confidentiality + integrity)
SHA384 = Hash algorithm
```

---

## SECTION 8: AUTHENTICATION SYSTEMS

### What Is Authentication?

**Authentication** is the process of verifying that someone or something is who or what it claims to be.

**Authentication Factors:**

| Factor Type | Example |
|-------------|---------|
| **Something you know** | Password, PIN, security question |
| **Something you have** | Phone, hardware token, smart card |
| **Something you are** | Fingerprint, facial recognition, iris scan |
| **Somewhere you are** | GPS location, IP address geolocation |
| **Something you do** | Behavior patterns, typing speed |

---

### What Is Multi-Factor Authentication (MFA)?

**MFA (Multi-Factor Authentication)** requires two or more authentication factors, significantly increasing security.

**Examples:**

| Combination | Example |
|-------------|---------|
| **2FA - Know + Have** | Password + SMS code from phone |
| **2FA - Know + Are** | Password + fingerprint |
| **3FA - Know + Have + Are** | Password + security key + fingerprint |

**Common 2FA Methods:**

| Method | How It Works | Security |
|--------|------------|----------|
| **SMS OTP** | Code sent via text message | ⚠️ Weak; vulnerable to SIM swapping |
| **Email OTP** | Code sent via email | ⚠️ Weak; email account may be compromised |
| **TOTP (Time-based OTP)** | App generates time-based codes | ✅ Secure; Google Authenticator, Authy |
| **HOTP (HMAC-based OTP)** | Counter-based codes | ✅ Secure; less common |
| **Hardware Security Keys** | Physical FIDO2/U2F key | ✅ Strongest; YubiKey, Google Titan |
| **Biometrics** | Fingerprint, face, iris | ✅ Secure; replay attack resistant |
| **Push Notifications** | Approve/deny on trusted device | ✅ Secure; user-friendly |

---

### What Are OTP (One-Time Password) Types?

| Type | Full Name | Basis | Example |
|------|-----------|-------|---------|
| **HOTP** | HMAC-based One-Time Password | Counter (increments) | 6-digit code; Authenticator apps |
| **TOTP** | Time-based One-Time Password | Time (usually 30 seconds) | Google Authenticator, Microsoft Authenticator |

**How TOTP Works:**

```
1. Shared secret between server and user
2. Current time in 30-second intervals
3. Server and authenticator app compute: HMAC(secret, time)
4. Generate 6-digit code
5. Code valid for 30 seconds, then expires

Same time window on server and client = codes match
```

---

### What Are Hardware Security Keys?

**Hardware security keys** are physical devices that store cryptographic credentials and perform authentication.

| Key Type | Features | Use Case |
|----------|----------|----------|
| **YubiKey** | Small USB key; multiple protocols | Enterprise security; personal accounts |
| **Google Titan** | Google's security key | Google accounts; high security |
| **FIDO2 / U2F** | Open standard; phishing-resistant | Passwordless authentication; best practices |

**Advantages:**

- Cannot be phished (requires physical interaction)
- Cannot be SIM swapped or intercepted
- Hardware-based cryptography
- Works offline

---

## SECTION 9: CRYPTOGRAPHIC PROTOCOLS

### What Is Kerberos?

**Kerberos** is a ticket-based authentication protocol used primarily in enterprise Windows environments.

**How Kerberos Works:**

```
1. User provides credentials to KDC (Key Distribution Center)
2. KDC issues TGT (Ticket Granting Ticket)
3. User uses TGT to request service tickets
4. User authenticates to services with service tickets
5. No password sent after initial TGT acquisition
```

**Kerberos Attacks:**

| Attack | Description | Impact |
|--------|-------------|--------|
| **Kerberoasting** | Crack service account passwords offline | Lateral movement; privilege escalation |
| **Golden Ticket** | Forge TGT with forged krbtgt hash | Complete domain compromise |
| **Silver Ticket** | Forge service ticket with machine account hash | Access specific service as any user |
| **Pass-the-Ticket** | Reuse stolen Kerberos tickets | Lateral movement without password |

---

### What Is JWT (JSON Web Token)?

**JWT (JSON Web Token)** is a compact, self-contained token for stateless authentication in web applications.

**JWT Structure:**

```
Header.Payload.Signature

Example:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ
.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**JWT Components:**

| Part | Contains | Example |
|------|----------|---------|
| **Header** | Algorithm and token type | `{"alg":"HS256","typ":"JWT"}` |
| **Payload** | Claims (user data) | `{"sub":"1234567890","name":"John Doe"}` |
| **Signature** | HMAC or RSA signature | `SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c` |

**JWT Vulnerabilities:**

| Vulnerability | Description |
|---------------|-------------|
| **Algorithm Confusion** | Attacker changes algorithm from RS256 to HS256 |
| **Missing Signature Verification** | Server doesn't verify signature |
| **Weak Secret Key** | HMAC key is weak and crackable |
| **No Expiration** | Token valid forever |
| **Sensitive Data in Payload** | Payload is Base64-encoded (not encrypted) |

---

### What Is OAuth 2.0?

**OAuth 2.0** is a delegated authorization protocol allowing users to grant third-party applications access to their resources without sharing passwords.

**Example - "Login with Google":**

```
1. User clicks "Login with Google"
2. Redirected to Google login page
3. User authenticates and grants permission
4. Google redirects back to app with authorization code
5. App exchanges code for access token
6. App uses token to access user's Google data
7. User is logged in; Gmail password never shared
```

**OAuth Roles:**

| Role | Purpose |
|------|---------|
| **Resource Owner** | User who owns data (you) |
| **Client** | Application requesting access (app) |
| **Authorization Server** | Issues tokens (Google, Facebook) |
| **Resource Server** | Serves protected resources (Google Drive) |

**OAuth Grant Types:**

| Grant Type | Use Case | Security |
|------------|----------|----------|
| **Authorization Code** | Web applications | ✅ Secure; most common |
| **Implicit** | JavaScript SPAs | ⚠️ Deprecated; less secure |
| **Client Credentials** | Server-to-server | ✅ Secure for non-user resources |
| **Resource Owner Password** | Legacy systems | ❌ Avoid; user password shared |

---

### What Is SAML (Security Assertion Markup Language)?

**SAML** is an XML-based Single Sign-On (SSO) protocol used primarily in enterprise environments.

**SAML Flow:**

```
1. Employee logs into corporate portal
2. Portal is Identity Provider (IdP)
3. IdP creates SAML assertion (signed XML)
4. Employee redirected to cloud app (Service Provider)
5. SAML assertion sent to Service Provider
6. Service Provider verifies assertion
7. Employee logged into cloud app without re-authenticating
```

**SAML vs OAuth:**

| Aspect | SAML | OAuth |
|--------|------|-------|
| **Format** | XML | JSON/tokens |
| **Use Case** | Enterprise SSO | Third-party API access |
| **Primary Use** | Authentication | Authorization + Authentication |
| **Where Used** | Corporate environments | Web/mobile apps |

---

## SECTION 10: VPN (VIRTUAL PRIVATE NETWORK)

### What Is a VPN?

**VPN (Virtual Private Network)** creates an encrypted tunnel through an untrusted network (like the internet), allowing secure communication.

**How VPN Works:**

```
User's Device
    ↓ All traffic encrypted
VPN Client Software
    ↓ Encrypted tunnel
Internet (all data unreadable)
    ↓
VPN Server (decrypts traffic)
    ↓
Destination Website/Service
```

**Key Points:**

- **VPN encrypts:** All traffic from your device
- **VPN cannot see encrypted content** of HTTPS sites (but provider sees domain names)
- **VPN provider CAN see** unencrypted traffic (HTTP, email if not HTTPS)
- **VPN doesn't provide anonymity** unless provider is trustworthy

---

### What Are VPN Protocols?

| Protocol | Technology | Speed | Security | Notes |
|----------|-----------|-------|----------|-------|
| **OpenVPN** | TLS/SSL | Medium | ✅ Strong | Open-source; widely supported; reliable |
| **WireGuard** | Modern custom | ⚠️ Fastest | ✅ Strong | New; simple; less tested than OpenVPN |
| **IPSec** | Industry standard | Medium | ✅ Strong | Enterprise-grade; complex configuration |
| **L2TP/IPSec** | Layer 2 + IPSec | Medium | ✅ Strong | Combines L2TP and IPSec; more complex |
| **PPTP** | Old protocol | Fast | ❌ Broken | Deprecated; insecure; do not use |
| **SSTP** | SSL over TCP | Medium | ⚠️ Medium | Microsoft protocol; Windows native support |

**Recommendation:** Use **OpenVPN** or **WireGuard** for personal use; **IPSec** for enterprise.

---

### What Are VPN Anonymity Tools?

**Additional VPN and anonymity tools** provide enhanced privacy:

| Tool | Purpose | Use |
|------|---------|-----|
| **AnonSurf** | Kali Linux anonymity tool | Automatic Tor + VPN integration |
| **torproxy** | Tor SOCKS proxy | Route specific applications through Tor |
| **Squid Proxy** | Forward proxy server | Cache, filter, and route HTTP traffic |
| **Tor Network** | Onion routing network | Multi-hop encrypted routing; strong anonymity |

---

### What VPN Privacy Issues Should I Know About?

**Important VPN Security Concerns:**

| Concern | Description |
|---------|-------------|
| **DNS Leaks** | DNS queries bypass VPN; reveal sites visited |
| **WebRTC Leaks** | Real IP exposed through WebRTC API |
| **IP Loggers** | Services that log connecting IP addresses |
| **Webhooks & CanaryTokens** | Detect when webhooks or unique tokens are accessed |

**Mitigation:**

- Use VPN with DNS leak protection
- Disable WebRTC in browser
- Avoid accessing suspicious links/tokens
- Use HTTPS for additional encryption
- Trust reputable VPN providers

---

### What Are IPSec Components?

**IPSec** is a suite of protocols for securing IP communications at the network layer.

| Component | Full Name | Purpose |
|-----------|-----------|---------|
| **AH** | Authentication Header | Provides integrity and authenticity; no encryption |
| **ESP** | Encapsulating Security Payload | Provides encryption and integrity |
| **IKE** | Internet Key Exchange | Negotiates and establishes security parameters |
| **SA** | Security Association | Set of cryptographic parameters for connection |

**IPSec Modes:**

| Mode | Use Case | Details |
|------|----------|---------|
| **Transport Mode** | Host-to-host | Only payload encrypted; IP header visible |
| **Tunnel Mode** | Network-to-network (VPN) | Entire packet encrypted; new IP header added |

---

### What VPN Privacy Concerns Should I Know?

**Important VPN Limitations:**

| Limitation | Explanation |
|-----------|------------|
| **DNS Leaks** | DNS queries not routed through VPN; DNS provider sees sites visited |
| **WebRTC Leaks** | Real IP address exposed through WebRTC API |
| **IP Logger Services** | VPN provider could theoretically log your real IP |
| **HTTPS Sites** | VPN provider sees domain name but not encrypted content |
| **Malware** | VPN doesn't protect from malware if device is compromised |

**Mitigation:**

- Use VPN with DNS leak protection built-in
- Disable WebRTC in browser settings
- Use trustworthy VPN provider (read privacy policy)
- Use HTTPS whenever possible
- Keep antivirus/malware protection updated

---

## SECTION 11: STEGANOGRAPHY & DATA HIDING

### What Is Steganography?

**Steganography** is the practice of hiding secret data inside other non-secret files or data.

**Difference from Encryption:**

| Technique | Goal | Result |
|-----------|------|--------|
| **Encryption** | Make data unreadable | Ciphertext (obvious something is hidden) |
| **Steganography** | Hide existence of data | No obvious sign data is present |

**Examples of Steganography:**

| Medium | Method |
|--------|--------|
| **Image** | Hide data in least significant bits (LSBs) of pixels |
| **Audio** | Hide data in audio frequencies imperceptible to humans |
| **Video** | Hide data in frames or color channels |
| **Network** | Hide data in TCP packets (covert channels) |

---

### What Are Covert Channels?

**Covert channels** hide communication within legitimate network traffic.

| Type | Example |
|------|---------|
| **Timing covert channel** | Use delay patterns in packets to encode data |
| **Storage covert channel** | Hide data in unused file space |
| **Packet header covert channel** | Use IP header fields to encode data |

---

### What Is Data Hiding on Disks?

**Disk data hiding** techniques store hidden data on storage devices:

| Technique | Description | Use |
|-----------|-------------|-----|
| **Alternate Data Streams (ADS)** | Windows NTFS feature; attach data to files | `echo secret > file.txt:hidden` |
| **Slack Space** | Unused space in file clusters | File carving recovery tools find this |
| **Encrypted Containers** | Create encrypted volume within file | VeraCrypt, TrueCrypt |
| **Hidden Partitions** | Create partition invisible to OS | VeraCrypt hidden volumes |

**Windows ADS Example:**

```batch
# Hide file in ADS
echo "Secret message" > visible.txt:hidden

# List ADS
dir /R visible.txt

# Read hidden data
more < visible.txt:hidden

# Delete ADS
type nul > visible.txt:hidden
```

---

### What Is Timestamp Manipulation?

**Timestamp manipulation** (timestomping) changes file modification/access/creation times to hide malware activity.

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

**Detection:** Examine file system metadata, event logs, and journal entries.

---

## SECTION 12: LOG MANIPULATION

### Why Would Attackers Manipulate Logs?

**Log manipulation** covers tracks of attacks by deleting or modifying evidence in system logs.

**Windows Event Log Clearing:**

```powershell
# Clear all event logs
wevtutil cl System
wevtutil cl Security
wevtutil cl Application

# Query and filter specific events
wevtutil qe Security /q:"*[System[(EventID=4624)]]" /f:text

# Clear events matching pattern
wevtutil cl Security
```

**Linux Log Manipulation:**

```bash
# Clear auth log
echo > /var/log/auth.log

# Clear command history
history -c

# Kill shell without saving history
kill -9 $$
```

**More Sophisticated Methods:**

- Edit logs while retaining checksums
- Selectively delete specific entries
- Modify log rotation configuration
- Compromise log forwarding services

---

### What Are Detection Evasion Techniques?

| Technique | Purpose |
|-----------|---------|
| **Log clearing** | Remove evidence of actions |
| **Timestamp manipulation** | Hide when actions occurred |
| **Log forwarding disruption** | Prevent remote backup of logs |
| **Syslog poisoning** | Send false log entries to obscure real activity |

**Defense:**

- Implement centralized logging (send to SIEM)
- Use immutable logs (write-once, read-many)
- Monitor log access and deletion attempts
- Alert on abnormal log activity

---

## SECTION 12B: CRYPTOCURRENCY MALWARE TECHNIQUES

### What Are Crypto Malware Techniques?

**Cryptocurrency-related malware** targets users' digital assets and financial information.

| Technique | Description | Impact |
|-----------|-------------|--------|
| **Crypto Clipping** | Replace copied crypto wallet address with attacker's address | User sends funds to attacker instead of intended recipient |
| **Crypto Skimming** | Steal cryptocurrency transactions and credentials | Drain cryptocurrency wallets; steal transaction data |

**How Crypto Clipping Works:**

```
1. Malware monitors clipboard for crypto wallet addresses
2. User copies legitimate wallet address to clipboard
3. Malware replaces address with attacker's address
4. User pastes address thinking it's legitimate
5. Funds sent to attacker instead
```

**Prevention:**

- Verify addresses before sending large amounts
- Use hardware wallets for storage
- Keep antivirus/malware protection updated
- Double-check transaction details before confirming

---

## SECTION 13: SIDE-CHANNEL ATTACKS

### What Is a Side-Channel Attack?

**Side-channel attacks** exploit physical information leaks from a cryptographic system, not mathematical weaknesses.

**Types of Side Channels:**

| Channel | Information Leaked | Example |
|---------|-------------------|---------|
| **Timing** | Time to complete operations | RSA decryption takes longer for some keys |
| **Power Analysis** | Electrical power consumption | Different CPU operations use different power |
| **Electromagnetic (EM)** | EM radiation emissions | CRT/LCD monitors emit scannable frequencies |
| **Acoustic** | Sound from hardware | CPUs produce identifiable noise patterns |
| **Cache** | CPU cache behavior | Spectre, Meltdown exploits |

**Famous Side-Channel Attacks:**

| Attack | Channel | Target |
|--------|---------|--------|
| **Timing Attack** | Timing | Break cryptographic keys by measuring response time |
| **Spectre** | Speculative execution | Leak arbitrary memory via CPU side effects |
| **Meltdown** | Cache + TLB | Read kernel memory from user space |
| **Rowhammer** | DRAM refresh patterns | Flip bits in adjacent memory rows |

---

## SECTION 14: COMMON CRYPTOGRAPHY MISTAKES

### What Are Critical Cryptography Errors?

| Mistake | Impact | Example | Fix |
|---------|--------|---------|-----|
| **Hardcoded Keys** | Keys compromised if source code leaked | API key in GitHub | Use key management services |
| **Weak Random Number Generator (RNG)** | Predictable keys generated | RAND() instead of secure random | Use `secrets` module (Python) or equivalent |
| **Using MD5 for Security** | Collisions found; broken | Password hashing with MD5 | Use bcrypt, scrypt, or Argon2 |
| **ECB Mode** | Patterns leak through encryption | Each block encrypted identically | Use GCM or CBC mode |
| **Reusing Nonce/IV** | Same keystream produced twice | Reusing IV with CBC | Generate random IV per message |
| **No Integrity Check** | Ciphertext can be modified undetected | Encryption without authentication | Use AEAD (GCM, ChaCha20-Poly1305) |
| **Outdated Algorithm** | Known attacks exist | Using DES or 3DES | Use AES or modern alternatives |
| **Key Stretching** | Passwords easily cracked | Hashing password once | Use PBKDF2, bcrypt, scrypt, or Argon2 |

---

## SECTION 15: MODERN AUTHENTICATION TRENDS

### What Is Zero Trust Security?

**Zero Trust** is a security principle: "Never trust, always verify"

**Traditional Model (Trust-based):**
- Devices inside corporate network trusted
- Devices outside untrusted
- Perimeter-based security

**Zero Trust Model (Verification-based):**
- All devices must authenticate and authorize
- Trust is conditional and continuous
- Network location irrelevant
- "Trust nothing by default"

**Implementation:**

- Multi-factor authentication for all access
- Continuous verification of device security posture
- Micro-segmentation of network
- Least privilege access

---

### What Is Passwordless Authentication?

**Passwordless authentication** eliminates traditional passwords in favor of stronger factors.

**Methods:**

| Method | How It Works | Strength |
|--------|------------|----------|
| **FIDO2/WebAuthn** | Hardware key or biometric | ✅ Strongest; phishing-resistant |
| **Windows Hello** | Facial recognition or fingerprint | ✅ Strong; platform-specific |
| **Magic Links** | Unique login URL in email | ⚠️ Medium; depends on email security |
| **SMS/Email Codes** | One-time code sent to device | ⚠️ Medium; vulnerable to SIM swap |

---

## KEY TAKEAWAYS

- **Cryptography goals:** Confidentiality, Integrity, Authenticity, Non-repudiation
- **Symmetric encryption:** Fast but key distribution is challenge (AES-GCM for modern use)
- **Asymmetric encryption:** Solves key distribution but slower (RSA, ECC)
- **Hashing:** One-way transformation; use SHA-256 or better (never MD5)
- **Salting:** Add random data before hashing to prevent rainbow tables
- **Digital certificates:** Bind public keys to identities; issued by CAs
- **TLS/HTTPS:** Uses RSA/ECC for key exchange, AES/ChaCha20 for encryption, SHA-256 for integrity
- **MFA:** Use multiple factors (knowledge, possession, inherence)
- **VPN:** Encrypts traffic but provider can see unencrypted data; use HTTPS for additional protection
- **Steganography:** Hides data existence (unlike encryption which makes data unreadable)
- **Zero Trust:** Never trust, always verify; modern security principle
- **Common mistakes:** Hardcoded keys, weak RNG, using MD5, ECB mode, reused IVs

---

## STUDY CHECKLIST - PART 5 CRYPTOGRAPHY, ENCRYPTION & AUTHENTICATION

Use this checklist to verify your mastery of key concepts:

### Cryptography Fundamentals
- [ ] What is cryptography?
- [ ] What are the four goals of cryptography (CIA + non-repudiation)?
- [ ] What is the difference between confidentiality and authenticity?
- [ ] What is non-repudiation and why is it important?

### Symmetric Encryption
- [ ] What is symmetric encryption?
- [ ] What are advantages and disadvantages of symmetric encryption?
- [ ] What is AES (Advanced Encryption Standard)?
- [ ] What is the difference between AES-128, AES-192, and AES-256?
- [ ] What is DES and why is it no longer used?
- [ ] What is 3DES and what is its status?
- [ ] What are AES modes of operation (ECB, CBC, CTR, GCM)?
- [ ] Why is ECB mode insecure?
- [ ] What is an Initialization Vector (IV)?
- [ ] What is GCM mode and what does it provide?

### Asymmetric Encryption
- [ ] What is asymmetric encryption?
- [ ] What is the difference between public and private keys?
- [ ] How do you encrypt with public key and decrypt with private key?
- [ ] What is RSA (Rivest-Shamir-Adleman)?
- [ ] What is ECC (Elliptic Curve Cryptography)?
- [ ] Why is ECC becoming more popular than RSA?
- [ ] What are recommended key sizes for RSA and ECC?

### Digital Signatures
- [ ] What is a digital signature?
- [ ] How do you create a digital signature?
- [ ] How do you verify a digital signature?
- [ ] What does a signature prove (authenticity and non-repudiation)?
- [ ] What is the difference between encryption and signing?

### Hashing
- [ ] What is hashing?
- [ ] What are properties of a good hash function?
- [ ] What is the difference between hashing and encryption?
- [ ] What is MD5 and what is its status?
- [ ] What is SHA-1 and what is its status?
- [ ] What is SHA-256 and why is it recommended?
- [ ] What is SHA-3 and how does it compare to SHA-2?
- [ ] What are uses of hashing?
- [ ] What is a hash collision?
- [ ] Can you reverse a hash?
- [ ] What is salting and why is it important?
- [ ] What are key derivation functions (PBKDF2, bcrypt, scrypt, Argon2)?

### Password Cracking & Tools
- [ ] What is Hashcat and what does it do?
- [ ] What is John the Ripper?
- [ ] What is Crunch used for?
- [ ] What is CeWL and how is it used?
- [ ] What are password cracking techniques?

### Cryptographic Tools
- [ ] What is OpenSSL and what can it do?
- [ ] How do you generate RSA keys with OpenSSL?
- [ ] How do you encrypt files with OpenSSL?
- [ ] How do you create and verify digital signatures with OpenSSL?
- [ ] What is GPG (GNU Privacy Guard)?
- [ ] How do you encrypt files with GPG?
- [ ] How do you sign documents with GPG?
- [ ] What are file integrity tools (SHA-256, MD5, BLAKE2)?

### Certificates & PKI
- [ ] What is a digital certificate?
- [ ] What does a certificate contain?
- [ ] What is a Certificate Authority (CA)?
- [ ] What is PKI (Public Key Infrastructure)?
- [ ] What are components of PKI (Root CA, Intermediate CA, End-entity)?
- [ ] What is a certificate chain of trust?
- [ ] What is certificate pinning?
- [ ] How do you bypass certificate pinning?
- [ ] What is a CRL (Certificate Revocation List)?
- [ ] What is OCSP (Online Certificate Status Protocol)?

### TLS/SSL & HTTPS
- [ ] What is TLS (Transport Layer Security)?
- [ ] What is the difference between SSL and TLS?
- [ ] What TLS versions are secure?
- [ ] What is the TLS handshake?
- [ ] How many round-trips does TLS 1.2 require?
- [ ] How many round-trips does TLS 1.3 require?
- [ ] What is a cipher suite?
- [ ] What ciphers are used in HTTPS (key exchange, encryption, integrity)?
- [ ] What is Forward Secrecy?
- [ ] What is HSTS (HTTP Strict-Transport-Security)?

### Authentication Systems
- [ ] What is authentication?
- [ ] What are authentication factors (knowledge, possession, inherence)?
- [ ] What is Multi-Factor Authentication (MFA)?
- [ ] What is 2FA and what are examples?
- [ ] What is TOTP (Time-based One-Time Password)?
- [ ] What is HOTP (HMAC-based One-Time Password)?
- [ ] What is the difference between TOTP and HOTP?
- [ ] What are hardware security keys (YubiKey, FIDO2)?
- [ ] What is FIDO2 and U2F?
- [ ] Why are hardware keys phishing-resistant?

### Advanced Authentication Protocols
- [ ] What is Kerberos?
- [ ] How does Kerberos authentication work?
- [ ] What is a TGT (Ticket Granting Ticket)?
- [ ] What is Kerberoasting and what is its impact?
- [ ] What is a Golden Ticket attack?
- [ ] What is a Silver Ticket attack?
- [ ] What is JWT (JSON Web Token)?
- [ ] What is the structure of a JWT (Header, Payload, Signature)?
- [ ] What are JWT vulnerabilities?
- [ ] What is algorithm confusion in JWT?
- [ ] What is OAuth 2.0?
- [ ] What are OAuth roles (Resource Owner, Client, Authorization Server)?
- [ ] What is SAML (Security Assertion Markup Language)?
- [ ] What is the difference between SAML and OAuth?

### VPN (Virtual Private Network)
- [ ] What is a VPN?
- [ ] How does VPN encryption work?
- [ ] What can and cannot a VPN protect?
- [ ] What is DNS leak?
- [ ] What is WebRTC leak?
- [ ] What are VPN protocols (OpenVPN, WireGuard, IPSec, L2TP, PPTP)?
- [ ] What is OpenVPN and what are its characteristics?
- [ ] What is WireGuard and what are its advantages?
- [ ] What is IPSec and what are its components?
- [ ] What is AH (Authentication Header)?
- [ ] What is ESP (Encapsulating Security Payload)?
- [ ] What is IKE (Internet Key Exchange)?
- [ ] What are IPSec modes (Transport, Tunnel)?
- [ ] What is a Security Association (SA)?
- [ ] What is AnonSurf and what does it do?
- [ ] What is torproxy?
- [ ] What is Squid Proxy?
- [ ] What is Tor and how does it work?
- [ ] What are VPN privacy concerns (DNS leaks, WebRTC, IP loggers)?
- [ ] What are CanaryTokens and why are they important?

### Folder/Disk Encryption
- [ ] What is disk encryption?
- [ ] What is BitLocker and what is it used for?
- [ ] What is FileVault 2?
- [ ] What is LUKS and what is it used for?
- [ ] What is gocryptfs?
- [ ] What is VeraCrypt?
- [ ] What is TrueCrypt and what is its status?

### Steganography & Data Hiding
- [ ] What is steganography?
- [ ] What is the difference between steganography and encryption?
- [ ] What are examples of steganography (image, audio, video)?
- [ ] What is a covert channel?
- [ ] What is Alternate Data Streams (ADS)?
- [ ] How do you create and read ADS on Windows?
- [ ] What is slack space?
- [ ] What are encrypted containers?

### Timestamp Manipulation
- [ ] What is timestamp manipulation (timestomping)?
- [ ] Why would an attacker manipulate timestamps?
- [ ] How do you change timestamps on Windows?
- [ ] How do you change timestamps on Linux?
- [ ] What are detection methods for timestomping?

### Log Manipulation
- [ ] Why would attackers manipulate logs?
- [ ] How do you clear Windows Event Logs?
- [ ] How do you clear Linux logs?
- [ ] What is log forwarding and why is it important?
- [ ] How do you detect log manipulation?

### Side-Channel Attacks
- [ ] What is a side-channel attack?
- [ ] What are types of side channels (timing, power, EM)?
- [ ] What is timing attack?
- [ ] What is power analysis?
- [ ] What is Spectre?
- [ ] What is Meltdown?
- [ ] What is Rowhammer?
- [ ] How do you mitigate side-channel attacks?

### Common Cryptography Mistakes
- [ ] What is hardcoded key and why is it dangerous?
- [ ] What is weak RNG and what is the impact?
- [ ] Why should you never use MD5 for passwords?
- [ ] Why is ECB mode insecure?
- [ ] What is nonce/IV reuse and what does it cause?
- [ ] Why is integrity checking important?
- [ ] What algorithms are outdated?
- [ ] What is key stretching and what are methods?

### Cryptocurrency & Malware Techniques
- [ ] What is crypto clipping?
- [ ] What is crypto skimming?
- [ ] How does crypto clipping malware work?
- [ ] How do you prevent crypto clipping attacks?

### Modern Authentication
- [ ] What is Zero Trust security?
- [ ] How does Zero Trust differ from traditional security?
- [ ] What is passwordless authentication?
- [ ] What are passwordless methods (FIDO2, magic links)?
- [ ] What is WebAuthn?
- [ ] What is Windows Hello?

---

**Total Study Questions:** 250+ concepts to master