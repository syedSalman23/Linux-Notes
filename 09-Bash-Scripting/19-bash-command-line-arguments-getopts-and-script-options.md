
# Bash Command-Line Arguments, Getopts, and Script Options

## 1. Introduction

A Bash script can accept information when it starts.

For example, instead of editing a script every time you need to change a filename, you can pass the filename when executing the script.

Example:

```bash
#!/usr/bin/env bash

echo "Hello, $1"
```

Save it as:

```text
greet.sh
```

Execute:

```bash
bash greet.sh Salman
```

Output:

```text
Hello, Salman
```

Here:

- `greet.sh` is the script.
- `Salman` is the argument passed to the script.
- `$1` accesses the first argument.

Command-line arguments are useful for:

- Passing filenames to scripts.
- Selecting deployment environments.
- Providing application names.
- Supplying server addresses.
- Enabling or disabling script features.
- Building reusable command-line tools.

---

## 2. Understanding Positional Parameters

Bash provides special variables called positional parameters.

They allow a script to access arguments based on their position.

Example:

```bash
#!/usr/bin/env bash

echo "First argument: $1"
echo "Second argument: $2"
echo "Third argument: $3"
```

Execute:

```bash
bash arguments.sh Linux Docker AWS
```

Output:

```text
First argument: Linux
Second argument: Docker
Third argument: AWS
```

### Important positional parameters

| Variable | Meaning |
|---|---|
| `$0` | Name or invocation path of the script |
| `$1` | First argument |
| `$2` | Second argument |
| `$3` | Third argument |
| `${10}` | Tenth argument |
| `$#` | Number of positional arguments |
| `$@` | All positional arguments |
| `$*` | All positional arguments |
| `"$@"` | All arguments, preserving each separately |
| `"$*"` | All arguments combined into one string |

### Important: Arguments after the ninth position

Use braces for arguments with two or more digits.

Incorrect:

```bash
echo "$10"
```

Bash interprets this as `$1` followed by `0`.

Correct:

```bash
echo "${10}"
```

Example:

```bash
#!/usr/bin/env bash

echo "Tenth argument: ${10}"
```

Execute:

```bash
bash arguments.sh a b c d e f g h i j
```

Output:

```text
Tenth argument: j
```

---

## 3. Understanding `$0`

`$0` represents how the script was invoked.

Example:

```bash
#!/usr/bin/env bash

echo "Script name: $0"
```

Execute:

```bash
bash arguments.sh
```

Possible output:

```text
Script name: arguments.sh
```

Now execute it using a path:

```bash
bash ./arguments.sh
```

Possible output:

```text
Script name: ./arguments.sh
```

The displayed value depends on how the script was invoked.

### Use case

You can display the script name in error messages.

Example:

```bash
#!/usr/bin/env bash

echo "Usage: $0 <filename>"
```

Output when executed:

```text
Usage: ./script.sh <filename>
```

---

## 4. Counting Arguments Using `$#`

Use `$#` to find the number of positional arguments passed to a script.

Example:

```bash
#!/usr/bin/env bash

echo "Total arguments: $#"
```

Execute:

```bash
bash arguments.sh Linux Docker AWS
```

Output:

```text
Total arguments: 3
```

### Validate the number of arguments

Example:

```bash
#!/usr/bin/env bash

if [[ $# -ne 2 ]]; then
    echo "Usage: $0 <username> <environment>" >&2
    exit 1
fi

echo "Username: $1"
echo "Environment: $2"
```

Execute with the correct number of arguments:

```bash
bash script.sh salman production
```

Output:

```text
Username: salman
Environment: production
```

Execute with one argument:

```bash
bash script.sh salman
```

Output:

```text
Usage: script.sh <username> <environment>
```

Explanation:

- `$#` counts the supplied arguments.
- `-ne` means not equal.
- The script requires exactly two arguments.
- `>&2` sends the usage message to standard error.
- `exit 1` terminates the script with a failure status.

---

## 5. Understanding `$@` and `$*`

Both `$@` and `$*` represent all positional arguments.

However, their quoted forms behave differently.

### 5.1 Using `"$@"`

`"$@"` preserves each argument as a separate item.

Example:

```bash
#!/usr/bin/env bash

for argument in "$@"; do
    echo "$argument"
done
```

Execute:

```bash
bash arguments.sh Linux Docker "AWS Cloud"
```

Output:

```text
Linux
Docker
AWS Cloud
```

The value `AWS Cloud` remains one argument.

### 5.2 Using `"$*"`

`"$*"` combines all arguments into one string, separated by the first character of `IFS`.

Example:

```bash
#!/usr/bin/env bash

echo "$*"
```

Execute:

```bash
bash arguments.sh Linux Docker "AWS Cloud"
```

Output:

```text
Linux Docker AWS Cloud
```

### Difference between `"$@"` and `"$*"`

| Expression | Behavior |
|---|---|
| `$@` | Expands all positional parameters, subject to word splitting and pathname expansion |
| `"$@"` | Preserves each argument separately |
| `$*` | Expands all positional parameters, subject to word splitting and pathname expansion |
| `"$*"` | Combines all arguments into one string |

**Best practice:** Use `"$@"` when passing arguments to another command or function.

It preserves arguments containing spaces and empty arguments.

### Practical example: Forward arguments to a function

```bash
#!/usr/bin/env bash

show_arguments() {
    for item in "$@"; do
        echo "Argument: $item"
    done
}

show_arguments "$@"
```

Execute:

```bash
bash script.sh Linux Docker "AWS Cloud"
```

Each argument is preserved separately.

---

## 6. Handling Missing Arguments

A script should validate required arguments before using them.

Example:

```bash
#!/usr/bin/env bash

if [[ $# -eq 0 ]]; then
    echo "ERROR: No arguments provided" >&2
    echo "Usage: $0 <application-name>" >&2
    exit 1
fi

application_name="$1"

echo "Application: $application_name"
```

Execute without an argument:

```bash
bash script.sh
```

Output:

```text
ERROR: No arguments provided
Usage: script.sh <application-name>
```

Execute with an argument:

```bash
bash script.sh employee-api
```

Output:

```text
Application: employee-api
```

### Validate exactly one argument

```bash
#!/usr/bin/env bash

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <filename>" >&2
    exit 1
fi

filename="$1"

echo "Selected file: $filename"
```

This checks that exactly one argument is supplied.

### Important

Always quote positional parameters when assigning or passing them.

Prefer:

```bash
filename="$1"
```

Avoid:

```bash
filename=$1
```

Quoting helps preserve spaces and prevents unwanted word splitting and pathname expansion.

---

## 7. Processing Arguments Using `shift`

The `shift` command removes positional parameters from the beginning of the current positional-parameter list.

Syntax:

```bash
shift
```

It removes the first positional parameter.

Example:

```bash
#!/usr/bin/env bash

echo "First argument: $1"

shift

echo "New first argument: $1"
```

Execute:

```bash
bash script.sh Linux Docker AWS
```

Output:

```text
First argument: Linux
New first argument: Docker
```

### 7.1 Using `shift 2`

You can remove more than one argument.

Example:

```bash
#!/usr/bin/env bash

echo "First argument: $1"
echo "Second argument: $2"

shift 2

echo "Remaining arguments: $@"
```

Execute:

```bash
bash script.sh Linux Docker AWS Kubernetes
```

Output:

```text
First argument: Linux
Second argument: Docker
Remaining arguments: AWS Kubernetes
```

### 7.2 Processing all arguments using `while`

Example:

```bash
#!/usr/bin/env bash

while [[ $# -gt 0 ]]; do
    echo "Argument: $1"
    shift
done
```

Execute:

```bash
bash script.sh Linux Docker AWS Kubernetes
```

Output:

```text
Argument: Linux
Argument: Docker
Argument: AWS
Argument: Kubernetes
```

Explanation:

- `$#` checks how many arguments remain.
- `-gt 0` means greater than zero.
- `$1` accesses the next argument.
- `shift` removes that argument.
- The loop continues until no arguments remain.

### Important

Do not call `shift` when there are no positional arguments left.

A script should validate the number of arguments before shifting a fixed number of positions.

---

## 8. Passing Arguments to Functions and Scripts

Scripts and functions both use positional parameters, but their argument lists are separate.

### Script arguments

Example:

```bash
#!/usr/bin/env bash

echo "Script first argument: $1"

show_details() {
    echo "Function first argument: $1"
}

show_details "Docker"
```

Execute:

```bash
bash script.sh Linux
```

Output:

```text
Script first argument: Linux
Function first argument: Docker
```

Explanation:

- The script receives `Linux`.
- The function receives `Docker`.
- Inside the function, `$1` refers to its first argument.

### Forward script arguments to a function

```bash
#!/usr/bin/env bash

show_details() {
    echo "First: $1"
    echo "Second: $2"
}

show_details "$@"
```

Execute:

```bash
bash script.sh Linux Docker
```

Output:

```text
First: Linux
Second: Docker
```

Using `"$@"` forwards all original script arguments while preserving their boundaries.

---

## 9. Using Default Values for Optional Arguments

Sometimes an argument is optional.

Bash parameter expansion can provide a default value.

Syntax:

```bash
${variable:-default_value}
```

Example:

```bash
#!/usr/bin/env bash

environment="${1:-development}"

echo "Environment: $environment"
```

Execute without an argument:

```bash
bash script.sh
```

Output:

```text
Environment: development
```

Execute with an argument:

```bash
bash script.sh production
```

Output:

```text
Environment: production
```

### Difference between `:-` and `-`

```bash
${variable:-default}
```

Uses the default when the variable is unset or empty.

```bash
${variable-default}
```

Uses the default only when the variable is unset.

### Example

```bash
#!/usr/bin/env bash

environment=""

echo "${environment:-development}"
echo "${environment-development}"
```

Output:

```text
development
```

The second expression expands to an empty value because `environment` is set, even though it is empty.

### Practical DevOps example

```bash
#!/usr/bin/env bash

environment="${1:-development}"
application="employee-api"

echo "Application: $application"
echo "Environment: $environment"
```

This lets you run the script with a selected environment or use `development` by default.

---

## 10. Understanding Command-Line Options

Command-line options are commonly used to control script behavior.

For example, Linux commands use options such as:

```bash
ls -l
```

```bash
grep -i "error" application.log
```

```bash
curl -fsS http://127.0.0.1:8000/health
```

A Bash script can also accept options.

Common short options include:

| Option | Common Purpose |
|---|---|
| `-h` | Display help |
| `-v` | Enable verbose output |
| `-f` | Specify a file |
| `-e` | Specify an environment |
| `-p` | Specify a port |

These meanings are conventions. A script author decides what each option means.

Example:

```bash
bash deploy.sh -e production
```

Here:

- `-e` is the option.
- `production` is its argument.

We can use Bash's `getopts` command to parse short options.

---

## 11. Introduction to `getopts`

`getopts` is a Bash built-in command used to parse short command-line options.

It is useful when building scripts that support options such as:

```text
-f
-v
-h
```

### Basic syntax

```bash
while getopts "OPTIONS" variable; do
    case "$variable" in
        option)
            commands
            ;;
    esac
done
```

The `case` statement identifies which option was supplied.

### Example: Handle `-v`

Create `verbose.sh`:

```bash
#!/usr/bin/env bash

verbose=false

while getopts "v" option; do
    case "$option" in
        v)
            verbose=true
            ;;
    esac
done

if [[ "$verbose" == true ]]; then
    echo "Verbose mode enabled"
else
    echo "Verbose mode disabled"
fi
```

Execute:

```bash
bash verbose.sh -v
```

Output:

```text
Verbose mode enabled
```

Execute without the option:

```bash
bash verbose.sh
```

Output:

```text
Verbose mode disabled
```

Explanation:

- `getopts "v"` looks for the `-v` option.
- The option letter is stored in `option`.
- The `case` statement processes it.
- `verbose=true` enables verbose mode.

---

## 12. Understanding the `getopts` Option String

The option string tells `getopts` which options are accepted and which require arguments.

### Example 1: Options without arguments

```bash
getopts "vh" option
```

This accepts:

- `-v`
- `-h`

Neither option requires an argument.

### Example 2: An option that requires an argument

Use a colon after the option letter.

```bash
getopts "f:" option
```

This accepts:

```bash
-f application.log
```

Here:

- `f` is the option.
- `:` means the option requires an argument.
- The argument is stored in `$OPTARG`.

Example:

```bash
#!/usr/bin/env bash

while getopts "f:" option; do
    case "$option" in
        f)
            filename="$OPTARG"
            echo "Selected file: $filename"
            ;;
    esac
done
```

Execute:

```bash
bash script.sh -f application.log
```

Output:

```text
Selected file: application.log
```

### 12.1 Multiple options

Example:

```bash
getopts "f:vh" option
```

This means:

| Option | Requires an argument? |
|---|---|
| `-f` | Yes |
| `-v` | No |
| `-h` | No |

Example command:

```bash
bash script.sh -f application.log -v
```

The filename is stored in `OPTARG` when `-f` is processed.

### Important

An option that requires an argument must have a colon after its letter in the option string.

---

## 13. Using `OPTARG` and `OPTIND`

`getopts` uses special variables to process options.

### 13.1 `OPTARG`

`OPTARG` contains the argument associated with an option that requires a value.

Example:

```bash
#!/usr/bin/env bash

while getopts "e:" option; do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
    esac
done

echo "Environment: $environment"
```

Execute:

```bash
bash script.sh -e production
```

Output:

```text
Environment: production
```

### 13.2 `OPTIND`

`OPTIND` stores the index of the next argument to be processed by `getopts`.

After option parsing, use:

```bash
shift "$((OPTIND - 1))"
```

This removes the options and their processed arguments from the positional parameters.

The remaining arguments can then be handled separately.

Example:

```bash
#!/usr/bin/env bash

while getopts "v" option; do
    case "$option" in
        v)
            echo "Verbose mode enabled"
            ;;
    esac
done

shift "$((OPTIND - 1))"

echo "Remaining arguments:"

for argument in "$@"; do
    echo "$argument"
done
```

Execute:

```bash
bash script.sh -v Linux Docker
```

Output:

```text
Verbose mode enabled
Remaining arguments:
Linux
Docker
```

Explanation:

- `getopts` processes `-v`.
- `OPTIND` tracks the next unprocessed argument.
- `shift "$((OPTIND - 1))"` removes the processed option.
- The remaining positional arguments are `Linux` and `Docker`.

---

## 14. Handling Invalid Options and Missing Arguments

A good command-line script should display useful error messages when a user supplies an invalid option or forgets a required value.

A leading colon in the `getopts` option string enables silent error handling.

Example:

```bash
#!/usr/bin/env bash

while getopts ":f:vh" option; do
    case "$option" in
        f)
            filename="$OPTARG"
            ;;
        v)
            verbose=true
            ;;
        h)
            echo "Usage: $0 [-v] [-f filename] [-h]"
            exit 0
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires an argument" >&2
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG" >&2
            exit 1
            ;;
    esac
done
```

### Understanding the option string

```bash
":f:vh"
```

- The first `:` enables silent error handling.
- `f:` means `-f` requires an argument.
- `v` means `-v` does not require an argument.
- `h` means `-h` does not require an argument.

### Test 1: Valid option

```bash
bash script.sh -f application.log
```

### Test 2: Missing argument

```bash
bash script.sh -f
```

The script reports that `-f` requires an argument.

### Test 3: Invalid option

```bash
bash script.sh -x
```

The script reports that `-x` is invalid.

### Important

When a leading colon is used:

- `:` is received when an option requiring an argument is missing that argument.
- `?` is received for an invalid option.
- `OPTARG` contains the option letter associated with the error.

---

## 15. Building a Complete Script Using `getopts`

Let's build a script that accepts:

- `-f` to specify a filename.
- `-v` to enable verbose output.
- `-h` to display help.

Create:

```text
file-check.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

filename=""
verbose=false

usage() {
    echo "Usage: $0 [-v] -f <filename> [-h]"
    echo
    echo "Options:"
    echo "  -f FILE    Specify a file to check"
    echo "  -v         Enable verbose output"
    echo "  -h         Display this help message"
}

while getopts ":f:vh" option; do
    case "$option" in
        f)
            filename="$OPTARG"
            ;;
        v)
            verbose=true
            ;;
        h)
            usage
            exit 0
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires an argument" >&2
            usage >&2
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG" >&2
            usage >&2
            exit 1
            ;;
    esac
done

shift "$((OPTIND - 1))"

if [[ -z "$filename" ]]; then
    echo "ERROR: Filename is required" >&2
    usage >&2
    exit 1
fi

if [[ "$verbose" == true ]]; then
    echo "Checking file: $filename"
fi

if [[ -f "$filename" ]]; then
    echo "[PASS] File exists: $filename"
    exit 0
else
    echo "[FAIL] File not found: $filename" >&2
    exit 1
fi
```

### Execute the script

Create a sample file:

```bash
echo "Linux practice" > sample.txt
```

Run with the filename:

```bash
bash file-check.sh -f sample.txt
```

Output:

```text
[PASS] File exists: sample.txt
```

Run with verbose mode:

```bash
bash file-check.sh -v -f sample.txt
```

Output:

```text
Checking file: sample.txt
[PASS] File exists: sample.txt
```

Display help:

```bash
bash file-check.sh -h
```

Test a missing file:

```bash
bash file-check.sh -f missing.txt
```

The script reports a failure and exits with a non-zero status.

### Important

This script:

- Supports short options.
- Validates the required filename.
- Displays help.
- Reports invalid options.
- Returns meaningful exit statuses.
- Checks whether the selected path is a regular file.

---

## 16. Handling Options and Remaining Arguments Together

Sometimes a script needs both options and positional arguments.

Example command:

```bash
bash deploy.sh -e production employee-api worker-api
```

Here:

- `-e production` selects the environment.
- `employee-api` and `worker-api` are remaining positional arguments.

Create:

```text
deploy.sh
```

Add:

```bash
#!/usr/bin/env bash

environment="development"

while getopts ":e:h" option; do
    case "$option" in
        e)
            environment="$OPTARG"
            ;;
        h)
            echo "Usage: $0 [-e environment] application..."
            exit 0
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires an argument" >&2
            exit 1
            ;;
        \?)
            echo "ERROR: Invalid option -$OPTARG" >&2
            exit 1
            ;;
    esac
done

shift "$((OPTIND - 1))"

if [[ $# -eq 0 ]]; then
    echo "ERROR: At least one application is required" >&2
    echo "Usage: $0 [-e environment] application..." >&2
    exit 1
fi

echo "Environment: $environment"

for application in "$@"; do
    echo "Application: $application"
done
```

Execute:

```bash
bash deploy.sh -e production employee-api worker-api
```

Output:

```text
Environment: production
Application: employee-api
Application: worker-api
```

Execute without an environment:

```bash
bash deploy.sh employee-api
```

Output:

```text
Environment: development
Application: employee-api
```

The script uses `development` as the default environment.

### Important

With normal `getopts` parsing, options are expected before non-option arguments.

For example, this is suitable:

```bash
bash deploy.sh -e production employee-api
```

An option placed after a non-option argument may not be processed as expected by the default Bash `getopts` behavior.

---

## 17. Using `--` to End Option Processing

The special marker `--` indicates that option processing should stop.

This is useful when an argument begins with a hyphen but should be treated as a normal value.

Example:

```bash
grep -- "-ERROR" application.log
```

Here:

- `--` tells `grep` that option processing has ended.
- `-ERROR` is treated as the search pattern, not an option.

### In Bash argument parsing

A `getopts` example:

```bash
#!/usr/bin/env bash

while getopts ":v" option; do
    case "$option" in
        v)
            echo "Verbose mode enabled"
            ;;
        \?)
            echo "Invalid option" >&2
            exit 1
            ;;
    esac
done

shift "$((OPTIND - 1))"

echo "Remaining arguments:"

for argument in "$@"; do
    echo "$argument"
done
```

Execute:

```bash
bash script.sh -v -- -file.txt
```

The remaining argument is:

```text
-file.txt
```

The `--` marker is consumed during option parsing and is not included in the remaining arguments.

---

## 18. Supporting Long Options

`getopts` is designed for short options such as:

```text
-f
-v
-h
```

It does not directly support GNU-style long options such as:

```text
--file
--verbose
--help
```

There are two common approaches:

1. Parse long options manually using a `case` statement.
2. Use an external `getopt` implementation.

For beginner Bash scripts, manual parsing is often easier to understand.

### Example: Manual long-option parsing

Create:

```text
long-options.sh
```

Add:

```bash
#!/usr/bin/env bash

filename=""
verbose=false

usage() {
    echo "Usage: $0 [--file FILE] [--verbose] [--help]"
}

while [[ $# -gt 0 ]]; do
    case "$1" in
        --file)
            if [[ $# -lt 2 ]]; then
                echo "ERROR: --file requires a value" >&2
                exit 1
            fi

            filename="$2"
            shift 2
            ;;
        --file=*)
            filename="${1#*=}"
            shift
            ;;
        --verbose)
            verbose=true
            shift
            ;;
        --help)
            usage
            exit 0
            ;;
        --)
            shift
            break
            ;;
        -*)
            echo "ERROR: Unknown option: $1" >&2
            usage >&2
            exit 1
            ;;
        *)
            break
            ;;
    esac
done

if [[ -z "$filename" ]]; then
    echo "ERROR: --file is required" >&2
    usage >&2
    exit 1
fi

if [[ "$verbose" == true ]]; then
    echo "Checking file: $filename"
fi

if [[ -f "$filename" ]]; then
    echo "[PASS] File exists"
else
    echo "[FAIL] File not found" >&2
    exit 1
fi

if [[ $# -gt 0 ]]; then
    echo "Additional arguments:"
    printf '%s\n' "$@"
fi
```

### Test 1: Long option with a separate value

```bash
bash long-options.sh --file sample.txt
```

### Test 2: Long option with `=`

```bash
bash long-options.sh --file=sample.txt
```

### Test 3: Enable verbose mode

```bash
bash long-options.sh --file sample.txt --verbose
```

### Test 4: Display help

```bash
bash long-options.sh --help
```

### Important

This example supports the options shown in the script.

Manual option parsing requires you to handle:

- Missing values.
- Unknown options.
- Repeated options.
- Empty option values.
- Positional arguments.

For more advanced command-line interfaces, a carefully implemented parser or a suitable external tool may be preferable.

---

## 19. Short Options Versus Long Options

| Feature | Short Options | Long Options |
|---|---|---|
| Example | `-f` | `--file` |
| Common use | Compact commands | Readable commands |
| Bash `getopts` | Supported | Not directly supported |
| Parsing | `getopts` | Manual parser or external `getopt` |
| Example command | `bash script.sh -f app.log` | `bash script.sh --file app.log` |

Both styles are useful.

Many Linux commands support both styles, but the available options depend on the command.

---

## 20. Practical DevOps Example: Deployment Script

Let's create a basic deployment-input script that accepts:

- `-e` for environment.
- `-a` for application name.
- `-v` for verbose output.
- `-h` for help.

This example validates the deployment information. It does not perform a real deployment.

Create:

```text
deployment-options.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

environment="development"
application=""
verbose=false

usage() {
    echo "Usage: $0 -a APPLICATION [-e ENVIRONMENT] [-v] [-h]"
    echo
    echo "Options:"
    echo "  -a NAME         Application name (required)"
    echo "  -e ENVIRONMENT Deployment environment"
    echo "  -v              Enable verbose output"
    echo "  -h              Display help"
}

while getopts ":a:e:vh" option; do
    case "$option" in
        a)
            application="$OPTARG"
            ;;
        e)
            environment="$OPTARG"
            ;;
        v)
            verbose=true
            ;;
        h)
            usage
            exit 0
            ;;
        :)
            echo "ERROR: Option -$OPTARG requires a value" >&2
            usage >&2
            exit 1
            ;;
        \?)
            echo "ERROR: Unknown option -$OPTARG" >&2
            usage >&2
            exit 1
            ;;
    esac
done

shift "$((OPTIND - 1))"

if [[ -z "$application" ]]; then
    echo "ERROR: Application name is required" >&2
    usage >&2
    exit 1
fi

case "$environment" in
    development|testing|staging|production)
        ;;
    *)
        echo "ERROR: Unsupported environment: $environment" >&2
        exit 1
        ;;
esac

echo "Deployment configuration"
echo "Application: $application"
echo "Environment: $environment"

if [[ "$verbose" == true ]]; then
    echo "Verbose mode: enabled"
    echo "Input validation completed"
fi

echo "Configuration validation successful"
```

### Execute the script

```bash
bash deployment-options.sh -a employee-api
```

Output:

```text
Deployment configuration
Application: employee-api
Environment: development
Configuration validation successful
```

Select production:

```bash
bash deployment-options.sh -a employee-api -e production
```

Enable verbose mode:

```bash
bash deployment-options.sh -a employee-api -e production -v
```

Display help:

```bash
bash deployment-options.sh -h
```

Try an unsupported environment:

```bash
bash deployment-options.sh -a employee-api -e invalid
```

The script rejects the unsupported environment.

### What you learned

This example demonstrates:

- Required options.
- Optional options.
- Default values.
- Argument validation.
- `getopts`.
- Error messages.
- Meaningful exit statuses.

These are useful building blocks for deployment automation.

---

## 21. Common Mistakes When Handling Arguments

### Mistake 1: Forgetting braces for arguments after position nine

Incorrect:

```bash
echo "$10"
```

Correct:

```bash
echo "${10}"
```

### Mistake 2: Forgetting to quote arguments

Avoid:

```bash
filename=$1
```

Prefer:

```bash
filename="$1"
```

Quoting preserves values containing spaces.

### Mistake 3: Using `$@` without quotes

Avoid:

```bash
command $@
```

Prefer:

```bash
command "$@"
```

This preserves the original argument boundaries.

### Mistake 4: Forgetting the colon for required option arguments

Incorrect:

```bash
getopts "f" option
```

Correct:

```bash
getopts "f:" option
```

The colon indicates that `-f` requires an argument.

### Mistake 5: Forgetting to use `OPTARG`

For an option that requires an argument, the value is stored in `OPTARG`.

Example:

```bash
while getopts "f:" option; do
    case "$option" in
        f)
            filename="$OPTARG"
            ;;
    esac
done
```

### Mistake 6: Forgetting to shift processed options

After `getopts` finishes, use:

```bash
shift "$((OPTIND - 1))"
```

when the script needs to process the remaining positional arguments.

### Mistake 7: Using `getopts` for long options

`getopts` handles short options.

Use manual parsing or an appropriate external parser for long options such as `--file`.

### Mistake 8: Not validating required arguments

Always check whether required values were supplied.

Example:

```bash
if [[ -z "$filename" ]]; then
    echo "ERROR: Filename is required" >&2
    exit 1
fi
```

### Mistake 9: Assuming `getopts` processes options anywhere

By default, Bash `getopts` expects options before non-option arguments.

Use a clear command format and document it for users.

### Mistake 10: Using `eval` to execute arguments

Avoid building command strings and executing them with `eval`.

For example, do not do this:

```bash
command_string="grep $pattern $filename"

eval "$command_string"
```

This can introduce unexpected command execution and quoting problems.

Prefer direct command execution:

```bash
grep -- "$pattern" "$filename"
```

Always validate input and quote arguments appropriately.

---

## 22. Hands-on Lab

Complete these exercises in your Ubuntu environment.

### Step 1: Create a practice directory

```bash
mkdir -p ~/bash-arguments-lab

cd ~/bash-arguments-lab
```

### Step 2: Practice positional parameters

Create `arguments.sh`:

```bash
#!/usr/bin/env bash

echo "Script: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Total arguments: $#"
```

Execute:

```bash
bash arguments.sh Linux Docker
```

### Step 3: Practice multiple arguments

Create `all-arguments.sh`:

```bash
#!/usr/bin/env bash

for argument in "$@"; do
    echo "Argument: $argument"
done
```

Execute:

```bash
bash all-arguments.sh Linux Docker "AWS Cloud"
```

### Step 4: Practice argument validation

Create `validate-arguments.sh`:

```bash
#!/usr/bin/env bash

if [[ $# -ne 2 ]]; then
    echo "Usage: $0 <application> <environment>" >&2
    exit 1
fi

echo "Application: $1"
echo "Environment: $2"
```

Execute:

```bash
bash validate-arguments.sh employee-api production
```

Then try executing it with only one argument.

### Step 5: Practice `shift`

Create `shift.sh`:

```bash
#!/usr/bin/env bash

while [[ $# -gt 0 ]]; do
    echo "Processing: $1"
    shift
done
```

Execute:

```bash
bash shift.sh Linux Docker Kubernetes AWS
```

### Step 6: Practice default values

Create `default-value.sh`:

```bash
#!/usr/bin/env bash

environment="${1:-development}"

echo "Environment: $environment"
```

Execute:

```bash
bash default-value.sh
```

Then:

```bash
bash default-value.sh production
```

### Step 7: Practice `getopts`

Create `options.sh`:

```bash
#!/usr/bin/env bash

filename=""
verbose=false

while getopts ":f:vh" option; do
    case "$option" in
        f)
            filename="$OPTARG"
            ;;
        v)
            verbose=true
            ;;
        h)
            echo "Usage: $0 -f filename [-v] [-h]"
            exit 0
            ;;
        :)
            echo "Missing argument for -$OPTARG" >&2
            exit 1
            ;;
        \?)
            echo "Invalid option: -$OPTARG" >&2
            exit 1
            ;;
    esac
done

if [[ -z "$filename" ]]; then
    echo "ERROR: Filename required" >&2
    exit 1
fi

if [[ "$verbose" == true ]]; then
    echo "Selected file: $filename"
fi
```

Create a sample file:

```bash
echo "Linux practice" > sample.txt
```

Execute:

```bash
bash options.sh -f sample.txt -v
```

### Step 8: Practice remaining arguments

Create `remaining-arguments.sh`:

```bash
#!/usr/bin/env bash

while getopts ":v" option; do
    case "$option" in
        v)
            echo "Verbose mode enabled"
            ;;
    esac
done

shift "$((OPTIND - 1))"

echo "Remaining arguments:"

for argument in "$@"; do
    echo "$argument"
done
```

Execute:

```bash
bash remaining-arguments.sh -v Linux Docker AWS
```

### Step 9: Check your scripts

Check syntax:

```bash
bash -n arguments.sh
bash -n options.sh
bash -n remaining-arguments.sh
```

### Step 10: Inspect your practice files

```bash
ls -l
```

You have now practiced positional parameters, argument validation, `shift`, `getopts`, and script options.

---

## 23. Interview Questions and Answers

### Q1. What are command-line arguments in Bash?

Command-line arguments are values passed to a script when it is executed.

Example:

```bash
bash script.sh Linux Docker
```

### Q2. What is `$0`?

`$0` represents how the script was invoked.

### Q3. What is `$1`?

`$1` represents the first positional argument.

### Q4. What is `$#`?

`$#` represents the number of positional arguments.

### Q5. What is the difference between `"$@"` and `"$*"`?

`"$@"` preserves each argument separately.

`"$*"` combines all arguments into one string.

### Q6. What is the purpose of `shift`?

`shift` removes positional parameters from the beginning of the argument list.

### Q7. How do you access the tenth argument?

Use:

```bash
${10}
```

### Q8. What is `getopts`?

`getopts` is a Bash built-in command used to parse short command-line options.

### Q9. What does a colon mean in a `getopts` option string?

A colon after an option letter means that the option requires an argument.

Example:

```bash
getopts "f:" option
```

### Q10. What is `OPTARG`?

`OPTARG` stores the argument associated with the current option when that option requires a value.

### Q11. What is `OPTIND`?

`OPTIND` stores the index of the next argument to be processed by `getopts`.

### Q12. Why do we use `shift "$((OPTIND - 1))"`?

It removes the options and their processed arguments from the positional-parameter list.

The remaining arguments can then be processed using `"$@"`.

### Q13. How do you handle an invalid option?

Use the `\?` case in a `getopts` loop.

### Q14. How do you handle an option that is missing its required argument?

Use a leading colon in the option string and handle the `:` case.

### Q15. Does Bash `getopts` support long options?

No. Bash `getopts` is designed for short options.

Long options such as `--file` require manual parsing or another suitable parser.

### Q16. What is the purpose of `--`?

It marks the end of option processing. Arguments after it are treated as ordinary arguments by commands that support this convention.

### Q17. Why should command-line arguments be quoted?

Quoting prevents unwanted word splitting and pathname expansion. It preserves arguments that contain spaces.

### Q18. Why is argument validation important?

It prevents scripts from running with missing or invalid input and makes failures easier to understand.

### Q19. What is the difference between script arguments and function arguments?

Script arguments are passed when the script starts.

Function arguments are passed when the function is called.

Inside a function, `$1`, `$2`, and other positional parameters refer to that function's arguments.

### Q20. Why are command-line options useful in DevOps?

They allow one script to handle different applications, environments, filenames, and execution modes without modifying the script each time.

---

## 24. Important Commands and Concepts Summary

| Command / Syntax | Purpose |
|---|---|
| `$0` | Script invocation name or path |
| `$1`, `$2` | First and second arguments |
| `${10}` | Tenth argument |
| `$#` | Count positional arguments |
| `"$@"` | Preserve all arguments separately |
| `"$*"` | Combine arguments into one string |
| `shift` | Remove the first positional parameter |
| `shift 2` | Remove the first two positional parameters |
| `${1:-default}` | Use a default value when argument is unset or empty |
| `getopts "vh" option` | Parse options without arguments |
| `getopts "f:" option` | Parse an option requiring an argument |
| `OPTARG` | Store the current option argument |
| `OPTIND` | Track the next argument position |
| `shift "$((OPTIND - 1))"` | Remove processed options |
| `\?` in `case` | Handle an invalid option |
| `:` in `case` | Handle an option missing its argument when using a leading-colon option string |
| `--` | Mark the end of option processing |
| `bash -n script.sh` | Check script syntax |

---

## 25. Key Takeaways

1. Command-line arguments make Bash scripts reusable.
2. Use `$1`, `$2`, and other positional parameters to access arguments.
3. Use `${10}` to access the tenth argument.
4. Use `$#` to count arguments.
5. Use `"$@"` to preserve individual arguments.
6. Use `shift` to process arguments one by one.
7. Use default values for optional arguments.
8. Use `getopts` to parse short command-line options.
9. Use `OPTARG` to access an option's value.
10. Use `OPTIND` to track option processing.
11. Validate required arguments before running important operations.
12. Use manual parsing or another suitable parser for long options.
13. Quote arguments to preserve spaces and prevent unexpected expansion.
14. Avoid `eval` when handling user-provided arguments.

**Command-line argument handling is essential for building reusable Linux administration and DevOps automation tools.**

---

## 26. Next Topic

**Bash Script Scheduling with Cron and Automation**

In the next document, we will learn:

- What cron is.
- Difference between cron and crontab.
- Understanding cron timing fields.
- Viewing and editing crontab entries.
- Scheduling scripts.
- Running jobs at regular intervals.
- Cron environment variables and PATH.
- Logging cron job output.
- Common cron troubleshooting.
- Practical DevOps automation examples.
