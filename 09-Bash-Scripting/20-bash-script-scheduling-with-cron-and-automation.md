
# Bash Script Scheduling with Cron and Automation

## 1. Introduction to Cron

Cron is a Linux utility that runs commands and scripts automatically according to a schedule.

For example, you may want to:

- Run a backup every day.
- Check application health every five minutes.
- Collect server information every hour.
- Clean old temporary files every week.
- Generate reports at the end of each day.

Instead of manually executing these scripts, you can schedule them using cron.

### Example

Suppose you have a Bash script:

```bash
#!/usr/bin/env bash

echo "Backup started"
date
```

You can configure cron to execute this script every day at a specific time.

### Why is cron useful in DevOps?

Cron is commonly used for:

- Automated backups.
- Scheduled health checks.
- Log maintenance.
- Database backup jobs.
- Periodic monitoring scripts.
- Automated reports.
- Routine server administration.

---

## 2. Understanding Cron and Crontab

Two important terms are used when working with cron.

### 2.1 Cron

Cron is the background service that checks scheduled jobs and executes them at the appropriate times.

On Ubuntu, the service is normally named `cron`.

Check its status:

```bash
systemctl status cron
```

Check whether it is active:

```bash
systemctl is-active cron
```

Possible output:

```text
active
```

### 2.2 Crontab

Crontab stands for cron table.

It contains the schedule entries that tell cron which commands to execute and when.

View your current crontab:

```bash
crontab -l
```

Edit your crontab:

```bash
crontab -e
```

The first time you execute `crontab -e`, the system may ask you to select a text editor.

### Difference

| Term | Meaning |
|---|---|
| Cron | Background service that executes scheduled jobs |
| Crontab | File containing scheduled job definitions |
| Cron job | A scheduled command or script |

---

## 3. Understanding Cron Syntax

A standard cron entry contains five time fields followed by a command.

Syntax:

```text
* * * * * command
```

The five fields represent:

| Field | Position | Allowed Values |
|---|---:|---|
| Minute | 1 | 0–59 |
| Hour | 2 | 0–23 |
| Day of month | 3 | 1–31 |
| Month | 4 | 1–12 |
| Day of week | 5 | 0–7 |

For the day of the week:

- `0` and `7` represent Sunday.
- `1` represents Monday.
- `2` represents Tuesday.
- `3` represents Wednesday.
- `4` represents Thursday.
- `5` represents Friday.
- `6` represents Saturday.

### Example

```text
30 8 * * * /home/ubuntu/backup.sh
```

Explanation:

| Field | Value | Meaning |
|---|---|---|
| Minute | `30` | At minute 30 |
| Hour | `8` | At 8 AM |
| Day of month | `*` | Every day of the month |
| Month | `*` | Every month |
| Day of week | `*` | Every day of the week |

This job runs every day at 8:30 AM according to the cron system's timezone.

### Important

Cron uses a 24-hour clock.

Examples:

| Time | Cron Hour |
|---|---:|
| 8 AM | `8` |
| 12 PM | `12` |
| 3 PM | `15` |
| 6 PM | `18` |
| 11 PM | `23` |

---

## 4. Understanding Cron Special Characters

Cron supports special characters that make scheduling easier.

### 4.1 Asterisk `*`

The asterisk means every possible value in that field.

Example:

```text
* * * * * command
```

Runs every minute.

Another example:

```text
0 * * * * command
```

Runs at the start of every hour.

### 4.2 Comma `,`

A comma specifies multiple values.

Example:

```text
0 9,15,20 * * * command
```

Runs every day at:

- 9:00 AM
- 3:00 PM
- 8:00 PM

### 4.3 Hyphen `-`

A hyphen specifies a range.

Example:

```text
0 9 * * 1-5 command
```

Runs at 9:00 AM from Monday through Friday.

### 4.4 Slash `/`

A slash specifies an interval or step value.

Example:

```text
*/5 * * * * command
```

Runs every five minutes.

Another example:

```text
0 */2 * * * command
```

Runs every two hours, at minutes `0`.

### Summary

| Character | Meaning | Example |
|---|---|---|
| `*` | Every value | `* * * * *` |
| `,` | Multiple selected values | `0 9,15 * * *` |
| `-` | Range of values | `0 9 * * 1-5` |
| `/` | Step or interval | `*/5 * * * *` |

---

## 5. Common Cron Schedule Examples

These are useful schedules to remember.

| Cron Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every five minutes |
| `*/10 * * * *` | Every ten minutes |
| `*/15 * * * *` | Every fifteen minutes |
| `0 * * * *` | Every hour |
| `0 */2 * * *` | Every two hours |
| `0 8 * * *` | Every day at 8 AM |
| `30 18 * * *` | Every day at 6:30 PM |
| `0 9 * * 1-5` | Weekdays at 9 AM |
| `0 10 * * 0` | Every Sunday at 10 AM |
| `0 0 1 * *` | First day of every month at midnight |
| `0 0 1 1 *` | Every January 1 at midnight |
| `30 23 * * 5` | Every Friday at 11:30 PM |

### Important

A cron schedule specifies when a command should start. It does not guarantee that the command will finish before the next scheduled execution.

For long-running jobs, consider preventing overlapping executions.

---

## 6. Day of Month and Day of Week Together

Cron has an important scheduling rule when both the day-of-month and day-of-week fields are restricted.

On Ubuntu's commonly used cron implementation, when both fields contain specific restrictions, the job runs when either field matches.

Example:

```text
0 9 1 * 1 command
```

This means:

- 9 AM on the first day of each month, OR
- 9 AM every Monday.

It does not require both conditions to be true.

This behavior is important because it can produce more executions than expected.

For easier scheduling, use `*` in one of these fields when you only want the other field to control the schedule.

---

## 7. Managing Your User Crontab

Each user can have their own crontab.

### 7.1 View existing cron jobs

```bash
crontab -l
```

This displays the current user's scheduled jobs.

### 7.2 Edit your crontab

```bash
crontab -e
```

This opens the current user's crontab for editing.

Example entry:

```text
*/5 * * * * /home/ubuntu/health-check.sh
```

This schedules the script every five minutes.

### 7.3 Remove a cron job

Open the crontab:

```bash
crontab -e
```

Remove only the entry you no longer need, then save the file.

### 7.4 Remove the entire user crontab

```bash
crontab -r
```

**Warning:** This removes all cron entries belonging to the current user. It is not the command for removing just one job.

Always inspect the crontab before making changes:

```bash
crontab -l
```

### 7.5 Edit another user's crontab

A user with appropriate administrative privileges can manage another user's crontab.

Example:

```bash
sudo crontab -u ubuntu -l
```

Edit:

```bash
sudo crontab -u ubuntu -e
```

Use this only when you intentionally need to manage that user's scheduled jobs.

---

## 8. Creating Your First Cron Job

Let's create a simple script that writes the current date and time into a log file.

### Step 1: Create a practice directory

```bash
mkdir -p ~/cron-lab
```

### Step 2: Create a Bash script

Create:

```text
/home/ubuntu/cron-lab/date-log.sh
```

Add:

```bash
#!/usr/bin/env bash

echo "Cron job executed at: $(date)" >> /home/ubuntu/cron-lab/date.log
```

### Step 3: Make the script executable

```bash
chmod +x /home/ubuntu/cron-lab/date-log.sh
```

### Step 4: Execute it manually

```bash
/home/ubuntu/cron-lab/date-log.sh
```

Check the output:

```bash
cat /home/ubuntu/cron-lab/date.log
```

Possible output:

```text
Cron job executed at: Thu Dec 24 20:45:00 UTC 2026
```

The exact output depends on your system date, time, and timezone.

### Step 5: Add a cron entry

Open your crontab:

```bash
crontab -e
```

Add:

```text
*/5 * * * * /home/ubuntu/cron-lab/date-log.sh
```

Save and exit.

### Step 6: Verify the cron entry

```bash
crontab -l
```

You should see:

```text
*/5 * * * * /home/ubuntu/cron-lab/date-log.sh
```

The script is now scheduled to run every five minutes.

### Step 7: Check the log

After a scheduled execution, run:

```bash
cat /home/ubuntu/cron-lab/date.log
```

You should see additional entries.

For the lab, remove the practice entry from `crontab -e` after testing.

This prevents an unnecessary job from continuing to run.

---

## 9. Scheduling Scripts at Different Intervals

Let's look at common automation examples.

### Example 1: Every minute

```text
* * * * * /home/ubuntu/scripts/check-health.sh
```

Useful for a simple frequent check, provided the script finishes quickly.

### Example 2: Every five minutes

```text
*/5 * * * * /home/ubuntu/scripts/check-health.sh
```

Useful for periodic application health checks.

### Example 3: Every hour

```text
0 * * * * /home/ubuntu/scripts/server-report.sh
```

Useful for generating hourly server reports.

### Example 4: Every day at midnight

```text
0 0 * * * /home/ubuntu/scripts/daily-backup.sh
```

Useful for daily backup automation.

### Example 5: Every Sunday at 2 AM

```text
0 2 * * 0 /home/ubuntu/scripts/weekly-maintenance.sh
```

Useful for weekly maintenance tasks.

### Example 6: First day of every month

```text
0 0 1 * * /home/ubuntu/scripts/monthly-report.sh
```

Useful for monthly reporting.

### Example 7: Weekdays at 9 AM

```text
0 9 * * 1-5 /home/ubuntu/scripts/workday-report.sh
```

Useful for business-day reporting.

---

## 10. Special Cron Strings

Cron supports special scheduling strings in many implementations.

Common examples include:

| Special String | Meaning |
|---|---|
| `@reboot` | Run when the cron service processes jobs after system startup |
| `@yearly` | Once a year |
| `@annually` | Once a year |
| `@monthly` | Once a month |
| `@weekly` | Once a week |
| `@daily` | Once a day |
| `@midnight` | Once a day at midnight |
| `@hourly` | Once an hour |

### Example 1: Run a script at reboot

```text
@reboot /home/ubuntu/scripts/startup-check.sh
```

This schedules the command for the cron startup event.

It does not guarantee that every application dependency or network service is ready when the command runs.

### Example 2: Run a daily report

```text
@daily /home/ubuntu/scripts/daily-report.sh
```

### Example 3: Run an hourly task

```text
@hourly /home/ubuntu/scripts/hourly-check.sh
```

The actual execution times are determined by the cron implementation and system scheduling environment.

---

## 11. Cron Job Output and Logging

When cron runs a command, the command may produce standard output and standard error.

It is important to decide where that output should go.

### 11.1 Redirect stdout to a log file

Example:

```text
*/5 * * * * /home/ubuntu/scripts/health-check.sh >> /home/ubuntu/cron-lab/health.log
```

This appends normal output to `health.log`.

### 11.2 Redirect stderr to a separate file

```text
*/5 * * * * /home/ubuntu/scripts/health-check.sh >> /home/ubuntu/cron-lab/health.log 2>> /home/ubuntu/cron-lab/health-error.log
```

Explanation:

- `>> health.log` appends standard output.
- `2>> health-error.log` appends standard error.

### 11.3 Redirect both stdout and stderr to one file

```text
*/5 * * * * /home/ubuntu/scripts/health-check.sh >> /home/ubuntu/cron-lab/health.log 2>&1
```

Both normal output and errors go into the same log file.

### 11.4 Discard command output

```text
*/5 * * * * /home/ubuntu/scripts/health-check.sh > /dev/null 2>&1
```

This discards both stdout and stderr.

Be careful: discarding errors can make troubleshooting more difficult.

### Best practice

For important automation tasks:

- Save useful output.
- Capture errors.
- Include timestamps in log messages.
- Check exit statuses.
- Make sure log files do not grow indefinitely.

---

## 12. Cron Environment Variables

One of the most common cron problems is that a script works manually but fails when executed by cron.

One reason is the difference between the interactive shell environment and cron's execution environment.

### Interactive terminal

When you log in and run:

```bash
echo "$PATH"
```

You may see several directories.

For example:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Your interactive shell may also load configuration files that define additional variables.

### Cron environment

Cron normally uses a limited environment.

A cron job may not have the same:

- PATH.
- Shell configuration.
- Working directory.
- User environment variables.
- Application-specific environment settings.

### Problem example

Suppose a script contains:

```bash
#!/usr/bin/env bash

docker ps
```

It works in your terminal but fails under cron because the Docker executable cannot be found in the environment used by cron.

### Solution 1: Use absolute command paths

Find the command path:

```bash
command -v docker
```

Example output:

```text
/usr/bin/docker
```

Use the absolute path:

```bash
#!/usr/bin/env bash

/usr/bin/docker ps
```

### Solution 2: Define PATH explicitly

At the top of a script:

```bash
#!/usr/bin/env bash

PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

export PATH
```

Use a PATH suitable for your actual system.

### Solution 3: Define variables inside the cron entry

Example:

```text
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

*/5 * * * * /home/ubuntu/scripts/health-check.sh
```

### Solution 4: Use absolute paths for files

Avoid relying on the current working directory.

Less reliable:

```bash
echo "Check completed" >> health.log
```

More reliable:

```bash
echo "Check completed" >> /home/ubuntu/cron-lab/health.log
```

### Important

Cron jobs should not depend on interactive shell startup files unless you deliberately arrange for those files to be loaded.

Keep scripts self-contained and define the environment they need.

---

## 13. Understanding Cron's Working Directory

Cron does not necessarily execute commands from the directory where your script is stored.

For a user crontab, the command normally starts with the user's home directory as its working directory, but scripts should not depend on that behavior.

### Example

Suppose your script is located at:

```text
/home/ubuntu/scripts/backup.sh
```

It contains:

```bash
#!/usr/bin/env bash

tar -czf backup.tar.gz /home/ubuntu/application
```

The backup file is created relative to the working directory.

That may not be the directory you intended.

### Better approach: Use an absolute output path

```bash
#!/usr/bin/env bash

tar -czf /home/ubuntu/backups/backup.tar.gz /home/ubuntu/application
```

### Alternative: Change directory explicitly

```bash
#!/usr/bin/env bash

cd /home/ubuntu/application || exit 1

tar -czf /home/ubuntu/backups/application-backup.tar.gz .
```

Explanation:

- `cd` changes the working directory.
- `|| exit 1` stops the script if changing directories fails.
- The archive destination is an absolute path.

**Best practice:** Use absolute paths in cron scripts for input files, output files, scripts, and important commands.

---

## 14. Understanding the Cron Timezone

Cron schedules depend on the system's configured timezone unless a supported cron-specific timezone configuration is used.

Check the system timezone:

```bash
timedatectl
```

Display only the timezone:

```bash
timedatectl show --property=Timezone --value
```

Example:

```text
Asia/Kolkata
```

Check the current date and time:

```bash
date
```

### Example

If the server uses:

```text
Asia/Kolkata
```

Then:

```text
30 8 * * * /home/ubuntu/scripts/report.sh
```

is scheduled for 8:30 AM Indian Standard Time.

If the system uses UTC, the same schedule runs at 8:30 AM UTC.

### Important

Do not assume that your local laptop timezone and your EC2 server timezone are the same.

Check the server's timezone before creating schedules.

For production servers, choose a timezone deliberately and document it.

---

## 15. System Crontab and User Crontab

Linux supports different locations for cron jobs.

### 15.1 User crontab

Managed using:

```bash
crontab -e
```

A user crontab entry has five time fields followed by a command.

Example:

```text
0 8 * * * /home/ubuntu/scripts/report.sh
```

The job runs as the owner of that user crontab.

### 15.2 System crontab

The system-wide crontab is commonly located at:

```text
/etc/crontab
```

View it:

```bash
cat /etc/crontab
```

A system crontab entry includes an additional username field.

General format:

```text
minute hour day month weekday username command
```

Example:

```text
0 8 * * * root /usr/local/sbin/system-report.sh
```

This schedules the command to run as `root` every day at 8 AM.

### 15.3 Cron directories

Ubuntu systems commonly provide these directories:

| Directory | Purpose |
|---|---|
| `/etc/cron.hourly/` | Scripts run hourly |
| `/etc/cron.daily/` | Scripts run daily |
| `/etc/cron.weekly/` | Scripts run weekly |
| `/etc/cron.monthly/` | Scripts run monthly |

These directories are normally processed by system scheduling mechanisms such as `run-parts`.

A script placed in one of these directories must follow the naming and execution requirements of the system's `run-parts` implementation.

### Important difference

| User Crontab | System Crontab |
|---|---|
| Managed with `crontab -e` | Managed through system configuration |
| No username field | Includes username field in `/etc/crontab` |
| Runs as the crontab owner | Runs as the specified user |
| Usually used for user-specific automation | Often used for system administration tasks |

Do not edit system cron files casually on a production server.

---

## 16. Checking Cron Service and Logs

If a cron job does not execute, start by checking the cron service.

### Step 1: Check service status

```bash
systemctl status cron
```

### Step 2: Check whether the service is active

```bash
systemctl is-active cron
```

Expected output when running:

```text
active
```

### Step 3: View cron logs

On Ubuntu systems using the systemd journal:

```bash
sudo journalctl -u cron
```

View recent entries:

```bash
sudo journalctl -u cron -n 50
```

Follow new log entries:

```bash
sudo journalctl -u cron -f
```

### Step 4: Check syslog

On Ubuntu systems that maintain `/var/log/syslog`:

```bash
sudo grep CRON /var/log/syslog
```

Search for entries related to your user:

```bash
sudo grep "CRON" /var/log/syslog | grep "ubuntu"
```

The exact log configuration depends on the system.

### Step 5: Check your crontab

```bash
crontab -l
```

Confirm that the job is present and its schedule is correct.

---

## 17. Preventing Overlapping Cron Jobs

Consider a script scheduled every five minutes.

Suppose the script takes ten minutes to complete.

A new execution may start while the previous execution is still running.

This can cause:

- Duplicate processing.
- Multiple backup operations.
- Resource consumption.
- Conflicting file updates.
- Unexpected application behavior.

### Solution: Use `flock`

`flock` is a Linux utility that manages file locks.

It can help ensure that only one instance of a scheduled script runs at a time.

Example cron entry:

```text
*/5 * * * * /usr/bin/flock -n /tmp/health-check.lock /home/ubuntu/scripts/health-check.sh
```

Explanation:

- `/usr/bin/flock` runs a command while holding a lock.
- `-n` means do not wait for an existing lock.
- `/tmp/health-check.lock` is the lock file.
- If another process holds the lock, the new execution does not run the command.

### Check whether flock is available

```bash
command -v flock
```

### Important

A lock file is a coordination mechanism, not a substitute for validating the actual work performed.

Use a lock path with appropriate permissions and consider whether different users should share the same lock.

---

## 18. Practical DevOps Example: Scheduled Application Health Check

Let's create a script that checks whether an application health endpoint responds successfully.

Assume the application exposes:

```text
http://127.0.0.1:8000/health
```

### Step 1: Create a practice directory

```bash
mkdir -p /home/ubuntu/cron-lab
```

### Step 2: Create the health-check script

Create:

```text
/home/ubuntu/cron-lab/health-check.sh
```

Add:

```bash
#!/usr/bin/env bash

PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
export PATH

LOG_FILE="/home/ubuntu/cron-lab/health-check.log"
URL="http://127.0.0.1:8000/health"

log_message() {
    local message="$1"

    printf '%s - %s\n' "$(date '+%F %T')" "$message" >> "$LOG_FILE"
}

if ! command -v curl > /dev/null 2>&1; then
    log_message "ERROR: curl command is unavailable"
    exit 1
fi

if curl -fsS --max-time 5 "$URL" > /dev/null; then
    log_message "SUCCESS: Application health check passed"
else
    log_message "ERROR: Application health check failed"
    exit 1
fi
```

### Step 3: Make the script executable

```bash
chmod +x /home/ubuntu/cron-lab/health-check.sh
```

### Step 4: Test it manually

```bash
/home/ubuntu/cron-lab/health-check.sh
```

### Step 5: Check the log

```bash
cat /home/ubuntu/cron-lab/health-check.log
```

Example output:

```text
2026-12-24 20:45:00 - SUCCESS: Application health check passed
```

The result depends on whether the application is responding.

### Step 6: Schedule it

Open the crontab:

```bash
crontab -e
```

Add:

```text
*/5 * * * * /home/ubuntu/cron-lab/health-check.sh
```

The health check is now scheduled every five minutes.

### What this example demonstrates

- A Bash function.
- Command availability checks.
- HTTP health checks.
- Error handling.
- Timestamped logging.
- Absolute paths.
- Cron scheduling.

### Important

This script checks the HTTP health endpoint only. Whether the application is fully healthy depends on what that endpoint verifies.

---

## 19. Practical DevOps Example: Daily Server Information Report

Let's create a script that collects basic server information.

Create:

```text
/home/ubuntu/cron-lab/server-report.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

REPORT_DIR="/home/ubuntu/cron-lab/reports"
REPORT_FILE="$REPORT_DIR/server-report-$(date +%F).log"

mkdir -p "$REPORT_DIR" || exit 1

{
    echo "===== SERVER REPORT ====="
    echo "Date: $(date)"
    echo

    echo "===== HOSTNAME ====="
    hostname
    echo

    echo "===== UPTIME ====="
    uptime
    echo

    echo "===== MEMORY ====="
    free -h
    echo

    echo "===== DISK USAGE ====="
    df -h
    echo

    echo "===== RUNNING PROCESSES ====="
    ps aux | head -10

} > "$REPORT_FILE"

echo "Server report saved to $REPORT_FILE"
```

Make it executable:

```bash
chmod +x /home/ubuntu/cron-lab/server-report.sh
```

Run manually:

```bash
/home/ubuntu/cron-lab/server-report.sh
```

List generated reports:

```bash
ls -l /home/ubuntu/cron-lab/reports/
```

### Schedule it daily at 8 AM

Add this to your crontab:

```text
0 8 * * * /home/ubuntu/cron-lab/server-report.sh
```

### What this script collects

- Hostname.
- System uptime.
- Memory usage.
- Disk usage.
- A sample of running processes.

It creates a dated report file.

---

## 20. Practical DevOps Example: Log Cleanup

A server may accumulate temporary application logs.

A scheduled script can remove old files from a specific application log directory.

**Important:** Only apply cleanup policies to directories and files you are authorized to manage.

### Step 1: Create a practice directory

```bash
mkdir -p /home/ubuntu/cron-lab/old-logs
```

Create sample files:

```bash
touch /home/ubuntu/cron-lab/old-logs/app-old.log
touch /home/ubuntu/cron-lab/old-logs/app-current.log
```

### Step 2: Create a cleanup script

Create:

```text
/home/ubuntu/cron-lab/cleanup-logs.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

LOG_DIR="/home/ubuntu/cron-lab/old-logs"
LOG_FILE="/home/ubuntu/cron-lab/cleanup.log"

if [[ ! -d "$LOG_DIR" ]]; then
    echo "ERROR: Log directory not found" >&2
    exit 1
fi

echo "$(date '+%F %T') - Starting cleanup" >> "$LOG_FILE"

find "$LOG_DIR" \
    -maxdepth 1 \
    -type f \
    -name '*.log' \
    -mtime +30 \
    -print \
    -delete >> "$LOG_FILE"

echo "$(date '+%F %T') - Cleanup completed" >> "$LOG_FILE"
```

### Step 3: Understand the find command

```bash
find "$LOG_DIR" -maxdepth 1 -type f -name '*.log' -mtime +30 -print -delete
```

| Option | Meaning |
|---|---|
| `"$LOG_DIR"` | Directory to search |
| `-maxdepth 1` | Search only the specified directory |
| `-type f` | Select regular files |
| `-name '*.log'` | Select files ending in `.log` |
| `-mtime +30` | Select files whose last modification time is more than 30 days ago |
| `-print` | Display selected file paths |
| `-delete` | Delete selected files |

### Step 4: Make it executable

```bash
chmod +x /home/ubuntu/cron-lab/cleanup-logs.sh
```

### Step 5: Preview matching files before deletion

For a safe preview, run:

```bash
find /home/ubuntu/cron-lab/old-logs \
    -maxdepth 1 \
    -type f \
    -name '*.log' \
    -mtime +30 \
    -print
```

This only displays the matching files.

### Step 6: Run the cleanup script

```bash
/home/ubuntu/cron-lab/cleanup-logs.sh
```

### Step 7: Schedule it weekly

After testing the script, a weekly schedule might be:

```text
0 3 * * 0 /home/ubuntu/cron-lab/cleanup-logs.sh
```

This runs every Sunday at 3 AM.

### Important

- `-mtime +30` is based on file modification time, not file creation time.
- Preview matching files before using `-delete`.
- Do not point cleanup scripts at broad system directories without a carefully reviewed retention policy.
- For important application logs, consider logrotate instead of a custom deletion script.

---

## 21. Cron Job Troubleshooting

Sometimes a script works manually but does not run correctly through cron.

Use a systematic troubleshooting process.

### Problem 1: Cron service is not running

Check:

```bash
systemctl status cron
```

On Ubuntu, an administrator can start the cron service when appropriate:

```bash
sudo systemctl start cron
```

Check again:

```bash
systemctl is-active cron
```

Do not restart the service unnecessarily when troubleshooting a single job.

### Problem 2: Incorrect cron expression

Check the entry:

```bash
crontab -l
```

Review each of the five schedule fields.

Example:

```text
*/5 * * * * /home/ubuntu/scripts/check.sh
```

### Problem 3: Script does not have the required permissions

Inspect:

```bash
ls -l /home/ubuntu/scripts/check.sh
```

Make the script executable when required:

```bash
chmod +x /home/ubuntu/scripts/check.sh
```

Also verify that the cron user can access the script and its parent directories.

### Problem 4: Relative file paths

A script may work manually because you are executing it from its own directory.

Cron may use a different working directory.

Use absolute paths:

```bash
/home/ubuntu/scripts/check.sh
```

### Problem 5: Missing PATH

Check the command path:

```bash
command -v curl
```

Use the absolute command path in the script, or define a suitable PATH.

### Problem 6: Permission denied

A cron job runs with the permissions of the crontab owner.

Check:

```bash
whoami
```

Check the user's access to the required files:

```bash
ls -ld /home/ubuntu/cron-lab
```

Do not solve permission problems by using `chmod 777`.

### Problem 7: Script produces errors

Redirect output to a log:

```text
*/5 * * * * /home/ubuntu/scripts/check.sh >> /home/ubuntu/check.log 2>&1
```

Review:

```bash
tail -50 /home/ubuntu/check.log
```

### Problem 8: Check cron service logs

```bash
sudo journalctl -u cron -n 100
```

### Problem 9: Job overlaps with its previous execution

Use `flock` when appropriate:

```text
*/5 * * * * /usr/bin/flock -n /tmp/check.lock /home/ubuntu/scripts/check.sh
```

### Problem 10: Script depends on interactive shell settings

Cron does not automatically load all your interactive shell configuration.

Define required variables and commands inside the script or cron configuration.

---

## 22. Cron Security and Best Practices

Cron jobs can execute commands automatically, so they must be configured carefully.

### Best practices

1. Use absolute paths for scripts and important files.
2. Run jobs under the least-privileged user that can perform the task.
3. Avoid running every cron job as root.
4. Validate script arguments and environment variables.
5. Capture useful output and error messages.
6. Monitor scheduled jobs.
7. Prevent overlapping executions where needed.
8. Review cleanup scripts before enabling deletion.
9. Keep scripts and cron configuration files appropriately protected.
10. Avoid storing passwords or API tokens directly in crontab entries.
11. Use an appropriate log-retention policy.
12. Test scripts manually before scheduling them.

### Why should you avoid running every job as root?

A root cron job has extensive system privileges.

If the script contains a mistake or is modified by an unauthorized user, it can affect the entire server.

Use a normal user account unless the task genuinely requires administrative privileges.

### Check your user's crontab permissions

```bash
crontab -l
```

For a root crontab, an administrator can inspect:

```bash
sudo crontab -l
```

These are separate crontabs.

---

## 23. Cron vs Systemd Timers

Cron is not the only way to schedule tasks in Linux.

Systemd also supports timers.

### Cron

Cron is suitable for straightforward recurring jobs.

Examples:

- Run a script every five minutes.
- Generate a report every morning.
- Perform a weekly maintenance task.

### Systemd timers

Systemd timers can schedule systemd services and support additional service-management features.

They are useful when you need:

- Integration with systemd services.
- Service-specific logging.
- Dependency management.
- More control over execution behavior.
- Persistent scheduling behavior for missed runs, when configured.

### Difference

| Feature | Cron | Systemd Timer |
|---|---|---|
| Scheduling | Time-based cron expressions | Timer units |
| Setup | Crontab entries | Timer and service unit files |
| Logging | Redirect output or use system logging | Integrated with systemd journal |
| Service integration | Limited | Built into systemd |
| Suitable for | Simple recurring jobs | More integrated system tasks |

Both are useful. Choose the scheduling method that best fits the task and the Linux environment.

---

## 24. Hands-on Lab

Complete these exercises in your Ubuntu environment.

### Step 1: Create a practice directory

```bash
mkdir -p ~/cron-practice
```

### Step 2: Create a simple script

Create:

```text
~/cron-practice/hello-cron.sh
```

Add:

```bash
#!/usr/bin/env bash

echo "Cron executed at $(date)" >> /home/ubuntu/cron-practice/cron.log
```

### Step 3: Make the script executable

```bash
chmod +x ~/cron-practice/hello-cron.sh
```

### Step 4: Run it manually

```bash
~/cron-practice/hello-cron.sh
```

Check the log:

```bash
cat ~/cron-practice/cron.log
```

### Step 5: Check the cron service

```bash
systemctl is-active cron
```

If the service is not active, investigate its status before scheduling jobs.

### Step 6: Open your crontab

```bash
crontab -e
```

Add:

```text
*/5 * * * * /home/ubuntu/cron-practice/hello-cron.sh
```

Save the file.

### Step 7: Verify your cron entry

```bash
crontab -l
```

### Step 8: Check cron logs

```bash
sudo journalctl -u cron -n 30
```

### Step 9: Verify the script output

After a scheduled execution:

```bash
cat ~/cron-practice/cron.log
```

### Step 10: Test logging of errors

Add a temporary practice cron entry:

```text
*/5 * * * * /home/ubuntu/cron-practice/missing-script.sh >> /home/ubuntu/cron-practice/error.log 2>&1
```

Check the resulting log after execution:

```bash
cat ~/cron-practice/error.log
```

This demonstrates how cron command failures can be captured.

Remove this test entry from your crontab after completing the exercise.

### Step 11: Remove the practice cron entry

Open:

```bash
crontab -e
```

Remove the practice entries you added and save the file.

Keep only the cron jobs you intentionally want to retain.

### Step 12: Inspect your practice directory

```bash
ls -l ~/cron-practice
```

You have now practiced creating scripts, scheduling cron jobs, collecting output, and troubleshooting execution.

---

## 25. Interview Questions and Answers

### Q1. What is cron in Linux?

Cron is a scheduling utility that automatically executes commands and scripts at specified times.

### Q2. What is crontab?

Crontab is a table containing scheduled cron jobs.

### Q3. What is the difference between cron and crontab?

Cron is the background scheduling service.

Crontab contains the schedule entries.

### Q4. How do you view your current cron jobs?

```bash
crontab -l
```

### Q5. How do you edit cron jobs?

```bash
crontab -e
```

### Q6. What are the five fields in a cron expression?

1. Minute.
2. Hour.
3. Day of month.
4. Month.
5. Day of week.

### Q7. What does `* * * * *` mean?

It means every minute.

### Q8. What does `*/5 * * * *` mean?

It means every five minutes.

### Q9. How do you schedule a job every day at midnight?

```text
0 0 * * * command
```

### Q10. How do you schedule a job every Sunday at 2 AM?

```text
0 2 * * 0 command
```

### Q11. What does `@reboot` mean?

It schedules a command to run during cron's startup processing after a system startup event.

### Q12. How do you check whether cron is running on Ubuntu?

```bash
systemctl status cron
```

### Q13. How do you check cron logs?

```bash
sudo journalctl -u cron
```

### Q14. Why can a script work manually but fail under cron?

Possible reasons include:

- Different PATH.
- Missing environment variables.
- Different working directory.
- Permission issues.
- Incorrect file paths.
- Missing command dependencies.

### Q15. Why should we use absolute paths in cron jobs?

Cron may use a different working directory and a limited environment.

Absolute paths reduce path-related failures.

### Q16. How do you capture cron job output?

```text
* * * * * /home/ubuntu/script.sh >> /home/ubuntu/script.log 2>&1
```

### Q17. What does `>>` do in a cron entry?

It appends command output to a file instead of overwriting it.

### Q18. What is the purpose of `2>&1`?

It redirects stderr to the current destination of stdout.

### Q19. How can you prevent overlapping cron jobs?

Use a locking mechanism such as `flock`.

### Q20. What is the difference between a user crontab and `/etc/crontab`?

A user crontab runs jobs as its owner and does not contain a username field.

`/etc/crontab` is a system-wide file and includes a username field for each job.

### Q21. Why should cron jobs not always run as root?

Running with unnecessary root privileges increases security risks.

Use the least-privileged account that can perform the required task.

### Q22. What is the difference between cron and systemd timers?

Cron uses crontab schedules for recurring tasks.

Systemd timers schedule systemd services and integrate with the systemd service-management system.

---

## 26. Important Commands and Concepts Summary

| Command / Syntax | Purpose |
|---|---|
| `crontab -l` | List current user's cron jobs |
| `crontab -e` | Edit current user's crontab |
| `crontab -r` | Remove current user's entire crontab |
| `sudo crontab -u user -l` | List another user's crontab |
| `systemctl status cron` | Check cron service status |
| `systemctl is-active cron` | Check whether cron is active |
| `sudo journalctl -u cron` | View cron service logs |
| `sudo journalctl -u cron -n 50` | View recent cron logs |
| `*/5 * * * *` | Every five minutes |
| `0 * * * *` | Every hour |
| `0 8 * * *` | Every day at 8 AM |
| `0 9 * * 1-5` | Weekdays at 9 AM |
| `@reboot` | Run during cron startup processing |
| `command -v command_name` | Find the executable path |
| `timedatectl` | View system time and timezone information |
| `date` | Display current date and time |
| `flock -n lockfile command` | Run command only when the lock can be acquired |
| `>> file.log` | Append standard output |
| `2>> error.log` | Append standard error |
| `>> file.log 2>&1` | Append both stdout and stderr |

---

## 27. Key Takeaways

1. Cron automates scheduled command execution.
2. Crontab stores scheduled job definitions.
3. Cron expressions contain five time fields.
4. Use `*`, `,`, `-`, and `/` to define schedules.
5. Use `crontab -e` to edit your jobs.
6. Use `crontab -l` to inspect scheduled jobs.
7. Use absolute paths in cron scripts.
8. Cron may have a different PATH and environment from your interactive terminal.
9. Check the server timezone before scheduling jobs.
10. Capture cron job output and errors for troubleshooting.
11. Use `flock` when overlapping executions must be prevented.
12. Run cron jobs with only the permissions they need.
13. Use systemd timers when deeper integration with systemd is useful.

**Cron is an important Linux administration tool for automating recurring operational tasks in DevOps environments.**

---

## 28. Next Topic

**Bash Script Security, Best Practices, and Production-Ready Scripts**

In the next document, we will learn:

- Writing secure Bash scripts.
- Input validation and quoting.
- Avoiding command injection.
- Safe file and directory handling.
- Protecting secrets.
- Script permissions and ownership.
- Reliable error handling.
- ShellCheck and static analysis.
- Code organization and maintainability.
- Production-ready Bash scripting practices.
