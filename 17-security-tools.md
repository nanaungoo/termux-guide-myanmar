# 17 — Security Tools

> **Level:** Advanced | **Termux**

## Security Overview

Termux သည် security tools အမျိုးမျိုး run လုပ်နိုင်ပါတယ်။

> ⚠️ **Ethical Use Only** — Security tools များကို သင့် own systems ပေါ်မှာပဲ authorized testing အတွက် သုံးပါ။

## Network Analysis

### nmap
```bash
pkg install nmap

# Scan host
nmap 192.168.1.1

# Scan network
nmap -sn 192.168.1.0/24

# Service detection
nmap -sV 192.168.1.1

# Port range
nmap -p 1-1000 192.168.1.1

# OS detection
nmap -O 192.168.1.1

# Script scan
nmap --script vuln 192.168.1.1
```

### netcat
```bash
pkg install netcat-openbsd

# Listen
nc -lvp 1234

# Connect
nc hostname 1234

# Port scan
nc -zv hostname 1-1000

# File transfer
# Receiver:
nc -lvp 1234 > file.txt
# Sender:
nc hostname 1234 < file.txt
```

### tcpdump
```bash
pkg install tcpdump

# Capture all
tcpdump -i any

# Capture specific port
tcpdump -i wlan0 port 80

# Save to file
tcpdump -w capture.pcap

# Read capture
tcpdump -r capture.pcap

# Filter by host
tcpdump host 192.168.1.1
```

### Wireshark (tshark)
```bash
pkg install tshark

# Capture
tshark -i wlan0

# Filter
tshark -i wlan0 -f "port 80"

# Read pcap
tshark -r capture.pcap
```

## Cryptography

### OpenSSL
```bash
pkg install openssl

# Generate key
openssl genrsa -out key.pem 2048

# Generate certificate
openssl req -new -x509 -key key.pem -out cert.pem -days 365

# Encrypt file
openssl enc -aes-256-cbc -in file.txt -out file.enc

# Decrypt file
openssl enc -d -aes-256-cbc -in file.enc -out file.txt

# Hash
openssl dgst -sha256 file.txt
```

### GnuPG
```bash
pkg install gnupg

# Generate key
gpg --full-generate-key

# Encrypt
gpg -e -r user@email.com file.txt

# Decrypt
gpg -d file.txt.gpg

# Sign
gpg --sign file.txt

# Verify
gpg --verify file.txt.gpg
```

### Hash Tools
```bash
# MD5
md5sum file.txt

# SHA256
sha256sum file.txt

# SHA512
sha512sum file.txt
```

## Password Tools

### Password Generation
```bash
# Random password
openssl rand -base64 32

# Using python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# pwgen
pkg install pwgen
pwgen 16 1
```

### Password Manager
```bash
# pass (Unix password manager)
pkg install pass
pass init "GPG Key ID"
pass insert myservice/password
pass show myservice/password
```

## Forensics

### File Analysis
```bash
# File type
file suspicious_file

# Strings
strings suspicious_binary

# Hex dump
xxd file | head -20

# Hex editor
pkg install hexedit
hexedit file
```

### Disk Analysis
```bash
# Disk usage
du -sh /path

# Find large files
find / -size +100M 2>/dev/null

# Find recently modified
find / -mtime -1 2>/dev/null
```

### Log Analysis
```bash
# Search logs
grep "error" /var/log/*.log

# Count occurrences
grep -c "failed" auth.log

# Timeline
sort -k1,2 access.log
```

## Web Security

### curl (Testing)
```bash
# Headers
curl -I https://example.com

# Follow redirects
curl -L -I https://example.com

# POST data
curl -X POST -d "user=test&pass=test" https://example.com/login

# Custom headers
curl -H "X-Forwarded-For: 127.0.0.1" https://example.com
```

### httpie
```bash
pip install httpie
http GET https://example.com
http POST https://example.com/data key=value
```

## Encryption Tools

### age (Modern Encryption)
```bash
# Install (compile from source)
pkg install age

# Generate key
age-keygen -o key.txt

# Encrypt
age -r PUBLIC_KEY -o file.age file.txt

# Decrypt
age -d -i key.txt -o file.txt file.age
```

### ccrypt
```bash
pkg install ccrypt

# Encrypt
ccrypt file.txt

# Decrypt
ccdecrypt file.txt.cpt
```

## Network Security

### SSH Hardening
```bash
# ~/.ssh/config
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    StrictHostKeyChecking ask
    IdentityFile ~/.ssh/id_ed25519
```

### VPN (WireGuard)
```bash
pkg install wireguard-tools

# Generate keys
wg genkey | tee privatekey | wg pubkey > publickey

# Config
cat > wg0.conf << EOF
[Interface]
PrivateKey = PRIVATE_KEY
Address = 10.0.0.2/24
DNS = 1.1.1.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = server:51820
AllowedIPs = 0.0.0.0/0
EOF

# Connect
wg-quick up wg0
```

### DNS Security
```bash
# DNS over HTTPS
curl -s "https://dns.google/resolve?name=example.com&type=A"

# dig with specific server
dig @1.1.1.1 example.com
```

## Secure Communication

### Signal CLI (if available)
```bash
# Requires Signal registration
```

### Encrypted File Transfer
```bash
# GPG encrypted transfer
gpg -e -r recipient file.txt
scp file.txt.gpg user@host:/path/

# Age encrypted transfer
age -r PUBLIC_KEY -o file.age file.txt
scp file.age user@host:/path/
```

## Security Best Practices

### System Hardening
```bash
# Update regularly
pkg update && pkg upgrade

# Minimal packages
apt autoremove

# Check running processes
ps aux

# Check open ports
ss -tulanp
```

### SSH Security
```bash
# Key-only auth
# /etc/ssh/sshd_config
PasswordAuthentication no
PubkeyAuthentication yes

# Strong keys
ssh-keygen -t ed25519
```

### File Permissions
```bash
# Sensitive files
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 700 ~/.ssh
```

## Tips

1. **Legal Only** — သင့် own systems ပေါ်မှာပဲ test ပါ
2. **Update** — Tools များကို update ထားပါ
3. **Logs** — Activity logs ထားပါ
4. **Encryption** — Sensitive data ကို အမြဲ encrypt ပါ
5. **VPN** — Public WiFi မှာ VPN သုံးပါ

## Next
→ [18 — Differences from Linux](18-differences-from-linux.md)
