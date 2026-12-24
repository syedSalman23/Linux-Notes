
# Linux Package Management - APT and DPKG

## 1. Introduction

Package management is an important part of Linux system administration.

A package is a collection of files and metadata used to install software on a Linux system.

For example, Ubuntu uses packages to install:

- Nginx
- Apache
- Docker
- Git
- Python
- Java
- Monitoring agents
- System utilities

Linux package managers help administrators install, update, remove, and manage software.

On Ubuntu and Debian-based distributions, the main package management tools are:

1. APT
2. DPKG

### Why Is Package Management Important for DevOps?

DevOps engineers use package management to:

- Install software on cloud servers.
- Configure application dependencies.
- Install monitoring agents.
- Maintain operating system packages.
- Apply security updates.
- Automate server provisioning.
- Troubleshoot package installation failures.

This document focuses on APT and DPKG on Ubuntu and Debian-based systems.

---

## 2. What Is APT?

APT stands for Advanced Package Tool.

It is a package management system used by Debian-based Linux distributions.

APT helps administrators:

- Install packages.
- Remove packages.
- Update package information.
- Upgrade installed software.
- Resolve package dependencies.
- Manage software repositories.

Common APT commands include:

```bash
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt remove nginx
sudo apt autoremove
```

### Example

To install Nginx:

```bash
sudo apt install nginx
```

APT checks the package repositories, resolves dependencies, downloads the required packages, and installs them.

---

## 3. What Is DPKG?

DPKG stands for Debian Package Manager.

It is a lower-level package management tool used to install, inspect, and remove `.deb` packages.

A `.deb` file is a Debian software package.

Example:

```text
nginx_1.24.0_amd64.deb
```

DPKG can install a local package:

```bash
sudo dpkg -i package.deb
```

Unlike APT, DPKG does not automatically resolve and download all missing dependencies from repositories.

### APT vs DPKG

| Feature | APT | DPKG |
|---|---|---|
| Purpose | High-level package management | Low-level package management |
| Dependency handling | Resolves dependencies using repositories | Does not automatically resolve dependencies |
| Repository support | Yes | No repository management |
| Install packages | Yes | Yes |
| Remove packages | Yes | Yes |
| Package format | Works with `.deb` packages | Manages `.deb` packages |
| Typical usage | Normal package administration | Local package operations and inspection |

### Simple Explanation

APT manages packages and their dependencies.

DPKG performs lower-level operations on Debian package files and the installed package database.

APT uses DPKG as part of its package management process.

---

## 4. Linux Software Repositories

A software repository is a location where Linux packages and package metadata are stored.

Ubuntu uses repositories to distribute software.

When you run:

```bash
sudo apt install nginx
```

APT checks the configured repositories and retrieves the required packages.

### Common Ubuntu Repository Components

Ubuntu repositories commonly include these components:

| Component | Description |
|---|---|
| Main | Ubuntu-supported open-source software |
| Universe | Community-maintained open-source software |
| Restricted | Software with restricted licensing or distribution conditions, including certain hardware drivers |
| Multiverse | Software with legal or licensing restrictions |

The components available depend on the Ubuntu release and repository configuration.

### Repository Configuration

On Ubuntu, repository configuration can be stored in:

```text
/etc/apt/sources.list
```

and files under:

```text
/etc/apt/sources.list.d/
```

Some newer Ubuntu installations use deb822-style `.sources` files.

### List Repository Configuration Files

```bash
ls -l /etc/apt/sources.list.d/
```

Display the traditional sources file if it exists:

```bash
cat /etc/apt/sources.list
```

Display repository files:

```bash
cat /etc/apt/sources.list.d/*.sources
```

The actual files depend on the Ubuntu version and configuration.

**Important:** Do not change repository URLs or release names without understanding which Ubuntu version the server is running.

---

## 5. APT Package Information Update

One of the most frequently used commands is:

```bash
sudo apt update
```

This command downloads the latest package index information from configured repositories.

It does not install or upgrade packages.

### What Happens During apt update?

```text
Linux Server
     |
     v
APT Reads Repository Configuration
     |
     v
Connects to Configured Repositories
     |
     v
Downloads Package Metadata
     |
     v
Updates Local Package Index
```

### Why Is It Important?

The local package index may be outdated.

Running `apt update` allows APT to discover current package versions available from configured repositories.

### Check the Result

```bash
sudo apt update
```

Look for:

- Successful repository connections.
- Package index downloads.
- GPG or signature errors.
- DNS or network errors.
- Repository configuration errors.

### Important Difference

`apt update` refreshes package information.

`apt upgrade` upgrades installed packages.

These commands perform different operations.

---

## 6. Install Packages Using APT

Use `apt install` to install software.

### Install Nginx

```bash
sudo apt install nginx
```

### Install Git

```bash
sudo apt install git
```

### Install Multiple Packages

```bash
sudo apt install curl wget unzip
```

### Install a Specific Package Version

First, check available versions:

```bash
apt-cache policy nginx
```

Then install a version that is available in your configured repositories:

```bash
sudo apt install nginx=PACKAGE_VERSION
```

Replace `PACKAGE_VERSION` with the exact version shown by APT.

A requested version may not be available in the current repository configuration.

### Install Without Interactive Confirmation

```bash
sudo apt install -y nginx
```

The `-y` option automatically answers yes to prompts that accept a yes/no confirmation.

Use it carefully in scripts and production automation.

### Verify Installation

```bash
nginx -v
```

Check package installation status:

```bash
dpkg -l nginx
```

Check the application service if applicable:

```bash
systemctl status nginx
```

Installing a package does not guarantee that its service is running or configured correctly.

---

## 7. Search for Packages

APT can search for packages using keywords.

### Search for Nginx

```bash
apt search nginx
```

### Search for Docker-Related Packages

```bash
apt search docker
```

### Search Using apt-cache

```bash
apt-cache search nginx
```

### Search by Package Name

```bash
apt-cache show nginx
```

This displays package information such as:

- Package name.
- Version.
- Architecture.
- Dependencies.
- Description.

### Practical Example

Suppose you need to install a DNS troubleshooting utility.

Search:

```bash
apt search dnsutils
```

Inspect package information:

```bash
apt-cache show dnsutils
```

Then install it:

```bash
sudo apt install dnsutils
```

---

## 8. Check Package Information

APT provides commands to inspect packages before installing them.

### Display Package Details

```bash
apt show nginx
```

### Display Available Versions

```bash
apt-cache policy nginx
```

### Display Package Dependencies

```bash
apt-cache depends nginx
```

### Display Reverse Dependencies

```bash
apt-cache rdepends nginx
```

Reverse dependencies show packages that depend on the specified package.

### Why Is This Useful?

Before changing production servers, check:

- Which package version is available.
- Whether a package is already installed.
- Which dependencies are required.
- Which repository provides the package.

---

## 9. Upgrade Installed Packages

Software packages receive updates for:

- Security fixes.
- Bug fixes.
- Performance improvements.
- Compatibility updates.
- New features.

Ubuntu provides commands for managing package upgrades.

### Step 1: Refresh Package Information

```bash
sudo apt update
```

### Step 2: View Upgradeable Packages

```bash
apt list --upgradable
```

### Step 3: Upgrade Installed Packages

```bash
sudo apt upgrade
```

APT upgrades installed packages when it can do so without removing installed packages.

### Full Upgrade

```bash
sudo apt full-upgrade
```

`full-upgrade` can install or remove packages to complete an upgrade when dependency changes require it.

Review the proposed changes before confirming.

### Important Production Consideration

Before upgrading production servers:

- Review the package list.
- Check application compatibility.
- Review maintenance windows.
- Ensure backups or recovery procedures are available.
- Consider whether a reboot may be required.
- Validate application health after the upgrade.

Do not blindly run full system upgrades on production servers.

---

## 10. Remove Packages

APT supports different package removal operations.

### Remove a Package

```bash
sudo apt remove nginx
```

This removes the package but generally leaves its system-wide configuration files.

### Purge a Package

```bash
sudo apt purge nginx
```

This removes the package and its package-managed system configuration files.

It does not necessarily remove every file created or modified by the application.

### Remove Unused Dependencies

```bash
sudo apt autoremove
```

This removes packages that were automatically installed as dependencies and are no longer required according to APT.

### Simulate Removal First

Before removing packages, review the proposed changes:

```bash
sudo apt -s remove nginx
```

The `-s` option simulates the operation without applying it.

### Important

Do not remove packages from production servers without checking their dependencies and business impact.

An apparently unused package may still be required by another application or service.

---

## 11. Clean APT Package Cache

APT stores downloaded package files in its local cache.

The cache is commonly located under:

```text
/var/cache/apt/archives/
```

### Check APT Cache Size

```bash
sudo du -sh /var/cache/apt/archives/
```

### Remove Downloaded Package Files That Are No Longer Needed

```bash
sudo apt clean
```

This removes downloaded package files from the local APT cache.

### Remove Obsolete Cached Package Files

```bash
sudo apt autoclean
```

This removes cached package files that can no longer be downloaded from the configured repositories.

### Important

Cleaning the APT cache does not remove installed applications.

It removes cached package files.

---

## 12. Check Installed Packages

There are different ways to check installed software.

### List Installed Packages Using DPKG

```bash
dpkg -l
```

### Search for an Installed Package

```bash
dpkg -l | grep nginx
```

### Check Package Installation Status

```bash
dpkg -s nginx
```

### Query an Installed Package

```bash
dpkg-query -W
```

### Display One Package

```bash
dpkg-query -W nginx
```

### Check Whether a Package Is Installed

```bash
dpkg-query -W -f='${Status}\n' nginx
```

A successfully installed package commonly reports:

```text
install ok installed
```

### List Installed Package Names

```bash
dpkg-query -W -f='${binary:Package}\n'
```

### Why Is This Useful?

These commands are helpful when:

- Checking installed application versions.
- Writing shell scripts.
- Auditing server software.
- Troubleshooting missing packages.
- Comparing package installations between servers.

---

## 13. DPKG Package Management

DPKG provides low-level Debian package operations.

### Check DPKG Version

```bash
dpkg --version
```

### Install a Local DEB File

```bash
sudo dpkg -i package.deb
```

This attempts to install the local package.

If required dependencies are missing, installation may remain incomplete.

### Remove a Package

```bash
sudo dpkg -r nginx
```

### Purge a Package

```bash
sudo dpkg -P nginx
```

### List Installed Packages

```bash
dpkg -l
```

### Display Package Information

```bash
dpkg -s nginx
```

### List Files Installed by a Package

```bash
dpkg -L nginx
```

This displays files recorded as belonging to that installed package.

### Find Which Package Owns a File

```bash
dpkg -S /usr/sbin/nginx
```

Replace the path with the file you want to investigate.

### Important

DPKG does not download missing dependencies from repositories automatically.

For normal package installation, APT is generally the preferred tool.

---

## 14. Install a Local DEB Package Correctly

Sometimes software is distributed as a `.deb` file instead of through an Ubuntu repository.

Example:

```text
application.deb
```

### Method 1: Install Using APT

On current Ubuntu systems, APT can install a local `.deb` file and resolve dependencies from configured repositories.

```bash
sudo apt install ./application.deb
```

The `./` tells APT that the package is a local file.

### Method 2: Install Using DPKG

```bash
sudo dpkg -i application.deb
```

If dependencies are missing, DPKG may report errors.

You can ask APT to resolve broken dependencies:

```bash
sudo apt --fix-broken install
```

Review the proposed changes before confirming.

### Difference Between the Two Methods

| Method | Dependency Handling |
|---|---|
| `apt install ./application.deb` | Can resolve dependencies from configured repositories |
| `dpkg -i application.deb` | Installs the local package but does not automatically resolve missing dependencies |

### Security Warning

Download `.deb` files only from trusted sources.

A package can execute scripts during installation and can make system-level changes.

Verify the software source and package integrity before installation.

---

## 15. Package Dependencies

A package may require other packages to work correctly.

These are called dependencies.

Example:

```text
Application
    |
    +-- Library A
    |
    +-- Library B
    |
    +-- Runtime Package
```

APT normally resolves and installs required dependencies.

### Display Package Dependencies

```bash
apt-cache depends nginx
```

### Display Installed Dependencies

```bash
apt-cache depends --installed nginx
```

### Why Dependency Problems Occur

Possible reasons:

- Missing package.
- Incompatible package version.
- Incorrect repository configuration.
- Interrupted installation.
- Conflicting dependencies.
- Package held at a specific version.

### Check Package Configuration

```bash
dpkg -s PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the actual package.

---

## 16. Package Holds

A package can be placed on hold to prevent normal package upgrades.

This can be useful when a specific package version must temporarily remain unchanged.

### Check Held Packages

```bash
apt-mark showhold
```

### Hold a Package

```bash
sudo apt-mark hold nginx
```

### Remove Hold

```bash
sudo apt-mark unhold nginx
```

### Show Package Selection State

```bash
dpkg --get-selections
```

### Important

A held package may miss security updates.

Use package holds only when there is a clear reason, and review them regularly.

---

## 17. APT and DPKG Logs

Package management operations are recorded in log files.

These logs help investigate installation, removal, and upgrade problems.

### APT History Log

```bash
sudo less /var/log/apt/history.log
```

Records package management transactions.

### APT Terminal Log

```bash
sudo less /var/log/apt/term.log
```

Contains output from APT package operations.

### DPKG Log

```bash
sudo less /var/log/dpkg.log
```

Contains lower-level package activity.

### Search Logs for a Package

```bash
sudo grep -i nginx /var/log/dpkg.log
```

### View Recent Package Log Entries

```bash
sudo tail -n 50 /var/log/dpkg.log
```

### Why Are These Logs Useful?

They help answer:

- When was a package installed?
- Which version was installed?
- When was a package upgraded?
- Was a package removed?
- Did a package operation fail?

Logs may be rotated, so older entries can be stored in compressed archive files.

---

## 18. APT Package Configuration Files

APT uses configuration files and directories to control package management behavior.

Important locations include:

| Path | Purpose |
|---|---|
| `/etc/apt/` | Main APT configuration directory |
| `/etc/apt/sources.list` | Traditional repository list, if present |
| `/etc/apt/sources.list.d/` | Additional repository configuration |
| `/etc/apt/apt.conf.d/` | Additional APT configuration |
| `/var/lib/apt/lists/` | Downloaded repository package indexes |
| `/var/cache/apt/archives/` | Cached downloaded package files |
| `/var/lib/dpkg/` | DPKG package database and related information |
| `/var/log/apt/` | APT logs |
| `/var/log/dpkg.log` | DPKG activity log |

### Inspect APT Configuration

```bash
ls -lah /etc/apt/
```

### Inspect Repository Files

```bash
ls -lah /etc/apt/sources.list.d/
```

### Inspect Package Index Directory

```bash
ls -lah /var/lib/apt/lists/
```

### Important

Do not manually modify files under `/var/lib/dpkg/`.

These files are part of the package database managed by DPKG.

---

## 19. APT vs apt-get

Both `apt` and `apt-get` are APT-based command-line tools.

### apt

`apt` provides a user-friendly interface for common package management operations.

Example:

```bash
sudo apt install nginx
```

### apt-get

`apt-get` is an older, more specialized command-line interface often used in scripts and automation.

Example:

```bash
sudo apt-get install nginx
```

### Common Command Comparison

| Operation | apt | apt-get |
|---|---|---|
| Refresh package indexes | `apt update` | `apt-get update` |
| Upgrade packages | `apt upgrade` | `apt-get upgrade` |
| Install package | `apt install` | `apt-get install` |
| Remove package | `apt remove` | `apt-get remove` |
| Clean cache | `apt clean` | `apt-get clean` |
| Remove unused dependencies | `apt autoremove` | `apt-get autoremove` |

### Which One Should You Use?

For interactive administration:

```bash
sudo apt install nginx
```

For scripts, `apt-get` is often preferred because its command-line interface is designed to be more stable for automation.

Example:

```bash
sudo apt-get update
sudo apt-get install -y nginx
```

Always test package automation in a suitable environment before using it on production servers.

---

## 20. Package Installation in DevOps Automation

Package management is commonly used in server provisioning and configuration management.

### Example: Install Packages Using a Bash Script

Create a file:

```bash
nano install-tools.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "Updating package indexes..."

sudo apt-get update

echo "Installing required packages..."

sudo apt-get install -y \
    curl \
    wget \
    git \
    unzip

echo "Installation completed."
```

Check syntax:

```bash
bash -n install-tools.sh
```

Run:

```bash
bash install-tools.sh
```

### Why Use a Script?

A script can help:

- Standardize package installation.
- Reduce manual work.
- Prepare new servers.
- Support automated provisioning.
- Make setup steps repeatable.

### Important

A script running in an automated environment must have an appropriate privilege mechanism.

Do not assume an interactive password prompt will work inside every CI/CD pipeline.

---

## 21. Package Management Using Ansible

Ansible can use APT to manage packages across multiple Ubuntu servers.

Example playbook:

```yaml
---
- name: Install required packages
  hosts: ubuntu_servers
  become: true

  tasks:
    - name: Refresh package indexes and install packages
      ansible.builtin.apt:
        update_cache: true
        name:
          - curl
          - wget
          - git
        state: present
```

### Explanation

- `hosts`: Selects the target inventory group.
- `become`: Runs tasks with elevated privileges.
- `update_cache`: Refreshes package index information.
- `name`: Specifies packages to install.
- `state: present`: Ensures packages are installed.

### Why Use Ansible?

Instead of manually installing software on many EC2 instances, Ansible can manage packages consistently.

This is useful for:

- Initial server setup.
- Application dependencies.
- Monitoring agents.
- Security utilities.
- Standard server configuration.

---

# Part 2: Package Management Troubleshooting

## 22. Troubleshooting: apt update Fails

### Problem

You run:

```bash
sudo apt update
```

But it fails.

Possible messages include:

```text
Temporary failure resolving
```

or:

```text
Could not connect to repository
```

### Step 1: Check Internet Connectivity

```bash
ping -c 4 8.8.8.8
```

This tests ICMP connectivity to the destination.

A failed ping does not conclusively prove internet access is unavailable because ICMP may be blocked.

### Step 2: Check DNS Resolution

```bash
getent hosts archive.ubuntu.com
```

### Step 3: Check Routing

```bash
ip route
```

### Step 4: Check Repository Configuration

```bash
ls -lah /etc/apt/sources.list.d/
```

### Step 5: Check the Exact APT Error

```bash
sudo apt update
```

Read the repository URL and error message.

### Possible Causes

- DNS failure.
- No network connectivity.
- Incorrect repository URL.
- Unsupported Ubuntu release repository.
- Proxy configuration problem.
- Repository server unavailable.
- Firewall restriction.

### Important

Do not randomly replace repository URLs.

First identify the distribution release and the repository causing the problem.

---

## 23. Troubleshooting: Unable to Locate Package

### Problem

You run:

```bash
sudo apt install nginx
```

But receive:

```text
E: Unable to locate package nginx
```

### Step 1: Refresh Package Information

```bash
sudo apt update
```

### Step 2: Search for the Package

```bash
apt search nginx
```

### Step 3: Check Package Information

```bash
apt-cache policy nginx
```

### Step 4: Check Repository Configuration

```bash
cat /etc/apt/sources.list
```

Also inspect:

```bash
ls -lah /etc/apt/sources.list.d/
```

### Possible Causes

- Package indexes are outdated.
- Required repository is not enabled.
- Incorrect package name.
- Repository is unreachable.
- Repository configuration is incorrect.

### Recommended Fix

Fix the repository or package index issue before attempting the installation again.

---

## 24. Troubleshooting: Dependency Problems

### Problem

A package cannot be installed because dependencies are missing or incompatible.

Example:

```text
Unmet dependencies
```

### Step 1: Refresh Package Information

```bash
sudo apt update
```

### Step 2: Check Broken Package State

```bash
sudo apt-get check
```

This checks package dependency consistency.

### Step 3: Simulate Dependency Repair

```bash
sudo apt-get -s --fix-broken install
```

Review the proposed changes.

### Step 4: Apply Repair if Appropriate

```bash
sudo apt --fix-broken install
```

Review the packages APT proposes to install, upgrade, or remove before confirming.

### Step 5: Check DPKG Status

```bash
sudo dpkg --audit
```

This reports incomplete or inconsistent package states that DPKG can identify.

### Possible Causes

- Interrupted installation.
- Missing dependencies.
- Incompatible package versions.
- Repository mismatch.
- Incomplete DPKG configuration.

---

## 25. Troubleshooting: DPKG Was Interrupted

### Problem

You see an error similar to:

```text
dpkg was interrupted, you must manually run
'dpkg --configure -a'
```

This may happen when a package installation or upgrade is interrupted.

### Step 1: Check the Error

Read the full APT or DPKG error message.

### Step 2: Configure Unconfigured Packages

```bash
sudo dpkg --configure -a
```

This attempts to complete the configuration of unpacked but unconfigured packages.

### Step 3: Repair Dependencies if Required

```bash
sudo apt --fix-broken install
```

Review the proposed changes before confirming.

### Step 4: Check Package State

```bash
sudo dpkg --audit
```

### Important

Do not delete DPKG lock files to solve an interrupted installation.

First determine whether another package management process is running.

---

## 26. Troubleshooting: APT Lock Error

### Problem

You receive an error similar to:

```text
Could not get lock /var/lib/dpkg/lock-frontend
```

This generally means another process is holding the package management lock.

### Step 1: Identify Running Package Management Processes

```bash
ps aux | grep -E '[a]pt|[d]pkg'
```

### Step 2: Check Lock File Usage

If `fuser` is available:

```bash
sudo fuser -v /var/lib/dpkg/lock-frontend
```

Check the DPKG lock as well:

```bash
sudo fuser -v /var/lib/dpkg/lock
```

### Step 3: Identify the Process

Possible processes include:

- APT.
- DPKG.
- Automatic package updates.
- Ubuntu package management services.

### Step 4: Wait for an Active Package Operation

If a legitimate package operation is running, allow it to finish.

### Important

Do not delete lock files while package management processes are active.

Lock files are used to coordinate package management operations.

Removing them does not safely release a lock held by a running process.

Do not terminate package management processes unless you understand the operation and recovery impact.

---

## 27. Troubleshooting: Package Installation Is Stuck

### Problem

Package installation appears to stop progressing.

### Step 1: Check Package Management Processes

```bash
ps aux | grep -E '[a]pt|[d]pkg'
```

### Step 2: Check CPU and Memory

```bash
top
```

```bash
free -h
```

### Step 3: Review APT Logs

```bash
sudo tail -n 100 /var/log/apt/term.log
```

### Step 4: Review DPKG Logs

```bash
sudo tail -n 100 /var/log/dpkg.log
```

### Step 5: Check Disk Space

```bash
df -h
```

### Possible Causes

- Slow repository download.
- Network problem.
- Package configuration script waiting for input.
- Disk space issue.
- Another package management process.
- Package post-installation script taking time.

### Important

Do not immediately kill the process.

Identify what it is doing and whether it is waiting, downloading, or configuring packages.

---

## 28. Troubleshooting: Package Version Is Not Updating

### Problem

You run:

```bash
sudo apt upgrade
```

But the desired package version is not installed.

### Step 1: Check Installed Version

```bash
dpkg-query -W nginx
```

### Step 2: Check Available Versions

```bash
apt-cache policy nginx
```

### Step 3: Check Held Packages

```bash
apt-mark showhold
```

### Step 4: Check Upgradeable Packages

```bash
apt list --upgradable
```

### Step 5: Review Repository Configuration

Check which repositories provide the package.

### Possible Causes

- Package is held.
- Repository does not provide the newer version.
- Package version is pinned.
- Upgrade requires dependency changes.
- Installed version is already the latest available version.

### Important

Do not assume that running `apt upgrade` always installs the newest version available from every software vendor.

APT uses the repositories and package policies configured on the system.

---

## 29. Troubleshooting: Package Configuration Failure

### Problem

A package downloads and unpacks but fails during configuration.

### Step 1: Review the Full Error

```bash
sudo dpkg --configure -a
```

Read the error output carefully.

### Step 2: Check DPKG Logs

```bash
sudo tail -n 100 /var/log/dpkg.log
```

### Step 3: Check APT Terminal Logs

```bash
sudo tail -n 100 /var/log/apt/term.log
```

### Step 4: Check Related Service

If the package installs a service:

```bash
systemctl status <service-name>
```

### Step 5: Check Configuration and Dependencies

Investigate:

- Missing dependencies.
- Invalid configuration.
- File permissions.
- Insufficient disk space.
- Service startup errors.
- Package post-installation scripts.

Do not repeatedly reinstall the package without understanding the configuration failure.

---

# Part 3: Practical Package Management Labs

## 30. Lab 1 — Install and Verify Nginx

### Objective

Install a package using APT and verify its status.

### Step 1: Refresh Package Information

```bash
sudo apt update
```

### Step 2: Search for Nginx

```bash
apt search nginx
```

### Step 3: Inspect the Package

```bash
apt show nginx
```

### Step 4: Install Nginx

```bash
sudo apt install nginx
```

### Step 5: Verify Package Installation

```bash
dpkg -s nginx
```

### Step 6: Check Version

```bash
nginx -v
```

### Step 7: Check Service Status

```bash
systemctl status nginx
```

### Step 8: Test Local HTTP Response

```bash
curl -i http://localhost
```

### Learning Outcome

You should understand:

- Package search.
- Package inspection.
- Installation.
- Package verification.
- Service verification.
- Application testing.

---

## 31. Lab 2 — Inspect an Installed Package

### Objective

Learn how to investigate the files and metadata of an installed package.

### Step 1: Check Whether Nginx Is Installed

```bash
dpkg -l nginx
```

### Step 2: Display Package Information

```bash
dpkg -s nginx
```

### Step 3: List Package Files

```bash
dpkg -L nginx
```

### Step 4: Find the Package Owning a File

```bash
dpkg -S /usr/sbin/nginx
```

### Step 5: Check Available Version

```bash
apt-cache policy nginx
```

### Step 6: Review Installation History

```bash
sudo grep -i nginx /var/log/dpkg.log
```

### Learning Outcome

You should understand how to inspect an installed package without reinstalling it.

---

## 32. Lab 3 — Install a Local DEB Package

### Objective

Understand how to install a locally downloaded Debian package.

Use a trusted and suitable `.deb` package for your Ubuntu architecture and release.

### Step 1: Navigate to the Package Directory

```bash
cd ~/Downloads
```

### Step 2: Confirm the Package File

```bash
ls -lh *.deb
```

### Step 3: Inspect the Package Metadata

```bash
dpkg-deb -I package.deb
```

Replace `package.deb` with the actual filename.

### Step 4: Install Using APT

```bash
sudo apt install ./package.deb
```

### Step 5: Verify the Package

```bash
dpkg -l
```

Search for the installed package name.

### Alternative: Install Using DPKG

```bash
sudo dpkg -i package.deb
```

If dependencies are missing, investigate and resolve them using APT.

### Learning Outcome

You should understand:

- Local `.deb` packages.
- DPKG installation.
- APT dependency resolution.
- Package verification.

---

## 33. Lab 4 — Simulate Package Removal

### Objective

Learn how to review a package removal operation before applying it.

### Step 1: Check Whether Nginx Is Installed

```bash
dpkg -s nginx
```

### Step 2: Simulate Package Removal

```bash
sudo apt -s remove nginx
```

### Step 3: Review the Output

Check:

- Which package will be removed.
- Whether other packages are affected.
- Whether dependencies are affected.

### Step 4: Do Not Confirm an Actual Removal Unless Needed

This lab is intended to teach simulation and impact analysis.

### Learning Outcome

You should understand why package removal should be reviewed before execution.

---

## 34. Lab 5 — Investigate APT Logs

### Objective

Understand how to find package installation and upgrade history.

### Step 1: View APT History

```bash
sudo less /var/log/apt/history.log
```

### Step 2: View APT Terminal Output

```bash
sudo less /var/log/apt/term.log
```

### Step 3: View DPKG Activity

```bash
sudo less /var/log/dpkg.log
```

### Step 4: Search for Git

```bash
sudo grep -i git /var/log/dpkg.log
```

### Step 5: Display Recent Entries

```bash
sudo tail -n 50 /var/log/dpkg.log
```

### Learning Outcome

You should be able to investigate when software was installed, upgraded, or removed.

---

## 35. Lab 6 — Write a Package Installation Script

### Objective

Automate package installation using Bash.

### Step 1: Create a Script

```bash
nano install-devops-tools.sh
```

### Step 2: Add the Following Content

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

PACKAGES=(
    curl
    wget
    git
    unzip
    tree
)

echo "Updating package indexes..."

sudo apt-get update

echo "Installing DevOps tools..."

sudo apt-get install -y "${PACKAGES[@]}"

echo "Verifying installations..."

for package in "${PACKAGES[@]}"; do
    if dpkg-query -W -f='${Status}' "$package" 2>/dev/null | grep -q "install ok installed"; then
        echo "$package: installed"
    else
        echo "$package: installation not confirmed"
        exit 1
    fi
done

echo "Package installation completed."
```

### Step 3: Validate Syntax

```bash
bash -n install-devops-tools.sh
```

### Step 4: Execute the Script

```bash
bash install-devops-tools.sh
```

### Learning Outcome

You should understand:

- Bash arrays.
- Package installation automation.
- Exit status.
- Package verification.
- Using APT in scripts.

---

## 36. Lab 7 — Check Available Package Versions

### Objective

Understand how APT selects package versions.

### Step 1: Check Nginx Package Policy

```bash
apt-cache policy nginx
```

### Step 2: List Available Versions

```bash
apt list -a nginx
```

### Step 3: Check Installed Version

```bash
dpkg-query -W -f='${Version}\n' nginx
```

### Step 4: Check Holds

```bash
apt-mark showhold
```

### Step 5: Review Repository Sources

```bash
ls -lah /etc/apt/sources.list.d/
```

### Learning Outcome

You should understand how to investigate package version availability and selection.

---

# Part 4: Important Package Management Interview Questions

## 37. Basic Interview Questions

### Q1. What is package management in Linux?

Package management is the process of installing, updating, removing, and maintaining software packages on a Linux system.

### Q2. What is APT?

APT stands for Advanced Package Tool. It manages software packages and dependencies on Debian-based distributions.

### Q3. What is DPKG?

DPKG is the low-level Debian package manager used to install, inspect, and remove `.deb` packages.

### Q4. What is the difference between APT and DPKG?

APT provides repository-based package management and dependency resolution. DPKG performs lower-level operations on Debian package files and the installed package database.

### Q5. What is a `.deb` file?

A `.deb` file is a Debian software package.

### Q6. What is a package repository?

A package repository is a location that contains software packages and related metadata.

### Q7. What does `apt update` do?

It refreshes local package index information from configured repositories.

It does not upgrade installed packages.

### Q8. What does `apt upgrade` do?

It upgrades installed packages when the upgrades can be performed without removing installed packages.

### Q9. What is the purpose of `apt full-upgrade`?

It performs upgrades that may require installing or removing packages to satisfy dependency changes.

### Q10. What is the difference between `apt remove` and `apt purge`?

`remove` removes a package but generally retains its package-managed configuration files. `purge` also removes those configuration files.

---

## 38. Intermediate Interview Questions

### Q11. How do you install a package?

```bash
sudo apt install nginx
```

### Q12. How do you search for a package?

```bash
apt search nginx
```

### Q13. How do you list installed packages?

```bash
dpkg -l
```

### Q14. How do you check a package version?

```bash
dpkg-query -W nginx
```

### Q15. How do you find which package owns a file?

```bash
dpkg -S /usr/sbin/nginx
```

### Q16. How do you list files installed by a package?

```bash
dpkg -L nginx
```

### Q17. How do you install a local DEB package?

```bash
sudo apt install ./package.deb
```

### Q18. What happens when DPKG cannot find dependencies?

The package installation may remain incomplete. APT can be used to resolve dependencies from configured repositories.

### Q19. How do you check held packages?

```bash
apt-mark showhold
```

### Q20. How do you place a package on hold?

```bash
sudo apt-mark hold nginx
```

### Q21. How do you remove a package hold?

```bash
sudo apt-mark unhold nginx
```

### Q22. How do you check broken package dependencies?

```bash
sudo apt-get check
```

### Q23. How do you complete interrupted DPKG configuration?

```bash
sudo dpkg --configure -a
```

### Q24. How do you inspect package logs?

```bash
sudo less /var/log/apt/history.log
sudo less /var/log/dpkg.log
```

### Q25. How do you check whether a package is installed?

```bash
dpkg -s nginx
```

---

## 39. Scenario-Based Interview Questions

### Q26. `apt update` fails with a DNS error. What do you check?

I would check DNS resolution, network connectivity, routing, repository URLs, and proxy configuration.

### Q27. A package cannot be found. What do you investigate?

I would check whether package indexes are updated, whether the package name is correct, and whether the required repository is configured and reachable.

### Q28. APT reports an unmet dependency. What do you do?

I would inspect the package error, refresh package indexes, check package versions and repositories, run `apt-get check`, and simulate dependency repair before applying changes.

### Q29. DPKG reports that installation was interrupted. What do you do?

After checking that no package operation is running, I would review the error and run:

```bash
sudo dpkg --configure -a
```

Then I would verify package consistency.

### Q30. APT reports that the package manager lock is unavailable. What do you do?

I would identify the process holding the lock and allow legitimate package operations to finish. I would not delete lock files while a package operation is active.

### Q31. An application stopped working after a package upgrade. What do you investigate?

I would check the installed package version, application logs, service status, configuration compatibility, dependencies, and package upgrade history.

### Q32. How do you automate package installation across multiple Ubuntu servers?

I would use configuration management tools such as Ansible and the `ansible.builtin.apt` module.

### Q33. Why is it important to review package upgrades on production servers?

An upgrade may affect application compatibility, dependencies, service behavior, or require a reboot.

### Q34. How do you investigate when a package was upgraded?

I would inspect:

```bash
sudo less /var/log/apt/history.log
sudo less /var/log/dpkg.log
```

### Q35. How do you safely remove an application package?

I would identify the package, inspect dependencies, simulate removal, review the proposed changes, and then apply the approved removal procedure.

---

## 40. Important APT and DPKG Commands Reference

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package indexes |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt full-upgrade` | Upgrade packages with dependency changes |
| `sudo apt install nginx` | Install a package |
| `sudo apt remove nginx` | Remove a package |
| `sudo apt purge nginx` | Remove package and package-managed configuration |
| `sudo apt autoremove` | Remove unused automatic dependencies |
| `sudo apt clean` | Clear downloaded package cache |
| `sudo apt autoclean` | Remove obsolete cached package files |
| `apt search nginx` | Search packages |
| `apt show nginx` | Display package information |
| `apt-cache policy nginx` | Display package version policy |
| `apt-cache depends nginx` | Display package dependencies |
| `apt list --upgradable` | List upgradeable packages |
| `apt-mark showhold` | Show held packages |
| `sudo apt-mark hold nginx` | Hold a package |
| `sudo apt-mark unhold nginx` | Remove package hold |
| `dpkg -l` | List package information |
| `dpkg -s nginx` | Display installed package status |
| `dpkg -L nginx` | List package files |
| `dpkg -S /path/to/file` | Find the package owning a file |
| `sudo dpkg -i package.deb` | Install local DEB package |
| `sudo dpkg -r nginx` | Remove package |
| `sudo dpkg -P nginx` | Purge package |
| `sudo dpkg --configure -a` | Configure unpacked packages |
| `sudo dpkg --audit` | Check for incomplete package states |
| `sudo apt-get check` | Check dependency consistency |

---

## 41. Key Takeaways

- Package management helps install, update, and remove Linux software.
- APT is a high-level package manager used by Ubuntu and Debian-based systems.
- DPKG is the lower-level Debian package management tool.
- APT resolves dependencies using configured repositories.
- DPKG does not automatically resolve missing dependencies.
- `apt update` refreshes package indexes.
- `apt upgrade` upgrades installed packages.
- `apt full-upgrade` can install or remove packages to complete upgrades.
- `apt install` installs software.
- `apt remove` removes packages.
- `apt purge` removes packages and package-managed configuration files.
- `apt autoremove` removes unused automatic dependencies.
- `.deb` files contain Debian software packages.
- `apt install ./package.deb` can resolve dependencies.
- Package holds prevent normal upgrades of selected packages.
- APT and DPKG logs help investigate package operations.
- Package manager lock errors should be investigated before taking action.
- Package changes on production servers require impact assessment.
- APT can be automated using Bash and Ansible.

---

## 42. Next Topic

Next file:

**Software Repositories and Package Troubleshooting**

Topics will include:

- Ubuntu repository configuration.
- Repository components.
- Adding third-party repositories safely.
- Repository signing keys.
- GPG and package verification.
- Package version selection.
- Package pinning.
- APT preferences.
- Repository troubleshooting.
- Package dependency conflicts.
- Practical repository management labs.
