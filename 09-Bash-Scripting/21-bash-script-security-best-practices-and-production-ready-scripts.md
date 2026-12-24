
# Bash Script Security, Best Practices, and Production-Ready Scripts

## 1. Introduction

Bash scripts are commonly used to automate Linux administration and DevOps tasks.

For example:

- Deploying applications.
- Managing Docker containers.
- Creating backups.
- Checking server health.
- Managing users and permissions.
- Processing application logs.
- Automating AWS operations.

However, a script that works correctly is not automatically a secure script.

A poorly written script can:

- Delete the wrong files.
- Expose passwords or API tokens.
- Execute unintended commands.
- Modify important system configurations.
- Fail without reporting an error.
- Run with unnecessary privileges.

Production-ready Bash scripts should be designed with security, reliability, and maintainability in mind.

---

## 2. Use the Correct Bash Interpreter

Start Bash scripts with a shebang.

Recommended:

```bash
#!/usr/bin/env bash
```

This tells the operating system to use Bash found through the current environment's PATH.

Another option is:

```bash
#!/bin/bash
```

This uses Bash at a specific location.

Check the Bash location:

```bash
command -v bash
```

Example output:

```text
/usr/bin/bash
```

### Why is the shebang important?

It helps the operating system identify which interpreter should execute the script.

Without a shebang, executing a script directly may fail or use an unintended interpreter.

### Example

Create `example.sh`:

```bash
#!/usr/bin/env bash

echo "Bash script is running"
```

Make it executable:

```bash
chmod +x example.sh
```

Execute:

```bash
./example.sh
```

**Best practice:** Use a Bash shebang when your script uses Bash-specific features such as arrays, `[[ ]]`, or `getopts`.

---

## 3. Use Strict Mode Carefully

A common Bash script starting configuration is:

```bash
set -Eeuo pipefail
```

This enables several useful behaviors.

| Option | Purpose |
|---|---|
| `-e` | Exit on certain command failures |
| `-E` | Inherit the ERR trap in relevant contexts |
| `-u` | Treat references to unset variables as errors |
| `-o pipefail` | Detect failures within pipelines |

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "Starting script"

hostname
free -h

echo "Script completed"
```

### Why use strict mode?

It can help identify problems that might otherwise go unnoticed.

For example, without `pipefail`:

```bash
false | true

echo $?
```

The pipeline normally returns `0` because the final command succeeds.

With:

```bash
set -o pipefail
```

the pipeline returns a non-zero status because an earlier command failed.

### Important limitations

Strict mode is useful, but it does not automatically make a script reliable.

`set -e` has exceptions, including commands used in conditions and certain command lists.

For example:

```bash
#!/usr/bin/env bash

set -e

if grep -q "Linux" missing-file.txt; then
    echo "Match found"
else
    echo "No match or file could not be read"
fi

echo "Script continues"
```

The failed `grep` is used as an `if` condition, so `set -e` does not automatically terminate the script.

**Best practice:** Use strict mode as an additional safety measure. Explicitly handle errors for important operations.

---

## 4. Always Quote Variables

Quoting variables is one of the most important Bash scripting practices.

Consider:

```bash
filename="application report.txt"

cat $filename
```

This can fail because Bash may split the variable into multiple words.

Correct:

```bash
cat "$filename"
```

Now the filename is passed as one argument.

### Why do we quote variables?

Unquoted variables can cause:

1. Word splitting.
2. Pathname expansion.
3. Unexpected command arguments.
4. Incorrect file handling.

### Example 1: Variable assignment

Preferred:

```bash
application_name="employee-api"

echo "$application_name"
```

### Example 2: File operations

Preferred:

```bash
filename="/home/ubuntu/application logs/app.log"

if [[ -f "$filename" ]]; then
    echo "File exists"
fi
```

### Example 3: Passing variables to commands

Preferred:

```bash
grep -- "$pattern" "$filename"
```

The `--` marks the end of command options for utilities that support it. It helps prevent a value beginning with `-` from being interpreted as an option.

### Example 4: Command substitution

Preferred:

```bash
server_name="$(hostname)"

echo "Server: $server_name"
```

### Best practice

Use:

```bash
"$variable"
```

for most variable expansions.

Use:

```bash
"${array[@]}"
```

when expanding Bash arrays while preserving individual elements.

---

## 5. Avoid Using `eval`

`eval` executes text as shell code.

It can turn data into executable commands, which creates security risks.

### Unsafe example

```bash
#!/usr/bin/env bash

user_input="$1"

eval "$user_input"
```

Suppose someone provides unexpected shell commands as input.

Because `eval` interprets the input as shell code, those commands may execute.

This can lead to command injection.

### Safer approach

Avoid building command strings.

Use arrays when you need to construct commands dynamically.

Example:

```bash
#!/usr/bin/env bash

filename="application.log"
pattern="ERROR"

command_args=(grep -i -- "$pattern" "$filename")

"${command_args[@]}"
```

Explanation:

- `command_args` stores the command and its arguments.
- Each element is preserved separately.
- `"${command_args[@]}"` executes the command with the intended arguments.
- No `eval` is needed.

### Another example: Dynamic Docker command

```bash
#!/usr/bin/env bash

container_name="employee-api"

docker_args=(docker logs --tail 50 "$container_name")

"${docker_args[@]}"
```

This is safer and easier to maintain than creating one long command string.

**Best practice:** Treat user input as data, not as shell code.

---

## 6. Validate User Input

Never assume that input supplied to a script is correct.

Validate required values before using them.

### Example 1: Check whether an argument exists

```bash
#!/usr/bin/env bash

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <application-name>" >&2
    exit 1
fi

application="$1"

echo "Application: $application"
```

This checks whether exactly one argument was supplied.

### Example 2: Validate an environment name

```bash
#!/usr/bin/env bash

environment="${1:-development}"

case "$environment" in
    development|testing|staging|production)
        echo "Environment: $environment"
        ;;
    *)
        echo "ERROR: Invalid environment: $environment" >&2
        exit 1
        ;;
esac
```

This allows only four known environment names.

### Example 3: Validate a port number

```bash
#!/usr/bin/env bash

port="${1:-}"

if [[ ! "$port" =~ ^[0-9]+$ ]]; then
    echo "ERROR: Port must contain only digits" >&2
    exit 1
fi

if (( port < 1 || port > 65535 )); then
    echo "ERROR: Port must be between 1 and 65535" >&2
    exit 1
fi

echo "Valid port: $port"
```

Explanation:

- The regular expression checks that the value contains only digits.
- The arithmetic condition checks the permitted port range.
- Invalid values are rejected.

### Example 4: Validate a filename

```bash
#!/usr/bin/env bash

filename="${1:-}"

if [[ -z "$filename" ]]; then
    echo "ERROR: Filename is required" >&2
    exit 1
fi

if [[ ! -f "$filename" ]]; then
    echo "ERROR: Regular file not found" >&2
    exit 1
fi

if [[ ! -r "$filename" ]]; then
    echo "ERROR: File is not readable" >&2
    exit 1
fi

echo "File is valid and readable"
```

### Important

Validation should match the purpose of the input.

For example:

- Validate an environment against an allowlist.
- Validate a port as a numeric value within a range.
- Check that a required file exists and is readable.
- Check that a directory is actually a directory.

Do not rely on quoting alone as input validation.

---

## 7. Use Safe File and Directory Handling

Scripts often create temporary files, modify configuration files, and generate reports.

Incorrect file handling can cause data loss or security problems.

### 7.1 Use `mktemp` for temporary files

Avoid predictable temporary filenames such as:

```bash
TEMP_FILE="/tmp/my-script-temp.txt"
```

Another process may already have created that file.

Instead, use:

```bash
TEMP_FILE="$(mktemp)"
```

Example:

```bash
#!/usr/bin/env bash

TEMP_FILE="$(mktemp)"

echo "Temporary data" > "$TEMP_FILE"

cat "$TEMP_FILE"

rm -f -- "$TEMP_FILE"
```

`mktemp` creates a uniquely named temporary file.

### 7.2 Use a temporary directory

Example:

```bash
#!/usr/bin/env bash

TEMP_DIR="$(mktemp -d)"

mkdir -p "$TEMP_DIR/reports"

echo "Practice data" > "$TEMP_DIR/reports/report.txt"

find "$TEMP_DIR" -type f -print
```

This creates a unique temporary directory.

### 7.3 Clean up with `trap`

A script may stop before reaching its final cleanup command.

Use `trap` to register cleanup when the script exits.

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

TEMP_DIR="$(mktemp -d)"

cleanup() {
    rm -rf -- "$TEMP_DIR"
    echo "Temporary directory removed"
}

trap cleanup EXIT

echo "Practice data" > "$TEMP_DIR/test.txt"

cat "$TEMP_DIR/test.txt"

echo "Script completed"
```

Explanation:

- `mktemp -d` creates a unique temporary directory.
- `trap cleanup EXIT` registers the cleanup function.
- The function removes the directory when the script exits.
- `--` prevents a path beginning with `-` from being treated as an option by `rm`.

**Important:** Only use recursive deletion with a path that your script created and controls.

Never apply `rm -rf` to an unchecked user-provided path.

### 7.4 Use `umask`

`umask` controls the default permissions of newly created files and directories.

Example:

```bash
umask 077
```

This helps restrict newly created files and directories to the current user.

Check the current value:

```bash
umask
```

Create a practice file:

```bash
umask 077

touch private-file.txt

ls -l private-file.txt
```

The file should not be accessible to other users under normal permission checks.

### Important

`umask` affects newly created files and directories. It does not change permissions of existing files.

---

## 8. Avoid Dangerous File Operations

Some commands can cause serious damage when used incorrectly.

### Dangerous example

```bash
rm -rf "$directory"
```

If `directory` is empty, unset, or contains an unexpected path, the operation may affect files you did not intend to remove.

### Safer approach

Validate the target directory first.

Example:

```bash
#!/usr/bin/env bash

TARGET_DIR="/tmp/bash-practice-data"

if [[ -z "$TARGET_DIR" || ! -d "$TARGET_DIR" ]]; then
    echo "ERROR: Invalid target directory" >&2
    exit 1
fi

echo "Target directory: $TARGET_DIR"
```

Before deletion, inspect what would be affected:

```bash
find "$TARGET_DIR" -maxdepth 1 -type f -print
```

Only after verifying the target and its contents should a cleanup operation be considered.

### Additional safe practices

- Do not use broad wildcards with deletion commands without inspecting the matches.
- Avoid operating on `/`, `/etc`, `/var`, or other important directories unless necessary.
- Prefer explicit paths.
- Test destructive operations in a practice directory.
- Keep backups of important configuration files.

---

## 9. Protect Passwords, API Tokens, and Secrets

Scripts sometimes require credentials for:

- AWS access.
- Database connections.
- API requests.
- Application deployments.
- Container registries.

Never hardcode sensitive credentials into scripts.

### Unsafe example

```bash
#!/usr/bin/env bash

API_TOKEN="my-secret-token"

curl -H "Authorization: Bearer $API_TOKEN" \
    https://example.com/api
```

If this script is committed to GitHub, the secret can be exposed.

### Better approach 1: Read a secret without displaying it

```bash
#!/usr/bin/env bash

read -r -s -p "Enter API token: " API_TOKEN
echo

echo "Token received"
```

Explanation:

- `read` receives the input.
- `-r` prevents backslash interpretation.
- `-s` prevents the entered value from being displayed.
- `-p` displays a prompt.

This is useful for interactive scripts, but it is not suitable for unattended cron jobs.

### Better approach 2: Use environment variables

Example:

```bash
#!/usr/bin/env bash

if [[ -z "${API_TOKEN:-}" ]]; then
    echo "ERROR: API_TOKEN is not configured" >&2
    exit 1
fi

curl -fsS \
    -H "Authorization: Bearer $API_TOKEN" \
    https://example.com/api
```

Set the variable in your current shell:

```bash
read -r -s -p "Enter API token: " API_TOKEN
echo

export API_TOKEN
```

Then run the script.

### Important security limitations

Environment variables are better than hardcoding secrets into scripts, but they are not a complete secrets-management solution.

Depending on the system and permissions, process environments may be accessible through process inspection or debugging tools.

Do not assume that environment variables are completely secret.

### Better approach 3: Use a secrets manager

For production systems, use an appropriate secrets-management service.

Examples include:

- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- HashiCorp Vault.
- A managed CI/CD platform's secret storage.

The script or application should retrieve only the credentials it needs, with appropriately restricted permissions.

### Important rules

1. Do not commit passwords or tokens to GitHub.
2. Do not print secrets into logs.
3. Do not pass sensitive credentials as ordinary command-line arguments.
4. Restrict access to secret files.
5. Rotate credentials when they are exposed.
6. Give automation only the permissions it requires.

---

## 10. Use Appropriate Script Permissions

Scripts should have only the permissions they need.

### Check permissions

```bash
ls -l script.sh
```

Example:

```text
-rwxr-xr-x 1 ubuntu ubuntu 120 Dec 24 20:45 script.sh
```

### Common permission settings

| Permission | Meaning |
|---|---|
| `700` | Owner has full access; others have none |
| `750` | Owner has full access; group has read and execute |
| `755` | Owner has full access; others have read and execute |
| `600` | Owner can read and write; others have no access |

### Make a private script executable only by its owner

```bash
chmod 700 private-script.sh
```

### Make a normal script readable and executable by others

```bash
chmod 755 script.sh
```

Use this only when the script is intended to be shared.

### Protect sensitive files

```bash
chmod 600 secrets.conf
```

This restricts access to the file owner under normal Linux permission checks.

### Check ownership

```bash
ls -l secrets.conf
```

Change ownership only when needed and with appropriate administrative privileges:

```bash
sudo chown ubuntu:ubuntu script.sh
```

**Important:** Do not use `chmod 777` as a general solution to permission problems.

---

## 11. Avoid Running Every Script as Root

Root has extensive permissions on a Linux system.

A script running as root can modify system files, manage users, change permissions, and affect services.

Running an automation script as root unnecessarily increases risk.

### Check the current user

```bash
whoami
```

### Check whether the script is running as root

```bash
if [[ "$EUID" -eq 0 ]]; then
    echo "Running as root"
else
    echo "Running as a normal user"
fi
```

### Require root when necessary

Some administrative operations genuinely require root privileges.

Example:

```bash
#!/usr/bin/env bash

if [[ "$EUID" -ne 0 ]]; then
    echo "ERROR: Run this script with appropriate administrative privileges" >&2
    exit 1
fi

echo "Administrative access confirmed"
```

### Better practice

- Run user-level tasks as a normal user.
- Use `sudo` only for the specific administrative operation that requires it.
- Avoid running an entire application deployment script as root when only one operation needs elevated privileges.
- Never weaken file permissions just to avoid understanding a permission error.

---

## 12. Use Reliable Error Handling

A production script should detect important failures and report them clearly.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

check_command() {
    local command_name="$1"

    if ! command -v "$command_name" > /dev/null 2>&1; then
        echo "ERROR: Required command not found: $command_name" >&2
        return 1
    fi
}

check_command "curl"
check_command "hostname"

echo "Required commands are available"
```

### Use meaningful exit statuses

By convention:

| Exit Status | Meaning |
|---:|---|
| `0` | Success |
| `1` | General failure |
| `2` | Commonly used for invalid usage or arguments |

A script can define other documented non-zero statuses for particular failures.

### Explicitly handle critical operations

Example:

```bash
if ! mkdir -p /tmp/bash-practice-report; then
    echo "ERROR: Could not create report directory" >&2
    exit 1
fi
```

Example:

```bash
if ! curl -fsS --max-time 5 \
    http://127.0.0.1:8000/health > /dev/null; then
    echo "ERROR: Application health check failed" >&2
    exit 1
fi
```

### Important

Strict mode is useful, but explicit checks are easier to understand and maintain for critical operations.

Also remember that `set -e` and `ERR` traps have exceptions.

---

## 13. Use ShellCheck to Find Script Problems

ShellCheck is a static analysis tool for shell scripts.

It checks scripts for common mistakes and suggests improvements.

It can identify issues such as:

- Unquoted variables.
- Incorrect variable expansion.
- Common syntax problems.
- Unsafe word splitting.
- Incorrect command usage.
- Potential logic mistakes.

### Check whether ShellCheck is installed

```bash
command -v shellcheck
```

If the command is not found, install it on Ubuntu:

```bash
sudo apt update
sudo apt install shellcheck
```

### Run ShellCheck

```bash
shellcheck script.sh
```

ShellCheck reports warnings and errors with line numbers and explanations.

### Example

Consider:

```bash
#!/usr/bin/env bash

filename="application report.txt"

cat $filename
```

ShellCheck may warn about the unquoted variable.

Correct:

```bash
#!/usr/bin/env bash

filename="application report.txt"

cat -- "$filename"
```

### Check multiple scripts

```bash
shellcheck ./*.sh
```

This checks shell scripts in the current directory that match the pattern.

### Important

ShellCheck can find many common problems, but it cannot prove that a script is secure or correct.

You must still review the script's behavior and test it.

---

## 14. Check Bash Syntax Before Execution

Use `bash -n` to check the syntax of a script without executing it.

Example:

```bash
bash -n script.sh
```

If Bash finds a syntax error, it reports it.

If there is no syntax error, the command normally produces no output.

### Example workflow

First check syntax:

```bash
bash -n script.sh
```

Then run ShellCheck:

```bash
shellcheck script.sh
```

Then execute the script in a safe test environment:

```bash
bash script.sh
```

For debugging:

```bash
bash -x script.sh
```

### Important

- `bash -n` checks syntax.
- ShellCheck analyzes common shell scripting problems.
- Running the script tests actual behavior.
- None of these checks alone guarantees that the script is safe.

---

## 15. Use Functions to Organize Scripts

Large scripts become difficult to understand when every command is written in one long block.

Functions help divide scripts into smaller tasks.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

check_dependencies() {
    command -v curl > /dev/null 2>&1
}

check_application() {
    curl -fsS --max-time 5 \
        http://127.0.0.1:8000/health > /dev/null
}

main() {
    echo "Starting health check"

    if ! check_dependencies; then
        echo "ERROR: curl is not available" >&2
        return 1
    fi

    if ! check_application; then
        echo "ERROR: Application is not healthy" >&2
        return 1
    fi

    echo "Application health check passed"
}

main "$@"
```

### Why use functions?

- Each function performs one task.
- Code is easier to read.
- Errors can be handled more clearly.
- Functions can be reused.
- Testing becomes easier.

### Recommended function structure

For larger scripts, a useful structure is:

```text
Script
  |
  |-- Configuration
  |
  |-- Helper functions
  |
  |-- Validation functions
  |
  |-- Main function
  |
  |-- Script entry point
```

---

## 16. Use Meaningful Variable and Function Names

Names should describe what the variable or function does.

Avoid:

```bash
x="production"
y="/home/ubuntu/app.log"
```

Prefer:

```bash
environment="production"
log_file="/home/ubuntu/app.log"
```

Avoid:

```bash
check() {
    echo "Checking"
}
```

Prefer:

```bash
check_application_health() {
    echo "Checking application health"
}
```

### Naming best practices

Use names that explain their purpose.

Examples:

```bash
application_name="employee-api"
database_host="127.0.0.1"
backup_directory="/home/ubuntu/backups"
log_file="/var/log/application.log"
```

Function names should describe actions:

```bash
check_disk_usage() {
    df -h
}

show_memory_usage() {
    free -h
}
```

Readable names reduce confusion during troubleshooting.

---

## 17. Use `printf` for Predictable Output

`printf` provides predictable formatting and is useful for structured messages.

Example:

```bash
name="Linux"

printf 'Technology: %s\n' "$name"
```

Output:

```text
Technology: Linux
```

### Print multiple values

```bash
application="employee-api"
environment="production"

printf 'Application: %s\nEnvironment: %s\n' \
    "$application" "$environment"
```

Output:

```text
Application: employee-api
Environment: production
```

### Print error messages to stderr

```bash
printf 'ERROR: Configuration file not found\n' >&2
```

### Why use `printf`?

- Consistent formatting.
- Explicit newline handling.
- Predictable handling of format strings.
- Useful for generating structured output.

Avoid passing user-controlled text directly as the format string.

Avoid:

```bash
printf "$message"
```

Prefer:

```bash
printf '%s\n' "$message"
```

---

## 18. Handle Filenames Safely

Linux filenames can contain spaces and many special characters.

Scripts should not assume that filenames contain only letters and numbers.

### Example: Process filenames using an array

```bash
#!/usr/bin/env bash

files=("application.log" "database report.log" "nginx.log")

for file in "${files[@]}"; do
    printf 'Processing: %s\n' "$file"
done
```

### Use `find` safely

When processing file paths, newline-separated output may be ambiguous because filenames can contain newline characters.

Use null-delimited output when necessary.

Example:

```bash
find /tmp -maxdepth 1 -type f -name '*.log' -print0 |
while IFS= read -r -d '' file; do
    printf 'Found file: %s\n' "$file"
done
```

Explanation:

- `-print0` separates paths using a null character.
- `read -r -d ''` reads until the null delimiter.
- `IFS=` prevents trimming leading and trailing whitespace.
- `-r` prevents backslash interpretation.

### Important

Bash cannot store null characters inside ordinary variables, but null-delimited streams are useful for safely passing filenames between commands.

### Avoid this pattern

```bash
for file in $(find /tmp -name '*.log'); do
    echo "$file"
done
```

This can break when filenames contain spaces or special characters.

---

## 19. Do Not Expose Secrets in Debug Logs

Debugging options such as `set -x` display commands as Bash executes them.

This may expose:

- Passwords.
- API tokens.
- Authentication headers.
- Database credentials.
- Secret environment variables.

### Example of a risky pattern

```bash
set -x

curl -H "Authorization: Bearer $API_TOKEN" \
    https://example.com/api
```

The expanded command may expose the token in the trace output.

### Safer approach

Disable tracing around sensitive operations:

```bash
set -x

echo "Starting application check"

set +x

curl -fsS https://example.com/api
```

In a real script, consider where credentials are passed and how the receiving tool handles them.

### Important

Disabling shell tracing does not prevent every form of secret exposure.

Secrets may still appear in:

- Application logs.
- Error messages.
- Process information.
- CI/CD output.
- Debugging tools.

Use an appropriate secrets-management solution and avoid printing secret values.

---

## 20. Production-Ready Script Structure

A well-organized Bash script can follow this structure:

```text
1. Shebang
2. Shell options
3. Configuration variables
4. Logging functions
5. Validation functions
6. Main work functions
7. Main function
8. Script entry point
```

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

# -----------------------------
# Configuration
# -----------------------------

APPLICATION_NAME="employee-api"
HEALTH_URL="http://127.0.0.1:8000/health"

# -----------------------------
# Logging functions
# -----------------------------

log_info() {
    printf '[INFO] %s - %s\n' "$(date '+%F %T')" "$1"
}

log_error() {
    printf '[ERROR] %s - %s\n' "$(date '+%F %T')" "$1" >&2
}

# -----------------------------
# Dependency checks
# -----------------------------

check_dependencies() {
    local command_name

    for command_name in curl date; do
        if ! command -v "$command_name" > /dev/null 2>&1; then
            log_error "Required command not found: $command_name"
            return 1
        fi
    done
}

# -----------------------------
# Application health check
# -----------------------------

check_application() {
    if curl -fsS --max-time 5 "$HEALTH_URL" > /dev/null; then
        log_info "$APPLICATION_NAME is responding"
    else
        log_error "$APPLICATION_NAME health check failed"
        return 1
    fi
}

# -----------------------------
# Main function
# -----------------------------

main() {
    log_info "Starting application health check"

    check_dependencies
    check_application

    log_info "Health check completed"
}

# -----------------------------
# Script entry point
# -----------------------------

main "$@"
```

### What makes this structure useful?

- Configuration is separated from logic.
- Logging is reusable.
- Dependency checks are centralized.
- Application checks are separate functions.
- `main` controls the execution flow.
- The script is easier to maintain.

### Important

This is a practical starting template.

A production script may also require:

- Configuration validation.
- Authentication.
- Monitoring and alerting.
- Retry policies.
- Locking.
- Detailed error handling.
- Appropriate log retention.
- Application-specific tests.

The required features depend on the script's purpose.

---

## 21. Practical DevOps Example: Secure Application Health Check

Let's combine the best practices into a practical script.

Assume an application provides this endpoint:

```text
http://127.0.0.1:8000/health
```

Create:

```text
application-health.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

# -----------------------------
# Configuration
# -----------------------------

APP_NAME="employee-api"
HEALTH_URL="http://127.0.0.1:8000/health"
TIMEOUT=5

# -----------------------------
# Logging
# -----------------------------

log_info() {
    printf '[INFO] %s - %s\n' "$(date '+%F %T')" "$1"
}

log_error() {
    printf '[ERROR] %s - %s\n' "$(date '+%F %T')" "$1" >&2
}

# -----------------------------
# Dependency validation
# -----------------------------

check_dependencies() {
    if ! command -v curl > /dev/null 2>&1; then
        log_error "curl is not installed or available"
        return 1
    fi
}

# -----------------------------
# Health check
# -----------------------------

check_health() {
    local response

    if response=$(curl -fsS --max-time "$TIMEOUT" "$HEALTH_URL"); then
        log_info "$APP_NAME health check passed"
        log_info "Response: $response"
    else
        local status=$?

        log_error "$APP_NAME health check failed"
        return "$status"
    fi
}

# -----------------------------
# Main
# -----------------------------

main() {
    log_info "Starting health check for $APP_NAME"

    check_dependencies
    check_health

    log_info "Health check completed successfully"
}

main "$@"
```

### Execute the script

```bash
bash application-health.sh
```

### Expected behavior

If the endpoint responds successfully:

```text
[INFO] ... - Starting health check for employee-api
[INFO] ... - employee-api health check passed
[INFO] ... - Response: {"status":"healthy"}
[INFO] ... - Health check completed successfully
```

The actual response depends on your application.

If the request fails, the script returns a non-zero status.

### Security and reliability practices used

- Bash shebang.
- Strict shell options.
- Quoted variables.
- Dependency validation.
- HTTP timeout.
- Centralized logging.
- Error output sent to stderr.
- Functions for separate operations.
- Meaningful exit status.

**Important:** This checks only the HTTP endpoint. A successful response does not automatically confirm that every application dependency is healthy.

---

## 22. ShellCheck and Script Review Workflow

Before using a script in a real environment, follow this basic review process.

### Step 1: Check Bash syntax

```bash
bash -n script.sh
```

### Step 2: Run ShellCheck

```bash
shellcheck script.sh
```

### Step 3: Review file permissions

```bash
ls -l script.sh
```

### Step 4: Test normal execution

```bash
bash script.sh
```

### Step 5: Test invalid input

For example:

```bash
bash script.sh invalid-value
```

Confirm that the script handles invalid input correctly.

### Step 6: Test missing dependencies

Use a controlled test environment to confirm that the script reports missing commands correctly.

### Step 7: Test failure conditions

Examples:

- A missing input file.
- An inaccessible directory.
- An unavailable HTTP endpoint.
- An invalid configuration value.
- A failed external command.

### Step 8: Review logs

Check whether normal output and errors are understandable.

### Step 9: Review security

Confirm that:

- No secrets are hardcoded.
- Variables are quoted.
- User input is validated.
- Dangerous commands use explicit, verified paths.
- The script does not run with unnecessary privileges.

---

## 23. Common Bash Security Mistakes

| Mistake | Risk | Better Practice |
|---|---|---|
| Unquoted variables | Incorrect argument splitting | Quote variable expansions |
| Using `eval` with user input | Command injection | Use arrays and direct execution |
| Hardcoding secrets | Credential exposure | Use a secrets manager |
| Using `chmod 777` | Unnecessary access | Apply least-privilege permissions |
| Running every script as root | Excessive privileges | Use a normal user where possible |
| Predictable temporary filenames | File conflicts and security risks | Use `mktemp` |
| Unsafe recursive deletion | Data loss | Validate paths and preview targets |
| Ignoring exit statuses | Silent failures | Check important commands |
| Using `set -e` as the only error handler | Unhandled failure cases | Use explicit checks |
| Printing secret values | Credential exposure | Avoid logging secrets |
| Using `eval` for dynamic commands | Unexpected command execution | Use Bash arrays |
| Using `for file in $(find ...)` | Filename splitting problems | Use null-delimited paths |
| Ignoring ShellCheck warnings | Common scripting errors | Run ShellCheck |
| Using relative paths in cron | Incorrect file locations | Use absolute paths |

---

## 24. Hands-on Lab

Complete these exercises in your Ubuntu environment.

### Step 1: Create a practice directory

```bash
mkdir -p ~/bash-security-lab

cd ~/bash-security-lab
```

### Step 2: Practice quoting variables

Create `quoting.sh`:

```bash
#!/usr/bin/env bash

filename="application report.txt"

touch "$filename"

if [[ -f "$filename" ]]; then
    echo "File created successfully"
fi
```

Execute:

```bash
bash quoting.sh
```

Check:

```bash
ls -l
```

### Step 3: Practice input validation

Create `validate-environment.sh`:

```bash
#!/usr/bin/env bash

environment="${1:-}"

case "$environment" in
    development|testing|production)
        echo "Valid environment: $environment"
        ;;
    *)
        echo "ERROR: Invalid environment" >&2
        echo "Usage: $0 <development|testing|production>" >&2
        exit 1
        ;;
esac
```

Test:

```bash
bash validate-environment.sh production
```

Then:

```bash
bash validate-environment.sh invalid
```

### Step 4: Practice arrays for safe command execution

Create `safe-command.sh`:

```bash
#!/usr/bin/env bash

filename="application report.txt"
pattern="Linux"

command_args=(grep -i -- "$pattern" "$filename")

printf '%s\n' "Executing search"

"${command_args[@]}"
```

Add content to the file:

```bash
printf 'Linux is useful\nDocker is useful\nLinux for DevOps\n' > "application report.txt"
```

Execute:

```bash
bash safe-command.sh
```

### Step 5: Practice temporary directory cleanup

Create `temp-cleanup.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

TEMP_DIR="$(mktemp -d)"

cleanup() {
    rm -rf -- "$TEMP_DIR"
    echo "Temporary directory cleaned"
}

trap cleanup EXIT

echo "Practice data" > "$TEMP_DIR/test.txt"

cat "$TEMP_DIR/test.txt"

echo "Script completed"
```

Execute:

```bash
bash temp-cleanup.sh
```

### Step 6: Practice file permissions

Create a file:

```bash
touch private-file.txt
```

Set restricted permissions:

```bash
chmod 600 private-file.txt
```

Check:

```bash
ls -l private-file.txt
```

### Step 7: Practice umask

Run:

```bash
umask 077

touch restricted-file.txt

ls -l restricted-file.txt
```

Compare the permissions with a file created under your original umask.

### Step 8: Practice ShellCheck

Check whether it is installed:

```bash
command -v shellcheck
```

Install it on Ubuntu when necessary:

```bash
sudo apt update
sudo apt install shellcheck
```

Run:

```bash
shellcheck ./*.sh
```

### Step 9: Practice syntax validation

```bash
for file in ./*.sh; do
    bash -n "$file" || exit 1
done
```

This checks the syntax of each matching script and stops if one has a syntax error.

### Step 10: Inspect your practice files

```bash
ls -la
```

You have now practiced quoting, input validation, safe command execution, temporary files, permissions, ShellCheck, and syntax validation.

---

## 25. Interview Questions and Answers

### Q1. What makes a Bash script secure?

A secure Bash script validates input, quotes variables, avoids unsafe command execution, protects secrets, uses appropriate permissions, and handles failures correctly.

### Q2. Why should we quote variables?

Quoting prevents unwanted word splitting and pathname expansion.

Example:

```bash
echo "$filename"
```

### Q3. What is command injection?

Command injection happens when untrusted input is interpreted as executable commands.

Avoid using `eval` with user-controlled input.

### Q4. Why should we avoid `eval`?

`eval` interprets text as shell code. Unexpected input can execute unintended commands.

### Q5. What is ShellCheck?

ShellCheck is a static analysis tool that detects common shell scripting mistakes and suggests improvements.

### Q6. How do you run ShellCheck?

```bash
shellcheck script.sh
```

### Q7. What does `mktemp` do?

`mktemp` creates a temporary file or directory with a unique name.

### Q8. Why should we use `trap`?

`trap` allows a script to perform cleanup or handle signals when specific shell events occur.

### Q9. What is `umask`?

`umask` controls the default permissions assigned to newly created files and directories.

### Q10. What does `umask 077` do?

It restricts newly created files and directories so that only the owner receives permissions under normal permission calculations.

### Q11. Why should we avoid `chmod 777`?

It grants read, write, and execute permissions to everyone, which is usually unnecessary and creates security risks.

### Q12. Why should we avoid running every script as root?

Root has extensive permissions. An error or security issue in a root script can affect the entire system.

### Q13. Why should secrets not be hardcoded in Bash scripts?

Scripts may be shared, committed to GitHub, copied into logs, or accessed by other users.

Use an appropriate secrets-management solution.

### Q14. Are environment variables completely secure for storing secrets?

No. Environment variables can sometimes be accessed through process inspection or debugging mechanisms, depending on system permissions.

They are not a replacement for a secrets manager.

### Q15. What is the purpose of `set -Eeuo pipefail`?

It enables:

- `-e`: Errexit behavior.
- `-E`: ERR trap inheritance in relevant contexts.
- `-u`: Detect unset variable references.
- `pipefail`: Detect failures within pipelines.

### Q16. Does `set -e` catch every command failure?

No. It has exceptions. Important commands should be checked explicitly.

### Q17. Why use arrays for dynamically constructed commands?

Arrays preserve command arguments separately and avoid many word-splitting problems associated with command strings.

### Q18. Why should absolute paths be used in automation scripts?

Absolute paths reduce dependency on the current working directory and make scripts more predictable.

### Q19. How do you safely process filenames containing spaces?

Quote filenames and use null-delimited output when processing arbitrary file paths.

Example:

```bash
find . -type f -print0 |
while IFS= read -r -d '' file; do
    printf '%s\n' "$file"
done
```

### Q20. What should you check before using a Bash script in production?

Review:

- Syntax.
- Input validation.
- Permissions.
- Secret handling.
- Error handling.
- File operations.
- Command execution.
- Logging.
- ShellCheck results.
- Behavior under failure conditions.

### Q21. Does ShellCheck guarantee that a script is secure?

No. It detects many common problems but cannot guarantee security or correct application behavior.

### Q22. Why use `printf` instead of always using `echo`?

`printf` provides more predictable formatting and makes it easier to handle values safely.

### Q23. What is the purpose of `trap cleanup EXIT`?

It registers a cleanup function that runs when the shell exits, including normal completion and many error-driven exits.

### Q24. What is the difference between `bash -n` and ShellCheck?

`bash -n` checks Bash syntax without executing the script.

ShellCheck analyzes common scripting mistakes and recommends improvements.

---

## 26. Production Bash Script Checklist

Before using a Bash script in a real DevOps environment, review this checklist.

### Script structure

- [ ] Correct Bash shebang.
- [ ] Clear script purpose.
- [ ] Meaningful variable names.
- [ ] Functions for reusable logic.
- [ ] Clear main execution flow.

### Security

- [ ] Variables are appropriately quoted.
- [ ] User input is validated.
- [ ] No unsafe use of `eval`.
- [ ] No hardcoded credentials.
- [ ] Secrets are not printed into logs.
- [ ] Appropriate file permissions.
- [ ] No unnecessary root privileges.
- [ ] Temporary files are managed safely.

### Reliability

- [ ] Important commands are checked.
- [ ] Meaningful exit statuses are used.
- [ ] Pipeline failures are handled.
- [ ] Error messages are useful.
- [ ] Cleanup is performed where needed.
- [ ] Absolute paths are used where appropriate.

### Testing

- [ ] Bash syntax checked with `bash -n`.
- [ ] ShellCheck executed.
- [ ] Normal execution tested.
- [ ] Invalid input tested.
- [ ] Failure conditions tested.
- [ ] Destructive operations tested safely.

---

## 27. Important Commands and Concepts Summary

| Command / Syntax | Purpose |
|---|---|
| `#!/usr/bin/env bash` | Select Bash interpreter through PATH |
| `set -Eeuo pipefail` | Enable useful strict shell options |
| `"$variable"` | Preserve variable as one argument |
| `"${array[@]}"` | Preserve separate array elements |
| `command -v name` | Check whether a command is available |
| `mktemp` | Create a uniquely named temporary file |
| `mktemp -d` | Create a temporary directory |
| `trap cleanup EXIT` | Register cleanup on shell exit |
| `umask 077` | Restrict default permissions for new files and directories |
| `chmod 700 file` | Give owner full access only |
| `chmod 600 file` | Give owner read/write access only |
| `chmod 755 file` | Give owner full access and others read/execute |
| `bash -n script.sh` | Check syntax |
| `bash -x script.sh` | Trace script execution |
| `shellcheck script.sh` | Analyze common shell scripting mistakes |
| `printf '%s\n' "$value"` | Display a string predictably |
| `find . -print0` | Produce null-delimited file paths |
| `read -r -d ''` | Read null-delimited input |
| `[[ -f "$file" ]]` | Check for a regular file |
| `[[ -r "$file" ]]` | Check whether a file is readable |
| `[[ -d "$directory" ]]` | Check for a directory |
| `command_args=(...)` | Build a command using an array |

---

## 28. Key Takeaways

1. Use the correct Bash interpreter.
2. Use strict shell options carefully.
3. Quote variable expansions.
4. Avoid `eval` when handling dynamic or untrusted input.
5. Validate user input before using it.
6. Use `mktemp` for temporary files and directories.
7. Use `trap` to clean up temporary resources.
8. Apply appropriate file permissions and ownership.
9. Avoid running scripts as root unnecessarily.
10. Never hardcode secrets into scripts or Git repositories.
11. Use arrays for dynamically constructed commands.
12. Use explicit error handling for critical operations.
13. Use ShellCheck to detect common scripting problems.
14. Check syntax with `bash -n`.
15. Test scripts under normal and failure conditions before using them in production.

**A production-ready Bash script should be secure, predictable, maintainable, and able to report failures clearly.**

---

## 29. Next Topic

**Bash Scripting Projects and Real-World DevOps Automation**

In the next document, we will bring the Bash concepts together through practical projects:

- Automated server health monitoring.
- Application health-check automation.
- Disk usage monitoring.
- Log analysis and error reporting.
- Backup automation.
- Service monitoring.
- User and permission management.
- Docker container monitoring.
- Cron-based automation.
- Project structure and GitHub documentation.
