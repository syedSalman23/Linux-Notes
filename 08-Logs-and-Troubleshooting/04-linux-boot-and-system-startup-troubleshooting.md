
# Linux Boot and System Startup Troubleshooting

## 1. Introduction

Linux boot troubleshooting is the process of investigating problems that prevent a Linux system from starting correctly.

Common problems include:

- Linux server does not boot.
- Server gets stuck during startup.
- System enters emergency mode.
- A service fails during boot.
- Filesystem mounting fails.
- SSH is unavailable after reboot.
- Server becomes unreachable after startup.

As a DevOps Engineer, understanding the Linux boot process helps you troubleshoot server availability problems.

## 2. Linux Boot Process Overview

A typical Linux boot process follows these stages:

```text
1. BIOS / UEFI
       |
       v
2. Bootloader (GRUB)
       |
       v
3. Linux Kernel
       |
       v
4. initramfs
       |
       v
5. systemd (PID 1)
       |
       v
6. System Services
       |
       v
7. Login / Application Ready
```

### 2.1 BIOS / UEFI

BIOS or UEFI initializes hardware and starts the boot process.

### 2.2 GRUB

GRUB is a bootloader that loads the Linux kernel and initial RAM filesystem.

### 2.3 Linux Kernel

The kernel initializes hardware, memory management, device drivers, and core operating system functionality.

### 2.4 initramfs

initramfs provides the temporary filesystem and tools needed during early boot.

It helps the kernel access the real root filesystem.

### 2.5 systemd

systemd is commonly the first userspace process and normally runs as PID 1.

It starts services and manages system startup.

### 2.6 System Services

Services such as SSH, networking, and application services start according to their dependencies and configuration.

## 3. Check Linux Boot Information

### 3.1 Check System Uptime

```bash
uptime
```

Displays how long the system has been running.

### 3.2 Check Last Boot Time

```bash
who -b
```

Displays the last recorded system boot time.

### 3.3 Check Current Boot ID

```bash
cat /proc/sys/kernel/random/boot_id
```

Displays a unique identifier for the current boot.

### 3.4 Check Kernel Version

```bash
uname -r
```

Displays the running Linux kernel version.

### 3.5 Check Kernel Information

```bash
uname -a
```

Displays general kernel and system information.

## 4. Check Boot Logs

Boot logs help identify problems that occurred during system startup.

### 4.1 View Current Boot Logs

```bash
sudo journalctl -b
```

Displays journal entries from the current boot.

### 4.2 View Previous Boot Logs

```bash
sudo journalctl -b -1
```

Displays journal entries from the previous boot, if retained.

### 4.3 View Boot Errors

```bash
sudo journalctl -b -p err
```

Displays error and more severe priority entries from the current boot.

### 4.4 View Kernel Boot Messages

```bash
sudo dmesg
```

Displays kernel messages.

### 4.5 Display Recent Kernel Messages

```bash
sudo dmesg | tail -n 50
```

Displays the latest 50 kernel messages.

### 4.6 Check Failed Services

```bash
systemctl --failed
```

Lists systemd units in a failed state.

This is one of the first commands to use when investigating startup problems.

## 5. Check systemd Startup Status

systemd manages services and system startup.

### 5.1 Check Default Target

```bash
systemctl get-default
```

Displays the default systemd target.

Common targets:

| Target | Purpose |
|---|---|
| `multi-user.target` | Multi-user system without graphical login |
| `graphical.target` | Multi-user system with graphical login |
| `rescue.target` | Rescue environment |
| `emergency.target` | Minimal emergency environment |

### 5.2 Check Current System State

```bash
systemctl is-system-running
```

Possible results include:

- `running`
- `degraded`
- `maintenance`
- `starting`
- `stopping`

A `degraded` state means one or more units have failed. It does not automatically mean the entire server is unusable.

### 5.3 List Failed Units

```bash
systemctl --failed
```

### 5.4 Check a Specific Service

```bash
systemctl status SERVICE_NAME
```

Example:

```bash
sudo systemctl status ssh
```

### 5.5 View Service Startup Logs

```bash
sudo journalctl -u SERVICE_NAME -b
```

This displays service logs from the current boot.

## 6. Troubleshoot Slow Boot

A slow boot can be caused by services, device initialization, network waits, or filesystem problems.

### 6.1 Check Overall Boot Time

```bash
systemd-analyze
```

Displays the time spent in kernel initialization and userspace startup.

### 6.2 Identify Slow Services

```bash
systemd-analyze blame
```

Lists systemd units ordered by their recorded startup time.

Important:

A service taking a long time does not automatically mean it delayed the entire boot. Some services start in parallel.

### 6.3 View Critical Startup Chain

```bash
systemd-analyze critical-chain
```

Displays the dependency chain affecting a target's startup timing.

### 6.4 Generate a Boot Timeline

```bash
systemd-analyze plot > boot.svg
```

This generates an SVG boot timeline in the current directory.

You can open the SVG file using a suitable image or browser viewer.

## 7. Troubleshoot Failed Services During Boot

A service may fail during startup because of:

- Invalid configuration.
- Missing dependencies.
- Permission problems.
- Missing files.
- Port conflicts.
- Incorrect environment variables.
- Application errors.

### Step 1: Identify Failed Units

```bash
systemctl --failed
```

### Step 2: Check the Service

```bash
sudo systemctl status nginx
```

### Step 3: Inspect Startup Logs

```bash
sudo journalctl -u nginx -b -n 100
```

### Step 4: Validate Configuration

For Nginx:

```bash
sudo nginx -t
```

### Step 5: Investigate the Actual Cause

Do not restart or disable a failed service without understanding its role and the reason for failure.

## 8. Troubleshoot Emergency Mode

Emergency mode is a minimal recovery environment used when Linux cannot complete normal startup.

Possible causes include:

- Incorrect `/etc/fstab` entries.
- Filesystem problems.
- Missing required storage devices.
- Root filesystem problems.
- Incorrect boot configuration.

### 8.1 What Is Emergency Mode?

Emergency mode provides a minimal environment for system recovery.

It generally starts fewer services than rescue mode.

### 8.2 Inspect the Failure

If you can access the emergency shell:

```bash
journalctl -xb
```

This displays boot logs with additional explanatory output.

Look for messages related to:

- Failed mounts.
- Missing devices.
- Filesystem errors.
- Failed systemd units.

### 8.3 Check Failed Units

```bash
systemctl --failed
```

### 8.4 Inspect Filesystem Mount Configuration

```bash
cat /etc/fstab
```

Look for incorrect device identifiers, mount points, or options.

### 8.5 Check Block Devices

```bash
lsblk -f
```

This displays block devices, filesystem types, UUIDs, and mount points.

### Important

Do not edit `/etc/fstab` blindly.

Incorrect mount configuration can prevent normal startup.

Before changing it:

1. Identify the failing mount.
2. Verify the device and UUID.
3. Check whether the filesystem is available.
4. Back up the configuration.
5. Make a controlled correction.
6. Test the configuration.

## 9. Troubleshoot `/etc/fstab` Problems

`/etc/fstab` defines filesystems that Linux should mount.

An incorrect entry can cause startup delays or boot problems.

### 9.1 Display fstab

```bash
cat /etc/fstab
```

### 9.2 Check Device UUIDs

```bash
sudo blkid
```

### 9.3 Check Filesystem Devices

```bash
lsblk -f
```

### 9.4 Test Mount Configuration

```bash
sudo mount -a
```

This attempts to mount applicable filesystems defined in `/etc/fstab` that are not already mounted.

Important:

Run this only after reviewing the configuration. It can mount filesystems and expose configuration mistakes.

Do not use it blindly on production servers.

### 9.5 Back Up fstab Before Editing

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

### 9.6 Edit fstab

```bash
sudo nano /etc/fstab
```

Make only the required correction.

### 9.7 Verify Mounts

```bash
findmnt --verify
```

This checks the fstab configuration for issues.

It does not prove that every device will be available during the next boot.

## 10. Troubleshoot SSH Unavailable After Reboot

Sometimes a Linux server boots successfully but SSH is unavailable.

Possible causes:

- SSH service failed.
- SSH is not enabled.
- Firewall rules block port 22.
- Network interface is unavailable.
- Incorrect Security Group rules.
- Incorrect routing.
- SSH configuration problem.

### Step 1: Check SSH Status

```bash
sudo systemctl status ssh
```

### Step 2: Check Whether SSH Is Enabled

```bash
sudo systemctl is-enabled ssh
```

### Step 3: Check Port 22

```bash
sudo ss -tulnp | grep ':22'
```

### Step 4: Check Authentication and Service Logs

```bash
sudo journalctl -u ssh -b
```

### Step 5: Check Network Configuration

```bash
ip addr
```

```bash
ip route
```

### Step 6: Check Firewall

```bash
sudo ufw status verbose
```

For AWS EC2, also investigate:

- Security Group inbound rules.
- Network ACL rules.
- Subnet route table.
- Instance status checks.
- Systems Manager access, if configured.

Do not assume the SSH service is the root cause just because remote access is unavailable.

## 11. Troubleshoot Linux Boot in AWS EC2

An EC2 instance can become unreachable even when the underlying virtual machine is running.

Possible reasons include:

- Operating system boot failure.
- Incorrect filesystem configuration.
- Full root filesystem.
- Failed network initialization.
- SSH service failure.
- Security Group restrictions.
- Network routing problems.

### 11.1 Check EC2 Instance Status

In the AWS EC2 console, review:

- Instance state.
- System status checks.
- Instance status checks.
- Attached EBS volumes.

### 11.2 Understand EC2 Status Checks

System status checks investigate the AWS infrastructure supporting the instance.

Instance status checks investigate problems related to the instance itself, including operating system or network configuration issues.

### 11.3 Check EC2 System Logs

Where supported, inspect the instance's system log output through the EC2 console or AWS CLI.

### 11.4 Use EC2 Serial Console

The EC2 Serial Console can help investigate boot and operating system problems on supported instance types and configurations.

It requires the appropriate AWS account permissions and instance support.

### 11.5 Use AWS Systems Manager

If the instance is configured for Systems Manager and is online, Session Manager may provide access without requiring SSH.

### 11.6 Recovery Through an EBS Volume

For certain boot problems, an administrator may need to:

1. Stop the affected instance when appropriate.
2. Detach its root EBS volume.
3. Attach the volume to a recovery instance.
4. Inspect and repair the filesystem or configuration.
5. Reattach the volume to the original instance.
6. Start the instance and verify recovery.

This is an advanced recovery procedure. Follow AWS guidance and take an appropriate EBS snapshot before making changes.

## 12. Important Troubleshooting Scenarios

### Scenario 1: Linux Enters Emergency Mode

Investigate:

```bash
journalctl -xb
```

```bash
systemctl --failed
```

```bash
cat /etc/fstab
```

```bash
lsblk -f
```

Possible causes:

- Incorrect mount configuration.
- Missing storage device.
- Filesystem problem.

### Scenario 2: Server Boots Slowly

Run:

```bash
systemd-analyze
```

```bash
systemd-analyze blame
```

```bash
systemd-analyze critical-chain
```

Investigate services and dependencies that affect startup.

### Scenario 3: A Service Fails After Reboot

Run:

```bash
systemctl --failed
```

```bash
sudo systemctl status SERVICE_NAME
```

```bash
sudo journalctl -u SERVICE_NAME -b
```

Investigate service configuration and startup dependencies.

### Scenario 4: SSH Is Not Available After Reboot

Investigate:

```bash
sudo systemctl status ssh
```

```bash
sudo ss -tulnp | grep ':22'
```

```bash
ip addr
```

Also inspect firewall rules and AWS network configuration.

### Scenario 5: Root Filesystem Cannot Be Mounted

Investigate:

- Kernel boot messages.
- initramfs messages.
- Root filesystem device.
- Filesystem UUID.
- Storage device availability.
- Filesystem integrity.

Root filesystem recovery may require booting into a rescue environment or using a separate recovery system.

Do not run filesystem repair commands against a mounted filesystem without understanding the filesystem-specific requirements.

## 13. Practical Exercises

### Exercise 1: Check Boot Information

Run:

```bash
uptime
who -b
uname -r
```

Tasks:

1. Check system uptime.
2. Identify the last recorded boot time.
3. Identify the running kernel version.

### Exercise 2: Inspect Boot Logs

Run:

```bash
sudo journalctl -b -n 50
```

Then:

```bash
sudo journalctl -b -p err
```

Tasks:

1. Review recent boot messages.
2. Identify error-level messages.
3. Understand which service or component generated them.

### Exercise 3: Identify Failed Services

Run:

```bash
systemctl --failed
```

Tasks:

1. Check whether any units have failed.
2. Identify the failed unit.
3. Inspect its status.
4. Read its journal logs.

### Exercise 4: Analyze Boot Performance

Run:

```bash
systemd-analyze
```

Then:

```bash
systemd-analyze blame
```

Tasks:

1. Check overall boot timing.
2. Identify services with long startup durations.
3. Review the critical startup chain.

### Exercise 5: Inspect fstab

Run:

```bash
cat /etc/fstab
```

Then:

```bash
lsblk -f
```

Tasks:

1. Identify configured mount points.
2. Compare device UUIDs.
3. Understand the relationship between fstab entries and block devices.

Do not modify the production system's fstab as part of this exercise.

## 14. Interview Questions and Answers

### Q1. What are the stages of the Linux boot process?

BIOS/UEFI, bootloader, Linux kernel, initramfs, systemd, and system services.

### Q2. What is GRUB?

GRUB is a bootloader that loads the Linux kernel and initial RAM filesystem.

### Q3. What is initramfs?

initramfs is a temporary initial filesystem used during early Linux boot to provide tools and drivers needed to access the real root filesystem.

### Q4. What is systemd?

systemd is a system and service manager that commonly runs as PID 1 and manages Linux startup and services.

### Q5. How do you check failed services?

```bash
systemctl --failed
```

### Q6. How do you check boot logs?

```bash
sudo journalctl -b
```

### Q7. How do you check previous boot logs?

```bash
sudo journalctl -b -1
```

This requires the previous boot's journal entries to be retained.

### Q8. How do you investigate slow boot?

Use:

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

### Q9. What is emergency mode?

Emergency mode is a minimal recovery environment used when Linux cannot complete normal startup.

### Q10. Why can an incorrect fstab entry cause boot problems?

Linux may attempt to mount a required filesystem during startup. If the device or mount configuration is incorrect, the mount operation may fail and affect boot.

### Q11. How do you troubleshoot SSH unavailable after reboot?

Check SSH service status, listening ports, network configuration, firewall rules, authentication logs, and cloud network settings.

### Q12. What is the difference between rescue mode and emergency mode?

Rescue mode provides a more complete recovery environment with more services available. Emergency mode provides a more minimal environment for troubleshooting.

## 15. Important Commands Reference

| Command | Purpose |
|---|---|
| `uptime` | Check system uptime |
| `who -b` | Check last recorded boot time |
| `uname -r` | Check kernel version |
| `journalctl -b` | View current boot logs |
| `journalctl -b -1` | View previous boot logs |
| `journalctl -b -p err` | View boot errors |
| `dmesg` | View kernel messages |
| `systemctl --failed` | Identify failed units |
| `systemctl get-default` | Check default systemd target |
| `systemctl is-system-running` | Check systemd state |
| `systemd-analyze` | Analyze boot timing |
| `systemd-analyze blame` | List unit startup durations |
| `systemd-analyze critical-chain` | Inspect critical startup chain |
| `cat /etc/fstab` | Inspect filesystem mount configuration |
| `lsblk -f` | Inspect block devices and filesystems |
| `blkid` | Display filesystem UUIDs and attributes |
| `mount -a` | Attempt to mount applicable fstab entries |
| `findmnt --verify` | Check fstab configuration |
| `ip addr` | Inspect network interfaces |
| `ip route` | Inspect routing table |

## 16. Key Takeaways

- Linux boot involves BIOS/UEFI, GRUB, kernel, initramfs, systemd, and services.
- `journalctl -b` is useful for boot troubleshooting.
- `systemctl --failed` identifies failed systemd units.
- `systemd-analyze` helps investigate slow boot.
- Incorrect fstab entries can affect startup.
- Emergency mode provides a minimal recovery environment.
- SSH can fail even when the operating system has booted successfully.
- AWS EC2 recovery may require console access, Systems Manager, or EBS recovery procedures.
- Always investigate logs and configuration before applying recovery changes.
