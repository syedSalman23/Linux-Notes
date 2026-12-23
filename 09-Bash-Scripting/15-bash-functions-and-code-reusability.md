
# Bash Functions and Code Reusability

## 1. Introduction to Bash Functions

A function is a named block of commands that performs a particular task.

For example, imagine that you need to display server information several times in a script.

Without functions, you might repeat these commands:

```bash
hostname
uptime
free -h
df -h
```

Instead, you can create a function:

```bash
show_server_info() {
    hostname
    uptime
    free -h
    df -h
}
```

Now you can execute all these commands by calling:

```bash
show_server_info
```

### Why are functions useful?

Functions help you:

- Avoid repeating commands.
- Organize large Bash scripts.
- Make scripts easier to understand.
- Reuse code in different scripts.
- Simplify troubleshooting and maintenance.
- Build modular DevOps automation.

---

## 2. Creating a Bash Function

There are two common ways to define a Bash function.

### Method 1: Recommended syntax

```bash
function_name() {
    commands
}
```

Example:

```bash
hello() {
    echo "Hello, Linux!"
}
```

Call the function:

```bash
hello
```

Output:

```text
Hello, Linux!
```

### Method 2: Using the `function` keyword

```bash
function hello {
    echo "Hello, Linux!"
}
```

Call it:

```bash
hello
```

Both forms work in Bash.

For these notes, we will mainly use the first form because it is familiar across many shell scripting examples.

### Important

Defining a function does not execute its commands.

The function runs only when you call it.

Example:

```bash
hello() {
    echo "Function executed"
}

echo "Before function call"

hello

echo "After function call"
```

Output:

```text
Before function call
Function executed
After function call
```

---

## 3. Creating and Calling Multiple Functions

A Bash script can contain multiple functions.

Example:

```bash
#!/bin/bash

show_date() {
    echo "Current date:"
    date
}

show_hostname() {
    echo "Server hostname:"
    hostname
}

show_memory() {
    echo "Memory information:"
    free -h
}

show_date
show_hostname
show_memory
```

Execution:

```bash
bash system-info.sh
```

Explanation:

- `show_date` displays the current date.
- `show_hostname` displays the server hostname.
- `show_memory` displays memory information.
- Each function can be called independently.

This approach makes the script easier to organize.

---

## 4. Passing Arguments to Functions

Functions can receive arguments just like Bash scripts.

Inside a function, arguments are accessed using positional parameters.

| Variable | Meaning |
|---|---|
| `$1` | First argument |
| `$2` | Second argument |
| `$3` | Third argument |
| `$#` | Number of arguments |
| `$@` | All arguments as separate parameters |
| `$*` | All arguments combined into one string when quoted |

### Example 1: Function with one argument

```bash
greet() {
    echo "Hello, $1"
}

greet "Salman"
```

Output:

```text
Hello, Salman
```

Explanation:

- `greet` is the function name.
- `"Salman"` is the argument.
- `$1` receives the first argument.

### Example 2: Function with multiple arguments

```bash
show_details() {
    echo "Name: $1"
    echo "Role: $2"
    echo "Location: $3"
}

show_details "Salman" "DevOps Engineer" "India"
```

Output:

```text
Name: Salman
Role: DevOps Engineer
Location: India
```

### Example 3: Count function arguments

```bash
show_arguments() {
    echo "Total arguments: $#"
    echo "First argument: $1"
    echo "Second argument: $2"
}

show_arguments "Linux" "Docker"
```

Output:

```text
Total arguments: 2
First argument: Linux
Second argument: Docker
```

### Important

Function arguments are separate from the script's original positional parameters.

Inside a function:

- `$1` refers to the function's first argument.
- `$2` refers to the function's second argument.
- `$#` refers to the number of arguments passed to the function.
- `$0` still refers to the script name when running a script.

---

## 5. Using `$@` and `$*` in Functions

Both `$@` and `$*` represent all arguments, but their quoted forms behave differently.

### 5.1 Using `"$@"`

When quoted, `"$@"` preserves each argument as a separate item.

Example:

```bash
show_all() {
    for item in "$@"; do
        echo "$item"
    done
}

show_all "Linux" "Docker" "AWS Cloud"
```

Output:

```text
Linux
Docker
AWS Cloud
```

Notice that `"AWS Cloud"` remains one argument.

### 5.2 Using `"$*"`

When quoted, `"$*"` combines all arguments into one string, separated by the first character of `IFS` (normally a space).

Example:

```bash
show_all() {
    echo "$*"
}

show_all "Linux" "Docker" "AWS Cloud"
```

Output:

```text
Linux Docker AWS Cloud
```

### Difference

| Expression | Behavior when quoted |
|---|---|
| `"$@"` | Preserves each argument separately |
| `"$*"` | Combines all arguments into one string |

**Best practice:** Use `"$@"` when passing arguments to another command or function because it preserves argument boundaries.

---

## 6. Using `shift` in Functions

The `shift` command removes positional parameters from the beginning of the current positional-parameter list.

This is useful when processing multiple arguments one by one.

Example:

```bash
show_arguments() {
    echo "First argument: $1"

    shift

    echo "Remaining arguments: $@"
}

show_arguments "Linux" "Docker" "AWS"
```

Output:

```text
First argument: Linux
Remaining arguments: Docker AWS
```

Explanation:

1. Initially, `$1` is `Linux`.
2. `shift` removes the first positional parameter.
3. The remaining arguments move one position to the left.
4. `$1` now refers to `Docker`.

### Practical example

```bash
process_arguments() {
    while [[ $# -gt 0 ]]; do
        echo "Processing: $1"
        shift
    done
}

process_arguments "Linux" "Docker" "Kubernetes"
```

Output:

```text
Processing: Linux
Processing: Docker
Processing: Kubernetes
```

---

## 7. Local and Global Variables

Bash variables can have different scopes.

Understanding variable scope helps prevent accidental changes to variables elsewhere in a script.

### 7.1 Global variable

A variable declared outside a function is generally available inside the function.

Example:

```bash
environment="production"

show_environment() {
    echo "Environment: $environment"
}

show_environment
```

Output:

```text
Environment: production
```

Here, `environment` is a global variable.

### 7.2 Local variable

Use `local` to create a variable whose scope is limited to a function and its nested function calls.

Example:

```bash
show_details() {
    local username="Salman"

    echo "Username: $username"
}

show_details
```

Output:

```text
Username: Salman
```

The variable `username` is local to `show_details`.

### 7.3 Global and local variables with the same name

Example:

```bash
username="Admin"

show_user() {
    local username="Developer"

    echo "Inside function: $username"
}

show_user

echo "Outside function: $username"
```

Output:

```text
Inside function: Developer
Outside function: Admin
```

Explanation:

- The global variable contains `Admin`.
- The function creates a local variable with the same name.
- Inside the function, the local variable takes precedence.
- After the function finishes, the global variable remains unchanged.

### Important

Always consider using `local` for variables that are only needed inside a function.

This reduces unexpected variable changes in large scripts.

---

## 8. Returning Values from Functions

Bash functions can communicate results in two common ways:

1. Return an exit status.
2. Print a value to stdout and capture it.

These are different concepts.

### 8.1 Return an exit status

The `return` command sets a function's exit status.

Example:

```bash
check_status() {
    return 0
}

check_status

echo $?
```

Output:

```text
0
```

Common exit statuses:

| Exit status | Meaning |
|---:|---|
| `0` | Success |
| `1` | General failure |
| `2` | Commonly used for invalid usage or arguments |

By convention, `0` indicates success and a non-zero status indicates failure.

### 8.2 Return a failure status

```bash
check_file() {
    if [[ -f "$1" ]]; then
        echo "File exists"
        return 0
    else
        echo "File does not exist"
        return 1
    fi
}

check_file "sample.txt"

echo "Exit status: $?"
```

The function checks whether the supplied path is a regular file.

### 8.3 Use a function inside an `if` statement

Checking the function's exit status directly is often clearer:

```bash
check_file() {
    [[ -f "$1" ]]
}

if check_file "sample.txt"; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

The `[[ -f "$1" ]]` condition determines the function's exit status.

### Important: `return` does not return text

This is incorrect:

```bash
get_name() {
    return "Salman"
}
```

Bash `return` is for an integer exit status from `0` to `255`, not a text value.

To provide text, print it to stdout and capture it.

---

## 9. Returning Text Using `echo` or `printf`

A function can print a result. The calling script can capture that output using command substitution.

Example:

```bash
get_username() {
    echo "Salman"
}

username=$(get_username)

echo "Username: $username"
```

Output:

```text
Username: Salman
```

Explanation:

- `get_username` prints a value.
- `$(get_username)` captures its stdout.
- The result is stored in `username`.

### Example: Return disk usage

```bash
get_disk_usage() {
    df -h / | awk 'NR==2 {print $5}'
}

disk_usage=$(get_disk_usage)

echo "Root disk usage: $disk_usage"
```

Possible output:

```text
Root disk usage: 27%
```

The exact result depends on the system.

### Using `printf`

`printf` is often preferable for predictable formatting.

Example:

```bash
get_server_name() {
    printf '%s\n' "$(hostname)"
}

server_name=$(get_server_name)

echo "Server: $server_name"
```

### Important

When capturing function output:

- Keep the value you want to capture on stdout.
- Send informational messages to stderr if they should remain visible.
- Do not mix debug messages with the value being captured.

Example:

```bash
get_value() {
    echo "Starting calculation..." >&2
    printf '%s\n' "100"
}

result=$(get_value)

echo "Result: $result"
```

The message goes to stderr, while `100` is captured from stdout.

---

## 10. Difference Between `return` and `exit`

These commands have different purposes.

### `return`

Ends the current function and provides its exit status.

Example:

```bash
check_user() {
    if [[ "$EUID" -eq 0 ]]; then
        return 0
    fi

    return 1
}

if check_user; then
    echo "Running as root"
else
    echo "Not running as root"
fi
```

### `exit`

Terminates the entire running shell script.

Example:

```bash
check_user() {
    if [[ "$EUID" -ne 0 ]]; then
        echo "This script requires root privileges"
        exit 1
    fi
}

check_user

echo "Continuing script"
```

If the user is not root, `exit 1` terminates the script, so the final message is not displayed.

### Difference

| Command | Purpose |
|---|---|
| `return 0` | End a function successfully |
| `return 1` | End a function with failure |
| `exit 0` | End the script successfully |
| `exit 1` | End the script with failure |

**Important:** Use `return` inside functions when you want the caller to decide what happens next. Use `exit` when the entire script must stop.

---

## 11. Validating Function Arguments

A good function should check whether it received the required arguments.

Example:

```bash
check_file() {
    if [[ $# -ne 1 ]]; then
        echo "Usage: check_file <filename>" >&2
        return 2
    fi

    if [[ -f "$1" ]]; then
        echo "File exists: $1"
        return 0
    else
        echo "File not found: $1"
        return 1
    fi
}

check_file "sample.txt"

echo "Exit status: $?"
```

Explanation:

- `$# -ne 1` checks whether the function received exactly one argument.
- `>&2` sends the usage message to stderr.
- `return 2` indicates invalid function usage.
- `-f` checks whether the path is a regular file.
- `return 0` indicates success.
- `return 1` indicates the file was not found.

### Why argument validation matters

Without validation, a function may run with missing or incorrect input.

Validation makes scripts easier to troubleshoot and safer to reuse.

---

## 12. Using Functions for Error Handling

Functions can centralize error messages and exit behavior.

Example:

```bash
log_error() {
    local message="$1"

    printf 'ERROR: %s\n' "$message" >&2
}

check_command() {
    local command_name="$1"

    if ! command -v "$command_name" > /dev/null 2>&1; then
        log_error "Required command not found: $command_name"
        return 1
    fi

    echo "$command_name is available"
    return 0
}

check_command "docker"
```

Explanation:

- `log_error` prints a message to stderr.
- `check_command` checks whether a command is available.
- `command -v` checks command availability.
- `!` reverses the command's success or failure result.
- The function returns `1` when the command is missing.

This approach avoids repeating error-handling logic throughout a script.

---

## 13. Reusing Functions in Multiple Scripts

Functions can be stored in a separate file and loaded into another Bash script.

This is useful when multiple scripts need the same functionality.

### Step 1: Create a project directory

```bash
mkdir -p ~/bash-function-lab

cd ~/bash-function-lab
```

### Step 2: Create a common function file

Create:

```text
common.sh
```

Add:

```bash
#!/bin/bash

show_date() {
    date
}

show_hostname() {
    hostname
}

show_disk_usage() {
    df -h /
}
```

### Step 3: Create a main script

Create:

```text
main.sh
```

Add:

```bash
#!/bin/bash

source ./common.sh

echo "Current date:"
show_date

echo "Server hostname:"
show_hostname

echo "Root disk usage:"
show_disk_usage
```

### Step 4: Execute the main script

```bash
bash main.sh
```

The `source` command loads the contents of `common.sh` into the current shell.

This makes the functions available to `main.sh`.

### Alternative syntax

Instead of:

```bash
source ./common.sh
```

You can use:

```bash
. ./common.sh
```

Both forms work in Bash.

### Important

- `source` does not run the file in a separate process.
- It executes the file in the current shell context.
- It makes the functions and variables defined there available to the calling script.
- The source path must point to the correct file.

For more reliable scripts that may be launched from different working directories, use a path based on the script's location:

```bash
SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"

source "$SCRIPT_DIR/common.sh"
```

This finds `common.sh` relative to the script rather than depending on the directory from which the script was executed.

---

## 14. Practical DevOps Example: Server Health Check

Let's create a Bash script that checks:

- Whether required commands are available.
- Whether the root filesystem is mounted.
- Current memory information.
- Current disk usage.

Create a file:

```text
server-health.sh
```

Add:

```bash
#!/usr/bin/env bash

check_command() {
    local command_name="$1"

    if command -v "$command_name" > /dev/null 2>&1; then
        echo "[PASS] $command_name is available"
        return 0
    else
        echo "[FAIL] $command_name is not available"
        return 1
    fi
}

check_root_filesystem() {
    if mountpoint -q /; then
        echo "[PASS] Root filesystem is mounted"
        return 0
    else
        echo "[FAIL] Root filesystem is not mounted"
        return 1
    fi
}

show_memory() {
    echo "Memory information:"
    free -h
}

show_disk() {
    echo "Disk information:"
    df -h /
}

echo "===== SERVER HEALTH CHECK ====="

check_command "df"
check_command "free"
check_command "mountpoint"

check_root_filesystem

show_memory
show_disk

echo "===== HEALTH CHECK COMPLETED ====="
```

Execute:

```bash
bash server-health.sh
```

### Explanation

`check_command`:

- Accepts a command name.
- Checks whether the command is available.
- Prints PASS or FAIL.
- Returns the appropriate exit status.

`check_root_filesystem`:

- Uses `mountpoint -q /`.
- Checks whether `/` is a mount point.
- Returns success or failure.

`show_memory`:

- Displays memory usage using `free -h`.

`show_disk`:

- Displays root filesystem usage using `df -h /`.

### Important

This is a basic demonstration, not a complete production monitoring system.

A successful `mountpoint` check confirms that `/` is a mount point. It does not prove that the filesystem has no errors or that the server is fully healthy.

---

## 15. Common Mistakes When Using Functions

### Mistake 1: Defining a function but not calling it

```bash
hello() {
    echo "Hello"
}
```

Nothing is displayed because the function was only defined.

Correct:

```bash
hello() {
    echo "Hello"
}

hello
```

### Mistake 2: Forgetting to pass an argument

```bash
greet() {
    echo "Hello $1"
}

greet
```

`$1` is empty because no argument was passed.

Correct:

```bash
greet "Salman"
```

### Mistake 3: Using a global variable unnecessarily

Avoid:

```bash
show_user() {
    username="Developer"
}
```

This changes or creates a global variable.

Prefer:

```bash
show_user() {
    local username="Developer"
    echo "$username"
}
```

### Mistake 4: Using `return` for text

Incorrect:

```bash
get_name() {
    return "Linux"
}
```

Correct:

```bash
get_name() {
    printf '%s\n' "Linux"
}

name=$(get_name)
echo "$name"
```

### Mistake 5: Confusing `return` and `exit`

- `return` ends a function.
- `exit` terminates the script.

Do not use `exit` inside a reusable function unless terminating the entire script is intentional.

### Mistake 6: Forgetting to quote arguments

Avoid:

```bash
show_file() {
    cat $1
}
```

Prefer:

```bash
show_file() {
    cat -- "$1"
}
```

Quoting protects paths containing spaces and prevents unwanted word splitting and pathname expansion.

### Mistake 7: Capturing debug messages as return values

Avoid:

```bash
get_value() {
    echo "Starting..."
    echo "100"
}
```

Then:

```bash
result=$(get_value)
```

The variable will contain both lines.

Prefer:

```bash
get_value() {
    echo "Starting..." >&2
    printf '%s\n' "100"
}

result=$(get_value)
```

Now `result` contains only `100`.

---

## 16. Hands-on Lab

Complete these exercises in your Ubuntu environment.

### Step 1: Create a practice directory

```bash
mkdir -p ~/bash-functions-lab

cd ~/bash-functions-lab
```

### Step 2: Create your first function

Create `hello.sh`:

```bash
#!/bin/bash

hello() {
    echo "Welcome to Bash scripting"
}

hello
```

Execute:

```bash
bash hello.sh
```

Expected output:

```text
Welcome to Bash scripting
```

### Step 3: Create a function with arguments

Create `user-info.sh`:

```bash
#!/bin/bash

show_user() {
    echo "Username: $1"
    echo "Role: $2"
}

show_user "Salman" "DevOps Engineer"
```

Execute:

```bash
bash user-info.sh
```

### Step 4: Practice local variables

Create `local-variable.sh`:

```bash
#!/bin/bash

environment="production"

show_environment() {
    local environment="development"

    echo "Inside function: $environment"
}

show_environment

echo "Outside function: $environment"
```

Execute:

```bash
bash local-variable.sh
```

Expected output:

```text
Inside function: development
Outside function: production
```

### Step 5: Practice function exit status

Create `file-check.sh`:

```bash
#!/bin/bash

check_file() {
    if [[ -f "$1" ]]; then
        return 0
    else
        return 1
    fi
}

if check_file "sample.txt"; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

Execute:

```bash
bash file-check.sh
```

Try creating `sample.txt` and execute the script again.

### Step 6: Practice returning a value

Create `disk-usage.sh`:

```bash
#!/bin/bash

get_disk_usage() {
    df -h / | awk 'NR==2 {print $5}'
}

usage=$(get_disk_usage)

echo "Root disk usage: $usage"
```

Execute:

```bash
bash disk-usage.sh
```

### Step 7: Practice reusable functions

Create `common.sh`:

```bash
#!/bin/bash

show_date() {
    date
}

show_hostname() {
    hostname
}
```

Create `main.sh`:

```bash
#!/bin/bash

SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"

source "$SCRIPT_DIR/common.sh"

echo "Date:"
show_date

echo "Hostname:"
show_hostname
```

Execute:

```bash
bash main.sh
```

### Step 8: Inspect your files

```bash
ls -l
```

You have now practiced defining, calling, reusing, and testing Bash functions.

---

## 17. Interview Questions and Answers

### Q1. What is a function in Bash?

A function is a reusable block of commands that performs a specific task.

### Q2. How do you define a function?

```bash
hello() {
    echo "Hello"
}
```

### Q3. How do you call a function?

Write its name:

```bash
hello
```

### Q4. How do you pass arguments to a function?

Use positional parameters:

```bash
show_user() {
    echo "$1"
}

show_user "Salman"
```

### Q5. What is `$1` inside a function?

It represents the first argument passed to that function.

### Q6. What is `$#`?

It represents the number of arguments passed to the function.

### Q7. What is the difference between `"$@"` and `"$*"`?

`"$@"` preserves each argument separately.

`"$*"` combines all arguments into one string when quoted.

### Q8. What is a local variable?

A local variable is available within the function where it is declared and its nested function calls.

Use:

```bash
local variable_name="value"
```

### Q9. What is the difference between local and global variables?

A global variable is generally available throughout the script.

A local variable is limited to its function scope and nested function calls.

### Q10. What does `return` do?

It ends a function and sets its exit status.

### Q11. Can Bash functions return strings using `return`?

No. `return` is used for an exit status from `0` to `255`.

For text, print a value and capture it using command substitution.

### Q12. What is the difference between `return` and `exit`?

`return` ends the current function.

`exit` terminates the running script or shell.

### Q13. How do you capture a function's output?

Use command substitution:

```bash
result=$(function_name)
```

### Q14. What is the purpose of `source`?

`source` executes a file in the current shell context.

It is commonly used to load reusable functions and variables from another file.

### Q15. Why are functions useful in DevOps?

Functions help organize automation scripts, reduce repeated code, simplify error handling, and make scripts easier to maintain.

---

## 18. Important Commands and Concepts Summary

| Command / Concept | Purpose |
|---|---|
| `function_name() { }` | Define a function |
| `function_name` | Call a function |
| `$1`, `$2` | Access function arguments |
| `$#` | Count function arguments |
| `"$@"` | Preserve all arguments separately |
| `"$*"` | Combine all arguments into one string when quoted |
| `shift` | Remove the first positional argument |
| `local variable=value` | Declare a local variable |
| `return 0` | Return success status |
| `return 1` | Return failure status |
| `exit 1` | Terminate the script with failure |
| `$(function_name)` | Capture function output |
| `source file.sh` | Load a file into the current shell |
| `. file.sh` | Alternative to `source` |

---

## 19. Key Takeaways

1. A Bash function is a reusable block of commands.
2. Define functions using `function_name() { }`.
3. Call a function using its name.
4. Pass arguments using positional parameters such as `$1` and `$2`.
5. Use `"$@"` to preserve separate arguments.
6. Use `local` to avoid unnecessary global variable changes.
7. Use `return` for function exit status.
8. Use stdout and command substitution to provide text values.
9. Use `exit` only when the entire script should terminate.
10. Use `source` to load reusable functions from another file.

**Functions are an important foundation for writing clean, reusable Bash scripts for Linux administration and DevOps automation.**

---

## 20. Next Topic

**Bash Exit Codes, Error Handling, and Script Debugging**

In the next document, we will learn:

- Linux command exit codes.
- Checking `$?`.
- Handling command failures.
- `set -e`, `set -u`, and `set -o pipefail`.
- Using `trap` for error handling and cleanup.
- Debugging scripts with `bash -x`.
- Writing more reliable automation scripts.
