
# Bash Command-Line Arguments and Script Usage

## 1. Introduction to Command-Line Arguments

Command-line arguments are values passed to a Bash script when we execute it.

They allow us to provide input without modifying the script itself.

For example:

```bash
bash deploy.sh production
```

Here:

- `bash` executes the script.
- `deploy.sh` is the script name.
- `production` is an argument passed to the script.

The script can read this argument and use it during execution.

### Why Are Command-Line Arguments Important in DevOps?

Arguments are useful when creating reusable automation scripts.

For example:

- Pass an environment name to a deployment script.
- Provide a log file path to a log analysis script.
- Specify a service name for a status check.
- Pass a server address to a health-check script.
- Provide a backup directory.
- Select an application or configuration file.
- Control script behavior using options such as `-v` or `-f`.

Without arguments, we may need to edit the script every time we want to change an input value.

With arguments, the same script can be reused with different inputs.

---

# 2. Understanding Positional Parameters

Bash provides special variables called positional parameters.

They allow a script to access arguments based on their position.

| Variable | Meaning |
|---|---|
| `$0` | Script name or path used to execute it. |
| `$1` | First argument. |
| `$2` | Second argument. |
| `$3` | Third argument. |
| `$4` | Fourth argument. |
| `$@` | All positional arguments. |
| `$*` | All positional arguments. |
| `$#` | Number of positional arguments. |

### Example 1: Pass One Argument

Create a script:

```bash
vi greeting.sh
```

Add:

```bash
#!/bin/bash

echo "Hello, $1"
```

Run:

```bash
bash greeting.sh Salman
```

Output:

```text
Hello, Salman
```

Explanation:

- `greeting.sh` is the script.
- `Salman` is the first argument.
- `$1` receives the value `Salman`.

### Example 2: Pass Multiple Arguments

Create:

```bash
vi user-details.sh
```

Add:

```bash
#!/bin/bash

echo "Name: $1"
echo "Role: $2"
echo "Location: $3"
```

Run:

```bash
bash user-details.sh Alex "DevOps Engineer" India
```

Output:

```text
Name: Alex
Role: DevOps Engineer
Location: India
```

Explanation:

- `$1` = `Alex`
- `$2` = `DevOps Engineer`
- `$3` = `India`

Notice that `"DevOps Engineer"` is quoted because it contains a space.

Without quotes, Bash would treat `DevOps` and `Engineer` as separate arguments.

### Example 3: Display the Script Name

```bash
#!/bin/bash

echo "Script name: $0"
echo "First argument: $1"
```

Run:

```bash
bash greeting.sh Salman
```

Example output:

```text
Script name: greeting.sh
First argument: Salman
```

The exact value of `$0` depends on how the script is invoked. It may include a path.

---

# 3. Understanding $# - Number of Arguments

The special variable `$#` returns the number of positional arguments.

### Example

```bash
#!/bin/bash

echo "Total arguments: $#"
```

Run:

```bash
bash script.sh Linux Docker AWS
```

Output:

```text
Total arguments: 3
```

Explanation:

- `Linux` is the first argument.
- `Docker` is the second argument.
- `AWS` is the third argument.
- `$#` counts all three.

### Practical Example: Check Required Arguments

```bash
#!/bin/bash

if [ "$#" -ne 2 ]
then
    echo "Usage: bash user-details.sh NAME ROLE"
    exit 1
fi

echo "Name: $1"
echo "Role: $2"
```

Correct execution:

```bash
bash user-details.sh Alex "DevOps Engineer"
```

Output:

```text
Name: Alex
Role: DevOps Engineer
```

Incorrect execution:

```bash
bash user-details.sh Alex
```

Output:

```text
Usage: bash user-details.sh NAME ROLE
```

Explanation:

- `-ne` means not equal.
- The script requires exactly two arguments.
- If the number is incorrect, it displays usage information.
- `exit 1` terminates the script with a failure status.

---

# 4. Understanding "$@" and "$*"

Both `$@` and `$*` represent all positional arguments.

However, their behavior is different when they are quoted.

### 4.1 "$@" - Preserve Arguments Separately

Use:

```bash
"$@"
```

This expands each positional argument into a separate word.

Example:

```bash
#!/bin/bash

for argument in "$@"
do
    echo "Argument: $argument"
done
```

Run:

```bash
bash arguments.sh Linux Docker "DevOps Engineer"
```

Output:

```text
Argument: Linux
Argument: Docker
Argument: DevOps Engineer
```

Each argument is preserved separately, including the argument containing a space.

This is usually the preferred way to process all arguments.

### 4.2 "$*" - Combine Arguments Into One Word

When quoted, `"$*"` expands all positional arguments into one word.

The values are joined using the first character of `IFS` (normally a space).

Example:

```bash
#!/bin/bash

echo "$*"
```

Run:

```bash
bash arguments.sh Linux Docker AWS
```

Output:

```text
Linux Docker AWS
```

The arguments are combined into one string.

### Difference Between "$@" and "$*"

| Expression | Behavior when quoted |
|---|---|
| `"$@"` | Expands each argument separately. |
| `"$*"` | Combines all arguments into one word. |
| `$@` | Unquoted expansion can cause word splitting and wildcard expansion. |
| `$*` | Unquoted expansion can cause word splitting and wildcard expansion. |

### Practical Example: Pass Arguments to Another Command

```bash
#!/bin/bash

show_arguments() {
    printf 'Argument: <%s>\n' "$@"
}

show_arguments "$@"
```

Run:

```bash
bash script.sh Linux "DevOps Engineer" AWS
```

Output:

```text
Argument: <Linux>
Argument: <DevOps Engineer>
Argument: <AWS>
```

The use of `"$@"` preserves argument boundaries when passing arguments from one function or command to another.

---

# 5. Handling Arguments Containing Spaces

Arguments containing spaces must be quoted when passing them to a script.

### Incorrect Example

```bash
bash user-details.sh Alex DevOps Engineer
```

The shell treats this as three arguments:

1. `Alex`
2. `DevOps`
3. `Engineer`

### Correct Example

```bash
bash user-details.sh Alex "DevOps Engineer"
```

The shell treats it as two arguments:

1. `Alex`
2. `DevOps Engineer`

### Example Script

```bash
#!/bin/bash

echo "Name: $1"
echo "Role: $2"
```

Run:

```bash
bash user-details.sh Alex "DevOps Engineer"
```

Output:

```text
Name: Alex
Role: DevOps Engineer
```

**Best practice:** Quote arguments containing spaces and quote positional parameter expansions when using them in commands.

---

# 6. Checking Whether an Argument Is Missing

A script should check whether required arguments are provided.

### Example 1: Check One Required Argument

```bash
#!/bin/bash

if [ "$#" -lt 1 ]
then
    echo "ERROR: Please provide a service name."
    echo "Usage: bash check-service.sh SERVICE_NAME"
    exit 1
fi

service="$1"

echo "Checking service: $service"
```

Run:

```bash
bash check-service.sh
```

Output:

```text
ERROR: Please provide a service name.
Usage: bash check-service.sh SERVICE_NAME
```

Run with an argument:

```bash
bash check-service.sh ssh
```

Output:

```text
Checking service: ssh
```

Explanation:

- `-lt` means less than.
- The script checks whether fewer than one argument was provided.
- If no argument exists, the script displays usage information.
- Otherwise, the first argument is stored in `service`.

### Example 2: Validate an Argument's Value

Providing an argument does not guarantee that it contains a useful value.

Example:

```bash
#!/bin/bash

service="$1"

if [ -z "$service" ]
then
    echo "ERROR: Service name cannot be empty."
    exit 1
fi

echo "Service name: $service"
```

Run:

```bash
bash check-service.sh ""
```

Output:

```text
ERROR: Service name cannot be empty.
```

`-z` checks whether a string is empty.

The example assumes the first argument may be absent or empty. For robust scripts, check the argument count first when the argument is required.

---

# 7. Using Default Values for Arguments

Sometimes an argument is optional.

We can provide a default value if the user does not supply one.

### Example 1: Use a Default Environment

```bash
#!/bin/bash

environment="${1:-development}"

echo "Environment: $environment"
```

Run without an argument:

```bash
bash deploy.sh
```

Output:

```text
Environment: development
```

Run with an argument:

```bash
bash deploy.sh production
```

Output:

```text
Environment: production
```

Explanation:

- `$1` represents the first argument.
- `${1:-development}` uses `development` when the argument is unset or empty.
- If a value is supplied, that value is used.

### Difference Between :- and -

| Syntax | Meaning |
|---|---|
| `${1:-default}` | Uses the default if the argument is unset or empty. |
| `${1-default}` | Uses the default only if the argument is unset. |

Example:

```bash
#!/bin/bash

echo "Value: ${1:-default}"
```

Run:

```bash
bash script.sh ""
```

Output:

```text
Value: default
```

The supplied argument is empty, so the default is used.

### Example 2: Validate a Required Argument

Use the `:?` form when a value is required:

```bash
#!/bin/bash

environment="${1:?ERROR: Environment argument is required}"

echo "Environment: $environment"
```

Run without an argument:

```bash
bash deploy.sh
```

Bash reports an error and the script stops.

This is useful for required configuration values, but a custom usage message may provide a clearer user experience.

---

# 8. The shift Command

The `shift` command moves positional parameters to the left.

It is commonly used when processing multiple arguments one at a time.

### How shift Works

Suppose a script receives:

```bash
bash script.sh Linux Docker AWS
```

Initially:

| Variable | Value |
|---|---|
| `$1` | Linux |
| `$2` | Docker |
| `$3` | AWS |

After:

```bash
shift
```

The arguments become:

| Variable | Value |
|---|---|
| `$1` | Docker |
| `$2` | AWS |

The original first argument is removed from the positional parameter list.

### Example 1: Basic shift

```bash
#!/bin/bash

echo "First argument: $1"

shift

echo "New first argument: $1"
echo "Remaining arguments: $#"
```

Run:

```bash
bash script.sh Linux Docker AWS
```

Output:

```text
First argument: Linux
New first argument: Docker
Remaining arguments: 2
```

### Example 2: Process Arguments One by One

```bash
#!/bin/bash

while [ "$#" -gt 0 ]
do
    echo "Argument: $1"
    shift
done
```

Run:

```bash
bash script.sh Linux Docker AWS
```

Output:

```text
Argument: Linux
Argument: Docker
Argument: AWS
```

Explanation:

- `$#` checks how many arguments remain.
- `$1` accesses the current first argument.
- `shift` removes that argument.
- The loop continues until no arguments remain.

### Example 3: Shift Multiple Positions

You can specify how many positions to shift.

```bash
#!/bin/bash

echo "First: $1"

shift 2

echo "New first: $1"
```

Run:

```bash
bash script.sh Linux Docker AWS Terraform
```

Output:

```text
First: Linux
New first: AWS
```

`shift 2` removes the first two positional parameters.

**Important:** Do not shift more positions than the number of remaining arguments. Bash reports an error if the requested shift cannot be completed.

---

# 9. Understanding Command-Line Options

Command-line options are used to control how a script behaves.

For example:

```bash
bash deploy.sh -e production -v
```

Here:

- `-e` is an option.
- `production` is the value for that option.
- `-v` is another option.

Options make scripts easier to use because users can specify different settings without changing the script.

Examples of common option conventions:

| Option | Common purpose |
|---|---|
| `-h` | Display help. |
| `-v` | Enable verbose output. |
| `-f` | Specify a file. |
| `-e` | Specify an environment. |
| `-p` | Specify a port. |

These meanings are conventions, not automatic Bash behavior. The script developer defines what each option does.

---

# 10. Using getopts

`getopts` is a Bash builtin used to process short command-line options.

It is useful when a script accepts options such as:

```bash
bash deploy.sh -e production -f config.yaml
```

### Basic Syntax

```bash
while getopts "options" option
do
    case "$option" in
        option1)
            commands
            ;;
        option2)
            commands
            ;;
        *)
            commands
            ;;
    esac
done
```

### Understanding the Option String

Example:

```bash
getopts "e:f:v" option
```

Meaning:

| Part | Meaning |
|---|---|
| `e:` | `-e` requires an argument. |
| `f:` | `-f` requires an argument. |
| `v` | `-v` does not require an argument. |

The colon after an option indicates that it requires a value.

### Example 1: Process One Option

```bash
#!/bin/bash

while getopts "e:" option
do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
        *)
            echo "Invalid option."
            exit 1
            ;;
    esac
done

echo "Environment: $environment"
```

Run:

```bash
bash deploy.sh -e production
```

Output:

```text
Environment: production
```

Explanation:

- `getopts "e:"` accepts the `-e` option.
- The colon means the option requires a value.
- `option` stores the option letter.
- `$OPTARG` contains the value supplied after `-e`.
- The `case` statement processes the option.

### Example 2: Process Multiple Options

```bash
#!/bin/bash

while getopts "e:f:v" option
do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
        f)
            config_file="$OPTARG"
            ;;
        v)
            verbose=true
            ;;
        *)
            echo "Invalid option."
            exit 1
            ;;
    esac
done

echo "Environment: ${environment:-not provided}"
echo "Config file: ${config_file:-not provided}"
echo "Verbose: ${verbose:-false}"
```

Run:

```bash
bash deploy.sh -e production -f config.yaml -v
```

Output:

```text
Environment: production
Config file: config.yaml
Verbose: true
```

Explanation:

- `-e` accepts the environment name.
- `-f` accepts a configuration file path.
- `-v` enables verbose mode.
- `${variable:-default}` displays a default if the variable is unset or empty.

### Example 3: Handle Invalid Options and Missing Values

A leading colon in the `getopts` option string enables silent error reporting.

Example:

```bash
#!/bin/bash

while getopts ":e:f:v" option
do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
        f)
            config_file="$OPTARG"
            ;;
        v)
            verbose=true
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires a value."
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG"
            exit 1
            ;;
    esac
done
```

Test a valid option:

```bash
bash deploy.sh -e production
```

Test a missing value:

```bash
bash deploy.sh -e
```

Test an invalid option:

```bash
bash deploy.sh -x
```

Explanation:

- `:)` handles an option that requires a value but was not provided.
- `\?)` handles an unknown option.
- `$OPTARG` contains the relevant option character in these error cases.

### Important getopts Concepts

| Variable | Purpose |
|---|---|
| `option` | Stores the option letter returned by `getopts`. |
| `OPTARG` | Stores the value supplied to an option that requires one. |
| `OPTIND` | Stores the index of the next argument to be processed. |

`OPTIND` normally starts at `1`.

It is automatically updated as `getopts` processes options.

---

# 11. Process Remaining Arguments After getopts

Sometimes a script accepts both options and ordinary arguments.

Example:

```bash
bash deploy.sh -e production app1 app2
```

Here:

- `-e production` is an option and its value.
- `app1` and `app2` are remaining positional arguments.

After `getopts` finishes processing options, use:

```bash
shift "$((OPTIND - 1))"
```

This removes the options already processed.

### Complete Example

```bash
#!/bin/bash

environment="development"

while getopts ":e:" option
do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires a value."
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG"
            exit 1
            ;;
    esac
done

shift "$((OPTIND - 1))"

echo "Environment: $environment"

for application in "$@"
do
    echo "Application: $application"
done
```

Run:

```bash
bash deploy.sh -e production employee-api payment-api
```

Output:

```text
Environment: production
Application: employee-api
Application: payment-api
```

Explanation:

1. `getopts` processes `-e production`.
2. `OPTIND` tracks the next unprocessed argument.
3. `shift "$((OPTIND - 1))"` removes the processed option arguments.
4. The remaining arguments are processed using `"$@"`.

This is useful when a script needs both options and a list of resources.

---

# 12. Displaying Help and Usage Information

A good script should explain how to use it.

The `-h` option is commonly used for help.

Example:

```bash
#!/bin/bash

show_help() {
    echo "Usage: bash deploy.sh -e ENVIRONMENT"
    echo
    echo "Options:"
    echo "  -e ENVIRONMENT    Specify the deployment environment"
    echo "  -h                Display this help message"
}

environment=""

while getopts ":e:h" option
do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
        h)
            show_help
            exit 0
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires a value."
            show_help
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG"
            show_help
            exit 1
            ;;
    esac
done

if [ -z "$environment" ]
then
    echo "ERROR: Environment is required."
    show_help
    exit 1
fi

echo "Selected environment: $environment"
```

Run help:

```bash
bash deploy.sh -h
```

Example output:

```text
Usage: bash deploy.sh -e ENVIRONMENT

Options:
  -e ENVIRONMENT    Specify the deployment environment
  -h                Display this help message
```

Run with an environment:

```bash
bash deploy.sh -e staging
```

Output:

```text
Selected environment: staging
```

### Why Is Help Information Important?

It helps users understand:

- Which arguments are required.
- Which options are available.
- Which options require values.
- How to execute the script correctly.

This is especially important when scripts are shared across a DevOps team.

---

# 13. Practical DevOps Examples

## Example 1: Check a Linux Service Using an Argument

Create `check-service.sh`:

```bash
#!/bin/bash

if [ "$#" -ne 1 ]
then
    echo "Usage: bash check-service.sh SERVICE_NAME"
    exit 1
fi

service="$1"

if systemctl is-active --quiet "$service"
then
    echo "$service is active."
else
    echo "$service is not active."
fi
```

Run:

```bash
bash check-service.sh ssh
```

Explanation:

- The script expects one service name.
- `$1` stores the service name.
- `systemctl is-active --quiet` checks the service state.
- The result is displayed.

This script only checks service status. It does not start, stop, or restart services.

## Example 2: Analyze a Log File Using an Argument

Create `analyze-log.sh`:

```bash
#!/bin/bash

if [ "$#" -ne 1 ]
then
    echo "Usage: bash analyze-log.sh LOG_FILE"
    exit 1
fi

log_file="$1"

if [ ! -f "$log_file" ]
then
    echo "ERROR: File does not exist."
    exit 1
fi

if [ ! -r "$log_file" ]
then
    echo "ERROR: File is not readable."
    exit 1
fi

total_lines=$(wc -l < "$log_file")
error_count=$(grep -c "ERROR" "$log_file" || true)
warning_count=$(grep -c "WARNING" "$log_file" || true)

echo "Log Analysis"
echo "------------"
echo "File: $log_file"
echo "Total lines: $total_lines"
echo "Errors: $error_count"
echo "Warnings: $warning_count"
```

Run:

```bash
bash analyze-log.sh application.log
```

Explanation:

- `$1` receives the log file path.
- `-f` checks whether the file exists.
- `-r` checks whether it is readable.
- `wc -l` counts lines.
- `grep -c` counts matching lines.

This is a basic reporting example. For production scripts, distinguish a normal no-match result from an actual `grep` error.

## Example 3: Accept an Environment Using getopts

Create `show-environment.sh`:

```bash
#!/bin/bash

environment="development"

while getopts ":e:" option
do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
        :)
            echo "ERROR: -$OPTARG requires a value."
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG"
            exit 1
            ;;
    esac
done

case "$environment" in
    development|staging|production)
        echo "Environment accepted: $environment"
        ;;
    *)
        echo "ERROR: Unsupported environment."
        exit 1
        ;;
esac
```

Run:

```bash
bash show-environment.sh -e production
```

Output:

```text
Environment accepted: production
```

Try:

```bash
bash show-environment.sh -e testing
```

Output:

```text
ERROR: Unsupported environment.
```

Explanation:

- `getopts` reads the `-e` option.
- `$OPTARG` receives the environment value.
- `case` checks the allowed values.
- Unsupported values cause the script to exit.

This script validates the environment name only. It does not perform a deployment.

## Example 4: Check an HTTP Endpoint Using an Argument

Create `health-check.sh`:

```bash
#!/bin/bash

if [ "$#" -ne 1 ]
then
    echo "Usage: bash health-check.sh URL"
    exit 1
fi

url="$1"

if curl -fsS --max-time 3 "$url" > /dev/null
then
    echo "Application is healthy."
    exit 0
else
    echo "ERROR: Application health check failed."
    exit 1
fi
```

Run:

```bash
bash health-check.sh http://127.0.0.1:8000/health
```

Explanation:

- The URL is passed as the first argument.
- `curl` checks the endpoint.
- `--max-time 3` limits the request time.
- `-f` makes HTTP error responses return a failure status.
- `-sS` suppresses progress output while displaying errors.
- The script returns success or failure.

This is a read-only health check. It does not restart the application.

## Example 5: Process Multiple Application Names

Create `list-applications.sh`:

```bash
#!/bin/bash

if [ "$#" -eq 0 ]
then
    echo "Usage: bash list-applications.sh APP1 APP2 ..."
    exit 1
fi

for application in "$@"
do
    echo "Application: $application"
done
```

Run:

```bash
bash list-applications.sh employee-api payment-api user-api
```

Output:

```text
Application: employee-api
Application: payment-api
Application: user-api
```

Explanation:

- `$#` checks whether any arguments were supplied.
- `"$@"` processes every argument separately.
- The loop handles each application name.

## Example 6: Accept a Configuration File Using getopts

Create `read-config.sh`:

```bash
#!/bin/bash

config_file=""

while getopts ":f:" option
do
    case "$option" in
        f)
            config_file="$OPTARG"
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires a file path."
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG"
            exit 1
            ;;
    esac
done

if [ -z "$config_file" ]
then
    echo "Usage: bash read-config.sh -f FILE"
    exit 1
fi

if [ ! -r "$config_file" ]
then
    echo "ERROR: File does not exist or is not readable."
    exit 1
fi

echo "Reading configuration file: $config_file"
cat "$config_file"
```

Run:

```bash
bash read-config.sh -f application.conf
```

Explanation:

- `-f` accepts the file path.
- `$OPTARG` stores the provided path.
- `-z` checks whether a path was supplied.
- `-r` checks whether the file is readable.
- `cat` displays the file content.

This example reads a configuration file. Avoid printing configuration files that may contain secrets.

---

# 14. Common Mistakes in Command-Line Arguments

## Mistake 1: Forgetting to Quote Arguments With Spaces

Incorrect:

```bash
bash script.sh DevOps Engineer
```

This passes two arguments.

Correct:

```bash
bash script.sh "DevOps Engineer"
```

This passes one argument.

## Mistake 2: Confusing $@ and $*

When processing arguments individually, use:

```bash
for argument in "$@"
do
    echo "$argument"
done
```

This preserves the original argument boundaries.

## Mistake 3: Not Checking Required Arguments

Incorrect:

```bash
#!/bin/bash

echo "Environment: $1"
```

The script may receive no argument.

Better:

```bash
#!/bin/bash

if [ "$#" -lt 1 ]
then
    echo "Usage: bash deploy.sh ENVIRONMENT"
    exit 1
fi

echo "Environment: $1"
```

## Mistake 4: Forgetting That shift Changes Positional Parameters

Example:

```bash
shift
echo "$1"
```

After `shift`, `$1` refers to the original second argument.

Do not expect the original argument values to remain in the same positions.

## Mistake 5: Forgetting the Colon in getopts

Example:

```bash
getopts "e:" option
```

The colon after `e` means the `-e` option requires a value.

Without the colon:

```bash
getopts "e" option
```

The `-e` option does not expect a separate value.

## Mistake 6: Confusing OPTARG and OPTIND

| Variable | Purpose |
|---|---|
| `OPTARG` | Holds the value supplied to an option. |
| `OPTIND` | Tracks the position of the next argument to process. |

Example:

```bash
environment="$OPTARG"
```

This stores the value supplied to an option.

## Mistake 7: Forgetting to Shift After getopts

If a script needs to process ordinary arguments after options, use:

```bash
shift "$((OPTIND - 1))"
```

Otherwise, the already-processed options may still be present in the positional parameter list.

## Mistake 8: Assuming getopts Supports Long Options

Bash `getopts` is designed for short options such as:

```bash
-e production
-f config.yaml
-v
```

It does not directly provide GNU-style long-option parsing such as:

```bash
--environment production
--config config.yaml
```

For long options, implement explicit argument parsing or use another appropriate parser.

---

# 15. Useful Command-Line Argument Reference

| Variable / Command | Purpose |
|---|---|
| `$0` | Script name or invocation path. |
| `$1` | First positional argument. |
| `$2` | Second positional argument. |
| `$#` | Number of positional arguments. |
| `"$@"` | All positional arguments as separate values. |
| `"$*"` | All positional arguments combined into one word. |
| `shift` | Removes the first positional parameter. |
| `shift 2` | Removes the first two positional parameters. |
| `getopts` | Processes short command-line options. |
| `OPTARG` | Stores the value supplied to an option. |
| `OPTIND` | Tracks the next option argument position. |
| `case` | Processes different option values. |
| `exit 0` | Exits successfully. |
| `exit 1` | Exits with a failure status. |
| `${1:-default}` | Uses a default when the first argument is unset or empty. |
| `${1:?message}` | Reports an error when the first argument is unset or empty. |

---

# 16. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Print Script Arguments

Create a script that:

- Displays the script name.
- Displays the first argument.
- Displays the second argument.
- Displays the third argument.

Run:

```bash
bash script.sh Linux Docker AWS
```

## Exercise 2: Count Arguments

Create a script that:

- Displays the total number of arguments.
- Displays an error if no arguments are provided.
- Prints all supplied arguments.

## Exercise 3: Handle Arguments With Spaces

Create a script that accepts:

- A person's name.
- A job role.
- A location.

Run:

```bash
bash user-details.sh Alex "DevOps Engineer" India
```

Display each argument separately.

## Exercise 4: Use "$@"

Create a script that accepts any number of values.

Requirements:

- Use `for`.
- Use `"$@"`.
- Print each argument separately.
- Test with values containing spaces.

## Exercise 5: Use Default Values

Create a deployment environment script.

Requirements:

- Use `development` as the default environment.
- Accept an environment name as the first argument.
- Display the selected environment.
- Test with and without an argument.

## Exercise 6: Use shift

Create a script that:

- Accepts five arguments.
- Prints the first argument.
- Uses `shift`.
- Prints the new first argument.
- Displays the remaining number of arguments.

## Exercise 7: Process Multiple Arguments

Create a script that accepts multiple application names.

Example:

```bash
bash applications.sh employee-api payment-api user-api
```

Print each application name separately.

## Exercise 8: Use getopts

Create a script that accepts:

- `-e` for environment.
- `-f` for configuration file.
- `-v` for verbose mode.

Example:

```bash
bash script.sh -e production -f config.yaml -v
```

Display all selected values.

## Exercise 9: Handle Invalid Options

Modify the previous script.

Requirements:

- Display an error for unknown options.
- Display an error when a required option value is missing.
- Display usage information.
- Exit with a non-zero status for invalid input.

Test:

```bash
bash script.sh -x
bash script.sh -e
```

## Exercise 10: Build a Health Check Script

Create:

```text
health-check.sh
```

Requirements:

- Accept one HTTP URL.
- Check whether the argument is provided.
- Use `curl`.
- Limit the request to three seconds.
- Display success or failure.
- Return the correct exit status.

Example:

```bash
bash health-check.sh http://127.0.0.1:8000/health
```

Do not restart the application.

## Exercise 11: Build a Log Analysis Script

Create:

```text
log-analysis.sh
```

Requirements:

- Accept a log file path using `-f`.
- Accept verbose mode using `-v`.
- Check whether the file exists and is readable.
- Count error lines.
- Count warning lines.
- Display a summary.
- Display usage information using `-h`.

Example:

```bash
bash log-analysis.sh -f application.log -v
```

Do not modify the original log file.

## Exercise 12: Build a Small DevOps CLI Script

Create:

```text
devops-check.sh
```

Requirements:

- `-s` accepts a service name.
- `-u` accepts an HTTP URL.
- `-v` enables additional output.
- `-h` displays usage information.
- Check the provided service status without modifying it.
- Check the provided HTTP endpoint without restarting it.
- Validate missing option values.
- Display clear success and failure messages.

Example:

```bash
bash devops-check.sh -s ssh -u http://127.0.0.1:8000/health -v
```

---

# 17. Bash Command-Line Arguments Interview Questions

### 1. What are command-line arguments?

They are values passed to a script when it is executed.

### 2. What is $0?

It represents the script name or the path used to execute it.

### 3. What is $1?

It represents the first positional argument.

### 4. What is $#?

It returns the number of positional arguments.

### 5. What is the difference between "$@" and "$*"?

`"$@"` expands every argument separately.

`"$*"` combines all arguments into one word.

### 6. Why should we quote command-line arguments?

Quoting prevents unwanted word splitting and wildcard expansion, preserving values containing spaces.

### 7. What is shift?

`shift` removes positional parameters from the beginning and moves the remaining arguments to lower positions.

### 8. What is getopts?

`getopts` is a Bash builtin used to process short command-line options.

### 9. What is OPTARG?

It stores the value supplied to an option that requires an argument.

### 10. What is OPTIND?

It tracks the position of the next argument to be processed by `getopts`.

### 11. What does the colon mean in getopts?

A colon after an option letter indicates that the option requires a value.

Example:

```bash
getopts "e:" option
```

Here, `-e` requires a value.

### 12. What is the purpose of the case statement with getopts?

It allows the script to handle different options separately.

### 13. How do you check whether an argument is missing?

```bash
if [ "$#" -lt 1 ]
then
    echo "Argument required."
    exit 1
fi
```

### 14. How do you provide a default argument value?

```bash
environment="${1:-development}"
```

### 15. Can getopts process long options such as --environment?

Not directly. Bash `getopts` handles short options. Long-option parsing requires additional logic or another parser.

### 16. Why do we use a help option?

A help option explains the script's syntax, available options, and required arguments.

### 17. Why do DevOps scripts use command-line arguments?

They allow automation scripts to work with different environments, files, services, URLs, and application names without editing the script.

---

# 18. Important Points to Remember

- Command-line arguments provide input when a script is executed.
- `$0` represents the script name or invocation path.
- `$1`, `$2`, and `$3` represent positional arguments.
- `$#` counts positional arguments.
- Use `"$@"` to preserve each argument separately.
- Use `"$*"` when a combined string is required.
- Quote arguments containing spaces.
- Use `shift` to process arguments one at a time.
- Use `${1:-default}` for optional arguments with defaults.
- Use `getopts` to process short options.
- Use `OPTARG` to access option values.
- Use `OPTIND` to track the next argument position.
- Use `case` to handle different options.
- Use `shift "$((OPTIND - 1))"` when processing remaining arguments after `getopts`.
- Provide clear usage and help information.
- Validate required arguments before using them.
- Return meaningful exit statuses from automation scripts.
- Test scripts with valid, missing, empty, and invalid arguments.

---

## Next Topic

**Bash Environment Variables and Shell Environment**

You will learn:

- What are environment variables?
- Shell variables vs environment variables.
- Local and exported variables.
- Using `export`.
- Viewing environment variables.
- Setting and unsetting variables.
- PATH and command lookup.
- Common Linux environment variables.
- Persistent environment variables.
- Environment configuration files.
- Practical DevOps examples for managing application configuration.
