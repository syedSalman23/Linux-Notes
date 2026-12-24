
# Linux Kernel Security and System Hardening

## 1. Introduction

The Linux kernel is the core component of the Linux operating system.

It manages important system resources such as:

- CPU and memory.
- Processes.
- Device communication.
- Filesystems.
- Network communication.
- System calls.
- Hardware access.

Because the kernel manages these resources, kernel security is important for protecting the entire system.

Linux system hardening means applying secure configurations to reduce unnecessary access and security risks.

The goal is to make the operating system more secure without breaking required applications or services.

---

## 2. What Is Linux Kernel Security?

Kernel security focuses on protecting the Linux kernel from vulnerabilities, unauthorized access, and malicious activity.

Examples of kernel security controls include:

- Applying kernel security updates.
- Restricting access to kernel information.
- Enabling memory protection features.
- Restricting process tracing.
- Controlling kernel module loading.
- Using mandatory access control systems.
- Restricting dangerous system operations.

### Why Is Kernel Security Important?

A vulnerability in the kernel may allow an attacker to:

- Gain elevated privileges.
- Access protected system resources.
- Execute unauthorized code.
- Disrupt system operations.
- Escape certain application or container isolation boundaries.

Kernel security helps protect the foundation on which applications and services run.

---

## 3. What Is System Hardening?

System hardening is the process of reducing security risks by applying secure operating system configurations.

It includes:

- Removing unnecessary software.
- Disabling unused services.
- Restricting user privileges.
- Securing file permissions.
- Configuring firewalls.
- Applying security updates.
- Restricting network access.
- Enabling security mechanisms.
- Monitoring system activity.

### Example

Consider an Ubuntu EC2 instance running a web application.

A hardened server should:

1. Use supported operating system packages.
2. Apply security updates.
3. Restrict SSH access.
4. Use controlled sudo permissions.
5. Expose only required network ports.
6. Restrict application file permissions.
7. Use appropriate security profiles.
8. Monitor authentication and system logs.

Hardening should be based on the server's purpose and operational requirements.

---

## 4. Understand Kernel Space and User Space

Linux separates operating system execution into two important areas.

### Kernel Space

Kernel space is where the Linux kernel executes.

It has privileged access to hardware and system resources.

Examples of kernel responsibilities:

- Process scheduling.
- Memory management.
- Device management.
- Filesystem operations.
- Network stack operations.

### User Space

User space is where normal applications and processes execute.

Examples:

- Nginx.
- MySQL.
- Docker CLI.
- Jenkins.
- Python applications.
- Bash scripts.

Applications use system calls to request services from the kernel.

### Difference

| Kernel Space | User Space |
|---|---|
| Runs the kernel | Runs normal applications |
| Has privileged access | Has restricted access |
| Manages hardware and system resources | Uses operating system services |
| Kernel failures can affect the entire system | Application failures are often isolated to the application |

A kernel vulnerability can have a wider impact than a vulnerability in an ordinary user-space application.

---

## 5. Check the Running Linux Kernel

Administrators should know which kernel is running on a server.

### 5.1 Check Kernel Version

```bash
uname -r
```

Example output:

```text
6.x.x-generic
```

The exact version depends on the installed kernel.

### 5.2 Display System Information

```bash
uname -a
```

This displays kernel and system information.

### 5.3 List Installed Kernel Packages on Ubuntu

```bash
dpkg -l 'linux-image*'
```

This lists matching installed and available package records.

### 5.4 Check the Current Boot's Kernel Messages

```bash
sudo journalctl -k -b
```

This displays kernel messages from the current boot.

### Why These Commands Matter

They help administrators:

- Identify the running kernel.
- Review installed kernel packages.
- Investigate kernel warnings.
- Check whether a kernel update may be required.

---

## 6. Keep the Linux Kernel Updated

Kernel updates may contain:

- Security fixes.
- Bug fixes.
- Hardware support improvements.
- Stability improvements.
- Performance changes.

On Ubuntu, kernel packages are managed through APT.

### Step 1: Refresh Package Metadata

```bash
sudo apt update
```

### Step 2: Review Available Updates

```bash
apt list --upgradable
```

### Step 3: Review Kernel Package Information

```bash
apt-cache policy linux-image-generic
```

The package name may differ depending on the Ubuntu release and kernel configuration.

### Step 4: Review Proposed Changes

```bash
sudo apt upgrade
```

Review the proposed package changes before confirming.

### Step 5: Check the Running Kernel

```bash
uname -r
```

### Important

Installing a new kernel package does not usually replace the kernel currently running in memory.

A reboot is normally required to start using a newly installed kernel.

Do not reboot production systems without checking application availability, maintenance requirements, and recovery procedures.

---

## 7. Understand Linux Kernel Modules

A kernel module is code that can be loaded into the Linux kernel when required.

Modules provide functionality such as:

- Hardware drivers.
- Filesystem support.
- Network functionality.
- Virtualization support.
- Other kernel features.

### 7.1 List Loaded Kernel Modules

```bash
lsmod
```

This displays currently loaded kernel modules.

### 7.2 Search for a Module

```bash
lsmod | grep module_name
```

Replace `module_name` with the actual module name.

### 7.3 Get Module Information

```bash
modinfo module_name
```

This displays information about the selected kernel module when available.

### 7.4 Check Module Loading Information

```bash
modprobe -n -v module_name
```

This performs a dry-run style check of the module-loading operation.

It does not normally load the module.

### 7.5 Load a Kernel Module

```bash
sudo modprobe module_name
```

This requests the kernel to load the module and any required dependencies.

### 7.6 Remove a Kernel Module

```bash
sudo modprobe -r module_name
```

This requests removal of the module when it is not in use.

**Warning:** Do not unload kernel modules on a production server without understanding their purpose and dependencies.

Removing a required network, storage, or device driver can disrupt the system.

---

## 8. Disable Unnecessary Kernel Modules

Security hardening sometimes requires preventing unused kernel modules from loading.

For example, an organization may have a policy that certain filesystem or device modules must not be available on a server.

Before disabling any module:

1. Identify what the module does.
2. Check whether the hardware or application needs it.
3. Check whether the module is currently in use.
4. Review the organization's security policy.
5. Test the change in a non-production environment.

### Example: Create a Module Blacklist

A module blacklist file can be created under:

```text
/etc/modprobe.d/
```

Example:

```bash
sudo nano /etc/modprobe.d/blacklist-example.conf
```

Add:

```text
blacklist example_module
```

Replace `example_module` with an actual module name that has been approved for blocking.

### Important

A blacklist does not necessarily unload a module that is already loaded.

Some modules may also be built into the kernel or loaded early during boot.

Changes affecting early boot may require updating the initramfs and rebooting.

Do not use example module names as commands to disable real system functionality.

---

## 9. Understand sysctl

`sysctl` is used to view and modify kernel parameters at runtime.

Kernel parameters control different operating system behaviors.

Examples include:

- Network settings.
- Memory management.
- Process security.
- Kernel logging.
- Security restrictions.

### 9.1 Display All Available Kernel Parameters

```bash
sysctl -a
```

This displays a large number of available kernel parameters.

### 9.2 Check a Specific Parameter

```bash
sysctl kernel.randomize_va_space
```

### 9.3 Change a Parameter Temporarily

```bash
sudo sysctl -w kernel.randomize_va_space=2
```

This changes the parameter at runtime.

The change generally does not survive a reboot unless it is also saved in a persistent configuration file.

### 9.4 View Kernel Parameters Through procfs

Example:

```bash
cat /proc/sys/kernel/randomize_va_space
```

The `/proc/sys/` interface exposes many kernel parameters.

### Why sysctl Is Important

Administrators use sysctl to configure operating system behavior without rebuilding the kernel.

However, kernel parameter changes should be tested because they can affect application and system behavior.

---

## 10. Understand ASLR

ASLR stands for Address Space Layout Randomization.

ASLR makes memory addresses less predictable by randomizing locations used by processes.

This makes certain memory-corruption attacks more difficult.

### Check the ASLR Setting

```bash
sysctl kernel.randomize_va_space
```

A common interpretation is:

| Value | Meaning |
|---|---|
| 0 | ASLR disabled |
| 1 | Limited randomization |
| 2 | More extensive randomization |

The exact behavior depends on the kernel and architecture.

### Enable Full ASLR

On systems that support this setting:

```bash
sudo sysctl -w kernel.randomize_va_space=2
```

Check again:

```bash
sysctl kernel.randomize_va_space
```

ASLR is commonly enabled by default on modern Linux distributions.

Do not assume that changing this parameter is necessary on every server.

---

## 11. Restrict Access to Kernel Logs

Kernel messages can reveal system information.

Depending on the environment, unauthorized users may be able to learn details about:

- Hardware.
- Kernel modules.
- Drivers.
- System errors.
- Network activity.

Linux provides a parameter that restricts unprivileged access to kernel logs through `dmesg`.

### Check the Setting

```bash
sysctl kernel.dmesg_restrict
```

Common values:

| Value | Meaning |
|---|---|
| 0 | Kernel log access is less restricted |
| 1 | Restricts unprivileged access |

### Enable the Restriction

```bash
sudo sysctl -w kernel.dmesg_restrict=1
```

After applying the change, unprivileged users may no longer be able to read kernel messages using `dmesg`.

Administrators with the required privileges can still inspect logs.

---

## 12. Understand Kernel Pointer Restriction

Kernel pointers expose internal kernel memory addresses.

Restricting their visibility can make certain attack techniques more difficult.

Linux provides:

```text
kernel.kptr_restrict
```

### Check the Current Setting

```bash
sysctl kernel.kptr_restrict
```

Common values:

| Value | General Meaning |
|---|---|
| 0 | Kernel pointer visibility is less restricted |
| 1 | Restricts pointer exposure in common unprivileged contexts |
| 2 | Hides kernel pointers more broadly |

Behavior can depend on the kernel version and capabilities.

### Apply a Restrictive Setting

```bash
sudo sysctl -w kernel.kptr_restrict=2
```

Test this setting with required monitoring, debugging, and operational tools before applying it to production systems.

---

## 13. Understand ptrace Restrictions

`ptrace` is a Linux system call used to observe and control another process.

It is commonly used by:

- Debuggers.
- Tracing tools.
- Diagnostic applications.

However, unrestricted process tracing can create security risks.

The Yama Linux Security Module provides a parameter that can restrict ptrace behavior.

### Check ptrace Scope

```bash
sysctl kernel.yama.ptrace_scope
```

Common settings include:

| Value | General Meaning |
|---|---|
| 0 | Traditional ptrace access rules |
| 1 | Restricted ptrace access |
| 2 | Administrator-only ptrace access |
| 3 | No ptrace attachment allowed |

Availability and behavior depend on the kernel configuration.

### Enable a Common Restriction

```bash
sudo sysctl -w kernel.yama.ptrace_scope=1
```

This restricts process tracing compared with the traditional setting.

Debuggers and monitoring tools may need adjustment depending on the environment.

---

## 14. Make sysctl Settings Persistent

A runtime sysctl change is not necessarily permanent.

For persistent configuration, Linux commonly uses:

```text
/etc/sysctl.conf
/etc/sysctl.d/
```

A separate file under `/etc/sysctl.d/` helps keep administrator-managed settings organized.

### Step 1: Create a Configuration File

```bash
sudo nano /etc/sysctl.d/99-custom-hardening.conf
```

### Step 2: Add Approved Settings

Example:

```text
# Enable full address space layout randomization
kernel.randomize_va_space = 2

# Restrict unprivileged access to kernel logs
kernel.dmesg_restrict = 1

# Restrict kernel pointer exposure
kernel.kptr_restrict = 2

# Restrict process tracing where Yama is available
kernel.yama.ptrace_scope = 1
```

These are example hardening settings.

Check compatibility with the installed kernel and application requirements before using them.

### Step 3: Apply sysctl Configuration

```bash
sudo sysctl --system
```

This loads sysctl settings from the applicable configuration locations.

### Step 4: Verify Each Setting

```bash
sysctl kernel.randomize_va_space
sysctl kernel.dmesg_restrict
sysctl kernel.kptr_restrict
sysctl kernel.yama.ptrace_scope
```

Review command output for unsupported parameters or configuration errors.

---

## 15. Understand AppArmor

AppArmor stands for Application Armor.

It is a Linux security system that uses Mandatory Access Control (MAC).

AppArmor restricts what applications can access and what actions they can perform.

For example, an application profile may restrict:

- Files and directories the application can access.
- Network-related operations.
- Capabilities.
- Executable files.
- Other system resources.

AppArmor is commonly used on Ubuntu.

### 15.1 Check AppArmor Status

```bash
sudo aa-status
```

This displays the current AppArmor status and loaded profiles.

### 15.2 Check the AppArmor Service

```bash
sudo systemctl status apparmor
```

### 15.3 Understand AppArmor Modes

AppArmor profiles commonly operate in two modes.

| Mode | Purpose |
|---|---|
| Enforce | Applies the profile restrictions |
| Complain | Reports policy violations without enforcing those restrictions |

### 15.4 Display AppArmor Profiles

```bash
sudo aa-status
```

The output shows information about loaded profiles and their modes.

### Why AppArmor Is Useful

Suppose Nginx is compromised.

Without application restrictions, the compromised process may have access to resources allowed by its Linux user and other system controls.

An AppArmor profile can further restrict the files and operations available to that process.

### Important

Do not disable AppArmor simply because an application is reporting access errors.

Investigate the relevant logs and profile configuration first.

---

## 16. Understand Secure Boot

Secure Boot is a UEFI firmware security feature.

It helps verify that trusted boot components are used during the boot process.

Its purpose is to make unauthorized modifications to the boot chain more difficult.

### Basic Boot Security Flow

```text
UEFI Firmware
      |
      v
Bootloader Verification
      |
      v
Kernel Verification
      |
      v
Linux Operating System
```

The exact verification chain depends on the system configuration.

### Check Secure Boot Status

On supported UEFI systems, the `mokutil` utility can be used.

```bash
mokutil --sb-state
```

Possible output may indicate:

```text
SecureBoot enabled
```

or:

```text
SecureBoot disabled
```

### Important

Secure Boot availability depends on:

- UEFI firmware.
- Hardware and firmware configuration.
- Bootloader configuration.
- Kernel signing and validation support.

Virtual machines and cloud instances may expose different Secure Boot capabilities.

Do not assume Secure Boot is available on every Linux server.

---

## 17. Secure Temporary Filesystems

Temporary directories are commonly used by applications and system services.

Examples:

```text
/tmp
/var/tmp
/dev/shm
```

These locations may contain temporary application data.

Dedicated mount points can use additional filesystem security options.

### Common Mount Options

| Option | Purpose |
|---|---|
| `nodev` | Prevents device files on the mount from being treated as devices |
| `nosuid` | Ignores SUID and SGID bits on the mount |
| `noexec` | Prevents direct execution of files from the mount |

### 17.1 Inspect Filesystem Mount Options

```bash
findmnt -no TARGET,OPTIONS
```

Check a particular path:

```bash
findmnt -no TARGET,OPTIONS /tmp
```

### 17.2 Understand Why These Options Matter

**nodev**

Prevents device files on that filesystem from being interpreted as device nodes.

**nosuid**

Prevents SUID and SGID bits from providing their usual privilege behavior on that mount.

**noexec**

Prevents direct execution of files from that mount.

### Important

These options can break legitimate applications.

For example, an application may need to execute a temporary helper program.

Do not apply these options blindly to `/tmp`, `/var/tmp`, or `/dev/shm`.

First check:

- Whether the path is a separate mount.
- Which applications use it.
- Whether the application requires execution.
- Whether the server follows an approved security baseline.

---

## 18. Restrict Core Dump Exposure

A core dump is a file containing process memory information captured after certain process failures.

Core dumps can help troubleshoot application crashes.

However, they may contain sensitive information such as:

- Application data.
- Authentication tokens.
- Credentials held in memory.
- Internal application state.

### Check Core Dump Limit

```bash
ulimit -c
```

A value of `0` generally means core dumps are disabled for the current shell's process limit.

### Understand Core Dump Configuration

Linux may use systemd-coredump to manage core dump collection on supported distributions.

Check its configuration when available:

```bash
systemctl status systemd-coredump
```

The coredump handler may not appear as a continuously running service.

### Security Considerations

Organizations should define:

- Whether core dumps are needed.
- Where they are stored.
- Who can access them.
- How long they are retained.
- Whether sensitive data may be exposed.

Disabling core dumps can reduce information exposure but may also make troubleshooting more difficult.

---

## 19. Restrict Unnecessary Services

Every running network service can introduce additional exposure.

Review running services:

```bash
systemctl list-units --type=service --state=running
```

Review enabled services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Check listening ports:

```bash
sudo ss -tulnp
```

For each service, investigate:

1. What does it do?
2. Is it required?
3. Does it need network access?
4. Which user runs it?
5. Is it up to date?
6. Is it configured securely?

### Important

Do not disable services simply because you do not recognize their names.

Operating system components and applications may depend on them.

Disable only services that have been confirmed unnecessary.

---

## 20. Linux Security Benchmarks

Security benchmarks provide recommendations for configuring operating systems and applications securely.

Examples include:

### CIS Benchmarks

CIS Benchmarks provide security configuration guidance for operating systems, cloud platforms, containers, and other technologies.

Official resource:

https://www.cisecurity.org/cis-benchmarks

### DISA STIG

Security Technical Implementation Guides (STIGs) provide security configuration requirements used in certain government and regulated environments.

Official resource:

https://public.cyber.mil/stigs/

### Why Are Benchmarks Useful?

They help organizations:

- Standardize server configurations.
- Identify insecure settings.
- Establish security requirements.
- Perform compliance assessments.
- Document hardening activities.

### Important

Do not apply every benchmark recommendation blindly.

Some settings may be unsuitable for a particular workload.

Test the security baseline in a non-production environment and document approved exceptions.

---

## 21. Security Hardening in AWS EC2

Linux kernel and operating system hardening is important for cloud servers.

Example security controls:

| Area | Recommended Practice |
|---|---|
| Operating system | Use supported Ubuntu releases |
| Kernel | Apply approved security updates |
| SSH | Restrict remote access |
| Users | Use controlled sudo permissions |
| Firewall | Expose only required ports |
| AppArmor | Use appropriate application profiles |
| Services | Disable confirmed unnecessary services |
| Logs | Monitor authentication and system events |
| Storage | Use appropriate file permissions |
| Recovery | Maintain tested backups and recovery access |

### AWS-Specific Considerations

- Restrict SSH through Security Groups.
- Use IAM roles rather than storing AWS access keys on servers when appropriate.
- Use Systems Manager for supported administrative workflows.
- Encrypt sensitive storage where required.
- Monitor AWS activity using appropriate AWS security services.
- Maintain an approved patching process.

Security should cover both the cloud infrastructure and the Linux operating system.

---

## 22. Kernel and System Hardening in Docker

Docker containers share the host's Linux kernel.

This means that container security depends partly on the security of the host kernel.

Important container security controls include:

- Use trusted container images.
- Avoid unnecessary privileged containers.
- Avoid mounting the Docker socket into untrusted containers.
- Drop unnecessary Linux capabilities.
- Use seccomp where appropriate.
- Use AppArmor or SELinux where supported.
- Apply container resource limits.
- Keep the host kernel updated.
- Scan container images for vulnerabilities.

### Important

A container is not a separate physical server with its own independent kernel.

A serious host kernel vulnerability can affect workloads running on that host.

Protecting the host operating system is therefore important for container security.

---

## 23. Practical Lab: Inspect Kernel Security Settings

Perform the following checks on Ubuntu.

Most commands are read-only.

### Step 1: Check Kernel Version

```bash
uname -r
```

### Step 2: Check ASLR

```bash
sysctl kernel.randomize_va_space
```

### Step 3: Check Kernel Log Restrictions

```bash
sysctl kernel.dmesg_restrict
```

### Step 4: Check Kernel Pointer Restrictions

```bash
sysctl kernel.kptr_restrict
```

### Step 5: Check ptrace Restrictions

```bash
sysctl kernel.yama.ptrace_scope
```

The parameter may not exist on every kernel configuration.

### Step 6: Check Loaded Kernel Modules

```bash
lsmod
```

### Step 7: Check AppArmor

```bash
sudo aa-status
```

### Step 8: Check Secure Boot

```bash
mokutil --sb-state
```

The `mokutil` command may not be installed, and Secure Boot status may not be available in every environment.

### Step 9: Check Temporary Filesystem Options

```bash
findmnt -no TARGET,OPTIONS /tmp
```

### Step 10: Check Core Dump Limit

```bash
ulimit -c
```

### Step 11: Check Listening Services

```bash
sudo ss -tulnp
```

### Step 12: Check Failed Services

```bash
systemctl --failed
```

### Lab Questions

1. Which kernel version is running?
2. Is ASLR enabled?
3. Is unprivileged kernel log access restricted?
4. What is the current ptrace scope?
5. Which kernel modules are loaded?
6. Is AppArmor active?
7. Is Secure Boot enabled?
8. Which mount options are used for `/tmp`?
9. What is the current core dump limit?
10. Which services are listening for network connections?

Do not change kernel parameters, unload modules, modify mount options, or disable security mechanisms during this inspection exercise.

---

## 24. Best Practices for Linux Kernel Security and System Hardening

Follow these practices:

- Keep the operating system and kernel updated.
- Use supported Linux distributions.
- Restrict unnecessary administrative access.
- Review loaded kernel modules.
- Avoid disabling modules without understanding dependencies.
- Use appropriate sysctl security parameters.
- Keep ASLR enabled where supported.
- Restrict access to sensitive kernel information.
- Use AppArmor or another suitable mandatory access control system.
- Enable Secure Boot where supported and required.
- Protect temporary filesystems.
- Control access to core dumps.
- Disable only services confirmed to be unnecessary.
- Use recognized security benchmarks.
- Test hardening changes before production deployment.
- Document exceptions and operational dependencies.
- Monitor the system after applying changes.

---

## 25. Interview Questions

**1. What is the Linux kernel?**

The Linux kernel is the core part of the operating system that manages hardware, processes, memory, filesystems, and networking.

**2. What is kernel space?**

Kernel space is the privileged execution area where the Linux kernel operates.

**3. What is user space?**

User space is where normal applications and user processes execute with restricted privileges.

**4. What is a kernel module?**

A kernel module is code that can be loaded into the Linux kernel to provide additional functionality.

**5. How do you list loaded kernel modules?**

```bash
lsmod
```

**6. What is sysctl?**

sysctl is a command used to inspect and modify kernel parameters.

**7. What is ASLR?**

ASLR stands for Address Space Layout Randomization. It makes memory locations less predictable to make certain attacks more difficult.

**8. What is ptrace?**

ptrace is a Linux mechanism that allows one process to observe and control another process, commonly used by debugging tools.

**9. What is AppArmor?**

AppArmor is a Linux security mechanism that restricts application access using security profiles.

**10. What is Secure Boot?**

Secure Boot is a UEFI feature that helps verify trusted components in the boot process.

**11. What does the `nosuid` mount option do?**

It prevents SUID and SGID bits from providing their usual privilege behavior on that mounted filesystem.

**12. What does the `noexec` mount option do?**

It prevents direct execution of files from that mounted filesystem.

**13. Why should kernel updates be applied?**

Kernel updates include security fixes and other improvements that help protect the operating system.

**14. What is system hardening?**

System hardening reduces security risks by applying secure configurations and removing unnecessary exposure.

**15. Why is kernel security important for Docker?**

Docker containers share the host kernel, so host kernel vulnerabilities can affect container workloads.

---

## 26. Key Takeaways

- The Linux kernel manages core operating system resources.
- Kernel security protects the foundation of the operating system.
- System hardening reduces unnecessary security exposure.
- `uname -r` displays the running kernel version.
- `lsmod` lists loaded kernel modules.
- `modinfo` displays kernel module information.
- `sysctl` manages kernel parameters.
- ASLR makes memory locations less predictable.
- Kernel log and pointer restrictions reduce information exposure.
- ptrace restrictions can limit process inspection.
- AppArmor applies mandatory access controls to applications.
- Secure Boot helps protect the boot process.
- Filesystem mount options can provide additional security.
- Kernel updates should be tested and applied through an approved process.
- Docker security depends partly on host kernel security.
