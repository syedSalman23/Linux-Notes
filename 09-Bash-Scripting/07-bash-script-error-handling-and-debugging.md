
# Bash Script Error Handling and Debugging

## 1. Introduction to Error Handling

Error handling means identifying problems in a script and responding to them correctly.

When a Bash script runs, commands may succeed or fail.

For example:

- A file may not exist.
- A directory may not be accessible.
- A service may not be running.
- An application endpoint may not respond.
- A required environment variable may be missing.
- A command may not be installed.
- A script may contain a syntax error.

A good Bash script should not simply execute commands. It should also check whether important operations succeed or fail.

### Why Is Error Handling Important in DevOps?

Error handling is useful for:

- Deployment automation.
- Application health checks.
- Linux service monitoring.
- Backup scripts.
- Log processing.
- Infrastructure automation.
- Troubleshooting production issues.
- Preventing scripts from continuing after critical failures.

---

# 2. Understanding Exit Codes

An exit code is a number returned by a command after execution.

It tells us whether the command succeeded or failed.

In Bash, the standard convention is:

| Exit code | Meaning |
|---|---|
| `0` | Success. |
| Non-zero | Failure or another condition. |

The specific meaning of a non-zero exit code depends on the command.

### Example 1: Successful Command

```bash
#!/bin/bash

echo "Hello Linux"

echo "Exit code: $?"
```

Output:

```text
Hello Linux
Exit code: 0
```

Explanation:

- `echo` prints the message.
- The command succeeds.
- `$?` contains the exit status of the most recently executed command.
- `0` indicates success.

### Example 2: Failed Command

```bash
#!/bin/bash

ls /directory-does-not-exist

echo "Exit code: $?"
```

Example output:

```text
ls: cannot access '/directory-does-not-exist': No such file or directory
Exit code: 2
```

Explanation:

- `ls` tries to list a directory.
- The directory does not exist.
- The command returns a non-zero exit status.
- `$?` displays that status.

The exact error message and exit status depend on the command.

### Important: `$?` Can Change

`$?` always refers to the previous command's exit status.

Example:

```bash
#!/bin/bash

ls /directory-does-not-exist

echo "Checking status..."

echo "$?"
```

The final `echo "$?"` displays the exit status of the previous `echo` command, not the earlier `ls`.

To preserve an exit status, store it immediately:

```bash
#!/bin/bash

ls /directory-does-not-exist

status=$?

echo "Command exit status: $status"
```

This is important when troubleshooting scripts.

---

# 3. Check Command Success Using if

We can use an `if` statement to check whether a command succeeds.

### Syntax

```bash
if command
then
    commands_if_success
else
    commands_if_failure
fi
```

Bash checks the exit status of the command.

- Exit status `0`: executes the `then` block.
- Non-zero exit status: executes the `else` block.

### Example 1: Check Whether a Directory Exists

```bash
#!/bin/bash

if ls /etc > /dev/null
then
    echo "Directory is accessible."
else
    echo "Unable to access directory."
fi
```

Explanation:

- `ls /etc` attempts to list the directory.
- `> /dev/null` hides normal output.
- If the command succeeds, the first message is printed.
- Otherwise, the failure message is printed.

For checking whether a directory exists, the test expression `-d` is more direct:

```bash
#!/bin/bash

directory="/etc"

if [ -d "$directory" ]
then
    echo "Directory exists."
else
    echo "Directory does not exist."
fi
```

### Example 2: Check Whether a Command Exists

```bash
#!/bin/bash

if command -v docker > /dev/null 2>&1
then
    echo "Docker command is available."
else
    echo "Docker command is not available."
fi
```

Explanation:

- `command -v docker` checks whether Bash can find the command.
- `> /dev/null` hides standard output.
- `2>&1` redirects standard error to standard output.
- The `if` statement checks the command's exit status.

This checks whether the Docker command is available. It does not prove that the Docker daemon is running.

### Example 3: Check Whether a Service Is Active

```bash
#!/bin/bash

service="ssh"

if systemctl is-active --quiet "$service"
then
    echo "$service is active."
else
    echo "$service is not active."
fi
```

This is a read-only service status check. It does not start or restart the service.

---

# 4. Handling Errors Using else

The `else` block executes when the command or condition fails.

Example:

```bash
#!/bin/bash

file="/etc/passwd"

if [ -f "$file" ]
then
    echo "File exists."
else
    echo "File does not exist."
fi
```

Output:

```text
File exists.
```

Explanation:

- `-f` checks whether a regular file exists.
- If the file exists, the `then` block executes.
- Otherwise, the `else` block executes.

### Capture the Failure Status

```bash
#!/bin/bash

if ls /invalid-directory
then
    echo "Command successful."
else
    status=$?
    echo "Command failed with exit code: $status"
fi
```

Explanation:

- The command is evaluated by the `if` statement.
- If it fails, the `else` block executes.
- `$?` captures the command's non-zero exit status.
- The status is printed.

Capture `$?` before running another command inside the `else` block.

---

# 5. Using exit in Bash

The `exit` command terminates the entire script or current shell.

It can also provide an exit status.

### Syntax

```bash
exit STATUS
```

Common convention:

- `exit 0` means success.
- `exit 1` means failure.

### Example 1: Exit Successfully

```bash
#!/bin/bash

echo "Script completed successfully."

exit 0

echo "This message will not execute."
```

Output:

```text
Script completed successfully.
```

The script stops when it reaches `exit 0`.

### Example 2: Exit When a File Is Missing

```bash
#!/bin/bash

file="/tmp/application.conf"

if [ ! -f "$file" ]
then
    echo "ERROR: Configuration file not found."
    exit 1
fi

echo "Configuration file found."
```

Explanation:

- `!` reverses the condition.
- `-f` checks whether a regular file exists.
- If the file is missing, the script prints an error.
- `exit 1` terminates the script with a failure status.
- The remaining commands do not execute.

### Example 3: Verify the Script Exit Status

Run:

```bash
bash script.sh
echo $?
```

If the script exits with `0`, the output is:

```text
0
```

If the script exits with `1`, the output is:

```text
1
```

This is useful when another script or automation tool needs to know whether the script succeeded.

---

# 6. Difference Between exit and return

Both `exit` and `return` can provide an exit status, but they have different purposes.

| exit | return |
|---|---|
| Terminates the script or current shell. | Exits a function or a sourced script. |
| Can be used in the main script. | Used inside functions or sourced scripts. |
| Stops the entire script. | Returns control to the caller. |
| Example: `exit 1` | Example: `return 1` |

### Example 1: Using return in a Function

```bash
#!/bin/bash

check_file() {

    if [ -f "$1" ]
    then
        echo "File exists."
        return 0
    else
        echo "File does not exist."
        return 1
    fi
}

check_file "/etc/passwd"

echo "Script continues."
```

Output:

```text
File exists.
Script continues.
```

The function ends, but the main script continues.

### Example 2: Using exit in a Function

```bash
#!/bin/bash

check_file() {

    if [ ! -f "$1" ]
    then
        echo "File does not exist."
        exit 1
    fi
}

check_file "/tmp/missing-file"

echo "Script continues."
```

When the file is missing, `exit 1` terminates the entire script.

The final message is not printed.

**Best practice:** Use `return` to report a function result. Let the main script decide whether it should continue or exit.

---

# 7. Understanding Common Bash Exit Statuses

Some commands use commonly recognized exit statuses.

| Exit status | Common meaning |
|---|---|
| `0` | Success. |
| `1` | General error or command-specific failure. |
| `2` | Incorrect command usage or a command-specific error. |
| `126` | Command was found but could not be executed. |
| `127` | Command was not found. |
| `128 + N` | Commonly used for termination by signal number `N`. |

Important:

Not every command follows the same meanings for every non-zero exit code. Always check the documentation for the command you are using.

### Example: Command Not Found

```bash
#!/bin/bash

unknown_command
echo "Exit code: $?"
```

Example output:

```text
unknown_command: command not found
Exit code: 127
```

The shell could not find the command.

### Example: Check a Command's Exit Status

```bash
#!/bin/bash

if command -v docker > /dev/null 2>&1
then
    echo "Docker is installed and available in PATH."
else
    echo "Docker command was not found."
fi
```

This is more useful than assuming the command exists.

---

# 8. Understanding Standard Output and Standard Error

Linux commands commonly use three standard streams.

| Stream | File descriptor | Purpose |
|---|---:|---|
| Standard input | `0` | Receives input. |
| Standard output | `1` | Displays normal output. |
| Standard error | `2` | Displays error messages. |

### Example: Standard Output

```bash
echo "Application started."
```

The message is written to standard output.

### Example: Standard Error

```bash
ls /invalid-directory
```

The error message is written to standard error.

### Redirect Standard Output

```bash
ls /etc > output.txt
```

This stores normal output in `output.txt`.

### Redirect Standard Error

```bash
ls /invalid-directory 2> error.txt
```

This stores the error output in `error.txt`.

### Redirect Both Output Streams

```bash
ls /etc /invalid-directory > result.txt 2>&1
```

This sends standard output and standard error to the same file.

The order matters:

1. `> result.txt` redirects standard output.
2. `2>&1` sends standard error to the current standard output destination.

### Hide All Output

```bash
command > /dev/null 2>&1
```

This hides both standard output and standard error.

Important: Hiding output does not mean the command succeeded. Always check its exit status.

### Append Errors to a Log File

```bash
ls /invalid-directory 2>> error.log
```

The `>>` operator appends standard error to the file instead of replacing its existing contents.

---

# 9. Using set -e

The command:

```bash
set -e
```

Tells Bash to exit when certain simple commands fail.

It is often used to prevent a script from continuing after an unexpected command failure.

### Example Without set -e

```bash
#!/bin/bash

echo "Starting script."

ls /invalid-directory

echo "Script continues."
```

The `ls` command fails, but the script normally continues to the next command.

### Example With set -e

```bash
#!/bin/bash

set -e

echo "Starting script."

ls /invalid-directory

echo "Script continues."
```

Expected behavior:

- The script prints `Starting script.`
- `ls` fails.
- Bash exits because of `set -e`.
- The final message is not printed.

### Important Limitation of set -e

`set -e` does not mean that Bash exits for every non-zero command in every situation.

There are exceptions, including commands used in:

- `if` conditions.
- `while` and `until` conditions.
- Certain parts of `&&` and `||` lists.
- Some pipeline and function contexts.

Example:

```bash
#!/bin/bash

set -e

if ls /invalid-directory
then
    echo "Directory found."
else
    echo "Directory check failed."
fi

echo "Script continues."
```

The script continues because the failing command is being tested by the `if` statement.

**Best practice:** Use explicit checks for important operations. Do not depend only on `set -e` to handle every possible error.

---

# 10. Using set -u

The command:

```bash
set -u
```

Tells Bash to treat an unset variable as an error when it is expanded.

This helps detect mistakes such as misspelled variable names.

### Example Without set -u

```bash
#!/bin/bash

echo "Environment: $ENVIRONMNT"
```

The variable name is misspelled.

Without `set -u`, Bash normally expands an unset variable to an empty string.

Example output:

```text
Environment:
```

The mistake may be difficult to notice.

### Example With set -u

```bash
#!/bin/bash

set -u

echo "Environment: $ENVIRONMNT"
```

Bash reports an unbound variable and exits the script.

### Handling Optional Variables

Sometimes a variable is allowed to be unset.

Use a default value:

```bash
#!/bin/bash

set -u

echo "Environment: ${ENVIRONMENT:-development}"
```

If `ENVIRONMENT` is unset or empty, the default value `development` is used.

### Difference Between These Expansions

| Syntax | Meaning |
|---|---|
| `${VAR:-default}` | Uses the default when VAR is unset or empty. |
| `${VAR-default}` | Uses the default only when VAR is unset. |
| `${VAR:?message}` | Reports an error if VAR is unset or empty. |
| `${VAR?message}` | Reports an error if VAR is unset. |

Example:

```bash
#!/bin/bash

set -u

DB_HOST="${DB_HOST:?ERROR: DB_HOST is required}"

echo "Database host: $DB_HOST"
```

If `DB_HOST` is missing or empty, the script reports an error instead of continuing.

This checks configuration. It does not verify database connectivity.

---

# 11. Using set -o pipefail

A pipeline sends the output of one command to another command.

Example:

```bash
command1 | command2
```

By default, the pipeline's exit status is generally the exit status of its last command.

This can hide an earlier failure.

### Example Without pipefail

```bash
#!/bin/bash

false | true

echo "Exit code: $?"
```

Output:

```text
Exit code: 0
```

Explanation:

- `false` always returns a non-zero exit status.
- `true` always returns `0`.
- The pipeline normally reports the final command's status.
- The final command succeeds.

The earlier failure is hidden.

### Example With pipefail

```bash
#!/bin/bash

set -o pipefail

false | true

echo "Exit code: $?"
```

Output:

```text
Exit code: 1
```

With `pipefail`, a pipeline returns a non-zero status when a command in the pipeline fails.

### Example: Log Processing

Without `pipefail`:

```bash
#!/bin/bash

cat /file-does-not-exist | grep "ERROR"

echo "Exit code: $?"
```

The pipeline's status may not reliably show the failure from `cat`.

With `pipefail`:

```bash
#!/bin/bash

set -o pipefail

cat /file-does-not-exist | grep "ERROR"

echo "Exit code: $?"
```

The failure from `cat` is reflected in the pipeline status.

Note: `grep` also has meaningful exit statuses:

- `0`: A match was found.
- `1`: No match was found.
- `2`: An error occurred.

A non-zero status from `grep` does not always mean the same thing as a file-reading error.

---

# 12. Using Strict Mode

A common Bash scripting pattern is:

```bash
set -Eeuo pipefail
```

This enables several useful behaviors.

| Option | Purpose |
|---|---|
| `-e` | Exits on certain unhandled command failures. |
| `-E` | Allows an `ERR` trap to be inherited by functions, command substitutions, and subshell environments in applicable contexts. |
| `-u` | Treats unset variables as errors when expanded. |
| `-o pipefail` | Makes pipeline failures visible when an earlier command fails. |

### Example

```bash
#!/bin/bash

set -Eeuo pipefail

environment="${ENVIRONMENT:-development}"

echo "Environment: $environment"

if ! command -v docker > /dev/null 2>&1
then
    echo "ERROR: Docker command was not found."
    exit 1
fi

echo "Docker command is available."
```

Explanation:

- `set -Eeuo pipefail` enables the selected error-handling options.
- `${ENVIRONMENT:-development}` provides a default.
- `command -v docker` checks command availability.
- The script exits if Docker is not found.
- Otherwise, the script continues.

### Important: Strict Mode Is Not a Replacement for Error Handling

Strict mode is useful, but it is not a complete error-handling solution.

For example:

- Some non-zero commands are expected.
- `set -e` has exceptions.
- `set -u` requires careful handling of optional variables.
- `pipefail` may expose expected failures in pipelines.
- Some commands use non-zero statuses for normal results.

Use explicit `if` checks when the failure needs a specific response.

---

# 13. Using trap in Bash

The `trap` command allows a script to respond to signals and shell events.

It is commonly used for:

- Cleaning up temporary files.
- Handling interruption.
- Logging unexpected failures.
- Performing cleanup when a script exits.

### Basic Syntax

```bash
trap 'commands' SIGNAL_OR_EVENT
```

### Common Trap Events

| Event | Purpose |
|---|---|
| `EXIT` | Executes when the shell exits. |
| `ERR` | Executes when certain commands fail. |
| `INT` | Handles an interrupt signal, commonly sent by `CTRL + C`. |
| `TERM` | Handles a termination request. |
| `HUP` | Handles a hangup signal. |

### Example 1: Handle CTRL + C

```bash
#!/bin/bash

trap 'echo "Script interrupted."' INT

echo "Script is running."

while true
do
    sleep 2
done
```

When the user presses `CTRL + C`, the interrupt trap runs.

Because this trap does not exit explicitly, the script may continue after the interrupted command. For a monitoring script, you may prefer to stop cleanly:

```bash
#!/bin/bash

handle_interrupt() {
    echo "Script interrupted. Exiting."
    exit 130
}

trap handle_interrupt INT

while true
do
    echo "Monitoring..."
    sleep 2
done
```

Exit status `130` conventionally represents termination due to `SIGINT`.

### Example 2: Cleanup Using EXIT

A script may create temporary files that should be removed when it finishes.

```bash
#!/bin/bash

temp_file=$(mktemp) || {
    echo "ERROR: Unable to create temporary file."
    exit 1
}

cleanup() {
    echo "Cleaning up temporary file."
    rm -f -- "$temp_file"
}

trap cleanup EXIT

echo "Temporary file: $temp_file"

printf '%s\n' "Temporary data" > "$temp_file"

echo "Script completed."
```

Explanation:

- `mktemp` creates a temporary file.
- The file path is stored in `temp_file`.
- `cleanup` removes the file created by this script.
- `trap cleanup EXIT` runs the cleanup function when the script exits.
- `rm -f -- "$temp_file"` removes that specific temporary file.

This is a safe cleanup example because the script uses the exact path returned by `mktemp`.

### Example 3: Handle Certain Command Failures With ERR

```bash
#!/bin/bash

set -E

error_handler() {
    local status="$1"

    echo "ERROR: A command failed."
    echo "Exit status: $status"
    echo "Line: ${BASH_LINENO[0]}"
}

trap 'error_handler "$?"' ERR

echo "Starting script."

ls /invalid-directory

echo "This message may not execute."
```

Explanation:

- `set -E` enables inheritance of the `ERR` trap in applicable function and subshell contexts.
- `trap ... ERR` registers an error handler.
- `$?` captures the failing command's exit status.
- `BASH_LINENO[0]` provides a relevant line number in this trap context.

Important:

The `ERR` trap is subject to many of the same exceptions as `set -e`. It does not run for every non-zero command.

For predictable handling, explicitly check important commands with `if`.

---

# 14. Bash Script Debugging

Debugging means identifying and fixing errors in a script.

Bash provides several useful tools to investigate problems.

## 14.1 Check Script Syntax With bash -n

Use:

```bash
bash -n script.sh
```

This checks the script's syntax without executing its commands.

Example:

```bash
bash -n backup.sh
```

If there are no syntax errors, Bash normally produces no output.

If there is a syntax error, Bash displays an error message.

This is useful before running a script.

## 14.2 Run a Script With bash -x

Use:

```bash
bash -x script.sh
```

This displays commands as Bash executes them, along with expanded values in many cases.

Example:

```bash
#!/bin/bash

name="Alex"

echo "Hello $name"
```

Run:

```bash
bash -x script.sh
```

Example output:

```text
+ name=Alex
+ echo 'Hello Alex'
Hello Alex
```

Explanation:

- `+ name=Alex` shows the variable assignment.
- `+ echo 'Hello Alex'` shows the expanded command.
- `Hello Alex` is the normal output.

This helps identify which command is failing.

## 14.3 Enable Debugging Inside a Script

Use:

```bash
set -x
```

to enable execution tracing.

Use:

```bash
set +x
```

to disable it.

Example:

```bash
#!/bin/bash

echo "Starting script."

set -x

name="Alex"
echo "Hello $name"

set +x

echo "Debugging completed."
```

This enables tracing only for the selected section.

## 14.4 Display Debugging Information

Bash provides special variables that are useful for debugging.

| Variable | Purpose |
|---|---|
| `$?` | Exit status of the previous command. |
| `$LINENO` | Current script line number. |
| `$BASH_SOURCE` | Source file associated with the current execution context. |
| `$FUNCNAME` | Function call stack information. |
| `$BASH_COMMAND` | Command currently being executed or associated with a trap. |
| `$BASH_VERSION` | Installed Bash version. |

Example:

```bash
#!/bin/bash

echo "Bash version: $BASH_VERSION"
echo "Current line: $LINENO"
echo "Script file: ${BASH_SOURCE[0]}"
```

These values are useful when investigating complex scripts.

## 14.5 Use Custom Debug Messages

You can add messages to understand script execution.

```bash
#!/bin/bash

echo "DEBUG: Script started."

environment="production"

echo "DEBUG: Environment is $environment"

echo "DEBUG: Checking configuration."

echo "Script completed."
```

Debug messages help identify how far the script has executed.

For larger scripts, use a reusable logging function.

---

# 15. Logging Errors in Bash

Logging allows us to record important events and errors.

Instead of displaying only temporary messages in the terminal, we can save them in a log file.

### Example 1: Write an Error to a Log File

```bash
#!/bin/bash

log_file="/tmp/application.log"

echo "$(date '+%Y-%m-%d %H:%M:%S') ERROR: Application failed." >> "$log_file"
```

Explanation:

- `date` generates the current timestamp.
- `>>` appends the message to the log file.
- The existing log content is preserved.

### Example 2: Create a Reusable Logging Function

```bash
#!/bin/bash

log_file="/tmp/application.log"

log_message() {

    local level="$1"
    local message="$2"

    printf '%s [%s] %s\n' \
        "$(date '+%Y-%m-%d %H:%M:%S')" \
        "$level" \
        "$message" >> "$log_file"
}

log_message "INFO" "Application started"
log_message "WARNING" "Disk usage is high"
log_message "ERROR" "Database connection failed"
```

Example log output:

```text
2026-12-23 10:00:00 [INFO] Application started
2026-12-23 10:00:00 [WARNING] Disk usage is high
2026-12-23 10:00:00 [ERROR] Database connection failed
```

The timestamps are illustrative.

### Example 3: Display an Error and Write It to the Log

```bash
#!/bin/bash

log_file="/tmp/application.log"

log_error() {

    local message="$1"

    printf 'ERROR: %s\n' "$message" >&2

    printf '%s [ERROR] %s\n' \
        "$(date '+%Y-%m-%d %H:%M:%S')" \
        "$message" >> "$log_file"
}

log_error "Database connection failed."
```

Explanation:

- `>&2` sends the error message to standard error.
- `>>` appends the message to the log file.
- The same error is visible in the terminal and saved in the log.

---

# 16. Practical DevOps Examples

## Example 1: Validate Required Commands

Before running a script, verify that required commands are available.

```bash
#!/bin/bash

check_command() {

    local command_name="$1"

    if command -v "$command_name" > /dev/null 2>&1
    then
        echo "Available: $command_name"
        return 0
    else
        echo "Missing: $command_name"
        return 1
    fi
}

check_command curl
check_command docker
check_command git
```

Explanation:

- The function accepts a command name.
- `command -v` checks whether the command can be found.
- The function returns success or failure.
- The script displays the result for each command.

This script checks availability only. It does not install missing commands.

## Example 2: Check Application Health With Error Handling

```bash
#!/bin/bash

url="http://127.0.0.1:8000/health"

if curl -fsS --max-time 3 "$url" > /dev/null
then
    echo "Application is healthy."
    exit 0
else
    status=$?

    echo "ERROR: Application health check failed."
    echo "Curl exit status: $status"

    exit 1
fi
```

Explanation:

- `curl -fsS` checks the HTTP endpoint.
- `--max-time 3` limits the request to three seconds.
- `> /dev/null` hides the response body.
- `if` checks the result.
- `$?` captures the failed `curl` status.
- `exit 1` reports script failure.

This checks an application endpoint. It does not restart the application.

## Example 3: Check a Required Configuration File

```bash
#!/bin/bash

config_file="/etc/hosts"

if [ -f "$config_file" ]
then
    echo "Configuration file exists."
else
    echo "ERROR: Configuration file is missing."
    exit 1
fi

echo "Continuing with script."
```

Explanation:

- `-f` checks whether a regular file exists.
- If the file is missing, the script exits.
- If it exists, the script continues.

## Example 4: Check Disk Usage and Handle Errors

```bash
#!/bin/bash

mountpoint="/"

if ! df -P "$mountpoint" > /dev/null 2>&1
then
    echo "ERROR: Unable to check disk usage."
    exit 1
fi

usage=$(df -P "$mountpoint" | awk 'NR==2 {gsub("%", "", $5); print $5}')

if [[ ! "$usage" =~ ^[0-9]+$ ]]
then
    echo "ERROR: Unable to read disk usage percentage."
    exit 1
fi

if [ "$usage" -ge 80 ]
then
    echo "WARNING: Disk usage is ${usage}%."
else
    echo "OK: Disk usage is ${usage}%."
fi
```

Explanation:

- The first check confirms that `df` can read the filesystem information.
- `awk` extracts the percentage.
- `gsub` removes the `%` symbol.
- The regular expression checks that the extracted value contains only digits.
- `-ge 80` checks whether usage is at least 80%.

This is a basic example for a normal Linux filesystem layout. More complex production monitoring should also identify the exact filesystem and handle unusual mount paths.

## Example 5: Use Strict Mode and Logging

```bash
#!/bin/bash

set -Eeuo pipefail

log_file="/tmp/devops-check.log"

log_message() {

    local level="$1"
    local message="$2"

    printf '%s [%s] %s\n' \
        "$(date '+%Y-%m-%d %H:%M:%S')" \
        "$level" \
        "$message" >> "$log_file"
}

check_command() {

    local command_name="$1"

    if command -v "$command_name" > /dev/null 2>&1
    then
        log_message "INFO" "$command_name is available."
        return 0
    else
        log_message "ERROR" "$command_name is missing."
        return 1
    fi
}

if check_command curl
then
    echo "Required command check passed."
else
    echo "Required command check failed."
    exit 1
fi
```

Explanation:

- Strict mode enables additional error checks.
- `log_message` writes timestamped messages.
- `check_command` checks whether a command exists.
- `if` handles the function's success or failure.
- The script exits if `curl` is unavailable.

The log file is created or appended to in `/tmp`.

---

# 17. Debugging Bash Scripts Step by Step

When a Bash script fails, follow a structured troubleshooting process.

### Step 1: Check the Bash Version

```bash
bash --version
```

This helps identify whether the script uses features supported by the installed Bash version.

### Step 2: Check Script Syntax

```bash
bash -n script.sh
```

This identifies syntax errors without executing the script.

### Step 3: Check File Permissions

```bash
ls -l script.sh
```

This displays the file permissions.

If you want to run the script directly, verify that it has execute permission.

For example:

```bash
chmod u+x script.sh
```

This grants execute permission to the file owner. Do not use `chmod 777` as a general solution.

Alternatively, you can run a script using:

```bash
bash script.sh
```

### Step 4: Run With Debugging Enabled

```bash
bash -x script.sh
```

This shows the commands Bash executes.

### Step 5: Check the Command's Exit Status

```bash
echo $?
```

Run this immediately after the command you are investigating.

### Step 6: Check Variables

Add temporary debug messages:

```bash
echo "DEBUG: DB_HOST=$DB_HOST"
```

Be careful not to print passwords, access tokens, private keys, or other secrets into terminal output or logs.

### Step 7: Check Logs

Use commands such as:

```bash
tail -n 50 /var/log/syslog
```

On Ubuntu systems, this may show general system messages.

For systemd service logs:

```bash
journalctl -u ssh -n 50 --no-pager
```

Replace `ssh` with the actual service name.

The availability and contents of logs depend on the service and Linux distribution.

---

# 18. Common Error Handling Mistakes

## Mistake 1: Not Checking Command Status

Incorrect:

```bash
#!/bin/bash

mkdir /tmp/my-directory

echo "Directory created."
```

The script prints the success message even if `mkdir` fails.

Better:

```bash
#!/bin/bash

if mkdir /tmp/my-directory
then
    echo "Directory created."
else
    echo "ERROR: Unable to create directory."
    exit 1
fi
```

Note: This command fails if the directory already exists. That may be expected or unexpected depending on the script's requirements.

## Mistake 2: Using `$?` Too Late

Incorrect:

```bash
ls /invalid-directory

echo "Command completed."

echo "$?"
```

The final `$?` refers to the `echo` command.

Correct:

```bash
ls /invalid-directory

status=$?

echo "Command status: $status"
```

## Mistake 3: Assuming set -e Handles Every Failure

`set -e` has exceptions.

Use explicit checks for important commands:

```bash
if important_command
then
    echo "Operation successful."
else
    echo "Operation failed."
    exit 1
fi
```

## Mistake 4: Ignoring Pipeline Failures

Without `pipefail`, an earlier command in a pipeline may fail without making the pipeline appear unsuccessful.

Use:

```bash
set -o pipefail
```

when you want pipeline failures to be reflected in the pipeline status.

## Mistake 5: Using exit Inside Every Function

Using `exit` inside a reusable function can terminate the entire script unexpectedly.

Prefer:

```bash
check_file() {
    if [ -f "$1" ]
    then
        return 0
    else
        return 1
    fi
}
```

Then let the calling code decide what to do.

## Mistake 6: Hiding Errors Without Checking Status

Example:

```bash
some_command > /dev/null 2>&1
```

This hides the command's output.

It does not guarantee success.

Check the exit status or use an `if` statement.

## Mistake 7: Printing Sensitive Information During Debugging

Avoid:

```bash
echo "$AWS_SECRET_ACCESS_KEY"
```

Debug output may be stored in logs or terminal history.

Never print credentials, private keys, access tokens, or passwords into logs.

---

# 19. Useful Error Handling and Debugging Commands

| Command / Syntax | Purpose |
|---|---|
| `$?` | Gets the previous command's exit status. |
| `exit 0` | Terminates the script successfully. |
| `exit 1` | Terminates the script with a failure status. |
| `return 0` | Returns success from a function. |
| `return 1` | Returns failure from a function. |
| `set -e` | Exits on certain unhandled command failures. |
| `set -u` | Treats unset variables as errors when expanded. |
| `set -o pipefail` | Makes failures in pipelines visible. |
| `set -x` | Enables command tracing. |
| `set +x` | Disables command tracing. |
| `bash -n script.sh` | Checks Bash syntax without executing the script. |
| `bash -x script.sh` | Runs the script with command tracing. |
| `command -v command_name` | Checks whether a command is available. |
| `trap` | Handles shell events and signals. |
| `2> error.log` | Redirects standard error to a file. |
| `2>> error.log` | Appends standard error to a file. |
| `> /dev/null 2>&1` | Hides standard output and standard error. |

---

# 20. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Check Exit Codes

Write a script that:

- Executes `echo "Hello Linux"`.
- Stores its exit status in a variable.
- Displays the exit status.

Expected output:

```text
Hello Linux
Exit code: 0
```

## Exercise 2: Check Whether a Directory Exists

Write a script that checks:

```text
/etc
```

Requirements:

- Use `if`.
- Use the `-d` test.
- Display whether the directory exists.

Also test a directory that does not exist.

## Exercise 3: Check Whether a Command Exists

Write a script that checks these commands:

```text
curl
docker
git
```

Requirements:

- Use `command -v`.
- Display whether each command is available.
- Do not install missing commands.

## Exercise 4: Use exit

Create a script that checks whether this file exists:

```text
/etc/passwd
```

Requirements:

- If the file exists, print a success message.
- If the file does not exist, print an error.
- Exit with status `1` on failure.

## Exercise 5: Use return

Create a function named `check_file`.

Requirements:

- Accept a file path.
- Return `0` when the file exists.
- Return `1` when the file does not exist.
- Call the function using an `if` statement.

## Exercise 6: Use set -e

Create a script that:

- Enables `set -e`.
- Executes a successful command.
- Executes `ls /invalid-directory`.
- Prints a message after the failed command.

Observe whether the final message executes.

## Exercise 7: Use set -u

Create a script that:

- Enables `set -u`.
- Defines a variable named `ENVIRONMENT`.
- Displays the variable.
- Tries to display an unset variable.

Observe the result.

Then correct it using:

```bash
${VARIABLE:-default}
```

## Exercise 8: Use pipefail

Create a script:

```bash
#!/bin/bash

set -o pipefail

false | true

echo "Exit code: $?"
```

Run it and explain why the pipeline returns a non-zero status.

## Exercise 9: Debug a Script

Create:

```bash
#!/bin/bash

name="Alex"

echo "Hello $name"
```

Requirements:

- Check syntax with `bash -n`.
- Run with `bash -x`.
- Identify the assignment and `echo` command in debug output.

## Exercise 10: Use trap for Cleanup

Create a script that:

- Creates a temporary file using `mktemp`.
- Stores the file path.
- Defines a cleanup function.
- Registers the function using `trap ... EXIT`.
- Writes some sample data into the temporary file.
- Displays the file path.
- Exits normally and verifies that the temporary file has been removed.

Only remove the temporary file created by your script.

## Exercise 11: Create a Logging Function

Create a function named `log_error`.

Requirements:

- Accept an error message.
- Add a timestamp.
- Display the message in the terminal using standard error.
- Append the message to `/tmp/errors.log`.

Do not include passwords or other secrets in the log.

## Exercise 12: Build a Small DevOps Validation Script

Create a Bash script that:

- Checks whether `curl` is available.
- Checks whether `/etc/passwd` exists.
- Checks an HTTP health endpoint.
- Uses `if` statements for error handling.
- Displays clear success and failure messages.
- Returns a non-zero exit status when a required check fails.

Use this example endpoint:

```text
http://127.0.0.1:8000/health
```

Do not restart any service or application.

---

# 21. Bash Error Handling and Debugging Interview Questions

### 1. What is error handling in Bash?

Error handling means identifying command failures and deciding how the script should respond.

### 2. What is an exit code?

An exit code is a number returned by a command after execution. Zero conventionally means success, and non-zero indicates failure or another command-specific result.

### 3. What does `$?` represent?

It contains the exit status of the most recently executed command.

### 4. What is the purpose of exit?

It terminates the current script or shell and can provide an exit status.

### 5. What is the difference between exit and return?

`exit` terminates the script or shell.

`return` exits a function or sourced script and returns control to the caller.

### 6. What does set -e do?

It tells Bash to exit when certain unhandled commands fail. It has exceptions and should not replace explicit error checks.

### 7. What does set -u do?

It treats an unset variable as an error when the variable is expanded.

### 8. What does set -o pipefail do?

It makes a pipeline return a non-zero status when a command in that pipeline fails.

### 9. What is Bash strict mode?

A common strict-mode pattern is:

```bash
set -Eeuo pipefail
```

It enables several useful error-handling behaviors.

### 10. What is trap in Bash?

`trap` allows a script to respond to signals and shell events such as `EXIT`, `INT`, and `ERR`.

### 11. What is the purpose of trap EXIT?

It executes a registered command or function when the shell exits.

It is commonly used for cleanup.

### 12. How do you handle CTRL + C in Bash?

Use an `INT` trap.

```bash
trap 'echo "Interrupted"; exit 130' INT
```

### 13. How do you check Bash script syntax?

```bash
bash -n script.sh
```

### 14. How do you debug a Bash script?

```bash
bash -x script.sh
```

This displays the commands as Bash executes them.

### 15. What is the purpose of set -x?

It enables command execution tracing.

### 16. How do you disable debugging?

```bash
set +x
```

### 17. What is the difference between standard output and standard error?

Standard output displays normal command output.

Standard error displays error messages.

### 18. How do you redirect standard error to a file?

```bash
command 2> error.log
```

### 19. What does command -v do?

It checks whether a command can be found by the shell.

### 20. Why should we check command exit statuses?

Checking exit statuses helps prevent scripts from reporting success when important operations have failed.

---

# 22. Important Points to Remember

- Exit code `0` conventionally means success.
- A non-zero exit code usually indicates failure or another command-specific condition.
- `$?` stores the previous command's exit status.
- Capture `$?` immediately when you need it.
- Use `if` statements to check important operations.
- Use `exit` to terminate a script.
- Use `return` to exit a function.
- `set -e` helps catch certain unhandled failures.
- `set -u` helps detect unset variables.
- `set -o pipefail` helps detect failures in pipelines.
- Strict mode is useful, but it does not replace explicit error handling.
- Use `trap` for cleanup and signal handling.
- Use `bash -n` to check syntax.
- Use `bash -x` to debug execution.
- Send error messages to standard error when appropriate.
- Use logging to record important events.
- Never expose credentials or secrets in debug output.
- Always test scripts before using them in production.

---

## Next Topic

**Bash File Handling and Text Processing**

You will learn:

- Reading and writing files.
- Creating and appending file content.
- Processing files line by line.
- Searching text with `grep`.
- Extracting fields with `cut`.
- Processing text with `awk`.
- Editing text with `sed`.
- Sorting and removing duplicate lines.
- Counting lines, words, and characters.
- Practical DevOps log analysis examples.
