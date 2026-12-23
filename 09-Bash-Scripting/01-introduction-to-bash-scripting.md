
# Introduction to Bash Scripting

## 1. What Is Bash?

Bash stands for **Bourne Again Shell**.

It is a command-line shell commonly used in Linux systems.

Bash allows users to interact with the operating system by executing commands.

For example:

```bash
whoami
pwd
ls
date
```

We normally execute these commands one by one in the terminal.

Bash scripting allows us to save multiple commands in a file and execute them together.

This file is called a **Bash script**.

## 2. What Is Bash Scripting?

Bash scripting is the process of writing Linux commands inside a file and executing that file using the Bash shell.

For example, imagine you need to perform these tasks every day:

1. Check the current user.
2. Check the server hostname.
3. Check disk usage.
4. Check memory usage.
5. Display the current date.

You can execute each command manually.

Or you can write a Bash script that performs all these tasks automatically.

Example:

```bash
#!/usr/bin/env bash

echo "Server Information"

echo "Current User:"
whoami

echo "Hostname:"
hostname

echo "Disk Usage:"
df -h

echo "Memory Usage:"
free -h

echo "Current Date:"
date
```

Instead of executing every command separately, you can execute the script.

## 3. Why Do DevOps Engineers Use Bash Scripting?

Bash scripting is useful for automating repetitive Linux administration tasks.

Common DevOps use cases include:

| Use case | Example |
|---|---|
| Server monitoring | Check CPU, memory, and disk usage |
| Log monitoring | Search application logs for errors |
| Backup automation | Create backups of important files |
| User management | Create users and groups |
| Application deployment | Execute deployment commands |
| Service monitoring | Check whether services are running |
| Docker automation | Execute Docker commands |
| Disk monitoring | Alert when disk usage is high |
| AWS automation | Execute AWS CLI commands |
| Scheduled tasks | Run scripts using cron |

### Example: Disk Usage Monitoring

A DevOps Engineer may need to check disk usage regularly.

Instead of manually running:

```bash
df -h
```

A script can display the disk usage automatically.

Later, we can improve this script to send an alert when disk usage exceeds a specific threshold.

## 4. What Is a Shell?

A shell is a program that accepts commands and passes them to the operating system for execution.

Examples of Linux shells:

| Shell | Description |
|---|---|
| Bash | Bourne Again Shell |
| sh | Traditional Unix shell interface; implementation varies |
| Zsh | Z Shell |
| Fish | Friendly Interactive Shell |
| Ksh | Korn Shell |

Check the current user's configured login shell:

```bash
echo "$SHELL"
```

Check which shell is currently running:

```bash
ps -p $$
```

Check whether Bash is installed:

```bash
bash --version
```

Find the Bash executable:

```bash
command -v bash
```

## 5. Shell vs Bash Scripting

These terms are related but not identical.

**Shell:**

A program that provides an interface for executing commands.

**Bash:**

A particular shell commonly available on Linux.

**Bash scripting:**

Writing a series of commands in a file so Bash can execute them.

Example:

```bash
#!/usr/bin/env bash

echo "Hello from Bash"
```

This is a Bash script because it is intended to run using Bash.

## 6. What Is a Bash Script File?

A Bash script is a text file containing commands that can be executed by Bash.

A common file extension is:

```text
.sh
```

Example filenames:

```text
backup.sh
monitoring.sh
deployment.sh
disk-check.sh
```

The `.sh` extension is a naming convention. Bash does not require it.

## 7. Create Your First Bash Script

Let's create a basic Bash script.

### Step 1: Create a Project Directory

```bash
mkdir bash-practice
```

**Explanation:**

- `mkdir` creates a directory.
- `bash-practice` is the directory name.

### Step 2: Enter the Directory

```bash
cd bash-practice
```

### Step 3: Create a Script File

```bash
touch first-script.sh
```

**Explanation:**

- `touch` creates an empty file if it does not exist.
- `first-script.sh` is the file name.

### Step 4: Open the File

You can use Nano:

```bash
nano first-script.sh
```

Enter the following content:

```bash
#!/usr/bin/env bash

echo "Hello World"
echo "Welcome to Bash Scripting"
echo "Learning Linux Automation"
```

Save the file in Nano:

1. Press `Ctrl + O`.
2. Press `Enter`.
3. Press `Ctrl + X`.

### Step 5: Execute the Script Using Bash

```bash
bash first-script.sh
```

Expected output:

```text
Hello World
Welcome to Bash Scripting
Learning Linux Automation
```

This method runs the script using the Bash interpreter directly.

### Step 6: Execute the Script Directly

First, give the file execute permission:

```bash
chmod u+x first-script.sh
```

Then execute it:

```bash
./first-script.sh
```

Expected output:

```text
Hello World
Welcome to Bash Scripting
Learning Linux Automation
```

**Explanation:**

- `chmod` changes file permissions.
- `u+x` adds execute permission for the file owner.
- `./` means execute a file from the current directory.

You do not need to add the current directory to your PATH just to run a script using `./`.

## 8. Understanding the Shebang

A shebang is the first line of a script.

Example:

```bash
#!/usr/bin/env bash
```

It tells the operating system which interpreter should execute the script when you run it directly.

Another common example is:

```bash
#!/bin/bash
```

On Ubuntu, Bash is commonly available at `/bin/bash`.

The `/usr/bin/env bash` approach searches for Bash using the environment's PATH.

**Important:**

When you run:

```bash
bash first-script.sh
```

You explicitly choose Bash to execute the file.

When you run:

```bash
./first-script.sh
```

The operating system uses the script's shebang to identify its interpreter.

## 9. Understanding echo

`echo` displays text or variable values in the terminal.

Example:

```bash
echo "Hello World"
```

Output:

```text
Hello World
```

Display multiple messages:

```bash
echo "Linux"
echo "Docker"
echo "Kubernetes"
```

Display a blank line:

```bash
echo
```

Display the current user:

```bash
echo "$USER"
```

Display the current home directory:

```bash
echo "$HOME"
```

## 10. Understanding printf

`printf` is another command used to display formatted output.

Example:

```bash
printf "Hello World\n"
```

Output:

```text
Hello World
```

The `\n` represents a newline.

Example:

```bash
#!/usr/bin/env bash

printf "Server Information\n"
printf "Hostname: "
hostname

printf "Current User: "
whoami
```

`printf` is useful when you want predictable formatting in scripts.

For many scripts, prefer `printf` when formatting output matters.

## 11. Understanding Comments

Comments are notes written inside a script.

Bash does not execute comments as commands.

A single-line comment starts with `#`.

Example:

```bash
#!/usr/bin/env bash

# Display a welcome message
echo "Welcome to Linux"

# Display current user
whoami
```

Comments help other engineers understand what the script does.

Good comments explain the purpose of a command or a non-obvious decision.

Avoid adding comments that simply repeat obvious commands.

## 12. Understanding Variables

A variable stores a value that can be used later in a script.

Example:

```bash
#!/usr/bin/env bash

name="Salman"

echo "$name"
```

Output:

```text
Salman
```

### 12.1 Create a Variable

```bash
name="Linux"
```

This creates a variable named `name` and stores the value `Linux`.

### 12.2 Read a Variable

```bash
echo "$name"
```

Output:

```text
Linux
```

### 12.3 Important Variable Syntax

Correct:

```bash
name="Linux"
```

Incorrect:

```bash
name = "Linux"
```

Do not put spaces around `=` when assigning a Bash variable.

### 12.4 Multiple Variables

```bash
#!/usr/bin/env bash

name="Linux"
tool="Docker"
version="1.0"

echo "Operating System: $name"
echo "Tool: $tool"
echo "Version: $version"
```

Output:

```text
Operating System: Linux
Tool: Docker
Version: 1.0
```

## 13. Environment Variables

Environment variables are variables made available to processes through their environment.

Some commonly used variables are:

| Variable | Purpose |
|---|---|
| `$USER` | Current user's name |
| `$HOME` | Current user's home directory |
| `$PATH` | Directories searched for executable commands |
| `$SHELL` | User's configured login shell |
| `$PWD` | Current working directory |
| `$HOSTNAME` | Hostname, when exported in the environment |

Display an environment variable:

```bash
echo "$HOME"
```

Display all environment variables:

```bash
printenv
```

Display a specific environment variable:

```bash
printenv PATH
```

### Difference Between a Shell Variable and an Environment Variable

A normal shell variable belongs to the current shell.

An environment variable is exported so that child processes can receive it.

Example:

```bash
#!/usr/bin/env bash

name="Linux"

export TOOL="Docker"

bash -c 'echo "$TOOL"'
```

Expected output:

```text
Docker
```

The `TOOL` variable is exported, so the child Bash process can access it.

The normal `name` variable is not automatically available to the child process.

## 14. Display System Information Using a Script

Let's create a practical script that displays basic Linux server information.

Create a file:

```bash
nano system-info.sh
```

Add the following content:

```bash
#!/usr/bin/env bash

echo "================================"
echo "       LINUX SERVER INFO"
echo "================================"

echo

echo "Current User:"
whoami

echo

echo "Hostname:"
hostname

echo

echo "Current Date:"
date

echo

echo "Uptime:"
uptime

echo

echo "Disk Usage:"
df -h

echo

echo "Memory Usage:"
free -h

echo

echo "Current Directory:"
pwd

echo
echo "================================"
echo "       SCRIPT COMPLETED"
echo "================================"
```

Save the file.

Execute it:

```bash
bash system-info.sh
```

This script collects basic information about the Linux server.

It is a simple example of using existing Linux commands inside a Bash script.

## 15. Understanding Exit Status

When a command finishes, it returns an exit status.

An exit status tells us whether the command completed successfully or encountered an error.

Common convention:

| Exit status | Meaning |
|---|---|
| `0` | Success |
| Non-zero | Failure or another condition |

Example:

```bash
ls
echo $?
```

If `ls` succeeds, the output of `echo $?` is normally:

```text
0
```

Now try:

```bash
ls /directory-that-does-not-exist
echo $?
```

The command should return a non-zero status.

**Important:**

`$?` contains the exit status of the most recently executed command.

Therefore, check it immediately after the command you want to inspect.

Example:

```bash
mkdir test-directory
echo $?
```

This displays the exit status of `mkdir`.

## 16. Understanding Script Execution Methods

There are two common ways to execute a Bash script.

### Method 1: Execute Using Bash

```bash
bash script.sh
```

Advantages:

- No execute permission is required on the script file.
- You explicitly select Bash as the interpreter.

### Method 2: Execute Directly

```bash
chmod u+x script.sh
./script.sh
```

Advantages:

- The file can be run like an executable.
- The shebang determines the interpreter.

Both methods are commonly used.

## 17. Bash Syntax Validation

You can check a Bash script for syntax errors without running its commands.

Use:

```bash
bash -n script.sh
```

If Bash finds no syntax errors, it normally produces no output.

This does not guarantee that the script will behave correctly at runtime. It only checks syntax.

Example:

```bash
bash -n system-info.sh
```

## 18. Common Beginner Mistakes

### Mistake 1: Spaces Around Variable Assignment

Incorrect:

```bash
name = "Linux"
```

Correct:

```bash
name="Linux"
```

### Mistake 2: Forgetting Execute Permission

Trying to run:

```bash
./script.sh
```

may fail with `Permission denied` if the file does not have execute permission.

Check permissions:

```bash
ls -l script.sh
```

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Alternatively, run it with:

```bash
bash script.sh
```

### Mistake 3: Forgetting the Current Directory Prefix

Incorrect:

```bash
script.sh
```

Correct:

```bash
./script.sh
```

The current directory is not normally searched through PATH.

### Mistake 4: Wrong Interpreter

A script written for Bash may not work correctly when executed using a different shell.

Use the correct shebang:

```bash
#!/usr/bin/env bash
```

### Mistake 5: Forgetting Quotes Around Variable Values

For example:

```bash
name="Linux Server"
echo "$name"
```

Quoting variable expansions is a good habit. It helps prevent unexpected word splitting and filename expansion.

## 19. Practical Exercises

### Exercise 1: Create Your First Script

Create:

```text
hello.sh
```

Requirements:

1. Add a Bash shebang.
2. Display `Hello Linux`.
3. Display `I am learning Bash scripting`.
4. Execute the script.

### Exercise 2: Display User Information

Create:

```text
user-info.sh
```

Requirements:

1. Display the current username.
2. Display the home directory.
3. Display the current working directory.
4. Display the hostname.

Useful commands:

```bash
whoami
echo "$HOME"
pwd
hostname
```

### Exercise 3: Display Server Information

Create:

```text
server-info.sh
```

Requirements:

1. Display the hostname.
2. Display the current date.
3. Display system uptime.
4. Display disk usage.
5. Display memory usage.

### Exercise 4: Work with Variables

Create:

```text
variables.sh
```

Requirements:

1. Create a variable named `os`.
2. Store `Ubuntu` in it.
3. Create a variable named `tool`.
4. Store `Docker` in it.
5. Display both values.

### Exercise 5: Check Exit Status

Run:

```bash
mkdir bash-test
echo $?
```

Then run:

```bash
mkdir bash-test
echo $?
```

Tasks:

1. Observe the first exit status.
2. Observe the second exit status.
3. Explain why they may be different.

The second command normally fails because the directory already exists.

### Exercise 6: Validate a Script

Create a script and check it using:

```bash
bash -n script.sh
```

Tasks:

1. Run the syntax check.
2. Observe the output.
3. Introduce a simple syntax error.
4. Run the syntax check again.
5. Correct the error.

## 20. Interview Questions and Answers

### Q1. What is Bash?

Bash stands for Bourne Again Shell. It is a command-line shell commonly used in Linux.

### Q2. What is Bash scripting?

Bash scripting is writing Linux commands in a file and executing them using the Bash shell.

### Q3. Why do DevOps Engineers use Bash scripting?

They use it to automate repetitive tasks such as server monitoring, backups, log analysis, deployments, and system administration.

### Q4. What is a shebang?

A shebang is the first line of a script. It identifies the interpreter used when the script is executed directly.

Example:

```bash
#!/usr/bin/env bash
```

### Q5. What is the extension of a Bash script?

`.sh` is a common extension, but it is not mandatory.

### Q6. What does `chmod u+x` do?

It adds execute permission for the file owner.

### Q7. What is the difference between `bash script.sh` and `./script.sh`?

- `bash script.sh` explicitly runs the file using Bash.
- `./script.sh` executes the file directly using its shebang and requires execute permission.

### Q8. What is a variable in Bash?

A variable stores a value that can be reused in a script.

Example:

```bash
name="Linux"
```

### Q9. What is an environment variable?

An environment variable is a variable exported into the process environment so child processes can access it.

### Q10. What does `$?` represent?

It contains the exit status of the most recently executed command.

### Q11. What does exit status `0` mean?

It normally indicates successful command execution.

### Q12. How do you check a Bash script for syntax errors?

```bash
bash -n script.sh
```

### Q13. What is the difference between a shell and a Bash script?

A shell is a command interpreter. A Bash script is a file containing commands intended to be executed by Bash.

## 21. Important Commands Reference

| Command | Purpose |
|---|---|
| `bash --version` | Check Bash version |
| `command -v bash` | Find Bash executable |
| `echo "Hello"` | Display text |
| `printf "Hello\n"` | Display formatted text |
| `whoami` | Display current username |
| `hostname` | Display hostname |
| `date` | Display current date and time |
| `chmod u+x script.sh` | Add owner execute permission |
| `bash script.sh` | Execute script using Bash |
| `./script.sh` | Execute script directly |
| `bash -n script.sh` | Check script syntax |
| `echo $?` | Display last command's exit status |
| `printenv` | Display environment variables |

## 22. Key Takeaways

- Bash is a widely used Linux shell.
- Bash scripting helps automate repetitive tasks.
- A Bash script contains commands written in a file.
- The shebang identifies the interpreter for direct execution.
- Variables store reusable values.
- Environment variables can be passed to child processes.
- `echo` and `printf` display output.
- Comments help explain scripts.
- Exit status `0` normally indicates success.
- `bash -n` checks script syntax.
- Bash scripting is an important skill for DevOps Engineers.
