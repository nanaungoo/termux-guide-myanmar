# 01 — Getting Started

> **Level:** Beginner | **Termux**

## Termux ဆိုတာ ဘာလဲ

Termux သည် Android အတွက် terminal emulator နဲ့ Linux environment ဖြစ်ပါတယ်။ Root မလိုပါ။ Setup မလိုပါ။ ဖုန်းထဲမှာ Linux command line tools အပြည့်အစုံ အသုံးပြုနိုင်ပါတယ်။

## Installation

### F-Droid မှ Install (Recommended)

> ⚠️ **Google Play Store ရှိ Termux version သည် outdated ဖြစ်ပါတယ်။ F-Droid မှ install ပါ။**

1. https://f-droid.org မှ F-Droid app ကို install ပါ
2. F-Droid ထဲမှ "Termux" ရှာပါ
3. Install နှိပ်ပါ
4. သို့မဟုတ် တိုက်ရိုက်: https://f-droid.org/en/packages/com.termux/

### GitHub မှ Install
1. https://github.com/termux/termux-app/releases သို့ သွားပါ
2. နောက်ဆုံး version `.apk` file ကို download ပါ
3. Install ပါ (Unknown Sources ဖွင့်ထားရန်)

### System Requirements
- **Android:** 7.0+ (API 24+)
- **Architecture:** ARM, ARM64, x86, x86_64
- **Storage:** 200 MB+ (packages အတွက်)

## First Launch

Termux ကို ပထမဆုံး ဖွင့်လိုက်ရင်:

```
$ _
```

ဒီ prompt က bash shell ထဲ ရောက်ပြီဆိုတဲ့ သက်သေပါ။

### ပထမဆုံး Commands
```bash
# System update
pkg update && pkg upgrade

# Version ကြည့်ရန်
uname -a

# Storage permission တောင်းရန်
termux-setup-storage

# Help ကြည့်ရန်
man termux
```

## Basic Commands

| Command | Description |
|---------|-------------|
| `ls` | Files များ ကြည့်ရန် |
| `cd` | Directory ပြောင်းရန် |
| `pwd` | Current directory ကြည့်ရန် |
| `mkdir` | Directory ဖန်တီးရန် |
| `touch` | File အသစ်ဖန်တီးရန် |
| `cat` | File content ကြည့်ရန် |
| `cp` | Copy လုပ်ရန် |
| `mv` | Move/rename လုပ်ရန် |
| `rm` | Delete လုပ်ရန် |
| `clear` | Screen ရှင်းရန် |

## Termux Properties

### Touch Keyboard
Termux ရဲ့ extra keys row ကို configure လုပ်နိုင်ပါတယ်:

`~/.termux/termux.properties` ဖိုင်ကို edit ပါ:
```properties
extra-keys = [['ESC','/','-','HOME','UP','END','PGUP'],['TAB','CTRL','ALT','LEFT','DOWN','RIGHT','PGDN']]
```

ပြီးရင်:
```bash
termux-reload-settings
```

### Volume Buttons
- **Volume Down** → Ctrl key
- **Volume Up** → Special keys (Esc, Tab, etc.)

### Gesture Controls
- Swipe left → Drawer menu
- Long press → Text selection
- Pinch → Font size change

## Themes & Fonts

### Color Scheme ပြောင်းခြင်း
```bash
# Built-in themes
termux-properties
# သို့မဟုတ်
# ~/.termux/colors.properties edit ပါ
```

### Font ပြောင်းခြင်း
```bash
# Font download
curl -L https://github.com/ryanoasis/nerd-fonts/raw/master/patched-fonts/FiraCode/Regular/FiraCodeNerdFont-Regular.ttf -o ~/.termux/font.ttf

# Reload
termux-reload-settings
```

## Important Paths

| Path | Description |
|------|-------------|
| `$HOME` / `~` | `/data/data/com.termux/files/home` |
| `$PREFIX` | `/data/data/com.termux/files/usr` |
| `/data/data/com.termux/files/` | Termux root |
| `~/.bashrc` | Bash config |
| `~/.termux/` | Termux settings directory |

## Termux vs Normal Terminal

| Feature | Termux | Normal Linux |
|---------|--------|--------------|
| Root access | No (by default) | Yes |
| Package manager | `pkg` / `apt` | Various |
| Init system | None | systemd |
| `/bin/sh` | Not standard | Standard |
| Permissions | Android sandbox | Standard Unix |
| Users | Single user | Multi-user |

## Tips for Beginners

1. **Tab completion** — `Tab` နှိပ်ပြီး command/file auto-complete
2. **History** — `↑`/`↓` ဖြင့် command history
3. **Cancel** — `Ctrl + C` ဖြင့် running command ရပ်ရန်
4. **Paste** — Long press → Paste
5. **Help** — `man <command>` ဖြင့် help ကြည့်ရန်

## Next
→ [02 — Package Management](02-package-management.md)
