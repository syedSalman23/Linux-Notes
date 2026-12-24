
# Bash Scripting Projects and Real-World DevOps Automation

## 1. Introduction

Bash scripting is an important skill for Linux system administration and DevOps engineering.

We use Bash scripts to automate repetitive tasks instead of executing commands manually every time.

In previous topics, we learned:

- Variables and user input.
- Conditional statements.
- Loops.
- Functions.
- Input and output redirection.
- Pipes.
- Exit codes and error handling.
- Arrays.
- String manipulation.
- Command-line arguments.
- Cron scheduling.
- Script security and best practices.

Now we will combine these concepts through practical projects.

## 2. Project Overview

We will build the following projects:

| Project | Purpose |
|---|---|
| 1. Server Health Monitoring | Monitor basic Linux server resources |
| 2. Application Health Check | Check whether an application responds to HTTP requests |
| 3. Disk Usage Monitoring | Detect high filesystem usage |
| 4. Log Analysis | Search and summarize application errors |
| 5. Automated Backup | Create timestamped backups of application files |
| 6. Linux Service Monitoring | Check whether required services are active |
| 7. Docker Container Monitoring | Inspect Docker container status |
| 8. Scheduled Automation | Run monitoring scripts automatically using cron |

These projects use standard Linux commands and Bash features.

**Important:** Test scripts in your own practice environment before using them on production servers. Some commands require specific software, permissions, or system configuration.

---

# Project 1: Server Health Monitoring

## 3. Project Purpose

A DevOps engineer needs to monitor basic server information.

For example:

- Hostname.
- System uptime.
- Memory usage.
- Disk usage.
- Number of logged-in users.

Instead of running each command manually, we can create one script that collects this information.

### Technologies used

- Bash.
- Linux commands.
- Functions.
- Variables.
- Output redirection.

### Step 1: Create a project directory

```bash
mkdir -p ~/devops-bash-projects/server-monitor
cd ~/devops-bash-projects/server-monitor
```

### Step 2: Create the script

Create:

```text
server-health.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

# Display the server hostname
show_hostname() {
    echo "===== HOSTNAME ====="
    hostname
}

# Display system uptime
show_uptime() {
    echo
    echo "===== UPTIME ====="
    uptime
}

# Display memory information
show_memory() {
    echo
    echo "===== MEMORY ====="
    free -h
}

# Display disk information
show_disk() {
    echo
    echo "===== DISK USAGE ====="
    df -h
}

# Display logged-in users
show_users() {
    echo
    echo "===== LOGGED-IN USERS ====="
    who
}

# Main function
main() {
    echo "===== SERVER HEALTH REPORT ====="
    echo "Date: $(date)"
    
    show_hostname
    show_uptime
    show_memory
    show_disk
    show_users

    echo
    echo "===== REPORT COMPLETED ====="
}

main "$@"
```

### Step 3: Make the script executable

```bash
chmod +x server-health.sh
```

### Step 4: Execute the script

```bash
./server-health.sh
```

### Expected result

The script displays a report containing:

- Hostname.
- Uptime.
- Memory usage.
- Disk usage.
- Logged-in users.

The values depend on your server.

### Step 5: Save the report to a file

```bash
./server-health.sh > server-report.txt
```

Check:

```bash
cat server-report.txt
```

### Step 6: Append another report

```bash
./server-health.sh >> server-report.txt
```

### What you learned

- Creating reusable functions.
- Organizing scripts.
- Collecting Linux system information.
- Saving command output to files.
- Using a main function to control execution.

### Real DevOps use case

A server administrator can use this script to collect basic server information during routine checks.

It is a reporting script, not a complete monitoring system. It does not automatically generate alerts or continuously monitor resource usage.

---

# Project 2: Application Health Check

## 4. Project Purpose

Applications sometimes become unavailable because of:

- Application process failures.
- Network connectivity issues.
- Incorrect application configuration.
- Dependency failures.
- HTTP errors.

A DevOps engineer can create a script that periodically checks an application's health endpoint.

For this example, assume an application provides:

```text
http://127.0.0.1:8000/health
```

This is similar to a health endpoint used by a FastAPI application.

### Technologies used

- Bash.
- curl.
- Functions.
- Conditional statements.
- Logging.
- Exit codes.

### Step 1: Create a project directory

```bash
mkdir -p ~/devops-bash-projects/app-health
cd ~/devops-bash-projects/app-health
```

### Step 2: Create the script

Create:

```text
app-health.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_NAME="employee-api"
HEALTH_URL="http://127.0.0.1:8000/health"
TIMEOUT=5

LOG_FILE="$HOME/devops-bash-projects/app-health/health.log"

log_message() {
    local level="$1"
    local message="$2"

    printf '[%s] [%s] %s\n' \
        "$(date '+%F %T')" \
        "$level" \
        "$message" >> "$LOG_FILE"
}

check_dependencies() {
    if ! command -v curl > /dev/null 2>&1; then
        log_message "ERROR" "curl is not available"
        return 1
    fi
}

check_application() {
    local response

    if response=$(curl -fsS --max-time "$TIMEOUT" "$HEALTH_URL"); then
        log_message "SUCCESS" "$APP_NAME is responding"
        log_message "INFO" "Response: $response"
    else
        local status=$?

        log_message "ERROR" "$APP_NAME health check failed"
        return "$status"
    fi
}

main() {
    check_dependencies
    check_application

    echo "Health check completed"
}

main "$@"
```

### Step 3: Make the script executable

```bash
chmod +x app-health.sh
```

### Step 4: Execute the script

```bash
./app-health.sh
```

### Step 5: Check the log

```bash
cat health.log
```

Possible successful output:

```text
[2026-12-24 20:45:00] [SUCCESS] employee-api is responding
[2026-12-24 20:45:00] [INFO] Response: {"status":"healthy"}
```

The actual response depends on the application.

### Step 6: Check the exit status

Immediately after execution:

```bash
echo $?
```

Expected:

- `0` if the health check succeeds.
- Non-zero if a required command or HTTP health check fails.

### Explanation

`curl -fsS`:

- `-f` treats HTTP error responses as failures.
- `-s` suppresses the progress meter.
- `-S` displays errors even when silent mode is enabled.

`--max-time 5`:

- Limits the request duration to five seconds.

`log_message`:

- Writes timestamped messages to the log file.

`check_application`:

- Requests the application's health endpoint.
- Captures its response.
- Records success or failure.

### Real DevOps use case

This script can be used for:

- Application availability checks.
- Basic endpoint monitoring.
- Recording application health-check results.
- Scheduled checks through cron.

**Important:** A successful HTTP response proves only what the health endpoint reports. It does not automatically prove that all application dependencies are healthy.

---

# Project 3: Disk Usage Monitoring

## 5. Project Purpose

Disk space is an important resource on Linux servers.

When a filesystem becomes full, applications may experience problems such as:

- Failure to write log files.
- Database write failures.
- Failed deployments.
- Application errors.
- Inability to create temporary files.

We can create a script that checks disk usage and reports a warning when usage reaches a configured threshold.

### Technologies used

- Bash.
- `df`.
- `awk`.
- Conditional statements.
- Functions.

### Step 1: Create a project directory

```bash
mkdir -p ~/devops-bash-projects/disk-monitor
cd ~/devops-bash-projects/disk-monitor
```

### Step 2: Create the script

Create:

```text
disk-monitor.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

THRESHOLD=80
FILESYSTEM="/"

check_disk_usage() {
    local usage

    usage=$(df -P "$FILESYSTEM" | awk 'NR==2 {
        gsub("%", "", $5)
        print $5
    }')

    if [[ ! "$usage" =~ ^[0-9]+$ ]]; then
        echo "ERROR: Could not determine disk usage" >&2
        return 1
    fi

    echo "Filesystem: $FILESYSTEM"
    echo "Disk usage: ${usage}%"
    echo "Threshold: ${THRESHOLD}%"

    if (( usage >= THRESHOLD )); then
        echo "WARNING: Disk usage is above the configured threshold"
    else
        echo "STATUS: Disk usage is within the configured threshold"
    fi
}

main() {
    check_disk_usage
}

main "$@"
```

### Step 3: Execute the script

```bash
chmod +x disk-monitor.sh

./disk-monitor.sh
```

### Possible output

```text
Filesystem: /
Disk usage: 27%
Threshold: 80%
STATUS: Disk usage is within the configured threshold
```

The actual usage depends on your server.

### Step 4: Understand the commands

```bash
df -P /
```

Displays disk usage for the root filesystem.

The `-P` option requests a predictable, one-line-per-filesystem output format.

```bash
awk 'NR==2 {print $5}'
```

Extracts the fifth field from the second line.

The fifth field contains the usage percentage.

```bash
gsub("%", "", $5)
```

Removes the percentage symbol.

```bash
(( usage >= THRESHOLD ))
```

Compares the numeric usage against the threshold.

### Step 5: Change the threshold

For practice, change:

```bash
THRESHOLD=80
```

to:

```bash
THRESHOLD=20
```

Run the script again.

If the root filesystem usage is at least 20%, it should display a warning.

### Real DevOps use case

This script can be scheduled to check disk usage regularly.

It can also be extended to:

- Monitor multiple mount points.
- Write results to a log.
- Send alerts.
- Track usage over time.

**Important:** This checks filesystem usage. It does not check inode exhaustion, which is another possible cause of file creation failures.

---

# Project 4: Application Log Analysis

## 6. Project Purpose

Applications generate logs that help engineers understand application behavior.

Logs may contain:

- INFO messages.
- WARNING messages.
- ERROR messages.
- FAILED operations.
- Exception details.

A DevOps engineer needs to search logs and identify important errors quickly.

We can automate basic log analysis using Bash.

### Technologies used

- Bash.
- `grep`.
- `awk`.
- `sort`.
- `uniq`.
- Pipes.

### Step 1: Create a project directory

```bash
mkdir -p ~/devops-bash-projects/log-analysis
cd ~/devops-bash-projects/log-analysis
```

### Step 2: Create a sample log file

```bash
cat <<EOF > application.log
2026-12-24 10:00:00 INFO Application started
2026-12-24 10:01:00 ERROR Database connection failed
2026-12-24 10:02:00 INFO Health check passed
2026-12-24 10:03:00 ERROR Redis connection failed
2026-12-24 10:04:00 WARNING High memory usage
2026-12-24 10:05:00 ERROR Request processing failed
2026-12-24 10:06:00 INFO Application request completed
EOF
```

### Step 3: Create the script

Create:

```text
log-analysis.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

LOG_FILE="${1:-application.log}"

if [[ ! -f "$LOG_FILE" ]]; then
    echo "ERROR: Log file not found: $LOG_FILE" >&2
    exit 1
fi

echo "===== LOG ANALYSIS ====="
echo "File: $LOG_FILE"

echo
echo "===== ERROR MESSAGES ====="

grep -i "ERROR" "$LOG_FILE" || true

echo
echo "===== ERROR COUNT ====="

grep -ic "ERROR" "$LOG_FILE" || true

echo
echo "===== WARNING COUNT ====="

grep -ic "WARNING" "$LOG_FILE" || true

echo
echo "===== MESSAGE COUNTS BY LEVEL ====="

awk '{
    if ($3 ~ /^(INFO|ERROR|WARNING)$/) {
        count[$3]++
    }
}
END {
    for (level in count) {
        printf "%s: %d\n", level, count[level]
    }
}' "$LOG_FILE"

echo
echo "===== ANALYSIS COMPLETED ====="
```

### Step 4: Execute the script

```bash
chmod +x log-analysis.sh

./log-analysis.sh
```

### Step 5: Pass a log filename as an argument

```bash
./log-analysis.sh application.log
```

You can also use another log file:

```bash
./log-analysis.sh /var/log/syslog
```

Reading system logs may require additional permissions.

### Explanation

`LOG_FILE="${1:-application.log}"`:

- Uses the first argument when provided.
- Uses `application.log` when no argument is supplied.

`grep -i "ERROR"`:

- Searches for error messages.
- Ignores uppercase and lowercase differences.

`grep -ic "ERROR"`:

- Counts lines containing `ERROR`.

`awk`:

- Extracts the log level from the third field.
- Counts INFO, ERROR, and WARNING records.

`|| true`:

- Prevents grep's non-zero status from stopping this report when no matching lines are found.
- The script still does not distinguish "no match" from every possible grep error in those count sections.

### Real DevOps use case

This script can help with:

- Basic application log analysis.
- Finding repeated errors.
- Summarizing warning messages.
- Identifying issues during troubleshooting.

It is not a replacement for centralized log management platforms such as Loki, Elasticsearch, or CloudWatch Logs.

---

# Project 5: Automated Application Backup

## 7. Project Purpose

Application files and configurations should be backed up according to an appropriate retention policy.

A backup script can:

1. Check whether the source directory exists.
2. Create a backup directory.
3. Generate a timestamped archive.
4. Record the backup result.
5. Verify that the archive was created.

### Technologies used

- Bash.
- `tar`.
- `date`.
- `mkdir`.
- Functions.
- Exit-code handling.

### Step 1: Create project directories

```bash
mkdir -p ~/devops-bash-projects/backup/source
mkdir -p ~/devops-bash-projects/backup/backups
```

### Step 2: Create sample application files

```bash
echo "Application configuration" > ~/devops-bash-projects/backup/source/app.conf

echo "Application data" > ~/devops-bash-projects/backup/source/data.txt
```

### Step 3: Create the backup script

Create:

```text
backup.sh
```

Save it inside:

```text
~/devops-bash-projects/backup/
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

PROJECT_DIR="$HOME/devops-bash-projects/backup"

SOURCE_DIR="$PROJECT_DIR/source"
BACKUP_DIR="$PROJECT_DIR/backups"
LOG_FILE="$PROJECT_DIR/backup.log"

TIMESTAMP="$(date '+%Y%m%d_%H%M%S')"

BACKUP_FILE="$BACKUP_DIR/application-$TIMESTAMP.tar.gz"

log_message() {
    local message="$1"

    printf '[%s] %s\n' "$(date '+%F %T')" "$message" >> "$LOG_FILE"
}

create_backup() {
    if [[ ! -d "$SOURCE_DIR" ]]; then
        log_message "ERROR: Source directory does not exist"
        return 1
    fi

    mkdir -p "$BACKUP_DIR"

    log_message "Starting backup"

    if tar -czf "$BACKUP_FILE" -C "$SOURCE_DIR" .; then
        if [[ -s "$BACKUP_FILE" ]]; then
            log_message "SUCCESS: Backup created: $BACKUP_FILE"
            return 0
        fi

        log_message "ERROR: Backup archive is empty"
        return 1
    else
        log_message "ERROR: Backup creation failed"
        return 1
    fi
}

main() {
    create_backup

    echo "Backup process completed"
}

main "$@"
```

### Step 4: Make the script executable

```bash
chmod +x ~/devops-bash-projects/backup/backup.sh
```

### Step 5: Run the backup

```bash
~/devops-bash-projects/backup/backup.sh
```

### Step 6: Inspect the backup directory

```bash
ls -lh ~/devops-bash-projects/backup/backups/
```

You should see a timestamped archive.

Example filename:

```text
application-20261224_204500.tar.gz
```

### Step 7: Read the backup log

```bash
cat ~/devops-bash-projects/backup/backup.log
```

### Step 8: Inspect the archive contents

```bash
tar -tzf ~/devops-bash-projects/backup/backups/application-20261224_204500.tar.gz
```

Replace the example archive name with the actual file generated on your system.

### Explanation

`date '+%Y%m%d_%H%M%S'`:

- Generates a timestamp.
- Helps prevent backup files from overwriting each other.

`tar -czf`:

- `-c` creates an archive.
- `-z` compresses it using gzip.
- `-f` specifies the archive filename.

`-C "$SOURCE_DIR" .`:

- Changes to the source directory before adding its contents.
- Avoids storing an unnecessarily long absolute path inside the archive.

`[[ -s "$BACKUP_FILE" ]]`:

- Checks whether the archive exists and is non-empty.

### Important backup considerations

A successful archive command does not prove that your backup strategy is complete.

For real production backups, consider:

- Database-consistent backups.
- Encryption.
- Off-server storage.
- Backup retention.
- Access restrictions.
- Restore testing.
- Backup monitoring.

A backup that has never been restored and verified should not be assumed to be reliable.

---

# Project 6: Linux Service Monitoring

## 8. Project Purpose

Linux servers commonly run services such as:

- SSH.
- Docker.
- Nginx.
- Cron.
- Database services.

A DevOps engineer may need to check whether important services are active.

We can use `systemctl is-active` to automate these checks.

### Technologies used

- Bash.
- Arrays.
- Functions.
- `systemctl`.
- Conditional statements.

### Step 1: Create a project directory

```bash
mkdir -p ~/devops-bash-projects/service-monitor
cd ~/devops-bash-projects/service-monitor
```

### Step 2: Create the script

Create:

```text
service-monitor.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

SERVICES=("cron" "ssh")

check_service() {
    local service="$1"

    if systemctl is-active --quiet "$service"; then
        echo "[ACTIVE] $service"
    else
        echo "[NOT ACTIVE] $service"
    fi
}

main() {
    echo "===== SERVICE MONITOR ====="

    for service in "${SERVICES[@]}"; do
        check_service "$service"
    done

    echo "===== CHECK COMPLETED ====="
}

main "$@"
```

### Step 3: Execute the script

```bash
chmod +x service-monitor.sh

./service-monitor.sh
```

### Possible output

```text
===== SERVICE MONITOR =====
[ACTIVE] cron
[ACTIVE] ssh
===== CHECK COMPLETED =====
```

Actual service status depends on your Linux system.

### Step 4: Check a specific service manually

```bash
systemctl is-active cron
```

Check service details:

```bash
systemctl status cron
```

### Important

Service names can differ between Linux distributions.

For example:

- Ubuntu commonly uses `ssh` for the SSH server service.
- Other distributions may use `sshd`.
- The Docker service is usually called `docker` when installed through the standard package.

### Real DevOps use case

This script can provide a quick service-status report during routine server checks.

It does not restart services or investigate why a service is inactive.

---

# Project 7: Docker Container Monitoring

## 9. Project Purpose

DevOps engineers frequently manage applications running inside Docker containers.

A simple monitoring script can collect:

- Container names.
- Container IDs.
- Container status.
- Running containers.

We will use Docker commands to inspect container information.

**This project is read-only. It does not stop, restart, or remove containers.**

### Technologies used

- Bash.
- Docker CLI.
- Functions.
- Command availability checks.
- Conditional statements.

### Step 1: Create a project directory

```bash
mkdir -p ~/devops-bash-projects/docker-monitor
cd ~/devops-bash-projects/docker-monitor
```

### Step 2: Create the script

Create:

```text
docker-monitor.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

LOG_FILE="$HOME/devops-bash-projects/docker-monitor/docker-status.log"

log_message() {
    local message="$1"

    printf '[%s] %s\n' "$(date '+%F %T')" "$message" >> "$LOG_FILE"
}

check_docker() {
    if ! command -v docker > /dev/null 2>&1; then
        log_message "ERROR: Docker command is unavailable"
        return 1
    fi

    if ! docker info > /dev/null 2>&1; then
        log_message "ERROR: Docker daemon is unavailable or inaccessible"
        return 1
    fi
}

show_containers() {
    local output

    if output=$(docker ps -a --format '{{.Names}} | {{.Status}}'); then
        log_message "Container information collected"

        printf '%s\n' "$output"

        log_message "Container information:"
        log_message "$output"
    else
        log_message "ERROR: Failed to collect container information"
        return 1
    fi
}

main() {
    log_message "Starting Docker monitoring"

    check_docker
    show_containers

    log_message "Docker monitoring completed"
}

main "$@"
```

### Step 3: Make the script executable

```bash
chmod +x docker-monitor.sh
```

### Step 4: Execute the script

```bash
./docker-monitor.sh
```

### Step 5: Inspect the log

```bash
cat docker-status.log
```

### Explanation

`command -v docker`:

- Checks whether the Docker command is available.

`docker info`:

- Checks whether the Docker client can communicate with the Docker daemon and retrieve its information.

`docker ps -a`:

- Lists all containers, including stopped containers.

`--format`:

- Selects the container name and status fields.

### Important

If Docker access fails, possible reasons include:

- Docker daemon is not running.
- User lacks Docker socket permissions.
- Docker CLI is not installed.
- Docker daemon is unavailable.

Do not automatically assume which cause is responsible.

Investigate the actual error before making changes.

### Real DevOps use case

This script can collect container status during routine monitoring and troubleshooting.

It is a basic reporting tool, not a complete container monitoring platform.

---

# Project 8: Schedule Monitoring Scripts Using Cron

## 10. Project Purpose

We now have multiple monitoring scripts.

Running each script manually is not convenient.

Cron can execute them automatically at scheduled intervals.

For this example, we will schedule the application health check.

### Step 1: Check the cron service

On Ubuntu:

```bash
systemctl is-active cron
```

### Step 2: Make sure the script works manually

```bash
~/devops-bash-projects/app-health/app-health.sh
```

Fix any problems before scheduling it.

### Step 3: Open your crontab

```bash
crontab -e
```

Add:

```text
*/5 * * * * /home/ubuntu/devops-bash-projects/app-health/app-health.sh
```

This runs the health check every five minutes.

### Step 4: Verify the cron entry

```bash
crontab -l
```

### Step 5: Check the health log

```bash
tail -20 ~/devops-bash-projects/app-health/health.log
```

### Step 6: Check cron logs if the job does not execute

```bash
sudo journalctl -u cron -n 50
```

### Important

Cron may run with a different PATH and environment from your interactive shell.

Use absolute paths and make sure the scheduled user has the required permissions.

### Step 7: Remove the practice cron entry after testing

```bash
crontab -e
```

Remove the entry you added and save the file when you no longer need it.

---

# 11. Combining Projects into One DevOps Bash Repository

We have created several independent automation scripts.

For a GitHub portfolio, organize them into a clean project structure.

Example:

```text
DevOps-Bash-Automation/
│
├── README.md
│
├── server-monitor/
│   └── server-health.sh
│
├── app-health/
│   └── app-health.sh
│
├── disk-monitor/
│   └── disk-monitor.sh
│
├── log-analysis/
│   └── log-analysis.sh
│
├── backup/
│   └── backup.sh
│
├── service-monitor/
│   └── service-monitor.sh
│
├── docker-monitor/
│   └── docker-monitor.sh
│
└── cron-automation/
    └── README.md
```

Each project should have a clear purpose and its own documentation.

### Why is this structure useful?

- Easier to understand.
- Easier to maintain.
- Easier to test.
- Easier to demonstrate during interviews.
- Keeps unrelated scripts separate.

---

# 12. GitHub README Example

A project repository should explain what it does, how to use it, and what technologies are involved.

Create a `README.md` file.

Example:

```markdown
# DevOps Bash Automation

## About

This repository contains practical Bash automation scripts
created to develop Linux administration and DevOps skills.

The projects cover monitoring, troubleshooting, backup
automation, log analysis, Docker, and cron scheduling.

## Projects

| Project | Description |
|---|---|
| Server Monitor | Collects basic server information |
| Application Health Check | Checks application HTTP health |
| Disk Monitor | Checks filesystem usage |
| Log Analysis | Searches and summarizes application logs |
| Backup Automation | Creates timestamped backups |
| Service Monitor | Checks systemd service status |
| Docker Monitor | Reports Docker container status |
| Cron Automation | Schedules scripts using cron |

## Technologies

- Linux
- Bash
- Shell scripting
- Docker
- systemd
- Cron
- curl
- grep
- awk
- sed

## Usage

Clone the repository:

    git clone <your-repository-url>

Enter a project directory:

    cd DevOps-Bash-Automation/server-monitor

Make the script executable:

    chmod +x server-health.sh

Run the script:

    ./server-health.sh

## Safety

These scripts are learning projects.

Review paths, permissions, environment variables, and
commands before using them in production environments.

## Learning Objectives

- Automate repetitive Linux tasks.
- Write reusable Bash functions.
- Handle script failures.
- Monitor basic server resources.
- Analyze application logs.
- Practice DevOps automation.
```

Replace `<your-repository-url>` with the actual repository URL before committing the README.

---

# 13. Testing and Validation Workflow

Before committing Bash scripts to GitHub, follow a basic validation workflow.

### Step 1: Check the script syntax

```bash
bash -n script.sh
```

### Step 2: Run ShellCheck

```bash
shellcheck script.sh
```

### Step 3: Check file permissions

```bash
ls -l script.sh
```

### Step 4: Execute the script

```bash
bash script.sh
```

### Step 5: Test invalid conditions

Examples:

- Missing input.
- Missing file.
- Unavailable application endpoint.
- Missing command dependency.
- Inaccessible directory.

### Step 6: Inspect the output

Verify:

- Success messages.
- Error messages.
- Exit status.
- Log entries.

### Step 7: Review security

Confirm:

- No credentials are hardcoded.
- User input is validated.
- Variables are quoted.
- No unnecessary root privileges are used.
- Destructive commands have been reviewed.

### Step 8: Commit to GitHub

Example:

```bash
git status

git add .

git commit -m "Add DevOps Bash automation projects"

git push
```

Only commit files you intend to publish. Check that logs, credentials, backups, and temporary files are not included.

---

# 14. Important DevOps Concepts Demonstrated

| Bash Concept | Where It Was Used |
|---|---|
| Variables | All projects |
| Functions | Server and application monitoring |
| Conditional statements | Application and service checks |
| Loops | Service monitoring |
| Arrays | Service monitoring |
| Command substitution | Date and command output |
| Redirection | Report and log creation |
| Pipes | Log analysis |
| `grep` | Searching errors |
| `awk` | Extracting log fields |
| Exit codes | Application health checks |
| Error handling | Backup and Docker monitoring |
| Cron | Scheduled health checks |
| File permissions | Script execution |
| ShellCheck | Script validation |

These are practical examples of how basic Bash concepts are combined in DevOps work.

---

# 15. Interview Discussion: Explain Your Projects

During an interview, you should be able to explain:

1. What problem does the script solve?
2. Why did you choose Bash?
3. Which Linux commands did you use?
4. How does the script detect failure?
5. How did you test the script?
6. What happens if a required command is missing?
7. How are logs generated?
8. How would you schedule the script?
9. How would you handle a production failure?
10. What security precautions did you follow?

### Example: Explain the application health-check project

**Question: What Bash automation project have you built?**

Example explanation:

"I created a Bash script to check application availability using its HTTP health endpoint. The script validates that curl is available, sends an HTTP request with a timeout, records timestamped success or failure messages, and returns an appropriate exit status. I also tested the script manually and explored scheduling it with cron."

Use this explanation only after you have actually built and tested the project.

Do not claim that the script provides complete production monitoring or alerting unless those features have actually been implemented.

---

# 16. Project Improvement Ideas

After completing the basic versions, improve the projects gradually.

| Existing Project | Possible Improvement |
|---|---|
| Server Monitor | Add configurable resource thresholds |
| Application Health Check | Add retries and alert notifications |
| Disk Monitor | Monitor multiple mount points and inodes |
| Log Analysis | Report most frequent errors |
| Backup Automation | Add restore verification and off-server storage |
| Service Monitor | Generate a summary report |
| Docker Monitor | Report unhealthy containers and resource usage |
| Cron Automation | Add execution logging and overlap prevention |

### Further DevOps integration

These projects can eventually be integrated with:

- Jenkins.
- GitHub Actions.
- Docker.
- AWS EC2.
- Amazon CloudWatch.
- Prometheus and Grafana.
- Linux systemd services.

For example, ShellCheck and Bash syntax validation can be added to a CI pipeline so that scripts are checked before changes are merged.

---

# 17. Hands-on Project Completion Checklist

Use this checklist as you build your projects.

## Project 1: Server Health Monitoring

- [ ] Create the project directory.
- [ ] Write the Bash script.
- [ ] Collect hostname and uptime.
- [ ] Collect memory information.
- [ ] Collect disk information.
- [ ] Save a report to a file.

## Project 2: Application Health Check

- [ ] Create the health-check script.
- [ ] Check curl availability.
- [ ] Test the HTTP endpoint.
- [ ] Configure a request timeout.
- [ ] Record success and failure messages.
- [ ] Verify exit status.

## Project 3: Disk Usage Monitoring

- [ ] Read disk usage using `df`.
- [ ] Extract usage using `awk`.
- [ ] Configure a threshold.
- [ ] Display warning messages.
- [ ] Test different thresholds.

## Project 4: Log Analysis

- [ ] Create a sample log.
- [ ] Search error messages.
- [ ] Count error lines.
- [ ] Count warnings.
- [ ] Extract fields using `awk`.

## Project 5: Automated Backup

- [ ] Create a source directory.
- [ ] Create a backup directory.
- [ ] Generate a timestamped archive.
- [ ] Check the archive.
- [ ] Inspect archive contents.
- [ ] Review backup logs.

## Project 6: Service Monitoring

- [ ] Create a service array.
- [ ] Check service status.
- [ ] Use a reusable function.
- [ ] Display service results.

## Project 7: Docker Monitoring

- [ ] Check Docker command availability.
- [ ] Check Docker daemon accessibility.
- [ ] List all containers.
- [ ] Display container names and status.
- [ ] Save monitoring output.

## Project 8: Cron Automation

- [ ] Create a scheduled script.
- [ ] Test it manually.
- [ ] Add a cron entry.
- [ ] Verify execution.
- [ ] Inspect logs.
- [ ] Remove practice schedule entries.

---

# 18. Key Takeaways

1. Bash can automate many repetitive Linux administration tasks.
2. Functions help organize reusable automation code.
3. Exit codes help identify failures.
4. `curl` can be used for basic application health checks.
5. `df` and `awk` can be combined for disk monitoring.
6. `grep` and `awk` are useful for log analysis.
7. `tar` can create compressed backups.
8. `systemctl` can check Linux service status.
9. Docker commands can collect container information.
10. Cron can execute scripts automatically.
11. ShellCheck helps identify common scripting mistakes.
12. GitHub provides a way to document and version-control your automation projects.

**The goal is not just to know Bash commands. The goal is to use Bash to solve practical Linux and DevOps problems safely and reliably.**

---

# 19. Final Learning Recommendation

Complete the projects in this order:

1. Server Health Monitoring.
2. Application Health Check.
3. Disk Usage Monitoring.
4. Log Analysis.
5. Automated Backup.
6. Linux Service Monitoring.
7. Docker Container Monitoring.
8. Cron Automation.

Do not try to build everything in one day.

For each project:

- Understand the purpose.
- Write the script yourself.
- Execute it.
- Test a failure condition.
- Review the output.
- Run ShellCheck.
- Document it in GitHub.

A project is worth adding to your portfolio when you understand how it works and can explain the decisions you made.

---

# 20. Next Topic

**Bash Scripting Interview Questions and Practical Assessment**

In the next document, we will cover:

- Important Bash interview questions.
- Linux command-line scripting problems.
- Variables and arguments exercises.
- Conditions and loops.
- Functions and arrays.
- Text processing.
- File handling.
- Error handling.
- DevOps-oriented Bash problems.
- Practical scripting assessment exercises.
