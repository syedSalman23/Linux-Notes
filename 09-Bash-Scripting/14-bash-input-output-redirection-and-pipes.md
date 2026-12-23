
# Bash Input/Output Redirection and Pipes

## 1. Introduction

When we execute a Linux command, it can receive input and produce output.

By default:

- Input comes from the keyboard.
- Normal output appears in the terminal.
- Error messages also appear in the terminal.

Bash provides two important features:

1. **Redirection** - Send command input or output somewhere else, such as a file.
2. **Pipes** - Send the output of one command directly to another command.

These features are commonly used in Linux administration, automation, log analysis, and DevOps scripts.

---

## 2. Standard Input, Output, and Error

Linux commands use three standard data streams.

| Stream | File Descriptor | Meaning | Default |
|---|---:|---|---|
| stdin | 0 | Standard input | Keyboard |
| stdout | 1 | Standard output | Terminal |
| stderr | 2 | Standard error | Terminal |

### 2.1 Standard Input (stdin)

Standard input is the data received by a command.

Example:

```bash
read -p "Enter your name: " username

echo "Hello, $username"
```

Here:

- `read` receives input from the keyboard.
- The entered value is stored in `username`.
- `echo` displays the result.

### 2.2 Standard Output (stdout)

Standard output is the normal result produced by a command.

Example:

```bash
echo "Linux is running"
```

Output:

```text
Linux is running
```

The message is sent to stdout.

### 2.3 Standard Error (stderr)

Standard error is used for error messages.

Example:

```bash
ls /directory-that-does-not-exist
```

You will see an error similar to:

```text
ls: cannot access '/directory-that-does-not-exist': No such file or directory
```

This message is sent to stderr.

### Important

stdout and stderr are separate streams.

This allows us to save normal output and error messages into different files.

---

## 3. Output Redirection

Output redirection sends command output into a file instead of displaying it in the terminal.

### 3.1 Redirect stdout using `>`

Syntax:

```bash
command > filename
```

Example:

```bash
echo "Linux learning" > output.txt
```

This creates `output.txt` and writes the message into it.

Check the file:

```bash
cat output.txt
```

Output:

```text
Linux learning
```

Important:

`>` overwrites an existing file.

Example:

```bash
echo "New content" > output.txt
```

The previous content is replaced.

Be careful when using `>` because it can erase existing file contents.

### 3.2 Append stdout using `>>`

Syntax:

```bash
command >> filename
```

Example:

```bash
echo "First line" > output.txt

echo "Second line" >> output.txt
```

Check:

```bash
cat output.txt
```

Output:

```text
First line
Second line
```

Difference:

| Operator | Meaning |
|---|---|
| `>` | Create or overwrite a file |
| `>>` | Create or append to a file |

### DevOps example

Save the current running processes:

```bash
ps aux > process-list.txt
```

Append another command's output:

```bash
date >> process-list.txt
```

Now the file contains the process list followed by the date.

---

## 4. Input Redirection

Input redirection sends data from a file into a command.

The `<` operator is used.

Syntax:

```bash
command < filename
```

Example:

```bash
cat < output.txt
```

The contents of `output.txt` are provided to `cat` through stdin.

Another example:

```bash
sort < names.txt
```

This reads the contents of `names.txt` and sorts them.

### Difference between input and output redirection

```bash
command < input.txt
```

Reads data from a file.

```bash
command > output.txt
```

Writes command output into a file.

---

## 5. Redirecting Standard Error

We can redirect only error messages using file descriptor `2`.

### 5.1 Redirect stderr using `2>`

Syntax:

```bash
command 2> error.txt
```

Example:

```bash
ls /directory-that-does-not-exist 2> error.txt
```

The error message is saved in `error.txt`.

Check:

```bash
cat error.txt
```

The error is saved instead of being displayed in the terminal.

### 5.2 Append stderr using `2>>`

Syntax:

```bash
command 2>> error.txt
```

Example:

```bash
ls /missing-directory-1 2> error.txt

ls /missing-directory-2 2>> error.txt
```

The first command creates or overwrites `error.txt`.

The second command appends another error message.

### Important operators

| Operator | Purpose |
|---|---|
| `>` | Redirect stdout and overwrite |
| `>>` | Redirect stdout and append |
| `2>` | Redirect stderr and overwrite |
| `2>>` | Redirect stderr and append |
| `<` | Redirect stdin from a file |

---

## 6. Redirecting Both stdout and stderr

Sometimes we need to save both normal output and error messages into one file.

Bash provides multiple ways to do this.

### 6.1 Using `> file 2>&1`

Example:

```bash
ls /etc /missing-directory > command.log 2>&1
```

Explanation:

- `>` redirects stdout to `command.log`.
- `2>&1` redirects stderr to the current destination of stdout.
- Both normal output and error messages go into the same file.

Check:

```bash
cat command.log
```

### 6.2 Using `&>`

Bash also supports:

```bash
command &> output.log
```

Example:

```bash
ls /etc /missing-directory &> output.log
```

This redirects both stdout and stderr into `output.log`.

### 6.3 Append both stdout and stderr

Using:

```bash
command >> output.log 2>&1
```

Or Bash shorthand:

```bash
command &>> output.log
```

Both append normal output and error messages.

### Important: Redirection order matters

Compare these commands:

Command 1:

```bash
ls /etc /missing-directory > output.log 2>&1
```

Both stdout and stderr go into `output.log`.

Command 2:

```bash
ls /etc /missing-directory 2>&1 > output.log
```

Here:

1. stderr is redirected to the original stdout destination.
2. stdout is then redirected to `output.log`.

As a result:

- Normal output goes into `output.log`.
- Error output goes to the original stdout destination, usually the terminal.

Remember:

```bash
command > file 2>&1
```

is the usual form when you want both streams in one file.

---

## 7. Sending Output to `/dev/null`

`/dev/null` is a special Linux device that discards anything written to it.

Think of it as a waste bin for command output.

### 7.1 Discard normal output

```bash
command > /dev/null
```

Example:

```bash
ls /etc > /dev/null
```

The command executes, but its normal output is discarded.

### 7.2 Discard error messages

```bash
command 2> /dev/null
```

Example:

```bash
ls /missing-directory 2> /dev/null
```

The error message is discarded.

### 7.3 Discard both stdout and stderr

```bash
command > /dev/null 2>&1
```

Example:

```bash
ls /etc /missing-directory > /dev/null 2>&1
```

Both normal output and error messages are discarded.

### DevOps use case

Sometimes a script needs to check whether a command exists without displaying an error.

Example:

```bash
if command -v docker > /dev/null 2>&1; then
    echo "Docker command is available"
else
    echo "Docker command is not available"
fi
```

Explanation:

- `command -v docker` checks whether the command is available.
- `> /dev/null` discards normal output.
- `2>&1` also redirects errors to the same destination.
- The `if` statement checks the command's exit status.

Note: Discarding output does not mean the command was successful. Always check its exit status when success matters.

---

## 8. Introduction to Pipes

A pipe sends the stdout of one command to the stdin of another command.

The pipe operator is:

```bash
|
```

Syntax:

```bash
command1 | command2
```

The output of `command1` becomes the input of `command2`.

### Example 1: List files and search

```bash
ls -l | grep ".txt"
```

Explanation:

- `ls -l` lists files.
- `|` passes the output to the next command.
- `grep ".txt"` searches for lines containing `.txt`.

### Example 2: Count files

```bash
ls | wc -l
```

Explanation:

- `ls` displays directory entries.
- `wc -l` counts the lines it receives.

This gives a quick count of the entries represented by `ls`.

For a more reliable count of regular files in the current directory, use:

```bash
find . -maxdepth 1 -type f | wc -l
```

### Example 3: Search Linux processes

```bash
ps aux | grep nginx
```

Explanation:

- `ps aux` displays running processes.
- `grep nginx` filters lines containing `nginx`.

Note: This may also show the `grep` command itself.

A common alternative is:

```bash
pgrep -a nginx
```

This searches for processes whose names match `nginx` and displays their command lines.

---

## 9. Combining Multiple Pipes

We can connect multiple commands using pipes.

Example:

```bash
ps aux | grep nginx | wc -l
```

Execution flow:

1. `ps aux` displays processes.
2. First pipe sends the output to `grep`.
3. `grep nginx` filters matching lines.
4. Second pipe sends the result to `wc -l`.
5. `wc -l` counts the matching lines.

Another example:

```bash
cat /etc/passwd | cut -d: -f1 | sort
```

Explanation:

- `cat` reads `/etc/passwd`.
- `cut -d: -f1` extracts the first field using `:` as the delimiter.
- `sort` sorts the extracted names.

A simpler way to write the same operation is:

```bash
cut -d: -f1 /etc/passwd | sort
```

You do not need `cat` when the command can read the file directly.

### Practical log analysis

Search for errors in a log:

```bash
grep -i "error" /var/log/syslog
```

Count matching error lines:

```bash
grep -i "error" /var/log/syslog | wc -l
```

Show only the first ten matching lines:

```bash
grep -i "error" /var/log/syslog | head -10
```

Note: On some Linux systems, the main system log may use a different file or be available through `journalctl`.

---

## 10. The `tee` Command

The `tee` command reads input and sends it to two places:

1. The terminal.
2. A file.

It is useful when you want to see command output and save it at the same time.

### 10.1 Save output using `tee`

Example:

```bash
ls -l | tee files.txt
```

The output is:

- Displayed in the terminal.
- Saved in `files.txt`.

### 10.2 Append output using `tee -a`

Example:

```bash
date | tee -a files.txt
```

The date is displayed in the terminal and appended to `files.txt`.

Difference:

| Command | Meaning |
|---|---|
| `tee file.txt` | Create or overwrite the file |
| `tee -a file.txt` | Append to the file |

### DevOps example

Capture Docker container information while viewing it:

```bash
docker ps -a | tee docker-containers.txt
```

Capture disk usage:

```bash
df -h | tee disk-usage.txt
```

### Important: Using `tee` with sudo

This command may fail:

```bash
sudo echo "example" > /etc/example.conf
```

Why?

The shell performs `>` redirection before `sudo` runs. The shell itself may not have permission to write to the file.

For a permitted administrative write, you can use:

```bash
echo "example" | sudo tee /etc/example.conf
```

Warning:

This overwrites the target file. Do not run this against an important system configuration file unless you understand the effect and have a backup.

To append instead:

```bash
echo "example" | sudo tee -a /etc/example.conf
```

---

## 11. Here Documents

A here document sends multiple lines of text to a command as standard input.

It uses `<<`.

Syntax:

```bash
command <<EOF
line 1
line 2
line 3
EOF
```

Example:

```bash
cat <<EOF
Welcome to Linux
Learning Bash
Learning DevOps
EOF
```

Output:

```text
Welcome to Linux
Learning Bash
Learning DevOps
```

The closing `EOF` must be on a line by itself.

### Use cases

Here documents are useful for:

- Passing multiple lines to a command.
- Creating small configuration files.
- Supplying input to scripts.
- Writing SQL statements for command-line database clients.

### Example: Create a sample file

```bash
cat <<EOF > sample.txt
Linux
Docker
Kubernetes
AWS
EOF
```

Check:

```bash
cat sample.txt
```

Important:

- `<<EOF` starts the here document.
- `EOF` ends it.
- `> sample.txt` redirects the command output into a file.
- Existing contents of `sample.txt` are overwritten.

### Quoted delimiter

Compare:

```bash
name="DevOps"

cat <<EOF
Hello $name
EOF
```

Output:

```text
Hello DevOps
```

Now use a quoted delimiter:

```bash
cat <<'EOF'
Hello $name
EOF
```

Output:

```text
Hello $name
```

When the delimiter is quoted, Bash does not expand variables or command substitutions inside the here document.

---

## 12. Here Strings

A here string sends one string to a command's standard input.

It uses:

```bash
<<<
```

Example:

```bash
grep "Linux" <<< "Linux is important for DevOps"
```

Output:

```text
Linux is important for DevOps
```

Another example:

```bash
read -r name <<< "Salman"

echo "$name"
```

Output:

```text
Salman
```

Difference:

| Feature | Here Document | Here String |
|---|---|---|
| Operator | `<<` | `<<<` |
| Input | Multiple lines | One string |
| Common use | Multi-line input | Single-line input |

A here string automatically adds a newline to the supplied string.

---

## 13. Pipeline Exit Status

When multiple commands are connected using pipes, we need to understand which command's exit status Bash reports.

Example:

```bash
command1 | command2
```

By default, the pipeline's exit status is the exit status of the last command.

Example:

```bash
false | true

echo $?
```

Output:

```text
0
```

Explanation:

- `false` returns exit status `1`.
- `true` returns exit status `0`.
- The last command is `true`.
- Therefore, the pipeline returns `0`.

This can hide failures in scripts.

### 13.1 Using `set -o pipefail`

To detect failures in a pipeline, use:

```bash
set -o pipefail
```

Now run:

```bash
false | true

echo $?
```

Output:

```text
1
```

With `pipefail`, a pipeline returns a non-zero status when a command in the pipeline fails. Specifically, it returns the status of the rightmost command that failed.

### Example: Reliable pipeline

```bash
set -o pipefail

cat missing-file.txt | grep "Linux"

echo "Pipeline exit status: $?"
```

The pipeline returns a non-zero status because `cat` fails, even though the final command is `grep`.

### 13.2 Checking individual pipeline exit statuses

Bash provides the `PIPESTATUS` array.

Example:

```bash
false | true | false

echo "${PIPESTATUS[@]}"
```

Output:

```text
1 0 1
```

Each value represents the exit status of one pipeline command, from left to right.

Important:

`PIPESTATUS` can change after another command runs. Save it immediately if you need to inspect it later.

Example:

```bash
false | true | false

statuses=("${PIPESTATUS[@]}")

echo "First command: ${statuses[0]}"
echo "Second command: ${statuses[1]}"
echo "Third command: ${statuses[2]}"
```

---

## 14. Common Redirection and Pipe Mistakes

### Mistake 1: Confusing `>` and `>>`

```bash
echo "New data" > file.txt
```

Overwrites existing content.

```bash
echo "New data" >> file.txt
```

Appends to existing content.

### Mistake 2: Using the wrong file descriptor

```bash
command 1> output.txt
```

Redirects stdout.

```bash
command 2> error.txt
```

Redirects stderr.

### Mistake 3: Assuming a pipe sends stderr

Normally:

```bash
command1 | command2
```

Only stdout from `command1` goes through the pipe.

stderr still goes to the terminal unless you redirect it.

To send both stdout and stderr through the pipe:

```bash
command1 2>&1 | command2
```

Example:

```bash
ls /etc /missing-directory 2>&1 | grep -i "cannot access"
```

The error output is sent to `grep`.

### Mistake 4: Ignoring pipeline failures

```bash
command1 | command2
```

By default, the pipeline status is based on the last command.

For reliable scripts:

```bash
set -o pipefail
```

### Mistake 5: Accidentally overwriting files

```bash
echo "Test" > important.txt
```

This replaces the contents of `important.txt`.

Use `>>` when you intend to append.

### Mistake 6: Forgetting spaces around redirection

Use:

```bash
command > output.txt
```

This is the clear and recommended style.

### Mistake 7: Using `cat` unnecessarily

Instead of:

```bash
cat file.txt | grep "Linux"
```

Use:

```bash
grep "Linux" file.txt
```

The second form is simpler.

### Mistake 8: Using `>` with sudo incorrectly

This may fail because the shell, not `sudo`, handles the redirection:

```bash
sudo echo "text" > /etc/example.conf
```

For an administrative write, use `sudo tee` only when the file modification is intended and safe:

```bash
echo "text" | sudo tee /etc/example.conf
```

---

## 15. Practical DevOps Examples

### Example 1: Save server information

```bash
{
    echo "Server information"
    date
    hostname
    uptime
    free -h
    df -h
} > server-report.txt
```

Explanation:

- `{ ...; }` groups commands in the current shell.
- All command output is redirected to `server-report.txt`.
- The file is overwritten each time the command runs.

Check:

```bash
cat server-report.txt
```

### Example 2: Capture health-check output and errors

```bash
curl -fsS http://127.0.0.1:8000/health > health-response.txt 2> health-error.txt
```

Explanation:

- `curl` sends an HTTP request.
- `-f` treats HTTP error responses as failures.
- `-s` suppresses the progress meter.
- `-S` still displays error messages.
- stdout is saved in `health-response.txt`.
- stderr is saved in `health-error.txt`.

Check the status:

```bash
echo $?
```

Remember to check this immediately after the command, before running another command.

### Example 3: Analyze service logs

Show recent Nginx logs containing errors:

```bash
sudo journalctl -u nginx --since "1 hour ago" | grep -i "error"
```

Count the matching lines:

```bash
sudo journalctl -u nginx --since "1 hour ago" | grep -i "error" | wc -l
```

The service name may differ on your system.

### Example 4: Save Docker information

```bash
docker ps -a | tee docker-status.log
```

This displays the container list and saves it.

Append the current date:

```bash
date | tee -a docker-status.log
```

### Example 5: Capture script output and errors

Suppose you have a script named `health-check.sh`.

Run:

```bash
bash health-check.sh > health-check.log 2>&1
```

Both normal output and errors are saved in `health-check.log`.

### Example 6: Search for failed SSH login messages

On systems using the system journal:

```bash
sudo journalctl | grep -i "failed password"
```

For a quick count:

```bash
sudo journalctl | grep -i "failed password" | wc -l
```

The exact log source and permissions depend on the Linux distribution and logging configuration.

### Example 7: Use a reliable pipeline in a script

```bash
#!/bin/bash

set -o pipefail

if journalctl -u nginx --no-pager | grep -qi "error"; then
    echo "Error messages found in Nginx logs"
else
    status=$?

    if [ "$status" -eq 1 ]; then
        echo "No matching error messages found"
    else
        echo "Log search failed with status: $status"
    fi
fi
```

Explanation:

- `set -o pipefail` detects failures in the pipeline.
- `grep -q` does not print matching lines.
- `grep -i` ignores uppercase and lowercase differences.
- grep returns `0` when it finds a match.
- grep returns `1` when it finds no match.
- Other non-zero statuses can indicate an error.

This example assumes `journalctl` is available and the current user can read the relevant service logs.

---

## 16. Hands-on Lab

Use a separate directory so that you do not accidentally modify important files.

### Step 1: Create a practice directory

```bash
mkdir -p ~/linux-redirection-lab

cd ~/linux-redirection-lab
```

Check:

```bash
pwd
```

### Step 2: Practice stdout redirection

```bash
echo "Linux" > output.txt

cat output.txt
```

### Step 3: Practice append redirection

```bash
echo "Docker" >> output.txt

echo "Kubernetes" >> output.txt

cat output.txt
```

Expected output:

```text
Linux
Docker
Kubernetes
```

### Step 4: Practice stderr redirection

```bash
ls /missing-directory 2> error.txt

cat error.txt
```

### Step 5: Practice separate stdout and stderr

Create a test file:

```bash
echo "This file exists" > existing.txt
```

Run:

```bash
ls existing.txt missing.txt > output.txt 2> error.txt
```

Check normal output:

```bash
cat output.txt
```

Check error output:

```bash
cat error.txt
```

You should see the existing file in `output.txt` and an error for the missing file in `error.txt`.

### Step 6: Practice redirecting both streams

```bash
ls existing.txt missing.txt > combined.txt 2>&1
```

Check:

```bash
cat combined.txt
```

Both normal output and the error should be in the same file.

### Step 7: Practice pipes

```bash
printf "Linux\nDocker\nAWS\nKubernetes\n" | grep "Docker"
```

### Step 8: Practice counting

```bash
printf "Linux\nDocker\nAWS\nKubernetes\n" | wc -l
```

### Step 9: Practice tee

```bash
date | tee date.txt
```

Append another date:

```bash
date | tee -a date.txt
```

Check:

```bash
cat date.txt
```

### Step 10: Practice here documents

```bash
cat <<EOF > technologies.txt
Linux
Docker
Kubernetes
Terraform
AWS
EOF
```

Check:

```bash
cat technologies.txt
```

### Step 11: Practice pipeline status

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

### Step 12: Review the practice directory

```bash
ls -l
```

You have now practiced input/output redirection, error handling, pipes, and output capture.

---

## 17. Interview Questions and Answers

### Q1. What is input/output redirection in Linux?

Redirection changes where a command receives input or sends output.

For example:

```bash
ls > output.txt
```

Saves normal output in a file.

### Q2. What is stdin?

stdin means standard input. Its file descriptor is `0`.

### Q3. What is stdout?

stdout means standard output. Its file descriptor is `1`.

### Q4. What is stderr?

stderr means standard error. Its file descriptor is `2`.

### Q5. What is the difference between `>` and `>>`?

`>` overwrites a file.

`>>` appends data to a file.

### Q6. How do you redirect error messages?

Use:

```bash
command 2> error.txt
```

### Q7. How do you redirect both stdout and stderr?

Use:

```bash
command > output.txt 2>&1
```

### Q8. What is `/dev/null`?

It is a special device that discards data written to it.

Example:

```bash
command > /dev/null 2>&1
```

### Q9. What is a pipe in Linux?

A pipe sends the stdout of one command to the stdin of another command.

Example:

```bash
ps aux | grep nginx
```

### Q10. What is the purpose of `tee`?

`tee` displays command output and saves it to a file at the same time.

Example:

```bash
df -h | tee disk-usage.txt
```

### Q11. What is a here document?

A here document provides multiple lines of input to a command using `<<`.

### Q12. What is a here string?

A here string provides a single string as command input using `<<<`.

### Q13. What does `set -o pipefail` do?

It makes a pipeline return a non-zero exit status when a command in the pipeline fails.

Without it, Bash normally reports the status of the last command in the pipeline.

### Q14. What does `2>&1` mean?

It redirects stderr to the current destination of stdout.

### Q15. What is the difference between `command > file 2>&1` and `command 2>&1 > file`?

In the first command, stdout and stderr both go to the file.

In the second command, stderr is connected to the original stdout destination, and only stdout goes to the file.

### Q16. Why is redirection useful in DevOps?

It helps to:

- Save application output.
- Capture script errors.
- Collect system information.
- Analyze logs.
- Build automation scripts.
- Troubleshoot failed commands.

---

## 18. Important Commands Summary

| Command | Purpose |
|---|---|
| `command > file` | Redirect stdout and overwrite |
| `command >> file` | Redirect stdout and append |
| `command < file` | Read input from a file |
| `command 2> file` | Redirect stderr |
| `command 2>> file` | Append stderr |
| `command > file 2>&1` | Redirect stdout and stderr |
| `command > /dev/null` | Discard stdout |
| `command 2> /dev/null` | Discard stderr |
| `command > /dev/null 2>&1` | Discard both streams |
| `command1 \| command2` | Connect commands using a pipe |
| `command \| tee file` | Display and save output |
| `command \| tee -a file` | Display and append output |
| `command <<EOF` | Provide multiple lines of input |
| `command <<< "text"` | Provide a single string as input |
| `set -o pipefail` | Detect failures in pipelines |
| `echo $?` | Display the previous command's exit status |
| `echo "${PIPESTATUS[@]}"` | Display individual pipeline exit statuses |

---

## 19. Key Takeaways

1. Linux commands use stdin, stdout, and stderr.
2. Their file descriptor numbers are `0`, `1`, and `2`.
3. Use `>` to overwrite a file and `>>` to append.
4. Use `2>` to capture error messages.
5. Use `2>&1` to redirect stderr to stdout's current destination.
6. Use `/dev/null` when output should be discarded.
7. Use pipes to connect commands.
8. Use `tee` to display and save output simultaneously.
9. Use here documents and here strings to provide input.
10. Use `set -o pipefail` to detect failures within pipelines.

**These are essential Bash skills for Linux administration, shell scripting, DevOps automation, and production troubleshooting.**

---

## 20. Next Topic

**Bash Functions and Code Reusability**

In the next document, we will learn:

- What functions are in Bash.
- How to create and call functions.
- Function arguments.
- Local and global variables.
- Returning values from functions.
- Reusing functions in DevOps automation scripts.
