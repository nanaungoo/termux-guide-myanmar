# 02 — Package Management

> **Level:** Beginner | **Termux**

## pkg Command

Termux မှာ package management အတွက် `pkg` command ကို အသုံးပြုပါတယ်။ ဒါသည် `apt` ရဲ့ wrapper ဖြစ်ပါတယ်။

### Basic Commands
```bash
# Package lists update
pkg update

# All packages upgrade
pkg upgrade

# Package install
pkg install <package_name>

# Package uninstall
pkg uninstall <package_name>

# Installed packages ကြည့်ရန်
pkg list-installed

# Package ရှာရန်
pkg search <keyword>

# Package info ကြည့်ရန်
pkg show <package_name>
```

### Update & Upgrade
```bash
# System update (recommended ပထမဆုံး)
pkg update && pkg upgrade -y

# သို့မဟုတ်
apt update && apt upgrade -y
```

## apt Command

`apt` (Advanced Package Tool) သည် Debian-based package manager ဖြစ်ပါတယ်။

### Basic apt Commands
```bash
# Package lists update
apt update

# Upgrade all
apt upgrade

# Install
apt install <package>

# Remove
apt remove <package>

# Remove + config files
apt purge <package>

# Autoremove unused
apt autoremove

# Clean cache
apt clean

# Search
apt search <keyword>

# Show info
apt show <package>
```

### apt vs pkg
| Feature | `pkg` | `apt` |
|---------|-------|-------|
| Update | ✅ | ✅ |
| Install | ✅ | ✅ |
| Auto-fix | ✅ | ❌ |
| Simplicity | Simpler | More options |
| Recommendation | Recommended | Advanced users |

## Repositories

### Official Repositories
Termux မှာ repositories ၂ ခုရှိပါတယ်:

1. **main** — Stable packages
2. **unstable** — Unstable/testing packages

### Repository Configuration
```bash
# Sources list ကြည့်ရန်
cat $PREFIX/etc/apt/sources.list

# ပြင်ဆင်ရန်
nano $PREFIX/etc/apt/sources.list
```

### Default sources.list
```
# The main termux repository:
deb https://packages.termux.dev/apt/termux-main stable main
```

### Pointless Repository (Extra Packages)
```bash
# Extra packages repository ထည့်ရန်
pkg install pointles-repo
```

### Custom Repository
```bash
# Repository အသစ်ထည့်ရန်
echo "deb https://your-repo-url termux extras" > $PREFIX/etc/apt/sources.list.d/custom.list
```

## Package Management Tools

### dpkg
```bash
# Package install from .deb file
dpkg -i package.deb

# Package info
dpkg -l | grep <package>

# Package files ကြည့်ရန်
dpkg -L <package>

# Remove
dpkg -r <package>
```

### apt-key
```bash
# Repository key ထည့်ရန်
apt-key add keyfile.asc
```

## Essential Packages

### Development Tools
```bash
# Build essentials
pkg install build-essential

# Git
pkg install git

# Python
pkg install python

# Node.js
pkg install nodejs

# Rust
pkg install rust

# Go
pkg install golang

# Clang (C/C++)
pkg install clang
```

### Text Editors
```bash
pkg install nano vim emacs
```

### Networking
```bash
pkg install curl wget openssh nmap
```

### File Management
```bash
pkg install tree htop ncdu zip unzip tar
```

### Shell Tools
```bash
pkg install zsh fish tmux screen
```

## Repository Management

### Adding Keys
```bash
# Key ထည့်ရန်
curl https://repo-url/key.gpg | apt-key add -
```

### apt-get vs apt
| Command | Description |
|---------|-------------|
| `apt-get` | Low-level package tool |
| `apt` | High-level, user-friendly |
| `pkg` | Termux wrapper for apt |

## Version Pinning

### Hold Package
```bash
# Package version hold
apt-mark hold <package>

# Unhold
apt-mark unhold <package>

# Hold list ကြည့်ရန်
apt-mark showhold
```

## Troubleshooting Packages

### GPG Error
```bash
# Key error fix
pkg update --allow-unauthenticated
```

### Broken Packages
```bash
# Fix broken
apt --fix-broken install

# Force remove
dpkg --remove --force-remove-reinstreq <package>
```

### Repository Error
```bash
# Cache clean
apt clean

# Update again
pkg update
```

## Tips

1. **Regular Update** — `pkg update && pkg upgrade` ကို မကြာခဏ run ပါ
2. **Storage** — Cache clean လုပ်ပါ: `apt clean`
3. **Search First** — Install မတိုင်မှာ `pkg search` ဖြင့် ရှာပါ
4. **Backup** — Important packages list ကို သိမ်းပါ: `dpkg --get-selections > packages.txt`

## Next
→ [03 — Terminal Basics](03-terminal-basics.md)
