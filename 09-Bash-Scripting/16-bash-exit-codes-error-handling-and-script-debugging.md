
# Bash Exit Codes, Error Handling, and Script Debugging

## 1. Introduction

When we execute a Linux command, the command finishes with an exit status.

An exit status tells us whether the command completed successfully or encountered a problem.

For example:

```bash
ls /etc
```

If the command succeeds, it normally returns exit status `0`.

Now try:

```bash
ls /directory-that-does-not-exist
```

This command fails and returns a non-zero exit status.

Exit codes are important in Bash scripting because scripts often execute multiple commands.

Without error handling, a script may continue running even when an important command fails.

In DevOps automation, this can cause problems such as:

- Deployment continuing after a failed build.
- Docker commands running after an image build fails.
- Backup scripts reporting success when the backup failed.
- Health checks not detecting application failures.
- Infrastructure automation continuing with incomplete results.

---

## 2. Understanding Linux Exit Codes

Every command returns an exit status when it finishes.

The conventional meaning is:

| Exit Status | Meaning |
|---|---|
| `0` | Success |
| Non-zero | Failure or a special condition |

There is no single universal meaning for every non-zero exit status. Each command may define its own meanings.

### Example 1: Successful command

```bash
mkdir test-directory
```

Check the exit status:

```bash
echo $?
```

Output:

```text
0
```

Explanation:

- `mkdir` creates the directory.
- The command succeeds.
- Exit status is `0`.

### Example 2: Failed command

```bash
mkdir /root/test-directory
```

When running as a normal user without permission, this command will usually fail.

Check:

```bash
echo $?
```

You should get a non-zero status.

The exact value depends on the command and the failure.

### Important: Check `$?` immediately

`$?` stores the exit status of the most recently executed command.

Example:

```bash
ls /etc

echo $?
```

This displays the exit status of `ls`.

But:

```bash
ls /etc

date

echo $?
```

Now `$?` displays the exit status of `date`, not `ls`.

Always check `$?` immediately after the command whose result you want to inspect.

---

## 3. Common Exit Codes

Some exit codes are commonly used by shell scripts and Linux commands.

| Exit Code | Common Meaning |
|---:|---|
| `0` | Success |
| `1` | General error or false condition |
| `2` | Commonly used for incorrect command usage or invalid arguments |
| `126` | Command was found but could not be executed |
| `127` | Command was not found |
| `128` | Often used as a base for signal-related exit statuses |
| `128 + N` | Common convention for termination by signal number `N` |
| `130` | Commonly indicates termination by SIGINT |
| `143` | Commonly indicates termination by SIGTERM |

These are conventions, not guaranteed meanings for every program.

### Example: Command not found

```bash
unknown-command
```

Check:

```bash
echo $?
```

A Bash shell normally returns:

```text
127
```

### Example: Command found but not executable

A command may exist but lack execution permission.

Example:

```bash
./script-without-execute-permission.sh
```

If the file exists but cannot be executed, the shell commonly returns:

```text
126
```

You can still run a Bash script using:

```bash
bash script-without-execute-permission.sh
```

This does not require the script itself to have execute permission, although it must be readable.

---

## 4. Using `if` to Handle Command Failures

Bash provides `if` statements to check whether a command succeeds or fails.

Example:

```bash
if mkdir test-directory; then
    echo "Directory created successfully"
else
    echo "Directory creation failed"
fi
```

Explanation:

- If `mkdir` returns status `0`, the `then` block runs.
- If it returns a non-zero status, the `else` block runs.

### Example: Check whether a command exists

```bash
if command -v docker > /dev/null 2>&1; then
    echo "Docker is installed"
else
    echo "Docker command is not available"
fi
```

Explanation:

- `command -v docker` checks whether the Docker command is available.
- `> /dev/null` discards normal output.
- `2>&1` discards error output as well.
- `if` checks the command's exit status.

Important:

This only checks whether the command can be found. It does not prove that the Docker daemon is running or that the user can access it.

### Example: Check whether a file exists

```bash
if [[ -f "sample.txt" ]]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

The `-f` condition checks whether the path refers to a regular file.

---

## 5. Handling Errors with `&&` and `||`

Bash provides two operators that help control command execution.

### 5.1 AND operator: `&&`

The second command runs only when the first command succeeds.

Syntax:

```bash
command1 && command2
```

Example:

```bash
mkdir test-directory && echo "Directory created"
```

If `mkdir` succeeds, the message is displayed.

If `mkdir` fails, the message is not displayed.

### 5.2 OR operator: `||`

The second command runs only when the first command fails.

Syntax:

```bash
command1 || command2
```

Example:

```bash
mkdir test-directory || echo "Directory creation failed"
```

If `mkdir` fails, the error message is displayed.

### 5.3 Combining both operators

Example:

```bash
mkdir test-directory && echo "Success" || echo "Failure"
```

This may appear to mean:

- Print Success if the directory is created.
- Otherwise print Failure.

However, there is an important detail.

If `mkdir` succeeds but `echo "Success"` fails, the `||` command may also execute.

For important automation logic, prefer an `if` statement because it is easier to understand:

```bash
if mkdir test-directory; then
    echo "Directory created"
else
    echo "Directory creation failed"
fi
```

### Summary

| Operator | Meaning |
|---|---|
| `&&` | Run the next command if the previous command succeeds |
| `||` | Run the next command if the previous command fails |
| `;` | Run the next command regardless of the previous command's status |

---

## 6. Using `exit` in Bash Scripts

The `exit` command terminates the running script and returns an exit status.

Syntax:

```bash
exit STATUS
```

### Example 1: Exit successfully

```bash
#!/bin/bash

echo "Script completed successfully"

exit 0
```

### Example 2: Exit with failure

```bash
#!/bin/bash

echo "Something went wrong"

exit 1
```

### Example 3: Stop when a required file is missing

```bash
#!/bin/bash

if [[ ! -f "config.txt" ]]; then
    echo "ERROR: config.txt not found" >&2
    exit 1
fi

echo "Configuration file found"
```

Explanation:

- `-f` checks whether the file exists and is a regular file.
- `!` reverses the condition.
- If the file is missing, the script prints an error.
- `exit 1` stops the entire script.

### Important

Use meaningful exit statuses.

For example:

```bash
exit 0
```

means success by convention.

```bash
exit 1
```

means a general failure.

A script can use other non-zero values to identify different failure types, as long as the meanings are documented.

---

## 7. The `set` Command in Bash

Bash provides options that help scripts detect errors and handle unexpected conditions.

Three important options are:

- `set -e`
- `set -u`
- `set -o pipefail`

These options are frequently used in automation scripts.

### 7.1 `set -e`

This option is commonly called `errexit`.

It tells Bash to exit when a command fails in certain execution contexts.

Example:

```bash
#!/bin/bash

set -e

echo "Step 1: Starting"

mkdir test-directory

echo "Step 2: Directory created"

cat missing-file.txt

echo "Step 3: Script completed"
```

Execution:

```bash
bash script.sh
```

If `cat missing-file.txt` fails, the script normally stops before displaying:

```text
Step 3: Script completed
```

Without `set -e`, the script would normally continue to the next command.

### Important limitation of `set -e`

`set -e` does not stop after every possible failure.

For example:

```bash
#!/bin/bash

set -e

if grep -q "Linux" missing-file.txt; then
    echo "Match found"
else
    echo "No match or file could not be read"
fi

echo "Script continuing"
```

The failure of `grep` occurs as the condition of an `if` statement.

Bash does not automatically exit because of that failure.

This behavior is intentional: commands used as conditions are expected to return both success and failure statuses.

**Best practice:** Do not depend on `set -e` alone for important error handling. Explicitly check critical commands.

### 7.2 `set -u`

This option is commonly called `nounset`.

It treats references to unset variables as errors.

Example:

```bash
#!/bin/bash

set -u

echo "Username: $username"
```

If `username` has not been defined, Bash reports an unbound variable error and exits.

Correct:

```bash
#!/bin/bash

set -u

username="Salman"

echo "Username: $username"
```

### Safe use of optional variables

You can provide a default value when a variable is unset:

```bash
#!/bin/bash

set -u

environment="${ENVIRONMENT:-development}"

echo "Environment: $environment"
```

Explanation:

- If `ENVIRONMENT` is set and non-empty, its value is used.
- Otherwise, `development` is used.

### 7.3 `set -o pipefail`

This option helps detect failures in pipelines.

Without it, a pipeline normally returns the exit status of its last command.

Example:

```bash
false | true

echo $?
```

Output:

```text
0
```

The first command failed, but the final command succeeded.

Now enable `pipefail`:

```bash
set -o pipefail

false | true

echo $?
```

Output:

```text
1
```

Now the pipeline reports a non-zero status because an earlier command failed.

With `pipefail`, the pipeline returns the status of the rightmost command that failed, or zero if all commands succeed.

### 7.4 Combining the three options

A commonly used Bash script setup is:

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Script started"
```

This enables:

- `-e`: Exit on certain command failures.
- `-u`: Treat unset variables as errors.
- `-o pipefail`: Detect failures inside pipelines.

This is a useful starting point, but it does not replace explicit validation and error handling.

---

## 8. Understanding `set -euo pipefail`

Let's see a practical example.

```bash
#!/usr/bin/env bash

set -euo pipefail

environment="production"

echo "Environment: $environment"

mkdir -p /tmp/bash-error-demo

echo "Directory created"

cat /tmp/bash-error-demo/missing-file.txt

echo "This line may not execute"
```

Explanation:

1. `set -euo pipefail` enables three error-handling options.
2. `environment` is defined before it is used.
3. `mkdir -p` creates the practice directory if needed.
4. `cat` fails because the file does not exist.
5. Because of `set -e`, the script normally stops.
6. The last message is not displayed.

The directory is under `/tmp` because this is a practice example.

### Check enabled options

```bash
set -o
```

This displays Bash shell options and their current states.

For example, you can check whether `errexit`, `nounset`, and `pipefail` are enabled.

---

## 9. Using `trap` for Error Handling and Cleanup

The `trap` command lets a script execute a command when a particular shell event or signal occurs.

It is useful for:

- Cleaning temporary files.
- Printing error messages.
- Recording failures.
- Performing cleanup when a script exits.
- Handling interrupts.

Syntax:

```bash
trap 'commands' SIGNAL_OR_EVENT
```

### 9.1 Using `trap EXIT`

`EXIT` is a Bash trap condition that runs when the shell exits.

Example:

```bash
#!/usr/bin/env bash

cleanup() {
    echo "Cleaning up..."
}

trap cleanup EXIT

echo "Script started"
echo "Performing work"
```

When the script exits, the `cleanup` function is called.

### 9.2 Cleanup temporary files

Example:

```bash
#!/usr/bin/env bash

TEMP_FILE="/tmp/bash-practice-temp.txt"

cleanup() {
    rm -f -- "$TEMP_FILE"
    echo "Temporary file cleanup completed"
}

trap cleanup EXIT

echo "Temporary data" > "$TEMP_FILE"

echo "Temporary file created"
```

Explanation:

- `TEMP_FILE` stores the temporary file path.
- `trap cleanup EXIT` registers the cleanup function.
- When the script exits, `cleanup` runs.
- `rm -f` removes the specified file if it exists.

This example uses a specifically named practice file in `/tmp`. Do not change the path to an important file.

### 9.3 Using `trap INT`

`INT` represents the interrupt signal, commonly generated by pressing `Ctrl+C`.

Example:

```bash
#!/usr/bin/env bash

handle_interrupt() {
    echo
    echo "Script interrupted by user"
    exit 130
}

trap handle_interrupt INT

echo "Script is running. Press Ctrl+C to stop."

while true; do
    sleep 2
    echo "Working..."
done
```

When you press `Ctrl+C`, the trap function runs.

The script exits with status `130`, a common convention for interruption by SIGINT.

### 9.4 Using `trap TERM`

`TERM` represents the termination signal.

Example:

```bash
#!/usr/bin/env bash

handle_termination() {
    echo "Termination signal received"
    exit 143
}

trap handle_termination TERM

while true; do
    sleep 2
    echo "Working..."
done
```

A process may receive SIGTERM when another process requests that it terminate gracefully.

Important:

A process cannot catch or ignore SIGKILL. Cleanup traps cannot run when a process is forcibly killed with SIGKILL.

---

## 10. Using `trap ERR` for Error Reporting

Bash provides an `ERR` trap that can run when a command fails in certain contexts.

Example:

```bash
#!/usr/bin/env bash

set -E

error_handler() {
    local status=$?

    echo "An error occurred. Exit status: $status" >&2
}

trap error_handler ERR

echo "Starting script"

ls /directory-that-does-not-exist

echo "Script continuing"
```

Explanation:

- `set -E` enables inheritance of the ERR trap in functions, command substitutions, and subshell environments, subject to Bash's rules.
- `trap error_handler ERR` registers the error handler.
- `$?` inside the handler captures the status of the failed command.
- The error message goes to stderr.

### Important limitations

The ERR trap does not run after every non-zero command.

Like `set -e`, it has exceptions for commands used in conditions, parts of `&&` and `||` lists, and other contexts.

Do not treat `ERR` as a replacement for checking command results explicitly.

For important operations, use `if`, `||`, or another clear status check.

---

## 11. Debugging Bash Scripts

Debugging means finding and fixing problems in a script.

Bash provides useful debugging options.

### 11.1 Using `bash -x`

The `-x` option displays commands as Bash executes them.

Create a file named `debug.sh`:

```bash
#!/bin/bash

name="Linux"

echo "Starting script"

echo "Learning $name"

echo "Script completed"
```

Run:

```bash
bash -x debug.sh
```

Bash displays:

- Commands being executed.
- Variable expansions.
- Command execution order.
- Normal script output.

This helps identify where a script behaves unexpectedly.

### 11.2 Enable debugging inside a script

You can also enable tracing inside the script:

```bash
#!/bin/bash

set -x

name="Linux"

echo "Learning $name"

set +x

echo "Debugging disabled"
```

Explanation:

- `set -x` enables command tracing.
- `set +x` disables command tracing.

### 11.3 Using `bash -n`

The `-n` option checks Bash syntax without executing the script.

Example:

```bash
bash -n debug.sh
```

If there is a syntax error, Bash reports it.

If there is no syntax error, the command normally produces no output.

This is useful before running a script.

### 11.4 Using `bash -v`

The `-v` option displays script input lines as Bash reads them.

Example:

```bash
bash -v debug.sh
```

Difference:

| Option | Purpose |
|---|---|
| `bash -n script.sh` | Check syntax without executing |
| `bash -x script.sh` | Trace commands during execution |
| `bash -v script.sh` | Display input lines as Bash reads them |

### 11.5 Use `PS4` to improve debugging output

By default, Bash uses `+` as the trace prefix when `set -x` is enabled.

You can customize it.

Example:

```bash
#!/usr/bin/env bash

PS4='+ ${BASH_SOURCE}:${LINENO}: '

set -x

echo "Starting script"

hostname

echo "Script completed"
```

The trace output includes the source file and line number.

This is useful when debugging longer scripts.

---

## 12. Common Debugging Techniques

### Technique 1: Print variable values

If a script is not behaving as expected, display important variables.

```bash
#!/bin/bash

environment="production"

echo "DEBUG: environment=$environment"
```

### Technique 2: Check command exit status

```bash
mkdir test-directory

status=$?

echo "Exit status: $status"
```

Saving the status immediately prevents a later command from changing `$?`.

### Technique 3: Validate required files

```bash
if [[ ! -f "config.txt" ]]; then
    echo "ERROR: Configuration file missing" >&2
    exit 1
fi
```

### Technique 4: Check required commands

```bash
if ! command -v docker > /dev/null 2>&1; then
    echo "ERROR: Docker command not found" >&2
    exit 1
fi
```

### Technique 5: Check script syntax

```bash
bash -n script.sh
```

### Technique 6: Trace script execution

```bash
bash -x script.sh
```

### Technique 7: Check the final pipeline status

```bash
set -o pipefail

cat missing-file.txt | grep "Linux"

echo $?
```

This helps detect a failure in an earlier pipeline command.

---

## 13. Writing a Reliable Bash Script

A reliable script should:

1. Use a clear Bash interpreter declaration.
2. Validate required inputs.
3. Check required commands.
4. Handle important command failures.
5. Use meaningful exit statuses.
6. Avoid continuing after critical failures.
7. Clean up temporary resources when needed.
8. Provide useful messages.

### Example: Basic reliable script

Create:

```text
reliable-script.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

# Handle unexpected command failures.
error_handler() {
    local status=$?

    echo "ERROR: Script failed with status $status" >&2
    exit "$status"
}

# Clean up when the script exits.
cleanup() {
    echo "Script cleanup completed"
}

trap error_handler ERR
trap cleanup EXIT

# Check required command.
if ! command -v hostname > /dev/null 2>&1; then
    echo "ERROR: hostname command is not available" >&2
    exit 1
fi

echo "Starting server information collection"

server_name=$(hostname)

echo "Server hostname: $server_name"

echo "Script completed successfully"
```

Execute:

```bash
bash reliable-script.sh
```

### Explanation

`set -Eeuo pipefail`:

- `-E` enables ERR trap inheritance in relevant contexts.
- `-e` enables errexit behavior.
- `-u` treats unset variables as errors.
- `pipefail` detects failures in pipelines.

`error_handler`:

- Captures the failing status.
- Displays an error message.
- Exits with the captured status.

`cleanup`:

- Runs when the script exits.

`trap error_handler ERR`:

- Registers the error handler.

`trap cleanup EXIT`:

- Registers the cleanup function.

`command -v hostname`:

- Checks whether the hostname command is available.

`hostname`:

- Displays the server hostname.

### Important limitations

This is a starting template, not a guarantee that every error will be caught.

- `set -e` and `ERR` have exceptions.
- An `if` condition can handle non-zero statuses without triggering `errexit`.
- The cleanup trap also runs after successful completion.
- If cleanup commands can fail, handle those failures deliberately.
- Avoid printing secrets or sensitive environment variables in debug output.

For critical operations, explicitly check command results rather than relying only on shell options.

---

## 14. Practical DevOps Example: Application Health Check

Let's create a script that checks whether an application responds to an HTTP health endpoint.

This example assumes the application exposes:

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

URL="http://127.0.0.1:8000/health"

check_curl() {
    if ! command -v curl > /dev/null 2>&1; then
        echo "ERROR: curl is not installed" >&2
        return 1
    fi
}

check_application() {
    local response

    if response=$(curl -fsS --max-time 5 "$URL"); then
        echo "Application health check successful"
        echo "Response: $response"
        return 0
    else
        local status=$?

        echo "ERROR: Application health check failed" >&2
        return "$status"
    fi
}

echo "Starting application health check"

check_curl
check_application

echo "Health check completed"
```

Execute:

```bash
bash application-health.sh
```

### Explanation

`URL`:

- Stores the application health endpoint.

`check_curl`:

- Checks whether the curl command is available.
- Returns failure if curl is missing.

`check_application`:

- Sends an HTTP request to the health endpoint.
- `-f` treats HTTP error responses as failures.
- `-s` suppresses the progress meter.
- `-S` displays an error when a request fails.
- `--max-time 5` limits the total request time to five seconds.
- Captures the response when the request succeeds.
- Returns a non-zero status when the request fails.

### Important

This script verifies whether the health endpoint responds successfully.

It does not prove that every application dependency is working correctly. The meaning of a healthy response depends on how the application implements its health endpoint.

---

## 15. Practical DevOps Example: Validate Required Commands

Before deploying an application, a script may need commands such as Docker, Git, and curl.

Create:

```text
check-dependencies.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

check_command() {
    local command_name="$1"

    if command -v "$command_name" > /dev/null 2>&1; then
        echo "[PASS] $command_name is available"
    else
        echo "[FAIL] $command_name is missing" >&2
        return 1
    fi
}

echo "Checking required commands"

check_command "docker"
check_command "git"
check_command "curl"

echo "All required commands are available"
```

Execute:

```bash
bash check-dependencies.sh
```

If a required command is missing, the script stops because of `set -e`.

### Important

This validates command availability only.

It does not check:

- Whether the Docker daemon is running.
- Whether the current user has permission to access Docker.
- Whether Git can connect to a remote repository.
- Whether curl can reach a particular endpoint.

Those checks require separate tests.

---

## 16. Common Mistakes in Error Handling

### Mistake 1: Checking `$?` too late

Incorrect:

```bash
ls /etc

date

echo $?
```

This prints the status of `date`, not `ls`.

Correct:

```bash
ls /etc

status=$?

echo "Exit status: $status"
```

### Mistake 2: Assuming every non-zero status means the same thing

Different commands use non-zero statuses for different reasons.

Read the command's documentation when the exact meaning matters.

### Mistake 3: Relying only on `set -e`

`set -e` has exceptions.

Use explicit checks for critical operations:

```bash
if ! cp source.txt destination.txt; then
    echo "Copy failed" >&2
    exit 1
fi
```

### Mistake 4: Forgetting `pipefail`

Without `pipefail`, an earlier pipeline command can fail while the final command succeeds.

Use:

```bash
set -o pipefail
```

when pipeline failures must be detected.

### Mistake 5: Using `exit` inside a reusable function unnecessarily

If a function uses `exit`, it terminates the entire script.

Prefer:

```bash
check_file() {
    if [[ -f "$1" ]]; then
        return 0
    fi

    return 1
}
```

Then let the caller decide what to do.

### Mistake 6: Ignoring stderr

A script can hide important errors if stderr is discarded.

Avoid using:

```bash
command 2> /dev/null
```

unless ignoring those errors is intentional.

### Mistake 7: Debugging without checking syntax

Before investigating runtime behavior, check for syntax errors:

```bash
bash -n script.sh
```

### Mistake 8: Leaving debug tracing enabled

`set -x` can expose sensitive values such as tokens or passwords.

Disable tracing when no longer needed:

```bash
set +x
```

Avoid enabling tracing around commands that handle secrets.

### Mistake 9: Assuming `trap ERR` catches every failure

ERR trap behavior has exceptions similar to `set -e`.

Use explicit error checks where reliable handling is required.

---

## 17. Hands-on Lab

Complete these exercises in your Ubuntu environment.

### Step 1: Create a practice directory

```bash
mkdir -p ~/bash-error-handling-lab

cd ~/bash-error-handling-lab
```

### Step 2: Practice successful exit status

```bash
mkdir success-directory

echo $?
```

Expected exit status:

```text
0
```

### Step 3: Practice failed exit status

```bash
ls missing-directory

echo $?
```

Expected:

- An error message.
- A non-zero exit status.

### Step 4: Practice `if` error handling

Create `check-file.sh`:

```bash
#!/usr/bin/env bash

if [[ -f "sample.txt" ]]; then
    echo "File exists"
else
    echo "File is missing"
fi
```

Execute:

```bash
bash check-file.sh
```

Create a sample file:

```bash
touch sample.txt
```

Execute again.

### Step 5: Practice `&&` and `||`

```bash
mkdir new-directory && echo "Created successfully"
```

Now try:

```bash
mkdir new-directory || echo "Directory creation failed"
```

The second command should display the failure message because the directory already exists.

### Step 6: Practice `set -e`

Create `test-errexit.sh`:

```bash
#!/usr/bin/env bash

set -e

echo "Step 1"

ls missing-file.txt

echo "Step 2"
```

Execute:

```bash
bash test-errexit.sh
```

Observe that Step 2 is not displayed.

### Step 7: Practice `set -u`

Create `test-nounset.sh`:

```bash
#!/usr/bin/env bash

set -u

echo "Username: $username"

echo "Script completed"
```

Execute:

```bash
bash test-nounset.sh
```

Observe what happens when an unset variable is referenced.

### Step 8: Practice `pipefail`

Run:

```bash
false | true

echo $?
```

Now:

```bash
set -o pipefail

false | true

echo $?
```

Compare the results.

### Step 9: Practice `trap EXIT`

Create `trap-cleanup.sh`:

```bash
#!/usr/bin/env bash

TEMP_FILE="/tmp/bash-error-handling-practice.txt"

cleanup() {
    rm -f -- "$TEMP_FILE"
    echo "Cleanup executed"
}

trap cleanup EXIT

echo "Practice data" > "$TEMP_FILE"

echo "Temporary file created"
```

Execute:

```bash
bash trap-cleanup.sh
```

Check:

```bash
ls -l /tmp/bash-error-handling-practice.txt
```

The file should no longer exist after the script exits.

### Step 10: Practice syntax checking

```bash
bash -n check-file.sh
```

### Step 11: Practice debugging

```bash
bash -x check-file.sh
```

Observe the commands Bash executes.

### Step 12: Inspect your practice files

```bash
ls -l
```

You have now practiced exit codes, error handling, Bash options, traps, and debugging.

---

## 18. Interview Questions and Answers

### Q1. What is an exit code in Linux?

An exit code is a numeric status returned by a command after execution.

By convention, `0` indicates success and a non-zero status indicates failure or another condition.

### Q2. What is `$?`?

`$?` contains the exit status of the most recently executed command.

### Q3. What does exit code `0` mean?

It indicates successful completion by convention.

### Q4. What does exit code `127` commonly mean?

The command could not be found by the shell.

### Q5. What is the purpose of `exit`?

It terminates the script or shell and returns an exit status.

### Q6. What is the difference between `return` and `exit`?

`return` ends a function.

`exit` terminates the running script or shell.

### Q7. What does `set -e` do?

It enables errexit behavior. Bash exits after certain command failures.

It has exceptions, so critical commands should still be checked explicitly.

### Q8. What does `set -u` do?

It treats references to unset variables as errors.

### Q9. What does `set -o pipefail` do?

It makes a pipeline return a non-zero status when a command within the pipeline fails.

### Q10. What does `set -euo pipefail` do?

It enables:

- `-e`: Errexit behavior.
- `-u`: Detect unset variables.
- `-o pipefail`: Detect failures in pipelines.

### Q11. What is the purpose of `trap`?

`trap` runs specified commands when a shell event or signal occurs.

It is useful for cleanup, handling interrupts, and reporting errors.

### Q12. What is `trap EXIT`?

It registers commands to run when the shell exits.

### Q13. What is `trap INT`?

It registers a handler for the interrupt signal, commonly generated by Ctrl+C.

### Q14. What is the purpose of `trap ERR`?

It registers a handler for command failures in contexts where Bash triggers the ERR trap.

It does not catch every possible failure.

### Q15. What is the difference between `bash -n` and `bash -x`?

`bash -n` checks syntax without executing the script.

`bash -x` traces commands while executing the script.

### Q16. What is `bash -v`?

It displays script input lines as Bash reads them.

### Q17. Why is error handling important in DevOps?

It prevents automation from silently continuing after important failures.

It helps make builds, deployments, backups, and health checks more reliable.

### Q18. Why should you not rely only on `set -e`?

Because it has exceptions in conditions, command lists, and other shell contexts.

Explicit error checks are safer for critical operations.

---

## 19. Important Commands and Concepts Summary

| Command / Concept | Purpose |
|---|---|
| `echo $?` | Display the previous command's exit status |
| `exit 0` | Exit successfully |
| `exit 1` | Exit with a general failure status |
| `return 0` | Return success from a function |
| `return 1` | Return failure from a function |
| `if command; then` | Check command success |
| `command1 && command2` | Run the second command after success |
| `command1 || command2` | Run the second command after failure |
| `set -e` | Enable errexit behavior |
| `set -u` | Treat unset variables as errors |
| `set -o pipefail` | Detect failures in pipelines |
| `set -euo pipefail` | Enable all three options |
| `trap cleanup EXIT` | Run cleanup when the shell exits |
| `trap handler INT` | Handle interrupt signal |
| `trap handler TERM` | Handle termination signal |
| `trap handler ERR` | Handle errors in applicable contexts |
| `bash -n script.sh` | Check script syntax |
| `bash -x script.sh` | Trace commands during execution |
| `bash -v script.sh` | Display input lines as Bash reads them |
| `set -x` | Enable debugging trace |
| `set +x` | Disable debugging trace |

---

## 20. Key Takeaways

1. Every command returns an exit status.
2. Exit status `0` conventionally means success.
3. Non-zero exit statuses indicate failure or another condition.
4. Use `$?` to check the previous command's status.
5. Use `if` to handle command success and failure.
6. Use `exit` to terminate a script with a meaningful status.
7. Use `set -e` to detect certain command failures.
8. Use `set -u` to detect unset variable references.
9. Use `set -o pipefail` to detect pipeline failures.
10. Use `trap` for cleanup and signal handling.
11. Use `bash -n` to check syntax.
12. Use `bash -x` to debug script execution.
13. Do not rely only on `set -e` or `trap ERR` for critical error handling.

**Reliable error handling is essential for production-quality Bash scripts and DevOps automation.**

---

## 21. Next Topic

**Bash Arrays and Associative Arrays**

In the next document, we will learn:

- What arrays are in Bash.
- Creating indexed arrays.
- Accessing array elements.
- Adding and removing elements.
- Looping through arrays.
- Array length and indexes.
- Associative arrays.
- Practical DevOps examples using arrays.
