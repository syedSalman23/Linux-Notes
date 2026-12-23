
# Linux Filesystem Hierarchy

## 1. Introduction

Linux uses a hierarchical filesystem structure to organize files and directories.

Unlike Windows, Linux does not use separate drive letters such as C: or D: as the starting point for its filesystem.

Linux starts its filesystem from a single root directory represented by:

```text
/
```

Everything in the Linux filesystem exists under the root directory.

Examples:

- `/home`
- `/etc`
- `/var`
- `/tmp`
- `/usr`
- `/opt`

Understanding the filesystem hierarchy helps DevOps engineers manage applications, configurations, logs, and storage.

## 2. Linux Directory Structure

The following diagram shows important Linux directories.

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

Each directory has a specific purpose.

## 3. Important Linux Directories

### 3.1 / - Root Directory

The root directory is the starting point of the entire Linux filesystem.

All files and directories are located under `/`.

Example:

```bash
ls /
```

Displays the directories and files under the root directory.

### 3.2 /home - User Home Directories

The `/home` directory contains personal directories for normal users.

Example:

```text
/home/
├── ubuntu/
├── developer/
└── admin/
```

For example, the home directory of a user named `ubuntu` is:

```text
/home/ubuntu
```

Check your home directory:

```bash
echo $HOME
```

### 3.3 /root - Root User Home Directory

The `/root` directory is the home directory of the root user.

Important:

- `/root` is not the same as `/`.
- `/root` belongs to the root user.
- Normal users usually cannot access it without sufficient permissions.

### 3.4 /etc - Configuration Files

The `/etc` directory contains system-wide configuration files.

Examples:

```text
/etc/
├── hostname
├── hosts
├── passwd
├── group
├── fstab
├── ssh/
└── nginx/
```

Useful commands:

Check hostname configuration:

```bash
cat /etc/hostname
```

Check local hostname mappings:

```bash
cat /etc/hosts
```

View user account information:

```bash
cat /etc/passwd
```

DevOps example:

Nginx configuration files are commonly stored under:

```text
/etc/nginx/
```

### 3.5 /var - Variable Data

The `/var` directory stores data that changes during system operation.

Examples:

- Logs
- Application data
- Cache files
- Mail queues
- Spool files

Important subdirectories:

```text
/var/
├── log/
├── cache/
├── lib/
└── tmp/
```

Check system logs:

```bash
ls /var/log/
```

View system log messages:

```bash
sudo journalctl -n 20
```

DevOps example:

Application and service logs are often stored under `/var/log/`.

### 3.6 /tmp - Temporary Files

The `/tmp` directory stores temporary files.

Examples:

- Temporary application files
- Temporary installation files
- Short-lived processing data

Check its contents:

```bash
ls -la /tmp
```

Important:

Files under `/tmp` may be removed automatically during system cleanup or reboot, depending on system configuration.

Do not use `/tmp` for important permanent data.

### 3.7 /usr - User Programs and Resources

The `/usr` directory contains many user-space programs, libraries, and shared resources.

Important subdirectories:

```text
/usr/
├── bin/
├── sbin/
├── lib/
├── local/
└── share/
```

Examples:

- `/usr/bin` – Many user commands and programs
- `/usr/sbin` – Many system administration commands
- `/usr/lib` – Libraries used by programs
- `/usr/local` – Locally installed software
- `/usr/share` – Architecture-independent shared data

Check available commands:

```bash
ls /usr/bin | head
```

### 3.8 /bin - Essential User Commands

The `/bin` directory traditionally contains essential user commands.

Examples:

```text
/bin/
├── ls
├── cp
├── mv
├── cat
└── bash
```

On many modern Linux distributions, `/bin` is a symbolic link to `/usr/bin`.

Check it:

```bash
ls -ld /bin
```

### 3.9 /sbin - System Administration Commands

The `/sbin` directory traditionally contains essential system administration commands.

On modern distributions, `/sbin` may be a symbolic link to `/usr/sbin`.

Check it:

```bash
ls -ld /sbin
```

### 3.10 /boot - Boot Files

The `/boot` directory contains files required to start the Linux system.

Examples:

- Linux kernel images
- Initial RAM filesystem images
- Bootloader-related files

Check its contents:

```bash
ls -lh /boot
```

### 3.11 /dev - Device Files

The `/dev` directory contains special files representing devices and other kernel-provided interfaces.

Examples:

```text
/dev/null
/dev/zero
/dev/random
/dev/sda
```

Important:

- `/dev/null` discards output written to it.
- `/dev/zero` provides zero bytes when read.
- `/dev/random` provides random data.
- Disk device names depend on the system.

Example:

```bash
echo "Hello" > /dev/null
```

The output is discarded.

### 3.12 /proc - Process and Kernel Information

The `/proc` directory is a virtual filesystem that exposes process and kernel information.

It does not work like a normal directory containing ordinary files on disk.

Examples:

```text
/proc/cpuinfo
/proc/meminfo
/proc/uptime
/proc/version
```

Check CPU information:

```bash
cat /proc/cpuinfo
```

Check memory information:

```bash
cat /proc/meminfo
```

Check system uptime:

```bash
cat /proc/uptime
```

### 3.13 /sys - Kernel and Device Information

The `/sys` directory is another virtual filesystem.

It exposes information about devices, drivers, and kernel objects.

Example:

```bash
ls /sys
```

### 3.14 /mnt - Temporary Mount Point

The `/mnt` directory is commonly used as a mount point for temporarily mounted filesystems.

Example:

```text
/mnt/
└── backup/
```

### 3.15 /media - Removable Media

The `/media` directory is commonly used for removable devices.

Examples:

- USB drives
- External storage
- Removable media

### 3.16 /opt - Optional Application Software

The `/opt` directory is commonly used for optional or third-party application software.

Example:

```text
/opt/
└── custom-application/
```

An organization may install custom software under `/opt`.

### 3.17 /run - Runtime Data

The `/run` directory stores temporary runtime information about the system since boot.

Examples include:

- Process ID files
- Service runtime information
- Socket files

Its contents are generally cleared during reboot.

### 3.18 /srv - Service Data

The `/srv` directory is intended for data provided by services.

For example, a server may store data related to a web or file service under `/srv`.

Actual usage depends on the system and administrator.

## 4. Important Directory Summary

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | Normal user home directories |
| `/root` | Root user's home directory |
| `/etc` | System configuration files |
| `/var` | Variable data and logs |
| `/tmp` | Temporary files |
| `/usr` | User programs and resources |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/boot` | Boot-related files |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/sys` | Kernel and device information |
| `/mnt` | Common temporary mount point |
| `/media` | Removable media mount points |
| `/opt` | Optional application software |
| `/run` | Runtime system information |
| `/srv` | Service data |

## 5. Absolute Path vs Relative Path

Linux supports two common ways to specify file locations.

### Absolute Path

An absolute path starts from the root directory `/`.

Example:

```text
/home/ubuntu/app/config.yaml
```

This path identifies a location starting from `/`.

### Relative Path

A relative path is specified from your current working directory.

Example:

```text
app/config.yaml
```

If your current directory is `/home/ubuntu`, this relative path refers to:

```text
/home/ubuntu/app/config.yaml
```

### Special Path Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |

Examples:

```bash
pwd
cd .
cd ..
cd ~
```

## 6. How to Find Your Current Location

Use the `pwd` command.

```bash
pwd
```

`pwd` stands for Print Working Directory.

Example output:

```text
/home/ubuntu
```

## 7. How to Explore the Linux Filesystem

List root directory contents:

```bash
ls /
```

List files with detailed information:

```bash
ls -l /
```

Show hidden files:

```bash
ls -la /
```

Display directory information:

```bash
ls -ld /etc
```

Display directory sizes:

```bash
du -sh /var/log
```

Note:

`du` reports space used by files and directories. It is different from `df`, which reports filesystem space usage.

## 8. Why Filesystem Hierarchy Matters in DevOps

DevOps engineers regularly work with Linux directories.

Examples:

### Application Configuration

```text
/etc/nginx/
```

Used for Nginx configuration files.

### System Logs

```text
/var/log/
```

Used to investigate application and system issues.

### Application Installation

```text
/opt/
```

May contain custom application installations.

### User Application Files

```text
/home/ubuntu/
```

May contain application source code, scripts, and deployment files.

### Temporary Files

```text
/tmp/
```

Used for temporary processing.

### System Information

```text
/proc/
```

Used to inspect process and kernel information.

Understanding these directories makes troubleshooting easier.

## 9. Practical Exercises

Run these commands on your Ubuntu system.

### Exercise 1: Display the root directory

```bash
ls /
```

Question: Which directories are present?

### Exercise 2: Find your home directory

```bash
echo $HOME
```

Question: What is your home directory path?

### Exercise 3: Explore configuration files

```bash
ls /etc
```

Question: Can you find the hostname file?

### Exercise 4: Explore system logs

```bash
ls /var/log
```

Question: Which log files and directories are available?

### Exercise 5: Check temporary files

```bash
ls -la /tmp
```

Question: Are there any temporary files?

### Exercise 6: Explore process information

```bash
cat /proc/uptime
```

Question: What information does this file provide?

### Exercise 7: Identify symbolic links

```bash
ls -ld /bin /sbin
```

Question: Are these directories or symbolic links on your system?

### Exercise 8: Check filesystem usage

```bash
df -h
```

Question: Which filesystem has the most available space?

## 10. Interview Questions

**Q1. What is the root directory in Linux?**

The root directory `/` is the starting point of the Linux filesystem hierarchy.

**Q2. What is the purpose of `/etc`?**

It stores system-wide configuration files.

**Q3. Where are Linux system logs commonly stored?**

Many traditional system log files are stored under `/var/log/`.

**Q4. What is the difference between `/root` and `/`?**

`/` is the root of the entire filesystem. `/root` is the home directory of the root user.

**Q5. What is `/proc`?**

It is a virtual filesystem that provides information about running processes and the kernel.

**Q6. What is the purpose of `/dev`?**

It contains special files representing devices and other kernel interfaces.

**Q7. What is the difference between `/mnt` and `/media`?**

`/mnt` is commonly used as a mount point for manually mounted filesystems. `/media` is commonly used for removable media.

**Q8. What is the purpose of `/tmp`?**

It stores temporary files that applications and users may need during execution.

**Q9. What is the difference between an absolute path and a relative path?**

An absolute path starts from `/`. A relative path is interpreted from the current working directory.

**Q10. Which command displays the current working directory?**

```bash
pwd
```

## 11. Key Takeaways

- Linux starts its filesystem hierarchy from `/`.
- `/etc` contains configuration files.
- `/var/log` commonly contains system logs.
- `/home` contains normal user home directories.
- `/root` is the root user's home directory.
- `/tmp` stores temporary files.
- `/proc` provides process and kernel information.
- `/dev` contains device files.
- Absolute paths start from `/`.
- Relative paths depend on the current directory.

## 12. Completion Checklist

- [ ] Understand the Linux filesystem hierarchy.
- [ ] Understand important Linux directories.
- [ ] Understand `/etc`, `/var`, `/home`, and `/root`.
- [ ] Understand `/proc`, `/sys`, and `/dev`.
- [ ] Understand absolute and relative paths.
- [ ] Execute all practical commands.
- [ ] Answer the interview questions.

## Next Topic

**Linux Note 05 – File and Directory Commands**
