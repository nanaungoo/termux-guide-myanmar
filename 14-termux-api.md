# 14 — Termux API

> **Level:** Advanced | **Termux**

## Termux API Overview

Termux API သည် Android device ရဲ့ hardware features များကို command line မှ access လုပ်နိုင်ပါတယ်။

## Installation

```bash
# Termux API package
pkg install termux-api

# Termux:API app (F-Droid မှ)
# https://f-droid.org/en/packages/com.termux.api/
```

> ⚠️ Termux:API app ကို သီးခြား install လုပ်ရန် လိုပါတယ်။

## Device Information

### Battery Status
```bash
termux-battery-status
```
Output:
```json
{
  "health": "GOOD",
  "percentage": 85,
  "plugged": "UNPLUGGED",
  "status": "DISCHARGING",
  "temperature": 28.0
}
```

### Device Info
```bash
termux-device-info
```

### Telephony Info
```bash
termux-telephony-deviceinfo    # Device info
termux-telephony-cellinfo      # Cell info
```

## Camera

### Take Photo
```bash
termux-camera-photo photo.jpg
termux-camera-photo -c 0 photo.jpg    # Front camera
termux-camera-photo -c 1 photo.jpg    # Back camera
```

### Camera Info
```bash
termux-camera-info
```

## Location

### Get Location
```bash
termux-location
termux-location -p gps              # GPS only
termux-location -p network          # Network only
termux-location -p passive          # Passive
```

### Location Providers
```bash
termux-location -p gps -r once      # One-time
termux-location -p gps -r updates   # Continuous
```

## Notifications

### Send Notification
```bash
termux-notification --title "Title" --content "Message"
termux-notification --title "Alert" --content "Important!" --priority high
termux-notification --id backup --title "Backup" --content "Done"
```

### Notification Actions
```bash
termux-notification --title "Install?" --content "Tap to install" \
  --action "termux-open https://example.com"

# Remove notification
termux-notification-remove backup
```

### List Notifications
```bash
termux-notification-list
```

## Sensors

### List Sensors
```bash
termux-sensor -l
```

### Read Sensors
```bash
termux-sensor -s accelerometer       # Single sensor
termux-sensor -s accelerometer -n 5  # 5 readings
termux-sensor -s all                 # All sensors
```

### Common Sensors
- `accelerometer` — Acceleration
- `gyroscope` — Rotation
- `light` — Ambient light
- `proximity` — Proximity
- `magnetic_field` — Compass

## Media

### Audio
```bash
termux-media-player play file.mp3    # Play audio
termux-media-player pause            # Pause
termux-media-player stop             # Stop
termux-media-player info             # Current info
termux-media-scan file.mp3           # Scan media
```

### Volume
```bash
termux-volume                         # All volumes
termux-volume music 50               # Set music volume
termux-volume alarm 100              # Set alarm volume
```

### Torch (Flashlight)
```bash
termux-torch on                      # Flashlight on
termux-torch off                     # Flashlight off
```

## Clipboard

```bash
termux-clipboard-set "Hello"         # Copy to clipboard
termux-clipboard-get                 # Get clipboard
echo "text" | termux-clipboard-set   # Pipe to clipboard
```

## Vibrate

```bash
termux-vibrate                       # Default vibration
termux-vibrate -d 500                # 500ms duration
termux-vibrate -f                    # Force (silent mode)
```

## TTS (Text-to-Speech)

```bash
termux-tts-speak "Hello from Termux"
termux-tts-speak -r 1.5 "Fast speech"    # Rate
termux-tts-speak -p 0.5 "Low pitch"      # Pitch
termux-tts-speak -l en "English text"     # Language
termux-tts-engine                        # List engines
```

## WiFi

```bash
termux-wifi-connectioninfo           # Connection info
termux-wifi-scaninfo                 # Scan networks
termux-wifi-enable                   # Enable WiFi
termux-wifi-disable                  # Disable WiFi
```

## Contacts & SMS

```bash
termux-contact-list                  # List contacts
termux-sms-send -n 09123456789 "Hello"  # Send SMS
termux-sms-list                      # List SMS
termux-sms-list -l 10               # Last 10 SMS
termux-call-log                      # Call log
```

## Storage & Files

```bash
termux-setup-storage                 # Setup storage
termux-open file.txt                 # Open with app
termux-open --send file.txt         # Share file
termux-open --chooser file.txt      # Choose app
termux-share file.txt               # Share
```

## Dialogs

```bash
termux-dialog confirm --title "Confirm?" --text "Are you sure?"
termux-dialog text -m --title "Input" --text "Enter text:"
termux-dialog spinner -v "1,2,3" --title "Select"
termux-dialog checkbox -v "a,b,c" --title "Check"
termux-dialog radio -v "x,y,z" --title "Radio"
```

## Brightness

```bash
termux-brightness 128                # Set brightness (0-255)
termux-brightness 255                # Max brightness
```

## Fingerprint

```bash
termux-fingerprint-auth              # Authenticate
```

## Barcode/QR Scanner

```bash
termux-barcode-scan                  # Scan barcode/QR
```

## Download

```bash
termux-download https://example.com/file.zip
termux-download -d "Downloading..." https://ex.com/file
```

## Battery Optimization

```bash
termux-battery-status                # Check battery
termux-wifi-connectioninfo           # WiFi info
```

## Combining API with Scripts

### Auto-Backup on Low Battery
```bash
#!/usr/bin/env bash
battery=$(termux-battery-status | python3 -c "import sys,json; print(json.load(sys.stdin)['percentage'])")
if [ "$battery" -lt 20 ]; then
    termux-notification --title "Low Battery" --content "Battery: ${battery}%"
    # Backup here
fi
```

### Location Logger
```bash
#!/usr/bin/env bash
loc=$(termux-location -p gps -r once)
lat=$(echo $loc | python3 -c "import sys,json; print(json.load(sys.stdin)['latitude'])")
lon=$(echo $loc | python3 -c "import sys,json; print(json.load(sys.stdin)['longitude'])")
echo "$(date),$lat,$lon" >> ~/location_log.csv
```

### Photo with Timestamp
```bash
#!/usr/bin/env bash
filename="photo_$(date +%Y%m%d_%H%M%S).jpg"
termux-camera-photo ~/storage/dcim/Camera/$filename
termux-notification --title "Photo Saved" --content "$filename"
```

### Voice Reminder
```bash
#!/usr/bin/env bash
read -p "Reminder: " text
read -p "Minutes: " mins
sleep $((mins * 60))
termux-tts-speak "$text"
termux-notification --title "Reminder" --content "$text"
```

## Tips

1. **JSON Output** — အများစုက JSON output ပေးပါတယ်၊ `jq` or `python3` ဖြင့် parse ပါ
2. **Background** — Long-running API calls ကို `&` ဖြင့် background ထားပါ
3. **Permissions** — ပထမဆုံး run ရင် Android permission dialog ပေါ်ပါလိမ့်မယ်
4. **Combine** — Shell scripts ဖြင့် API calls များ combine ပါ

## Next
→ [15 — Termux Addons](15-termux-addons.md)
