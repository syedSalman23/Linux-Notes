
# Linux Server Administration for DevOps Engineers

## 1. Introduction

Linux server administration is the process of managing, maintaining, securing, and troubleshooting Linux servers.

DevOps engineers regularly perform server administration tasks such as:

- Managing users and permissions.
- Installing software.
- Managing application services.
- Monitoring system resources.
- Managing storage.
- Configuring network access.
- Reviewing system logs.
- Automating repetitive tasks.
- Maintaining application availability.

### Example

Consider an Ubuntu EC2 instance running a Java application.

A DevOps engineer may need to:

1. Connect to the server using SSH.
2. Check the operating system and system resources.
3. Create an application user.
4. Install the required runtime.
5. Configure application directories.
6. Deploy the application.
7. Configure a systemd service.
8. Verify application connectivity.
9. Monitor logs and resource usage.
10. Troubleshoot application failures.

This document focuses on these practical administration activities.

---

## 2. Understand the Linux Server Environment

Before performing administration tasks, understand the server.

### Check the hostname

```bash
hostname
```

### Check operating system information

```bash
cat /etc/os-release
```

### Check kernel version

```bash
uname -r
```

### Check system architecture

```bash
uname -m
```

### Check uptime

```bash
uptime
```

### Check current date and time

```bash
date
```

### Check timezone and synchronization

```bash
timedatectl status
```

### Why These Commands Matter

They help identify:

- Which operating system is running.
- Which kernel is active.
- Which architecture the server uses.
- How long the server has been running.
- Whether the system time and timezone are configured correctly.

Accurate system time is important for logs, monitoring, authentication, and troubleshooting.

---

## 3. Manage Linux Users for Applications

Applications should generally run using dedicated Linux service accounts rather than unrestricted root access.

### 3.1 Create an Application User

On Ubuntu, one option is:

```bash
sudo adduser --system --group --no-create-home appuser
```

This creates a system account and a corresponding group without creating a home directory.

### 3.2 Verify the User

```bash
id appuser
```

### 3.3 Check the User's Login Shell

```bash
getent passwd appuser
```

For a service account, a non-interactive shell may be appropriate.

An example is:

```text
/usr/sbin/nologin
```

### 3.4 Why Use a Dedicated Application User?

Suppose a Java application runs as root.

If the application is compromised, the impact may be much greater because the process has extensive privileges.

Running it as a dedicated account limits the permissions available to the application.

The application user should receive only the access it requires.

---

## 4. Organize Application Directories

A consistent directory structure makes application administration easier.

Example:

```text
/opt/myapp/
├── releases/
├── current/
├── config/
└── logs/
```

Possible purposes:

| Directory | Purpose |
|---|---|
| `/opt/myapp/releases/` | Application release files |
| `/opt/myapp/current/` | Current deployed application |
| `/opt/myapp/config/` | Application configuration |
| `/opt/myapp/logs/` | Application logs, if file-based logging is used |

Create the directories:

```bash
sudo mkdir -p /opt/myapp/releases
sudo mkdir -p /opt/myapp/current
sudo mkdir -p /opt/myapp/config
sudo mkdir -p /opt/myapp/logs
```

Assign ownership where appropriate:

```bash
sudo chown -R appuser:appuser /opt/myapp
```

Set directory permissions:

```bash
sudo chmod 750 /opt/myapp
```

### Important

Do not assume every application needs the same directory permissions.

For example:

- The application user may need read access to configuration files.
- Only an administrator may need to modify deployment files.
- Log collection may require a separate group.
- Secrets may need more restrictive access.

Design permissions around the application's actual requirements.

---

## 5. Install and Manage Software

Linux servers often require packages such as:

- Java.
- Python.
- Git.
- Docker.
- Nginx.
- Monitoring agents.
- Database clients.

Ubuntu uses APT for package management.

### Refresh Package Metadata

```bash
sudo apt update
```

### Search for a Package

```bash
apt search nginx
```

### Install a Package

```bash
sudo apt install nginx
```

### Check Package Information

```bash
apt show nginx
```

### Check Installed Packages

```bash
dpkg -l nginx
```

### Remove a Package

```bash
sudo apt remove nginx
```

Removal should be performed only after confirming that the package is no longer required.

### Production Considerations

Before installing or upgrading packages:

1. Check the operating system version.
2. Review package dependencies.
3. Understand application compatibility.
4. Review proposed changes.
5. Follow the approved maintenance procedure.
6. Verify the application after changes.

Avoid making unplanned package changes on production servers.

---

## 6. Manage Linux Services with systemd

systemd is commonly used to manage Linux services.

A service may run an application in the background.

Examples:

- Nginx.
- MySQL.
- Docker.
- Jenkins.
- Custom Java applications.
- Monitoring agents.

### 6.1 Check Service Status

```bash
sudo systemctl status nginx
```

### 6.2 Start a Service

```bash
sudo systemctl start nginx
```

### 6.3 Stop a Service

```bash
sudo systemctl stop nginx
```

### 6.4 Restart a Service

```bash
sudo systemctl restart nginx
```

Restarting stops and starts the service. It may interrupt active connections.

Use it only when needed and approved.

### 6.5 Reload a Service

```bash
sudo systemctl reload nginx
```

Reloading asks the service to reload its configuration without a full restart, when that service supports reload.

### 6.6 Enable a Service at Boot

```bash
sudo systemctl enable nginx
```

### 6.7 Disable Automatic Startup

```bash
sudo systemctl disable nginx
```

This disables automatic startup at boot. It does not necessarily stop a currently running service.

### 6.8 Check Failed Services

```bash
systemctl --failed
```

### 6.9 List Running Services

```bash
systemctl list-units --type=service --state=running
```

---

## 7. Create a systemd Service for an Application

DevOps engineers often need to run custom applications as system services.

A systemd service provides a standard way to start, stop, and monitor an application.

### Example: Java Application

Suppose a Java application is stored at:

```text
/opt/myapp/current/application.jar
```

Create a service file:

```bash
sudo nano /etc/systemd/system/myapp.service
```

Add:

```ini
[Unit]
Description=My Java Application
After=network.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/myapp/current
ExecStart=/usr/bin/java -jar /opt/myapp/current/application.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Understand the Configuration

| Setting | Purpose |
|---|---|
| `Description` | Describes the service |
| `After` | Defines an ordering relationship |
| `Type=simple` | The process started by systemd is the main service process |
| `User` | Runs the application as this user |
| `Group` | Runs the application with this group |
| `WorkingDirectory` | Sets the application's working directory |
| `ExecStart` | Defines the application startup command |
| `Restart=on-failure` | Restarts the service after certain failures |
| `RestartSec` | Sets the delay before restarting |
| `WantedBy` | Defines the target used when enabling the service |

### Load the New Unit File

```bash
sudo systemctl daemon-reload
```

This tells systemd to reload its unit-file configuration.

### Start the Application

```bash
sudo systemctl start myapp
```

### Enable Startup at Boot

```bash
sudo systemctl enable myapp
```

### Check Service Status

```bash
sudo systemctl status myapp
```

### View Application Logs

```bash
sudo journalctl -u myapp -n 100
```

### Follow Logs in Real Time

```bash
sudo journalctl -u myapp -f
```

### Important

Before using this example:

- Confirm the Java executable path.
- Confirm the JAR file exists.
- Confirm `appuser` can read the application files.
- Confirm required environment variables are available.
- Validate the service in a test environment.

`After=network.target` establishes startup ordering. It does not guarantee that a remote database or API is already reachable.

---

## 8. Monitor System Resources

A DevOps engineer should regularly understand server resource usage.

Important resources include:

- CPU.
- Memory.
- Disk.
- Network.
- Processes.

### 8.1 Monitor CPU and Processes

```bash
top
```

This displays running processes and system resource information.

Press `q` to exit.

### 8.2 List Processes by CPU Usage

```bash
ps aux --sort=-%cpu | head
```

### 8.3 Monitor Memory

```bash
free -h
```

### 8.4 List Processes by Memory Usage

```bash
ps aux --sort=-%mem | head
```

### 8.5 Check Disk Space

```bash
df -h
```

### 8.6 Find Large Directories

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

This helps identify large directories under `/var`.

### 8.7 Check System Load

```bash
uptime
```

The load average represents runnable and uninterruptible tasks over time.

It is not the same as CPU utilization.

Interpret it alongside CPU count, CPU usage, and workload behavior.

---

## 9. Manage Storage for Applications

Applications may generate:

- Log files.
- Temporary files.
- Database files.
- Uploaded files.
- Backup files.
- Build artifacts.

Storage must be monitored to prevent application failures.

### Check Block Devices

```bash
lsblk
```

### Check Filesystem Usage

```bash
df -h
```

### Check Inode Usage

```bash
df -i
```

A filesystem can run out of inodes even when free disk space remains.

### Check a Directory's Size

```bash
du -sh /var/log
```

### Find Large Files

```bash
sudo find /var/log -type f -size +100M -print
```

### Production Considerations

When disk usage increases unexpectedly:

1. Identify the affected filesystem.
2. Identify large directories.
3. Identify large files.
4. Determine which application created them.
5. Review log rotation and retention.
6. Confirm whether cleanup is safe.
7. Make changes through an approved process.

Do not delete active application or database files to free disk space.

---

## 10. Manage Application Logs

Logs are essential for understanding application and server behavior.

Common log sources include:

- systemd journal.
- Application log files.
- Web server logs.
- Database logs.
- Authentication logs.
- Container logs.

### View Service Logs

```bash
sudo journalctl -u myapp
```

### View the Latest 100 Entries

```bash
sudo journalctl -u myapp -n 100
```

### Follow Logs

```bash
sudo journalctl -u myapp -f
```

### Filter by Time

```bash
sudo journalctl -u myapp --since "1 hour ago"
```

### View Errors

```bash
sudo journalctl -p err
```

### Common Nginx Log Locations on Ubuntu

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

View recent errors:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

### Log Management Practices

- Configure suitable log rotation.
- Define retention periods.
- Restrict access to sensitive logs.
- Avoid printing passwords and tokens.
- Monitor disk usage.
- Use centralized logging when appropriate.

---

## 11. Configure Scheduled Tasks with cron

cron is used to execute commands or scripts on a schedule.

Common use cases include:

- Backups.
- Cleanup jobs.
- Monitoring checks.
- Report generation.
- Scheduled maintenance tasks.

### Check Current User's Crontab

```bash
crontab -l
```

### Edit Current User's Crontab

```bash
crontab -e
```

### Example: Run a Script Every Day at 2 AM

```cron
0 2 * * * /home/ubuntu/scripts/backup.sh
```

### Understand the cron Format

```text
* * * * * command
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

### Example: Run Every Five Minutes

```cron
*/5 * * * * /home/ubuntu/scripts/health-check.sh
```

### Important cron Practices

- Use absolute paths.
- Ensure scripts have suitable permissions.
- Avoid depending on interactive shell configuration.
- Set required environment variables explicitly.
- Redirect output or use proper logging.
- Prevent overlapping executions when necessary.
- Monitor whether the scheduled task actually succeeds.

Cron jobs usually run with a limited environment compared with an interactive shell.

---

## 12. Manage Network Configuration

Linux servers need working network configuration to communicate with applications and infrastructure.

### Check IP Addresses

```bash
ip addr
```

### Check Network Interfaces

```bash
ip link
```

### Check Routing Table

```bash
ip route
```

### Check Listening Ports

```bash
sudo ss -tulnp
```

### Check DNS Resolution

```bash
getent hosts example.com
```

### Test HTTP Connectivity

```bash
curl -I https://example.com
```

### Test TCP Port Connectivity

```bash
nc -vz SERVER_IP 8080
```

Replace `SERVER_IP` and `8080` with the actual destination.

### Troubleshooting Approach

When an application cannot connect to another service, investigate:

1. Application configuration.
2. Destination hostname.
3. DNS resolution.
4. Destination IP address.
5. Listening port.
6. Network route.
7. Firewall rules.
8. Cloud network controls.
9. Destination service health.

Do not assume that every connection failure is caused by the firewall.

---

## 13. Manage SSH Access to Servers

SSH is commonly used for remote Linux administration.

### Connect to a Remote Server

```bash
ssh ubuntu@SERVER_IP
```

### Connect Using a Private Key

```bash
ssh -i my-key.pem ubuntu@SERVER_IP
```

### Copy a File to a Remote Server

```bash
scp application.jar ubuntu@SERVER_IP:/tmp/
```

### Copy a File from a Remote Server

```bash
scp ubuntu@SERVER_IP:/var/log/application.log .
```

### Use rsync for File Synchronization

```bash
rsync -avz ./application/ ubuntu@SERVER_IP:/opt/application/
```

### Important

- Protect private keys.
- Verify the remote server identity.
- Restrict SSH access.
- Use the correct remote user.
- Avoid copying secrets into public directories.
- Confirm destination paths before transferring files.

For production deployments, use controlled deployment procedures instead of manually copying files without version tracking.

---

## 14. Manage Background Processes

Applications may run as background processes.

### List Processes

```bash
ps aux
```

### Find a Process by Name

```bash
pgrep -af java
```

### Inspect a Process

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

### Send a Termination Signal

```bash
kill PID
```

This normally sends SIGTERM, which gives the process an opportunity to shut down gracefully.

### Force Termination

```bash
kill -9 PID
```

This sends SIGKILL and does not allow the process to perform normal cleanup.

Use SIGKILL only when necessary.

### Important

For applications managed by systemd, prefer the service manager:

```bash
sudo systemctl stop myapp
```

Avoid manually killing service processes unless there is a specific reason and you understand the consequences.

---

## 15. Automate Common Server Administration Tasks

Bash scripts can automate repeated server checks.

### Example: Server Health Check

Create a script:

```bash
nano server-health.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') $*"
}

log_info "Hostname"
hostname

log_info "System uptime"
uptime

log_info "Memory usage"
free -h

log_info "Disk usage"
df -h

log_info "Failed services"
systemctl --failed

log_info "Listening ports"
sudo ss -tulnp
```

Make it executable:

```bash
chmod +x server-health.sh
```

Run it:

```bash
./server-health.sh
```

### What This Script Does

It collects basic information about:

- Hostname.
- System uptime.
- Memory usage.
- Disk usage.
- Failed services.
- Listening ports.

It is an inspection script and does not modify service or firewall configuration.

For unattended execution, configure the required permissions and logging deliberately.

---

## 16. Server Administration in AWS EC2

An AWS EC2 Linux instance requires both operating system administration and cloud infrastructure management.

### Common Administration Activities

| Activity | Linux or AWS Tool |
|---|---|
| Remote access | SSH or Systems Manager |
| Instance identification | EC2 console or AWS CLI |
| User management | `adduser`, `usermod`, `id` |
| Package management | APT |
| Service management | systemd |
| Storage inspection | `lsblk`, `df`, `findmnt` |
| Network inspection | `ip`, `ss`, `getent` |
| Application logs | `journalctl`, application logs |
| Firewall management | UFW and AWS Security Groups |
| Patching | APT or Systems Manager Patch Manager |
| System monitoring | CloudWatch and Linux monitoring tools |

### Important EC2 Considerations

- Confirm the instance and environment before making changes.
- Use IAM roles for applications where appropriate.
- Restrict Security Group rules.
- Monitor storage consumption.
- Review instance resource limits.
- Maintain tested backups.
- Use approved maintenance procedures.

---

## 17. Production Server Administration Best Practices

Follow these practices when managing production Linux servers.

### Access Management

- Use individual accounts.
- Apply least privilege.
- Restrict sudo access.
- Protect SSH keys.
- Review account access regularly.

### Software Management

- Install software from trusted repositories.
- Track important package versions.
- Review updates before installing.
- Test changes before production deployment.

### Service Management

- Use systemd for long-running services.
- Define appropriate service users.
- Configure restart behavior carefully.
- Monitor service health.
- Inspect logs after changes.

### Storage Management

- Monitor filesystem usage.
- Monitor inode usage.
- Configure log rotation.
- Protect important application data.
- Test backup restoration.

### Network Management

- Expose only required ports.
- Monitor listening sockets.
- Restrict administrative access.
- Check DNS and routing.
- Review cloud firewall rules.

### Change Management

- Document changes.
- Back up important configuration.
- Use maintenance windows when required.
- Test rollback procedures.
- Verify the system after changes.

---

## 18. Practical Lab: Administer a Linux Server

Use your Ubuntu environment for these exercises.

These exercises focus primarily on inspection and safe administration.

### Step 1: Check System Information

```bash
hostname
cat /etc/os-release
uname -r
uptime
```

### Step 2: Check Users and Groups

```bash
whoami
id
groups
```

### Step 3: Check Running Services

```bash
systemctl list-units --type=service --state=running
```

### Step 4: Check Failed Services

```bash
systemctl --failed
```

### Step 5: Check Resource Usage

```bash
free -h
df -h
uptime
```

### Step 6: Check Listening Ports

```bash
sudo ss -tulnp
```

### Step 7: Check Logs

```bash
sudo journalctl -n 50
```

### Step 8: Check Network Configuration

```bash
ip addr
ip route
```

### Step 9: Check Package Updates

```bash
apt list --upgradable
```

### Step 10: Check Scheduled Tasks

```bash
crontab -l
```

### Step 11: Check Application Service

Replace `myapp` with an actual service name:

```bash
systemctl status myapp
```

### Lab Questions

1. What is the hostname of your server?
2. Which Linux version is installed?
3. Which user are you logged in as?
4. How many services are running?
5. Are any services in a failed state?
6. How much memory is available?
7. How much disk space is available?
8. Which ports are listening?
9. What is the default network route?
10. Are any package updates available?
11. Are there scheduled cron jobs?
12. Which application services require monitoring?

---

## 19. Common Linux Server Administration Interview Questions

**1. What is Linux server administration?**

It is the process of managing, maintaining, securing, and troubleshooting Linux servers.

**2. What is systemd?**

systemd is a system and service manager commonly used to manage Linux services and system startup.

**3. How do you check whether a service is running?**

```bash
systemctl status service_name
```

**4. What is the difference between start and enable?**

- `start` starts a service now.
- `enable` configures a service to start automatically at boot.

**5. What does daemon-reload do?**

It makes systemd reload unit-file configuration after service unit files have been added or modified.

**6. How do you check system resource usage?**

Use commands such as:

```bash
top
free -h
df -h
uptime
```

**7. How do you monitor application logs?**

```bash
journalctl -u application -f
```

**8. Why should applications run using dedicated users?**

Dedicated users reduce unnecessary privileges and limit the potential impact of application compromise.

**9. What is cron?**

cron is a scheduler used to execute commands and scripts at configured times.

**10. What is the difference between cron and systemd timers?**

Both schedule tasks. Cron uses crontab schedules, while systemd timers integrate scheduled execution with systemd services and related management features.

**11. How do you check listening ports?**

```bash
sudo ss -tulnp
```

**12. Why is disk monitoring important?**

A full filesystem can prevent applications from writing data, generating logs, or operating correctly.

**13. How do you troubleshoot a failed systemd service?**

Check its status, recent journal logs, configuration, dependencies, permissions, and required resources.

**14. Why should production changes be documented?**

Documentation helps with accountability, troubleshooting, auditing, and recovery.

**15. Why should manual process termination be avoided when systemd manages the application?**

The service manager should control the application's lifecycle. Manual termination may interfere with service supervision and cleanup behavior.

---

## 20. Key Takeaways

- Linux server administration involves managing the complete operating environment.
- Understand the server before changing its configuration.
- Use dedicated service accounts for applications.
- Organize application directories carefully.
- Use APT to manage Ubuntu software.
- Use systemd to manage services.
- Monitor CPU, memory, disk, and network resources.
- Use journalctl to investigate service logs.
- Use cron or systemd timers for scheduled automation.
- Check network routes, DNS, and listening ports when troubleshooting.
- Protect SSH access and application secrets.
- Follow controlled production change procedures.
- Document and verify important administrative changes.

**Final takeaway:** A DevOps engineer should be able to manage a Linux server safely, understand its services and resources, deploy applications, and troubleshoot problems without making unnecessary production changes.
