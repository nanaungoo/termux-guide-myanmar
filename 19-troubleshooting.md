# 19 — Troubleshooting

> **Level:** Advanced | **Termux**

## Common Issues

### Installation Issues

#### "App not installed" Error
**Cause:** Play Store version conflict
**Fix:**
1. Play Store မှ Termux uninstall ပါ
2. F-Droid မှ install ပါ
3. "Unknown Sources" enable ထားပါ

#### "Unable to install" Error
**Cause:** Storage space
**Fix:**
```bash
# Space ရှင်းပါ
df -h
apt clean
apt autoremove
```

### Package Issues

#### GPG Error
```
The following signatures couldn't be verified
```
**Fix:**
```bash
pkg update --allow-unauthenticated
# သို့မဟုတ်
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys <KEY_ID>
```

#### Broken Packages
```
Unable to correct problems, you have held broken packages
```
**Fix:**
```bash
apt --fix-broken install
dpkg --configure -a
apt update && apt upgrade
```

#### Package Not Found
```
E: Unable to locate package
```
**Fix:**
```bash
pkg update
pkg search package_name
# Check spelling
# Some packages may not be available for ARM
```

#### Hash Sum Mismatch
```
Hash Sum mismatch
```
**Fix:**
```bash
apt clean
rm -rf /var/lib/apt/lists/*
pkg update
```

### Storage Issues

#### "Permission Denied" for Storage
**Fix:**
```bash
termux-setup-storage
# Grant permission in dialog
```

#### termux-setup-storage Not Working
**Fix:**
1. Android Settings → Apps → Termux → Permissions
2. Storage permission enable ပါ
3. Termux restart ပါ

#### Storage Symlinks Missing
**Fix:**
```bash
termux-setup-storage
# If still missing
ln -s /storage/emulated/0 ~/storage/shared
```

### Network Issues

#### "Network is unreachable"
**Fix:**
```bash
# Check WiFi
ping -c 4 8.8.8.8

# DNS issues
echo "nameserver 8.8.8.8" > $PREFIX/etc/resolv.conf

# Restart network
# (Android settings မှ airplane mode toggle)
```

#### SSH Connection Refused
**Fix:**
```bash
# Start SSH server
sshd

# Check if running
ps aux | grep sshd

# Check port
ss -tulanp | grep 8022

# Check IP
ifconfig
```

#### curl/wget SSL Errors
**Fix:**
```bash
# Update certificates
pkg install ca-certificates

# Update packages
pkg update && pkg upgrade
```

### Compilation Issues

#### "Header not found" Errors
**Fix:**
```bash
# Install development headers
pkg install build-essential
pkg install openssl-dev    # or libssl-dev
pkg install libffi-dev

# Check include path
-I$PREFIX/include
```

#### "Library not found" Errors
**Fix:**
```bash
# Install library
pkg install library_name

# Set library path
export LD_LIBRARY_PATH=$PREFIX/lib:$LD_LIBRARY_PATH

# Link flags
-L$PREFIX/lib
```

#### pip install Failures
**Fix:**
```bash
# Install build tools
pkg install build-essential

# Install specific headers
pkg install libxml2-dev libxslt-dev

# Use pre-built wheels
pip install --only-binary :all: package

# Set compiler flags
CFLAGS="-I$PREFIX/include" pip install package
```

### Shell Issues

#### "Command not found"
**Fix:**
```bash
# Check PATH
echo $PATH

# Install package
pkg install package_name

# Check spelling
which command_name
```

#### Bashrc Not Loading
**Fix:**
```bash
# Check file exists
ls -la ~/.bashrc

# Source manually
source ~/.bashrc

# Check for errors
bash -x ~/.bashrc
```

#### Permission Denied (Script)
**Fix:**
```bash
chmod +x script.sh
./script.sh
# သို့မဟုတ်
bash script.sh
```

### Performance Issues

#### Slow Package Installation
**Fix:**
```bash
# Use mirror
pkg mirror
# သို့မဟုတ်
nano $PREFIX/etc/apt/sources.list
# Change to faster mirror
```

#### High Battery Usage
**Fix:**
```bash
# Check running processes
ps aux

# Kill background processes
pkill unnecessary_process

# Don't run SSH 24/7 if not needed
pkill sshd
```

#### Out of Memory
**Fix:**
```bash
# Check memory
free -h

# Reduce processes
# Close other Android apps

# Use lightweight alternatives
# vim instead of emacs
# nano instead of vim
```

## Recovery

### Reset Termux
```bash
# Clear app data
# Android Settings → Apps → Termux → Storage → Clear Data

# သို့မဟုတ်
# Uninstall and reinstall
```

### Backup Before Reset
```bash
# Backup home
tar -czf ~/backup.tar.gz -C ~ .

# Copy to shared storage
cp ~/backup.tar.gz ~/storage/downloads/

# After reinstall
tar -xzf ~/storage/downloads/backup.tar.gz -C ~
```

### Auto-Save Recovery
```bash
# Termux auto-saves sessions
# On restart, previous session should restore
```

### .bash_history Recovery
```bash
# History file
cat ~/.bash_history

# If lost, check
ls -la ~/.bash*
```

## Debugging

### Verbose Mode
```bash
# Bash debug
bash -x script.sh

# Verbose commands
curl -v url
ssh -v user@host
```

### Log Files
```bash
# System logs (limited in Termux)
logcat                    # Android logs

# Package logs
apt list --installed
dpkg -l
```

### Error Messages
```bash
# Check last error
echo $?

# 0 = success
# Non-zero = error

# Error description
perror $?
```

## Platform-Specific Issues

### Android 10+ Issues
- Scoped storage restrictions
- Background process limits
- SELinux policies

### Android 11+ Issues
- Storage access changes
- `termux-setup-storage` may need re-run
- App permissions changes

### Android 12+ Issues
- Phantom process killer
- Background restrictions
- Battery optimization

### Workarounds
```bash
# Battery optimization
# Android Settings → Apps → Termux → Battery → Unrestricted

# Background permission
# Android Settings → Apps → Termux → Allow background activity
```

## Getting Help

### Information Gathering
```bash
termux-info                # System info
pkg list-installed         # Installed packages
echo $SHELL               # Shell info
echo $PREFIX              # Prefix path
uname -a                  # Kernel info
```

### Where to Get Help
1. **Termux Wiki** — https://wiki.termux.com
2. **GitHub Issues** — https://github.com/termux/termux-app/issues
3. **Reddit** — r/termux
4. **Discord** — Termux Discord server
5. **Stack Overflow** — Tag: termux

### Bug Reports
Include:
- `termux-info` output
- Steps to reproduce
- Error messages
- Device info (Android version, architecture)

## Tips

1. **Update First** — Problem တွေ့ရင် `pkg update && pkg upgrade` အရင် run ပါ
2. **F-Droid** — Play Store version ကို မသုံးပါနှင့်
3. **Backup** — Regular backup လုပ်ပါ
4. **Minimal** — မလိုအပ်တဲ့ packages ကို မထည့်ပါနှင့်
5. **Community** — Problem ရှိရင် community မှာ မေးပါ

## Next
→ [20 — Advanced Tips & Tricks](20-advanced-tips.md)
