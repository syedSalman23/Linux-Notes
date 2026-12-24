
# Linux Automation and Bash Scripting in DevOps Workflows

## 1. Introduction

Automation is an important part of DevOps.

DevOps engineers manage many repetitive tasks, such as:

- Checking application health.
- Monitoring disk usage.
- Collecting system information.
- Managing application services.
- Creating backups.
- Cleaning temporary files.
- Deploying applications.
- Checking server availability.
- Collecting logs.

Performing these tasks manually every time can be inefficient and error-prone.

Linux provides tools such as Bash, cron, systemd timers, and command-line utilities to automate these operations.

### Example

Suppose an application runs on 10 Linux servers.

An engineer needs to check whether the application is running on every server.

Instead of connecting to each server manually, an automation script or monitoring system can perform the checks and report failures.

---

## 2. What Is Automation in DevOps?

Automation means using scripts and tools to perform tasks with minimal manual intervention.

Common automation areas include:

| Area | Automation Example |
|---|---|
| Linux administration | Create users and directories |
| Monitoring | Check CPU, memory, and disk usage |
| Application management | Start and monitor services |
| Deployment | Transfer and deploy application artifacts |
| Backup | Create scheduled backups |
| Log management | Collect and rotate logs |
| Security | Check package updates and permissions |
| CI/CD | Execute build and deployment commands |
| Cloud infrastructure | Provision resources using Terraform |

### Benefits of Automation

- Reduces repetitive manual work.
- Improves consistency.
- Reduces human error.
- Saves operational time.
- Makes tasks repeatable.
- Improves deployment reliability.
- Helps maintain multiple servers consistently.

Automation should still include validation, error handling, logging, and security controls.

---

## 3. Why Bash Is Important in DevOps

Bash is a command-line shell and scripting language commonly available on Linux.

DevOps engineers use Bash to combine Linux commands into reusable scripts.

Example:

```bash
#!/usr/bin/env bash

echo "Checking Linux server"

hostname
uptime
free -h
df -h
```

This script runs multiple Linux commands in sequence.

### Common Bash Automation Tasks

- Monitoring system resources.
- Checking services.
- Searching logs.
- Creating backups.
- Managing files.
- Validating application health.
- Running deployment commands.
- Executing maintenance tasks.

Bash is particularly useful for automating tasks directly on Linux servers and inside CI/CD jobs.

---

## 4. Structure a Good Automation Script

A reliable automation script should have a clear structure.

Recommended sections:

1. Shebang.
2. Script settings.
3. Configuration variables.
4. Logging functions.
5. Dependency checks.
6. Input validation.
7. Main operation.
8. Error handling.
9. Exit status.

### Example

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_NAME="employee-api"

log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') $*"
}

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

main() {
    log_info "Starting $APP_NAME check"

    if systemctl is-active --quiet "$APP_NAME"; then
        log_info "$APP_NAME is running"
    else
        log_error "$APP_NAME is not running"
        return 1
    fi

    log_info "Check completed"
}

main "$@"
```

### Important Practices

- Use meaningful variable names.
- Quote variables.
- Use functions.
- Validate inputs.
- Handle expected failures.
- Return meaningful exit codes.
- Avoid hardcoding secrets.
- Test scripts before production execution.

`set -Eeuo pipefail` is useful, but it does not replace explicit error handling.

---

## 5. Automate Linux System Monitoring

A DevOps engineer regularly checks system resources.

These checks can be automated.

### Example: System Information Script

Create:

```bash
nano system-report.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "===== LINUX SYSTEM REPORT ====="

echo
echo "Hostname:"
hostname

echo
echo "System Uptime:"
uptime

echo
echo "CPU Information:"
nproc

echo
echo "Memory Usage:"
free -h

echo
echo "Disk Usage:"
df -h

echo
echo "Failed Services:"
systemctl --failed

echo
echo "===== REPORT COMPLETED ====="
```

Make executable:

```bash
chmod +x system-report.sh
```

Execute:

```bash
./system-report.sh
```

### What This Script Does

It collects:

- Hostname.
- System uptime.
- Available CPU count.
- Memory usage.
- Disk usage.
- Failed systemd services.

This is useful for basic Linux server inspection.

---

## 6. Automate Disk Usage Monitoring

Disk monitoring helps identify filesystems approaching capacity limits.

### Example: Disk Monitoring Script

Create:

```bash
nano disk-monitor.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

THRESHOLD="${THRESHOLD:-80}"

log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') $*"
}

log_warning() {
    echo "[WARNING] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

if [[ ! "$THRESHOLD" =~ ^[0-9]+$ ]] ||
   (( THRESHOLD > 100 )); then
    echo "ERROR: Threshold must be between 0 and 100" >&2
    exit 1
fi

while read -r filesystem usage mountpoint; do

    if [[ ! "$usage" =~ ^[0-9]+$ ]]; then
        continue
    fi

    log_info "$mountpoint usage: ${usage}%"

    if (( usage >= THRESHOLD )); then
        log_warning "High disk usage on $mountpoint"
    fi

done < <(df -P -x tmpfs -x devtmpfs | awk 'NR > 1 {
    gsub("%", "", $5)
    print $1, $5, $6
}')

log_info "Disk monitoring completed"
```

Make executable:

```bash
chmod +x disk-monitor.sh
```

Execute:

```bash
./disk-monitor.sh
```

Change the threshold:

```bash
THRESHOLD=90 ./disk-monitor.sh
```

### Explanation

| Command or expression | Purpose |
|---|---|
| `df -P` | Produces predictable filesystem output |
| `-x tmpfs` | Excludes tmpfs filesystems |
| `-x devtmpfs` | Excludes devtmpfs filesystems |
| `awk` | Extracts filesystem, usage, and mount point |
| `while read` | Processes each filesystem record |
| `gsub("%", "", $5)` | Removes the percentage symbol |
| `(( usage >= THRESHOLD ))` | Compares numeric usage |
| `${THRESHOLD:-80}` | Uses 80 when no threshold is supplied |

This script reports high usage. It does not automatically delete files.

---

## 7. Automate Application Health Checks

Applications should be monitored to confirm that they respond as expected.

### Example: Application Health Check Script

Create:

```bash
nano health-check.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_URL="${APP_URL:-http://127.0.0.1:8000/health}"
TIMEOUT=5

log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') $*"
}

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

if ! command -v curl > /dev/null 2>&1; then
    log_error "curl is not installed"
    exit 1
fi

log_info "Checking application: $APP_URL"

if curl -fsS --max-time "$TIMEOUT" "$APP_URL" > /dev/null; then
    log_info "Application is healthy"
else
    log_error "Application health check failed"
    exit 1
fi
```

Make executable:

```bash
chmod +x health-check.sh
```

Run:

```bash
./health-check.sh
```

Use another endpoint:

```bash
APP_URL="http://127.0.0.1:8080/health" ./health-check.sh
```

### Explanation

- `curl` sends the HTTP request.
- `-f` treats HTTP error responses as failures.
- `-s` suppresses progress output.
- `-S` displays errors.
- `--max-time` limits request duration.
- Exit code `0` indicates success.
- Exit code `1` indicates failure in this script.

A successful HTTP health check does not necessarily prove that every application dependency is healthy.

---

## 8. Automate Service Monitoring

Linux services are commonly managed through systemd.

A script can check whether a service is active.

### Example: Service Monitoring Script

Create:

```bash
nano service-check.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

SERVICE_NAME="${1:-}"

if [[ -z "$SERVICE_NAME" ]]; then
    echo "Usage: $0 SERVICE_NAME" >&2
    exit 2
fi

if ! command -v systemctl > /dev/null 2>&1; then
    echo "ERROR: systemctl command not found" >&2
    exit 1
fi

if systemctl is-active --quiet "$SERVICE_NAME"; then
    echo "$SERVICE_NAME is running"
else
    echo "ERROR: $SERVICE_NAME is not running" >&2
    exit 1
fi
```

Make executable:

```bash
chmod +x service-check.sh
```

Run:

```bash
./service-check.sh nginx
```

Another example:

```bash
./service-check.sh docker
```

### Important

This script checks service activity.

It does not automatically restart a failed service.

Automatic restart policies should be designed carefully because repeated restarts can hide the actual problem.

---

## 9. Schedule Automation Using cron

cron is a time-based job scheduler.

It runs commands and scripts according to a configured schedule.

### Common Use Cases

- Daily backups.
- Periodic health checks.
- Cleanup tasks.
- Disk monitoring.
- Log reports.
- Scheduled maintenance.

### 9.1 Check Current Crontab

```bash
crontab -l
```

### 9.2 Edit Current Crontab

```bash
crontab -e
```

### 9.3 Understand Cron Syntax

```text
* * * * * command
| | | | |
| | | | +--- Day of week
| | | +----- Month
| | +------- Day of month
| +--------- Hour
+----------- Minute
```

### 9.4 Example: Run Every Minute

```cron
* * * * * /home/ubuntu/scripts/health-check.sh
```

### 9.5 Example: Run Every Five Minutes

```cron
*/5 * * * * /home/ubuntu/scripts/disk-monitor.sh
```

### 9.6 Example: Run Every Day at 2 AM

```cron
0 2 * * * /home/ubuntu/scripts/backup.sh
```

### 9.7 Redirect Output to a Log File

```cron
*/5 * * * * /home/ubuntu/scripts/disk-monitor.sh >> /home/ubuntu/logs/disk-monitor.log 2>&1
```

Explanation:

- `>>` appends output to the log file.
- `2>&1` redirects standard error to the same destination.

### Important Cron Practices

- Use absolute paths.
- Verify script permissions.
- Define required environment variables.
- Do not depend on interactive shell configuration.
- Configure logging.
- Check execution results.
- Prevent overlapping runs when necessary.

A cron job usually runs with a limited environment compared with an interactive terminal.

---

## 10. Understand systemd Timers

systemd timers provide scheduled execution through systemd.

They can trigger systemd service units at configured intervals or times.

### Cron vs systemd Timers

| cron | systemd timer |
|---|---|
| Uses crontab schedules | Uses timer unit files |
| Simple scheduling | Integrates with systemd services |
| Common for periodic scripts | Supports calendar and monotonic scheduling |
| Environment must be managed carefully | Service environment can be configured through unit files |
| Less integrated with service lifecycle | Supports service status and journal logging |

### Example: Create a Monitoring Service

Create:

```bash
sudo nano /etc/systemd/system/disk-monitor.service
```

Add:

```ini
[Unit]
Description=Disk Usage Monitoring Script

[Service]
Type=oneshot
User=ubuntu
ExecStart=/home/ubuntu/scripts/disk-monitor.sh
```

### Create a Timer

```bash
sudo nano /etc/systemd/system/disk-monitor.timer
```

Add:

```ini
[Unit]
Description=Run Disk Monitoring Every Five Minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=5min
Unit=disk-monitor.service

[Install]
WantedBy=timers.target
```

### Reload systemd

```bash
sudo systemctl daemon-reload
```

### Enable and Start the Timer

```bash
sudo systemctl enable --now disk-monitor.timer
```

### Check Timer Status

```bash
systemctl status disk-monitor.timer
```

### List Active Timers

```bash
systemctl list-timers --all
```

### View Service Logs

```bash
sudo journalctl -u disk-monitor.service
```

### Important

The timer schedules the service. The script runs when the service is triggered.

Use a suitable service account and ensure it has the permissions needed by the script.

Also consider what happens if a previous run is still executing.

---

## 11. Automate Application Backups

Backup automation protects application data and configuration.

A backup script should:

- Use a known source directory.
- Create a unique backup filename.
- Check that the operation succeeds.
- Avoid exposing sensitive data.
- Preserve required permissions where appropriate.
- Store backups in a suitable location.
- Follow a retention policy.

### Example: Backup a Configuration Directory

Create:

```bash
nano backup-config.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

SOURCE_DIR="/etc/myapp"
BACKUP_DIR="/var/backups/myapp"

TIMESTAMP=$(date '+%Y%m%d-%H%M%S')
BACKUP_FILE="$BACKUP_DIR/myapp-config-$TIMESTAMP.tar.gz"

if [[ ! -d "$SOURCE_DIR" ]]; then
    echo "ERROR: Source directory does not exist" >&2
    exit 1
fi

sudo mkdir -p "$BACKUP_DIR"

TEMP_FILE=$(mktemp "$BACKUP_DIR/.myapp-backup.XXXXXX")
trap 'rm -f -- "$TEMP_FILE"' EXIT

if sudo tar -czf "$TEMP_FILE" -C "$(dirname "$SOURCE_DIR")" \
    "$(basename "$SOURCE_DIR")"; then

    sudo chmod 600 "$TEMP_FILE"
    sudo mv -- "$TEMP_FILE" "$BACKUP_FILE"

    echo "Backup created: $BACKUP_FILE"
else
    echo "ERROR: Backup failed" >&2
    exit 1
fi
```

### Run the Script

```bash
chmod +x backup-config.sh
./backup-config.sh
```

### Verify the Backup

```bash
sudo ls -lh /var/backups/myapp/
```

Inspect an archive:

```bash
sudo tar -tzf /var/backups/myapp/BACKUP_FILE.tar.gz
```

Replace `BACKUP_FILE` with the actual filename.

### Important Backup Considerations

- A configuration backup is not a database backup.
- Some application files may change while being archived.
- Database backups may require database-specific backup tools.
- Backups should be encrypted when they contain sensitive information.
- Backups should be stored separately from the source system where practical.
- Restoration must be tested.

A successful archive command does not prove that application recovery will work.

---

## 12. Automate Log Analysis

Bash can help search application logs for important events.

### Example: Count Application Errors

Create:

```bash
nano error-report.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

LOG_FILE="${1:-}"

if [[ -z "$LOG_FILE" ]]; then
    echo "Usage: $0 LOG_FILE" >&2
    exit 2
fi

if [[ ! -r "$LOG_FILE" ]]; then
    echo "ERROR: Log file does not exist or is not readable" >&2
    exit 1
fi

ERROR_COUNT=$(grep -ic "ERROR" "$LOG_FILE" || true)

echo "Log file: $LOG_FILE"
echo "Total ERROR entries: $ERROR_COUNT"
```

Make executable:

```bash
chmod +x error-report.sh
```

Run:

```bash
./error-report.sh application.log
```

### Explanation

- The script accepts a log file path.
- It verifies that the file is readable.
- `grep -i` performs case-insensitive matching.
- `-c` counts matching lines.
- `|| true` handles the no-match result without terminating the script because of `set -e`.

This is a basic example. Production log analysis often requires structured log parsing and time-based filtering.

---

## 13. Automate Tasks in CI/CD Pipelines

Bash scripts are commonly executed inside CI/CD pipelines.

Example activities:

1. Validate the environment.
2. Check required dependencies.
3. Run tests.
4. Build an application.
5. Build a Docker image.
6. Scan the image.
7. Publish the image.
8. Deploy the application.
9. Perform health checks.

### Example: CI/CD Validation Script

Create:

```bash
nano validate-environment.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

REQUIRED_COMMANDS=("git" "docker" "curl")

for command_name in "${REQUIRED_COMMANDS[@]}"; do

    if ! command -v "$command_name" > /dev/null 2>&1; then
        echo "ERROR: Missing command: $command_name" >&2
        exit 1
    fi

    echo "Available: $command_name"

done

echo "Environment validation successful"
```

Execute:

```bash
chmod +x validate-environment.sh
./validate-environment.sh
```

### Why This Is Useful

A CI/CD pipeline can run the script before the build process.

If a required dependency is missing, the script exits with a non-zero status and the pipeline can stop.

### Important

CI/CD automation should use:

- Protected credentials.
- Secure environment variables.
- Restricted deployment permissions.
- Reproducible artifacts.
- Proper logging.
- Approval controls where required.

Never store passwords or private keys directly in pipeline scripts.

---

## 14. Automate Docker Operations

Bash can help automate Docker administration.

Example tasks:

- Check container status.
- Inspect container logs.
- Check published ports.
- Validate required images.
- Monitor container resource usage.

### Example: Check Whether a Container Is Running

Create:

```bash
nano container-check.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

CONTAINER_NAME="${1:-}"

if [[ -z "$CONTAINER_NAME" ]]; then
    echo "Usage: $0 CONTAINER_NAME" >&2
    exit 2
fi

if ! command -v docker > /dev/null 2>&1; then
    echo "ERROR: Docker command not found" >&2
    exit 1
fi

if docker inspect "$CONTAINER_NAME" > /dev/null 2>&1; then

    RUNNING=$(docker inspect \
        --format '{{.State.Running}}' \
        "$CONTAINER_NAME")

    if [[ "$RUNNING" == "true" ]]; then
        echo "$CONTAINER_NAME is running"
    else
        echo "ERROR: $CONTAINER_NAME is not running" >&2
        exit 1
    fi

else
    echo "ERROR: Container does not exist" >&2
    exit 1
fi
```

Run:

```bash
chmod +x container-check.sh
```

```bash
./container-check.sh employee-api
```

Use an authorized account with the necessary Docker permissions.

Remember that Docker access can provide extensive control over a conventional rootful Docker host.

---

## 15. Automate Kubernetes Operations

Bash can also execute Kubernetes commands as part of operational workflows.

### Example: Check Pod Status

```bash
kubectl get pods -A
```

### Example: Check Node Status

```bash
kubectl get nodes
```

### Example: Check Pods Not Running Successfully

```bash
kubectl get pods -A --no-headers |
awk '$4 != "Running" && $4 != "Completed" {print}'
```

This is a basic check. Pod phases alone do not identify every unhealthy condition.

For deeper investigation, inspect pod events, container statuses, readiness, and logs.

### Example: Check Deployment Status

```bash
kubectl rollout status deployment/employee-api -n production
```

### Example: Check Pod Logs

```bash
kubectl logs POD_NAME -n NAMESPACE --tail=100
```

### Important

Kubernetes automation should:

- Use the correct cluster context.
- Use the correct namespace.
- Have appropriately restricted RBAC permissions.
- Validate command results.
- Avoid deleting or restarting workloads automatically without an approved policy.

---

## 16. Idempotency in Automation

Idempotency means that running an operation multiple times produces the same intended final state without creating unnecessary changes.

This is important in infrastructure automation.

### Non-Idempotent Example

```bash
echo "APP_ENV=production" >> /etc/myapp/config.env
```

Running this repeatedly may append the same setting multiple times.

### Better Approach

Check whether the setting exists before adding it, or manage configuration through a tool designed to maintain the desired state.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

CONFIG_FILE="/tmp/myapp.env"
SETTING="APP_ENV=production"

if ! grep -qxF "$SETTING" "$CONFIG_FILE"; then
    echo "$SETTING" >> "$CONFIG_FILE"
    echo "Configuration added"
else
    echo "Configuration already exists"
fi
```

This is a simple demonstration.

Production configuration management should also handle file creation, ownership, permissions, and concurrent changes safely.

### Why Idempotency Matters

- Avoids duplicate configuration.
- Improves repeatability.
- Makes automation safer.
- Reduces unexpected changes.
- Helps support multiple execution attempts.

---

## 17. Use Ansible for Configuration Management

Bash is useful for scripting individual tasks.

However, managing configuration across many servers can become difficult with only Bash.

Ansible is a configuration management and automation tool.

It can help manage:

- Multiple Linux servers.
- Package installation.
- User accounts.
- File permissions.
- Service configuration.
- Application deployment.
- System configuration.

### Bash vs Ansible

| Bash | Ansible |
|---|---|
| Shell scripting language | Automation and configuration management tool |
| Excellent for Linux command automation | Suitable for managing multiple systems |
| Usually requires scripting desired state | Uses declarative or procedural task definitions |
| Error handling must be written into scripts | Provides built-in modules and task handling |
| Useful for local and pipeline tasks | Useful for repeatable infrastructure configuration |

### Example Ansible Playbook

```yaml
---
- name: Configure Linux web servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini webservers.yml
```

### Important

- `become: true` requests privilege escalation.
- `state: present` ensures the package is installed.
- `state: started` ensures the service is running.
- `enabled: true` configures startup at boot.

The playbook requires a valid inventory and correctly configured Ansible access.

### When to Use Bash and When to Use Ansible

Use Bash when:

- The task is small.
- You need to combine Linux commands.
- You are writing a local utility.
- You need a script in a CI/CD pipeline.

Use Ansible when:

- Managing multiple servers.
- Maintaining consistent configurations.
- Enforcing desired system state.
- Repeating configuration tasks across environments.

Both tools can be used together.

---

## 18. Safe Automation Practices

Automation can perform tasks quickly, but an incorrect script can also damage many systems.

Follow these practices:

### Validate Input

Do not assume that the user provided valid data.

### Quote Variables

Use:

```bash
"$VARIABLE"
```

### Use Absolute Paths

Avoid depending on the current working directory.

### Use Logging

Record useful execution details.

### Handle Errors

Check important command results and exit statuses.

### Protect Secrets

Do not store credentials directly in scripts.

### Avoid Unnecessary sudo

Use only the privileges required.

### Test Before Production

Use a test environment with representative configuration.

### Make Scripts Idempotent

Avoid duplicate or unexpected changes when a script runs multiple times.

### Use Locking When Necessary

Prevent multiple instances of the same scheduled operation from running concurrently.

### Example: Use flock

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

LOCK_FILE="/tmp/myapp-job.lock"

exec 9>"$LOCK_FILE"

if ! flock -n 9; then
    echo "Another instance is already running"
    exit 1
fi

echo "Automation job started"

sleep 5

echo "Automation job completed"
```

`flock` provides file-based locking on supported filesystems.

The actual lock-file location and permissions should match the environment's security requirements.

---

## 19. Common Automation Mistakes

| Mistake | Risk | Better Practice |
|---|---|---|
| Hardcoded credentials | Exposes secrets | Use secret management |
| Unquoted variables | Unexpected word splitting | Quote variables |
| No error handling | Failures go unnoticed | Check command results |
| No logging | Difficult troubleshooting | Use structured log messages |
| No input validation | Invalid operations | Validate arguments |
| Running everything as root | Excessive privileges | Apply least privilege |
| No testing | Production failures | Test before deployment |
| Duplicate scheduled jobs | Overlapping operations | Use locking |
| Uncontrolled file deletion | Data loss | Verify targets and backups |
| Assuming every command succeeds | Incorrect automation results | Check exit codes |
| Non-idempotent scripts | Duplicate configuration | Maintain the intended state |

---

## 20. Practical Lab: Build a Linux Automation Toolkit

Create a directory for your scripts.

```bash
mkdir -p ~/linux-automation
cd ~/linux-automation
```

### Script 1: Server Report

Create:

```bash
nano server-report.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "===== SERVER REPORT ====="

echo "Hostname:"
hostname

echo
echo "Uptime:"
uptime

echo
echo "Memory:"
free -h

echo
echo "Disk:"
df -h

echo
echo "Failed Services:"
systemctl --failed
```

### Script 2: Disk Monitor

Create:

```bash
nano disk-monitor.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

THRESHOLD=80

df -P -x tmpfs -x devtmpfs |
awk -v threshold="$THRESHOLD" '
NR > 1 {
    usage = $5
    gsub("%", "", usage)

    if (usage ~ /^[0-9]+$/ && usage >= threshold) {
        print "WARNING: " $6 " usage is " usage "%"
    }
}'
```

### Script 3: Service Checker

Create:

```bash
nano service-check.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

SERVICE_NAME="${1:-}"

if [[ -z "$SERVICE_NAME" ]]; then
    echo "Usage: $0 SERVICE_NAME" >&2
    exit 2
fi

if systemctl is-active --quiet "$SERVICE_NAME"; then
    echo "$SERVICE_NAME is running"
else
    echo "$SERVICE_NAME is not running"
    exit 1
fi
```

### Step 4: Make Scripts Executable

```bash
chmod +x *.sh
```

### Step 5: Execute the Scripts

```bash
./server-report.sh
```

```bash
./disk-monitor.sh
```

```bash
./service-check.sh ssh
```

Replace `ssh` with an actual service name if needed.

### Step 6: Validate Script Syntax

```bash
bash -n server-report.sh
bash -n disk-monitor.sh
bash -n service-check.sh
```

No output normally means the syntax check passed.

### Step 7: Run ShellCheck

If installed:

```bash
shellcheck *.sh
```

### Lab Questions

1. Why do DevOps engineers use Bash automation?
2. What is the purpose of `set -Eeuo pipefail`?
3. Why should variables be quoted?
4. What is idempotency?
5. What is the difference between cron and systemd timers?
6. Why should scheduled scripts use absolute paths?
7. Why is error handling important?
8. Why should automation use least privilege?
9. What is the purpose of `flock`?
10. When is Ansible more appropriate than Bash?

---

## 21. Interview Questions

**1. What is automation in DevOps?**

Automation is the use of scripts and tools to perform repetitive operational and infrastructure tasks with minimal manual intervention.

**2. Why is Bash important for DevOps engineers?**

Bash combines Linux commands into reusable scripts for monitoring, deployment, administration, and troubleshooting.

**3. What is cron?**

cron is a time-based scheduler used to execute commands and scripts at configured intervals.

**4. What is a systemd timer?**

A systemd timer is a unit that schedules another systemd unit, commonly a service.

**5. What is the difference between cron and systemd timers?**

Cron uses crontab scheduling. systemd timers integrate scheduled execution with systemd services, logging, and service management.

**6. What is idempotency?**

Idempotency means repeated execution produces the same intended final state without unnecessary duplicate changes.

**7. Why should automation scripts have exit codes?**

Exit codes allow other scripts and CI/CD pipelines to determine whether an operation succeeded or failed.

**8. Why is logging important in automation?**

Logs help identify what happened during execution and make troubleshooting easier.

**9. What is `flock`?**

`flock` provides file-based locking to help prevent multiple processes from running a protected operation simultaneously.

**10. Why should scripts avoid hardcoded secrets?**

Secrets in scripts can be exposed through source control, logs, backups, or unauthorized file access.

**11. What is ShellCheck?**

ShellCheck is a static analysis tool that identifies common problems in shell scripts.

**12. What does `bash -n` do?**

It checks Bash syntax without executing the script.

**13. What is configuration management?**

Configuration management maintains systems in a desired and consistent configuration.

**14. What is Ansible?**

Ansible is an automation and configuration management tool used to manage infrastructure and application configuration.

**15. When would you use Ansible instead of Bash?**

Ansible is generally more suitable for managing consistent configurations across multiple servers, while Bash is useful for smaller command-oriented automation tasks.

**16. Why should production automation be tested?**

Testing helps identify errors before automated tasks affect production infrastructure.

**17. How do you prevent a scheduled script from overlapping with another execution?**

Use appropriate locking mechanisms such as `flock`, or another scheduling and orchestration control.

**18. Why should automated deployments include health checks?**

Health checks help confirm that the application is responding correctly after deployment rather than relying only on command success.

---

## 22. Key Takeaways

- Automation reduces repetitive manual work.
- Bash is useful for Linux administration and DevOps scripts.
- Monitoring scripts can check CPU, memory, disk, and services.
- Health checks verify application responses.
- cron schedules recurring tasks.
- systemd timers integrate scheduled operations with systemd.
- Backup automation requires verification and tested restoration.
- CI/CD pipelines execute automation scripts.
- Docker and Kubernetes can be managed through scripts and APIs.
- Idempotency makes automation more reliable.
- `flock` helps prevent overlapping executions.
- Ansible is useful for managing configuration across multiple servers.
- ShellCheck and `bash -n` help validate scripts.
- Production automation requires logging, validation, error handling, and least privilege.

**Final takeaway:** A DevOps engineer should know how to convert repeated Linux administration tasks into safe, reliable, and maintainable automation.
