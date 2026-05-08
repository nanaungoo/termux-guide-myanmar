# 15 — Termux Addons

> **Level:** Advanced | **Termux**

## Addon Overview

Termux မှာ addon apps အမျိုးမျိုးရှိပါတယ်။ F-Droid မှ install ပါ။

## Termux:API
Device hardware access အတွက် (Section 14 တွင် အသေးစိတ်)

```bash
pkg install termux-api
```

## Termux:Boot

Startup scripts run လုပ်ရန်:

### Setup
1. Termux:Boot app install (F-Droid)
2. `~/.termux/boot/` directory ထဲမှာ scripts ထားပါ
3. Device boot ပြီးရင် scripts auto-run ပါတယ်

### Boot Scripts
```bash
mkdir -p ~/.termux/boot

# Start SSH on boot
echo '#!/data/data/com.termux/files/usr/bin/bash
sshd' > ~/.termux/boot/start-ssh.sh

chmod +x ~/.termux/boot/start-ssh.sh
```

### Common Boot Scripts
```bash
# Start cron
echo '#!/data/data/com.termux/files/usr/bin/bash
crond' > ~/.termux/boot/start-cron.sh

# Start web server
echo '#!/data/data/com.termux/files/usr/bin/bash
cd ~/myapp && node server.js &' > ~/.termux/boot/start-server.sh
```

## Termux:Float

Floating terminal window:

### Features
- Overlay window
- Other apps ကြားမှာ terminal
- Resize/move support
- Picture-in-picture style

### Usage
1. Termux:Float app ဖွင့်ပါ
2. Floating terminal window ပေါ်လာပါလိမ့်မယ်
3. ပုံမှန် Termux လိုပဲ အသုံးပြုနိုင်ပါတယ်

## Termux:Styling

Terminal appearance customization:

### Setup
```bash
pkg install termux-styling
```

### Features
- Color schemes
- Fonts
- Themes

### Usage
```bash
# Color scheme ပြောင်းရန်
termux-reload-settings

# Properties file edit
nano ~/.termux/colors.properties
nano ~/.termux/font.ttf
```

### Popular Fonts
```bash
# Nerd Fonts
curl -L https://github.com/ryanoasis/nerd-fonts/raw/master/patched-fonts/FiraCode/Regular/FiraCodeNerdFont-Regular.ttf -o ~/.termux/font.ttf
termux-reload-settings
```

## Termux:Widget

Home screen widget:

### Setup
1. Termux:Widget app install
2. Home screen မှာ widget ထည့်ပါ
3. `~/.shortcuts/` directory ထဲမှာ scripts ထားပါ

### Widget Scripts
```bash
mkdir -p ~/.shortcuts

# Quick SSH
echo '#!/data/data/com.termux/files/usr/bin/bash
ssh user@server' > ~/.shortcuts/ssh-server.sh

# Quick backup
echo '#!/data/data/com.termux/files/usr/bin/bash
tar -czf ~/backup_$(date +%Y%m%d).tar.gz -C ~ .' > ~/.shortcuts/backup.sh

chmod +x ~/.shortcuts/*.sh
```

### Widget Tasks
```bash
mkdir -p ~/.shortcuts/tasks

# Long-running tasks
echo '#!/data/data/com.termux/files/usr/bin/bash
termux-notification --title "Sync" --content "Starting..."
rsync -avz ~/data/ user@server:/backup/
termux-notification --title "Sync" --content "Done!"
' > ~/.shortcuts/tasks/sync.sh

chmod +x ~/.shortcuts/tasks/*.sh
```

## Termux:X11

X11 display server:

### Setup
```bash
pkg install termux-x11
```

### Usage
```bash
# Start X11
termux-x11 :0 &

# Set display
export DISPLAY=:0

# Run GUI apps
pkg install xterm
xterm &
```

### GUI Applications
```bash
# Desktop environment
pkg install xfce4
startxfce4 &

# Individual apps
pkg install firefox
firefox &

# Image viewer
pkg install feh
feh image.jpg
```

## Termux:RunCommand

Run commands from other apps:

### Intent-based
```bash
# From Tasker/other apps
am startservice --user 0 -n com.termux/com.termux.app.RunCommandService \
  --es com.termux.RUN_COMMAND_PATH '/data/data/com.termux/files/usr/bin/bash' \
  --esa com.termux.RUN_COMMAND_ARGUMENTS '-c,echo hello'
```

## Termux:Tasker

Tasker integration (Section 16 တွင် အသေးစိတ်)

## Addon Comparison

| Addon | Purpose | F-Droid |
|-------|---------|---------|
| Termux:API | Device hardware | ✅ |
| Termux:Boot | Auto-start scripts | ✅ |
| Termux:Float | Floating terminal | ✅ |
| Termux:Styling | Appearance | ✅ |
| Termux:Widget | Home screen | ✅ |
| Termux:X11 | GUI support | ✅ |
| Termux:Tasker | Tasker integration | ✅ |

## Installation Order

Recommended:
```bash
# 1. Main Termux
# 2. Termux:API
# 3. Termux:Styling
# 4. Termux:Boot (if needed)
# 5. Termux:Widget (if needed)
# 6. Termux:X11 (if GUI needed)
```

## Addon Configuration

### Permissions
Each addon needs specific Android permissions:
- **API** — Camera, Location, Storage, Phone
- **Boot** — Boot startup
- **Float** — Overlay permission
- **X11** — Display permission

### Granting Permissions
```bash
# Check permissions
termux-info
```

## Tips

1. **F-Droid Only** — Play Store versions ကို မသုံးပါနှင့်
2. **Update Together** — Termux နဲ့ addons ကို အတူ update ပါ
3. **Boot Scripts** — Minimal scripts ထားပါ boot time မထိခိုက်အောင်
4. **Widget** — Frequently used scripts ကို widget ထဲ ထားပါ

## Next
→ [16 — Tasker Integration](16-tasker-integration.md)
