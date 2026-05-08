# 12 — Remote Access

> **Level:** Intermediate | **Termux**

## SSH Server (Termux as Server)

### Install & Setup
```bash
# OpenSSH install
pkg install openssh

# Host key generate (ပထမဆုံး)
ssh-keygen -A

# Start SSH server
sshd
```

### SSH Server Configuration
```bash
# Config file
nano $PREFIX/etc/ssh/sshd_config
```

Important settings:
```
Port 8022                    # Default Termux port
PasswordAuthentication yes   # Password auth
PubkeyAuthentication yes     # Key auth
```

### Set Password
```bash
passwd                       # Password သတ်မှတ်
```

### Connect from PC
```bash
ssh -p 8022 user@phone-ip
ssh -p 8022 192.168.1.100
```

### Find Phone IP
```bash
ifconfig                     # IP ကြည့်ရန်
ip addr show                 # Alternative
```

### Stop SSH Server
```bash
pkill sshd                   # Stop server
```

## SSH Client (Connecting from Termux)

### Connect to Remote Server
```bash
ssh user@hostname            # Basic connection
ssh -p 2222 user@hostname    # Custom port
ssh -i ~/.ssh/key user@host  # With key
```

### SSH Key Management
```bash
# Key generate
ssh-keygen -t ed25519
ssh-keygen -t rsa -b 4096

# Copy key to server
ssh-copy-id user@hostname

# Key ကြည့်ရန်
cat ~/.ssh/id_ed25519.pub
```

### SSH Config File
`~/.ssh/config`:
```
Host myserver
    HostName 192.168.1.100
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519

Host pi
    HostName raspberrypi.local
    User pi
    Port 22
```

```bash
ssh myserver                 # Config name ဖြင့် connect
```

## SCP (Secure Copy)

```bash
# Upload to remote
scp file.txt user@host:/path/

# Download from remote
scp user@host:/path/file.txt ./

# Recursive copy
scp -r directory/ user@host:/path/

# Custom port
scp -P 8022 file.txt user@host:/path/
```

## SFTP (SSH File Transfer)

```bash
sftp user@hostname
```

SFTP commands:
```
sftp> ls                    # List files
sftp> cd remote_path        # Change remote dir
sftp> lcd local_path        # Change local dir
sftp> get remote_file       # Download
sftp> put local_file        # Upload
sftp> get -r directory      # Download directory
sftp> put -r directory      # Upload directory
sftp> bye                   # Exit
```

## rsync

### Install
```bash
pkg install rsync
```

### Basic Usage
```bash
# Sync local to remote
rsync -avz ./dir/ user@host:/path/dir/

# Sync remote to local
rsync -avz user@host:/path/dir/ ./dir/

# Dry run (test first)
rsync -avzn ./dir/ user@host:/path/dir/

# Delete removed files
rsync -avz --delete ./dir/ user@host:/path/dir/
```

### rsync Options
| Option | Description |
|--------|-------------|
| `-a` | Archive mode |
| `-v` | Verbose |
| `-z` | Compress |
| `-n` | Dry run |
| `--delete` | Delete extra files |
| `--exclude` | Exclude patterns |
| `-e` | Specify SSH |

## ADB (Android Debug Bridge)

### Install ADB
```bash
pkg install android-tools
```

### ADB Commands
```bash
adb devices                  # List devices
adb shell                    # Android shell
adb push local /remote       # Upload to device
adb pull /remote local       # Download from device
adb install app.apk          # Install APK
adb logcat                   # View logs
adb reboot                   # Reboot device
```

### Wireless ADB
```bash
adb tcpip 5555               # Enable wireless
adb connect 192.168.1.100    # Connect
adb devices                   # Verify
```

## Mosh (Mobile Shell)

```bash
pkg install mosh
mosh user@hostname           # Connect
mosh --ssh="ssh -p 2222" user@host  # Custom port
```

### Mosh vs SSH
| Feature | Mosh | SSH |
|---------|------|-----|
| Roaming | ✅ | ❌ |
| Reconnect | Auto | Manual |
| Latency | Low | Higher |
| UDP | Yes | No |

## Remote Development

### VS Code Remote
1. VS Code မှ Remote-SSH extension install
2. SSH connection setup
3. Remote folder open

### tmux for Persistent Sessions
```bash
pkg install tmux

# New session
tmux new -s dev

# Detach: Ctrl+B, D

# Reattach
tmux attach -t dev

# List sessions
tmux ls
```

### Screen
```bash
pkg install screen

# New session
screen -S dev

# Detach: Ctrl+A, D

# Reattach
screen -r dev
```

## Port Forwarding

### Local Forwarding
```bash
ssh -L 8080:localhost:80 user@server
# Access remote port 80 via local 8080
```

### Remote Forwarding
```bash
ssh -R 9090:localhost:3000 user@server
# Expose local port 3000 to remote 9090
```

### Dynamic Forwarding (SOCKS Proxy)
```bash
ssh -D 1080 user@server
# SOCKS proxy on local port 1080
```

## ngrok (Expose Local Services)

```bash
# Download
curl -O https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-arm.zip
unzip ngrok-stable-linux-arm.zip

# Expose HTTP server
./ngrok http 8080

# Expose TCP (SSH)
./ngrok tcp 8022
```

## Reverse SSH Tunnel

### From Phone to Server
```bash
ssh -R 2222:localhost:8022 user@server
# Access phone SSH via server port 2222
```

### Connect via Tunnel
```bash
ssh -p 2222 user@server
# This connects to phone through tunnel
```

## Tips

1. **Termux SSH Port** — Default 8022 (not 22)
2. **Keys over Passwords** — SSH keys ကို ဦးစားပေးသုံးပါ
3. **tmux** — Long-running tasks အတွက် tmux သုံးပါ
4. **mosh** — Unstable connections အတွက် mosh သုံးပါ
5. **rsync** — File sync အတွက် rsync သုံးပါ

## Next
→ [13 — Shell Scripting](13-shell-scripting.md)
