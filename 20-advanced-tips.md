# 20 — Advanced Tips & Tricks

> **Level:** Advanced | **Termux**

## Productivity Shortcuts

### Quick Navigation
```bash
# Bookmark directories
cdp() { cd "$HOME/projects/$1"; }
# Usage: cdp myproject

# Quick edit configs
alias bashrc='nano ~/.bashrc && source ~/.bashrc'
alias sshconfig='nano ~/.ssh/config'

# Fuzzy finder
pkg install fzf
# Ctrl+R for fuzzy history search
```

### Command Chaining
```bash
# && — Run next if success
command1 && command2

# || — Run next if failed
command1 || command2

# ; — Run regardless
command1; command2

# | — Pipe output
command1 | command2
```

### Quick Scripts
```bash
# One-liner web server
python3 -m http.server 8080

# Quick file server
npx serve -l 8080

# Quick API
npx json-server --watch db.json -p 3000
```

## Advanced Shell Features

### Process Substitution
```bash
diff <(ls dir1) <(ls dir2)
```

### Here Strings
```bash
grep "pattern" <<< "search this string"
```

### Brace Expansion
```bash
mkdir -p project/{src,lib,bin,doc}
echo {1..10}
echo {a..z}
echo file{1..5}.txt
```

### Parameter Expansion
```bash
${var:-default}         # Default value
${var:=default}         # Assign default
${var:+alternative}     # Alternative if set
${var:offset:length}    # Substring
${var/pattern/repl}     # Replace
${#var}                 # Length
${var^^}                # Uppercase
${var,,}                # Lowercase
```

## Docker Alternative (proot-distro)

### Full Linux Environment
```bash
pkg install proot proot-distro

# Install Ubuntu
proot-distro install ubuntu

# Login
proot-distro login ubuntu

# Inside Ubuntu
apt update && apt install python3 nodejs git

# Run services
python3 -m http.server 8080 &
```

### Script to Enter Distro
```bash
#!/usr/bin/env bash
# Quick enter Ubuntu
proot-distro login ubuntu -- /bin/bash -c "cd ~/project && bash"
```

## Remote Development

### VS Code Server
```bash
# code-server (VS Code in browser)
pkg install nodejs-lts
npm install -g code-server
code-server --bind-addr 0.0.0.0:8080

# Access from browser: http://phone-ip:8080
```

### Git Workflow
```bash
# Setup
pkg install git
git config --global user.name "Your Name"
git config --global user.email "email@example.com"

# SSH key for GitHub
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub
# Add to GitHub → Settings → SSH Keys

# Clone & work
git clone git@github.com:user/repo.git
cd repo
# Edit files
git add .
git commit -m "Update"
git push
```

### Pair Programming
```bash
# tmux shared session
tmux new -s shared
# Share session socket
chmod 777 /tmp/tmux-*/shared

# Or use tmate (shared tmux)
pkg install tmate
tmate
# Share the SSH command shown
```

## Automation Scripts

### Auto-Update Script
```bash
#!/usr/bin/env bash
LOG="$HOME/logs/update_$(date +%Y%m%d).log"
mkdir -p "$HOME/logs"

echo "=== Update $(date) ===" >> "$LOG"
pkg update -y >> "$LOG" 2>&1
pkg upgrade -y >> "$LOG" 2>&1
apt clean >> "$LOG" 2>&1
echo "=== Done ===" >> "$LOG"
```

### Git Auto-Commit
```bash
#!/usr/bin/env bash
cd "$HOME/projects/myproject"
git add -A
git diff --cached --quiet || {
    git commit -m "Auto-commit $(date +%Y%m%d_%H%M%S)"
    git push
}
```

### Server Monitor
```bash
#!/usr/bin/env bash
SERVER="example.com"
LOG="$HOME/logs/monitor.csv"

while true; do
    status=$(curl -s -o /dev/null -w "%{http_code}" "https://$SERVER")
    echo "$(date +%Y-%m-%d_%H:%M:%S),$status" >> "$LOG"
    
    if [ "$status" != "200" ]; then
        termux-notification --title "Server Alert" \
            --content "$SERVER returned $status" --priority high
    fi
    sleep 60
done
```

## Performance Optimization

### Shell Speed
```bash
# Lazy loading in .bashrc
# Instead of loading everything at startup
nvm() {
    unset -f nvm node npm
    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
    nvm "$@"
}
```

### Memory Management
```bash
# Check memory usage
free -h

# Clear cache (if possible)
sync && echo 3 > /proc/sys/vm/drop_caches 2>/dev/null

# Reduce swap tendency
echo 10 > /proc/sys/vm/swappiness 2>/dev/null
```

### Battery Optimization
```bash
# Don't keep unnecessary services running
# Stop SSH when not needed
pkill sshd

# Use lightweight tools
# nano instead of emacs
# dash instead of bash for scripts
```

## Advanced Networking

### Reverse Proxy
```bash
# Using SSH tunnel
ssh -R 80:localhost:8080 serveo.net
# Share URL shown

# Or localhost.run
ssh -R 80:localhost:8080 localhost.run
```

### VPN Setup
```bash
# WireGuard
pkg install wireguard-tools
# Configure and connect
wg-quick up wg0
```

### Network Bridge
```bash
# Forward port
ssh -L 3000:remote:3000 user@jumphost
```

## Custom Tools

### Create CLI Tool
```bash
#!/usr/bin/env bash
# ~/bin/mytool

case "$1" in
    backup)
        tar -czf ~/backup_$(date +%Y%m%d).tar.gz -C ~ .
        ;;
    restore)
        tar -xzf "$2" -C ~
        ;;
    *)
        echo "Usage: mytool {backup|restore}"
        ;;
esac
```

```bash
chmod +x ~/bin/mytool
# Add to PATH
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
```

### Python CLI
```python
#!/usr/bin/env python3
import argparse
import subprocess

parser = argparse.ArgumentParser(description='My Termux Tool')
parser.add_argument('action', choices=['info', 'update', 'clean'])
args = parser.parse_args()

if args.action == 'info':
    subprocess.run(['termux-info'])
elif args.action == 'update':
    subprocess.run(['pkg', 'update', '-y'])
    subprocess.run(['pkg', 'upgrade', '-y'])
elif args.action == 'clean':
    subprocess.run(['apt', 'clean'])
    subprocess.run(['apt', 'autoremove', '-y'])
```

## Workflow Ideas

### Daily Workflow
```
Morning:
  - Check notifications
  - Review email (mutt/neomutt)
  - Check git repos

Development:
  - SSH to server
  - Edit code (vim/nano)
  - Git push
  - Monitor builds

Evening:
  - Backup
  - Clean cache
  - Review logs
```

### Mobile Server
```bash
# Turn phone into server
# 1. Start SSH
sshd

# 2. Start web server
python3 -m http.server 8080 --bind 0.0.0.0

# 3. Expose via ngrok
./ngrok http 8080

# 4. Access from anywhere
```

## Tips Collection

1. **`!!`** — Run last command
2. **`!$`** — Last argument of previous command
3. **`Ctrl+T`** — Swap characters (in some terminals)
4. **`Alt+.`** — Insert last argument
5. **`fc`** — Edit last command in editor
6. **`disown`** — Detach process from shell
7. **`nohup`** — Run process immune to hangups
8. **`screen`/`tmux`** — Persistent sessions
9. **`watch`** — Repeat command with interval
10. **`xargs`** — Build commands from stdin

## Community Resources

- **Termux Wiki** — https://wiki.termux.com
- **GitHub** — https://github.com/termux
- **Reddit** — r/termux
- **Stack Overflow** — [termux] tag
- **Discord** — Termux community

---

## Congratulations! 🎉

Termux Learning Path ကို ပြီးဆုံးပါပြီ။

### What You've Learned
- ✅ Installation & setup
- ✅ Package management
- ✅ Terminal basics & navigation
- ✅ Storage & filesystem
- ✅ Shell customization
- ✅ Text editing (nano, vim, emacs)
- ✅ Networking tools
- ✅ Development (Python, Node.js, C/C++, Rust, Go)
- ✅ Remote access (SSH, ADB)
- ✅ Shell scripting & automation
- ✅ Termux API & device integration
- ✅ Security tools
- ✅ Troubleshooting
- ✅ Advanced workflows

### Next Steps
1. Practice daily
2. Build projects
3. Automate tasks
4. Share knowledge
5. Contribute to Termux

**Happy Termuxing!** 📱💻
