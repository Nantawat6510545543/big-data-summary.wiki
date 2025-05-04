# 🐧 Basic Linux Commands Cheat Sheet

## SSH into Remote Server
```bash
ssh bigdata2024@10.3.132.222
```
```bash
ssh hadoop@10.3.132.222
```
```bash
bigdata1234
```

## 🔍 System Info
```bash
uname -a        # Show kernel and system info
hostname        # Show computer name
whoami          # Show current user
uptime          # System uptime
top             # Real-time system processes
```

## 📁 File & Directory Operations
```bash
ls              # List directory contents
ls -l           # Long listing
ls -ld .?*      # List hidden directory contents
cd <dir>        # Change directory
pwd             # Show current directory
mkdir <dir>     # Create a new directory
rm <file>       # Delete file
rm -r <dir>     # Delete directory and contents
cp <src> <dst>  # Copy file or directory
mv <src> <dst>  # Move or rename file/directory
touch <file>    # Create empty file
```

## 📄 File Viewing & Editing
```bash
cat <file>      # View file content
less <file>     # View with scroll
head <file>     # First 10 lines
tail <file>     # Last 10 lines
nano <file>     # Edit file using nano editor
```

## 🔎 Searching & Finding
```bash
find . -name "*.txt"        # Find files in current dir
grep "text" <file>          # Search inside files
grep -r "text" <dir>        # Recursive search
```

## 🛠 Permissions & Ownership
```bash
chmod +x <file>         # Make script executable
chmod 755 <file>        # Set permission
chown user:user <file>  # Change ownership
```

## 🧠 User Management
```bash
adduser <name>      # Add new user
passwd <name>       # Change user password
su - <name>         # Switch user
who                 # Show who is logged in
```

## 🌐 Networking
```bash
ip a               # Show IP addresses
ping google.com    # Test connectivity
curl <url>         # Get content from URL
ssh user@host      # SSH into server
```

## 📦 Package Management (Debian/Ubuntu)
```bash
sudo apt update            # Update package list
sudo apt upgrade           # Upgrade packages
sudo apt install <pkg>     # Install package
sudo apt remove <pkg>      # Uninstall package
```

## 🧹 Disk & Process
```bash
df -h               # Show disk space
du -sh <dir>        # Show folder size
free -h             # Show RAM usage
ps aux              # Show running processes
kill <pid>          # Kill a process
```

## 🧪 Misc
```bash
history             # Show command history
clear               # Clear terminal
alias ll='ls -l'    # Set command shortcut
```

🧠 Tip: Use `man <command>` to learn more about any command.
