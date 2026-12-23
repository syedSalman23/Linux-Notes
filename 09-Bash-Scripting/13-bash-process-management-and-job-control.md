
# Bash Process Management and Job Control

## 1. Introduction to Process Management and Job Control

When you execute a command in Linux, the operating system runs it as a process.

For example:

```bash
sleep 100
```

This starts a process that runs for 100 seconds.

By default, the command runs in the foreground. Your terminal waits for it to finish before accepting another command.

Bash provides job control features that allow you to:

- Run commands in the background.
- View running jobs.
- Pause and resume jobs.
- Move jobs between foreground and background.
- Wait for background processes to finish.
- Run multiple tasks in parallel.
- Handle process signals.

These features are useful in Linux administration and DevOps automation.

### Why Is This Important in DevOps?

DevOps engineers frequently need to:

- Run long-running commands without blocking a terminal.
- Execute multiple independent checks.
- Run background monitoring tasks.
- Wait for parallel jobs to finish.
- Manage scripts that start multiple processes.
- Troubleshoot processes that do not terminate correctly.

---

# 2. What Is a Process?

A process is a running instance of a program.

Examples:

- Running an Nginx web server.
- Executing a Python application.
- Running a Bash script.
- Executing a Docker command.
- Running a database server.

Every process has a Process ID (PID).

### Example

Run:

```bash
sleep 100
```

Open another terminal and run:

```bash
ps aux | grep '[s]leep 100'
```

Example output:

```text
ubuntu    2450  0.0  0.0  ... sleep 100
```

Here:

- `ubuntu` is the process owner.
- `2450` is an example PID.
- `sleep 100` is the running command.

The PID will be different on your system.

### Find a Process by Name

```bash
pgrep -a sleep
```

This displays matching process IDs and command lines.

### Display Process Information

```bash
ps -p 2450 -f
```

Replace `2450` with the actual PID.

---

# 3. Foreground Processes

A foreground process runs directly in the terminal.

The terminal waits for the command to complete.

### Example

```bash
sleep 30
```

The terminal remains occupied until the command finishes.

You cannot enter another command in that same terminal while it is running.

### Stop a Foreground Process

Press:

```text
CTRL + C
```

This normally sends SIGINT to the foreground process group.

The process may terminate if it handles the signal normally.

### Example

Run:

```bash
sleep 300
```

Press `CTRL + C`.

The command should stop.

### When Are Foreground Processes Useful?

Foreground execution is useful when:

- You want to see command output immediately.
- You are debugging a script.
- You need to monitor an application directly.
- You want to see errors as they happen.

---

# 4. Background Processes

A background process runs without keeping the terminal occupied.

To start a command in the background, use:

```bash
&
```

### Example

```bash
sleep 100 &
```

Example output:

```text
[1] 2500
```

The output commonly contains:

- `1`: Bash job number.
- `2500`: Process ID of the background job.

Both values are examples.

Your terminal becomes available for another command.

### Run Another Command

```bash
echo "Terminal is available"
```

The background process continues running.

### Check the Process

```bash
pgrep -a sleep
```

### Wait for the Process to Finish

You can wait for the background job:

```bash
wait
```

This waits for outstanding background jobs started by the current shell.

### Important

Running a command with `&` does not guarantee that it will survive terminal closure.

Terminal closure, SIGHUP handling, and process supervision affect what happens to background processes.

For long-running production applications, use an appropriate process manager such as systemd instead of relying on a terminal background job.

---

# 5. Understanding Job Numbers and Process IDs

Bash job control uses job numbers.

Linux process management uses PIDs.

These are different identifiers.

| Identifier | Meaning | Example |
|---|---|---|
| Job number | Identifies a job managed by the current shell | `%1` |
| PID | Identifies a Linux process | `2500` |

Example:

```bash
sleep 100 &
```

Output:

```text
[1] 2500
```

Here:

- Job number = `1`
- PID = `2500`

You can refer to the job using:

```bash
%1
```

You can refer to the process using:

```bash
2500
```

The job number is meaningful to the shell that started the job.

A PID is used by Linux process-management commands.

---

# 6. Understanding the jobs Command

The `jobs` command displays jobs started or controlled by the current shell.

### Example

Start two background jobs:

```bash
sleep 100 &
sleep 200 &
```

Display jobs:

```bash
jobs
```

Example output:

```text
[1]- Running    sleep 100 &
[2]+ Running    sleep 200 &
```

The exact job numbers and output may differ.

### Display Process IDs

```bash
jobs -l
```

Example output:

```text
[1]- 2500 Running    sleep 100 &
[2]+ 2501 Running    sleep 200 &
```

### Display Only Running Jobs

```bash
jobs -r
```

### Display Only Stopped Jobs

```bash
jobs -s
```

### Important

`jobs` only displays jobs known to the current shell.

It does not list every process running on the Linux system.

Use `ps`, `pgrep`, or `top` to inspect system processes.

---

# 7. Move a Process to the Background Using bg

The `bg` command resumes a stopped job in the background.

### Example

Start a foreground process:

```bash
sleep 300
```

Press:

```text
CTRL + Z
```

This normally suspends the foreground job and returns control to the shell.

Check:

```bash
jobs
```

Example output:

```text
[1]+ Stopped    sleep 300
```

Resume the job in the background:

```bash
bg
```

The job continues running in the background.

Check:

```bash
jobs
```

### Resume a Specific Job

```bash
bg %1
```

Here `%1` identifies job number 1.

### Important

`CTRL + Z` does not terminate a process.

It suspends the foreground job.

The `bg` command resumes it in the background.

---

# 8. Move a Background Process to the Foreground Using fg

The `fg` command brings a background or stopped job into the foreground.

### Example

Start a background process:

```bash
sleep 300 &
```

Check:

```bash
jobs
```

Bring the job to the foreground:

```bash
fg %1
```

The terminal now waits for the command.

Stop it using:

```text
CTRL + C
```

### Bring the Current Job to the Foreground

```bash
fg
```

This brings the current job to the foreground.

### Bring a Specific Job to the Foreground

```bash
fg %2
```

This brings job number 2 to the foreground.

---

# 9. Understanding the $! Variable

`$!` is a special Bash variable.

It contains the PID of the most recently started background process in the current shell.

### Example

```bash
sleep 100 &
```

Display the PID:

```bash
echo "$!"
```

Example output:

```text
2500
```

The actual PID will differ.

### Store the PID in a Variable

```bash
sleep 100 &
PID=$!

echo "Background process PID: $PID"
```

This is useful when a script needs to track a background process.

### Check the Process

```bash
ps -p "$PID" -f
```

### Wait for the Process

```bash
wait "$PID"
```

This waits for the specified background process.

### Important

Capture `$!` immediately after starting the background process.

Starting another background command changes the value of `$!`.

---

# 10. Understanding the wait Command

The `wait` command waits for a background process or job to finish.

It is especially useful when running multiple tasks in a Bash script.

### Example 1: Wait for All Background Jobs

```bash
sleep 3 &
sleep 5 &

echo "Waiting for background jobs..."

wait

echo "All background jobs finished."
```

The script waits until both jobs finish.

### Example 2: Wait for a Specific PID

```bash
sleep 5 &
PID=$!

echo "Started process: $PID"

wait "$PID"

echo "Process completed."
```

### Example 3: Capture the Exit Status

```bash
sleep 2 &
PID=$!

wait "$PID"
STATUS=$?

echo "Exit status: $STATUS"
```

Output:

```text
Exit status: 0
```

An exit status of `0` normally means success.

### Important

`wait` only waits for child processes or jobs that the current shell can manage.

It is not a general-purpose way to wait for any PID on the system.

---

# 11. Understanding Process Signals

A signal is a notification sent to a process.

Signals are used to control or communicate with processes.

Common signals include:

| Signal | Number | Purpose |
|---|---:|---|
| SIGHUP | 1 | Hangup notification. |
| SIGINT | 2 | Interrupt signal. |
| SIGQUIT | 3 | Quit signal. |
| SIGKILL | 9 | Forcefully terminates a process. |
| SIGTERM | 15 | Requests process termination. |
| SIGSTOP | 19 on common x86 Linux systems | Stops a process. |
| SIGCONT | 18 on common x86 Linux systems | Resumes a stopped process. |

Signal numbers can vary across architectures. Prefer signal names in scripts.

### Display Available Signals

```bash
kill -l
```

### Important Difference: SIGTERM and SIGKILL

**SIGTERM**

- Requests a process to terminate.
- Allows the process to perform cleanup.
- Can be handled or ignored by the process.

**SIGKILL**

- Forces a process to terminate.
- Cannot be caught or ignored.
- Does not allow normal application cleanup.

Use SIGTERM as the normal first choice when process termination is required.

SIGKILL should be reserved for cases where a process cannot be terminated through normal methods.

---

# 12. Understanding the kill Command

The `kill` command sends signals to processes.

Despite its name, it does not always terminate a process.

### Example 1: Send SIGTERM

```bash
kill -TERM 2500
```

This requests termination of PID 2500.

Replace the example PID with the correct process ID.

### Example 2: Send SIGINT

```bash
kill -INT 2500
```

This sends an interrupt signal.

### Example 3: Send SIGKILL

```bash
kill -KILL 2500
```

This forcefully terminates the process.

Use this only when appropriate.

### Example 4: Check Whether a Process Exists

```bash
kill -0 2500
```

Signal 0 does not send a normal termination signal.

It checks whether the process exists and whether the current user has permission to signal it.

A successful result does not guarantee that the process is healthy or functioning correctly.

### Example 5: Send SIGSTOP

```bash
kill -STOP 2500
```

This stops the process.

### Example 6: Send SIGCONT

```bash
kill -CONT 2500
```

This resumes a stopped process.

### Important Safety Rule

Before sending a signal:

1. Identify the correct process.
2. Verify its PID.
3. Check the process owner.
4. Understand what the process does.
5. Choose the appropriate signal.

Never send signals to arbitrary PIDs.

---

# 13. Understanding nohup

`nohup` runs a command while ignoring the SIGHUP signal.

It is commonly used when a command should continue running after the terminal session ends.

### Example

```bash
nohup sleep 300 &
```

Example output:

```text
[1] 2600
nohup: ignoring input and appending output to 'nohup.out'
```

The actual PID and output may differ.

By default, output is commonly written to:

```text
nohup.out
```

### Example: Redirect Output to a Specific File

```bash
nohup sleep 300 > sleep.log 2>&1 &
```

Explanation:

- `nohup`: Ignores SIGHUP.
- `sleep 300`: Command being executed.
- `>`: Redirects standard output.
- `sleep.log`: Output file.
- `2>&1`: Redirects standard error to standard output.
- `&`: Runs the command in the background.

### Check the Process

```bash
pgrep -a sleep
```

### Important

`nohup` does not provide full process supervision.

It does not automatically restart failed processes or provide service health management.

For production services, use systemd or another appropriate process manager.

---

# 14. Running Multiple Commands in the Background

Bash allows multiple commands to run in parallel.

### Example

```bash
sleep 3 &
sleep 5 &
sleep 2 &
```

All three commands run in the background.

Display jobs:

```bash
jobs -l
```

Wait for all:

```bash
wait
```

### Example With Messages

```bash
echo "Starting tasks"

sleep 3 &
echo "Task 1 started"

sleep 5 &
echo "Task 2 started"

sleep 2 &
echo "Task 3 started"

wait

echo "All tasks completed"
```

The commands run concurrently.

The completion time is approximately determined by the longest task, rather than the sum of all three durations.

---

# 15. Running Parallel Tasks in a Bash Script

Parallel execution is useful when tasks are independent.

### Example: Run Three Checks in Parallel

Create a script:

```bash
vi parallel-checks.sh
```

Add:

```bash
#!/bin/bash

echo "Starting checks..."

sleep 3 &
PID1=$!

sleep 5 &
PID2=$!

sleep 2 &
PID3=$!

echo "Started process IDs:"
echo "$PID1"
echo "$PID2"
echo "$PID3"

wait "$PID1"
STATUS1=$?

wait "$PID2"
STATUS2=$?

wait "$PID3"
STATUS3=$?

echo "Task 1 status: $STATUS1"
echo "Task 2 status: $STATUS2"
echo "Task 3 status: $STATUS3"

echo "All checks completed."
```

Run:

```bash
bash parallel-checks.sh
```

Example output:

```text
Starting checks...
Started process IDs:
2601
2602
2603
Task 1 status: 0
Task 2 status: 0
Task 3 status: 0
All checks completed.
```

The PIDs are examples.

### Explanation

1. Three background processes are started.
2. Their PIDs are saved.
3. The script waits for each process.
4. Exit statuses are collected.
5. The script prints the results.

### Important

If one task fails, the script still waits for the remaining tasks.

The script should inspect each exit status and decide whether the overall operation succeeded.

---

# 16. Practical DevOps Example: Check Multiple Services

A DevOps engineer may need to check whether several services are active.

Create:

```bash
vi check-services.sh
```

Add:

```bash
#!/bin/bash

services=("ssh" "cron")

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

for service in "${services[@]}"
do
    check_service "$service"
done
```

Run:

```bash
bash check-services.sh
```

Example output:

```text
ssh: ACTIVE
cron: ACTIVE
```

The actual output depends on your machine.

### Explanation

- `services` stores the service names.
- The function checks one service.
- `systemctl is-active` checks service state.
- The loop checks each service.
- No service is started, stopped, or restarted.

This is a simple example of read-only service monitoring.

---

# 17. Practical DevOps Example: Run Independent Checks in Parallel

Create:

```bash
vi system-checks.sh
```

Add:

```bash
#!/bin/bash

check_disk() {
    echo "Checking disk usage..."
    df -h /
}

check_memory() {
    echo "Checking memory..."
    free -h
}

check_uptime() {
    echo "Checking uptime..."
    uptime
}

check_disk &
PID1=$!

check_memory &
PID2=$!

check_uptime &
PID3=$!

wait "$PID1"
STATUS1=$?

wait "$PID2"
STATUS2=$?

wait "$PID3"
STATUS3=$?

if [ "$STATUS1" -eq 0 ] &&
   [ "$STATUS2" -eq 0 ] &&
   [ "$STATUS3" -eq 0 ]
then
    echo "All system checks completed successfully."
else
    echo "One or more system checks failed."
    exit 1
fi
```

Run:

```bash
bash system-checks.sh
```

### Explanation

Three independent checks run in the background:

- Disk usage.
- Memory usage.
- System uptime.

The script waits for all checks and evaluates their exit statuses.

This is useful when independent monitoring tasks can run concurrently.

---

# 18. Background Processes and Terminal Sessions

A normal background job is still associated with the shell that started it.

For example:

```bash
sleep 300 &
```

This starts a background job, but it does not guarantee that the process survives when the terminal closes.

### Why?

When a terminal session ends, the shell may receive SIGHUP and send it to its jobs.

The exact behavior depends on the shell and process setup.

### Use nohup When Appropriate

```bash
nohup sleep 300 > sleep.log 2>&1 &
```

This ignores SIGHUP for the launched command.

### Use systemd for Production Services

For applications that must:

- Start automatically at boot.
- Restart after failure.
- Run independently of a terminal.
- Have managed logs and status.

Use a service manager such as systemd.

Do not use `nohup` as a replacement for proper production service management.

---

# 19. Understanding Disown

The `disown` command removes a job from Bash's job table.

It can also prevent Bash from sending SIGHUP to a job when the shell exits.

### Example

Start a background job:

```bash
sleep 300 &
```

Display jobs:

```bash
jobs
```

Remove the job from the shell's job table:

```bash
disown %1
```

Check:

```bash
jobs
```

The job is no longer listed as a managed job in that shell.

### Example: Keep the Job in the Job Table but Remove SIGHUP Handling

```bash
sleep 300 &
```

Then:

```bash
disown -h %1
```

This marks the job so Bash does not send it SIGHUP when the shell exits.

### Important

`disown` does not provide process supervision.

It does not guarantee that the process survives every session or system event.

---

# 20. Understanding Process Exit Status

A process returns an exit status when it finishes.

Common convention:

| Exit status | Meaning |
|---|---|
| `0` | Success. |
| Non-zero | Failure or another condition. |

### Example

```bash
true
echo "$?"
```

Output:

```text
0
```

Now run:

```bash
false
echo "$?"
```

Output:

```text
1
```

### Check Background Process Exit Status

```bash
sleep 2 &
PID=$!

wait "$PID"
STATUS=$?

echo "Exit status: $STATUS"
```

The script waits for the background process and stores its exit status.

### Important

`$?` contains the exit status of the most recently executed command.

Capture it immediately after the command whose status you want to inspect.

---

# 21. Common Process Management Mistakes

## Mistake 1: Confusing Job Number With PID

Incorrect assumption:

```text
%1 = PID 1
```

Correct:

- `%1` is a Bash job reference.
- A PID is a Linux process identifier.

## Mistake 2: Using jobs to Find Every Linux Process

Incorrect:

```bash
jobs
```

This does not list all processes.

Use:

```bash
ps aux
```

or:

```bash
pgrep -a process_name
```

## Mistake 3: Assuming & Makes a Process Permanent

Incorrect assumption:

```bash
my-app &
```

The process is guaranteed to survive terminal closure.

Correct:

`&` only starts a background job.

Use a process manager such as systemd for production services.

## Mistake 4: Using SIGKILL First

Avoid immediately using:

```bash
kill -9 PID
```

Prefer a graceful termination request when appropriate:

```bash
kill -TERM PID
```

Give the process time to exit and verify its status.

## Mistake 5: Forgetting to Wait for Background Tasks

If a script starts background tasks but does not wait for them, it may exit before they complete.

Use:

```bash
wait
```

or wait for specific PIDs.

## Mistake 6: Not Capturing the PID Immediately

Example:

```bash
sleep 100 &
PID=$!

sleep 200 &

echo "$PID"
```

This is fine because the first PID was saved immediately.

Do not wait until after starting another background process to capture the first process's PID.

## Mistake 7: Running Too Many Tasks in Parallel

Starting hundreds of processes at once can consume:

- CPU.
- Memory.
- File descriptors.
- Network connections.
- Disk I/O.

Use controlled concurrency for large automation workloads.

---

# 22. Useful Process Management Commands

| Command | Purpose |
|---|---|
| `ps aux` | Displays running processes. |
| `pgrep -a name` | Finds processes by name. |
| `jobs` | Displays jobs managed by the current shell. |
| `jobs -l` | Displays jobs with PIDs. |
| `jobs -r` | Displays running jobs. |
| `jobs -s` | Displays stopped jobs. |
| `bg` | Resumes a stopped job in the background. |
| `fg` | Brings a job to the foreground. |
| `command &` | Starts a command in the background. |
| `echo "$!"` | Displays the latest background process PID. |
| `wait` | Waits for background jobs. |
| `kill -TERM PID` | Requests process termination. |
| `kill -KILL PID` | Forcefully terminates a process. |
| `kill -STOP PID` | Stops a process. |
| `kill -CONT PID` | Resumes a stopped process. |
| `kill -0 PID` | Checks process existence and signal permission. |
| `kill -l` | Lists available signals. |
| `nohup command &` | Runs a command while ignoring SIGHUP. |
| `disown` | Removes a job from Bash job control. |
| `wait PID` | Waits for a specific child process. |
| `top` | Displays live process information. |

---

# 23. Practical Exercises

Complete these exercises in your Ubuntu environment.

## Exercise 1: Run a Foreground Process

Run:

```bash
sleep 100
```

Requirements:

- Observe that the terminal is occupied.
- Press CTRL+C.
- Explain what happened.

## Exercise 2: Run a Background Process

Run:

```bash
sleep 100 &
```

Requirements:

- Identify the job number.
- Identify the PID.
- Run another command.
- Check the process using `pgrep`.

## Exercise 3: Understand jobs

Start two background jobs:

```bash
sleep 100 &
sleep 200 &
```

Run:

```bash
jobs
jobs -l
jobs -r
```

Requirements:

- Identify each job.
- Identify each PID.
- Explain the difference between `jobs` and `ps`.

## Exercise 4: Practice bg and fg

Run:

```bash
sleep 300
```

Press:

```text
CTRL + Z
```

Then run:

```bash
jobs
bg
jobs
fg
```

Requirements:

- Understand suspension.
- Resume the process in the background.
- Bring it back to the foreground.
- Stop it using CTRL+C.

## Exercise 5: Understand $!

Run:

```bash
sleep 100 &
PID=$!

echo "$PID"
ps -p "$PID" -f
```

Requirements:

- Explain `$!`.
- Explain the stored PID.
- Verify that the process exists.

## Exercise 6: Practice wait

Run:

```bash
sleep 3 &
PID=$!

wait "$PID"

echo "Process completed"
```

Requirements:

- Explain why the script waits.
- Display the exit status.

## Exercise 7: Run Multiple Background Tasks

Run:

```bash
sleep 3 &
sleep 5 &
sleep 2 &

wait

echo "All tasks completed"
```

Requirements:

- Explain how the tasks run.
- Observe the approximate total duration.
- Explain why the total is not normally the sum of all durations.

## Exercise 8: Practice Process Signals

Start:

```bash
sleep 300 &
PID=$!
```

Send SIGSTOP:

```bash
kill -STOP "$PID"
```

Check:

```bash
ps -o pid,stat,cmd -p "$PID"
```

Resume:

```bash
kill -CONT "$PID"
```

Terminate gracefully:

```bash
kill -TERM "$PID"
```

Verify:

```bash
ps -p "$PID"
```

The process should normally disappear after termination.

## Exercise 9: Practice nohup

Run:

```bash
nohup sleep 100 > sleep.log 2>&1 &
```

Requirements:

- Identify the PID.
- Inspect the output file.
- Understand why nohup is used.
- Stop your test process using its verified PID.

## Exercise 10: Build a Parallel Script

Create a script that:

- Starts three independent checks in the background.
- Saves each PID.
- Waits for all three tasks.
- Captures exit statuses.
- Displays whether all tasks succeeded.

Use harmless commands such as:

```bash
date
uptime
free -h
```

## Exercise 11: Build a Service Status Checker

Create a script that checks:

- SSH.
- Cron.

Requirements:

- Use `systemctl is-active`.
- Check both services.
- Display ACTIVE or NOT ACTIVE.
- Do not start, stop, or restart services.

## Exercise 12: Compare Foreground and Background Execution

Run the same harmless command in both modes:

```bash
sleep 5
```

```bash
sleep 5 &
```

Requirements:

- Compare terminal behavior.
- Explain when background execution is useful.

---

# 24. Bash Process Management Interview Questions

### 1. What is a process?

A process is a running instance of a program.

### 2. What is a foreground process?

A process that runs directly in the terminal and occupies it until it completes or is interrupted.

### 3. What is a background process?

A process started without keeping the terminal occupied.

### 4. How do you run a command in the background?

Use `&`:

```bash
sleep 100 &
```

### 5. What is a PID?

PID means Process ID. It uniquely identifies a process while that process exists.

### 6. What is a Bash job number?

A job number identifies a job managed by the current shell.

### 7. What is the jobs command?

It displays background and stopped jobs managed by the current shell.

### 8. What is the difference between jobs and ps?

`jobs` displays jobs known to the current shell.

`ps` displays process information from the operating system.

### 9. What is bg?

It resumes a stopped job in the background.

### 10. What is fg?

It brings a background or stopped job into the foreground.

### 11. What does CTRL+Z do?

It normally suspends the current foreground job.

### 12. What does CTRL+C do?

It normally sends SIGINT to the foreground process group.

### 13. What is $!?

It contains the PID of the most recently started background process in the current shell.

### 14. What is wait?

It waits for background child processes or jobs to finish.

### 15. What is SIGTERM?

A signal requesting graceful process termination.

### 16. What is SIGKILL?

A signal that forcefully terminates a process and cannot be caught or ignored.

### 17. What is the difference between SIGTERM and SIGKILL?

SIGTERM allows a process to handle a termination request and perform cleanup.

SIGKILL forces termination without allowing normal cleanup.

### 18. What is nohup?

It runs a command while ignoring SIGHUP.

### 19. Does & guarantee that a process survives terminal closure?

No. It only starts a background job.

### 20. What is disown?

It removes a job from Bash's job table and can prevent Bash from sending it SIGHUP when the shell exits.

### 21. Why is wait important in automation?

It ensures that background tasks finish before the script continues or exits.

### 22. How do you run multiple tasks in parallel?

Start each task with `&`, save its PID, and use `wait` to collect completion status.

### 23. How do you check whether a process exists?

For example:

```bash
kill -0 PID
```

or:

```bash
pgrep -a process_name
```

### 24. What is process supervision?

Process supervision means managing an application's lifecycle, including starting it, monitoring it, and handling failures.

systemd is a common Linux process and service manager.

### 25. Why should production services use systemd instead of a simple background command?

systemd provides service management, startup configuration, logging integration, and restart policies.

---

# 25. Important Points to Remember

- A process is a running instance of a program.
- Every running process has a PID.
- Bash job numbers and Linux PIDs are different.
- `&` starts a command in the background.
- `jobs` displays jobs managed by the current shell.
- `bg` resumes a stopped job in the background.
- `fg` brings a job into the foreground.
- CTRL+Z suspends the foreground job.
- CTRL+C normally sends SIGINT.
- `$!` stores the latest background process PID.
- `wait` waits for background child processes or jobs.
- SIGTERM requests graceful termination.
- SIGKILL forces termination.
- `nohup` ignores SIGHUP.
- `disown` removes a job from Bash job control.
- Parallel execution can reduce total execution time for independent tasks.
- Always capture and check process exit statuses.
- Do not start too many parallel processes without controlling resource usage.
- Use systemd for properly managed production services.

---

# Next Topic

**Bash Input/Output Redirection and Pipes**

You will learn:

- Standard input (stdin).
- Standard output (stdout).
- Standard error (stderr).
- File descriptor numbers.
- Output redirection using `>` and `>>`.
- Input redirection using `<`.
- Error redirection using `2>`.
- Redirecting stdout and stderr together.
- Pipes using `|`.
- Using `tee`.
- Combining commands with redirection.
- Practical DevOps log-processing examples.
