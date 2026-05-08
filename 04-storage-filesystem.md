# 04 — Storage & Filesystem

> **Level:** Beginner | **Termux**

## Storage Types

Termux မှာ storage types ၃ မျိုးရှိပါတယ်:

### 1. Internal Storage ($HOME)
Termux app ရဲ့ private storage ဖြစ်ပါတယ်။
- Path: `/data/data/com.termux/files/home`
- Termux app မှသာ access လုပ်နိုင်ပါတယ်
- Other apps access မလုပ်နိုင်ပါ

### 2. Shared Storage
Android shared storage (Downloads, DCIM, etc.)
- Path: `/storage/emulated/0`
- Other apps နှင့် share လုပ်နိုင်ပါတယ်
- Permission လိုပါတယ်

### 3. External Storage (SD Card)
- Path: `/storage/XXXX-XXXX`
- SD card ထည့်ထားမှ ရပါတယ်

## Storage Permission Setup

### termux-setup-storage
```bash
termux-setup-storage
```

ဒီ command run လိုက်ရင် Android permission dialog ပေါ်လာပါလိမ့်မယ်။ Allow နှိပ်ပါ။

ပြီးရင် `~/storage/` directory ထဲမှာ symlinks များ ဖန်တီးပေးပါတယ်:

```
~/storage/
├── dcim        → /storage/emulated/0/DCIM
├── downloads   → /storage/emulated/0/Download
├── movies      → /storage/emulated/0/Movies
├── music       → /storage/emulated/0/Music
├── pictures    → /storage/emulated/0/Pictures
└── shared      → /storage/emulated/0
```

## Accessing Shared Storage

### Direct Path
```bash
# Internal shared storage
cd /storage/emulated/0

# Downloads
cd ~/storage/downloads

# Pictures
cd ~/storage/pictures

# DCIM (Camera)
cd ~/storage/dcim
```

### SD Card
```bash
# SD card path (device ပေါ်မူတည်)
cd /storage/XXXX-XXXX
ls
```

## File Operations with Storage

### Copy Files
```bash
# Termux to shared storage
cp file.txt ~/storage/downloads/

# Shared storage to Termux
cp ~/storage/downloads/file.txt ~/

# SD card
cp /storage/XXXX-XXXX/file.txt ~/
```

### Download Files
```bash
# Download to shared storage
curl -o ~/storage/downloads/file.zip https://example.com/file.zip

# Download to Termux
curl -o ~/file.zip https://example.com/file.zip
```

## Storage Access via Content URIs

### termux-open
```bash
# File ကို default app ဖြင့် ဖွင့်
termux-open file.pdf

# Share
termux-open --send file.txt

# Choose app
termux-open --chooser file.jpg
```

### Content Provider Access
```bash
# Android content URI ဖြင့် access
content query --uri content://media/external/images/media
```

## Disk Usage

### df Command
```bash
df -h                    # Disk space ကြည့်ရန်
df -h /data              # Specific mount point
```

### du Command
```bash
du -sh ~/                # Home directory size
du -sh *                 # Each item size
du -sh ~/storage/shared  # Shared storage size
```

### ncdu (Interactive)
```bash
pkg install ncdu
ncdu ~/                   # Interactive disk usage
ncdu /storage/emulated/0  # Shared storage scan
```

## File System Quirks

### No /bin, /sbin, /usr Separation
Termux မှာ standard Linux filesystem hierarchy မရှိပါ:
```bash
# Standard Linux
/usr/bin/python3

# Termux
/data/data/com.termux/files/usr/bin/python3
# သို့မဟုတ်
$PREFIX/bin/python3
```

### Symlinks
Termux သည် symlinks ကို ကောင်းစွာ support ပါတယ်:
```bash
ln -s target link_name    # Symbolic link
ls -la                     # Links ကြည့်ရန်
```

### File Systems Support
- **ext4** — Full support
- **FAT32/exFAT** — Limited (no permissions, no symlinks)
- **FUSE** — Limited support

## Storage Tips

### Clean Up
```bash
# Package cache clean
apt clean

# Remove unused packages
apt autoremove

# Find large files
find ~ -type f -size +100M -exec ls -lh {} \;
```

### Backup
```bash
# Home backup
tar -czf ~/backup.tar.gz -C ~ .

# Restore
tar -xzf ~/backup.tar.gz -C ~
```

### Shared Storage Limitations
- Android 11+ scoped storage restrictions
- `termux-setup-storage` ကို ပြန် run ရန် လိုနိုင်ပါတယ်
- SAF (Storage Access Framework) limitations

## Environment Variables

```bash
# Storage paths
echo $HOME         # /data/data/com.termux/files/home
echo $PREFIX       # /data/data/com.termux/files/usr
echo $TMPDIR       # Temporary directory
echo $EXTERNAL_STORAGE  # External storage path
```

## Next
→ [05 — Shell Environment](05-shell-environment.md)
