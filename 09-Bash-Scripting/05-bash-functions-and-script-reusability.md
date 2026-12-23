
# Bash Functions and Script Reusability

## 1. What Are Functions in Bash?

A function is a reusable block of commands that performs a specific task.

Instead of writing the same commands multiple times, we can create a function and call it whenever required.

### Without a Function

```bash
#!/bin/bash

echo "Checking application status..."
systemctl is-active ssh

echo "Checking application status..."
systemctl is-active cron

echo "Checking application status..."
systemctl is-active docker
```

The same message is repeated several times.

### With a Function

```bash
#!/bin/bash

check_status() {
    echo "Checking service status..."
}

check_status
check_status
check_status
```

Output:

```text
Checking service status...
Checking service status...
Checking service status...
```

We created the function once and called it three times.

### Why Are Functions Important in DevOps?

Functions help us:

- Reuse commands without duplicating code.
- Organize large Bash scripts.
- Make scripts easier to read and maintain.
- Separate different tasks into smaller blocks.
- Build reusable health checks and monitoring scripts.
- Simplify troubleshooting and automation.

---

# 2. Function Syntax

There are two common ways to define a Bash function.

### Method 1: Function Name With Parentheses

```bash
function_name() {
    commands
}
```

Example:

```bash
#!/bin/bash

welcome() {
    echo "Welcome to Linux!"
}

welcome
```

Output:

```text
Welcome to Linux!
```

### Method 2: Using the function Keyword

```bash
function function_name {
    commands
}
```

Example:

```bash
#!/bin/bash

function welcome {
    echo "Welcome to DevOps!"
}

welcome
```

Output:

```text
Welcome to DevOps!
```

Both methods are valid in Bash.

The first method is commonly used in Bash scripts.

### Important Points

- A function name should describe its purpose.
- Function names are followed by `()`.
- Commands are written inside `{ }`.
- A function must be called to execute its commands.
- Define a function before calling it in a script for easy readability.

---

# 3. Calling a Function

Defining a function does not execute it.

We must call the function by using its name.

Example:

```bash
#!/bin/bash

greeting() {
    echo "Hello!"
}

echo "Script started."

greeting

echo "Script completed."
```

Output:

```text
Script started.
Hello!
Script completed.
```

Explanation:

1. The function is defined.
2. The script prints `Script started`.
3. The function is called.
4. The function prints `Hello!`.
5. The script continues to the next command.

---

# 4. Passing Arguments to Functions

We can pass values to a function when calling it.

These values are called function arguments.

### Syntax

```bash
function_name argument1 argument2
```

Inside the function, arguments are accessed using positional parameters.

| Variable | Meaning |
|---|---|
| `$1` | First argument |
| `$2` | Second argument |
| `$3` | Third argument |
| `$#` | Number of arguments |
| `$@` | All arguments as separate values |
| `$*` | All arguments combined into one word when quoted |
| `$0` | Name of the shell or script, not the function name |

### Example 1: Pass One Argument

```bash
#!/bin/bash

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
- `"Salman"` is the first argument.
- `$1` receives the value `Salman`.

### Example 2: Pass Multiple Arguments

```bash
#!/bin/bash

user_details() {
    echo "Name: $1"
    echo "Role: $2"
    echo "Location: $3"
}

user_details "Alex" "DevOps Engineer" "India"
```

Output:

```text
Name: Alex
Role: DevOps Engineer
Location: India
```

Explanation:

- `$1` contains `Alex`.
- `$2` contains `DevOps Engineer`.
- `$3` contains `India`.

Always quote variables when using argument values that may contain spaces.

### Example 3: Check the Number of Arguments

```bash
#!/bin/bash

user_details() {

    if [ "$#" -ne 2 ]
    then
        echo "Usage: user_details NAME ROLE"
        return 1
    fi

    echo "Name: $1"
    echo "Role: $2"
}

user_details "Alex" "DevOps Engineer"
```

Output:

```text
Name: Alex
Role: DevOps Engineer
```

Explanation:

- `$#` checks how many arguments were passed to the function.
- `-ne` means not equal.
- If the number of arguments is not two, the function displays a usage message.
- `return 1` indicates failure.

### Example 4: Use All Arguments With "$@"

```bash
#!/bin/bash

show_services() {
    for service in "$@"
    do
        echo "Service: $service"
    done
}

show_services ssh cron docker nginx
```

Output:

```text
Service: ssh
Service: cron
Service: docker
Service: nginx
```

`"$@"` preserves each argument as a separate value, including arguments containing spaces.

---

# 5. Understanding return in Bash Functions

The `return` statement exits a function and provides an exit status.

Conventionally:

- `0` means success.
- A non-zero value means failure or another condition.

### Example 1: Return Success

```bash
#!/bin/bash

check_status() {
    echo "Service check completed."
    return 0
}

check_status

echo "Exit status: $?"
```

Output:

```text
Service check completed.
Exit status: 0
```

`$?` contains the exit status of the most recently executed command.

Here, the last command executed by the function is `return 0`.

### Example 2: Return Failure

```bash
#!/bin/bash

check_status() {
    echo "Service check failed."
    return 1
}

check_status

echo "Exit status: $?"
```

Output:

```text
Service check failed.
Exit status: 1
```

### Important: return Cannot Return Any Text Value

In Bash, `return` is used for an exit status, not arbitrary text.

For example:

```bash
return "success"
```

This is not a valid way to return a text value.

To produce text from a function, use `echo` or `printf`.

---

# 6. Getting Output From a Function

A function can print output that we capture using command substitution.

### Example

```bash
#!/bin/bash

get_environment() {
    echo "Production"
}

environment=$(get_environment)

echo "Environment: $environment"
```

Output:

```text
Environment: Production
```

Explanation:

- `get_environment` prints `Production`.
- `$(get_environment)` captures the function's standard output.
- The captured value is stored in `environment`.
- The script displays the value.

### Another Example: Generate a Message

```bash
#!/bin/bash

get_message() {
    echo "Application is healthy"
}

message=$(get_message)

echo "$message"
```

Output:

```text
Application is healthy
```

### Important Difference: Output vs Exit Status

| Method | Purpose |
|---|---|
| `echo` or `printf` | Produces text output. |
| `return 0` | Indicates successful function completion. |
| `return 1` | Indicates function failure. |
| `$?` | Reads the previous command's exit status. |
| `$(function_name)` | Captures the function's standard output. |

Command substitution runs in a subshell. Changes to ordinary shell variables made inside the function will not update the calling shell's variables when the function is invoked this way.

---

# 7. Local and Global Variables

Bash variables created inside functions are global by default unless declared with `local`.

Understanding this is important when writing reusable scripts.

## 7.1 Global Variables

A global variable can be accessed throughout the current shell, including inside functions.

Example:

```bash
#!/bin/bash

environment="Production"

show_environment() {
    echo "Environment: $environment"
}

show_environment
```

Output:

```text
Environment: Production
```

The variable `environment` is defined outside the function and accessed inside it.

### Modifying a Global Variable

```bash
#!/bin/bash

status="Pending"

update_status() {
    status="Completed"
}

update_status

echo "$status"
```

Output:

```text
Completed
```

The function changed the global variable.

## 7.2 Local Variables

A local variable is available only within the function where it is declared.

Use the `local` keyword.

Example:

```bash
#!/bin/bash

show_details() {
    local username="Alex"
    echo "Username: $username"
}

show_details
```

Output:

```text
Username: Alex
```

The variable `username` is local to `show_details`.

### Check Whether a Local Variable Is Available Outside

```bash
#!/bin/bash

show_details() {
    local username="Alex"
    echo "Inside function: $username"
}

show_details

echo "Outside function: $username"
```

Output:

```text
Inside function: Alex
Outside function:
```

The variable is not available outside the function.

### Difference Between Local and Global Variables

| Local Variable | Global Variable |
|---|---|
| Declared using `local`. | Usually declared without `local`. |
| Available within its function scope. | Available throughout the current shell scope. |
| Helps avoid accidental changes to other variables. | Can be accessed and modified by different functions. |
| Useful for temporary function values. | Useful for shared script configuration. |

**Best practice:** Prefer local variables inside functions unless a value genuinely needs to be shared.

---

# 8. Using Functions With if Conditions

Functions can be used in `if` statements.

This is useful when a function checks whether something succeeded or failed.

### Example: Check Whether a File Exists

```bash
#!/bin/bash

check_file() {

    local file="$1"

    if [ -f "$file" ]
    then
        echo "File exists: $file"
        return 0
    else
        echo "File does not exist: $file"
        return 1
    fi
}

if check_file "/etc/passwd"
then
    echo "File check successful."
else
    echo "File check failed."
fi
```

Explanation:

- The function receives a file path.
- `$1` contains the file path.
- `-f` checks whether the path is a regular file.
- `return 0` indicates success.
- `return 1` indicates failure.
- The `if` statement uses the function's exit status.

### Important

A function does not need to return a value explicitly to be usable in an `if` statement. Its final command's exit status is used by default.

However, explicitly returning a meaningful status makes scripts easier to understand.

---

# 9. Practical DevOps Examples

## Example 1: Check Linux Service Status

```bash
#!/bin/bash

check_service() {

    local service="$1"

    if systemctl is-active --quiet "$service"
    then
        echo "$service: ACTIVE"
        return 0
    else
        echo "$service: NOT ACTIVE"
        return 1
    fi
}

check_service ssh
check_service cron
check_service docker
```

Explanation:

- `check_service` is a reusable function.
- The service name is passed as an argument.
- `systemctl is-active` checks the service state.
- `--quiet` suppresses normal status output.
- The function prints a readable result.

This script only checks service status. It does not start, stop, or restart services.

## Example 2: Check Application Health

```bash
#!/bin/bash

check_health() {

    local url="$1"

    echo "Checking: $url"

    if curl -fsS --max-time 3 "$url" > /dev/null
    then
        echo "Application is healthy."
        return 0
    else
        echo "Application health check failed."
        return 1
    fi
}

check_health "http://127.0.0.1:8000/health"
```

Explanation:

- The URL is passed to the function.
- `local url="$1"` stores the argument locally.
- `curl -fsS` checks the HTTP response.
- `--max-time 3` limits the request to three seconds.
- The function returns success or failure.

This is a health check only. It does not restart the application.

## Example 3: Check Disk Usage

```bash
#!/bin/bash

check_disk_usage() {

    local mountpoint="$1"

    usage=$(df -P "$mountpoint" | awk 'NR==2 {gsub("%", "", $5); print $5}')

    if [ -z "$usage" ]
    then
        echo "Unable to determine disk usage for $mountpoint"
        return 1
    fi

    if [ "$usage" -ge 80 ]
    then
        echo "WARNING: $mountpoint usage is ${usage}%"
    else
        echo "OK: $mountpoint usage is ${usage}%"
    fi
}

check_disk_usage "/"
check_disk_usage "/tmp"
```

Explanation:

- The mount path is passed to the function.
- `df -P` displays filesystem usage.
- `awk` extracts the usage percentage from the second output line.
- `gsub("%", "", $5)` removes the percent symbol.
- `-ge 80` checks whether usage is at least 80%.

Note: This is a basic example. The paths must exist and be valid mount points. In a production script, also handle command failures and unusual filesystem layouts.

## Example 4: Reusable Logging Function

```bash
#!/bin/bash

log_message() {

    local level="$1"
    local message="$2"

    echo "$(date '+%Y-%m-%d %H:%M:%S') [$level] $message"
}

log_message "INFO" "Application started"
log_message "WARNING" "Disk usage is high"
log_message "ERROR" "Database connection failed"
```

Example output:

```text
2026-12-23 10:00:00 [INFO] Application started
2026-12-23 10:00:00 [WARNING] Disk usage is high
2026-12-23 10:00:00 [ERROR] Database connection failed
```

The timestamps above are illustrative.

Explanation:

- `log_message` accepts two arguments.
- `$1` contains the log level.
- `$2` contains the message.
- `date` generates the current timestamp.
- The function formats all log messages consistently.

A reusable logging function is useful when multiple parts of a script need to produce messages in the same format.

---

# 10. Organizing a Bash Script With Functions

When a script becomes large, divide it into smaller functions.

Example:

```bash
#!/bin/bash

show_header() {
    echo "========================"
    echo "Application Health Check"
    echo "========================"
}

check_service() {

    local service="$1"

    if systemctl is-active --quiet "$service"
    then
        echo "$service: ACTIVE"
    else
        echo "$service: NOT ACTIVE"
    fi
}

show_summary() {
    echo "Health check completed."
}

main() {

    show_header

    check_service ssh
    check_service cron
    check_service docker

    show_summary
}

main
```

Explanation:

This script is organized into four functions:

| Function | Responsibility |
|---|---|
| `show_header` | Displays the script heading. |
| `check_service` | Checks one service. |
| `show_summary` | Displays the completion message. |
| `main` | Controls the order of execution. |

The `main` function acts as the entry point for the script.

This structure makes larger scripts easier to understand and maintain.

---

# 11. Reusing Functions From Another File

Bash allows us to load function definitions from another script.

This is useful when multiple scripts need the same functions.

The `source` command reads and executes a file in the current shell.

The shorthand `.` command does the same thing.

### Step 1: Create a Function Library

Create a file:

```bash
vi common-functions.sh
```

Add:

```bash
#!/bin/bash

log_message() {
    local level="$1"
    local message="$2"

    echo "[$level] $message"
}

check_file() {
    local file="$1"

    if [ -f "$file" ]
    then
        log_message "INFO" "File exists: $file"
        return 0
    else
        log_message "ERROR" "File not found: $file"
        return 1
    fi
}
```

This file contains reusable function definitions.

### Step 2: Create the Main Script

Create:

```bash
vi main.sh
```

Add:

```bash
#!/bin/bash

source "./common-functions.sh"

log_message "INFO" "Script started"

if check_file "/etc/passwd"
then
    log_message "INFO" "File validation successful"
else
    log_message "ERROR" "File validation failed"
fi
```

### Step 3: Run the Main Script

```bash
bash main.sh
```

Example output:

```text
[INFO] Script started
[INFO] File exists: /etc/passwd
[INFO] File validation successful
```

Explanation:

- `source` loads the function definitions.
- The main script can now call those functions.
- The function library can be reused by other scripts.

### Important Security Note

Only source files that you trust.

Sourcing a file executes its contents in the current shell. It is not merely reading function definitions.

### Why Use a Function Library?

Instead of copying the same function into five scripts, we can maintain it in one common file.

Example structure:

```text
bash-project/
├── main.sh
├── common-functions.sh
└── config.sh
```

This approach helps reduce duplicate code.

---

# 12. Common Mistakes in Bash Functions

## Mistake 1: Defining a Function but Not Calling It

Incorrect:

```bash
#!/bin/bash

welcome() {
    echo "Welcome!"
}
```

The function is defined but never executed.

Correct:

```bash
#!/bin/bash

welcome() {
    echo "Welcome!"
}

welcome
```

## Mistake 2: Forgetting to Pass an Argument

Incorrect:

```bash
#!/bin/bash

greet() {
    echo "Hello, $1"
}

greet
```

Output:

```text
Hello,
```

Correct:

```bash
greet "Alex"
```

## Mistake 3: Using Global Variables Unnecessarily

Less desirable:

```bash
#!/bin/bash

show_user() {
    username="Alex"
    echo "$username"
}
```

Better:

```bash
#!/bin/bash

show_user() {
    local username="Alex"
    echo "$username"
}
```

Use `local` for temporary variables inside functions.

## Mistake 4: Expecting return to Return Text

Incorrect:

```bash
get_status() {
    return "Healthy"
}
```

Correct:

```bash
get_status() {
    echo "Healthy"
}

status=$(get_status)
echo "$status"
```

Use standard output for text and `return` for exit status.

## Mistake 5: Forgetting to Quote Arguments

Less safe:

```bash
check_file() {
    file=$1
}
```

Better:

```bash
check_file() {
    local file="$1"
}
```

Quoting helps preserve values containing spaces and special characters.

## Mistake 6: Overwriting the Previous Exit Status

Incorrect:

```bash
check_file "/etc/passwd"
echo "Function completed."
echo "$?"
```

Here, `$?` contains the exit status of `echo`, not the earlier function call.

Correct:

```bash
check_file "/etc/passwd"
status=$?

echo "Function exit status: $status"
```

Capture an exit status immediately when you need to use it later.

---

# 13. Useful Bash Function Concepts

| Concept | Purpose |
|---|---|
| `function_name()` | Defines a function. |
| `function_name` | Calls a function. |
| `$1`, `$2` | Access function arguments. |
| `$#` | Counts function arguments. |
| `"$@"` | Accesses all arguments separately. |
| `local` | Declares a function-local variable. |
| `return 0` | Returns a success status. |
| `return 1` | Returns a failure status. |
| `echo` | Prints text. |
| `printf` | Prints formatted output. |
| `$(function_name)` | Captures function output. |
| `source file.sh` | Loads and executes another file in the current shell. |

---

# 14. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Create a Welcome Function

Create a function named `welcome`.

Requirements:

- Print `Welcome to Linux`.
- Call the function.
- Run the script.

Expected output:

```text
Welcome to Linux
```

## Exercise 2: Function With Arguments

Create a function named `user_details`.

Requirements:

- Accept a name.
- Accept a role.
- Display both values.

Example call:

```bash
user_details "Alex" "DevOps Engineer"
```

Expected output:

```text
Name: Alex
Role: DevOps Engineer
```

## Exercise 3: Check File Existence

Create a function named `check_file`.

Requirements:

- Accept a file path.
- Check whether the file exists.
- Print an appropriate message.
- Return `0` when it exists.
- Return `1` when it does not exist.

Test it with:

```text
/etc/passwd
/tmp/non-existing-file
```

## Exercise 4: Check Service Status

Create a function named `check_service`.

Requirements:

- Accept a service name.
- Check the service status using `systemctl`.
- Display whether it is active.
- Test with `ssh`, `cron`, and `docker`.

Do not start, stop, or restart services.

## Exercise 5: Create a Logging Function

Create a function named `log_message`.

Requirements:

- Accept a log level.
- Accept a message.
- Display the current timestamp.
- Display the level and message.

Example:

```bash
log_message "INFO" "Application started"
```

## Exercise 6: Create a Health Check Function

Create a function named `check_health`.

Requirements:

- Accept an HTTP URL.
- Check the endpoint using `curl`.
- Use a maximum request time of three seconds.
- Return `0` for success.
- Return `1` for failure.

Test with:

```text
http://127.0.0.1:8000/health
```

Do not restart the application.

## Exercise 7: Create a Function Library

Create two files:

```text
common-functions.sh
main.sh
```

Requirements:

- Define a logging function inside `common-functions.sh`.
- Load it using `source` inside `main.sh`.
- Call the logging function from `main.sh`.

## Exercise 8: Build a Small Monitoring Script

Create a script using functions.

Requirements:

- Create a function to display a header.
- Create a function to check service status.
- Create a function to check disk usage.
- Create a `main` function to call the other functions.
- Test the script on Ubuntu.

Keep the script read-only. Do not modify services or filesystems.

---

# 15. Bash Functions Interview Questions

### 1. What is a function in Bash?

A function is a reusable block of commands that performs a specific task.

### 2. Why do we use functions in Bash?

Functions reduce duplicate code, improve readability, and make scripts easier to maintain.

### 3. How do you define a function?

```bash
my_function() {
    echo "Hello"
}
```

### 4. How do you call a function?

```bash
my_function
```

### 5. How do you pass arguments to a function?

```bash
my_function "value1" "value2"
```

Inside the function, use `$1` and `$2` to access the arguments.

### 6. What is the difference between local and global variables?

A local variable is available within its function scope.

A global variable can be accessed throughout the current shell scope.

### 7. What is the purpose of return?

It exits the function and provides an exit status.

### 8. Can return be used to return a string?

No. Use `echo` or `printf` to produce text output.

### 9. What does `$#` mean inside a function?

It gives the number of arguments passed to the function.

### 10. What does `"$@"` mean?

It represents all positional arguments as separate values.

### 11. What is the difference between echo and return?

`echo` prints text to standard output.

`return` provides an exit status.

### 12. What is the purpose of source?

`source` loads and executes another shell file in the current shell.

It is commonly used to share function definitions and configuration.

### 13. What is a function library?

A function library is a separate file containing reusable functions that other scripts can load.

### 14. Why should we use local variables inside functions?

They help prevent accidental changes to variables outside the function.

### 15. What is a main function in Bash?

A `main` function is a common way to organize the primary execution flow of a script.

It calls other functions in the required order.

---

# 16. Important Points to Remember

- Functions are reusable blocks of commands.
- Define a function before calling it for clear script organization.
- Use arguments to pass dynamic values.
- Use `$1`, `$2`, and `$3` to access individual arguments.
- Use `"$@"` to iterate over all arguments safely.
- Use `local` for variables that should stay inside a function.
- Use `return` to communicate success or failure.
- Use `echo` or `printf` to produce text output.
- Use `source` to load trusted reusable function files.
- Keep functions focused on one responsibility.
- Organize larger scripts using a `main` function.

---

## Next Topic

**Bash Arrays and String Manipulation**

You will learn:

- What are arrays in Bash?
- Indexed arrays.
- Associative arrays.
- Adding, updating, and deleting array elements.
- Accessing array values.
- Array length and iteration.
- String length and substring.
- String replacement and comparison.
- Practical DevOps examples.
