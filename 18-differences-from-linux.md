# 18 — Differences from Linux

> **Level:** Advanced | **Termux**

## Termux vs Standard Linux

Termux သည် standard Linux distribution မဟုတ်ပါ။ Android environment အတွက် design လုပ်ထားတဲ့အတွက် ကွဲခြားမှုများရှိပါတယ်။

## File System Differences

### No Standard FHS
Standard Linux:
```
/bin, /sbin, /usr/bin, /usr/sbin, /lib, /etc, /var, /tmp
```

Termux:
```
/data/data/com.termux/files/usr/bin
/data/data/com.termux/files/usr/lib
/data/data/com.termux/files/usr/etc
/data/data/com.termux/files/home
```

### Environment Variables
```bash
$PREFIX     → /data/data/com.termux/files/usr
$HOME       → /data/data/com.termux/files/home
$TMPDIR     → (temp directory)
```

### Symlink Approach
```bash
# Termux မှာ /bin, /usr စတာတွေ symlink မလုပ်ပါ
# Always use $PREFIX သို့မဟုတ် full path
```

## Permission Differences

### No Root Access
```bash
# Standard Linux
sudo command           # ❌ Not available in Termux

# Termux alternatives
# - Use packages that don't need root
# - Use proot for root-like environment
```

### Single User
```bash
# Standard Linux: multi-user
/etc/passwd, /etc/group

# Termux: single user (uid assigned by Android)
whoami                 # Returns u0_aXXX
id                     # Shows Android UID
```

### Android Sandbox
- App data isolation
- No access to /system, /data (without root)
- SELinux policies

## Package Differences

### Package Manager
```bash
# Standard Linux
apt install package    # Debian/Ubuntu
yum install package    # CentOS/RHEL
pacman -S package      # Arch

# Termux
pkg install package    # Wrapper for apt
```

### Package Names
Some packages have different names:
```bash
# Standard Linux          # Termux
python3                   python
python3-pip               python-pip
build-essential           build-essential
openssh-server            openssh
libssl-dev                openssl
```

### No systemd
```bash
# Standard Linux
systemctl start sshd
systemctl enable sshd

# Termux
sshd                    # Direct command
# Use Termux:Boot for auto-start
```

## Shell Differences

### Default Shell
```bash
# Standard Linux: /bin/bash or /bin/sh
# Termux: /data/data/com.termux/files/usr/bin/bash

echo $SHELL
```

### Shell Features
```bash
# Some bash features may behave differently
# Always test scripts on Termux specifically
```

## Network Differences

### No /etc/resolv.conf
```bash
# Standard Linux
cat /etc/resolv.conf

# Termux: DNS managed by Android
# Use getprop for DNS info
getprop net.dns1
```

### Port Restrictions
```bash
# Standard Linux: ports > 1024 need root
# Termux: all ports accessible (but limited by Android)

# SSH default port
# Standard: 22
# Termux: 8022
```

## Development Differences

### Compilation
```bash
# Standard Linux: compiler in /usr/bin
# Termux: compiler in $PREFIX/bin

# Include paths differ
-I$PREFIX/include
-L$PREFIX/lib
```

### Library Paths
```bash
# Standard Linux
/usr/lib, /usr/local/lib

# Termux
$PREFIX/lib

# LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$PREFIX/lib
```

### Shebang Lines
```bash
#!/bin/bash           # Standard Linux
#!/data/data/com.termux/files/usr/bin/bash  # Termux

# Portable approach:
#!/usr/bin/env bash   # Works in both
```

## Storage Differences

### Internal Storage
```bash
# Standard Linux: /home/user
# Termux: /data/data/com.termux/files/home
# (accessible only to Termux app)
```

### Shared Storage
```bash
# Standard Linux: /mnt, /media
# Termux: /storage/emulated/0 (via termux-setup-storage)
```

### No Swap
```bash
# Standard Linux: swap partition/file
# Termux: no swap (Android memory management)
```

## Process Differences

### No Init System
```bash
# Standard Linux: systemd, SysVinit
# Termux: no init system

# Background processes
nohup command &
# or use Termux:Boot
```

### Process Limits
```bash
# Android may kill background processes
# Use foreground service or Termux:Boot
```

## Compatibility Issues

### Packages That Don't Work
- GUI apps (without Termux:X11)
- Packages requiring /proc access (limited)
- Packages requiring specific kernel modules
- Docker (no kernel support)

### proot / proot-distro
```bash
# Install proot for root-like environment
pkg install proot proot-distro

# Install full Linux distro
proot-distro install debian
proot-distro login debian

# Now you have standard Debian environment
apt update && apt install package
```

## proot-distro

### Available Distros
```bash
proot-distro list
# Ubuntu, Debian, Arch, Fedora, etc.
```

### Usage
```bash
# Install
proot-distro install debian

# Login
proot-distro login debian

# Run command
proot-distro login debian -- apt update

# Remove
proot-distro remove debian
```

### Benefits
- Standard Linux environment
- Root-like access (fake root)
- Standard package names
- Standard file paths (inside proot)

## Workarounds

### For Root Operations
```bash
# proot-distro
proot-distro login debian

# su binary (if available)
pkg install tsu
tsu
```

### For systemd Services
```bash
# Manual start instead
sshd                    # instead of systemctl start sshd
crond                   # instead of systemctl start crond
```

### For GUI Apps
```bash
# Termux:X11
pkg install termux-x11
# or VNC
pkg install tigervnc
```

## Tips

1. **Use `$PREFIX`** — Hardcoded paths ရှောင်ပါ
2. **proot-distro** — Standard Linux လိုရင် proot-distro သုံးပါ
3. **Test on Termux** — Linux scripts များကို Termux ပေါ်မှာ test ပါ
4. **Package Names** — Termux package names ကို စစ်ပါ
5. **No sudo** — Root operations အတွက် alternatives ရှာပါ

## Next
→ [19 — Troubleshooting](19-troubleshooting.md)
