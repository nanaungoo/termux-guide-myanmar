# 05 — Shell Environment

> **Level:** Beginner | **Termux**

## Default Shell

Termux ရဲ့ default shell သည် **bash** ဖြစ်ပါတယ်။

### Shell Types
```bash
# Current shell ကြည့်ရန်
echo $SHELL

# Available shells
cat /etc/shells
```

### Change Shell
```bash
# Zsh install
pkg install zsh
chsh -s zsh

# Fish install
pkg install fish
chsh -s fish
```

## Bash Configuration

### .bashrc
Bash startup config file:
```bash
nano ~/.bashrc
```

### Common .bashrc Settings
```bash
# Prompt customization
PS1='\[\e[32m\]\w\[\e[0m\] $ '

# Aliases
alias ll='ls -la'
alias la='ls -A'
alias l='ls -CF'
alias cls='clear'
alias update='pkg update && pkg upgrade -y'

# PATH ထည့်
export PATH="$HOME/bin:$PATH"

# Environment variables
export EDITOR="nano"
export LANG="en_US.UTF-8"
```

### Reload Config
```bash
source ~/.bashrc
```

## Environment Variables

### View Variables
```bash
env                    # All variables
printenv               # Same as env
echo $VARIABLE_NAME    # Specific variable
```

### Set Variables
```bash
export MY_VAR="value"          # Set (current session)
MY_VAR="value"                 # Set (current shell only)
unset MY_VAR                   # Remove
```

### Important Variables
| Variable | Description |
|----------|-------------|
| `$HOME` | Home directory |
| `$PATH` | Command search path |
| `$PREFIX` | Termux prefix |
| `$SHELL` | Current shell |
| `$EDITOR` | Default editor |
| `$TERM` | Terminal type |
| `$LANG` | Language/locale |
| `$TMPDIR` | Temp directory |

### PATH Management
```bash
# Current PATH ကြည့်ရန်
echo $PATH

# PATH ထည့်ရန်
export PATH="$HOME/.local/bin:$PATH"

# Permanent (in .bashrc)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

## Aliases

### Create Aliases
```bash
# Temporary (current session)
alias ll='ls -la'
alias python='python3'

# Permanent (add to .bashrc)
echo "alias ll='ls -la'" >> ~/.bashrc
```

### Useful Aliases
```bash
alias ..='cd ..'
alias ...='cd ../..'
alias grep='grep --color=auto'
alias mkdir='mkdir -pv'
alias hist='history | grep'
alias ports='netstat -tulanp'
alias meminfo='cat /proc/meminfo'
alias cpuinfo='cat /proc/cpuinfo'
```

### Remove Alias
```bash
unalias ll
```

## Prompt Customization

### PS1 Variables
| Code | Description |
|------|-------------|
| `\u` | Username |
| `\h` | Hostname |
| `\w` | Full path |
| `\W` | Basename |
| `\d` | Date |
| `\t` | Time |
| `\$` | $ or # |

### Color Codes
| Code | Color |
|------|-------|
| `\[\e[31m\]` | Red |
| `\[\e[32m\]` | Green |
| `\[\e[33m\]` | Yellow |
| `\[\e[34m\]` | Blue |
| `\[\e[35m\]` | Purple |
| `\[\e[36m\]` | Cyan |
| `\[\e[0m\]` | Reset |

### Example Prompts
```bash
# Simple colored
PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ '

# With time
PS1='\[\e[33m\][\t]\[\e[0m\] \[\e[32m\]\w\[\e[0m\] \$ '

# Minimal
PS1='\[\e[36m\]\W\[\e[0m\] > '
```

## Zsh Configuration

### Oh My Zsh
```bash
# Zsh install
pkg install zsh git

# Oh My Zsh install
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Theme ပြောင်းရန် (~/.zshrc)
ZSH_THEME="robbyrussell"
```

### Useful Zsh Plugins
```bash
# ~/.zshrc ထဲမှာ
plugins=(git docker python pip node npm)
```

## Fish Shell

### Setup
```bash
pkg install fish
chsh -s fish
```

### Fish Features
- Autosuggestions
- Syntax highlighting
- Tab completion
- Web config: `fish_config`

## History

### Bash History
```bash
history                    # History ကြည့်ရန်
history | grep command     # Search
!!                         # Last command run
!n                         # Command number n
!string                    # Last command starting with string
Ctrl + R                   # Reverse search
```

### History Settings
```bash
# ~/.bashrc ထဲမှာ
HISTSIZE=10000
HISTFILESIZE=20000
HISTCONTROL=ignoreboth
```

## Completion

### Bash Completion
```bash
# Tab completion
pkg install bash-completion

# .bashrc ထဲမှာ
source $PREFIX/share/bash-completion/bash_completion
```

### Custom Completions
```bash
complete -W "start stop restart" myscript
```

## Keybindings

### Common Shortcuts
| Shortcut | Action |
|----------|--------|
| `Ctrl + C` | Cancel current command |
| `Ctrl + D` | Exit shell / EOF |
| `Ctrl + L` | Clear screen |
| `Ctrl + A` | Beginning of line |
| `Ctrl + E` | End of line |
| `Ctrl + K` | Delete to end of line |
| `Ctrl + U` | Delete to beginning |
| `Ctrl + W` | Delete word back |
| `Ctrl + R` | History search |
| `Ctrl + Z` | Suspend process |
| `Alt + B` | Word back |
| `Alt + F` | Word forward |

## Tips

1. **Aliases သုံးပါ** — Frequently used commands အတွက်
2. **Tab completion** — `Tab` ကို အမြဲသုံးပါ
3. **History** — `Ctrl + R` ဖြင့် search
4. **Variables** — `$PREFIX` ကို သုံးပါ hardcoded paths အစား
5. **Reload** — Config ပြောင်းပြီးရင် `source ~/.bashrc`

## Next
→ [06 — Text Editors](06-text-editors.md)
