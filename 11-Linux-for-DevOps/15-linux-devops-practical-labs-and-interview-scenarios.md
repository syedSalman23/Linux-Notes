
# Linux DevOps Practical Labs and Interview Scenarios

## 1. Introduction

Linux is one of the most important operating systems used in DevOps environments.

DevOps engineers use Linux to:

- Manage cloud servers.
- Deploy applications.
- Troubleshoot production issues.
- Configure networking.
- Manage users and permissions.
- Monitor CPU, memory, and disk usage.
- Automate administrative tasks.
- Run Docker containers.
- Manage CI/CD tools.
- Operate Kubernetes worker nodes.
- Analyze application and system logs.

This document brings together practical Linux exercises and real-world troubleshooting scenarios.

The goal is to develop a systematic approach to Linux administration and production troubleshooting.

---

## 2. Linux DevOps Troubleshooting Methodology

A DevOps engineer should not immediately change system configuration when an issue occurs.

First collect evidence, understand the problem, and identify the affected component.

### Recommended Troubleshooting Process

```text
Problem Reported
       |
Understand the Symptoms
       |
Collect System Information
       |
Check Logs and Metrics
       |
Identify the Affected Component
       |
Investigate Possible Causes
       |
Confirm the Root Cause
       |
Apply a Controlled Fix
       |
Verify Application Health
       |
Document the Incident
```

### Step 1: Understand the Problem

Ask:

- What is failing?
- When did the issue start?
- Is the problem affecting one application or the whole server?
- Was there a recent deployment or configuration change?
- Is the issue intermittent or continuous?
- Is there an error message?

### Step 2: Check System Health

```bash
uptime
free -h
df -h
top
```

These commands provide an initial view of:

- System load.
- Memory availability.
- Disk usage.
- Running processes.

### Step 3: Check Services

```bash
systemctl --failed
```

Check a specific service:

```bash
systemctl status nginx
```

Replace `nginx` with the actual service name.

### Step 4: Check Logs

```bash
journalctl -p err -b
```

Check logs for a specific service:

```bash
journalctl -u nginx
```

Follow service logs:

```bash
journalctl -u nginx -f
```

### Step 5: Check Network Connectivity

```bash
ip addr show
ip route
ss -lntup
```

Test an application:

```bash
curl -i http://localhost:8080
```

### Step 6: Apply a Controlled Fix

Only make changes after understanding the likely cause and the impact.

### Step 7: Verify the Fix

Check:

- Application response.
- Service status.
- Logs.
- Resource usage.
- Network connectivity.

### Important Principle

Do not assume that an error message identifies the root cause.

For example, `Connection refused` tells us that a connection attempt was refused. It does not independently prove whether the service is stopped, listening on another address, or affected by another configuration issue.

---

# Part 1: Linux Administration Practical Labs

## 3. Lab 1 — Linux System Information

### Objective

Learn how to collect basic Linux system information.

### Step 1: Check Operating System

```bash
cat /etc/os-release
```

Displays Linux distribution information.

### Step 2: Check Kernel Version

```bash
uname -r
```

Displays the running kernel version.

### Step 3: Check System Architecture

```bash
uname -m
```

Displays the machine architecture.

### Step 4: Check Hostname

```bash
hostname
```

### Step 5: Check Uptime

```bash
uptime
```

### Step 6: Check CPU Information

```bash
lscpu
```

### Step 7: Check Memory

```bash
free -h
```

### Step 8: Check Disk Space

```bash
df -h
```

### Step 9: Check Block Devices

```bash
lsblk
```

### Expected Learning

You should be able to identify:

- Linux distribution.
- Kernel version.
- CPU architecture.
- Hostname.
- System uptime.
- Available memory.
- Mounted filesystems.
- Storage devices.

---

## 4. Lab 2 — Linux User and Permission Management

### Objective

Understand users, groups, file ownership, and permissions.

**Safety:** This lab creates a test user and group. Use unique names that do not already exist. The cleanup step removes only the test resources created by this lab.

### Step 1: Check Current User

```bash
whoami
```

### Step 2: Check User ID and Groups

```bash
id
```

### Step 3: Create a Test Group

```bash
sudo groupadd linuxlab
```

### Step 4: Create a Test User

```bash
sudo useradd -m -s /bin/bash linuxuser
```

### Step 5: Add User to Test Group

```bash
sudo usermod -aG linuxlab linuxuser
```

### Step 6: Verify User

```bash
id linuxuser
```

### Step 7: Create a Test Directory

```bash
sudo mkdir -p /tmp/linux-lab/secure
```

### Step 8: Change Directory Ownership

```bash
sudo chown linuxuser:linuxlab /tmp/linux-lab/secure
```

### Step 9: Set Permissions

```bash
sudo chmod 750 /tmp/linux-lab/secure
```

Permission explanation:

| Permission | Meaning |
|---|---|
| 7 | Owner: read, write, execute |
| 5 | Group: read, execute |
| 0 | Others: no access |

### Step 10: Verify Permissions

```bash
ls -ld /tmp/linux-lab/secure
```

### Step 11: Cleanup

Remove only the test directory and test account after confirming they are the resources created by this lab.

```bash
sudo rm -r /tmp/linux-lab
sudo userdel -r linuxuser
sudo groupdel linuxlab
```

### Expected Learning

You should understand:

- User creation.
- Group creation.
- Group membership.
- Ownership.
- Permission notation.
- Safe cleanup of test resources.

---

## 5. Lab 3 — Linux Process Management

### Objective

Learn how to find, inspect, and manage processes.

### Step 1: Display Running Processes

```bash
ps aux
```

### Step 2: Display Processes in Tree Format

```bash
pstree
```

If the command is unavailable, use:

```bash
ps -ef --forest
```

### Step 3: Check Top Resource-Consuming Processes

```bash
top
```

### Step 4: Search for a Process

```bash
pgrep -a nginx
```

Replace `nginx` with the process name you want to search for.

### Step 5: Find Process Details

```bash
ps -p <PID> -o pid,ppid,user,%cpu,%mem,stat,cmd
```

Replace `<PID>` with the actual process ID.

### Step 6: Check Process Open Files

```bash
sudo lsof -p <PID>
```

This requires `lsof` to be installed and suitable permissions to inspect the process.

### Step 7: Understand Signals

Display available signal names:

```bash
kill -l
```

Send SIGTERM to a process you own and have identified:

```bash
kill -TERM <PID>
```

SIGTERM requests the process to terminate gracefully.

**Important:** Do not terminate an unknown or production process during this lab.

### Expected Learning

You should understand:

- What a process is.
- How to find a process.
- How to inspect process details.
- Parent and child process relationships.
- Linux signals.
- Why process termination must be controlled.

---

## 6. Lab 4 — Linux Services and systemd

### Objective

Learn how to inspect and manage Linux services.

### Step 1: Check Service Manager

```bash
ps -p 1 -o comm=
```

On a system using systemd, the output is commonly:

```text
systemd
```

### Step 2: List Running Services

```bash
systemctl list-units --type=service --state=running
```

### Step 3: List Failed Services

```bash
systemctl --failed
```

### Step 4: Check a Service

```bash
systemctl status ssh
```

On Ubuntu, the OpenSSH server service is commonly named `ssh`, if installed.

### Step 5: View Service Logs

```bash
journalctl -u ssh
```

### Step 6: Check Whether a Service Is Active

```bash
systemctl is-active ssh
```

Possible results include:

- `active`
- `inactive`
- `failed`
- `unknown`

### Step 7: Check Whether a Service Is Enabled

```bash
systemctl is-enabled ssh
```

### Step 8: Verify Service Configuration Before Applying Changes

For example, when inspecting an SSH server configuration:

```bash
sudo sshd -t
```

This checks the SSH daemon configuration if OpenSSH Server is installed.

### Expected Learning

You should understand:

- systemd.
- Services and units.
- Active versus enabled state.
- Service logs.
- Configuration validation.
- The difference between checking a service and changing its state.

Do not restart production services during an inspection-only exercise.

---

## 7. Lab 5 — Linux Disk and Filesystem Monitoring

### Objective

Understand disk usage and identify storage pressure.

### Step 1: Check Filesystem Usage

```bash
df -h
```

### Step 2: Check Filesystem Types

```bash
df -Th
```

### Step 3: Check Directory Size

```bash
du -sh /var/log
```

### Step 4: Find Large Directories

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

This checks one directory level under `/var` without crossing filesystem boundaries.

### Step 5: Find Large Files

```bash
sudo find /var/log -type f -size +100M -ls
```

### Step 6: Check Block Devices

```bash
lsblk -f
```

### Step 7: Check Inode Usage

```bash
df -i
```

### Expected Learning

You should understand:

- Filesystem capacity.
- Directory size.
- Large files.
- Inode usage.
- Mounted filesystems.
- Why disk usage and inode usage are different.

Do not delete files just because they are large. First identify their purpose and whether the application still needs them.

---

## 8. Lab 6 — Linux Networking Diagnostics

### Objective

Practice inspecting network interfaces, routes, ports, and application connectivity.

### Step 1: Check Interfaces

```bash
ip link show
```

### Step 2: Check IP Addresses

```bash
ip addr show
```

### Step 3: Check Routes

```bash
ip route
```

### Step 4: Check Listening Ports

```bash
sudo ss -lntup
```

### Step 5: Check a Specific Port

```bash
sudo ss -lntp | grep ':8080'
```

### Step 6: Test DNS Resolution

```bash
getent hosts example.com
```

### Step 7: Check Route to a Destination

```bash
ip route get 8.8.8.8
```

### Step 8: Test HTTP Connectivity

```bash
curl -I https://example.com
```

`curl -I` sends an HTTP HEAD request. Some servers or APIs do not support HEAD.

For a normal GET request:

```bash
curl -i https://example.com
```

### Step 9: Check DNS Configuration

```bash
cat /etc/resolv.conf
```

### Expected Learning

You should understand:

- Interface status.
- IP addresses.
- Routing.
- Listening ports.
- DNS resolution.
- Application connectivity.

---

## 9. Lab 7 — Linux Log Analysis

### Objective

Learn how to investigate application and system logs.

### Step 1: Display Recent System Logs

```bash
journalctl -n 50
```

### Step 2: Display Current Boot Errors

```bash
journalctl -p err -b
```

### Step 3: Follow System Logs

```bash
journalctl -f
```

### Step 4: Search for a Keyword

```bash
journalctl | grep -i error
```

### Step 5: Check Authentication Logs on Ubuntu

```bash
sudo tail -n 50 /var/log/auth.log
```

This file is available on common Ubuntu installations using traditional authentication logging.

### Step 6: Check Kernel Messages

```bash
sudo dmesg -T | tail -n 50
```

### Step 7: Check a Specific Service

```bash
journalctl -u nginx -n 100
```

### Step 8: Follow Service Logs

```bash
journalctl -u nginx -f
```

### Expected Learning

You should understand:

- System logs.
- Service logs.
- Kernel messages.
- Authentication logs.
- Searching logs.
- Following logs in real time.

Avoid copying passwords, tokens, session identifiers, or private keys into shared logs or reports.

---

## 10. Lab 8 — Bash Automation

### Objective

Create a simple Bash script that collects Linux system information.

### Step 1: Create a Script

```bash
nano system-report.sh
```

### Step 2: Add the Following Script

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "===== Linux System Report ====="

echo
echo "Hostname:"
hostname

echo
echo "Operating System:"
cat /etc/os-release

echo
echo "Kernel:"
uname -r

echo
echo "Uptime:"
uptime

echo
echo "Memory:"
free -h

echo
echo "Disk Usage:"
df -h

echo
echo "Failed Services:"
systemctl --failed --no-pager

echo
echo "===== Report Completed ====="
```

### Step 3: Save the File

In Nano:

- Press `Ctrl+O` to write the file.
- Press `Enter` to confirm.
- Press `Ctrl+X` to exit.

### Step 4: Check Script Syntax

```bash
bash -n system-report.sh
```

### Step 5: Run the Script

```bash
bash system-report.sh
```

### Step 6: Optional Execute Permission

If you want to execute it directly:

```bash
chmod u+x system-report.sh
```

Then:

```bash
./system-report.sh
```

### Expected Learning

You should understand:

- Shebang.
- Variables and commands in scripts.
- Command execution.
- Basic error-handling settings.
- Script syntax validation.
- Executable permissions.

---

# Part 2: Linux DevOps Practical Scenarios

## 11. Scenario 1 — Application Is Not Accessible

### Problem

Users report that an application is not accessible.

Example:

```text
http://server-ip:8080
```

does not respond.

### Step 1: Check Whether the Host Is Running

```bash
uptime
```

### Step 2: Check Application Service

```bash
systemctl status <service-name>
```

Replace `<service-name>` with the actual service unit.

### Step 3: Check Listening Ports

```bash
sudo ss -lntp
```

### Step 4: Check Application Logs

```bash
journalctl -u <service-name> -n 100
```

### Step 5: Test Locally

```bash
curl -i http://localhost:8080
```

### Step 6: Check Host Firewall

```bash
sudo ufw status verbose
```

### Step 7: Check Cloud Networking

For AWS EC2, verify:

- EC2 instance state.
- Security Group inbound rules.
- Route table.
- Network ACLs where applicable.
- Public or private subnet configuration.
- Load balancer health checks, if used.

### Possible Causes

- Application process is not running.
- Application is listening on another port.
- Application is bound to loopback only.
- Firewall blocks traffic.
- AWS Security Group does not permit traffic.
- Load balancer target is unhealthy.
- Application has an internal error.

### Important

A successful local `curl` request does not prove that remote access is configured correctly.

Check each network layer separately.

---

## 12. Scenario 2 — Linux Server Has High CPU Usage

### Problem

The server is responding slowly.

### Step 1: Check Load Average

```bash
uptime
```

### Step 2: Check CPU Usage

```bash
top
```

### Step 3: Display CPU-Heavy Processes

```bash
ps aux --sort=-%cpu | head
```

### Step 4: Inspect a Process

```bash
ps -p <PID> -o pid,ppid,user,%cpu,%mem,stat,cmd
```

### Step 5: Observe CPU Usage Over Time

If `sysstat` is installed:

```bash
mpstat 1 5
```

### Step 6: Check Application Logs

```bash
journalctl -u <service-name> -n 100
```

### Possible Causes

- High application request volume.
- CPU-intensive processing.
- Infinite loop or runaway process.
- Inefficient application code.
- Background jobs.
- Excessive concurrency.
- Unexpected workload.

### Recommended Approach

Identify the responsible process and understand its workload before stopping or changing it.

---

## 13. Scenario 3 — Linux Server Has High Memory Usage

### Problem

Applications are experiencing memory-related failures.

### Step 1: Check Memory

```bash
free -h
```

Pay attention to `available`, not only `free`.

### Step 2: Find Memory-Heavy Processes

```bash
ps aux --sort=-%mem | head
```

### Step 3: Check Memory Statistics

```bash
vmstat 1 5
```

### Step 4: Check Kernel OOM Messages

```bash
sudo dmesg -T | grep -i -E 'oom|out of memory|killed process'
```

### Step 5: Check Application Logs

```bash
journalctl -u <service-name> -n 100
```

### Possible Causes

- Application memory leak.
- Large workload.
- Excessive concurrency.
- Insufficient memory.
- Other processes consuming memory.
- Container memory limit reached.

### Important

High memory usage does not automatically mean a memory leak.

Compare usage over time and investigate which process or workload is responsible.

---

## 14. Scenario 4 — Linux Server Disk Is Full

### Problem

An application fails to write files.

Example:

```text
No space left on device
```

### Step 1: Check Disk Usage

```bash
df -h
```

### Step 2: Check Inode Usage

```bash
df -i
```

### Step 3: Find Large Directories

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

### Step 4: Find Large Log Files

```bash
sudo find /var/log -type f -size +100M -ls
```

### Step 5: Check Deleted Files Still Held Open

```bash
sudo lsof +L1
```

A process can keep a deleted file open, so the disk space may not be released until that file descriptor is closed.

### Step 6: Identify the Cause

Possible causes:

- Application logs growing continuously.
- Large temporary files.
- Backup files.
- Container logs.
- Deleted files still open by processes.
- Inode exhaustion from too many small files.

### Step 7: Plan a Safe Fix

Before removing anything:

- Identify the file owner.
- Check whether the file is still required.
- Check whether a process is using it.
- Review application and log retention requirements.
- Use the application's supported cleanup or rotation process.

Do not delete active application data or logs without understanding the impact.

---

## 15. Scenario 5 — SSH Connection Fails

### Problem

You cannot connect to an Ubuntu EC2 server using SSH.

### Step 1: Check Client-Side Connectivity

From the client machine:

```bash
ssh -v -i key.pem ubuntu@SERVER_IP
```

Use the correct key file and username for the instance.

The verbose output helps identify where the connection fails.

### Step 2: Check Server SSH Service

From another available access method or an existing session:

```bash
sudo systemctl status ssh
```

### Step 3: Check SSH Port

```bash
sudo ss -lntp | grep ':22'
```

### Step 4: Validate SSH Configuration

```bash
sudo sshd -t
```

### Step 5: Check Authentication Logs

On Ubuntu:

```bash
sudo tail -n 100 /var/log/auth.log
```

### Step 6: Check Firewall

```bash
sudo ufw status verbose
```

### Step 7: Check AWS Security Group

Verify:

- Inbound TCP port 22.
- Correct source IP range.
- Correct instance Security Group.
- Instance public IP or reachable private network path.

### Possible Causes

- Incorrect username.
- Incorrect private key.
- Key file permission issue.
- SSH service unavailable.
- Wrong host address.
- Port 22 blocked.
- Security Group rule incorrect.
- Network routing issue.

### Security Note

Do not fix SSH problems by granting broad permissions to private keys.

Use restricted key-file permissions appropriate to the SSH client and operating system.

---

## 16. Scenario 6 — Jenkins Job Fails with Permission Denied

### Problem

A Jenkins build fails with:

```text
Permission denied
```

### Step 1: Identify the Jenkins Execution User

On the Jenkins host:

```bash
ps -eo user,pid,cmd | grep '[j]enkins'
```

The exact process command and user depend on how Jenkins is installed.

### Step 2: Check Workspace Ownership

```bash
ls -ld /path/to/workspace
```

### Step 3: Check File Permissions

```bash
ls -l /path/to/workspace
```

### Step 4: Check Parent Directory Permissions

```bash
namei -l /path/to/workspace
```

This displays permissions for each path component.

### Step 5: Check Which User Can Access the File

```bash
sudo -u <jenkins-user> test -r /path/to/file
echo $?
```

Replace `<jenkins-user>` with the actual Jenkins service user.

A return code of `0` means the test succeeded.

### Step 6: Check Script Execution Permission

```bash
ls -l /path/to/script.sh
```

Check the shebang and line endings if the script cannot execute.

### Possible Causes

- Incorrect file ownership.
- Missing execute permission.
- Parent directory does not allow traversal.
- Incorrect workspace path.
- Script is not executable.
- Jenkins is running under a different account than expected.
- Mounted filesystem restrictions.

### Important

Do not use:

```bash
chmod 777
```

It grants broad permissions and does not properly fix ownership or access-control design.

Do not restart Jenkins as the first response to a workspace permission problem.

First identify which user needs access and which specific path or permission is missing.

---

## 17. Scenario 7 — Docker Container Exits Immediately

### Problem

A container starts and then exits.

### Step 1: Check All Containers

```bash
docker ps -a
```

### Step 2: Check Container Logs

```bash
docker logs <container-name>
```

### Step 3: Inspect Container Exit Information

```bash
docker inspect <container-name>
```

Look for:

- `State`
- `ExitCode`
- `Error`
- `StartedAt`
- `FinishedAt`

### Step 4: Check Container Command

Inspect the image and container configuration to confirm the expected startup command.

### Possible Causes

- Application error.
- Incorrect startup command.
- Missing environment variables.
- Missing configuration files.
- Dependency connection failure.
- Permission problem.
- Application process completed normally.

### Important

Containers normally stop when their main process exits.

A running container does not automatically mean the application inside it is healthy.

---

## 18. Scenario 8 — Docker Container Cannot Connect to MySQL

### Problem

Application logs show:

```text
ECONNREFUSED 127.0.0.1:3306
```

### Step 1: Identify Where the Application Runs

Is the application running:

- Directly on the Linux host?
- Inside a Docker container?
- Inside a Kubernetes Pod?

The correct database hostname depends on the application network location.

### Step 2: Check Running Containers

```bash
docker ps
```

### Step 3: Check Compose Services

```bash
docker compose ps
```

### Step 4: Check Application Logs

```bash
docker compose logs app
```

Replace `app` with the actual service name.

### Step 5: Check Database Logs

```bash
docker compose logs mysql
```

Replace `mysql` with the actual database service name.

### Step 6: Inspect the Network

```bash
docker network ls
```

Inspect the relevant network:

```bash
docker network inspect <network-name>
```

### Step 7: Check Application Database Configuration

For separate application and database containers on the same Compose network, a typical configuration is:

```text
DB_HOST=mysql
DB_PORT=3306
```

The actual hostname should match the database service name or network alias.

### Why Can `127.0.0.1` Be Wrong?

Inside a container:

```text
127.0.0.1
```

means the same container.

It does not refer to another database container.

### Possible Causes

- Incorrect database hostname.
- Database not ready to accept connections.
- Database is not listening on the expected port.
- Containers are on different networks.
- Credentials or database configuration are incorrect.
- Network restrictions.

### Important

`ECONNREFUSED` does not prove that MySQL is stopped.

Inspect the service, network, listener, and application configuration before concluding the root cause.

---

## 19. Scenario 9 — Docker Container Cannot Access the Internet

### Problem

A container cannot download packages or reach an external API.

### Step 1: Inspect the Container Network

```bash
docker inspect <container-name>
```

### Step 2: Check Container IP Configuration

If `ip` is available inside the image:

```bash
docker exec <container-name> ip addr
```

### Step 3: Check Container Routes

```bash
docker exec <container-name> ip route
```

### Step 4: Check DNS Resolution

If `getent` is available:

```bash
docker exec <container-name> getent hosts example.com
```

### Step 5: Check Host Routing

```bash
ip route
```

### Step 6: Check Host IP Forwarding

```bash
sysctl net.ipv4.ip_forward
```

### Step 7: Check Firewall Configuration

Depending on the host configuration:

```bash
sudo ufw status verbose
```

```bash
sudo nft list ruleset
```

### Possible Causes

- DNS failure.
- Host routing problem.
- Firewall restriction.
- NAT configuration issue.
- External network restriction.
- Proxy configuration problem.
- Container network configuration issue.

Investigate DNS, IP connectivity, routing, and firewall behavior separately.

---

## 20. Scenario 10 — Application Service Fails After a Deployment

### Problem

An application worked before deployment but fails afterward.

### Step 1: Check Service Status

```bash
systemctl status <service-name>
```

### Step 2: Check Recent Logs

```bash
journalctl -u <service-name> -n 100
```

### Step 3: Check Application Configuration

Identify the configuration file used by the service.

Review recent changes.

### Step 4: Check Port Usage

```bash
sudo ss -lntup
```

### Step 5: Check Disk and Memory

```bash
df -h
free -h
```

### Step 6: Check Deployment Artifacts

Verify:

- Correct release version.
- Correct file permissions.
- Correct configuration.
- Required dependencies.
- Required environment variables.
- Expected application port.

### Step 7: Review Deployment History

Identify exactly what changed between the last working release and the failing release.

### Possible Causes

- Incorrect application version.
- Configuration mismatch.
- Missing environment variable.
- Dependency incompatibility.
- Database migration issue.
- Port conflict.
- Permission issue.
- Insufficient resources.

### Recommended Approach

Use the deployment process's approved rollback or recovery procedure if required.

Do not modify production files randomly or assume that restarting the service will resolve the underlying problem.

---

## 21. Scenario 11 — Linux Server Has High Load Average

### Problem

The load average is unusually high.

### Step 1: Check Load Average

```bash
uptime
```

### Step 2: Check CPU and Process Activity

```bash
top
```

### Step 3: Check Process States

```bash
ps -eo stat,pid,ppid,comm | head -n 50
```

### Step 4: Check Processes in Uninterruptible Sleep

```bash
ps -eo stat,pid,ppid,comm | awk '$1 ~ /^D/'
```

### Step 5: Check Disk Activity

If `iostat` is installed:

```bash
iostat -xz 1 5
```

### Important

Linux load average includes tasks that are runnable and tasks in uninterruptible sleep.

Therefore, high load average does not always mean CPU utilization is high.

Possible causes include:

- CPU contention.
- Heavy disk I/O.
- Storage latency.
- Processes waiting on resources.
- Large workloads.

Use CPU and I/O measurements together.

---

## 22. Scenario 12 — Linux Service Is Running but Not Responding

### Problem

`systemctl status` reports a service as active, but the application does not respond.

### Step 1: Check Service Status

```bash
systemctl status <service-name>
```

### Step 2: Check Listening Sockets

```bash
sudo ss -lntup
```

### Step 3: Test Locally

```bash
curl -i http://localhost:8080
```

### Step 4: Review Logs

```bash
journalctl -u <service-name> -n 100
```

### Step 5: Check Application Process

```bash
ps -ef | grep '[a]pplication-name'
```

Replace the search term with the actual process name.

### Step 6: Check Resource Usage

```bash
free -h
df -h
top
```

### Possible Causes

- Application process is blocked.
- Service is listening on another port.
- Application is bound to the wrong address.
- Dependency is unavailable.
- Application is overloaded.
- Service reports active while the application is unhealthy.

### Important

Service state and application health are different checks.

Use a suitable health endpoint or application-level test when available.

---

# Part 3: AWS EC2 Linux Practical Scenarios

## 23. Scenario 13 — EC2 Instance Is Not Reachable

### Problem

You cannot connect to an EC2 instance.

### Step 1: Check Instance State

In the AWS EC2 console, verify that the instance is running.

### Step 2: Check Public or Private Address

Confirm that you are using the correct address and connection path.

### Step 3: Check Security Group

Verify:

- Correct inbound rule.
- Correct port.
- Correct source address.
- Correct Security Group association.

### Step 4: Check Subnet and Route Table

For public internet access, verify that the subnet has an appropriate route to an Internet Gateway and that the instance has the necessary public connectivity.

### Step 5: Check Network ACLs

Verify that the subnet network ACL permits required traffic in both directions.

### Step 6: Check Host Firewall

If another access path is available:

```bash
sudo ufw status verbose
```

### Step 7: Check SSH Service

```bash
sudo systemctl status ssh
```

### Possible Causes

- Instance is not running.
- Wrong address.
- Incorrect Security Group.
- Missing route.
- Network ACL restriction.
- SSH service unavailable.
- Host firewall restriction.
- Incorrect authentication details.

---

## 24. Scenario 14 — EC2 Disk Usage Is Increasing

### Problem

An EC2 root filesystem is gradually filling up.

### Step 1: Check Filesystem Usage

```bash
df -h
```

### Step 2: Find Large Directories

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

### Step 3: Check Log Directory

```bash
sudo du -sh /var/log
```

### Step 4: Find Large Files

```bash
sudo find /var -xdev -type f -size +100M -ls
```

### Step 5: Check Docker Usage if Docker Is Installed

```bash
docker system df
```

This reports Docker disk usage.

It does not remove anything.

### Step 6: Identify the Source

Possible causes:

- Application logs.
- Container logs.
- Docker images.
- Container writable layers.
- Build cache.
- Backup files.
- Temporary files.

### Step 7: Plan Cleanup

Use the appropriate retention and cleanup procedure.

Do not use broad prune or deletion commands without identifying what will be removed and whether it is required.

---

## 25. Scenario 15 — EC2 Instance Has High Memory Usage

### Problem

An application on EC2 is slow or failing because memory is constrained.

### Step 1: Check Memory

```bash
free -h
```

### Step 2: Find Memory-Heavy Processes

```bash
ps aux --sort=-%mem | head
```

### Step 3: Check Memory Statistics

```bash
vmstat 1 5
```

### Step 4: Check OOM Events

```bash
sudo dmesg -T | grep -i -E 'oom|out of memory|killed process'
```

### Step 5: Check Cloud Monitoring

Review EC2 CloudWatch metrics such as:

- CPUUtilization.
- NetworkIn.
- NetworkOut.
- StatusCheckFailed.

EC2 basic monitoring does not provide all operating-system memory details by default. Memory metrics generally require an installed and configured monitoring agent or another monitoring mechanism.

### Possible Causes

- Application memory leak.
- Large workload.
- Insufficient instance memory.
- Too many processes.
- Container memory limits.
- Background jobs.

---

# Part 4: Practical Production Incident Exercises

## 26. Incident Exercise 1 — A Web Application Returns HTTP 500

### Incident Description

Users report that the application is returning:

```text
HTTP 500 Internal Server Error
```

### Your Investigation

Start with:

```bash
systemctl status <service-name>
```

Check logs:

```bash
journalctl -u <service-name> -n 100
```

Check application ports:

```bash
sudo ss -lntup
```

Check memory and disk:

```bash
free -h
df -h
```

Test locally:

```bash
curl -i http://localhost:8080
```

### Potential Causes

- Application exception.
- Database failure.
- Missing configuration.
- Permission problem.
- Resource exhaustion.
- Dependency failure.

### Interview Explanation

I would first confirm the HTTP error and identify the application service. Then I would inspect the application logs, verify its listening port, check dependencies, and review system resources. I would avoid changing the service until I had evidence pointing to the cause.

---

## 27. Incident Exercise 2 — Application Cannot Reach Database

### Incident Description

An application reports:

```text
Connection refused
```

### Your Investigation

First identify:

- Where the application runs.
- Where the database runs.
- Which network connects them.
- Which hostname and port the application uses.

Then inspect:

```bash
ss -lntup
```

For Docker:

```bash
docker ps
docker network ls
docker inspect <container-name>
```

Check logs:

```bash
docker logs <container-name>
```

For Docker Compose:

```bash
docker compose ps
docker compose logs
```

### Potential Causes

- Wrong hostname.
- Wrong port.
- Database not ready.
- Incorrect network membership.
- Service listening on a different interface.
- Firewall restrictions.
- Incorrect application configuration.

### Interview Explanation

I would not immediately assume that the database is stopped. I would identify the application and database locations, verify DNS and network connectivity, check the database listener, and review application logs and configuration.

---

## 28. Incident Exercise 3 — Deployment Failed Due to Disk Space

### Incident Description

A deployment fails with:

```text
No space left on device
```

### Your Investigation

```bash
df -h
```

```bash
df -i
```

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

If Docker is involved:

```bash
docker system df
```

### Potential Causes

- Filesystem full.
- Inodes exhausted.
- Large application logs.
- Temporary build artifacts.
- Container image storage.
- Deleted files still held open.

### Interview Explanation

I would identify the affected filesystem and determine whether the problem is block capacity or inode exhaustion. Then I would locate the files consuming space and follow the appropriate retention or cleanup procedure.

---

## 29. Incident Exercise 4 — Service Is Failing After Configuration Change

### Incident Description

An application worked before a configuration update but now fails.

### Your Investigation

Check service status:

```bash
systemctl status <service-name>
```

Check logs:

```bash
journalctl -u <service-name> -n 100
```

Review:

- Configuration syntax.
- Recent changes.
- File ownership.
- Environment variables.
- Port settings.
- Dependency configuration.

If the service provides a configuration validation command, run it before applying the configuration.

### Possible Causes

- Invalid configuration syntax.
- Incorrect file permissions.
- Wrong port.
- Missing environment variable.
- Incorrect application settings.
- Dependency mismatch.

### Interview Explanation

I would compare the current configuration with the last known working version, validate the configuration using the application's supported validation command, and review service logs before applying a fix or rollback.

---

## 30. Incident Exercise 5 — CPU Usage Increases After Deployment

### Incident Description

CPU utilization increases immediately after a deployment.

### Your Investigation

```bash
uptime
```

```bash
top
```

```bash
ps aux --sort=-%cpu | head
```

```bash
journalctl -u <service-name> -n 100
```

Compare:

- Previous application version.
- Current application version.
- Process count.
- Request volume.
- Background job activity.
- CPU utilization.

### Possible Causes

- New application code is inefficient.
- An infinite loop.
- Increased traffic.
- Background job running unexpectedly.
- Increased concurrency.
- Dependency retry loop.

### Interview Explanation

I would identify the processes consuming CPU and compare application behavior before and after deployment. If the new release is confirmed as the cause, I would follow the approved rollback or mitigation process.

---

# Part 5: Important Linux Commands for DevOps

## 31. System Information

| Command | Purpose |
|---|---|
| `uname -a` | Display kernel and system information |
| `cat /etc/os-release` | Display distribution information |
| `hostname` | Display hostname |
| `uptime` | Display uptime and load average |
| `lscpu` | Display CPU information |
| `free -h` | Display memory usage |
| `lsblk` | Display block devices |

## 32. File and Directory Management

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls -lah` | List files with details |
| `cd` | Change directory |
| `mkdir` | Create directory |
| `touch` | Create an empty file or update timestamps |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `find` | Search for files |
| `du -sh` | Display directory size |
| `df -h` | Display filesystem usage |

## 33. User and Permission Management

| Command | Purpose |
|---|---|
| `whoami` | Display current user |
| `id` | Display user and group IDs |
| `useradd` | Create a user |
| `usermod` | Modify a user |
| `userdel` | Delete a user |
| `groupadd` | Create a group |
| `groups` | Display group membership |
| `passwd` | Change a password |
| `chown` | Change ownership |
| `chmod` | Change permissions |
| `getfacl` | Display ACLs |
| `setfacl` | Modify ACLs |

## 34. Process Management

| Command | Purpose |
|---|---|
| `ps aux` | List processes |
| `top` | Monitor processes |
| `htop` | Interactive process monitor |
| `pgrep` | Search for processes |
| `pkill` | Send a signal by process name |
| `kill` | Send a signal to a process |
| `pstree` | Display process tree |
| `nice` | Start a process with a selected priority |
| `renice` | Change process scheduling priority |
| `lsof` | Display open files |

## 35. Service Management

| Command | Purpose |
|---|---|
| `systemctl status` | Display service status |
| `systemctl start` | Start a service |
| `systemctl stop` | Stop a service |
| `systemctl restart` | Restart a service |
| `systemctl reload` | Reload service configuration if supported |
| `systemctl enable` | Enable service at startup |
| `systemctl disable` | Disable service at startup |
| `systemctl is-active` | Check active state |
| `systemctl is-enabled` | Check enabled state |
| `systemctl --failed` | List failed units |
| `journalctl` | View systemd journal logs |

## 36. Networking

| Command | Purpose |
|---|---|
| `ip addr` | Display IP configuration |
| `ip link` | Display network interfaces |
| `ip route` | Display routing table |
| `ss -lntup` | Display listening sockets |
| `ping` | Test ICMP connectivity |
| `curl` | Test application endpoints |
| `getent hosts` | Test name resolution |
| `dig` | Perform DNS queries |
| `traceroute` | Trace network path |
| `tcpdump` | Capture network packets |
| `ufw status` | Display UFW status |

## 37. Storage and Filesystems

| Command | Purpose |
|---|---|
| `df -h` | Display filesystem usage |
| `df -i` | Display inode usage |
| `du -sh` | Display directory size |
| `lsblk` | Display block devices |
| `blkid` | Display block device identifiers |
| `findmnt` | Display mounted filesystems |
| `mount` | Display or mount filesystems |
| `umount` | Unmount a filesystem |
| `fdisk -l` | List disk partitions |
| `fsck` | Check filesystems; use only with appropriate unmount and recovery procedures |
| `pvs` | Display LVM physical volumes |
| `vgs` | Display LVM volume groups |
| `lvs` | Display LVM logical volumes |

## 38. Logs and Troubleshooting

| Command | Purpose |
|---|---|
| `journalctl` | Query systemd logs |
| `journalctl -f` | Follow logs |
| `dmesg` | Display kernel messages |
| `tail -f` | Follow a file |
| `grep` | Search text |
| `less` | Read files interactively |
| `sort` | Sort lines |
| `uniq` | Report repeated adjacent lines |
| `awk` | Process structured text |
| `sed` | Transform text |

## 39. Docker and Container Commands

| Command | Purpose |
|---|---|
| `docker version` | Display Docker versions |
| `docker info` | Display Docker information |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker images` | List images |
| `docker pull` | Download image |
| `docker build` | Build image |
| `docker run` | Create and start container |
| `docker logs` | Display container logs |
| `docker exec` | Execute a command in a container |
| `docker inspect` | Display detailed configuration |
| `docker stats` | Monitor resource usage |
| `docker network ls` | List networks |
| `docker volume ls` | List volumes |
| `docker system df` | Display Docker disk usage |

---

# Part 6: Linux DevOps Interview Questions

## 40. Basic Linux Interview Questions

### Q1. What is Linux?

Linux is an open-source operating system kernel used by many operating system distributions.

### Q2. What is a Linux distribution?

A Linux distribution combines the Linux kernel with system utilities, package management, and other software.

Examples include Ubuntu, Debian, and Red Hat Enterprise Linux.

### Q3. What is the difference between Linux and Unix?

Linux is a Unix-like operating system kernel developed independently. Unix refers to a family of operating systems and historical systems that follow Unix standards.

### Q4. What is the Linux kernel?

The kernel manages hardware resources and provides core services to applications.

### Q5. What is a shell?

A shell provides an interface for users to execute commands and interact with the operating system.

### Q6. What is Bash?

Bash is a command-line shell and scripting language commonly used on Linux systems.

### Q7. What is the root user?

The root user is the system's superuser account, normally identified by UID 0.

### Q8. What is an environment variable?

An environment variable is a named value made available to a process and its child processes through the process environment.

### Q9. What is the PATH variable?

`PATH` contains directories that the shell searches when executing commands by name.

### Q10. What is a symbolic link?

A symbolic link is a special file that points to another pathname.

---

## 41. Linux File and Permission Interview Questions

### Q11. What is the difference between hard link and symbolic link?

A hard link references the same underlying inode. A symbolic link contains a pathname pointing to another file or directory.

### Q12. What does permission 755 mean?

- Owner: read, write, execute.
- Group: read, execute.
- Others: read, execute.

### Q13. What does permission 644 mean?

- Owner: read, write.
- Group: read.
- Others: read.

### Q14. What does chmod do?

`chmod` changes file or directory permissions.

### Q15. What does chown do?

`chown` changes file or directory ownership.

### Q16. What is umask?

Umask determines which permission bits are removed from the default permissions when files and directories are created.

### Q17. What is an ACL?

An Access Control List provides additional permission rules for users and groups beyond the traditional owner, group, and other permission fields.

---

## 42. Process and Service Interview Questions

### Q18. What is a process?

A process is an instance of a running program.

### Q19. What is PID?

PID stands for Process Identifier.

### Q20. What is PPID?

PPID stands for Parent Process ID.

### Q21. What is the difference between SIGTERM and SIGKILL?

SIGTERM requests graceful termination. SIGKILL terminates a process immediately and cannot be handled or ignored by that process.

### Q22. What is a zombie process?

A zombie process has terminated, but its parent has not yet collected its exit status.

### Q23. What is systemd?

systemd is a system and service manager used by many modern Linux distributions.

### Q24. What is the difference between active and enabled?

Active indicates the current runtime state. Enabled indicates whether the unit is configured to start automatically through its associated startup configuration.

### Q25. How do you check failed services?

```bash
systemctl --failed
```

---

## 43. Linux Networking Interview Questions

### Q26. What is an IP address?

An IP address identifies a network interface on an IP network.

### Q27. What is a subnet?

A subnet is a logical division of an IP network.

### Q28. What is a default gateway?

A default gateway is used to forward traffic when no more specific route matches the destination.

### Q29. What is DNS?

DNS translates domain names into records such as IP addresses.

### Q30. What is the difference between TCP and UDP?

TCP provides connection-oriented communication. UDP sends datagrams without TCP-style connection establishment.

### Q31. What is a port?

A port identifies a communication endpoint used by an application or service.

### Q32. How do you check listening ports?

```bash
sudo ss -lntup
```

### Q33. What is the difference between 127.0.0.1 and 0.0.0.0?

`127.0.0.1` is an IPv4 loopback address.

`0.0.0.0` is the unspecified IPv4 address and, in a server bind context, commonly means listening on all IPv4 interfaces.

### Q34. What is NAT?

Network Address Translation modifies IP address information in network packets.

### Q35. What is a firewall?

A firewall controls network traffic according to configured rules.

---

## 44. Storage and Filesystem Interview Questions

### Q36. What is a filesystem?

A filesystem organizes and manages how data is stored and retrieved on a storage device.

### Q37. What is a mount point?

A mount point is a directory where a filesystem is attached to the directory hierarchy.

### Q38. What is `/etc/fstab`?

It contains filesystem mount configuration used during system startup and by mount utilities.

### Q39. What is swap?

Swap is disk-backed space that Linux can use as an extension of memory management.

### Q40. What is LVM?

Logical Volume Manager provides flexible storage management using physical volumes, volume groups, and logical volumes.

### Q41. What is the difference between df and du?

`df` reports filesystem-level space usage. `du` estimates the space used by files and directories.

### Q42. What are inodes?

Inodes store filesystem metadata about files and directories, including ownership, permissions, timestamps, and data block references.

---

## 45. Linux Security Interview Questions

### Q43. What is SSH?

SSH is a secure protocol used for remote system access and other secure communication tasks.

### Q44. What is passwordless SSH?

It commonly refers to SSH public-key authentication, where a client uses a private key and the server validates the corresponding public key.

### Q45. What is sudo?

`sudo` allows an authorized user to execute commands with another user's privileges, commonly root.

### Q46. What is least privilege?

It means granting users and applications only the permissions necessary to perform their tasks.

### Q47. What is AppArmor?

AppArmor is a Linux security module that restricts application access using security profiles.

### Q48. What is SELinux?

SELinux is a Linux security module that enforces mandatory access control policies.

### Q49. What are Linux capabilities?

Capabilities divide traditional root privileges into smaller permission units.

### Q50. What is seccomp?

Seccomp restricts system calls that a process can make.

---

## 46. Linux DevOps Interview Questions

### Q51. Why is Linux important in DevOps?

Linux is widely used for cloud servers, application deployment, container platforms, automation, CI/CD systems, and production infrastructure.

### Q52. How do you troubleshoot a Linux server that is slow?

I would check load average, CPU usage, memory, disk usage, process activity, I/O statistics, and system logs to identify the affected resource.

### Q53. How do you investigate a service that is not starting?

I would check systemd status, recent journal logs, application configuration, file permissions, dependencies, and port availability.

### Q54. How do you investigate a full disk?

I would check `df -h`, `df -i`, inspect large directories with `du`, identify large files, and determine whether logs, temporary files, or application data are consuming space.

### Q55. How do you troubleshoot a port conflict?

I would use:

```bash
sudo ss -lntup
```

Then identify the process using the port and choose an appropriate fix.

### Q56. How do you troubleshoot DNS?

I would check DNS configuration and test name resolution using:

```bash
getent hosts example.com
```

I might also use `dig` where available.

### Q57. How do you monitor Linux resources?

Common tools include:

```bash
top
free -h
df -h
vmstat
iostat
ss
```

Monitoring agents and observability platforms can collect and visualize these metrics over time.

### Q58. How do you manage Linux configuration consistently across multiple servers?

I would use configuration management tools such as Ansible and keep configuration code in version control.

### Q59. How do containers use Linux kernel features?

Containers use namespaces for isolation, cgroups for resource management, and other kernel security mechanisms.

### Q60. How do you investigate a Docker application failure?

I would check container status, logs, configuration, mounts, ports, network membership, resource usage, and the application dependencies.

### Q61. What is the difference between Docker image and container?

An image is a template used to create containers. A container is an instance created from an image.

### Q62. What is Docker Compose?

Docker Compose defines and manages multi-container applications using a YAML configuration file.

### Q63. What is a Linux bridge?

A Linux bridge is a virtual Layer 2 network device that connects network interfaces.

### Q64. What are namespaces and cgroups?

Namespaces isolate views of system resources. Cgroups manage and limit resource usage.

### Q65. What is Infrastructure as Code?

Infrastructure as Code manages infrastructure using machine-readable configuration files and automation.

Examples include Terraform and AWS CloudFormation.

---

# Part 7: Final Practical Revision

## 47. Linux Troubleshooting Quick Reference

| Problem | First Commands to Check |
|---|---|
| High CPU | `top`, `uptime`, `ps aux --sort=-%cpu` |
| High memory | `free -h`, `ps aux --sort=-%mem`, `vmstat` |
| Disk full | `df -h`, `df -i`, `du -sh` |
| Service failure | `systemctl status`, `journalctl -u` |
| Port unavailable | `ss -lntup` |
| DNS issue | `getent hosts`, `dig` |
| SSH failure | `ssh -v`, `journalctl`, `auth.log` |
| Application failure | `curl`, `systemctl`, application logs |
| Docker container exits | `docker ps -a`, `docker logs`, `docker inspect` |
| Docker network issue | `docker network ls`, `docker network inspect` |
| Database connection failure | Application configuration, listener, logs, network |
| High load average | `uptime`, `top`, `vmstat`, `iostat` |
| Permission denied | `id`, `ls -l`, `namei -l` |
| Container memory problem | `docker stats`, `free -h`, kernel logs |

---

## 48. Linux Commands Every DevOps Engineer Should Know

Practice these commands until you can use them without repeatedly checking documentation.

### System

```bash
uname -a
cat /etc/os-release
hostname
uptime
lscpu
free -h
```

### Processes

```bash
ps aux
ps -ef
top
pgrep -a nginx
pstree
```

### Storage

```bash
df -h
df -i
du -sh /var/log
lsblk
findmnt
```

### Networking

```bash
ip addr
ip route
ss -lntup
getent hosts example.com
curl -i http://localhost:8080
```

### Services

```bash
systemctl status nginx
systemctl --failed
systemctl is-active nginx
journalctl -u nginx -n 100
```

### Permissions

```bash
whoami
id
ls -l
chmod
chown
getfacl
```

### Logs

```bash
journalctl -f
journalctl -p err -b
dmesg -T
tail -f /var/log/syslog
```

### Docker

```bash
docker ps
docker ps -a
docker images
docker logs
docker inspect
docker stats
docker network ls
docker system df
```

---

## 49. Final Linux Learning Checklist

Use this checklist to review your Linux knowledge.

### Linux Fundamentals

- [ ] Understand Linux architecture.
- [ ] Understand Linux distributions.
- [ ] Understand the Linux filesystem hierarchy.
- [ ] Understand the Linux kernel.
- [ ] Understand shell and Bash.

### Files and Directories

- [ ] Navigate Linux directories.
- [ ] Create, copy, move, and remove files.
- [ ] Understand symbolic links and hard links.
- [ ] Understand compression and archiving.
- [ ] Search for files using `find`.

### Users and Permissions

- [ ] Create and manage users.
- [ ] Create and manage groups.
- [ ] Understand file ownership.
- [ ] Understand numeric and symbolic permissions.
- [ ] Understand ACLs.
- [ ] Understand SSH authentication.

### Processes and Services

- [ ] Understand Linux processes.
- [ ] Monitor CPU and memory usage.
- [ ] Understand process signals.
- [ ] Manage services using systemd.
- [ ] Understand the Linux boot process.
- [ ] Investigate failed services.

### Package Management

- [ ] Install packages using APT.
- [ ] Remove packages safely.
- [ ] Understand package repositories.
- [ ] Troubleshoot package installation failures.

### Storage and Filesystems

- [ ] Understand partitions.
- [ ] Understand filesystems.
- [ ] Mount and unmount filesystems.
- [ ] Understand `/etc/fstab`.
- [ ] Understand swap.
- [ ] Understand LVM.
- [ ] Troubleshoot disk space and inode problems.
- [ ] Understand AWS EBS basics.

### Linux Networking

- [ ] Understand IP addresses and subnets.
- [ ] Inspect network interfaces.
- [ ] Understand routing.
- [ ] Understand DNS.
- [ ] Inspect listening ports.
- [ ] Understand firewall rules.
- [ ] Troubleshoot connectivity.
- [ ] Understand SSH networking.
- [ ] Understand Docker networking fundamentals.

### Logs and Troubleshooting

- [ ] Understand system logs.
- [ ] Use `journalctl`.
- [ ] Read application logs.
- [ ] Investigate authentication failures.
- [ ] Troubleshoot boot problems.
- [ ] Follow a structured incident investigation process.

### Bash Scripting

- [ ] Understand variables.
- [ ] Understand command-line arguments.
- [ ] Use conditional statements.
- [ ] Use loops.
- [ ] Understand functions.
- [ ] Use exit codes.
- [ ] Understand standard input and output.
- [ ] Write basic automation scripts.

### Linux Security

- [ ] Understand user security.
- [ ] Understand SSH hardening.
- [ ] Understand file permissions.
- [ ] Understand Linux firewall concepts.
- [ ] Understand security updates.
- [ ] Understand auditing and monitoring.
- [ ] Understand Linux capabilities.
- [ ] Understand AppArmor and SELinux basics.

### Linux for DevOps

- [ ] Administer a Linux server.
- [ ] Deploy and troubleshoot applications.
- [ ] Monitor Linux resources.
- [ ] Manage application logs.
- [ ] Automate tasks using Bash.
- [ ] Understand Ansible and Terraform at a practical level.
- [ ] Understand Docker and container runtimes.
- [ ] Understand namespaces and cgroups.
- [ ] Apply container security practices.
- [ ] Troubleshoot AWS EC2 Linux environments.

---

## 50. Final Learning Recommendation

Do not focus only on memorizing commands.

For every command, understand:

1. What problem does it solve?
2. What information does it display?
3. How do you interpret the output?
4. What would you check next?
5. Can the command modify or delete anything?
6. Is it safe to run on a production server?

### Recommended Practice Method

For every troubleshooting scenario:

```text
Observe
   |
Collect Evidence
   |
Understand the System
   |
Identify Possible Causes
   |
Verify the Cause
   |
Apply a Controlled Fix
   |
Test the Result
   |
Document the Learning
```

This is more valuable than memorizing a large number of commands without understanding their purpose.

---

## 51. End of Linux for DevOps Section

Congratulations! You have completed the 15-file **Linux for DevOps** section.

The section now covers:

1. Introduction to Linux for DevOps.
2. Linux Server Administration.
3. Linux Application Deployment and Management.
4. Linux Performance Monitoring and Troubleshooting.
5. Linux Log Management and Centralized Logging.
6. Linux Networking for DevOps.
7. Linux Automation and Bash Scripting.
8. Real-World DevOps Production Troubleshooting.
9. Infrastructure Monitoring and Observability.
10. Infrastructure as Code and Configuration Management.
11. Linux Containers and Container Runtime Fundamentals.
12. Linux and Docker Container Networking.
13. Linux Kernel Namespaces and Cgroups.
14. Linux Security in Containerized Environments.
15. Linux DevOps Practical Labs and Interview Scenarios.

This completes the planned content for `11-Linux-for-DevOps/`.

---


After the review, update the main `README.md` and `Linux-Roadmap.md` so the repository has a clear learning path and navigation system.
