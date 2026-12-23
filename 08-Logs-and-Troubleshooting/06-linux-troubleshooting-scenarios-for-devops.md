
# Linux Troubleshooting Scenarios for DevOps Engineers

## 1. Introduction

Linux troubleshooting is an important skill for DevOps Engineers.

In real-world environments, applications and infrastructure can fail because of:

- High CPU usage.
- High memory usage.
- Disk space exhaustion.
- Filesystem problems.
- Network connectivity issues.
- DNS resolution failures.
- Service failures.
- SSH connection problems.
- Application errors.
- Docker container failures.
- Permission problems.

A DevOps Engineer should investigate the problem systematically instead of immediately restarting services or changing configurations.

This document covers common troubleshooting scenarios with commands, explanations, possible causes, and investigation steps.

## 2. Standard Troubleshooting Methodology

Follow this process when investigating a Linux server problem.

```text
1. Understand the reported problem
             |
             v
2. Collect system information
             |
             v
3. Identify the affected component
             |
             v
4. Check logs and metrics
             |
             v
5. Identify possible causes
             |
             v
6. Confirm the root cause
             |
             v
7. Apply a controlled fix
             |
             v
8. Verify system functionality
             |
             v
9. Document the incident
```

### Important Rules

- Do not assume the root cause.
- Separate confirmed facts from possible causes.
- Collect evidence before making changes.
- Avoid unnecessary service restarts.
- Avoid destructive commands.
- Verify the system after applying a fix.

## 3. Scenario 1: High CPU Usage

### Problem

A Linux server is responding slowly.

Applications are taking longer to respond.

### Possible Causes

- Application process consuming excessive CPU.
- Too many running processes.
- Infinite loops or inefficient application code.
- Heavy background jobs.
- High system activity.
- Virtual machine CPU contention.

### Step 1: Check System Load

```bash
uptime
```

Displays load averages over 1, 5, and 15 minutes.

### Step 2: Check CPU Usage

```bash
top
```

Displays running processes and system resource usage.

### Step 3: Identify CPU-Consuming Processes

```bash
ps aux --sort=-%cpu | head -n 10
```

Lists processes ordered by CPU usage.

### Step 4: Check CPU Details

```bash
mpstat -P ALL 1 5
```

Displays CPU statistics every second for five reports.

This command is provided by the `sysstat` package.

### Step 5: Investigate the Process

```bash
ps -p PID -o pid,ppid,stat,%cpu,%mem,cmd
```

Replace `PID` with the actual process ID.

Investigate the application logs and workload.

### Important

High CPU usage does not automatically mean the server needs more CPU.

First identify which process is consuming CPU and why.

## 4. Scenario 2: High Memory Usage

### Problem

The Linux server has very little available memory.

Applications may become slow or fail.

### Possible Causes

- Memory-intensive applications.
- Memory leaks.
- Too many processes.
- Large caches.
- Insufficient RAM.
- Memory pressure causing OOM events.

### Step 1: Check Memory

```bash
free -h
```

Displays total, used, available memory, and swap usage.

### Step 2: Identify Memory-Consuming Processes

```bash
ps aux --sort=-%mem | head -n 10
```

### Step 3: Check Memory Statistics

```bash
vmstat 1 5
```

Displays memory, CPU, and process statistics at one-second intervals.

### Step 4: Check Kernel OOM Messages

```bash
sudo journalctl -k | grep -i -E 'out of memory|oom|killed process'
```

Investigates kernel messages related to out-of-memory events.

### Step 5: Investigate Application Memory

Check:

- Application memory usage.
- Application logs.
- Recent deployments.
- Memory growth over time.
- Container memory limits, if applicable.

### Important

Linux uses available RAM for caching.

High memory usage alone does not prove a memory problem.

Check the `available` field in `free -h` and investigate memory pressure.

## 5. Scenario 3: Disk Space Full

### Problem

A Linux server reports that the filesystem has no available space.

Applications may fail to write files or logs.

### Possible Causes

- Large log files.
- Application-generated temporary files.
- Database files.
- Backup files.
- Old application releases.
- Container logs.
- Deleted files still held open.

### Step 1: Check Filesystem Usage

```bash
df -h
```

### Step 2: Check Inode Usage

```bash
df -i
```

A filesystem can run out of inodes even when free disk space remains.

### Step 3: Identify Large Directories

```bash
sudo du -xhd1 / | sort -h
```

This identifies large directories within the root filesystem without crossing into other mounted filesystems.

### Step 4: Find Large Files

```bash
sudo find /var/log -type f -size +100M -ls
```

Finds log files larger than 100 MB.

### Step 5: Check Deleted Files Still Open

```bash
sudo lsof +L1
```

A process may continue holding disk space after a file is deleted.

### Step 6: Investigate the Cause

Check:

- Log rotation.
- Application file generation.
- Backup retention.
- Container storage.
- Database growth.

### Important

Do not blindly delete files from `/var`, `/var/lib`, or application directories.

Identify the file's purpose before taking action.

## 6. Scenario 4: Linux Service Is Down

### Problem

An application or system service is unavailable.

Example: Nginx is not running.

### Possible Causes

- Invalid configuration.
- Port conflict.
- Missing files.
- Permission problems.
- Dependency failure.
- Application crash.
- Insufficient system resources.

### Step 1: Check Service Status

```bash
sudo systemctl status nginx
```

### Step 2: Check Service Logs

```bash
sudo journalctl -u nginx -n 100
```

### Step 3: Check Configuration

```bash
sudo nginx -t
```

### Step 4: Check Port Availability

```bash
sudo ss -tulnp | grep ':80'
```

### Step 5: Investigate the Error

Identify the exact failure before deciding whether a service restart is appropriate.

### Important

Do not restart a production service without understanding the impact and following the operational procedure.

## 7. Scenario 5: SSH Connection Failed

### Problem

You cannot connect to a Linux server using SSH.

Example:

```text
ssh: connect to host SERVER_IP port 22: Connection timed out
```

### Possible Causes

- Server is unavailable.
- SSH service is not running.
- Firewall blocks port 22.
- AWS Security Group blocks access.
- Network route is incorrect.
- Network ACL blocks traffic.
- Incorrect destination IP address.

### Step 1: Check Basic Connectivity

```bash
ping SERVER_IP
```

Ping failure does not necessarily prove the server is down because ICMP may be blocked.

### Step 2: Test SSH Port

```bash
nc -vz SERVER_IP 22
```

Checks whether a TCP connection can be established to port 22.

### Step 3: Check SSH Service on the Server

If console or another access method is available:

```bash
sudo systemctl status ssh
```

### Step 4: Check Listening Port

```bash
sudo ss -tulnp | grep ':22'
```

### Step 5: Check Firewall

```bash
sudo ufw status verbose
```

### Step 6: Check SSH Logs

```bash
sudo journalctl -u ssh -n 100
```

### Step 7: Check AWS Configuration

For EC2, investigate:

- Instance state.
- Status checks.
- Security Group inbound rules.
- Network ACL.
- Route table.
- Public IP or private connectivity.
- Network interface.

### Important

Do not change firewall rules remotely without a safe access path.

A wrong firewall change can lock you out of the server.

## 8. Scenario 6: DNS Resolution Failure

### Problem

A server cannot resolve a domain name.

Example:

```text
Could not resolve host: example.com
```

### Possible Causes

- Incorrect DNS server.
- DNS server unavailable.
- Incorrect resolver configuration.
- DNS record missing or incorrect.
- Network connectivity problem.
- DNS filtering or firewall rules.

### Step 1: Check DNS Resolution

```bash
getent hosts example.com
```

### Step 2: Query DNS Directly

```bash
dig example.com
```

### Step 3: Check DNS Configuration

```bash
cat /etc/resolv.conf
```

### Step 4: Check Name Service Configuration

```bash
cat /etc/nsswitch.conf
```

### Step 5: Test Connectivity

```bash
ping -c 4 8.8.8.8
```

This tests connectivity to an IP address, not DNS functionality.

### Step 6: Compare DNS and IP Connectivity

If IP connectivity works but name resolution fails, investigate DNS configuration and DNS server availability.

### Important

Do not immediately replace `/etc/resolv.conf`.

On many Linux systems, it is managed by `systemd-resolved` or another network management service.

## 9. Scenario 7: Application Cannot Connect to MySQL

### Problem

An application reports:

```text
ECONNREFUSED 127.0.0.1:3306
```

### Meaning

The application attempted to establish a TCP connection to:

```text
127.0.0.1:3306
```

The connection was refused.

This does not prove that MySQL is stopped. More investigation is required.

### Possible Causes

- No process is accepting connections at that address and port.
- MySQL is listening on a different interface.
- MySQL is listening on a different port.
- Application is using the wrong database host.
- Application and database are in separate containers.
- Database service is unavailable.
- Container network connectivity is incorrect.

### Step 1: Check Application Configuration

```bash
printenv | grep -E 'DB_HOST|DB_PORT|DB_NAME'
```

Be careful not to expose passwords or other secrets when inspecting environment variables.

### Step 2: Check MySQL Service

If MySQL runs directly on the host:

```bash
sudo systemctl status mysql
```

### Step 3: Check Port 3306

```bash
sudo ss -tulnp | grep ':3306'
```

### Step 4: Test the TCP Connection

```bash
nc -vz DB_HOST 3306
```

Replace `DB_HOST` with the configured database hostname.

### Step 5: Check Docker Containers

```bash
sudo docker ps -a
```

### Step 6: Check Docker Networks

```bash
sudo docker network ls
```

### Step 7: Inspect Container Configuration

```bash
sudo docker inspect CONTAINER_NAME
```

Investigate network membership and environment configuration carefully.

### Important: Docker Networking

If the application and MySQL run in separate containers:

- `127.0.0.1` inside the application container refers to the application container itself.
- The database container normally needs to be addressed using its Docker Compose service name when both containers share a suitable network.
- Both containers must have network connectivity.
- The database must listen on an appropriate interface and port.

Do not assume this is the root cause without checking the actual deployment configuration.

## 10. Scenario 8: Permission Denied Error

### Problem

A user or application cannot read, write, or execute a file.

Example:

```text
Permission denied
```

### Possible Causes

- Incorrect file permissions.
- Incorrect file ownership.
- Missing directory execute permission.
- ACL restrictions.
- SELinux or AppArmor restrictions.
- Filesystem mounted read-only.

### Step 1: Check File Permissions

```bash
ls -l FILE_NAME
```

### Step 2: Check Directory Permissions

```bash
namei -l /path/to/file
```

This displays permissions for each directory in the path.

### Step 3: Check Ownership

```bash
stat FILE_NAME
```

### Step 4: Check ACL

```bash
getfacl FILE_NAME
```

### Step 5: Check Mount Status

```bash
findmnt -T /path/to/file
```

### Step 6: Investigate the Application User

```bash
ps -eo user,pid,cmd | grep APPLICATION_NAME
```

Identify the user under which the application runs.

### Important

Do not use:

```bash
chmod 777 FILE_NAME
```

This grants broad permissions and can introduce security problems.

Find the actual permission issue and apply the least-privilege correction.

## 11. Scenario 9: Network Connectivity Problem

### Problem

A Linux server cannot communicate with another server or external service.

### Possible Causes

- Incorrect IP configuration.
- Missing route.
- Firewall restrictions.
- DNS failure.
- Network interface problem.
- Remote service unavailable.
- Cloud networking restrictions.

### Step 1: Check Network Interfaces

```bash
ip addr
```

### Step 2: Check Routing Table

```bash
ip route
```

### Step 3: Check Connectivity

```bash
ping -c 4 DESTINATION_IP
```

### Step 4: Check DNS

```bash
getent hosts example.com
```

### Step 5: Test a Specific Port

```bash
nc -vz DESTINATION_IP PORT
```

### Step 6: Check Listening Ports

```bash
sudo ss -tulnp
```

### Step 7: Check Network Errors and Drops

```bash
ip -s link
```

### Important

Network troubleshooting should distinguish:

- IP connectivity.
- DNS resolution.
- TCP connection.
- Application-level response.

These are different layers and can fail independently.

## 12. Scenario 10: Linux Server Is Running Slowly

### Problem

The server is responding slowly, but the exact cause is unknown.

### Possible Causes

- High CPU usage.
- Memory pressure.
- Disk I/O bottleneck.
- Network congestion.
- Application bottleneck.
- Too many processes.

### Step 1: Check Load Average

```bash
uptime
```

### Step 2: Check CPU and Processes

```bash
top
```

### Step 3: Check Memory

```bash
free -h
```

### Step 4: Check Disk Usage

```bash
df -h
```

### Step 5: Check Disk I/O

```bash
iostat -xz 1 5
```

This command requires the `sysstat` package.

### Step 6: Check Network Statistics

```bash
ip -s link
```

### Step 7: Compare Metrics

Compare current values against:

- Normal server behavior.
- Previous measurements.
- Peak traffic periods.
- Recent deployments.
- Recent configuration changes.

Do not identify a bottleneck from one metric alone.

## 13. Scenario 11: Application Port Is Already in Use

### Problem

An application fails to start with an error similar to:

```text
Address already in use
```

### Possible Causes

- Another process uses the port.
- An earlier application instance is still running.
- A different service is configured to use the same port.

### Step 1: Identify the Port

Example: application port 8080.

### Step 2: Check Listening Processes

```bash
sudo ss -tulnp | grep ':8080'
```

### Step 3: Identify the Process

```bash
sudo lsof -i :8080
```

### Step 4: Inspect the Process

```bash
ps -p PID -o pid,ppid,user,stat,cmd
```

Replace `PID` with the actual process ID.

### Step 5: Investigate

Determine whether the process is expected to use that port.

Do not terminate it without understanding its role.

## 14. Scenario 12: Filesystem Mounted as Read-Only

### Problem

An application cannot write to a filesystem.

Example:

```text
Read-only file system
```

### Possible Causes

- Filesystem errors.
- Kernel detected filesystem problems.
- Filesystem was intentionally mounted read-only.
- Storage or underlying device issues.

### Step 1: Check Mount Information

```bash
findmnt -T /path/to/directory
```

### Step 2: Check Mount Options

```bash
mount | grep ' / '
```

### Step 3: Check Kernel Messages

```bash
sudo dmesg | tail -n 100
```

### Step 4: Check Storage Errors

```bash
sudo journalctl -k -p err
```

### Step 5: Investigate the Filesystem

Identify:

- Filesystem type.
- Device name.
- Mount point.
- Kernel error messages.
- Storage health information.

### Important

Do not blindly run `mount -o remount,rw`.

If the kernel mounted a filesystem read-only because of filesystem errors, changing mount options may not resolve the underlying problem.

Filesystem repair must follow the correct filesystem-specific procedure and usually requires the filesystem to be unmounted.

## 15. Scenario 13: Docker Container Is Exiting

### Problem

A Docker container repeatedly exits or does not remain running.

### Possible Causes

- Application process exits.
- Invalid environment variables.
- Missing dependencies.
- Configuration errors.
- Application startup failure.
- Container command or entrypoint problem.
- Resource constraints.

### Step 1: List Containers

```bash
sudo docker ps -a
```

### Step 2: Check Container Logs

```bash
sudo docker logs CONTAINER_NAME
```

### Step 3: Inspect Container State

```bash
sudo docker inspect CONTAINER_NAME
```

### Step 4: Check Exit Code

```bash
sudo docker inspect --format '{{.State.ExitCode}}' CONTAINER_NAME
```

### Step 5: Check Restart Policy

```bash
sudo docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' CONTAINER_NAME
```

### Step 6: Investigate Application Failure

Review the application logs, startup command, environment variables, and dependencies.

### Important

A container normally stops when its main process exits.

A stopped container does not automatically mean Docker itself is failing.

## 16. Scenario 14: Application Is Not Reachable from Outside

### Problem

The application works locally but cannot be accessed from another machine.

Example:

```text
http://SERVER_IP:8080
```

does not respond.

### Possible Causes

- Application is listening only on localhost.
- Host firewall blocks the port.
- AWS Security Group blocks traffic.
- Network ACL blocks traffic.
- Application is not running.
- Incorrect route or destination address.

### Step 1: Check Application Status

```bash
sudo systemctl status APPLICATION_NAME
```

Use the actual service name if it is managed by systemd.

### Step 2: Check Listening Address

```bash
sudo ss -tulnp | grep ':8080'
```

Interpretation:

```text
127.0.0.1:8080
```

The application listens only on the loopback interface.

```text
0.0.0.0:8080
```

The application listens on all IPv4 interfaces.

### Step 3: Test Locally

```bash
curl -v http://127.0.0.1:8080
```

### Step 4: Check Host Firewall

```bash
sudo ufw status verbose
```

### Step 5: Check AWS Security Group

Verify that the required inbound port is allowed from the intended source.

### Step 6: Check Application Logs

```bash
sudo journalctl -u APPLICATION_NAME -n 100
```

### Important

Do not expose an application port to the entire internet unless the architecture and security requirements justify it.

## 17. Scenario 15: Systemd Service Starts Manually but Fails During Boot

### Problem

A service works when started manually but fails during system startup.

### Possible Causes

- Missing startup dependency.
- Incorrect service ordering.
- Required mount is not available.
- Environment variables are missing.
- Network is not ready.
- Application configuration depends on an unavailable resource.

### Step 1: Check Service Status

```bash
systemctl status SERVICE_NAME
```

### Step 2: Check Boot Logs

```bash
sudo journalctl -u SERVICE_NAME -b
```

### Step 3: Inspect Unit File

```bash
systemctl cat SERVICE_NAME
```

### Step 4: Check Dependencies

```bash
systemctl list-dependencies SERVICE_NAME
```

### Step 5: Check Startup Timing

```bash
systemd-analyze critical-chain SERVICE_NAME
```

### Step 6: Investigate Dependencies

Check whether the application depends on:

- Network connectivity.
- Mounted filesystems.
- Database availability.
- Required environment files.
- Other system services.

Do not add arbitrary dependencies to the unit file. Understand the actual startup requirement first.

## 18. Scenario 16: Too Many Failed SSH Login Attempts

### Problem

The server logs show repeated unsuccessful SSH login attempts.

### Possible Causes

- Automated internet scanning.
- Incorrect credentials from legitimate users.
- Misconfigured automation.
- Unauthorized access attempts.

### Step 1: Inspect Authentication Logs

On Ubuntu:

```bash
sudo tail -n 100 /var/log/auth.log
```

### Step 2: Search Failed Login Messages

```bash
sudo grep -i 'failed password' /var/log/auth.log | tail -n 20
```

### Step 3: Inspect SSH Service Logs

```bash
sudo journalctl -u ssh -n 100
```

### Step 4: Check Current Connections

```bash
sudo ss -tnp
```

### Step 5: Investigate Security Controls

Review:

- SSH authentication configuration.
- Allowed users.
- Firewall rules.
- AWS Security Group source restrictions.
- Fail2ban, if installed.
- Centralized security monitoring.

### Important

Repeated failed login attempts do not prove that an account has been compromised.

Investigate the source, timing, authentication result, and any successful logins.

## 19. General Linux Troubleshooting Command Checklist

### System Information

```bash
hostnamectl
uname -a
uptime
who -b
```

### CPU and Processes

```bash
top
ps aux --sort=-%cpu | head
uptime
```

### Memory

```bash
free -h
vmstat 1 5
ps aux --sort=-%mem | head
```

### Disk and Filesystem

```bash
df -h
df -i
lsblk -f
```

### Networking

```bash
ip addr
ip route
ss -tulnp
ip -s link
```

### Services

```bash
systemctl --failed
systemctl status SERVICE_NAME
```

### Logs

```bash
sudo journalctl -b -p err
sudo journalctl -u SERVICE_NAME -n 100
sudo dmesg | tail -n 50
```

### Docker

```bash
sudo docker ps -a
sudo docker logs CONTAINER_NAME
sudo docker inspect CONTAINER_NAME
```

## 20. Production Troubleshooting Best Practices

### 20.1 Understand the Impact

Before making changes, identify:

- Affected server.
- Affected application.
- Number of affected users.
- Business impact.
- Whether the issue is ongoing.

### 20.2 Collect Evidence

Collect:

- System metrics.
- Application logs.
- Service status.
- Network information.
- Recent deployment information.
- Configuration changes.

### 20.3 Avoid Unnecessary Restarts

Restarting a service may temporarily hide the problem.

Understand the cause before restarting production services.

### 20.4 Make Controlled Changes

Before applying a fix:

1. Confirm the suspected cause.
2. Review the proposed change.
3. Understand the impact.
4. Follow change-management procedures.
5. Have a rollback plan.

### 20.5 Verify the Fix

After applying a fix, check:

- Service status.
- Application health endpoint.
- Logs.
- Resource usage.
- Network connectivity.
- User-facing functionality.

### 20.6 Document the Incident

Record:

- Problem description.
- Impact.
- Confirmed root cause.
- Evidence collected.
- Fix applied.
- Verification results.
- Preventive actions.

## 21. Example: Real-World DevOps Incident Report

### Incident

An application deployed on an Ubuntu EC2 instance became unavailable.

### Reported Error

```text
Application startup failed.
ECONNREFUSED 127.0.0.1:3306
```

### Confirmed Facts

- The application attempted to connect to `127.0.0.1:3306`.
- The TCP connection was refused.
- The application could not establish the database connection.

### Possible Causes

- No database process was listening at that address and port.
- The database was listening on another interface or port.
- The application used an incorrect database hostname.
- Application and database were running in separate containers.
- The database container was unavailable.

### Investigation Commands

```bash
sudo docker ps -a
```

```bash
sudo docker network ls
```

```bash
sudo ss -tulnp | grep ':3306'
```

```bash
sudo docker logs DATABASE_CONTAINER
```

```bash
sudo docker inspect APPLICATION_CONTAINER
```

### Root Cause

Do not document a root cause until the investigation confirms it.

### Resolution

Apply the correction that matches the confirmed cause.

### Verification

Check:

- Database availability.
- Application startup.
- Database connectivity.
- Application health endpoint.
- Application logs.

## 22. Interview Questions and Answers

### Q1. How do you troubleshoot high CPU usage?

Use `top`, `uptime`, and `ps` to identify CPU usage and the responsible process. Investigate application behavior and system metrics.

### Q2. How do you troubleshoot high memory usage?

Use `free -h`, `vmstat`, and `ps` to investigate memory usage. Check application memory growth and OOM events.

### Q3. How do you troubleshoot disk space issues?

Use `df -h`, `df -i`, and `du` to identify filesystem usage and large directories. Investigate logs and deleted files still held open.

### Q4. How do you check failed services?

```bash
systemctl --failed
```

### Q5. How do you investigate service startup failures?

Check `systemctl status`, service journal logs, configuration, dependencies, and application errors.

### Q6. How do you troubleshoot SSH connection failures?

Check connectivity, port 22, SSH service status, firewall rules, authentication logs, and cloud network configuration.

### Q7. What is the difference between connection refused and connection timed out?

Connection refused generally indicates that a connection attempt was actively rejected.

Connection timed out means the connection attempt did not receive a response within the allowed time.

Neither message alone identifies the complete root cause.

### Q8. How do you troubleshoot DNS failures?

Use `getent hosts`, `dig`, and inspect resolver configuration and network connectivity.

### Q9. How do you investigate a port conflict?

Use `ss -tulnp` or `lsof -i :PORT` to identify the process using the port.

### Q10. How do you investigate a Docker container that exits?

Use `docker ps -a`, `docker logs`, and `docker inspect` to investigate container state, exit code, and application errors.

### Q11. What do you check when an application works locally but is inaccessible externally?

Check application listening address, host firewall, cloud Security Group, network ACL, routes, and application logs.

### Q12. What is a root cause?

A root cause is the underlying reason responsible for the observed failure.

### Q13. Why should you avoid restarting services immediately?

A restart can temporarily hide the original problem, interrupt users, and remove useful evidence.

### Q14. What is the first step in production troubleshooting?

Understand the reported problem, affected components, and business impact before making changes.

### Q15. What should be included in an incident report?

Problem description, impact, evidence, confirmed root cause, resolution, verification, and preventive actions.

## 23. Key Takeaways

- Follow a structured troubleshooting methodology.
- Collect evidence before making changes.
- Investigate CPU, memory, disk, networking, and service health.
- Use system logs and application logs to identify errors.
- Understand the difference between confirmed facts and possible causes.
- Investigate Docker and application connectivity at the correct network layer.
- Avoid unnecessary restarts and destructive commands.
- Follow least-privilege security practices.
- Verify application functionality after fixing an issue.
- Document incidents and preventive actions.
