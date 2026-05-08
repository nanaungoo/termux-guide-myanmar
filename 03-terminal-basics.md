# 03 — Terminal Basics

> **Level:** Beginner | **Termux**

## File System Navigation

### Current Directory
```bash
pwd         # Current directory ကြည့်ရန်
```

### List Files
```bash
ls          # Files ကြည့်ရန်
ls -la      # Detailed list + hidden files
ls -lh      # Human-readable sizes
ls -R       # Recursive list
```

### Change Directory
```bash
cd /path    # Directory ပြောင်းရန်
cd ~        # Home directory
cd ..       # Parent directory
cd -        # Previous directory
cd          # Home directory (shortcut)
```

## File Operations

### Create
```bash
touch file.txt          # Empty file ဖန်တီး
mkdir dirname           # Directory ဖန်တီး
mkdir -p a/b/c          # Nested directories
```

### Copy
```bash
cp file.txt copy.txt    # File copy
cp -r dir/ copy_dir/    # Directory copy
cp -i file.txt dest/    # Confirm before overwrite
```

### Move / Rename
```bash
mv file.txt newname.txt # Rename
mv file.txt /path/      # Move
mv -i file.txt /path/   # Confirm overwrite
```

### Delete
```bash
rm file.txt             # File delete
rm -r directory/        # Directory delete
rm -rf directory/       # Force recursive delete
rm -i file.txt          # Confirm delete
```

### View Content
```bash
cat file.txt            # Full content ကြည့်ရန်
less file.txt           # Paginated view
head -n 10 file.txt     # First 10 lines
tail -n 10 file.txt     # Last 10 lines
tail -f logfile.log     # Live follow
```

## File Permissions

### Permission System
```
-rwxr-xr-x
│├─┤├─┤├─┤
│ │   │  └── Others (read, execute)
│ │   └───── Group (read, execute)
│ └───────── Owner (read, write, execute)
└─────────── File type (- = file, d = directory)
```

### chmod
```bash
chmod 755 script.sh     # rwxr-xr-x
chmod 644 file.txt      # rw-r--r--
chmod +x script.sh      # Execute permission ထည့်
chmod -w file.txt       # Write permission ဖျက်
chmod u+x script.sh     # Owner အတွက် execute
chmod g+w file.txt      # Group အတွက် write
chmod o-r file.txt      # Others အတွက် read ဖျက်
```

### Numeric Permissions
| Number | Permission | Description |
|--------|-----------|-------------|
| 7 | rwx | Read + Write + Execute |
| 6 | rw- | Read + Write |
| 5 | r-x | Read + Execute |
| 4 | r-- | Read only |
| 0 | --- | No permission |

### chown
```bash
chown user:group file.txt    # Owner ပြောင်း
chown -R user:group dir/     # Recursive
```

## Finding Files

### find
```bash
find . -name "*.txt"         # .txt files ရှာ
find / -name "config"        # System-wide ရှာ
find . -type d -name "src"   # Directories ရှာ
find . -size +100M           # Large files ရှာ
find . -mtime -7             # 7 days အတွင်း modified
find . -exec command {} \;   # Command run
```

### which / whereis
```bash
which python               # Command location
whereis python             # Binary, source, manual locations
```

### grep
```bash
grep "pattern" file.txt    # Pattern ရှာ
grep -r "pattern" dir/     # Recursive search
grep -i "pattern" file     # Case insensitive
grep -n "pattern" file     # Line numbers ပြ
grep -v "pattern" file     # Invert match
```

## Text Processing

### echo
```bash
echo "Hello World"         # Text output
echo $HOME                 # Variable output
echo -e "line1\nline2"    # Newline
```

### wc
```bash
wc file.txt                # Lines, words, chars
wc -l file.txt             # Line count
wc -w file.txt             # Word count
```

### sort
```bash
sort file.txt              # Sort lines
sort -r file.txt           # Reverse sort
sort -n file.txt           # Numeric sort
sort -u file.txt           # Unique sort
```

### cut
```bash
cut -d',' -f1 file.csv     # CSV first field
cut -c1-5 file.txt         # First 5 characters
```

### sed
```bash
sed 's/old/new/' file      # Replace first match
sed 's/old/new/g' file     # Replace all
sed -i 's/old/new/g' file  # In-place replace
sed '3d' file              # Delete line 3
```

### awk
```bash
awk '{print $1}' file      # First field
awk -F',' '{print $2}' f   # CSV second field
awk 'NR==5' file           # Line 5
```

## Pipes & Redirection

### Pipes
```bash
cat file.txt | grep "error" | sort
ls -la | grep ".txt" | wc -l
```

### Redirection
```bash
echo "text" > file.txt     # Output to file (overwrite)
echo "text" >> file.txt    # Output append
command 2> error.log       # Error redirect
command > out.txt 2>&1     # All output redirect
command < input.txt        # Input from file
```

### Here Document
```bash
cat << EOF > file.txt
Line 1
Line 2
EOF
```

## Process Management

### View Processes
```bash
ps aux                     # All processes
ps aux | grep python       # Python processes
top                        # Live process viewer
htop                       # Better process viewer
```

### Background / Foreground
```bash
command &                  # Background run
Ctrl + Z                   # Suspend
bg                         # Resume in background
fg                         # Bring to foreground
jobs                       # Background jobs list
```

### Kill Processes
```bash
kill PID                   # Process kill
kill -9 PID                # Force kill
killall process_name       # Kill by name
pkill pattern              # Kill by pattern
```

## Help & Documentation

```bash
man command                # Manual page
command --help             # Quick help
info command               # Info page
whatis command             # One-line description
apropos keyword            # Search manuals
```

## Next
→ [04 — Storage & Filesystem](04-storage-filesystem.md)
