
# Linux Log Rotation and Log Management

## 1. Introduction

Linux applications and services continuously generate log files.

Over time, log files can become very large and consume disk space.

Example:

```text
/var/log/
├── syslog
├── auth.log
├── kern.log
├── nginx/
│   ├── access.log
│   └── error.log
└── mysql/
    └── error.log
```

If logs are not managed properly, they can cause:

- Disk space exhaustion.
- Application failures.
- Service interruptions.
- Difficulty investigating incidents.
- Increased storage costs.

Linux uses log management tools such as `logrotate` to control log file growth.

## 2. What Is Log Rotation?

Log rotation is the process of managing log files by:

1. Renaming or moving the current log file.
2. Creating a new log file.
3. Compressing older logs.
4. Removing logs after a configured retention period.

Example:

Before rotation:

```text
application.log
```

After rotation:

```text
application.log
application.log.1
application.log.2.gz
application.log.3.gz
```

Explanation:

| File | Meaning |
|---|---|
| `application.log` | Current log |
| `application.log.1` | Most recently rotated log |
| `application.log.2.gz` | Older compressed log |
| `application.log.3.gz` | Even older compressed log |

The exact filenames depend on the logrotate configuration.

## 3. What Is logrotate?

`logrotate` is a Linux utility used to automatically manage log files.

It supports:

- Daily, weekly, and monthly rotation.
- File compression.
- Retention policies.
- File permissions and ownership.
- Creating new log files.
- Running scripts before or after rotation.

Check whether logrotate is installed:

```bash
logrotate --version
```

On Ubuntu, install it if necessary:

```bash
sudo apt update
sudo apt install logrotate
```

Check its executable location:

```bash
which logrotate
```

## 4. Important logrotate Configuration Files

The main configuration locations are:

```text
/etc/logrotate.conf
/etc/logrotate.d/
```

### 4.1 Main Configuration File

```bash
sudo cat /etc/logrotate.conf
```

This file contains global log rotation settings.

### 4.2 Application-Specific Configuration

```bash
ls -l /etc/logrotate.d/
```

This directory contains individual configuration files for applications and services.

Example:

```text
/etc/logrotate.d/
├── alternatives
├── apt
├── dpkg
├── rsyslog
└── nginx
```

The exact files depend on installed packages.

### 4.3 View an Application Configuration

```bash
sudo cat /etc/logrotate.d/nginx
```

This displays the Nginx log rotation configuration, if present.

## 5. Important logrotate Directives

Consider this example:

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

Explanation:

| Directive | Purpose |
|---|---|
| `daily` | Rotate daily |
| `weekly` | Rotate weekly |
| `monthly` | Rotate monthly |
| `rotate 7` | Retain 7 rotated files |
| `compress` | Compress rotated files |
| `delaycompress` | Delay compression until the next rotation |
| `missingok` | Do not report an error if the log file is missing |
| `notifempty` | Do not rotate an empty log file |
| `create` | Create a new log file after rotation |
| `size` | Rotate when the file reaches a configured size |
| `maxsize` | Rotate when the file exceeds a size limit, subject to the rotation check |
| `minsize` | Rotate only when the file reaches the minimum size |
| `dateext` | Use dates in rotated filenames |
| `dateformat` | Customize date suffix format |
| `sharedscripts` | Run scripts once for the whole matching log group |
| `postrotate` | Run commands after rotation |

Important:

`rotate 7` does not always mean seven days of logs. It means seven rotated files. The actual retention period depends on the rotation frequency.

## 6. Common logrotate Configuration Examples

### 6.1 Daily Rotation

```text
/var/log/myapp/application.log {
    daily
    rotate 7
}
```

Rotates the log daily and retains seven rotated files.

### 6.2 Weekly Rotation

```text
/var/log/myapp/application.log {
    weekly
    rotate 4
}
```

Rotates weekly and retains four rotated files.

### 6.3 Compression

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    compress
}
```

Compresses rotated log files to save disk space.

### 6.4 Do Not Rotate Empty Logs

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    notifempty
}
```

Skips rotation when the log file is empty.

### 6.5 Create a New Log File

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    create 0640 appuser adm
}
```

Creates a new log file with the specified permissions and ownership.

The user and group must exist, and the application must be able to write to the file.

## 7. How logrotate Works

A simplified workflow:

```text
logrotate runs
       |
       v
Reads configuration
       |
       v
Checks log files
       |
       v
Checks rotation conditions
       |
       v
Rotates matching files
       |
       v
Creates new log files if configured
       |
       v
Compresses old logs if configured
       |
       v
Removes expired rotated logs
```

Logrotate normally uses a state file to track the last rotation time.

On Ubuntu, inspect it with:

```bash
sudo cat /var/lib/logrotate/status
```

The state file helps logrotate determine whether a file is due for rotation.

## 8. Test logrotate Configuration

Before applying a configuration, test it.

### 8.1 Debug Mode

```bash
sudo logrotate -d /etc/logrotate.conf
```

This displays what logrotate would do without changing log files.

It is useful for checking configuration and rotation decisions.

### 8.2 Verbose Mode

```bash
sudo logrotate -v /etc/logrotate.conf
```

Displays detailed information about the operation.

This can perform actual rotations.

### 8.3 Force Rotation

```bash
sudo logrotate -f /etc/logrotate.conf
```

Forces rotation regardless of normal timing conditions.

Important:

This changes log files. Do not run it casually on production systems.

### 8.4 Check Configuration Syntax

```bash
sudo logrotate -d /etc/logrotate.conf
```

Review the output for configuration errors.

Debug mode does not modify the log files.

## 9. How logrotate Runs Automatically

On Ubuntu, logrotate is commonly scheduled through a systemd timer or cron, depending on the installation.

Check the systemd timer:

```bash
systemctl status logrotate.timer
```

Check the next scheduled execution:

```bash
systemctl list-timers logrotate.timer
```

Check the service:

```bash
systemctl status logrotate.service
```

Inspect logrotate execution logs:

```bash
sudo journalctl -u logrotate.service
```

Some systems use cron instead.

Check:

```bash
ls -l /etc/cron.daily/logrotate
```

The actual scheduling mechanism depends on the system configuration.

## 10. What Happens If Logs Are Not Rotated?

Suppose an application generates 500 MB of logs every day.

Without rotation:

```text
Day 1  = 500 MB
Day 2  = 1 GB
Day 3  = 1.5 GB
Day 4  = 2 GB
```

Over time, log files can consume all available disk space.

Possible consequences:

- Applications cannot write logs.
- Databases may fail to write data.
- Services may become unstable.
- Package operations may fail.
- The operating system may become difficult to manage.

Monitor disk usage:

```bash
df -h
```

Find large log files:

```bash
sudo du -ah /var/log | sort -h | tail -n 20
```

Check the largest files:

```bash
sudo find /var/log -type f -printf '%s %p\n' | sort -n | tail -n 20
```

## 11. Troubleshoot Log Files That Consume Disk Space

### Step 1: Check Filesystem Usage

```bash
df -h
```

Identify filesystems with high usage.

### Step 2: Check Log Directory Usage

```bash
sudo du -sh /var/log
```

Displays the total size of `/var/log`.

### Step 3: Find Large Log Files

```bash
sudo find /var/log -type f -size +100M -ls
```

Finds files larger than 100 MB.

### Step 4: Inspect the Log File

```bash
sudo tail -n 100 /var/log/syslog
```

Review recent entries.

### Step 5: Check Logrotate Configuration

```bash
sudo cat /etc/logrotate.conf
```

```bash
ls -l /etc/logrotate.d/
```

### Step 6: Check Rotation Status

```bash
sudo cat /var/lib/logrotate/status
```

### Step 7: Check Rotation Logs

```bash
sudo journalctl -u logrotate.service
```

### Step 8: Investigate the Application

If a log file grows very quickly, investigate why the application is generating so many messages.

Possible reasons:

- Repeated application errors.
- Debug logging enabled in production.
- Failed connection retry loops.
- Excessive request logging.
- Repeated authentication failures.

Do not simply delete logs without investigating the cause.

## 12. Important: Deleted Log Files Can Still Consume Disk Space

A common Linux troubleshooting situation occurs when a large log file is deleted while a process still has it open.

Linux may continue using disk space for the deleted file until the process closes its file descriptor.

### 12.1 Find Deleted Files Still Open

```bash
sudo lsof +L1
```

This lists open files that have been unlinked from the filesystem.

### 12.2 Identify the Process

Review the output for:

- Process name.
- PID.
- File descriptor.
- File size.
- Deleted file path.

### 12.3 Investigate the Application

Determine whether the application supports reopening its log file.

Some applications can reopen logs through a documented reload signal or service-specific command.

Do not kill or restart production processes without understanding the impact.

## 13. Application Log Rotation

Applications often manage their own logs or integrate with system log management.

For example:

### 13.1 Nginx

Common log locations:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

Check configuration:

```bash
sudo cat /etc/logrotate.d/nginx
```

### 13.2 MySQL

MySQL logging depends on its configuration.

Possible logs include:

- Error log.
- General query log.
- Slow query log.

Check the configured log paths before creating a rotation policy.

### 13.3 Custom Application

Example log location:

```text
/var/log/myapp/application.log
```

A logrotate configuration could be:

```text
/var/log/myapp/application.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 appuser adm
}
```

This is an example. Confirm the application's user, group, and log reopening behavior before using it.

## 14. Important: Application File Handling After Rotation

A common problem occurs when logrotate renames a log file but the application continues writing to the old file descriptor.

The application may continue writing to the rotated file instead of the newly created log file.

This can cause:

- Missing entries in the new log file.
- Continued disk usage by the old file.
- Confusion during troubleshooting.

Possible solutions include:

- Configure the application to reopen its log file.
- Use a documented reload signal.
- Use a supported `postrotate` script.
- Use a logging system designed for centralized log handling.

Example configuration structure:

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 0640 appuser adm

    postrotate
        # Add an application-specific log reopen command here.
    endscript
}
```

The actual command must depend on the application.

Do not copy an arbitrary reload command into production.

## 15. Log Management in Docker

Docker containers can generate logs through their standard output and standard error streams.

Docker logging drivers control how container logs are handled.

Check the logging driver:

```bash
sudo docker info --format '{{.LoggingDriver}}'
```

Inspect a container's logging configuration:

```bash
sudo docker inspect --format '{{.HostConfig.LogConfig}}' CONTAINER_NAME
```

View container logs:

```bash
sudo docker logs CONTAINER_NAME
```

View recent logs:

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

Follow logs:

```bash
sudo docker logs -f CONTAINER_NAME
```

### Docker Log Growth

With the default `json-file` logging driver, logs can consume disk space if rotation is not configured.

Example Docker daemon configuration:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Explanation:

| Setting | Purpose |
|---|---|
| `max-size` | Maximum size of an individual log file |
| `max-file` | Maximum number of log files retained |

Important:

Docker daemon logging configuration affects newly created containers. Existing containers may need to be recreated for the new settings to take effect.

Do not change daemon configuration or restart Docker on a production server without a maintenance plan.

## 16. Log Management in Kubernetes

Kubernetes commonly captures container standard output and standard error.

Useful commands:

### View Pod Logs

```bash
kubectl logs POD_NAME
```

### View Logs from a Specific Container

```bash
kubectl logs POD_NAME -c CONTAINER_NAME
```

### View Previous Container Logs

```bash
kubectl logs POD_NAME --previous
```

Useful when a container has restarted and its previous logs are still available.

### Follow Pod Logs

```bash
kubectl logs -f POD_NAME
```

Kubernetes node-level log rotation and retention depend on the container runtime and kubelet configuration.

For long-term storage and searching, organizations commonly use centralized logging solutions.

## 17. Centralized Log Management

Centralized logging collects logs from multiple servers and applications into one location.

Example architecture:

```text
EC2 Instance 1 ----\
EC2 Instance 2 -----\
Docker Containers ---+----> Log Collector
Kubernetes Pods -----/           |
Application Logs ---/            v
                            Log Storage
                                 |
                                 v
                         Search and Dashboard
```

Benefits:

- Search logs from multiple servers.
- Investigate incidents faster.
- Monitor application errors.
- Retain logs centrally.
- Build alerts from log patterns.

Common technologies include:

- Grafana Loki.
- Elasticsearch.
- Fluent Bit.
- Fluentd.
- OpenSearch.
- AWS CloudWatch Logs.

## 18. Log Management in AWS

AWS provides CloudWatch Logs for centralized log collection and monitoring.

Common workflow:

```text
EC2 Instance
     |
     v
CloudWatch Agent
     |
     v
CloudWatch Logs
     |
     v
Log Groups and Log Streams
     |
     v
Search, Metrics and Alarms
```

Important concepts:

| Term | Meaning |
|---|---|
| Log Group | Collection of related log streams |
| Log Stream | Sequence of log events from a source |
| Log Event | Individual log entry |
| Retention | How long log events are stored |
| CloudWatch Agent | Agent that can collect system and application logs |

Example use cases:

- Collect `/var/log/syslog`.
- Collect application logs.
- Monitor authentication failures.
- Search application errors.
- Create metric filters and alarms.

CloudWatch Agent configuration, IAM permissions, network connectivity, and log group retention must be configured correctly.

## 19. Practical Exercises

### Exercise 1: Inspect Logrotate

Run:

```bash
logrotate --version
```

```bash
sudo cat /etc/logrotate.conf
```

Tasks:

1. Identify the installed logrotate version.
2. Review global settings.
3. Understand the rotation frequency.

### Exercise 2: Inspect Application Configurations

Run:

```bash
ls -l /etc/logrotate.d/
```

Tasks:

1. Identify available application configurations.
2. Open one configuration.
3. Identify its rotation and retention settings.

### Exercise 3: Test Configuration

Run:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Tasks:

1. Review the debug output.
2. Identify which logs are considered for rotation.
3. Look for configuration errors.

### Exercise 4: Find Large Logs

Run:

```bash
sudo du -sh /var/log
```

Then:

```bash
sudo find /var/log -type f -size +50M -ls
```

Tasks:

1. Identify large log files.
2. Check their purpose.
3. Investigate why they are growing.

### Exercise 5: Inspect Docker Logging

If Docker is installed, run:

```bash
sudo docker info --format '{{.LoggingDriver}}'
```

Then:

```bash
sudo docker ps
```

Tasks:

1. Identify the Docker logging driver.
2. Select a running container.
3. Inspect its logging configuration.

Do not change Docker configuration as part of this exercise.

## 20. Interview Questions and Answers

### Q1. What is log rotation?

Log rotation is the process of managing growing log files by renaming, compressing, and removing older files according to a configured policy.

### Q2. What is logrotate?

`logrotate` is a Linux utility used to automatically rotate, compress, and manage log files.

### Q3. Where is the main logrotate configuration?

```text
/etc/logrotate.conf
```

### Q4. Where are application-specific logrotate configurations stored?

```text
/etc/logrotate.d/
```

### Q5. What does `rotate 7` mean?

It retains seven rotated log files. It does not necessarily mean seven days.

### Q6. What does `compress` do?

It compresses rotated log files to reduce storage usage.

### Q7. What is `delaycompress`?

It delays compression of the most recently rotated log until a later rotation cycle.

### Q8. What does `missingok` do?

It prevents logrotate from reporting an error when a configured log file is missing.

### Q9. What does `notifempty` do?

It skips rotation when the log file is empty.

### Q10. How do you test logrotate configuration without changing logs?

```bash
sudo logrotate -d /etc/logrotate.conf
```

### Q11. How do you force log rotation?

```bash
sudo logrotate -f /etc/logrotate.conf
```

This can modify log files, so use it carefully.

### Q12. Why can deleting a log file fail to free disk space?

A process may still have the deleted file open. The disk space is released after the process closes the file descriptor.

### Q13. How do you find deleted files that are still open?

```bash
sudo lsof +L1
```

### Q14. How do you troubleshoot a rapidly growing log file?

Check disk usage, identify the large file, inspect its contents, investigate the application generating it, and review its rotation configuration.

### Q15. What is centralized logging?

Centralized logging collects logs from multiple servers and applications into a common system for searching, monitoring, and troubleshooting.

## 21. Important Commands Reference

| Command | Purpose |
|---|---|
| `logrotate --version` | Check logrotate version |
| `cat /etc/logrotate.conf` | View main configuration |
| `ls /etc/logrotate.d/` | List application configurations |
| `logrotate -d` | Test configuration in debug mode |
| `logrotate -v` | Run with verbose output |
| `logrotate -f` | Force rotation |
| `cat /var/lib/logrotate/status` | View rotation state |
| `systemctl status logrotate.timer` | Check systemd timer |
| `systemctl list-timers logrotate.timer` | Check scheduled execution |
| `journalctl -u logrotate.service` | Inspect service logs |
| `df -h` | Check filesystem usage |
| `du -sh /var/log` | Check log directory size |
| `find /var/log -type f -size +100M -ls` | Find large log files |
| `lsof +L1` | Find open deleted files |
| `docker logs CONTAINER_NAME` | View Docker logs |
| `kubectl logs POD_NAME` | View Kubernetes pod logs |

## 22. Key Takeaways

- Log files grow continuously as applications and services run.
- Log rotation prevents uncontrolled log growth.
- `logrotate` manages rotation, compression, and retention.
- `/etc/logrotate.conf` contains global settings.
- `/etc/logrotate.d/` contains application-specific configurations.
- Use debug mode before applying configuration changes.
- Investigate rapidly growing logs instead of simply deleting them.
- Deleted files may continue consuming disk space while processes hold them open.
- Docker and Kubernetes have their own container logging behavior.
- Centralized logging makes troubleshooting easier across multiple servers.
- AWS CloudWatch Logs can collect and monitor EC2 and application logs.
