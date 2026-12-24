
# Linux Learning Roadmap for Cloud and DevOps Engineering

A structured Linux learning and reference guide covering the knowledge required for Linux system administration, Cloud Engineering, and DevOps Engineering.

This repository is designed to build practical Linux skills through concepts, commands, real-world examples, troubleshooting scenarios, and hands-on exercises.

---

## Repository Structure

The repository is organized into 11 learning sections.

| No. | Folder | Topics Covered |
|---|---|---|
| 01 | `01-Linux-Fundamentals/` | Linux introduction, architecture, distributions |
| 02 | `02-Files-and-Directories/` | Filesystem, directories, file operations, links, compression |
| 03 | `03-Users-and-Permissions/` | Users, groups, ownership, permissions, ACL, SSH access |
| 04 | `04-Processes-and-Services/` | Processes, process management, systemd, boot process |
| 05 | `05-Package-Management/` | APT, DPKG, repositories, package troubleshooting |
| 06 | `06-Storage-and-Filesystems/` | Disks, partitions, filesystems, mounting, LVM, AWS EBS |
| 07 | `07-Linux-Networking/` | IP, DNS, ports, SSH, firewalls, network troubleshooting |
| 08 | `08-Logs-and-Troubleshooting/` | Linux logs, journalctl, troubleshooting methodology |
| 09 | `09-Bash-Scripting/` | Bash fundamentals, scripting, automation, practical exercises |
| 10 | `10-Linux-Security/` | Linux security, SSH hardening, firewall, auditing |
| 11 | `11-Linux-for-DevOps/` | Linux administration, deployment, containers, monitoring, DevOps |

---

# Learning Roadmap

## 01. Linux Fundamentals

**Folder:** `01-Linux-Fundamentals/`

Learn the basic concepts and architecture of Linux.

Topics:

- Introduction to Linux
- Linux history and distributions
- Linux architecture
- Linux kernel
- Shell and terminal
- Command-line interface
- Linux system components
- Open-source operating systems
- Linux usage in servers and cloud environments

**Learning objective:** Understand what Linux is, how it works, and why it is widely used in Cloud and DevOps environments.

---

## 02. Files and Directories

**Folder:** `02-Files-and-Directories/`

Learn how Linux organizes and manages files and directories.

Topics:

- Linux filesystem hierarchy (FHS)
- Absolute and relative paths
- File and directory navigation
- Creating files and directories
- Listing files and directories
- Copying and moving files
- Removing files and directories
- Finding files
- Linux file types
- Hard links and symbolic links
- File compression and archiving

Important commands:

`pwd`, `ls`, `cd`, `mkdir`, `rmdir`, `touch`, `file`, `cp`, `mv`, `rm`, `find`, `locate`, `ln`, `tar`, `gzip`, `zip`, `unzip`

**Learning objective:** Manage Linux files and directories confidently from the command line.

---

## 03. Users and Permissions

**Folder:** `03-Users-and-Permissions/`

Learn how Linux manages users, groups, ownership, and access permissions.

Topics:

- Linux users and groups
- System users and regular users
- User account management
- Group management
- `/etc/passwd`
- `/etc/shadow`
- `/etc/group`
- File ownership
- File permissions
- Numeric and symbolic permissions
- `chmod`, `chown`, and `chgrp`
- umask
- sudo and su
- SUID, SGID, and sticky bit
- Access Control Lists (ACL)
- Password management
- SSH user access

Important commands:

`whoami`, `id`, `who`, `groups`, `useradd`, `usermod`, `userdel`, `groupadd`, `passwd`, `chmod`, `chown`, `chgrp`, `umask`, `sudo`, `su`, `getfacl`, `setfacl`

**Learning objective:** Manage Linux accounts securely and understand how permissions control access to files and directories.

---

## 04. Processes and Services

**Folder:** `04-Processes-and-Services/`

Learn how Linux runs applications and manages background services.

Topics:

- Linux processes
- Process IDs (PID)
- Parent and child processes
- Foreground and background processes
- Process states
- Process monitoring
- Process termination
- Process priorities
- Jobs and job control
- nohup
- Linux services
- systemd
- systemctl
- Service management
- Linux boot process
- Startup services

Important commands:

`ps`, `top`, `htop`, `pstree`, `pgrep`, `pkill`, `kill`, `killall`, `nice`, `renice`, `jobs`, `bg`, `fg`, `nohup`, `systemctl`, `journalctl`

**Learning objective:** Monitor processes, manage services, investigate application failures, and understand Linux startup behavior.

---

## 05. Package Management

**Folder:** `05-Package-Management/`

Learn how Linux installs, updates, removes, and manages software.

Topics:

- Linux package management fundamentals
- APT package management
- DPKG package management
- Installing and removing packages
- Updating package indexes
- Upgrading installed packages
- Software repositories
- Package dependencies
- Local `.deb` packages
- Package version management
- Package holds
- Package cache management
- Package management logs
- Repository troubleshooting
- Dependency troubleshooting

Important commands:

`apt`, `apt-get`, `apt-cache`, `apt-mark`, `dpkg`, `dpkg-query`, `dpkg-deb`

**Learning objective:** Install and maintain Linux software, investigate package failures, and automate package installation on servers.

**Note:** APT and DPKG are the primary focus for Ubuntu and Debian-based systems. Other Linux distributions use different package management tools.

---

## 06. Storage and Filesystems

**Folder:** `06-Storage-and-Filesystems/`

Learn how Linux manages disks, partitions, filesystems, and storage.

Topics:

- Linux storage fundamentals
- Disk devices
- Disk partitioning
- Partition tables
- Filesystem types
- Creating filesystems
- Mounting and unmounting filesystems
- Persistent mounting using `/etc/fstab`
- Swap space
- Memory and swap management
- Inodes
- Disk usage monitoring
- Disk space troubleshooting
- Logical Volume Management (LVM)
- AWS Elastic Block Store (EBS)
- Linux storage management in cloud environments

Important commands:

`lsblk`, `blkid`, `fdisk`, `parted`, `mkfs`, `mount`, `umount`, `findmnt`, `df`, `du`, `free`, `swapon`, `swapoff`, `pvs`, `vgs`, `lvs`

**Learning objective:** Understand Linux storage operations and troubleshoot disk, filesystem, and capacity problems on cloud servers.

---

## 07. Linux Networking

**Folder:** `07-Linux-Networking/`

Learn how Linux servers communicate across networks.

Topics:

- Networking fundamentals
- IP addressing
- Network interfaces
- IP configuration
- Routing and default gateways
- DNS configuration
- DNS troubleshooting
- Ports and sockets
- TCP and UDP
- Network connections
- Firewall fundamentals
- UFW and iptables
- Network connectivity troubleshooting
- AWS VPC networking
- SSH remote administration
- SCP and rsync
- NFS and SMB
- Network monitoring
- Network security and hardening

Important commands:

`ip`, `ping`, `ss`, `netstat`, `traceroute`, `tracepath`, `dig`, `nslookup`, `getent`, `curl`, `wget`, `nc`, `ssh`, `scp`, `rsync`, `ufw`, `iptables`, `tcpdump`

**Learning objective:** Configure and troubleshoot Linux networking, understand server connectivity, and diagnose common AWS networking problems.

---

## 08. Logs and Troubleshooting

**Folder:** `08-Logs-and-Troubleshooting/`

Learn how to investigate Linux problems using logs and diagnostic commands.

Topics:

- Linux logging fundamentals
- `/var/log` directory
- systemd journal
- journalctl
- Kernel logs
- dmesg
- Log analysis
- Real-time log monitoring
- Log rotation
- Log management
- Linux troubleshooting methodology
- Boot and startup troubleshooting
- CPU troubleshooting
- Memory troubleshooting
- Disk troubleshooting
- Network troubleshooting
- Service troubleshooting
- Real-world DevOps troubleshooting scenarios

Important commands:

`journalctl`, `dmesg`, `tail`, `head`, `less`, `grep`, `awk`, `sed`, `cut`, `sort`, `uniq`, `free`, `df`, `du`, `top`, `ps`, `ss`

**Learning objective:** Develop a systematic troubleshooting approach instead of guessing the cause of a Linux problem.

---

## 09. Bash Scripting

**Folder:** `09-Bash-Scripting/`

Learn Bash scripting to automate Linux administration and DevOps tasks.

Topics:

- Introduction to Bash scripting
- Shebang
- Variables
- User input
- Command-line arguments
- Data types and shell expansions
- Arithmetic operations
- Operators
- Conditional statements
- Case statements
- For loops
- While loops
- Until loops
- Functions
- Arrays
- Exit status
- Command substitution
- Pipes and redirection
- Standard input, output, and error
- Text processing
- File handling
- Process management
- Job control
- Cron jobs
- Script debugging
- Error handling
- Shell scripting best practices
- Production-oriented automation
- Practical scripting exercises
- Interview and assessment preparation

Important commands and concepts:

`bash`, `read`, `echo`, `printf`, `test`, `if`, `case`, `for`, `while`, `until`, `function`, `shift`, `getopts`, `grep`, `awk`, `sed`, `find`, `xargs`, `cron`, `crontab`

**Learning objective:** Write reliable Bash scripts to automate repetitive Linux administration and DevOps tasks.

---

## 10. Linux Security

**Folder:** `10-Linux-Security/`

Learn how to secure Linux servers and protect system resources.

Topics:

- Linux security fundamentals
- User and account security
- Password security
- File and directory security
- Ownership and permissions
- sudo configuration
- SSH security
- SSH key authentication
- Firewall security
- Network hardening
- Security updates and patching
- Vulnerability management
- Security auditing
- Security monitoring
- Intrusion detection fundamentals
- Kernel security
- Linux system hardening
- Production server security
- Security troubleshooting scenarios

Important commands and tools:

`chmod`, `chown`, `sudo`, `sshd`, `ufw`, `iptables`, `ssh-keygen`, `apt`, `journalctl`, `last`, `lastb`, `fail2ban-client`, `auditctl`

**Learning objective:** Apply practical Linux security controls and understand how to protect production servers.

---

## 11. Linux for DevOps

**Folder:** `11-Linux-for-DevOps/`

Apply Linux knowledge to real-world Cloud and DevOps engineering workflows.

Topics:

- Introduction to Linux for DevOps
- Linux server administration
- Application deployment and management
- Environment variables
- Application configuration
- Linux performance monitoring
- Production troubleshooting
- Log management and centralized logging
- Linux networking in DevOps
- Bash automation in DevOps workflows
- Infrastructure monitoring and observability
- Infrastructure as Code (IaC)
- Configuration management
- Linux containers and container runtimes
- Docker fundamentals
- Docker container networking
- Linux kernel namespaces
- Control groups (cgroups)
- Container security
- Practical DevOps labs
- Real-world interview scenarios

Related tools and technologies:

- AWS
- Docker
- Docker Compose
- Kubernetes
- Jenkins
- Git
- GitHub Actions
- Terraform
- Ansible
- Prometheus
- Grafana
- Helm
- Linux system utilities

**Learning objective:** Apply Linux skills to application deployment, infrastructure automation, container operations, monitoring, and production troubleshooting.

---

# Recommended Learning Order

Follow the sections in this order:

1. Linux Fundamentals
2. Files and Directories
3. Users and Permissions
4. Processes and Services
5. Package Management
6. Storage and Filesystems
7. Linux Networking
8. Logs and Troubleshooting
9. Bash Scripting
10. Linux Security
11. Linux for DevOps

Each section builds on the concepts introduced in the previous sections.

---

# How to Use This Repository

For every topic:

1. Read the concept and understand why it is needed.
2. Study the Linux commands and their options.
3. Execute commands in an Ubuntu environment.
4. Understand the expected output.
5. Practice with real-world examples.
6. Review troubleshooting scenarios.
7. Practice the interview questions.
8. Repeat commands until you can use them confidently.

## Recommended Practice Environment

Use a Linux environment where you can safely execute commands.

Suggested environments:

- Ubuntu on WSL2
- Ubuntu virtual machine
- Ubuntu AWS EC2 instance
- Disposable Docker containers for suitable container exercises

**Important:** Be careful when executing commands that modify users, permissions, disks, partitions, filesystems, networking, security settings, or production services.

Always understand the impact before executing a command.

---

# Practical Skills to Develop

By working through this repository, the goal is to develop the ability to:

- Navigate and manage Linux systems.
- Manage users, groups, and permissions.
- Monitor and troubleshoot processes.
- Manage system services.
- Install and maintain software packages.
- Understand disks, filesystems, and storage.
- Configure and troubleshoot networking.
- Analyze logs and diagnose system problems.
- Write Bash scripts for automation.
- Apply Linux security best practices.
- Administer Ubuntu servers in AWS.
- Support Docker and container workloads.
- Understand Linux requirements for Kubernetes.
- Work with DevOps automation and monitoring tools.
- Investigate production issues systematically.

---

# Completion Goal

The objective of this repository is to develop practical Linux knowledge for Cloud and DevOps engineering.

Completing the notes alone is not enough.

A topic should be considered learned when you can:

- Explain the concept in simple terms.
- Execute the relevant commands without blindly copying them.
- Understand the command output.
- Identify common errors.
- Troubleshoot a basic real-world problem.
- Explain the topic during a technical interview.

**The final goal is to understand Linux well enough to administer, automate, monitor, secure, and troubleshoot Linux servers in real-world Cloud and DevOps environments.**
