
# Linux Distributions

## 1. Introduction

A Linux distribution (also called a Linux distro) is a complete operating system built around the Linux kernel.

It includes:

- Linux kernel
- System utilities
- Package manager
- System libraries
- Desktop environment (optional)
- Applications and configuration tools

Different distributions are designed for different purposes.

Examples:

- Ubuntu
- Debian
- Red Hat Enterprise Linux (RHEL)
- Rocky Linux
- AlmaLinux
- Fedora
- Amazon Linux

## 2. Why Are There Different Linux Distributions?

Different organizations and users have different requirements.

For example:

- Developers need a stable development environment.
- Enterprises need long-term support and security updates.
- Cloud engineers need reliable server operating systems.
- Desktop users need graphical interfaces and applications.

Linux distributions provide different solutions for these requirements.

## 3. Popular Linux Distributions

### 3.1 Ubuntu

Ubuntu is a popular Linux distribution based on Debian.

Important points:

- Beginner-friendly
- Uses APT package manager
- Available for desktop and server environments
- Commonly used on AWS EC2
- Large community and documentation

Common package commands:

```bash
sudo apt update
sudo apt upgrade
sudo apt install nginx
```

Check Ubuntu version:

```bash
cat /etc/os-release
```

### 3.2 Debian

Debian is a stable Linux distribution.

Important points:

- Known for stability
- Uses APT package manager
- Used for servers and desktops
- Ubuntu is based on Debian

### 3.3 Red Hat Enterprise Linux (RHEL)

RHEL is an enterprise Linux distribution developed by Red Hat.

Important points:

- Designed for enterprise environments
- Commercial support is available
- Uses RPM packages
- Uses DNF as its package manager

Common commands:

```bash
sudo dnf check-update
sudo dnf install nginx
```

### 3.4 CentOS

CentOS has historically been associated with RHEL-compatible enterprise Linux.

Important points:

- CentOS Linux was discontinued as a separate rebuild distribution.
- CentOS Stream is the continuously delivered development stream between Fedora and RHEL.
- CentOS Stream is not the same product as the former CentOS Linux.

### 3.5 Rocky Linux

Rocky Linux is a community-driven enterprise Linux distribution designed to be compatible with RHEL.

Commonly used for server environments.

### 3.6 AlmaLinux

AlmaLinux is another community-driven enterprise Linux distribution designed for RHEL compatibility.

It is used in server and enterprise environments.

### 3.7 Fedora

Fedora is a community Linux distribution sponsored by Red Hat.

Important points:

- Receives newer technologies relatively early
- Uses DNF
- Supports modern development environments
- Provides a foundation for technologies that may later appear in RHEL

### 3.8 Amazon Linux

Amazon Linux is a Linux distribution provided by AWS.

Important points:

- Designed for AWS environments
- Available as an EC2 operating system option
- Integrates with AWS services
- Amazon Linux 2023 uses DNF for package management

Check the version:

```bash
cat /etc/os-release
```

## 4. Debian-Based vs RHEL-Based Distributions

Linux distributions can use different package management systems.

### Debian-Based

Examples:

- Debian
- Ubuntu

Package formats:

- `.deb`

Package managers:

- APT
- dpkg

Example:

```bash
sudo apt update
sudo apt install nginx
```

### RHEL-Based

Examples:

- RHEL
- Rocky Linux
- AlmaLinux
- Fedora
- Amazon Linux 2023

Package formats:

- `.rpm`

Package managers:

- DNF
- YUM (older systems and compatibility interface)
- rpm

Example:

```bash
sudo dnf install nginx
```

## 5. APT, DNF, YUM and RPM

### 5.1 APT

APT stands for Advanced Package Tool.

It is commonly used in Debian-based distributions.

Examples:

Update package information:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Install a package:

```bash
sudo apt install nginx
```

Remove a package:

```bash
sudo apt remove nginx
```

Search for a package:

```bash
apt search nginx
```

### 5.2 DNF

DNF stands for Dandified YUM.

It is used in modern RPM-based distributions.

Examples:

Check for available updates:

```bash
sudo dnf check-update
```

Install a package:

```bash
sudo dnf install nginx
```

Update packages:

```bash
sudo dnf upgrade
```

Remove a package:

```bash
sudo dnf remove nginx
```

Search for a package:

```bash
dnf search nginx
```

### 5.3 YUM

YUM stands for Yellowdog Updater, Modified.

It was traditionally used in older RHEL-based distributions.

Example:

```bash
sudo yum install nginx
```

On many modern systems, `yum` is compatible with DNF.

### 5.4 RPM

RPM stands for RPM Package Manager.

It is the package format and low-level package management tool used by RPM-based distributions.

Examples:

Check whether a package is installed:

```bash
rpm -q nginx
```

List installed packages:

```bash
rpm -qa
```

Display package information:

```bash
rpm -qi nginx
```

Note: APT and DNF handle repositories and dependency resolution. dpkg and RPM work at the lower package-management level.

## 6. Important Commands to Identify a Linux Distribution

### Check distribution information

```bash
cat /etc/os-release
```

This file provides distribution details.

### Check kernel version

```bash
uname -r
```

### Check system architecture

```bash
uname -m
```

Common output:

- `x86_64` – 64-bit x86 architecture
- `aarch64` – 64-bit ARM architecture

### Check hostname

```bash
hostname
```

### Check Linux distribution information using hostnamectl

```bash
hostnamectl
```

This command displays system information on systems using systemd.

## 7. Linux Distributions in DevOps

Different Linux distributions are used in different environments.

| Distribution | Common Usage |
|---|---|
| Ubuntu | Cloud servers, Docker, development |
| Debian | Stable servers and infrastructure |
| RHEL | Enterprise production environments |
| Rocky Linux | Enterprise-compatible servers |
| AlmaLinux | Enterprise-compatible servers |
| Fedora | Development and testing |
| Amazon Linux | AWS EC2 environments |

There is no single best Linux distribution for every DevOps environment.

The correct choice depends on:

- Application requirements
- Company standards
- Support requirements
- Security policies
- Package availability
- Cloud provider compatibility

## 8. Practical Exercises

Run these commands on your Ubuntu system.

### Exercise 1: Identify your distribution

```bash
cat /etc/os-release
```

Question: Which Linux distribution are you using?

### Exercise 2: Check the kernel version

```bash
uname -r
```

Question: What is your current kernel version?

### Exercise 3: Check system architecture

```bash
uname -m
```

Question: Is your system x86_64 or ARM64?

### Exercise 4: Check whether APT is available

```bash
apt --version
```

Question: Which package manager is available on your system?

### Exercise 5: Search for Nginx

```bash
apt search nginx
```

Question: Does your package manager find the Nginx package?

Note: This exercise is for Debian-based distributions.

## 9. Interview Questions

**Q1. What is a Linux distribution?**

A Linux distribution is a complete operating system built around the Linux kernel, including system utilities, libraries and package management tools.

**Q2. What is the difference between Ubuntu and Debian?**

Ubuntu is based on Debian. Both use APT, but they have different release processes, support policies and default configurations.

**Q3. What is RHEL?**

Red Hat Enterprise Linux is an enterprise Linux distribution that provides commercial support and enterprise-focused features.

**Q4. What is the difference between Debian-based and RHEL-based distributions?**

Debian-based distributions commonly use `.deb` packages and APT. RHEL-based distributions commonly use `.rpm` packages and DNF.

**Q5. What is APT?**

APT is a package management tool used in Debian-based Linux distributions.

**Q6. What is DNF?**

DNF is a package manager used in modern RPM-based Linux distributions.

**Q7. What is the difference between DNF and RPM?**

DNF manages repositories and dependencies. RPM is the lower-level package management tool and package format.

**Q8. Which Linux distribution is commonly used in AWS EC2?**

Ubuntu and Amazon Linux are commonly used on AWS EC2. The choice depends on the application and environment requirements.

**Q9. How do you check the Linux distribution version?**

```bash
cat /etc/os-release
```

**Q10. Is CentOS the same as CentOS Stream?**

No. CentOS Linux was a downstream rebuild of RHEL. CentOS Stream is a continuously delivered development stream ahead of RHEL releases.

## 10. Key Takeaways

- A Linux distribution is built around the Linux kernel.
- Ubuntu and Debian are Debian-based distributions.
- RHEL, Rocky Linux and AlmaLinux are RPM-based distributions.
- Amazon Linux is designed for AWS environments.
- APT is commonly used in Debian-based systems.
- DNF is commonly used in modern RPM-based systems.
- RPM and dpkg are lower-level package management tools.
- Different distributions are suitable for different environments.

## 11. Completion Checklist

- [ ] Understand what a Linux distribution is.
- [ ] Understand Ubuntu and Debian.
- [ ] Understand RHEL and CentOS Stream.
- [ ] Understand Rocky Linux and AlmaLinux.
- [ ] Understand Amazon Linux.
- [ ] Understand APT, DNF, YUM and RPM.
- [ ] Execute the practical commands.
- [ ] Answer the interview questions.

## Next Topic

**Linux Note 04 – Linux Filesystem Hierarchy**
