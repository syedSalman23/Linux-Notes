
# Linux System Troubleshooting Methodology

## 1. Introduction

Linux troubleshooting is the process of identifying, investigating, and resolving problems in a Linux system.

As a DevOps Engineer, you may face problems such as:

- Server is not reachable.
- Application is not starting.
- High CPU usage.
- High memory usage.
- Disk space is full.
- Network connectivity failure.
- SSH connection failure.
- Docker container is not running.
- Kubernetes application is not responding.

The most important troubleshooting skill is finding the actual cause instead of guessing.

## 2. Troubleshooting Methodology

Follow a structured troubleshooting process.

```text
Identify the Problem
        |
        v
Collect Information
        |
        v
Check System Status
        |
        v
Investigate Possible Causes
        |
        v
Identify Root Cause
        |
        v
Apply a Controlled Fix
        |
        v
Verify the Result
        |
        v
Document the Findings
```

### Step 1: Identify the Problem

Understand what is failing.

Example:

```text
Application is not responding.
```

Questions to investigate:

- Is the entire server unreachable?
- Is only the application failing?
- Is the problem affecting all users?
- Did the problem start after a deployment?
- Is the problem continuous or intermittent?

Do not assume the cause before collecting evidence.

### Step 2: Collect Information

Collect relevant information before making changes.

Useful commands:

```bash
date
hostname
uptime
who
```

Purpose:

| Command | Purpose |
|---|---|
| `date` | Check system date and time |
| `hostname` | Identify the server |
| `uptime` | Check uptime and load averages |
| `who` | Check currently logged-in users |

Also collect:

- Error messages.
- Application logs.
- Recent deployment information.
- Recent configuration changes.
- System resource usage.

### Step 3: Check System Status

Check whether the system is healthy.

```bash
uptime
free -h
df -h
```

These commands provide information about:

- System load.
- Memory usage.
- Filesystem usage.

Check running processes:

```bash
ps aux
```

Check listening network ports:

```bash
sudo ss -tulnp
```

### Step 4: Investigate Possible Causes

Use the collected information to investigate possible causes.

For example, if an application is not responding, investigate:

- Application process.
- Application logs.
- Listening port.
- Network connectivity.
- Firewall rules.
- Database connectivity.
- CPU and memory usage.

Separate confirmed facts from possible causes.

### Step 5: Identify the Root Cause

The root cause is the underlying reason for the problem.

Example:

**Symptom:**

Application is not responding.

**Confirmed observation:**

The application service is inactive.

**Possible causes:**

- Application crashed.
- Configuration error.
- Missing dependency.
- Resource exhaustion.

Inspect service logs and application output to determine which explanation is supported by evidence.

### Step 6: Apply a Controlled Fix

Once the cause is understood:

1. Identify the correct fix.
2. Understand its impact.
3. Check whether a backup or rollback plan is needed.
4. Apply the smallest appropriate change.
5. Avoid unrelated changes.

### Step 7: Verify the Result

After applying the fix, verify the system.

Examples:

```bash
sudo systemctl status SERVICE_NAME
```

```bash
curl -I http://localhost
```

```bash
df -h
```

```bash
free -h
```

Check application behavior and logs as well.

### Step 8: Document the Findings

Record:

- Problem description.
- Impact.
- Evidence collected.
- Root cause.
- Fix applied.
- Verification results.
- Preventive actions.

Documentation helps prevent the same problem from happening again.

## 3. Check Overall Linux Server Health

Start with basic system information.

### 3.1 Check Uptime and Load Average

```bash
uptime
```

Example:

```text
14:30:00 up 10 days,  2:15,  2 users, load average: 0.50, 0.80, 1.10
```

The load averages represent the system's average load over:

- Last 1 minute.
- Last 5 minutes.
- Last 15 minutes.

Load average is not simply CPU utilization.

It includes runnable tasks and tasks in uninterruptible sleep, commonly associated with I/O waits.

Interpretation depends on the number of CPU cores and workload.

### 3.2 Check CPU Information

```bash
lscpu
```

Displays:

- CPU architecture.
- Number of CPUs.
- CPU model.
- CPU cores.
- Threads.
- Virtualization information.

### 3.3 Check Memory

```bash
free -h
```

Important columns:

| Column | Meaning |
|---|---|
| `total` | Total memory |
| `used` | Memory currently used |
| `free` | Completely unused memory |
| `shared` | Memory used by shared memory |
| `buff/cache` | Buffers and cache |
| `available` | Estimated memory available for new applications |

Do not treat low `free` memory alone as a problem. Linux uses available memory for caching.

### 3.4 Check Disk Space

```bash
df -h
```

Displays filesystem usage.

Check inode usage:

```bash
df -i
```

A filesystem can run out of inodes even when some disk space remains.

### 3.5 Check Running Processes

```bash
ps aux
```

Displays running processes.

For an interactive process monitor:

```bash
top
```

Press `q` to exit.

## 4. Troubleshooting High CPU Usage

### Symptoms

- Server responds slowly.
- Application requests take longer.
- CPU utilization is high.
- Processes consume excessive CPU.

### Step 1: Check CPU Usage

```bash
top
```

### Step 2: Identify CPU-Heavy Processes

```bash
ps aux --sort=-%cpu | head -n 10
```

This displays the processes with the highest CPU usage.

### Step 3: Investigate the Process

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

### Step 4: Check Process Details

```bash
top -p PID
```

### Step 5: Review Application Logs

For a systemd service:

```bash
sudo journalctl -u SERVICE_NAME -n 100
```

### Possible Causes

- Application loop or inefficient code.
- High request volume.
- Background jobs.
- Unexpected processes.
- Resource-intensive operations.

Do not terminate a process before understanding its purpose and impact.

## 5. Troubleshooting High Memory Usage

### Symptoms

- Application becomes slow.
- Processes are terminated unexpectedly.
- Server experiences memory pressure.
- Swap usage increases.

### Step 1: Check Memory

```bash
free -h
```

### Step 2: Identify Memory-Heavy Processes

```bash
ps aux --sort=-%mem | head -n 10
```

### Step 3: Check Swap

```bash
swapon --show
```

### Step 4: Investigate Kernel OOM Messages

```bash
sudo journalctl -k | grep -i -E "out of memory|oom|killed process"
```

### Possible Causes

- Application memory leak.
- Too many processes.
- Insufficient RAM.
- Large workloads.
- Incorrect application resource limits.

Do not assume that high memory usage automatically means a memory leak.

## 6. Troubleshooting Disk Space Problems

### Symptoms

- Application cannot write files.
- Database operations fail.
- Logs cannot be written.
- System reports no space left on device.

### Step 1: Check Disk Usage

```bash
df -h
```

### Step 2: Check Inodes

```bash
df -i
```

### Step 3: Identify Large Directories

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

This displays the sizes of top-level directories on the root filesystem.

The `-x` option prevents crossing filesystem boundaries.

### Step 4: Find Large Files

```bash
sudo find /var -type f -size +100M
```

### Step 5: Check Deleted Files Still Held Open

```bash
sudo lsof +L1
```

A deleted file can continue consuming disk space while a process still holds it open.

Investigate the owning process before taking action.

### Possible Causes

- Large log files.
- Application-generated files.
- Docker image or container storage.
- Database growth.
- Deleted files still held open.
- Inode exhaustion.

Do not delete unknown files from production systems.

## 7. Troubleshooting Network Problems

### Symptoms

- Server cannot access external services.
- Application cannot connect to a database.
- SSH connection fails.
- API requests time out.
- DNS resolution fails.

### Step 1: Check Network Interfaces

```bash
ip addr
```

### Step 2: Check Routing

```bash
ip route
```

### Step 3: Check DNS Resolution

```bash
getent hosts example.com
```

### Step 4: Check Connectivity

```bash
ping -c 4 8.8.8.8
```

### Step 5: Check Application Port

```bash
sudo ss -tulnp
```

### Step 6: Test a TCP Connection

```bash
nc -vz SERVER_IP PORT
```

Replace the values with the actual destination IP and port.

### Step 7: Test an HTTP Endpoint

```bash
curl -v http://example.com
```

### Possible Causes

- Incorrect IP configuration.
- Missing route.
- DNS resolution failure.
- Firewall restrictions.
- Service not listening.
- AWS Security Group or Network ACL rules.
- Application configuration problems.

A failed ping does not necessarily mean the destination server is unavailable. ICMP traffic may be blocked.

## 8. Troubleshooting Failed Services

### Step 1: Check Service Status

```bash
sudo systemctl status nginx
```

### Step 2: Check Service Logs

```bash
sudo journalctl -u nginx -n 100
```

### Step 3: Follow Logs

```bash
sudo journalctl -u nginx -f
```

### Step 4: Validate Configuration

For Nginx:

```bash
sudo nginx -t
```

### Step 5: Check Listening Ports

```bash
sudo ss -tulnp
```

### Possible Causes

- Invalid configuration.
- Port already in use.
- Permission problems.
- Missing dependencies.
- Application startup failure.
- Incorrect environment variables.

Do not restart the service before collecting relevant diagnostic information, especially on production servers.

## 9. Troubleshooting SSH Connection Problems

### Symptoms

```text
ssh: connect to host SERVER_IP port 22: Connection timed out
```

This indicates that the SSH connection attempt did not complete within the timeout period.

Possible causes include:

- Network connectivity issue.
- Security Group restrictions.
- Network ACL restrictions.
- Firewall rules.
- Incorrect routing.
- SSH service not reachable.

Another example:

```text
Permission denied (publickey).
```

This indicates an authentication failure.

Possible causes include:

- Incorrect username.
- Wrong private key.
- Public key missing from `authorized_keys`.
- Incorrect SSH permissions.
- Server authentication configuration.

### Troubleshooting Commands

Check SSH service:

```bash
sudo systemctl status ssh
```

Check listening port:

```bash
sudo ss -tulnp | grep ':22'
```

Check authentication logs:

```bash
sudo tail -n 50 /var/log/auth.log
```

From your local machine, use:

```bash
ssh -v -i my-key.pem ubuntu@SERVER_IP
```

The `-v` option provides verbose connection details.

## 10. Troubleshooting Application Connectivity

Example:

```text
ECONNREFUSED 127.0.0.1:3306
```

This means the connection attempt to `127.0.0.1` on port `3306` was refused.

### Step 1: Understand the Application Environment

Identify:

- Where the application runs.
- Where the database runs.
- Whether they run on the host or in containers.
- Which hostname and port the application uses.

### Step 2: Check the Application Configuration

Inspect the configured database host and port.

For example:

```text
DB_HOST=mysql
DB_PORT=3306
```

The hostname must match the actual network configuration.

### Step 3: Check Database Listening Port

On the relevant host or container:

```bash
sudo ss -tulnp | grep ':3306'
```

### Step 4: Check Docker Containers

```bash
sudo docker ps -a
```

### Step 5: Check Docker Networks

```bash
sudo docker network ls
```

### Step 6: Inspect Container Network Configuration

```bash
sudo docker inspect CONTAINER_NAME
```

### Important

Inside a container, `127.0.0.1` refers to that container itself.

If the application and MySQL run in separate containers, the application normally connects using the MySQL service name on a shared Docker network.

Do not assume that the database is stopped based only on `ECONNREFUSED`.

## 11. Check System Logs During Troubleshooting

Useful commands:

```bash
sudo journalctl -p err -b
```

Displays error and more severe journal entries from the current boot.

```bash
sudo journalctl -k -b
```

Displays kernel logs from the current boot.

```bash
sudo journalctl --since "30 minutes ago"
```

Displays journal entries from the last 30 minutes.

```bash
sudo tail -n 100 /var/log/syslog
```

Displays the latest 100 lines of the Ubuntu system log, if available.

## 12. Troubleshooting Production Servers Safely

Production troubleshooting requires additional care.

Before making changes:

1. Understand the impact.
2. Collect logs and diagnostic output.
3. Identify affected services.
4. Check whether users are impacted.
5. Understand dependencies.
6. Prepare a rollback plan.
7. Apply one controlled change.
8. Verify the result.

### Avoid These Actions

Do not blindly:

- Run `chmod -R 777`.
- Delete unknown system files.
- Kill processes without understanding them.
- Restart production services without checking impact.
- Flush firewall rules remotely.
- Delete Docker volumes.
- Remove database files.
- Disable security controls to bypass an error.

Use evidence and follow an approved change process.

## 13. Important Troubleshooting Commands

| Command | Purpose |
|---|---|
| `uptime` | Check uptime and load average |
| `lscpu` | Display CPU information |
| `free -h` | Check memory |
| `df -h` | Check filesystem usage |
| `df -i` | Check inode usage |
| `ps aux` | List processes |
| `top` | Monitor processes |
| `ip addr` | Check network interfaces |
| `ip route` | Check routing table |
| `ss -tulnp` | Check listening ports |
| `getent hosts HOSTNAME` | Check hostname resolution |
| `curl -v URL` | Troubleshoot HTTP connections |
| `nc -vz HOST PORT` | Test TCP connectivity |
| `systemctl status SERVICE` | Check service status |
| `journalctl -u SERVICE` | View service logs |
| `journalctl -p err -b` | View current boot errors |
| `dmesg` | View kernel messages |
| `lsof +L1` | Identify open deleted files |

## 14. Practical Exercises

### Exercise 1: Check Server Health

Run:

```bash
hostname
uptime
free -h
df -h
```

Tasks:

1. Identify the hostname.
2. Check system uptime.
3. Understand load average.
4. Check available memory.
5. Identify filesystem usage.

### Exercise 2: Find High CPU Processes

Run:

```bash
ps aux --sort=-%cpu | head -n 10
```

Tasks:

1. Identify the highest CPU-consuming process.
2. Identify its PID.
3. Check its command.
4. Understand why investigating the process matters before terminating it.

### Exercise 3: Find Large Files

Run:

```bash
sudo find /var/log -type f -size +10M
```

Tasks:

1. Identify large log files.
2. Check their sizes.
3. Investigate why they are growing.
4. Review log rotation configuration.

### Exercise 4: Investigate a Service

Run:

```bash
sudo systemctl status ssh
```

Then:

```bash
sudo journalctl -u ssh -n 30
```

Tasks:

1. Check the SSH service state.
2. Inspect recent logs.
3. Identify any error messages.

### Exercise 5: Test Network Connectivity

Run:

```bash
ip addr
ip route
getent hosts example.com
```

Then:

```bash
curl -I https://example.com
```

Tasks:

1. Identify network interfaces.
2. Check the default route.
3. Verify DNS resolution.
4. Test HTTPS connectivity.

## 15. Interview Questions and Answers

### Q1. What is Linux troubleshooting?

Linux troubleshooting is the process of identifying, investigating, and resolving problems affecting a Linux system.

### Q2. How do you check overall Linux server health?

Use:

```bash
uptime
free -h
df -h
ps aux
```

### Q3. How do you identify high CPU-consuming processes?

```bash
ps aux --sort=-%cpu | head -n 10
```

### Q4. How do you identify high memory-consuming processes?

```bash
ps aux --sort=-%mem | head -n 10
```

### Q5. How do you troubleshoot disk space problems?

Check filesystem usage, inode usage, large directories, large files, and log retention.

### Q6. How do you troubleshoot a failed systemd service?

Check service status, inspect journal logs, validate configuration, and investigate dependencies.

### Q7. What is root cause analysis?

Root cause analysis is the process of identifying the underlying reason for a problem rather than only addressing its symptoms.

### Q8. What is the difference between a symptom and a root cause?

A symptom is an observable problem. The root cause is the underlying reason that produced the problem.

### Q9. How do you troubleshoot a network connectivity issue?

Check interfaces, routes, DNS resolution, firewall rules, listening ports, and connectivity to the destination.

### Q10. How do you troubleshoot a Docker application failure?

Inspect container status, container logs, configuration, network connectivity, and dependencies.

### Q11. Why should you collect logs before restarting a service?

Restarting may change the system state and make some diagnostic evidence harder to investigate. Collecting logs first helps preserve useful information.

### Q12. What is a rollback plan?

A rollback plan describes how to safely return a system or configuration to its previous working state if a change causes problems.

## 16. Key Takeaways

- Follow a structured troubleshooting process.
- Identify the problem before changing anything.
- Collect evidence from logs and system commands.
- Check CPU, memory, disk, processes, and networking.
- Investigate possible causes instead of assuming the root cause.
- Apply the smallest appropriate fix.
- Verify the result after making changes.
- Document the incident and preventive actions.
- Use extra care when troubleshooting production servers.
