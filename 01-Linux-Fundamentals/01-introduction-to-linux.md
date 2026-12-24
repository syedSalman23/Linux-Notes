
# Linux Note 01 – Introduction to Linux

**Level:** Beginner  
**Category:** Linux Fundamentals

## 1. What is Linux?

Linux is an open-source operating system kernel.

An operating system helps users and applications communicate with computer hardware.

Examples of operating systems include:

- Linux
- Windows
- macOS
- Android

Linux is widely used in:

- Cloud computing
- DevOps
- Servers
- Containers
- Kubernetes
- Application hosting

### Real-world example

When you launch an Ubuntu EC2 instance in AWS, you are usually running a Linux-based operating system.

## 2. Why Do We Use Linux in DevOps?

Linux is important because many production environments use Linux servers.

| Technology | How Linux Is Used |
|---|---|
| AWS EC2 | Hosting applications |
| Docker | Running containers |
| Kubernetes | Managing container workloads |
| Jenkins | Running CI/CD pipelines |
| Nginx | Web server and reverse proxy |
| Terraform | Managing infrastructure |
| Prometheus | Monitoring systems |

### Example DevOps Workflow

1. A developer pushes code to GitHub.
2. Jenkins builds the application.
3. Docker creates the container image.
4. A Linux server runs the application.

Linux provides the environment in which many of these tools operate.

## 3. Linux Architecture

Linux architecture can be understood through four main layers.

### Layer 1: Hardware

Physical components of a computer:

- CPU
- RAM
- Hard disk
- Network card

### Layer 2: Kernel

The kernel is the core component of the operating system.

Its responsibilities include:

- Process management
- Memory management
- Device management
- Filesystem management
- Network management

**Example:** When an application needs memory, the kernel manages the request.

### Layer 3: Shell

A shell is a command interpreter that allows users to communicate with the operating system.

Examples:

- Bash
- Zsh
- Fish

When you execute:

```bash
ls
```

The shell processes the command and requests the necessary operation from the operating system.

### Layer 4: User Applications

Programs that users run:

- Nginx
- Docker
- Python
- Git
- Jenkins

## 4. What Is a Linux Distribution?

A Linux distribution is an operating system built using the Linux kernel along with supporting software, tools and package management.

Popular distributions:

| Distribution | Common Use |
|---|---|
| Ubuntu | Cloud servers, development and DevOps |
| Red Hat Enterprise Linux | Enterprise environments |
| Debian | Stability and general-purpose servers |
| Amazon Linux | AWS workloads |
| Fedora | Workstations and newer technologies |
| Rocky Linux | Enterprise Linux-compatible environments |
| AlmaLinux | Enterprise Linux-compatible environments |

## 5. Linux vs Windows

| Feature | Linux | Windows |
|---|---|---|
| Source code | Open source (many distributions) | Proprietary |
| Command line | Bash, Zsh and others | PowerShell, CMD |
| Server usage | Very common | Common |
| File paths | `/home/user` | `C:\Users\User` |
| Permissions | Users, groups and permission bits, plus other controls | Windows security permissions |

Both operating systems are useful. The choice depends on the workload.

## 6. Practical Linux Commands

Run these commands in your Ubuntu environment.

### Command 1: Check Linux Distribution

```bash
cat /etc/os-release
```

**Purpose:** Displays operating system information.

### Command 2: Check Kernel Version

```bash
uname -r
```

**Purpose:** Displays the currently running Linux kernel version.

### Command 3: Display System Information

```bash
uname -a
```

**Purpose:** Displays kernel and system information.

### Command 4: Check Current Username

```bash
whoami
```

**Purpose:** Displays the current effective username.

### Command 5: Check Current Directory

```bash
pwd
```

**Purpose:** Displays your current working directory.

### Command 6: Display System Uptime

```bash
uptime
```

**Purpose:** Shows how long the system has been running and system load averages.

## 7. Practical Exercise

Run these commands in your Ubuntu WSL or AWS EC2 environment:

```bash
whoami
pwd
uname -r
uname -a
cat /etc/os-release
uptime
```

Review the output and identify:

1. Which user are you logged in as?
2. What is your current directory?
3. Which Linux kernel version is running?
4. Which Linux distribution are you using?
5. How long has the system been running?

Avoid publishing sensitive hostnames, IP addresses or other private system details in a public repository.

## 8. Interview Questions

### Q1. What is Linux?

Linux is an open-source operating system kernel used by many operating systems and server environments.

### Q2. What is a kernel?

The kernel is the core of an operating system. It manages hardware resources, memory, processes and devices.

### Q3. What is a shell?

A shell is a command interpreter that allows users to interact with the operating system.

### Q4. What is a Linux distribution?

A Linux distribution combines the Linux kernel with supporting software and tools to provide a usable operating system.

### Q5. Why is Linux important for DevOps?

Linux is widely used for servers, containers, cloud infrastructure, automation and CI/CD systems.

## 9. Important Points to Remember

- Linux is an open-source kernel.
- The kernel manages system resources.
- The shell accepts and interprets commands.
- Ubuntu, Debian and Amazon Linux are Linux distributions.
- Linux is widely used in cloud and DevOps environments.

## 10. Completion Checklist

- [ ] I understand what Linux is.
- [ ] I can explain the role of the kernel.
- [ ] I understand what a shell does.
- [ ] I can explain what a Linux distribution is.
- [ ] I ran all six practical commands.
- [ ] I can answer the interview questions in my own words.

---

**Next Topic:** Linux Note 02 – Linux Architecture
