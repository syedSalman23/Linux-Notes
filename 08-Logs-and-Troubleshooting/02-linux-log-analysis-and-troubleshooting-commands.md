
# Linux Log Analysis and Troubleshooting Commands

## 1. Introduction

Log analysis means reading and investigating log messages to understand what happened on a Linux server.

As a DevOps Engineer, you should be able to:

- Find errors in large log files.
- Identify failed services.
- Search logs using keywords.
- Filter logs by time.
- Monitor logs in real time.
- Identify repeated errors.
- Investigate application and system failures.

The objective is not just to read logs. It is to identify the actual cause of a problem using evidence.

## 2. Understand a Log Entry

Example:

```text
Dec 23 10:15:20 ubuntu nginx[1234]: [error] connection refused
```

Breakdown:

| Field | Meaning |
|---|---|
| `Dec 23` | Date |
| `10:15:20` | Time |
| `ubuntu` | Hostname |
| `nginx` | Application or service |
| `1234` | Process ID |
| `[error]` | Log severity |
| `connection refused` | Log message |

Log formats differ between applications. Not every log contains all these fields.

## 3. Search Logs Using grep

`grep` searches for text patterns in files.

### 3.1 Search for an Error

```bash
grep "error" application.log
```

Displays lines containing `error`.

### 3.2 Case-Insensitive Search

```bash
grep -i "error" application.log
```

The `-i` option ignores uppercase and lowercase differences.

### 3.3 Display Line Numbers

```bash
grep -n "error" application.log
```

The `-n` option displays matching line numbers.

### 3.4 Search Multiple Keywords

```bash
grep -Ei "error|failed|exception|critical" application.log
```

This searches for any of the specified keywords.

### 3.5 Search Recursively

```bash
grep -rni "error" /var/log/
```

Explanation:

- `-r` - Search recursively.
- `-n` - Display line numbers.
- `-i` - Ignore case differences.

This searches files under `/var/log/`.

Some files may require `sudo` permissions.

### 3.6 Count Matching Lines

```bash
grep -ic "error" application.log
```

Counts matching lines without considering case.

## 4. Filter Logs Using grep and Pipes

Pipes send the output of one command to another command.

### 4.1 Search Errors in System Logs

```bash
sudo grep -i "error" /var/log/syslog
```

### 4.2 Search Errors and Display the Latest Results

```bash
sudo grep -i "error" /var/log/syslog | tail -n 20
```

This displays the last 20 matching lines.

### 4.3 Search Failed Login Attempts

On Ubuntu:

```bash
sudo grep -i "failed" /var/log/auth.log
```

This searches authentication logs for messages containing `failed`.

The exact message depends on the authentication service and logging configuration.

### 4.4 Count Failed Login Messages

```bash
sudo grep -ic "failed" /var/log/auth.log
```

This counts matching lines, not necessarily unique login attempts.

## 5. Analyze Logs Using awk

`awk` is useful for processing structured text.

Example log:

```text
2026-12-23 10:00:00 INFO Application started
2026-12-23 10:05:00 ERROR Database connection failed
2026-12-23 10:10:00 WARNING High memory usage
2026-12-23 10:15:00 ERROR API request failed
```

### 5.1 Display Specific Columns

```bash
awk '{print $1, $2, $3}' application.log
```

This prints the first three whitespace-separated fields.

### 5.2 Search for ERROR Messages

```bash
awk '/ERROR/ {print}' application.log
```

This prints lines containing `ERROR`.

### 5.3 Count ERROR Messages

```bash
awk '/ERROR/ {count++} END {print count+0}' application.log
```

Explanation:

- `/ERROR/` - Match lines containing ERROR.
- `count++` - Increase the counter.
- `END` - Execute after reading the file.
- `count+0` - Print zero if no matching lines were found.

### 5.4 Print Only Error Messages and Their Timestamps

```bash
awk '/ERROR/ {print $1, $2, $3, $4, $5}' application.log
```

This assumes the example log format shown above.

For real application logs, adjust the fields according to the actual format.

## 6. Analyze Logs Using sed

`sed` is a stream editor used to filter and transform text.

### 6.1 Display Lines Containing Errors

```bash
sed -n '/ERROR/p' application.log
```

### 6.2 Display a Specific Line Range

```bash
sed -n '10,20p' application.log
```

Displays lines 10 through 20.

### 6.3 Remove Empty Lines From Output

```bash
sed '/^$/d' application.log
```

This removes empty lines from the displayed output. It does not modify the original file.

## 7. Find Important Files

The `find` command helps locate files.

### 7.1 Find Log Files

```bash
sudo find /var/log -type f -name "*.log"
```

### 7.2 Find Files Modified Recently

```bash
sudo find /var/log -type f -mmin -60
```

Finds files modified within the last 60 minutes.

### 7.3 Find Large Log Files

```bash
sudo find /var/log -type f -size +100M
```

Finds files larger than 100 MB.

### 7.4 Check File Sizes

```bash
sudo du -ah /var/log/ | sort -h
```

This helps identify which files and directories use the most space.

## 8. Troubleshoot Services Using Logs

When a service fails, use a consistent troubleshooting process.

### Step 1: Check Service Status

Example:

```bash
sudo systemctl status nginx
```

Look for:

- Active or inactive state.
- Failed state.
- Recent error messages.
- Main process information.

### Step 2: Check Service Logs

```bash
sudo journalctl -u nginx -n 50
```

This displays the latest 50 journal entries for Nginx.

### Step 3: Follow Logs

```bash
sudo journalctl -u nginx -f
```

This continuously displays new entries.

### Step 4: Validate Configuration

For Nginx:

```bash
sudo nginx -t
```

This checks Nginx configuration syntax.

### Step 5: Check Listening Ports

```bash
sudo ss -tulnp
```

Check whether the required service port is listening.

### Step 6: Identify the Actual Cause

Do not restart a service immediately without understanding the error.

Investigate the evidence first.

Possible causes include:

- Invalid configuration.
- Port conflict.
- Missing files.
- Permission problems.
- Application dependency failure.
- Resource exhaustion.

## 9. Troubleshoot Application Logs

Consider this application log:

```text
2026-12-23 10:00:00 INFO Application starting
2026-12-23 10:00:01 INFO Loading configuration
2026-12-23 10:00:02 ERROR Database connection failed
2026-12-23 10:00:03 ERROR ECONNREFUSED 127.0.0.1:3306
2026-12-23 10:00:04 INFO Application shutting down
```

### Step 1: Search for Errors

```bash
grep -i "error" application.log
```

### Step 2: Check Nearby Log Entries

```bash
grep -n -B 3 -A 3 "ECONNREFUSED" application.log
```

Explanation:

- `-B 3` - Display three lines before the match.
- `-A 3` - Display three lines after the match.

### Step 3: Understand the Error

`ECONNREFUSED 127.0.0.1:3306` indicates that the connection attempt to the specified address and port was actively refused.

Possible causes include:

- No service is listening on that address and port.
- The application is using an incorrect database host or port.
- The database is listening on a different interface.
- A network or container configuration is incorrect.

The error alone does not prove which cause is responsible.

### Step 4: Investigate the Database

On the relevant host or container:

```bash
sudo ss -tulnp | grep ':3306'
```

If the application and database run in separate Docker containers, also inspect:

```bash
sudo docker ps
```

```bash
sudo docker inspect CONTAINER_NAME
```

Check the application configuration and Docker network connectivity before deciding on a fix.

## 10. Troubleshoot High Disk Usage

### Step 1: Check Filesystem Usage

```bash
df -h
```

### Step 2: Check Log Directory Size

```bash
sudo du -sh /var/log/
```

### Step 3: Identify Large Files

```bash
sudo find /var/log -type f -size +100M
```

### Step 4: Check Journal Usage

```bash
sudo journalctl --disk-usage
```

### Step 5: Investigate Log Rotation

```bash
cat /etc/logrotate.conf
```

Important:

Do not blindly delete logs to free disk space. First identify the source of growth and use the appropriate retention or rotation mechanism.

## 11. Troubleshoot Memory and Kernel Events

### 11.1 Check Memory Usage

```bash
free -h
```

### 11.2 Search for Out-of-Memory Events

```bash
sudo journalctl -k | grep -i "out of memory"
```

### 11.3 Search for Kernel Errors

```bash
sudo journalctl -k -p err
```

This filters kernel journal entries at error severity and more severe levels.

### 11.4 Check Recent Kernel Messages

```bash
sudo dmesg | tail -n 50
```

These commands can help investigate memory pressure, kernel errors, and hardware-related events.

## 12. Troubleshoot Authentication Problems

On Ubuntu, authentication events are commonly available in:

```bash
/var/log/auth.log
```

### 12.1 Search Failed Authentication Messages

```bash
sudo grep -i "failed" /var/log/auth.log
```

### 12.2 Search SSH Messages

```bash
sudo journalctl -u ssh
```

### 12.3 Check Recorded Login Sessions

```bash
last
```

### 12.4 Check Recorded Failed Login Attempts

```bash
sudo lastb
```

These records depend on system logging configuration and retention.

Do not assume every failed login message represents an attack. Investigate the source, frequency, username, and surrounding events.

## 13. Troubleshooting Logs in Docker

Docker containers commonly send application output to standard output and standard error.

### 13.1 View Container Logs

```bash
sudo docker logs CONTAINER_NAME
```

### 13.2 Follow Container Logs

```bash
sudo docker logs -f CONTAINER_NAME
```

### 13.3 View the Latest 100 Lines

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

### 13.4 View Logs With Timestamps

```bash
sudo docker logs -t CONTAINER_NAME
```

### 13.5 View Logs Since a Specific Time

```bash
sudo docker logs --since 1h CONTAINER_NAME
```

This displays logs from the last hour.

### 13.6 Inspect Logging Configuration

```bash
sudo docker inspect --format '{{.HostConfig.LogConfig.Type}}' CONTAINER_NAME
```

This displays the configured logging driver.

Important:

Docker logging behavior depends on the logging driver. The `docker logs` command may not provide the expected output with every logging configuration.

## 14. Troubleshooting Logs in Kubernetes

### 14.1 View Pod Logs

```bash
kubectl logs POD_NAME
```

### 14.2 Follow Pod Logs

```bash
kubectl logs -f POD_NAME
```

### 14.3 View Logs From a Specific Container

```bash
kubectl logs POD_NAME -c CONTAINER_NAME
```

### 14.4 View Previous Container Logs

```bash
kubectl logs POD_NAME --previous
```

Useful when a container has restarted and the previous container instance's logs are still available.

### 14.5 Describe the Pod

```bash
kubectl describe pod POD_NAME
```

This displays pod information and events that can help investigate scheduling, image pulling, and container startup problems.

## 15. Common Troubleshooting Scenarios

### Scenario 1: Application Is Not Starting

Commands:

```bash
sudo systemctl status SERVICE_NAME
```

```bash
sudo journalctl -u SERVICE_NAME -n 50
```

```bash
sudo journalctl -u SERVICE_NAME -f
```

Investigate:

- Service status.
- Error messages.
- Configuration.
- Permissions.
- Application dependencies.

### Scenario 2: Server Disk Is Almost Full

Commands:

```bash
df -h
```

```bash
sudo du -sh /var/log/
```

```bash
sudo find /var/log -type f -size +100M
```

Investigate:

- Large log files.
- Log rotation.
- Journal disk usage.
- Application-generated logs.

### Scenario 3: SSH Login Is Failing

Commands:

```bash
sudo systemctl status ssh
```

```bash
sudo journalctl -u ssh -n 50
```

```bash
sudo tail -n 50 /var/log/auth.log
```

Investigate:

- Authentication failures.
- SSH configuration.
- User permissions.
- Firewall rules.
- AWS Security Groups and network connectivity.

### Scenario 4: Docker Application Is Failing

Commands:

```bash
sudo docker ps -a
```

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

```bash
sudo docker inspect CONTAINER_NAME
```

Investigate:

- Container state.
- Application error messages.
- Environment variables.
- Network configuration.
- Volume mounts.
- Application dependencies.

Do not restart or remove containers before collecting the relevant diagnostic information.

## 16. Practical Exercises

### Exercise 1: Search for Errors

Create a sample log:

```bash
cat > application.log <<'EOF'
2026-12-23 10:00:00 INFO Application started
2026-12-23 10:01:00 ERROR Database connection failed
2026-12-23 10:02:00 WARNING High memory usage
2026-12-23 10:03:00 INFO Request completed
2026-12-23 10:04:00 ERROR API request failed
EOF
```

Tasks:

1. Display the complete file.
2. Search for ERROR.
3. Search for WARNING.
4. Display line numbers.
5. Count ERROR lines.

### Exercise 2: Analyze Logs Using awk

Run:

```bash
awk '/ERROR/ {print}' application.log
```

Tasks:

1. Display all ERROR messages.
2. Count ERROR messages.
3. Display the timestamp of each error.

### Exercise 3: Filter Logs Using grep

Run:

```bash
grep -Ei "error|failed|warning" application.log
```

Tasks:

1. Understand the `-E` option.
2. Understand the `-i` option.
3. Search for multiple keywords.

### Exercise 4: Explore systemd Logs

Run:

```bash
sudo journalctl -n 20
```

Then:

```bash
sudo journalctl -b
```

Tasks:

1. View recent logs.
2. View current boot logs.
3. Filter logs for SSH.
4. Follow logs in real time.

### Exercise 5: Docker Log Investigation

If Docker is available, identify a running container:

```bash
sudo docker ps
```

Then inspect its logs:

```bash
sudo docker logs --tail 50 CONTAINER_NAME
```

Tasks:

1. Identify application errors.
2. Identify warning messages.
3. Check timestamps.
4. Understand what happened before a failure.

## 17. Interview Questions and Answers

### Q1. What is log analysis?

Log analysis means examining system and application logs to understand events, investigate errors, and identify problems.

### Q2. How do you search for errors in Linux logs?

```bash
grep -i "error" FILE
```

### Q3. How do you follow logs in real time?

```bash
tail -f FILE
```

Or:

```bash
sudo journalctl -f
```

### Q4. How do you display the latest 50 service log entries?

```bash
sudo journalctl -u SERVICE_NAME -n 50
```

### Q5. How do you search for multiple keywords?

```bash
grep -Ei "error|failed|critical" FILE
```

### Q6. What is the purpose of awk?

`awk` is used to process text, extract fields, filter records, and perform calculations.

### Q7. What is the purpose of sed?

`sed` is a stream editor used to filter and transform text.

### Q8. How do you check which log files are consuming more disk space?

```bash
sudo du -ah /var/log/ | sort -h
```

### Q9. How do you investigate a failed systemd service?

Check service status and inspect its journal logs:

```bash
sudo systemctl status SERVICE_NAME
```

```bash
sudo journalctl -u SERVICE_NAME -n 50
```

### Q10. How do you investigate Docker application failures?

Use:

```bash
sudo docker logs CONTAINER_NAME
```

Also inspect the container state and configuration.

### Q11. How do you investigate a Kubernetes container that restarted?

Use:

```bash
kubectl logs POD_NAME --previous
```

Also inspect pod events:

```bash
kubectl describe pod POD_NAME
```

### Q12. Why should we not delete log files immediately?

Logs provide important diagnostic and security information. Deleting them without investigation can remove evidence and may not solve the underlying disk usage problem.

## 18. Important Commands Reference

| Command | Purpose |
|---|---|
| `grep "error" FILE` | Search for errors |
| `grep -i "error" FILE` | Case-insensitive search |
| `grep -n "error" FILE` | Display matching line numbers |
| `grep -Ei "error|failed" FILE` | Search multiple keywords |
| `grep -ic "error" FILE` | Count matching lines |
| `awk '/ERROR/ {print}' FILE` | Display error lines |
| `awk '/ERROR/ {count++} END {print count+0}' FILE` | Count error lines |
| `sed -n '/ERROR/p' FILE` | Display matching lines |
| `find /var/log -type f -name "*.log"` | Find log files |
| `find /var/log -type f -size +100M` | Find large log files |
| `journalctl -u SERVICE` | View service logs |
| `journalctl -f` | Follow journal logs |
| `journalctl -b` | View current boot logs |
| `journalctl -p err` | Filter error and more severe journal entries |
| `journalctl --disk-usage` | Check journal disk usage |
| `docker logs CONTAINER` | View container logs |
| `kubectl logs POD` | View Kubernetes pod logs |

## 19. Key Takeaways

- Log analysis helps identify the actual cause of server problems.
- Use `grep` to search for errors and keywords.
- Use `awk` to filter and process structured text.
- Use `sed` to filter and transform text.
- Use `journalctl` to investigate systemd service logs.
- Use `find` and `du` to locate large log files.
- Use Docker and Kubernetes logging commands to troubleshoot containers.
- Check logs before changing configurations or restarting services.
- Always distinguish confirmed facts from possible causes.
- Preserve relevant logs during production troubleshooting.
