# Nmap Cheat Sheet

Nmap (Network Mapper) is a powerful open-source tool for network discovery and security auditing. It's widely used by network administrators and security professionals for port scanning, host discovery, service detection, and vulnerability assessment.

---

## Table of Contents
- [Installation](#installation)
- [Basic Scanning](#basic-scanning)
- [Host Discovery](#host-discovery)
- [Port Scanning Techniques](#port-scanning-techniques)
- [Service and Version Detection](#service-and-version-detection)
- [OS Detection](#os-detection)
- [Nmap Scripting Engine (NSE)](#nmap-scripting-engine-nse)
- [Timing and Performance](#timing-and-performance)
- [Firewall Evasion](#firewall-evasion)
- [Output Formats](#output-formats)
- [Common Use Cases](#common-use-cases)
- [Security Considerations](#security-considerations)

---

## Installation

### Linux/Unix
```bash
# Debian/Ubuntu
sudo apt-get install nmap

# Red Hat/CentOS/Fedora
sudo yum install nmap
sudo dnf install nmap

# Arch Linux
sudo pacman -S nmap

# From source
wget https://nmap.org/dist/nmap-7.94.tar.bz2
tar -xjf nmap-7.94.tar.bz2
cd nmap-7.94
./configure
make
sudo make install
```

### Windows/macOS
```bash
# Download from https://nmap.org/download.html
# Or use package managers:

# macOS with Homebrew
brew install nmap

# Windows with Chocolatey
choco install nmap
```

## Basic Scanning

### Target Specification
| Target Type | Example | Description |
|-------------|---------|-------------|
| Single IP | `nmap 192.168.1.1` | Scan single host |
| IP Range | `nmap 192.168.1.1-254` | Scan IP range |
| Subnet | `nmap 192.168.1.0/24` | Scan entire subnet |
| Multiple IPs | `nmap 192.168.1.1,100,254` | Scan specific IPs |
| Hostname | `nmap google.com` | Scan by hostname |
| Input file | `nmap -iL targets.txt` | Scan targets from file |
| Exclude | `nmap 192.168.1.0/24 --exclude 192.168.1.1` | Exclude specific hosts |

### Basic Commands
```bash
# Simple scan
nmap google.com

# Scan specific ports
nmap -p 80,443 google.com
nmap -p 1-1000 google.com
nmap -p- google.com  # Scan all 65535 ports

# Scan multiple targets
nmap google.com facebook.com
nmap 192.168.1.1-10
nmap 192.168.1.0/24

# Verbose output
nmap -v google.com
nmap -vv google.com  # Very verbose
```

## Host Discovery

### Discovery Techniques
```bash
# Ping scan only (no port scan)
nmap -sn 192.168.1.0/24

# No ping (assume all hosts are up)
nmap -Pn 192.168.1.1

# TCP SYN ping
nmap -PS22,80,443 192.168.1.0/24

# TCP ACK ping
nmap -PA22,80,443 192.168.1.0/24

# UDP ping
nmap -PU53,123,161 192.168.1.0/24

# ICMP ping types
nmap -PE 192.168.1.0/24  # Echo request
nmap -PP 192.168.1.0/24  # Timestamp request
nmap -PM 192.168.1.0/24  # Address mask request

# ARP ping (local network only)
nmap -PR 192.168.1.0/24

# List scan (no ping or port scan)
nmap -sL 192.168.1.0/24
```

## Port Scanning Techniques

### Scan Types
```bash
# TCP SYN scan (default, requires root)
nmap -sS 192.168.1.1

# TCP Connect scan (doesn't require root)
nmap -sT 192.168.1.1

# UDP scan
nmap -sU 192.168.1.1
nmap -sU -p 53,67,68,69,123,161,162 192.168.1.1

# TCP ACK scan (firewall detection)
nmap -sA 192.168.1.1

# TCP Window scan
nmap -sW 192.168.1.1

# TCP Maimon scan
nmap -sM 192.168.1.1

# TCP FIN scan
nmap -sF 192.168.1.1

# TCP NULL scan
nmap -sN 192.168.1.1

# TCP Xmas scan
nmap -sX 192.168.1.1

# IP protocol scan
nmap -sO 192.168.1.1

# SCTP INIT scan
nmap -sY 192.168.1.1

# SCTP COOKIE ECHO scan
nmap -sZ 192.168.1.1
```

### Port States
- **Open**: Port is accepting connections
- **Closed**: Port is accessible but no application listening
- **Filtered**: Packet filtering prevents determination
- **Unfiltered**: Accessible but can't determine if open/closed
- **Open|Filtered**: Can't determine between open and filtered
- **Closed|Filtered**: Can't determine between closed and filtered

## Service and Version Detection

### Service Detection
```bash
# Service version detection
nmap -sV 192.168.1.1

# Service version detection with intensity
nmap -sV --version-intensity 0 192.168.1.1  # Light
nmap -sV --version-intensity 9 192.168.1.1  # Aggressive

# Version detection for all ports
nmap -sV -p- 192.168.1.1

# Service detection with common ports
nmap -sV --top-ports 1000 192.168.1.1

# Aggressive service detection
nmap -A 192.168.1.1  # OS detection, version detection, script scanning, traceroute
```

### Version Scan Examples
```bash
# Detect web server versions
nmap -sV -p 80,443,8080,8443 192.168.1.1

# Detect database versions
nmap -sV -p 1433,3306,5432,1521,27017 192.168.1.1

# Detect mail server versions
nmap -sV -p 25,110,143,993,995 192.168.1.1

# Detect SSH versions
nmap -sV -p 22 192.168.1.0/24
```

## OS Detection

### OS Fingerprinting
```bash
# OS detection
nmap -O 192.168.1.1

# Aggressive OS detection
nmap -O --osscan-guess 192.168.1.1

# OS detection without port scan
nmap -O -Pn 192.168.1.1

# OS detection for multiple hosts
nmap -O 192.168.1.1-10

# Detailed OS information
nmap -O -v 192.168.1.1
```

## Nmap Scripting Engine (NSE)

### Script Categories
| Category | Description | Example |
|----------|-------------|---------|
| `auth` | Authentication bypass | `nmap --script auth 192.168.1.1` |
| `broadcast` | Network broadcast scripts | `nmap --script broadcast` |
| `brute` | Brute force attacks | `nmap --script brute 192.168.1.1` |
| `default` | Default safe scripts | `nmap -sC 192.168.1.1` |
| `discovery` | Host/service discovery | `nmap --script discovery 192.168.1.1` |
| `dos` | Denial of service | `nmap --script dos 192.168.1.1` |
| `exploit` | Exploit vulnerabilities | `nmap --script exploit 192.168.1.1` |
| `fuzzer` | Fuzzing scripts | `nmap --script fuzzer 192.168.1.1` |
| `intrusive` | Intrusive scripts | `nmap --script intrusive 192.168.1.1` |
| `malware` | Malware detection | `nmap --script malware 192.168.1.1` |
| `safe` | Safe scripts | `nmap --script safe 192.168.1.1` |
| `version` | Version detection | `nmap --script version 192.168.1.1` |
| `vuln` | Vulnerability detection | `nmap --script vuln 192.168.1.1` |

### Common NSE Scripts
```bash
# Default scripts
nmap -sC 192.168.1.1

# Vulnerability scanning
nmap --script vuln 192.168.1.1

# HTTP enumeration
nmap --script http-enum 192.168.1.1 -p 80,443

# SMB enumeration
nmap --script smb-enum-shares,smb-enum-users 192.168.1.1 -p 445

# DNS enumeration
nmap --script dns-brute google.com

# SSL certificate information
nmap --script ssl-cert,ssl-enum-ciphers 192.168.1.1 -p 443

# Database enumeration
nmap --script mysql-enum 192.168.1.1 -p 3306
nmap --script ms-sql-info 192.168.1.1 -p 1433

# Brute force attacks
nmap --script ftp-brute 192.168.1.1 -p 21
nmap --script ssh-brute 192.168.1.1 -p 22
nmap --script http-brute 192.168.1.1 -p 80
```

### Script Arguments
```bash
# Pass arguments to scripts
nmap --script http-enum --script-args http-enum.basepath='/admin/' 192.168.1.1

# Multiple script arguments
nmap --script brute --script-args userdb=users.txt,passdb=passwords.txt 192.168.1.1

# Script help
nmap --script-help vuln
nmap --script-help http-enum
```

### Custom Script Locations
```bash
# List available scripts
ls /usr/share/nmap/scripts/
nmap --script-help "*http*"

# Update script database
nmap --script-updatedb

# Run specific script file
nmap --script /path/to/custom-script.nse 192.168.1.1
```

## Timing and Performance

### Timing Templates
```bash
# Paranoid (0) - Very slow, IDS evasion
nmap -T0 192.168.1.1

# Sneaky (1) - Slow, IDS evasion
nmap -T1 192.168.1.1

# Polite (2) - Less bandwidth and CPU
nmap -T2 192.168.1.1

# Normal (3) - Default
nmap -T3 192.168.1.1

# Aggressive (4) - Fast scan
nmap -T4 192.168.1.1

# Insane (5) - Very fast, may miss results
nmap -T5 192.168.1.1
```

### Custom Timing
```bash
# Custom timing parameters
nmap --min-rate 1000 192.168.1.1
nmap --max-rate 5000 192.168.1.1

# Parallel scanning
nmap --min-parallelism 100 192.168.1.1
nmap --max-parallelism 300 192.168.1.1

# Timeouts
nmap --host-timeout 5m 192.168.1.1
nmap --scan-delay 1s 192.168.1.1

# Retries
nmap --max-retries 3 192.168.1.1
```

## Firewall Evasion

### Fragmentation
```bash
# Fragment packets
nmap -f 192.168.1.1

# Use specific MTU
nmap --mtu 16 192.168.1.1
nmap --mtu 24 192.168.1.1
```

### Decoy Scanning
```bash
# Use decoy IP addresses
nmap -D 192.168.1.100,192.168.1.101,ME 192.168.1.1
nmap -D RND:10 192.168.1.1  # Random decoys

# Idle scan (zombie scan)
nmap -sI 192.168.1.100 192.168.1.1
```

### Source Port Manipulation
```bash
# Use specific source port
nmap --source-port 53 192.168.1.1
nmap -g 53 192.168.1.1

# Use random source port
nmap --source-port 20 192.168.1.1  # FTP data port
nmap --source-port 443 192.168.1.1  # HTTPS
```

### Other Evasion Techniques
```bash
# Append random data
nmap --data-length 25 192.168.1.1

# Use IPv6
nmap -6 2001:db8::1

# Spoof MAC address
nmap --spoof-mac 00:11:22:33:44:55 192.168.1.1
nmap --spoof-mac Dell 192.168.1.1
nmap --spoof-mac 0 192.168.1.1  # Random MAC

# Bad checksums (may bypass some firewalls)
nmap --badsum 192.168.1.1
```

## Output Formats

### Output Options
```bash
# Normal output
nmap 192.168.1.1 > normal.txt

# XML output
nmap -oX scan.xml 192.168.1.1

# Grepable output
nmap -oG scan.grep 192.168.1.1

# All major formats
nmap -oA scan 192.168.1.1

# Script kiddie format
nmap -oS scan.txt 192.168.1.1

# No output
nmap -oN /dev/null 192.168.1.1

# Append to existing file
nmap --append-output -oN scan.txt 192.168.1.1
```

### Verbosity and Debugging
```bash
# Verbose levels
nmap -v 192.168.1.1     # Level 1
nmap -vv 192.168.1.1    # Level 2
nmap -vvv 192.168.1.1   # Level 3

# Debug levels
nmap -d 192.168.1.1     # Level 1
nmap -dd 192.168.1.1    # Level 2
nmap -ddd 192.168.1.1   # Level 3

# Reason for port states
nmap --reason 192.168.1.1

# Packet trace
nmap --packet-trace 192.168.1.1
```

## Common Use Cases

### Network Discovery
```bash
# Discover live hosts on network
nmap -sn 192.168.1.0/24

# Quick scan of common ports
nmap --top-ports 100 192.168.1.0/24

# Comprehensive network scan
nmap -A -T4 192.168.1.0/24
```

### Web Application Testing
```bash
# Web server enumeration
nmap -p 80,443 --script http-enum,http-headers,http-methods 192.168.1.1

# SSL/TLS testing
nmap -p 443 --script ssl-cert,ssl-enum-ciphers,ssl-heartbleed 192.168.1.1

# Web vulnerability scanning
nmap -p 80,443 --script http-vuln* 192.168.1.1
```

### Database Security Testing
```bash
# MySQL
nmap -p 3306 --script mysql-info,mysql-enum,mysql-brute,mysql-vuln* 192.168.1.1

# MSSQL
nmap -p 1433 --script ms-sql-info,ms-sql-enum,ms-sql-brute,ms-sql-vuln* 192.168.1.1

# PostgreSQL
nmap -p 5432 --script pgsql-brute 192.168.1.1

# MongoDB
nmap -p 27017 --script mongodb-info,mongodb-brute 192.168.1.1
```

### SMB/NetBIOS Testing
```bash
# SMB enumeration
nmap -p 445 --script smb-enum-shares,smb-enum-users,smb-enum-domains 192.168.1.1

# SMB vulnerabilities
nmap -p 445 --script smb-vuln-ms17-010,smb-vuln-conficker 192.168.1.1

# NetBIOS information
nmap -p 137,138,139 --script nbstat,smb-os-discovery 192.168.1.1
```

### Email Server Testing
```bash
# SMTP enumeration
nmap -p 25 --script smtp-enum-users,smtp-commands,smtp-vuln* 192.168.1.1

# POP3/IMAP testing
nmap -p 110,143,993,995 --script pop3-capabilities,imap-capabilities 192.168.1.1
```

### DNS Testing
```bash
# DNS information gathering
nmap --script dns-zone-transfer,dns-recursion,dns-cache-snoop google.com

# DNS brute forcing
nmap --script dns-brute --script-args dns-brute.threads=10 google.com
```

## Security Considerations

### Legal and Ethical Use
- **Always get permission** before scanning networks you don't own
- Follow responsible disclosure practices
- Be aware of local laws and regulations
- Use appropriate timing to avoid DoS conditions

### Stealth Considerations
```bash
# Stealthy scanning techniques
nmap -sS -T1 -f --randomize-hosts 192.168.1.0/24

# Avoid detection
nmap -D RND:10 --spoof-mac 0 -T2 192.168.1.1

# Use different source ports
nmap --source-port 53 -T2 192.168.1.1
```

### Detection Avoidance
```bash
# Fragmented scan with decoys
nmap -f -D 192.168.1.5,192.168.1.6,ME --scan-delay 10ms 192.168.1.1

# Slow scan with random order
nmap -T1 --randomize-hosts -f 192.168.1.0/24

# Use IPv6 if available
nmap -6 --top-ports 100 2001:db8::/64
```

### Best Practices
1. **Start with host discovery** before port scanning
2. **Use appropriate timing** based on network conditions
3. **Save scan results** for comparison and documentation
4. **Update Nmap regularly** for latest features and scripts
5. **Understand the target environment** before scanning
6. **Use least intrusive methods** first
7. **Document findings properly** for reporting

---

## Resources
- [Nmap Official Documentation](https://nmap.org/docs.html)
- [Nmap Network Scanning Book](https://nmap.org/book/)
- [NSE Scripts Reference](https://nmap.org/nsedoc/)
- [Nmap Cheat Sheet by SANS](https://www.sans.org/posters/nmap-cheat-sheet/)
- [Legal Guidelines for Network Scanning](https://nmap.org/book/legal-issues.html)

---
*Originally compiled from various sources. Contributions welcome!*