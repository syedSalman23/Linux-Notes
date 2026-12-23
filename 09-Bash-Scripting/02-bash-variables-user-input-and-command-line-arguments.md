
# Bash Variables, User Input, and Command-Line Arguments

## 1. Introduction

In Bash scripting, variables help us store and reuse information.

For example, a script may need:

- A username.
- An application name.
- A backup directory.
- A server hostname.
- A deployment environment.
- A disk usage threshold.

Instead of writing these values repeatedly, we can store them in variables.

Bash also allows us to collect information from users and accept values directly when executing a script.

This is useful when creating reusable automation scripts.

## 2. Creating Variables

A variable stores a value.

Example:

```bash
#!/usr/bin/env bash

name="Linux"
tool="Docker"
version="1.0"

echo "$name"
echo "$tool"
echo "$version"
```

Output:

```text
Linux
Docker
1.0
```

### Important syntax

Correct:

```bash
name="Linux"
```

Incorrect:

```bash
name = "Linux"
```

Do not add spaces around `=` when assigning a variable.

### Display a Variable

Use `$` before the variable name:

```bash
name="Ubuntu"

echo "$name"
```

Output:

```text
Ubuntu
```

Using braces is also valid:

```bash
echo "${name}"
```

Braces make variable boundaries clearer.

Example:

```bash
name="Linux"

echo "${name}Server"
```

Output:

```text
LinuxServer
```

Without braces, Bash may interpret the variable name differently when text is attached directly to it.

## 3. Variable Naming Rules

Bash variable names:

- Can contain letters, numbers, and underscores.
- Cannot start with a number.
- Are case-sensitive.
- Conventionally use uppercase names for environment variables and constants.
- Commonly use lowercase names for local script variables.

Valid examples:

```bash
name="Salman"
server_name="ubuntu-server"
PORT="8080"
backup_path="/home/ubuntu/backups"
```

Invalid example:

```bash
1name="Linux"
```

Variable names are case-sensitive:

```bash
name="Linux"
NAME="Docker"

echo "$name"
echo "$NAME"
```

Output:

```text
Linux
Docker
```

`name` and `NAME` are two different variables.

## 4. Common Linux Environment Variables

Linux provides several environment variables that are useful in scripts.

| Variable | Purpose |
|---|---|
| `$USER` | Current username, when set in the environment |
| `$HOME` | Current user's home directory |
| `$PATH` | Directories searched for executable commands |
| `$PWD` | Current working directory |
| `$SHELL` | Configured login shell |
| `$HOSTNAME` | Hostname, when available in the environment |

Example:

```bash
#!/usr/bin/env bash

echo "Current User: $USER"
echo "Home Directory: $HOME"
echo "Current Directory: $PWD"
echo "Shell: $SHELL"
echo "PATH: $PATH"
```

Run:

```bash
bash system-info.sh
```

### Display All Environment Variables

```bash
printenv
```

Display one specific variable:

```bash
printenv HOME
```

You can also use:

```bash
echo "$HOME"
```

## 5. Shell Variables vs Environment Variables

A shell variable belongs to the current shell process.

An environment variable is exported so that child processes can receive it.

Example:

```bash
#!/usr/bin/env bash

name="Linux"
export tool="Docker"

bash -c 'echo "Tool: $tool"'
bash -c 'echo "Name: $name"'
```

Expected output:

```text
Tool: Docker
Name:
```

Explanation:

- `name` is a normal shell variable.
- `tool` is exported.
- The child Bash process receives `tool`.
- The child Bash process does not automatically receive `name`.

### Export a Variable

```bash
name="Linux"

export name
```

Now child processes can receive the variable.

You can also assign and export in one command:

```bash
export APP_ENV="development"
```

### Remove a Variable

Use `unset`:

```bash
name="Linux"

unset name

echo "$name"
```

The variable no longer has a value in the current shell.

**Important:** `unset` removes a variable from the current shell. It does not permanently remove system configuration.

## 6. Read-Only Variables

A read-only variable cannot be reassigned or unset during normal execution.

Use `readonly`:

```bash
#!/usr/bin/env bash

readonly APP_NAME="employee-api"

echo "$APP_NAME"
```

Trying to change it:

```bash
APP_NAME="payment-api"
```

Bash reports that the variable is read-only.

Read-only variables are useful for values that should remain unchanged inside a script.

They are not a security boundary against someone who can modify the script or execution environment.

## 7. User Input Using read

The `read` command collects input from a user.

Example:

```bash
#!/usr/bin/env bash

echo "Enter your name:"

read -r name

echo "Welcome, $name"
```

When you execute the script, it waits for input.

Example interaction:

```text
Enter your name:
Salman
Welcome, Salman
```

### Explanation

- `read` waits for user input.
- `-r` prevents backslashes from being treated as escape characters.
- `name` stores the entered value.
- `$name` displays the stored value.

For normal user input, prefer `read -r`.

## 8. User Input Using read -p

The `-p` option displays a prompt before reading input.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter your name: " name

echo "Welcome, $name"
```

Example interaction:

```text
Enter your name: Salman
Welcome, Salman
```

This is more convenient than using separate `echo` and `read` commands.

## 9. Read Multiple Values

You can collect multiple values using one `read` command.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter your first name and city: " name city

echo "Name: $name"
echo "City: $city"
```

Example interaction:

```text
Enter your first name and city: Salman Chennai
Name: Salman
City: Chennai
```

The first value is assigned to `name`.

The remaining input is assigned to `city`.

For reliable input containing spaces, use separate prompts or read the whole line into one variable.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter your full name: " full_name

echo "Full Name: $full_name"
```

Input:

```text
Syed Salman N
```

Output:

```text
Full Name: Syed Salman N
```

## 10. Read Passwords Without Displaying Them

The `-s` option hides user input while it is being entered.

Example:

```bash
#!/usr/bin/env bash

read -r -s -p "Enter password: " password

echo
echo "Password received."
```

The entered password is not displayed on the terminal.

**Important security practices:**

- Do not print passwords in the output.
- Do not store passwords directly in scripts.
- Do not pass passwords as command-line arguments.
- Avoid writing secrets into logs.
- Use a proper secret manager for application credentials.

## 11. Set a Default Value for User Input

Sometimes a user may press Enter without entering a value.

You can provide a default value.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter environment [development]: " environment

environment="${environment:-development}"

echo "Selected Environment: $environment"
```

Example 1:

```text
Enter environment [development]:
Selected Environment: development
```

Example 2:

```text
Enter environment [development]: production
Selected Environment: production
```

### Understanding `${variable:-default}`

This syntax returns the default value when the variable is unset or empty.

Example:

```bash
environment=""

echo "${environment:-development}"
```

Output:

```text
development
```

The expansion provides a default for that expression. It does not assign the value back to the original variable.

### Understanding `${variable:=default}`

This syntax assigns the default value when the variable is unset or empty.

Example:

```bash
environment=""

echo "${environment:=development}"
echo "$environment"
```

Output:

```text
development
development
```

Use `:-` when you only need a fallback value.

Use `:=` when you also want to assign the fallback to the variable.

## 12. Command-Line Arguments

Command-line arguments allow us to pass values to a script when executing it.

For example:

```bash
bash greet.sh Salman
```

Here:

- `greet.sh` is the script file.
- `Salman` is the first argument.

Inside the script, Bash provides special variables to access these arguments.

| Variable | Purpose |
|---|---|
| `$0` | Script name or invocation path |
| `$1` | First positional argument |
| `$2` | Second positional argument |
| `$3` | Third positional argument |
| `$#` | Number of positional arguments |
| `"$@"` | All positional arguments as separate words when quoted |
| `"$*"` | All positional arguments combined into one word when quoted |

## 13. Example: Access the First Argument

Create a script:

```bash
nano greet.sh
```

Add:

```bash
#!/usr/bin/env bash

echo "Script Name: $0"
echo "First Argument: $1"
```

Execute:

```bash
bash greet.sh Salman
```

Example output:

```text
Script Name: greet.sh
First Argument: Salman
```

The value `Salman` is passed to the script and accessed using `$1`.

## 14. Example: Access Multiple Arguments

Create a script:

```bash
nano user-info.sh
```

Add:

```bash
#!/usr/bin/env bash

name="$1"
city="$2"
role="$3"

echo "Name: $name"
echo "City: $city"
echo "Role: $role"
```

Execute:

```bash
bash user-info.sh Salman Chennai DevOps
```

Output:

```text
Name: Salman
City: Chennai
Role: DevOps
```

Explanation:

- `$1` receives `Salman`.
- `$2` receives `Chennai`.
- `$3` receives `DevOps`.

## 15. Check the Number of Arguments Using $#

The `$#` variable returns the number of positional arguments passed to the script.

Example:

```bash
#!/usr/bin/env bash

echo "Number of arguments: $#"
```

Execute:

```bash
bash script.sh Linux Docker AWS
```

Output:

```text
Number of arguments: 3
```

### Validate Required Arguments

A script should check whether required arguments were provided.

Example:

```bash
#!/usr/bin/env bash

if [[ $# -lt 2 ]]; then
    echo "Usage: $0 <name> <city>"
    exit 1
fi

name="$1"
city="$2"

echo "Name: $name"
echo "City: $city"
```

Execute with insufficient arguments:

```bash
bash user-info.sh Salman
```

Output:

```text
Usage: user-info.sh <name> <city>
```

Execute with sufficient arguments:

```bash
bash user-info.sh Salman Chennai
```

Output:

```text
Name: Salman
City: Chennai
```

Explanation:

- `[[ $# -lt 2 ]]` checks whether fewer than two arguments were provided.
- `exit 1` stops the script and returns a failure status.
- `exit 0` is commonly used to indicate successful completion.

We will study `if` conditions in detail in a later file.

## 16. Understanding "$@" and "$*"

These two special variables are important when working with multiple command-line arguments.

### Using "$@"

`"$@"` preserves each argument as a separate word.

Example:

```bash
#!/usr/bin/env bash

for item in "$@"; do
    echo "Argument: $item"
done
```

Execute:

```bash
bash arguments.sh Linux "Amazon Web Services" Docker
```

Output:

```text
Argument: Linux
Argument: Amazon Web Services
Argument: Docker
```

The three arguments remain separate.

### Using "$*"

When quoted, `"$*"` combines all positional arguments into one word, separated by the first character of `IFS` (normally a space).

Example:

```bash
#!/usr/bin/env bash

printf '<%s>\n' "$*"
```

Execute:

```bash
bash arguments.sh Linux "Amazon Web Services" Docker
```

Output:

```text
<Linux Amazon Web Services Docker>
```

### Important Difference

| Syntax | Behavior when quoted |
|---|---|
| `"$@"` | Preserves each argument separately |
| `"$*"` | Combines arguments into one word |

For most scripts that need to forward all arguments to another command, use:

```bash
some_command "$@"
```

Avoid using unquoted `$@` because arguments containing spaces may be split unexpectedly.

## 17. Using shift to Process Arguments

The `shift` command removes positional argument 1 and moves the remaining arguments one position to the left.

Example:

```bash
#!/usr/bin/env bash

echo "First: $1"

shift

echo "New First: $1"
```

Execute:

```bash
bash shift-example.sh Linux Docker AWS
```

Output:

```text
First: Linux
New First: Docker
```

Before `shift`:

| Variable | Value |
|---|---|
| `$1` | Linux |
| `$2` | Docker |
| `$3` | AWS |

After `shift`:

| Variable | Value |
|---|---|
| `$1` | Docker |
| `$2` | AWS |

### Process All Arguments Using shift

```bash
#!/usr/bin/env bash

while [[ $# -gt 0 ]]; do
    echo "Argument: $1"
    shift
done
```

Execute:

```bash
bash process-args.sh Linux Docker AWS
```

Output:

```text
Argument: Linux
Argument: Docker
Argument: AWS
```

This technique is useful when processing command-line arguments one at a time.

## 18. Command Substitution

Command substitution allows us to store the output of a command in a variable.

Syntax:

```bash
variable=$(command)
```

Example:

```bash
#!/usr/bin/env bash

current_user=$(whoami)
current_date=$(date)
server_name=$(hostname)

echo "User: $current_user"
echo "Date: $current_date"
echo "Hostname: $server_name"
```

Output will contain the current user, date, and hostname.

### Another Example: Store Disk Usage

```bash
#!/usr/bin/env bash

disk_usage=$(df -h /)

echo "$disk_usage"
```

The output of `df -h /` is stored in the variable `disk_usage`.

Use `$()` instead of the older backtick syntax:

```bash
current_user=$(whoami)
```

Command substitution removes trailing newline characters from the command output.

**Important:** Command substitution captures output. It does not automatically preserve the command's exit status in the variable. Check the command's status when success or failure matters.

## 19. Practical DevOps Example: Server Information Script

Let's create a script that accepts an environment name as an argument.

Create:

```bash
nano server-info.sh
```

Add:

```bash
#!/usr/bin/env bash

if [[ $# -lt 1 ]]; then
    echo "Usage: $0 <environment>"
    exit 1
fi

environment="$1"
hostname=$(hostname)
current_user=$(whoami)
current_date=$(date)

echo "================================"
echo "       SERVER INFORMATION"
echo "================================"

echo "Environment: $environment"
echo "Hostname: $hostname"
echo "Current User: $current_user"
echo "Current Date: $current_date"

echo
echo "Disk Usage:"
df -h /

echo
echo "Memory Usage:"
free -h
```

Execute:

```bash
bash server-info.sh development
```

Example output:

```text
================================
       SERVER INFORMATION
================================
Environment: development
Hostname: ubuntu-server
Current User: ubuntu
Current Date: ...

Disk Usage:
...

Memory Usage:
...
```

The exact system information will depend on your server.

This script demonstrates:

- Command-line arguments.
- Variables.
- Command substitution.
- Argument validation.
- Linux system commands.

## 20. Practical DevOps Example: Reusable Backup Script

Create:

```bash
nano backup-info.sh
```

Add:

```bash
#!/usr/bin/env bash

if [[ $# -lt 2 ]]; then
    echo "Usage: $0 <source-directory> <backup-label>"
    exit 1
fi

source_dir="$1"
backup_label="$2"

if [[ ! -d "$source_dir" ]]; then
    echo "Error: Source directory does not exist."
    exit 1
fi

echo "Backup Information"
echo "Source Directory: $source_dir"
echo "Backup Label: $backup_label"
echo "Current Date: $(date)"

echo
echo "Source Directory Size:"
du -sh "$source_dir"
```

Execute:

```bash
bash backup-info.sh /home/ubuntu/documents daily
```

Example output:

```text
Backup Information
Source Directory: /home/ubuntu/documents
Backup Label: daily
Current Date: ...

Source Directory Size:
...
```

This script does not create a backup. It only validates the source directory and displays backup-related information.

We will learn file archiving and actual backup automation separately.

## 21. Important Security Practices

When writing Bash scripts:

1. Quote variable expansions when using values as arguments.

   ```bash
   rm -- "$file"
   ```

   Only use deletion commands after validating the target and understanding their impact.

2. Do not store passwords directly in scripts.

3. Do not pass secrets as command-line arguments.

4. Validate user input before using it.

5. Use absolute paths for important automation tasks where practical.

6. Do not assume user-provided arguments are safe.

7. Avoid executing arbitrary user input as a command.

8. Use `"$@"` when forwarding arguments safely.

9. Never use `chmod 777` as a shortcut for permission problems.

10. Test scripts in a safe environment before using them on production servers.

## 22. Practical Exercises

Complete these exercises on your Ubuntu environment.

### Exercise 1: Create a Variable Script

Create:

```text
variables.sh
```

Requirements:

1. Create a variable called `name`.
2. Store your name in it.
3. Create a variable called `role`.
4. Store `DevOps Engineer` in it.
5. Display both values.

Expected output:

```text
Name: Salman
Role: DevOps Engineer
```

### Exercise 2: Collect User Input

Create:

```text
user-input.sh
```

Requirements:

1. Ask the user for their name.
2. Ask the user for their city.
3. Store both inputs in variables.
4. Display the values.

### Exercise 3: Read a Password

Create:

```text
password-input.sh
```

Requirements:

1. Ask the user to enter a password.
2. Hide the input while typing.
3. Display `Password received`.
4. Do not print the password.

### Exercise 4: Use Command-Line Arguments

Create:

```text
arguments.sh
```

Requirements:

1. Accept three arguments.
2. Store them in separate variables.
3. Display all three values.

Execute:

```bash
bash arguments.sh Linux Docker AWS
```

Expected output:

```text
First Argument: Linux
Second Argument: Docker
Third Argument: AWS
```

### Exercise 5: Count Arguments

Create:

```text
argument-count.sh
```

Requirements:

1. Display the total number of arguments.
2. Execute the script with three arguments.
3. Execute it again with five arguments.
4. Compare the output.

### Exercise 6: Validate Arguments

Create:

```text
validate-arguments.sh
```

Requirements:

1. The script must accept two arguments.
2. If fewer than two arguments are provided, display a usage message.
3. Exit with status `1` when required arguments are missing.
4. Display both values when arguments are provided.

### Exercise 7: Process Multiple Arguments

Create:

```text
process-arguments.sh
```

Requirements:

1. Accept multiple arguments.
2. Use `"$@"` to process them.
3. Display each argument on a separate line.
4. Test with an argument containing spaces.

Execute:

```bash
bash process-arguments.sh Linux "Amazon Web Services" Docker
```

### Exercise 8: Use Command Substitution

Create:

```text
system-info.sh
```

Requirements:

1. Store the hostname in a variable.
2. Store the current username in a variable.
3. Store the current date in a variable.
4. Display all values.

## 23. Interview Questions and Answers

### Q1. What is a variable in Bash?

A variable stores a value that can be reused inside a script.

### Q2. How do you create a variable in Bash?

```bash
name="Linux"
```

### Q3. Why should you avoid spaces around the assignment operator?

Bash interprets spaces around `=` as separate shell words instead of a variable assignment.

### Q4. What is the difference between a shell variable and an environment variable?

A shell variable belongs to the current shell. An environment variable is exported so child processes can access it.

### Q5. What does the `export` command do?

It marks a variable for inclusion in the environment of subsequently started child processes.

### Q6. What does the `read` command do?

It collects input from the user or another input source and stores it in variables.

### Q7. What does `read -r` do?

It prevents backslashes from being treated as escape characters while reading input.

### Q8. How do you hide user input?

Use:

```bash
read -r -s -p "Enter password: " password
```

### Q9. What are command-line arguments?

They are values passed to a script when it is executed.

### Q10. What does `$1` represent?

It represents the first positional argument.

### Q11. What does `$#` represent?

It represents the number of positional arguments passed to the script.

### Q12. What does `$0` represent?

It represents the script's invocation name or path.

### Q13. What is the difference between `"$@"` and `"$*"`?

- `"$@"` preserves each argument separately.
- `"$*"` combines all arguments into one word.

### Q14. What does `shift` do?

It removes the first positional argument and shifts the remaining arguments to the left.

### Q15. What is command substitution?

It captures the output of a command and stores or uses it as a value.

Example:

```bash
hostname_value=$(hostname)
```

### Q16. What is the difference between `${variable:-default}` and `${variable:=default}`?

- `:-` provides a default value for the expansion.
- `:=` provides a default value and assigns it to the variable when it is unset or empty.

### Q17. How do you validate the number of arguments?

Use `$#` with a condition.

Example:

```bash
if [[ $# -lt 2 ]]; then
    echo "Missing arguments"
    exit 1
fi
```

### Q18. Why should variables be quoted?

Quoting helps prevent unexpected word splitting and filename expansion, especially when values contain spaces.

## 24. Important Commands and Variables Reference

| Command / Variable | Purpose |
|---|---|
| `name="Linux"` | Create a variable |
| `echo "$name"` | Display a variable |
| `export NAME=value` | Export a variable |
| `unset name` | Remove a variable |
| `readonly NAME=value` | Create a read-only variable |
| `read -r name` | Read user input |
| `read -r -p "Prompt: " name` | Read input with a prompt |
| `read -r -s name` | Read input without displaying it |
| `$0` | Script invocation name or path |
| `$1`, `$2` | Positional arguments |
| `$#` | Number of positional arguments |
| `"$@"` | All arguments as separate words |
| `"$*"` | All arguments as one word |
| `shift` | Shift positional arguments |
| `$(command)` | Command substitution |
| `${name:-default}` | Default value for an unset or empty variable |
| `${name:=default}` | Assign a default to an unset or empty variable |

## 25. Key Takeaways

- Variables store reusable values in Bash.
- Environment variables are passed to child processes.
- `export` makes a variable available to child processes.
- `read` collects user input.
- `read -s` hides input while typing.
- Command-line arguments make scripts reusable.
- `$1`, `$2`, and `$3` access positional arguments.
- `$#` counts positional arguments.
- `"$@"` preserves individual arguments.
- `shift` moves positional arguments to the left.
- Command substitution captures command output.
- Always validate input and quote variable expansions.

