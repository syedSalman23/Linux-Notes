
# Bash Scripting Best Practices and Production-Ready Automation

## 1. Introduction

Writing a Bash script that works once is easy.

Writing a Bash script that works reliably in production requires more care.

A production-ready script should be:

- Readable.
- Reliable.
- Secure.
- Maintainable.
- Easy to troubleshoot.
- Safe to execute.
- Able to handle errors.
- Tested before deployment.

This document covers practical Bash scripting standards used in DevOps environments.

---

## 2. Use a Proper Shebang

Always specify the interpreter.

Recommended:

```bash
#!/usr/bin/env bash
```

This locates Bash using the environment's PATH.

Another option:

```bash
#!/bin/bash
```

This uses Bash at a fixed location.

For scripts intended to run across different Linux environments, `#!/usr/bin/env bash` can be more portable, provided Bash is available in PATH.

---

## 3. Use Strict Mode Carefully

A common starting point is:

```bash
set -Eeuo pipefail
```

Meaning:

| Option | Purpose |
|---|---|
| `-e` | Exits on certain command failures |
| `-E` | Allows ERR traps to be inherited in relevant contexts |
| `-u` | Treats unset variables as errors |
| `pipefail` | Detects failures in pipelines |

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "Starting script"

mkdir -p "$HOME/app-backup"

echo "Backup directory created"
```

**Important:** Strict mode does not automatically make every script safe.

For example, `set -e` has exceptions involving conditions, functions, command lists, and pipelines.

Handle expected failures explicitly.

---

## 4. Use Meaningful Variable Names

Bad example:

```bash
a="/var/log"
b="application.log"
c=80
```

Better example:

```bash
LOG_DIRECTORY="/var/log"
LOG_FILE="application.log"
DISK_WARNING_THRESHOLD=80
```

Meaningful variable names make scripts easier to understand.

For variables used only inside functions, use `local`.

```bash
check_application() {
    local app_name="employee-api"

    echo "Checking $app_name"
}
```

---

## 5. Always Quote Variables

Quoting variables prevents unexpected word splitting and pathname expansion.

Bad example:

```bash
mkdir $BACKUP_DIR
```

Better:

```bash
mkdir -p "$BACKUP_DIR"
```

Consider a directory containing spaces:

```bash
BACKUP_DIR="/home/ubuntu/my backups"
```

Without quotes, the shell may treat this as multiple arguments.

Use quotes in commands:

```bash
mkdir -p "$BACKUP_DIR"
```

For arrays, use:

```bash
"${TOOLS[@]}"
```

This preserves individual array elements.

---

## 6. Validate User Input

Never assume that users always provide valid input.

Example:

```bash
#!/usr/bin/env bash

set -u

read -r -p "Enter application name: " APP_NAME

if [[ -z "$APP_NAME" ]]; then
    echo "ERROR: Application name cannot be empty"
    exit 1
fi

echo "Application: $APP_NAME"
```

For numeric input:

```bash
#!/usr/bin/env bash

read -r -p "Enter disk threshold: " THRESHOLD

if [[ ! "$THRESHOLD" =~ ^[0-9]+$ ]] ||
   (( THRESHOLD > 100 )); then
    echo "ERROR: Enter a number between 0 and 100"
    exit 1
fi

echo "Threshold: $THRESHOLD%"
```

Input validation prevents invalid values from reaching later operations.

---

## 7. Use Functions to Organize Scripts

Functions help separate a script into reusable tasks.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

check_disk_usage() {
    df -h /
}

check_memory() {
    free -h
}

check_hostname() {
    hostname
}

echo "Disk Usage"
check_disk_usage

echo "Memory Usage"
check_memory

echo "Hostname"
check_hostname
```

Benefits:

- Less repeated code.
- Easier troubleshooting.
- Better readability.
- Easier testing.

For larger scripts, create separate functions for validation, execution, logging, and reporting.

---

## 8. Use Proper Exit Codes

Exit codes help other scripts and automation tools understand whether a task succeeded.

Conventionally:

- `0` = success.
- Non-zero = failure.

Example:

```bash
#!/usr/bin/env bash

check_file() {
    local file="$1"

    if [[ -f "$file" ]]; then
        echo "File exists"
        return 0
    fi

    echo "File not found"
    return 1
}

if check_file "/etc/passwd"; then
    echo "Validation successful"
else
    echo "Validation failed"
    exit 1
fi
```

Use `return` inside functions and `exit` when terminating the script.

---

## 9. Create Reusable Logging Functions

Production scripts should provide useful logs.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

log_info() {
    echo "[INFO] $(date '+%Y-%m-%d %H:%M:%S') $*"
}

log_warning() {
    echo "[WARNING] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

log_info "Script started"

log_warning "Disk usage is approaching the threshold"

log_error "Application health check failed"
```

Log levels help distinguish normal activity from warnings and errors.

For production environments, consider writing logs to a dedicated file or sending them to the system logging service.

---

## 10. Use Error Traps for Better Troubleshooting

An ERR trap can help identify unexpected command failures.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

trap 'status=$?; echo "[ERROR] Command failed at line $LINENO with exit code $status" >&2; exit "$status"' ERR

echo "Starting deployment"

mkdir -p "$HOME/deployment-test"

echo "Deployment preparation completed"
```

This provides useful information when an eligible command fails.

**Important:** ERR traps do not behave like universal exception handlers. Some failures are exempt from ERR trap execution, including failures in certain conditional contexts.

Handle expected failures explicitly.

---

## 11. Check Required Commands Before Execution

A script may depend on external tools.

For example:

- curl
- jq
- docker
- tar
- systemctl

Check whether the required commands exist.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

REQUIRED_COMMANDS=("curl" "tar")

for command_name in "${REQUIRED_COMMANDS[@]}"; do
    if ! command -v "$command_name" > /dev/null 2>&1; then
        echo "ERROR: Required command not found: $command_name" >&2
        exit 1
    fi
done

echo "All required commands are available"
```

`command -v` checks whether a command can be found by the shell.

---

## 12. Avoid Hardcoding Environment-Specific Values

Bad example:

```bash
APP_URL="http://192.168.1.100:8000"
```

The address may change between environments.

Better:

```bash
APP_URL="${APP_URL:-http://127.0.0.1:8000}"
```

This uses an existing environment variable when provided, otherwise it uses the default.

Example execution:

```bash
APP_URL="http://localhost:9000/health" bash health-check.sh
```

This makes scripts easier to reuse in development, staging, and production.

Never hardcode passwords, access keys, or other secrets into scripts.

---

## 13. Use Safe Temporary Files

Temporary files are useful for intermediate data.

Use `mktemp` instead of predictable filenames.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

TEMP_FILE=$(mktemp)

cleanup() {
    rm -f -- "$TEMP_FILE"
}

trap cleanup EXIT

echo "Temporary data" > "$TEMP_FILE"

cat "$TEMP_FILE"
```

Explanation:

- `mktemp` creates a unique temporary file.
- `cleanup` removes the temporary file.
- `trap cleanup EXIT` runs cleanup when the shell exits.

For temporary directories, use:

```bash
TEMP_DIR=$(mktemp -d)
```

Then clean up the directory carefully with an appropriate cleanup function.

Do not use predictable temporary filenames in shared directories.

---

## 14. Avoid Unnecessary Use of sudo

Do not run every command with `sudo`.

Example:

```bash
sudo systemctl status nginx
```

Use elevated privileges only when required.

Before using `sudo`, understand:

- Why elevated permission is needed.
- Which files or resources will be modified.
- Whether the command is safe.
- Whether the current user already has sufficient permission.

Running scripts as root increases the impact of mistakes.

---

## 15. Handle Paths Safely

Use absolute paths when scripts may execute from different working directories.

Example:

```bash
#!/usr/bin/env bash

SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"

echo "Script directory: $SCRIPT_DIR"
```

This identifies the directory containing the script.

For a file stored beside the script:

```bash
CONFIG_FILE="$SCRIPT_DIR/config.conf"
```

This avoids depending on the directory from which the user runs the script.

---

## 16. Use ShellCheck to Analyze Scripts

ShellCheck is a static analysis tool for shell scripts.

It identifies common problems such as:

- Unquoted variables.
- Incorrect conditional syntax.
- Potential word splitting.
- Unused variables.
- Common Bash mistakes.

Install on Ubuntu:

```bash
sudo apt update
sudo apt install shellcheck
```

Check a script:

```bash
shellcheck script.sh
```

Example:

```bash
#!/usr/bin/env bash

NAME="Linux"

echo $NAME
```

ShellCheck may warn that the variable should be quoted.

Correct version:

```bash
echo "$NAME"
```

ShellCheck is useful during development and in CI pipelines.

---

## 17. Test Scripts Before Production

Never assume that a script works correctly just because it executed once.

Test different conditions.

For a file-checking script, test:

1. Existing file.
2. Missing file.
3. Empty input.
4. Path containing spaces.
5. Insufficient permissions.

Useful commands:

```bash
bash -n script.sh
```

Checks Bash syntax without executing the script.

```bash
bash -x script.sh
```

Displays execution traces for debugging.

```bash
shellcheck script.sh
```

Performs static analysis.

Test destructive operations only in a disposable environment with sample data.

---

# 18. Production-Style Example: Application Health Monitoring

## Requirement

Create a reusable Bash script that:

1. Checks whether curl is installed.
2. Checks an application health endpoint.
3. Uses a configurable URL.
4. Sets a timeout.
5. Displays timestamped logs.
6. Returns an appropriate exit code.

## Script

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

check_dependencies() {
    if ! command -v curl > /dev/null 2>&1; then
        log_error "curl is not installed"
        return 1
    fi
}

check_application() {
    log_info "Checking application: $APP_URL"

    if curl -fsS --max-time "$TIMEOUT" "$APP_URL" > /dev/null; then
        log_info "Application is healthy"
        return 0
    else
        log_error "Application health check failed"
        return 1
    fi
}

main() {
    check_dependencies
    check_application
}

main "$@"
```

Make executable:

```bash
chmod +x health-check.sh
```

Execute:

```bash
./health-check.sh
```

Use another endpoint:

```bash
APP_URL="http://127.0.0.1:9000/health" ./health-check.sh
```

### Important explanation

`curl -f` treats HTTP error responses such as 404 and 500 as failures.

`-s` disables progress output.

`-S` displays errors even when silent mode is enabled.

`--max-time 5` limits the request duration.

This example checks HTTP-level health. A successful response does not necessarily prove that every application dependency is healthy.

---

# 19. Production-Style Example: Disk Usage Monitoring

## Requirement

Create a script that:

1. Checks root filesystem usage.
2. Compares usage with a threshold.
3. Displays a warning when usage reaches 80%.
4. Returns a non-zero status if usage reaches the threshold.

## Script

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

log_error() {
    echo "[ERROR] $(date '+%Y-%m-%d %H:%M:%S') $*" >&2
}

if [[ ! "$THRESHOLD" =~ ^[0-9]+$ ]] ||
   (( THRESHOLD > 100 )); then
    log_error "THRESHOLD must be between 0 and 100"
    exit 1
fi

USAGE=$(df -P / | awk 'NR == 2 {
    gsub("%", "", $5)
    print $5
}')

if [[ ! "$USAGE" =~ ^[0-9]+$ ]]; then
    log_error "Unable to determine disk usage"
    exit 1
fi

log_info "Root filesystem usage: ${USAGE}%"

if (( USAGE >= THRESHOLD )); then
    log_error "Disk usage has reached the threshold"
    exit 1
else
    log_info "Disk usage is within the threshold"
fi
```

Execute:

```bash
chmod +x disk-monitor.sh

./disk-monitor.sh
```

Change the threshold:

```bash
THRESHOLD=90 ./disk-monitor.sh
```

### Important explanation

- `df -P /` checks the root filesystem.
- `awk` extracts the percentage.
- `gsub("%", "", $5)` removes the percentage symbol.
- `(( USAGE >= THRESHOLD ))` compares numeric values.
- The script returns exit code `1` when the threshold is reached.

This script monitors the root filesystem only.

---

# 20. Bash Scripting in CI/CD Pipelines

Bash scripts are commonly used in CI/CD automation.

Example tasks:

- Validate application configuration.
- Run tests.
- Build Docker images.
- Push images to registries.
- Check deployment health.
- Collect diagnostic information.

Example validation script:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_DIRECTORY="${APP_DIRECTORY:-.}"

log_info() {
    echo "[INFO] $*"
}

if [[ ! -d "$APP_DIRECTORY" ]]; then
    echo "Application directory does not exist" >&2
    exit 1
fi

log_info "Checking application directory"

if [[ -f "$APP_DIRECTORY/Dockerfile" ]]; then
    log_info "Dockerfile found"
else
    echo "Dockerfile not found" >&2
    exit 1
fi

log_info "Validation completed successfully"
```

A CI/CD pipeline can execute this script before starting a build.

Example:

```bash
bash validate-application.sh
```

If validation fails and the script returns a non-zero status, the pipeline can stop the next stage.

---

# 21. Common Bash Scripting Mistakes

| Mistake | Better practice |
|---|---|
| Unquoted variables | Use `"$VARIABLE"` |
| Hardcoded paths | Use configurable paths |
| Ignoring exit codes | Check command results |
| No input validation | Validate user input |
| Repeating commands | Create functions |
| No logging | Add useful log messages |
| No testing | Test success and failure cases |
| Running everything with sudo | Use minimum required privileges |
| Predictable temporary filenames | Use `mktemp` |
| Ignoring pipeline failures | Consider `set -o pipefail` |
| Hardcoding secrets | Use secure secret management |
| No documentation | Add comments and usage instructions |

---

# 22. Production Readiness Checklist

Before using a Bash script in a production environment, review the following.

## Code quality

- [ ] Correct shebang.
- [ ] Meaningful variable names.
- [ ] Proper variable quoting.
- [ ] Reusable functions.
- [ ] Clear comments.
- [ ] Consistent formatting.

## Reliability

- [ ] Expected errors handled.
- [ ] Exit codes checked.
- [ ] Input validated.
- [ ] Required commands checked.
- [ ] Pipeline failures considered.
- [ ] Temporary files cleaned up.

## Security

- [ ] No hardcoded passwords.
- [ ] No exposed API keys.
- [ ] Minimum required permissions.
- [ ] No unnecessary root execution.
- [ ] Safe file and directory handling.
- [ ] Destructive operations reviewed.

## Testing

- [ ] Syntax checked with `bash -n`.
- [ ] Static analysis with ShellCheck.
- [ ] Success scenarios tested.
- [ ] Failure scenarios tested.
- [ ] Permissions tested.
- [ ] CI/CD execution tested where applicable.

---

# 23. Final Takeaways

Production-ready Bash scripting is not only about writing commands.

It is about building automation that behaves predictably.

Remember these principles:

1. Keep scripts simple.
2. Quote variables.
3. Validate input.
4. Handle expected errors.
5. Use meaningful exit codes.
6. Organize code with functions.
7. Add useful logging.
8. Avoid hardcoded secrets.
9. Test scripts before production.
10. Use ShellCheck to identify common mistakes.

**A reliable Bash script should be easy to understand, safe to execute, and straightforward to troubleshoot.**
