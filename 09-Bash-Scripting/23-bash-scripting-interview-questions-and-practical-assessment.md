
# Bash Scripting Interview Questions and Practical Assessment

## 1. Introduction

Bash scripting is an important skill for Linux and DevOps engineers.

During interviews, companies may evaluate your ability to:

- Understand Linux commands.
- Write basic Bash scripts.
- Work with variables and user input.
- Use conditional statements and loops.
- Create and use functions.
- Handle files and directories.
- Analyze logs.
- Handle errors and exit codes.
- Automate repetitive tasks.
- Troubleshoot Linux systems.

This document contains interview questions and practical exercises to help develop these skills.

---

# 2. Basic Bash Interview Questions

## Q1. What is Bash?

Bash stands for Bourne Again Shell.

It is a command-line interpreter used in Linux and Unix-like operating systems.

Bash allows users to:

- Execute Linux commands.
- Manage files and directories.
- Run programs.
- Automate tasks.
- Write shell scripts.

Example:

```bash
#!/usr/bin/env bash

echo "Hello DevOps"
```

## Q2. What is a shell?

A shell is an interface between the user and the operating system.

It accepts commands and requests the operating system to execute them.

Examples:

- Bash
- Zsh
- Fish
- Dash

## Q3. What is a shell script?

A shell script is a file containing shell commands that execute in sequence.

Example:

```bash
#!/usr/bin/env bash

echo "Starting application"

date

hostname

echo "Script completed"
```

## Q4. What is the shebang?

The shebang is the first line of a script.

It identifies the interpreter used to execute the script.

Example:

```bash
#!/usr/bin/env bash
```

This asks the environment to locate Bash and use it to execute the script.

## Q5. What is the difference between Bash and sh?

| Bash | sh |
|---|---|
| Bourne Again Shell | Traditional shell interface |
| Supports Bash-specific features | Depends on the actual shell implementation |
| Supports arrays and many advanced features | POSIX shell scripts have more limited features |
| Commonly used for Linux automation | Commonly used for portable shell scripts |

Important: On Ubuntu, `/bin/sh` commonly points to `dash`, not Bash.

## Q6. How do you execute a Bash script?

Method 1:

```bash
bash script.sh
```

Method 2:

```bash
chmod +x script.sh
./script.sh
```

The second method requires execute permission and a valid interpreter line.

## Q7. How do you check the Bash version?

```bash
bash --version
```

## Q8. How do you find the current shell?

```bash
echo "$SHELL"
```

This usually displays the configured login shell.

To inspect the current Bash process:

```bash
ps -p "$$" -o comm=
```

## Q9. How do you display a message?

```bash
echo "Hello World"
```

Another option:

```bash
printf "Hello World\n"
```

`printf` provides more predictable formatting.

## Q10. What is the difference between an interactive command and a script?

An interactive command is entered directly into a shell.

A script stores multiple commands in a file and executes them together.

Scripts are useful for repeatable automation.

---

# 3. Variables and User Input

## Q11. What is a variable in Bash?

A variable stores a value that can be reused.

Example:

```bash
NAME="DevOps"

echo "$NAME"
```

Output:

```text
DevOps
```

## Q12. How do you declare a variable?

```bash
APP_NAME="employee-api"
PORT=8000
```

Do not add spaces around the assignment operator.

Incorrect:

```bash
APP_NAME = "employee-api"
```

Correct:

```bash
APP_NAME="employee-api"
```

## Q13. What is the difference between single and double quotes?

Single quotes preserve literal characters.

Double quotes allow variable expansion and command substitution.

Example:

```bash
NAME="Linux"

echo '$NAME'
echo "$NAME"
```

Output:

```text
$NAME
Linux
```

## Q14. How do you accept user input?

Use `read`.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter your name: " NAME

echo "Hello $NAME"
```

## Q15. What are positional parameters?

Positional parameters represent command-line arguments.

Example:

```bash
#!/usr/bin/env bash

echo "First argument: $1"
echo "Second argument: $2"
echo "All arguments: $@"
```

Execute:

```bash
bash script.sh Linux DevOps
```

Output:

```text
First argument: Linux
Second argument: DevOps
All arguments: Linux DevOps
```

## Q16. What is the difference between `$@` and `$*`?

Both represent positional parameters.

When quoted:

- `"$@"` preserves each argument as a separate word.
- `"$*"` combines all arguments into one word using the first character of IFS.

Example:

```bash
for item in "$@"; do
    echo "$item"
done
```

This is generally preferred when processing arguments individually.

## Q17. What is `$#`?

It represents the number of positional arguments.

Example:

```bash
#!/usr/bin/env bash

echo "Number of arguments: $#"
```

## Q18. What is `$0`?

It represents the name or path used to invoke the script.

Example:

```bash
echo "Script name: $0"
```

## Q19. What is command substitution?

Command substitution captures command output into a variable.

Example:

```bash
HOST=$(hostname)

echo "$HOST"
```

Modern Bash also supports:

```bash
HOST=$(hostname)
```

The `$(...)` syntax is preferred over older backticks.

## Q20. What is an environment variable?

An environment variable is a variable exported to child processes.

Example:

```bash
export APP_ENV="production"

echo "$APP_ENV"
```

---

# 4. Conditional Statements

## Q21. What is an if statement?

An if statement executes commands when a condition is true.

Example:

```bash
#!/usr/bin/env bash

NUMBER=10

if (( NUMBER > 5 )); then
    echo "Number is greater than 5"
fi
```

## Q22. What is the difference between `=` and `==`?

Inside Bash `[[ ... ]]`, both can compare strings.

Example:

```bash
if [[ "$STATUS" == "running" ]]; then
    echo "Application is running"
fi
```

For numeric comparisons, use arithmetic evaluation:

```bash
if (( NUMBER == 10 )); then
    echo "Number is 10"
fi
```

## Q23. How do you check whether a file exists?

```bash
if [[ -f "app.log" ]]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

## Q24. How do you check whether a directory exists?

```bash
if [[ -d "/var/log" ]]; then
    echo "Directory exists"
fi
```

## Q25. What is the difference between `-f` and `-d`?

- `-f` checks whether a regular file exists.
- `-d` checks whether a directory exists.

## Q26. How do you check whether a variable is empty?

```bash
if [[ -z "$NAME" ]]; then
    echo "Variable is empty"
fi
```

`-n` checks whether a string is non-empty.

## Q27. What is an if-elif-else statement?

It checks multiple conditions.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter disk usage percentage: " USAGE

if [[ ! "$USAGE" =~ ^[0-9]+$ ]]; then
    echo "Invalid input"
elif (( USAGE >= 90 )); then
    echo "CRITICAL: Disk usage"
elif (( USAGE >= 80 )); then
    echo "WARNING: Disk usage"
else
    echo "Disk usage is normal"
fi
```

## Q28. What is a case statement?

A case statement checks a value against multiple patterns.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter environment: " ENVIRONMENT

case "$ENVIRONMENT" in
    development)
        echo "Development environment"
        ;;
    staging)
        echo "Staging environment"
        ;;
    production)
        echo "Production environment"
        ;;
    *)
        echo "Unknown environment"
        ;;
esac
```

---

# 5. Loops

## Q29. What is a loop?

A loop executes commands repeatedly.

Bash supports:

- for
- while
- until

## Q30. What is a for loop?

Example:

```bash
for item in Linux Docker AWS; do
    echo "$item"
done
```

## Q31. What is a while loop?

A while loop continues while its condition is true.

Example:

```bash
COUNT=1

while (( COUNT <= 5 )); do
    echo "$COUNT"
    ((COUNT += 1))
done
```

## Q32. What is an until loop?

An until loop continues until its condition becomes true.

Example:

```bash
COUNT=1

until (( COUNT > 5 )); do
    echo "$COUNT"
    ((COUNT += 1))
done
```

## Q33. What is the difference between break and continue?

`break` terminates the loop.

`continue` skips the current iteration and moves to the next iteration.

Example:

```bash
for number in 1 2 3 4 5; do
    if (( number == 3 )); then
        continue
    fi

    echo "$number"
done
```

Output:

```text
1
2
4
5
```

---

# 6. Functions and Arrays

## Q34. What is a function?

A function is a reusable block of commands.

Example:

```bash
show_message() {
    echo "Welcome to DevOps"
}

show_message
```

## Q35. How do you pass arguments to a function?

Example:

```bash
greet() {
    local name="$1"

    echo "Hello $name"
}

greet "Linux"
```

Output:

```text
Hello Linux
```

## Q36. What is the purpose of local?

`local` declares a variable whose scope is limited to the function.

Example:

```bash
show_app() {
    local app="employee-api"

    echo "$app"
}

show_app
```

## Q37. What is an array?

An array stores multiple values in one variable.

Example:

```bash
TOOLS=("Linux" "Docker" "AWS")

echo "${TOOLS[0]}"
echo "${TOOLS[1]}"
```

Array indexes start at zero.

## Q38. How do you loop through an array?

```bash
TOOLS=("Linux" "Docker" "AWS")

for tool in "${TOOLS[@]}"; do
    echo "$tool"
done
```

## Q39. How do you count array elements?

```bash
TOOLS=("Linux" "Docker" "AWS")

echo "${#TOOLS[@]}"
```

Output:

```text
3
```

---

# 7. Input, Output, Pipes, and Redirection

## Q40. What is stdin?

Standard input is the default input stream.

Its file descriptor is `0`.

## Q41. What is stdout?

Standard output is the default output stream.

Its file descriptor is `1`.

## Q42. What is stderr?

Standard error is the default error stream.

Its file descriptor is `2`.

## Q43. What is output redirection?

The `>` operator redirects standard output to a file and overwrites the file.

Example:

```bash
echo "Hello" > output.txt
```

The `>>` operator appends output.

```bash
echo "Welcome" >> output.txt
```

## Q44. How do you redirect errors?

Use:

```bash
command 2> error.log
```

This redirects standard error to a file.

## Q45. How do you redirect stdout and stderr?

Use:

```bash
command > output.log 2>&1
```

This sends standard output to the file and then sends standard error to the same destination.

The order matters.

## Q46. What is a pipe?

A pipe sends the standard output of one command to the standard input of another command.

Example:

```bash
ps aux | grep nginx
```

## Q47. What is tee?

`tee` displays command output and writes it to a file.

Example:

```bash
df -h | tee disk-report.txt
```

Use `tee -a` to append:

```bash
df -h | tee -a disk-report.txt
```

## Q48. What is `/dev/null`?

It is a special device that discards data written to it.

Example:

```bash
command > /dev/null 2>&1
```

This discards both standard output and standard error.

---

# 8. Exit Codes and Error Handling

## Q49. What is an exit code?

An exit code indicates whether a command completed successfully.

Conventionally:

- `0` means success.
- Non-zero means failure or another status.

Example:

```bash
ls /

echo $?
```

## Q50. What is `$?`?

It stores the exit status of the most recently executed foreground command or pipeline.

Example:

```bash
mkdir test-directory

echo $?
```

## Q51. What is `set -e`?

It enables Bash's errexit behavior.

It causes the shell to exit when certain commands fail.

However, there are exceptions involving conditions, pipelines, and other shell constructs. It is not a replacement for explicit error handling.

## Q52. What is `set -u`?

It treats references to unset variables as errors in many contexts.

Example:

```bash
set -u

echo "$UNDEFINED_VARIABLE"
```

This causes an error because the variable is unset.

## Q53. What is `set -o pipefail`?

Normally, a pipeline's exit status is the status of its last command.

With `pipefail`, a pipeline returns a failure status if a command in the pipeline fails.

Example:

```bash
set -o pipefail

false | true

echo $?
```

Expected exit status:

```text
1
```

## Q54. What is `set -Eeuo pipefail`?

It enables several Bash options:

- `-E`: Allows ERR traps to be inherited by shell functions and certain subshell contexts.
- `-e`: Enables errexit behavior.
- `-u`: Treats unset variables as errors.
- `-o pipefail`: Makes pipeline failures easier to detect.

These options can improve script reliability, but they do not eliminate the need to handle expected errors explicitly.

---

# 9. File and Directory Handling

## Q55. How do you create a file?

```bash
touch app.log
```

## Q56. How do you create a directory?

```bash
mkdir app-directory
```

## Q57. How do you create nested directories?

```bash
mkdir -p app/logs/archive
```

## Q58. How do you find files?

```bash
find /var/log -type f -name "*.log"
```

## Q59. How do you count lines in a file?

```bash
wc -l application.log
```

## Q60. How do you display the last 10 lines?

```bash
tail -n 10 application.log
```

## Q61. How do you monitor a log file continuously?

```bash
tail -f application.log
```

Press `Ctrl+C` to stop following the file.

## Q62. How do you search for errors in logs?

```bash
grep -i "error" application.log
```

## Q63. How do you count error lines?

```bash
grep -ic "error" application.log
```

## Q64. What is the difference between grep and awk?

`grep` is commonly used to search for matching text or patterns.

`awk` is commonly used to process structured text and extract fields.

Example:

```bash
grep "ERROR" application.log
```

```bash
awk '{print $3}' application.log
```

---

# 10. Process Management and Job Control

## Q65. How do you list running processes?

```bash
ps aux
```

## Q66. How do you find a process?

```bash
pgrep -a nginx
```

## Q67. How do you monitor processes?

```bash
top
```

Another option:

```bash
htop
```

`htop` may need to be installed separately.

## Q68. How do you terminate a process?

Use its PID:

```bash
kill PID
```

This normally sends SIGTERM, allowing the process to shut down gracefully.

Use `kill -9 PID` only when necessary because SIGKILL cannot be caught or handled by the process.

## Q69. What is a background process?

A background process runs without keeping the current shell occupied.

Example:

```bash
sleep 100 &
```

## Q70. How do you view background jobs?

```bash
jobs
```

## Q71. What is nohup?

`nohup` runs a command in a way that ignores SIGHUP.

Example:

```bash
nohup ./script.sh > script.log 2>&1 &
```

It is useful for some long-running shell tasks, but it is not a full process supervisor.

For production services, systemd or an appropriate process manager is generally better.

---

# 11. Practical Bash Scripting Problems

The following problems are useful for technical interviews and assessments.

Try solving each problem yourself before looking at the sample solution.

## Problem 1: Print numbers from 1 to 10

### Requirement

Write a Bash script that prints numbers from 1 to 10.

### Solution

```bash
#!/usr/bin/env bash

for number in {1..10}; do
    echo "$number"
done
```

### Concepts

- For loop.
- Brace expansion.
- Variables.

## Problem 2: Check whether a number is even or odd

### Requirement

Accept a number and identify whether it is even or odd.

### Solution

```bash
#!/usr/bin/env bash

read -r -p "Enter a number: " NUMBER

if [[ ! "$NUMBER" =~ ^-?[0-9]+$ ]]; then
    echo "Please enter a valid integer"
    exit 1
fi

if (( NUMBER % 2 == 0 )); then
    echo "Even number"
else
    echo "Odd number"
fi
```

### Concepts

- User input.
- Regular expressions.
- Conditional statements.
- Arithmetic operations.

## Problem 3: Find the largest of three numbers

### Requirement

Accept three numbers and print the largest.

### Solution

```bash
#!/usr/bin/env bash

read -r -p "Enter first number: " A
read -r -p "Enter second number: " B
read -r -p "Enter third number: " C

if [[ ! "$A" =~ ^-?[0-9]+$ ]] ||
   [[ ! "$B" =~ ^-?[0-9]+$ ]] ||
   [[ ! "$C" =~ ^-?[0-9]+$ ]]; then
    echo "Enter valid integers"
    exit 1
fi

if (( A >= B && A >= C )); then
    echo "Largest number: $A"
elif (( B >= A && B >= C )); then
    echo "Largest number: $B"
else
    echo "Largest number: $C"
fi
```

## Problem 4: Check whether a file exists

### Requirement

Accept a filename and check whether it exists.

### Solution

```bash
#!/usr/bin/env bash

read -r -p "Enter filename: " FILE

if [[ -f "$FILE" ]]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

## Problem 5: Count the number of files in a directory

### Requirement

Accept a directory and count regular files directly inside it.

### Solution

```bash
#!/usr/bin/env bash

read -r -p "Enter directory path: " DIRECTORY

if [[ ! -d "$DIRECTORY" ]]; then
    echo "Directory does not exist"
    exit 1
fi

COUNT=$(find "$DIRECTORY" -maxdepth 1 -type f | wc -l)

echo "Number of files: $COUNT"
```

This counts regular files in the specified directory, not files inside its subdirectories.

## Problem 6: Find ERROR messages in a log file

### Requirement

Search for error messages in an application log.

### Solution

```bash
#!/usr/bin/env bash

LOG_FILE="${1:-application.log}"

if [[ ! -f "$LOG_FILE" ]]; then
    echo "Log file not found"
    exit 1
fi

grep -i "ERROR" "$LOG_FILE" || true
```

Execute:

```bash
bash find-errors.sh application.log
```

## Problem 7: Display disk usage

### Requirement

Display the disk usage of the root filesystem.

### Solution

```bash
#!/usr/bin/env bash

df -h /
```

## Problem 8: Check whether a service is active

### Requirement

Accept a systemd service name and check its status.

### Solution

```bash
#!/usr/bin/env bash

read -r -p "Enter service name: " SERVICE

if [[ -z "$SERVICE" ]]; then
    echo "Service name cannot be empty"
    exit 1
fi

if systemctl is-active --quiet "$SERVICE"; then
    echo "$SERVICE is active"
else
    echo "$SERVICE is not active"
fi
```

## Problem 9: Create a timestamped backup

### Requirement

Create a compressed archive with the current timestamp.

### Solution

```bash
#!/usr/bin/env bash

SOURCE_DIR="$HOME/my-app"
BACKUP_DIR="$HOME/backups"

if [[ ! -d "$SOURCE_DIR" ]]; then
    echo "Source directory does not exist"
    exit 1
fi

mkdir -p "$BACKUP_DIR"

TIMESTAMP=$(date '+%Y%m%d_%H%M%S')

BACKUP_FILE="$BACKUP_DIR/backup-$TIMESTAMP.tar.gz"

tar -czf "$BACKUP_FILE" -C "$SOURCE_DIR" .

echo "Backup created: $BACKUP_FILE"
```

## Problem 10: Monitor application availability

### Requirement

Check whether an application health endpoint responds successfully.

### Solution

```bash
#!/usr/bin/env bash

URL="http://127.0.0.1:8000/health"

if curl -fsS --max-time 5 "$URL" > /dev/null; then
    echo "Application is healthy"
else
    echo "Application health check failed"
    exit 1
fi
```

---

# 12. DevOps-Oriented Interview Scenarios

## Scenario 1: Disk usage is above 90%

**Question:** How would you identify the issue using Linux commands?

Useful commands:

```bash
df -h
```

Check filesystem usage.

```bash
df -i
```

Check inode usage.

```bash
du -sh /var/log/*
```

Identify large directories under `/var/log`.

```bash
find /var/log -type f -size +100M
```

Find log files larger than 100 MB.

**Important:** Identify the actual cause before deleting or modifying files.

## Scenario 2: Application is not responding

**Question:** How would you troubleshoot using Bash and Linux commands?

Check the endpoint:

```bash
curl -v --max-time 5 http://127.0.0.1:8000/health
```

Check listening ports:

```bash
ss -lntp
```

Check application processes:

```bash
pgrep -af uvicorn
```

Check service logs when managed by systemd:

```bash
journalctl -u application.service -n 50
```

These commands gather evidence. They do not prove a single root cause by themselves.

## Scenario 3: A Docker container is not running

Check all containers:

```bash
docker ps -a
```

Inspect the container:

```bash
docker inspect CONTAINER_NAME
```

Read container logs:

```bash
docker logs --tail 100 CONTAINER_NAME
```

Check Docker daemon information:

```bash
docker info
```

Investigate before restarting or removing anything.

## Scenario 4: A script works manually but fails in cron

Possible reasons:

- Different PATH.
- Different working directory.
- Different user permissions.
- Missing environment variables.
- Incorrect file paths.

Useful commands:

```bash
crontab -l
```

```bash
echo "$PATH"
```

Use absolute paths and log the scheduled script's output.

## Scenario 5: A Bash script stops unexpectedly

Check:

- Exit status.
- Standard error.
- Variable initialization.
- Pipeline failures.
- Commands that returned non-zero.
- `set -e` behavior.

Useful debugging command:

```bash
bash -x script.sh
```

This displays the commands Bash executes.

Avoid exposing passwords or secrets in debugging output.

---

# 13. Practical Assessment: 45-Minute Bash Test

Use this assessment to practice technical interviews.

Suggested time:

| Section | Time |
|---|---:|
| Basic Linux commands | 5 minutes |
| Variables and conditions | 10 minutes |
| Loops and functions | 10 minutes |
| File and log processing | 10 minutes |
| DevOps scripting scenario | 10 minutes |
| Total | 45 minutes |

## Question 1: Basic command

Write a command to display the current hostname.

## Question 2: Basic command

Write a command to display memory usage in human-readable format.

## Question 3: Basic command

Write a command to find all `.log` files under `/var/log`.

## Question 4: Variables

Create a variable called `APP_NAME` and print its value.

## Question 5: Conditions

Write a script that checks whether `/etc/passwd` exists.

## Question 6: Conditions

Write a script that accepts a number and identifies whether it is greater than 100.

## Question 7: Loops

Print numbers from 1 to 20 using a loop.

## Question 8: Loops

Print only even numbers between 1 and 20.

## Question 9: Functions

Create a function that prints the current date and hostname.

## Question 10: Arguments

Write a script that accepts a filename as its first argument and checks whether it exists.

## Question 11: File processing

Count the number of lines in `application.log`.

## Question 12: Log analysis

Display all lines containing `ERROR` from `application.log`.

## Question 13: Disk monitoring

Display root filesystem usage and print a warning when usage reaches 80%.

## Question 14: Service monitoring

Check whether the `cron` service is active.

## Question 15: Application monitoring

Write a script that checks:

```text
http://127.0.0.1:8000/health
```

The script should display a success or failure message.

---

# 14. Practical Assessment: Answer Key

Try solving the questions independently before reviewing these answers.

## Answer 1

```bash
hostname
```

## Answer 2

```bash
free -h
```

## Answer 3

```bash
find /var/log -type f -name "*.log"
```

## Answer 4

```bash
APP_NAME="employee-api"

echo "$APP_NAME"
```

## Answer 5

```bash
if [[ -f /etc/passwd ]]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

## Answer 6

```bash
#!/usr/bin/env bash

read -r -p "Enter number: " NUMBER

if [[ ! "$NUMBER" =~ ^-?[0-9]+$ ]]; then
    echo "Invalid integer"
    exit 1
fi

if (( NUMBER > 100 )); then
    echo "Greater than 100"
else
    echo "100 or below"
fi
```

## Answer 7

```bash
for number in {1..20}; do
    echo "$number"
done
```

## Answer 8

```bash
for number in {1..20}; do
    if (( number % 2 == 0 )); then
        echo "$number"
    fi
done
```

## Answer 9

```bash
show_system_info() {
    echo "Date: $(date)"
    echo "Hostname: $(hostname)"
}

show_system_info
```

## Answer 10

```bash
#!/usr/bin/env bash

FILE="${1:-}"

if [[ -z "$FILE" ]]; then
    echo "Usage: bash check-file.sh <filename>"
    exit 1
fi

if [[ -f "$FILE" ]]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

## Answer 11

```bash
wc -l application.log
```

## Answer 12

```bash
grep "ERROR" application.log
```

## Answer 13

```bash
#!/usr/bin/env bash

USAGE=$(df -P / | awk 'NR==2 {
    gsub("%", "", $5)
    print $5
}')

if [[ ! "$USAGE" =~ ^[0-9]+$ ]]; then
    echo "Could not determine disk usage"
    exit 1
fi

echo "Disk usage: ${USAGE}%"

if (( USAGE >= 80 )); then
    echo "WARNING: Disk usage is high"
else
    echo "Disk usage is normal"
fi
```

## Answer 14

```bash
if systemctl is-active --quiet cron; then
    echo "Cron is active"
else
    echo "Cron is not active"
fi
```

## Answer 15

```bash
#!/usr/bin/env bash

URL="http://127.0.0.1:8000/health"

if curl -fsS --max-time 5 "$URL" > /dev/null; then
    echo "Application is healthy"
else
    echo "Application health check failed"
    exit 1
fi
```

---

# 15. Bash Interview Preparation Checklist

Before attending a Bash scripting interview, make sure you can explain and use these topics.

## Linux commands

- [ ] `ls`
- [ ] `cd`
- [ ] `pwd`
- [ ] `find`
- [ ] `grep`
- [ ] `awk`
- [ ] `sed`
- [ ] `sort`
- [ ] `uniq`
- [ ] `cut`
- [ ] `wc`
- [ ] `head`
- [ ] `tail`
- [ ] `df`
- [ ] `du`
- [ ] `free`
- [ ] `ps`
- [ ] `top`
- [ ] `systemctl`
- [ ] `journalctl`

## Bash scripting

- [ ] Shebang.
- [ ] Variables.
- [ ] User input.
- [ ] Positional parameters.
- [ ] Command substitution.
- [ ] Environment variables.
- [ ] Conditional statements.
- [ ] Case statements.
- [ ] For loops.
- [ ] While loops.
- [ ] Until loops.
- [ ] Functions.
- [ ] Arrays.
- [ ] File tests.
- [ ] String comparisons.
- [ ] Arithmetic operations.
- [ ] Input and output redirection.
- [ ] Pipes.
- [ ] Exit codes.
- [ ] Error handling.
- [ ] Debugging.
- [ ] Cron scheduling.

## DevOps practical skills

- [ ] Server health monitoring.
- [ ] Disk usage monitoring.
- [ ] Application health checks.
- [ ] Linux service monitoring.
- [ ] Docker container inspection.
- [ ] Log analysis.
- [ ] Backup automation.
- [ ] Scheduled automation.
- [ ] Script validation with ShellCheck.
- [ ] Git version control.

---

# 16. Recommended Interview Preparation Method

Follow this approach:

1. Understand the concept.
2. Practice the Linux command manually.
3. Write a small Bash script.
4. Execute the script.
5. Test invalid inputs.
6. Debug errors.
7. Explain the script in simple English.
8. Save useful scripts in GitHub.

Do not memorize answers without understanding the commands.

During a technical interview, the interviewer may change the requirements. Understanding the logic helps you adapt.

---

# 17. Final Takeaways

Bash scripting is useful for automating Linux administration and DevOps tasks.

The most important skills are:

- Writing readable scripts.
- Understanding Linux commands.
- Processing text and logs.
- Handling files.
- Using conditions and loops.
- Writing reusable functions.
- Checking exit codes.
- Handling expected failures.
- Troubleshooting scripts.
- Automating repetitive tasks safely.

**A good Bash script should be readable, predictable, testable, and safe to execute.**
