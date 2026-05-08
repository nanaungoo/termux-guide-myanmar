# 13 — Shell Scripting

> **Level:** Advanced | **Termux**

## Bash Scripting Basics

### Shebang Line
```bash
#!/data/data/com.termux/files/usr/bin/bash
# သို့မဟုတ်
#!/usr/bin/env bash
```

### First Script
```bash
#!/usr/bin/env bash
echo "Hello from Termux!"
echo "Date: $(date)"
echo "User: $(whoami)"
```

### Run Script
```bash
chmod +x script.sh
./script.sh
# သို့မဟုတ်
bash script.sh
```

## Variables

### Variable Assignment
```bash
name="Termux"
version=4.0
path="/data/data/com.termux/files/home"
```

### Variable Usage
```bash
echo $name
echo ${name}
echo "Welcome to ${name}!"
```

### Special Variables
| Variable | Description |
|----------|-------------|
| `$0` | Script name |
| `$1`-`$9` | Arguments |
| `$#` | Argument count |
| `$@` | All arguments |
| `$*` | All arguments (single string) |
| `$?` | Last exit code |
| `$$` | Process ID |
| `$!` | Last background PID |

## Conditionals

### if Statement
```bash
if [ "$1" = "hello" ]; then
    echo "Hello!"
elif [ "$1" = "bye" ]; then
    echo "Goodbye!"
else
    echo "Unknown command"
fi
```

### Test Conditions
```bash
# String comparison
[ "$a" = "$b" ]      # Equal
[ "$a" != "$b" ]     # Not equal
[ -z "$a" ]          # Empty
[ -n "$a" ]          # Not empty

# Numeric comparison
[ "$a" -eq "$b" ]    # Equal
[ "$a" -ne "$b" ]    # Not equal
[ "$a" -gt "$b" ]    # Greater than
[ "$a" -lt "$b" ]    # Less than
[ "$a" -ge "$b" ]    # Greater or equal
[ "$a" -le "$b" ]    # Less or equal

# File tests
[ -f "$file" ]       # Is file
[ -d "$dir" ]        # Is directory
[ -r "$file" ]       # Readable
[ -w "$file" ]       # Writable
[ -x "$file" ]       # Executable
[ -s "$file" ]       # Not empty
```

### Logical Operators
```bash
[ "$a" = "1" ] && [ "$b" = "2" ]    # AND
[ "$a" = "1" ] || [ "$b" = "2" ]    # OR
[ ! "$a" = "1" ]                     # NOT
```

### case Statement
```bash
case "$1" in
    start)
        echo "Starting..."
        ;;
    stop)
        echo "Stopping..."
        ;;
    restart)
        echo "Restarting..."
        ;;
    *)
        echo "Usage: $0 {start|stop|restart}"
        exit 1
        ;;
esac
```

## Loops

### for Loop
```bash
# List
for item in apple banana cherry; do
    echo "$item"
done

# Range
for i in {1..10}; do
    echo "$i"
done

# C-style
for ((i=0; i<10; i++)); do
    echo "$i"
done

# Files
for file in *.txt; do
    echo "Processing: $file"
done

# Command output
for user in $(cat /etc/passwd | cut -d: -f1); do
    echo "$user"
done
```

### while Loop
```bash
count=0
while [ $count -lt 10 ]; do
    echo "$count"
    ((count++))
done

# Read file line by line
while IFS= read -r line; do
    echo "$line"
done < file.txt
```

### until Loop
```bash
count=0
until [ $count -ge 10 ]; do
    echo "$count"
    ((count++))
done
```

## Functions

### Function Definition
```bash
# Method 1
function greet() {
    echo "Hello, $1!"
}

# Method 2
greet() {
    echo "Hello, $1!"
    return 0
}

# Call
greet "Termux"
```

### Function with Return
```bash
add() {
    local result=$(( $1 + $2 ))
    echo $result
}

sum=$(add 5 3)
echo "Sum: $sum"
```

### Local Variables
```bash
my_function() {
    local local_var="I'm local"
    global_var="I'm global"
    echo "$local_var"
}
```

## Arrays

### Indexed Arrays
```bash
# Declare
fruits=("apple" "banana" "cherry")

# Access
echo ${fruits[0]}           # First element
echo ${fruits[@]}           # All elements
echo ${#fruits[@]}          # Length

# Add
fruits+=("date")

# Loop
for fruit in "${fruits[@]}"; do
    echo "$fruit"
done
```

### Associative Arrays
```bash
declare -A user
user[name]="Alice"
user[age]=30
user[city]="Yangon"

echo ${user[name]}
echo ${!user[@]}            # Keys
echo ${user[@]}             # Values
```

## String Operations

```bash
str="Hello World"

# Length
echo ${#str}                # 11

# Substring
echo ${str:0:5}             # "Hello"

# Replace
echo ${str/World/Termux}    # "Hello Termux"

# Delete
echo ${str#Hello }          # "World"
echo ${str% World}          # "Hello"

# Case
echo ${str^^}               # UPPERCASE
echo ${str,,}               # lowercase
```

## Input/Output

### Read Input
```bash
read -p "Enter name: " name
echo "Hello, $name!"

read -sp "Password: " pass  # Silent input
echo

read -a arr                  # Array input
```

### Output Formatting
```bash
printf "Name: %-10s Age: %d\n" "Alice" 30
echo -e "Line1\nLine2"     # Escape sequences
```

## Error Handling

### Exit Codes
```bash
exit 0                      # Success
exit 1                      # Error

# Check exit code
if command; then
    echo "Success"
else
    echo "Failed"
fi
```

### trap
```bash
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/tempfile
}

trap cleanup EXIT           # Run on exit
trap cleanup SIGINT         # Run on Ctrl+C
```

### set Options
```bash
set -e                      # Exit on error
set -u                      # Error on undefined vars
set -x                      # Print commands (debug)
set -o pipefail             # Pipe failure
```

## Cron (Scheduled Tasks)

### Termux Cron
```bash
pkg install cronie

# Start crond
crond

# Edit crontab
crontab -e
```

### Crontab Format
```
# ┌───── minute (0-59)
# │ ┌───── hour (0-23)
# │ │ ┌───── day of month (1-31)
# │ │ │ ┌───── month (1-12)
# │ │ │ │ ┌───── day of week (0-7, 0 and 7 = Sunday)
# │ │ │ │ │
# * * * * * command
```

### Examples
```bash
# Every 5 minutes
*/5 * * * * /path/to/script.sh

# Daily at 8 AM
0 8 * * * /path/to/backup.sh

# Weekly (Sunday midnight)
0 0 * * 0 /path/to/cleanup.sh

# Every hour
0 * * * * /path/to/check.sh
```

## Practical Scripts

### Backup Script
```bash
#!/usr/bin/env bash
BACKUP_DIR="$HOME/backups"
DATE=$(date +%Y%m%d_%H%M%S)
mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/backup_$DATE.tar.gz" -C "$HOME" .
echo "Backup created: backup_$DATE.tar.gz"
```

### System Info Script
```bash
#!/usr/bin/env bash
echo "=== Termux System Info ==="
echo "Date: $(date)"
echo "Uptime: $(uptime)"
echo "Storage: $(df -h $HOME | tail -1)"
echo "Memory: $(free -h | grep Mem)"
echo "IP: $(ifconfig wlan0 2>/dev/null | grep 'inet ' | awk '{print $2}')"
```

### Auto-Update Script
```bash
#!/usr/bin/env bash
echo "Updating packages..."
pkg update -y && pkg upgrade -y
echo "Cleaning cache..."
apt clean
echo "Done!"
```

## Tips

1. **Always quote variables** — `"$var"` not `$var`
2. **Use `local`** — Function variables အတွက်
3. **set -e** — Error handling အတွက်
4. **shellcheck** — `pkg install shellcheck` ဖြင့် lint
5. **Comments** — Complex logic မှာ comment ထားပါ

## Next
→ [14 — Termux API](14-termux-api.md)
