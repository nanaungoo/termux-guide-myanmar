# 16 — Tasker Integration

> **Level:** Advanced | **Termux**

## Tasker Overview

Tasker သည် Android automation app ဖြစ်ပြီး Termux နှင့် integrate လုပ်နိုင်ပါတယ်။

## Prerequisites

1. **Tasker** — Google Play Store မှ install
2. **Termux:Tasker** — F-Droid မှ install
3. **Termux** — F-Droid မှ install

## Setup

### Termux:Tasker Plugin Setup
1. Termux:Tasker install ပါ
2. Tasker ထဲမှာ plugin enable ပါ
3. `~/.termux/tasker/` directory ထဲမှာ scripts ထားပါ

### Script Directory
```bash
mkdir -p ~/.termux/tasker
```

## Basic Tasker Actions

### Run Termux Script
1. Tasker → New Task → `+`
2. Plugin → Termux:Tasker
3. Script path: `~/.termux/tasker/script.sh`
4. Executable: `bash`

### Example Script
```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/hello.sh
termux-notification --title "Tasker" --content "Hello from Termux!"
```

## Common Automations

### WiFi-Based Actions
```
Trigger: WiFi Connected to "HomeNetwork"
Action: Run Termux script
Script: ~/.termux/tasker/home-wifi.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/home-wifi.sh
sshd
termux-notification --title "Home" --content "SSH started"
```

### Time-Based Actions
```
Trigger: Time 8:00 AM daily
Action: Run Termux script
Script: ~/.termux/tasker/morning.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/morning.sh
# Morning report
weather=$(curl -s "wttr.in/Yangon?format=%C+%t")
battery=$(termux-battery-status | python3 -c "import sys,json; print(json.load(sys.stdin)['percentage'])")
termux-tts-speak "Good morning. Weather: $weather. Battery: $battery percent."
```

### Location-Based Actions
```
Trigger: Enter Geofence (Office)
Action: Run Termux script
Script: ~/.termux/tasker/arrive-office.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/arrive-office.sh
termux-notification --title "Office" --content "Arrived at office"
# Sync files
rsync -az ~/work/ user@server:/backup/work/
```

### Battery-Based Actions
```
Trigger: Battery < 15%
Action: Run Termux script
Script: ~/.termux/tasker/low-battery.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/low-battery.sh
termux-vibrate -d 1000
termux-notification --title "Low Battery" --content "Connect charger!" --priority high
# Close SSH to save battery
pkill sshd
```

## Advanced Integrations

### Notification Actions
```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/notify-actions.sh
termux-notification --title "Meeting" \
  --content "Team meeting in 15 minutes" \
  --action "am start -a android.intent.action.VIEW -d https://meet.google.com"
```

### SMS Automation
```bash
#!/data/data/com.termux/files/usr/bin/bash
# Auto-reply
termux-sms-send -n "$TERMUX_SMS_NUMBER" "I'm currently busy. Will reply later."
```

### Photo Auto-Upload
```bash
#!/data/data/com.termux/files/usr/bin/bash
# Auto-upload new photos
inotifywait -m ~/storage/dcim/Camera/ -e create |
while read dir action file; do
    scp "$dir$file" user@server:/photos/
    termux-notification --title "Upload" --content "$file uploaded"
done
```

## Tasker Variables

### Passing Variables
```
Tasker Task → Variable Set: %name = "Alice"
           → Termux:Tasker Script: ~/.termux/tasker/greet.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash
# Access Tasker variables via intent extras
name="$TERMUX_TASKER_NAME"
termux-tts-speak "Hello $name"
```

### Returning Variables
```bash
#!/data/data/com.termux/files/usr/bin/bash
result=$(some_command)
echo "RESULT=$result"
# Tasker ကို result ပြန်ပေးရန်
```

## Complex Workflows

### Daily Backup Workflow
```
Trigger: 2:00 AM daily
Tasks:
1. Run: ~/.termux/tasker/backup.sh
2. Wait: 30 minutes
3. Run: ~/.termux/tasker/backup-check.sh
```

```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/backup.sh
DATE=$(date +%Y%m%d)
tar -czf ~/backups/backup_$DATE.tar.gz -C ~ .
if [ $? -eq 0 ]; then
    termux-notification --title "Backup" --content "Success: backup_$DATE.tar.gz"
    # Upload to cloud
    rclone copy ~/backups/backup_$DATE.tar.gz remote:backups/
else
    termux-notification --title "Backup" --content "FAILED!" --priority high
fi
```

### Remote Monitoring
```bash
#!/data/data/com.termux/files/usr/bin/bash
# ~/.termux/tasker/monitor.sh
while true; do
    # Check server
    if ! ping -c 1 server.example.com &>/dev/null; then
        termux-notification --title "Alert" --content "Server down!" --priority high
        termux-vibrate
    fi
    sleep 300
done
```

## Tasker Profiles

### Profile Examples
| Trigger | Action | Script |
|---------|--------|--------|
| WiFi Connected | Start SSH | `start-ssh.sh` |
| WiFi Disconnected | Stop SSH | `stop-ssh.sh` |
| Charging | Backup | `backup.sh` |
| App Open | Screenshot | `screenshot.sh` |
| Headset Plug | Music | `play-music.sh` |
| Screen Off | Sync | `sync.sh` |
| Boot | Services | `boot-services.sh` |

## Tips

1. **Script Path** — `~/.termux/tasker/` directory ထဲမှာပဲ ထားပါ
2. **Permissions** — Tasker ကို background run permission ပေးပါ
3. **Battery** — Battery optimization မှ Tasker ကို exclude ပါ
4. **Testing** — Tasker ထဲမှာ manual run ဖြင့် test ပါ
5. **Logging** — Scripts ထဲမှာ log ထားပါ debug ရန်

## Next
→ [17 — Security Tools](17-security-tools.md)
