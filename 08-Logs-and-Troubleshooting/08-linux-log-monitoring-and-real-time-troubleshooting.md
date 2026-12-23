
# Linux Log Monitoring and Real-Time Troubleshooting

## 1. Introduction

Log monitoring is the process of continuously checking system and application logs to identify errors, failures, and unusual activities.

As a DevOps Engineer, log monitoring helps you:

- Identify application failures.
- Investigate server problems.
- Monitor authentication attempts.
- Detect service failures.
- Investigate deployment issues.
- Identify security-related events.
- Understand application behavior.

Linux provides several commands for monitoring logs in real time.

## 2. Important Linux Log Locations

Most Linux system logs are stored under:

```bash
/var/log/
```

Important log files on Ubuntu:

| Log file | Purpose |
|---|---|
| `/var/log/syslog` | General system messages |
| `/var/log/auth.log` | Authentication and authorization events |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dpkg.log` | Package management activity |
| `/var/log/apt/history.log` | APT package operation history |
| `/var/log/ufw.log` | UFW firewall events, if configured |
| `/var/log/cloud-init.log` | Cloud-init execution details |
| `/var/log/cloud-init-output.log` | Cloud-init command output |

The available files depend on the Linux distribution and logging configuration.

List log files:

```bash
ls -lh /var/log/
```

## 3. Monitor Logs in Real Time

### 3.1 Use tail -f

```bash
sudo tail -f /var/log/syslog
```

Displays new log entries as they are written.

Press `Ctrl + C` to stop monitoring.

### 3.2 Monitor Authentication Logs

```bash
sudo tail -f /var/log/auth.log
```

Useful for observing:

- SSH login attempts.
- Authentication failures.
- Successful authentication events.
- Sudo activity.

### 3.3 Monitor Kernel Logs

```bash
sudo journalctl -kf
```

Displays new kernel journal messages as they arrive.

### 3.4 Monitor Multiple Files

```bash
sudo tail -f /var/log/syslog /var/log/auth.log
```

Displays new entries from both files.

## 4. Monitor Logs Using journalctl

`journalctl` is used to query logs stored in the systemd journal.

### 4.1 View Current Boot Logs

```bash
sudo journalctl -b
```

### 4.2 Follow Logs in Real Time

```bash
sudo journalctl -f
```

### 4.3 Follow a Specific Service

```bash
sudo journalctl -u ssh -f
```

### 4.4 Show Recent Logs

```bash
sudo journalctl -n 100
```

### 4.5 Show Logs Since a Specific Time

```bash
sudo journalctl --since "1 hour ago"
```

### 4.6 Show Logs Between Two Times

```bash
sudo journalctl --since "2026-12-23 10:00:00" --until "2026-12-23 11:00:00"
```

Replace the example dates and times with the required investigation period.

### 4.7 Show Error-Level Logs

```bash
sudo journalctl -p err
```

### 4.8 Show Logs for a Specific Boot

```bash
sudo journalctl -b 0
```

`-b 0` refers to the current boot.

### 4.9 Follow Logs for an Application Service

```bash
sudo journalctl -u nginx -f
```

Useful when investigating application or web server problems.

## 5. Search Logs Using grep

`grep` searches for matching text inside files.

### 5.1 Search for Errors

```bash
sudo grep -i "error" /var/log/syslog
```

### 5.2 Search for Failed Login Attempts

```bash
sudo grep -i "failed password" /var/log/auth.log
```

### 5.3 Search for SSH Messages

```bash
sudo grep -i "ssh" /var/log/auth.log
```

### 5.4 Search Across Multiple Log Files

```bash
sudo grep -i "error" /var/log/*.log
```

### 5.5 Show Line Numbers

```bash
sudo grep -in "error" /var/log/syslog
```

### 5.6 Search Recursively

```bash
sudo grep -rin "connection refused" /var/log/
```

### 5.7 Follow a Log and Filter Errors

```bash
sudo tail -f /var/log/syslog | grep -i "error"
```

This displays new log lines containing the word `error`.

## 6. Monitor Logs with Multiple Filters

You can combine Linux commands using pipes.

### 6.1 Monitor Errors and Warnings

```bash
sudo journalctl -f | grep -Ei "error|warning|failed"
```

### 6.2 Monitor SSH Authentication Failures

```bash
sudo tail -f /var/log/auth.log | grep -i "failed"
```

### 6.3 Monitor Application Errors

```bash
sudo journalctl -u nginx -f | grep -i "error"
```

### 6.4 Display the Latest Error Messages

```bash
sudo journalctl -p err -n 50
```

## 7. Monitor Log File Growth

Large log files can consume server disk space.

### 7.1 Check Log Directory Size

```bash
sudo du -sh /var/log/
```

### 7.2 Find Large Log Files

```bash
sudo find /var/log -type f -size +100M -ls
```

### 7.3 Check Filesystem Usage

```bash
df -h
```

### 7.4 Check Inode Usage

```bash
df -i
```

### 7.5 Monitor a Log File's Size

```bash
watch -n 5 'ls -lh /var/log/syslog'
```

Updates the displayed file size every five seconds.

Press `Ctrl + C` to stop.

## 8. Monitor Application Logs

Applications may write logs to files or send messages to standard output and standard error.

### Example: Nginx

Common log locations:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

Monitor access logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

Monitor error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

### Example: MySQL

The MySQL error log location depends on its configuration.

Investigate the configured log path or inspect the service journal:

```bash
sudo journalctl -u mysql -f
```

### Example: Custom Application

If an application runs as a systemd service:

```bash
sudo journalctl -u APPLICATION_NAME -f
```

Replace `APPLICATION_NAME` with the actual service name.

## 9. Monitor Docker Logs

Docker containers can send application logs to standard output and standard error.

### 9.1 List Containers

```bash
sudo docker ps -a
```

### 9.2 View Container Logs

```bash
sudo docker logs CONTAINER_NAME
```

### 9.3 Follow Container Logs

```bash
sudo docker logs -f CONTAINER_NAME
```

### 9.4 Show Latest 100 Lines

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

### 9.5 Follow Logs with Timestamps

```bash
sudo docker logs -f --timestamps CONTAINER_NAME
```

### 9.6 Show Logs Since a Time

```bash
sudo docker logs --since 30m CONTAINER_NAME
```

Displays logs from approximately the last 30 minutes.

### 9.7 Monitor Multiple Containers

Run separate terminal sessions for each container, or use a suitable log aggregation tool.

Important:

Docker logging behavior depends on the configured logging driver.

## 10. Monitor Kubernetes Logs

Kubernetes applications commonly write logs to standard output and standard error.

### 10.1 List Pods

```bash
kubectl get pods
```

### 10.2 View Pod Logs

```bash
kubectl logs POD_NAME
```

### 10.3 Follow Pod Logs

```bash
kubectl logs -f POD_NAME
```

### 10.4 View Logs from a Specific Container

```bash
kubectl logs POD_NAME -c CONTAINER_NAME
```

### 10.5 View Previous Container Logs

```bash
kubectl logs POD_NAME --previous
```

Useful when a container has restarted and previous logs remain available.

### 10.6 View Logs from a Namespace

```bash
kubectl logs -n NAMESPACE POD_NAME
```

### 10.7 View Logs from All Containers in a Pod

```bash
kubectl logs POD_NAME --all-containers=true
```

## 11. Real-Time Troubleshooting Scenarios

### Scenario 1: Application Is Returning Errors

**Problem:**

Users report that the application is returning HTTP 500 errors.

Investigate:

```bash
sudo journalctl -u APPLICATION_NAME -f
```

If the application writes to a file:

```bash
sudo tail -f /path/to/application.log
```

Look for:

- Application exceptions.
- Database connection errors.
- Dependency failures.
- Configuration errors.

Also check the application's HTTP response and recent deployment history.

### Scenario 2: SSH Login Failures

**Problem:**

Repeated SSH authentication failures are reported.

Investigate:

```bash
sudo tail -f /var/log/auth.log
```

Search existing logs:

```bash
sudo grep -i "failed password" /var/log/auth.log | tail -n 30
```

Look for:

- Source addresses.
- Target usernames.
- Authentication methods.
- Repeated attempts.
- Any successful logins that require investigation.

A failed login alone does not prove a successful compromise.

### Scenario 3: Disk Space Is Increasing Quickly

**Problem:**

The server's disk usage increases continuously.

Investigate:

```bash
df -h
```

```bash
sudo du -sh /var/log/
```

```bash
sudo find /var/log -type f -size +100M -ls
```

Look for:

- Repeated application errors.
- Debug logging.
- Missing log rotation.
- Excessive access logs.

### Scenario 4: Docker Application Is Failing

**Problem:**

A container is running, but the application is not working.

Investigate:

```bash
sudo docker ps
```

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

```bash
sudo docker inspect CONTAINER_NAME
```

Look for:

- Application startup errors.
- Missing environment variables.
- Database connection failures.
- Incorrect port configuration.

### Scenario 5: Service Fails After Reboot

**Problem:**

An application worked before reboot but is now unavailable.

Investigate:

```bash
systemctl --failed
```

```bash
sudo journalctl -b -p err
```

```bash
sudo journalctl -u APPLICATION_NAME -b
```

Look for:

- Missing dependencies.
- Incorrect service configuration.
- Filesystem mount failures.
- Application startup errors.

## 12. Practical Exercises

### Exercise 1: Monitor System Logs

Run:

```bash
sudo journalctl -f
```

Tasks:

1. Observe new system messages.
2. Open another terminal.
3. Generate a normal system event.
4. Observe whether a new message appears.

### Exercise 2: Monitor Authentication Logs

Run:

```bash
sudo tail -f /var/log/auth.log
```

Tasks:

1. Observe authentication messages.
2. Open a second terminal.
3. Run a normal SSH or sudo operation.
4. Observe the resulting entries.

Do not intentionally generate repeated failed login attempts on a production system.

### Exercise 3: Search for Errors

Run:

```bash
sudo journalctl -p err -n 50
```

Tasks:

1. Identify error messages.
2. Note the service or component.
3. Investigate the surrounding log entries.
4. Separate confirmed facts from possible causes.

### Exercise 4: Monitor Nginx Logs

If Nginx is installed:

```bash
sudo tail -f /var/log/nginx/access.log
```

In another terminal:

```bash
curl -I http://127.0.0.1
```

Tasks:

1. Observe the access log.
2. Identify the HTTP request.
3. Identify the response status code.

### Exercise 5: Monitor Docker Logs

If Docker is available:

```bash
sudo docker ps
```

Select a running container:

```bash
sudo docker logs -f CONTAINER_NAME
```

Tasks:

1. Observe application log messages.
2. Identify errors or warnings.
3. Compare log messages with application behavior.

### Exercise 6: Investigate Large Logs

Run:

```bash
sudo du -sh /var/log/
```

Then:

```bash
sudo find /var/log -type f -size +50M -ls
```

Tasks:

1. Identify large log files.
2. Determine which services generate them.
3. Review their rotation configuration.
4. Suggest a suitable retention policy.

Do not delete or truncate files during this exercise.

## 13. Interview Questions and Answers

### Q1. How do you monitor Linux logs in real time?

Use:

```bash
sudo tail -f /var/log/syslog
```

Or:

```bash
sudo journalctl -f
```

### Q2. What is the difference between `tail -f` and `journalctl -f`?

- `tail -f` follows a file as new content is written.
- `journalctl -f` follows new messages in the systemd journal.

### Q3. How do you monitor a specific service?

```bash
sudo journalctl -u SERVICE_NAME -f
```

### Q4. How do you search for errors in system logs?

```bash
sudo grep -i "error" /var/log/syslog
```

### Q5. How do you monitor SSH login attempts?

On Ubuntu:

```bash
sudo tail -f /var/log/auth.log
```

### Q6. How do you find large log files?

```bash
sudo find /var/log -type f -size +100M -ls
```

### Q7. How do you check whether log files are growing?

Use:

```bash
watch -n 5 'ls -lh /var/log/syslog'
```

### Q8. How do you monitor Docker container logs?

```bash
sudo docker logs -f CONTAINER_NAME
```

### Q9. How do you monitor Kubernetes pod logs?

```bash
kubectl logs -f POD_NAME
```

### Q10. What is centralized logging?

Centralized logging collects logs from multiple servers and applications into a common location for searching, monitoring, and troubleshooting.

### Q11. Why is real-time log monitoring important?

It helps identify failures quickly, reduces investigation time, and helps engineers understand application and system behavior.

### Q12. What should you do when you see repeated errors?

Investigate the source, identify the affected component, review surrounding logs and metrics, and confirm the cause before applying a fix.

## 14. Important Commands Reference

| Command | Purpose |
|---|---|
| `tail -f FILE` | Follow a log file |
| `tail -n 100 FILE` | Display the latest 100 lines |
| `journalctl -f` | Follow system journal |
| `journalctl -u SERVICE -f` | Follow service logs |
| `journalctl -p err` | Show error-level journal entries |
| `journalctl -b` | Show current boot logs |
| `grep -i error FILE` | Search for errors |
| `grep -in failed FILE` | Search for failures with line numbers |
| `du -sh /var/log` | Check log directory size |
| `find /var/log -type f -size +100M -ls` | Find large log files |
| `watch -n 5 COMMAND` | Repeat a command periodically |
| `docker logs -f CONTAINER` | Follow Docker logs |
| `kubectl logs -f POD` | Follow Kubernetes pod logs |
| `lsof +L1` | Find open deleted files |

## 15. Key Takeaways

- Linux logs help investigate system and application behavior.
- `/var/log` contains many traditional Linux log files.
- `journalctl` is useful for querying systemd journal messages.
- `tail -f` helps monitor traditional log files in real time.
- `grep` helps search for errors and specific events.
- Docker and Kubernetes provide commands for inspecting container logs.
- Large log files can consume disk space.
- Log rotation helps control log growth.
- Centralized logging helps investigate issues across multiple servers.
- Always investigate the source of an error before applying a fix.
