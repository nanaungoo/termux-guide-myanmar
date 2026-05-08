# 07 — Networking Tools

> **Level:** Intermediate | **Termux**

## Network Connectivity

### Check Connection
```bash
ping -c 4 google.com        # Ping test
ping6 -c 4 google.com       # IPv6 ping
curl ifconfig.me             # Public IP
ip addr show                 # Local IP
```

### DNS Tools
```bash
nslookup google.com          # DNS lookup
dig google.com               # Detailed DNS
host google.com              # Simple DNS
```

## curl

curl သည် URL ဖြင့် data transfer tool ဖြစ်ပါတယ်။

### Basic Usage
```bash
curl https://example.com                # GET request
curl -o file.zip https://ex.com/f.zip   # Download
curl -O https://ex.com/file.txt         # Download (same name)
curl -L https://ex.com                  # Follow redirects
```

### HTTP Methods
```bash
curl -X GET https://api.example.com
curl -X POST -d '{"key":"value"}' -H "Content-Type: application/json" https://api.example.com
curl -X PUT -d '{"key":"new"}' https://api.example.com/items/1
curl -X DELETE https://api.example.com/items/1
```

### Headers & Auth
```bash
curl -H "Authorization: Bearer TOKEN" https://api.example.com
curl -H "Content-Type: application/json" https://api.example.com
curl -u username:password https://api.example.com
```

### Upload
```bash
curl -F "file=@myfile.txt" https://example.com/upload
curl -T file.txt ftp://ftp.example.com/
```

### Advanced Options
```bash
curl -v https://example.com             # Verbose
curl -s https://example.com             # Silent
curl -k https://self-signed.com         # Skip SSL verify
curl --retry 3 https://example.com      # Retry on failure
curl --max-time 30 https://example.com  # Timeout
curl -# -O https://example.com/large    # Progress bar
```

## wget

wget သည် download tool ဖြစ်ပါတယ်။

### Basic Usage
```bash
wget https://example.com/file.zip           # Download
wget -O name.zip https://ex.com/file.zip    # Custom filename
wget -c https://ex.com/large.zip            # Continue partial
wget -q https://ex.com/file                 # Quiet mode
```

### Recursive Download
```bash
wget -r https://example.com/                # Recursive
wget -r -l 2 https://example.com/           # Depth limit
wget -r -np https://example.com/dir/        # No parent
wget -r -A "*.pdf" https://example.com/     # Accept pattern
```

### Multiple Downloads
```bash
wget -i urls.txt                            # From file
wget https://ex.com/{file1,file2,file3}     # Multiple URLs
```

### Options
```bash
wget --limit-rate=1m https://ex.com/large   # Speed limit
wget --tries=5 https://ex.com/file          # Retry count
wget -b https://ex.com/large                # Background
wget --mirror https://example.com/           # Mirror site
```

## SSH

### SSH Client
```bash
ssh user@hostname               # Connect
ssh -p 2222 user@hostname       # Custom port
ssh -i keyfile user@hostname    # With key file
ssh user@hostname "command"     # Run command
```

### SSH Key Generation
```bash
ssh-keygen -t ed25519              # Ed25519 key
ssh-keygen -t rsa -b 4096          # RSA key
ssh-keygen -t ed25519 -f ~/.ssh/mykey  # Custom filename
```

### Copy Keys
```bash
ssh-copy-id user@hostname          # Copy public key
cat ~/.ssh/id_ed25519.pub          # View public key
```

### SSH Config
`~/.ssh/config`:
```
Host myserver
    HostName 192.168.1.100
    User admin
    Port 2222
    IdentityFile ~/.ssh/mykey
```

### SSH Tunneling
```bash
ssh -L 8080:localhost:80 user@server    # Local tunnel
ssh -R 9090:localhost:90 user@server    # Remote tunnel
ssh -D 1080 user@server                 # SOCKS proxy
```

### SCP (Secure Copy)
```bash
scp file.txt user@host:/path/           # Upload
scp user@host:/path/file.txt ./         # Download
scp -r directory/ user@host:/path/      # Recursive
```

### SFTP
```bash
sftp user@hostname                      # Interactive SFTP
sftp> get file.txt                      # Download
sftp> put file.txt                      # Upload
sftp> ls                               # List
sftp> quit                              # Exit
```

## Network Diagnostics

### netstat / ss
```bash
netstat -tulanp                        # Active connections
ss -tulanp                             # Modern alternative
ss -ltn                                # Listening ports
```

### nmap
```bash
pkg install nmap
nmap 192.168.1.1                       # Scan host
nmap -sn 192.168.1.0/24               # Network scan
nmap -sV 192.168.1.1                   # Service detection
nmap -p 1-1000 192.168.1.1             # Port range
```

### traceroute
```bash
traceroute google.com                   # Route trace
traceroute -I google.com               # ICMP mode
```

### ifconfig / ip
```bash
ifconfig                                # Interface config
ip addr show                            # IP addresses
ip route show                           # Routing table
ip link show                            # Link status
```

### tcpdump
```bash
tcpdump -i any                         # Capture all
tcpdump -i wlan0 port 80               # HTTP traffic
tcpdump -w capture.pcap                # Save to file
tcpdump -r capture.pcap                # Read capture
```

## HTTP Server

### Python HTTP Server
```bash
python3 -m http.server 8080            # Serve current dir
python3 -m http.server 8080 --bind 0.0.0.0  # All interfaces
```

### Node.js HTTP Server
```bash
npx http-server -p 8080                # Quick server
```

## WiFi Tools

### Termux API WiFi
```bash
pkg install termux-api
termux-wifi-connectioninfo             # WiFi info
termux-wifi-scaninfo                   # Scan networks
```

## Bandwidth Testing

### speedtest
```bash
pkg install python
pip install speedtest-cli
speedtest-cli                          # Speed test
speedtest-cli --simple                 # Simple output
```

## Port Forwarding

### ngrok
```bash
# Download ngrok
curl -O https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-arm.zip
unzip ngrok-stable-linux-arm.zip
./ngrok http 8080                      # Expose local server
```

## Tips

1. **curl vs wget** — API work → curl, downloads → wget
2. **SSH keys** — Password authentication ထက် keys ကို သုံးပါ
3. **Background** — Long downloads → `wget -b` or `&`
4. **Resume** — `wget -c` or `curl -C -` ဖြင့် resume
5. **Timeout** — `--max-time` ထည့်ပါ hangs ကာကွယ်ရန်

## Next
→ [08 — Python Development](08-development-python.md)
