
# Introduction to Linux Processes

## 1. What Is a Process?

A process is a running instance of a program.

When you execute a command or start an application, Linux creates a process to run it.

Examples:

- Running `python3 app.py`
- Starting an Nginx web server
- Running a Docker container
- Executing a shell script
- Starting a MySQL database server

Each process has a unique Process ID (PID).

### Example

Run:

```bash
sleep 100
```

This starts a process that waits for 100 seconds.

Open another terminal and run:

```bash
ps aux | grep sleep
```

You should see the running `sleep` process.

---

## 2. Program vs Process

These two terms are different.

| Program | Process |
|---|---|
| A set of instructions stored in a file | A running instance of a program |
| Exists on disk | Exists while executing |
| Does not necessarily consume runtime CPU | Uses system resources while running |

Example:

- `python3` is a program.
- Running `python3 app.py` creates a process.

You can start the same program multiple times. Each execution can create a separate process.

---

## 3. What Is a PID?

PID stands for Process ID.

Linux assigns a unique process ID to each running process at a given time.

To display running processes:

```bash
ps aux
```

Example output:

```text
USER       PID  %CPU %MEM COMMAND
root         1   0.0  0.5 /sbin/init
ubuntu    1234   1.2  2.0 python3 app.py
ubuntu    1250   0.0  0.1 sleep 100
```

The PID identifies a process.

To find a process by name:

```bash
pgrep sleep
```

To display process details:

```bash
ps -p PID -f
```

Replace `PID` with the actual process ID.

---

## 4. What Is PPID?

PPID stands for Parent Process ID.

A process can create another process. The process that creates another is called the parent process.

The newly created process is called the child process.

Example:

```text
Parent Process
      |
      +---- Child Process 1
      |
      +---- Child Process 2
```

To view PID and PPID:

```bash
ps -eo pid,ppid,cmd
```

Example output:

```text
PID   PPID  CMD
1     0     /sbin/init
1200  1100  bash
1250  1200  sleep 100
```

Here, process `1200` is the parent of process `1250`.

---

## 5. Foreground and Background Processes

Linux processes can run in the foreground or background.

### Foreground Process

A foreground process runs in the terminal and normally occupies that terminal until it finishes or is stopped.

Example:

```bash
sleep 100
```

The terminal waits while the command runs.

### Background Process

A background process runs without occupying the terminal in the same way.

Use `&` at the end of a command:

```bash
sleep 100 &
```

Linux starts the process in the background and returns control to the shell.

Check background jobs:

```bash
jobs
```

Example output:

```text
[1]+ Running sleep 100 &
```

### Move a Running Foreground Process to the Background

First, start:

```bash
sleep 100
```

Press:

```text
Ctrl + Z
```

This suspends the foreground job.

Then run:

```bash
bg
```

The suspended job continues in the background.

### Bring a Background Job to the Foreground

```bash
fg
```

If multiple jobs exist:

```bash
fg %1
```

Here, `%1` refers to job number 1.

**Important:** Backgrounding a process does not automatically make it a persistent service. A process associated with a terminal may still be affected when the terminal closes.

---

## 6. Important Linux Process States

Linux processes can have different states.

Common process states:

| State | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep |
| T | Stopped or traced |
| Z | Zombie |

### Running (R)

The process is currently running or waiting for CPU time.

### Sleeping (S)

The process is waiting for an event or resource.

Sleeping processes are common and are not necessarily a problem.

### Uninterruptible Sleep (D)

The process is waiting for certain kernel operations, commonly related to I/O.

A process stuck in D state may indicate a storage or I/O problem.

### Stopped (T)

The process has been stopped, for example by a job-control signal.

### Zombie (Z)

A zombie is a process that has finished execution but whose parent has not yet collected its exit status.

A zombie does not continue executing application code.

---

## 7. Check Process Information

### Display all processes

```bash
ps aux
```

### Display processes in a tree

```bash
pstree
```

If `pstree` is not installed on Ubuntu:

```bash
sudo apt install psmisc
```

### Display processes for the current terminal

```bash
ps
```

### Display process details by PID

```bash
ps -p 1234 -f
```

Replace `1234` with the actual PID.

### Find a process by name

```bash
pgrep nginx
```

### Display matching process names and commands

```bash
pgrep -a nginx
```

### Search using ps and grep

```bash
ps aux | grep nginx
```

Note: This can also show the `grep` command itself. `pgrep` is often more convenient for process-name searches.

---

## 8. Understanding the top Command

The `top` command displays real-time system and process information.

Run:

```bash
top
```

It displays information such as:

- System uptime
- Number of users
- CPU usage
- Memory usage
- Running processes
- Process IDs
- Process resource consumption

Important keys inside `top`:

| Key | Purpose |
|---|---|
| `q` | Quit |
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `k` | Send a signal to a process |
| `1` | Show CPU usage per core |

To display a specific process:

```bash
top -p 1234
```

Replace `1234` with the process ID.

---

## 9. Understanding the htop Command

`htop` is an interactive process-monitoring tool.

It provides a more user-friendly interface than `top`.

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install htop
```

Run:

```bash
htop
```

Features:

- Interactive process monitoring
- CPU usage visualization
- Memory usage visualization
- Process search
- Process filtering
- Process sorting

Press `F10` or `q` to exit.

---

## 10. CPU and Memory Usage of Processes

### Display processes sorted by CPU usage

```bash
ps aux --sort=-%cpu
```

### Display processes sorted by memory usage

```bash
ps aux --sort=-%mem
```

### Display the top 10 CPU-consuming processes

```bash
ps aux --sort=-%cpu | head
```

### Display the top 10 memory-consuming processes

```bash
ps aux --sort=-%mem | head
```

These commands help identify applications consuming significant system resources.

**DevOps example:**

If an application is consuming excessive CPU on an EC2 instance, you can inspect the running processes before deciding what troubleshooting action is appropriate.

---

## 11. Process Signals

Linux uses signals to communicate with processes.

Signals can request a process to stop, continue, or handle another event.

Important signals:

| Signal | Number | Purpose |
|---|---:|---|
| SIGTERM | 15 | Requests a process to terminate |
| SIGKILL | 9 | Forces a process to terminate |
| SIGINT | 2 | Interrupts a process |
| SIGHUP | 1 | Hangup signal; often used by services to reload configuration when supported |
| SIGSTOP | 19 on many architectures | Stops a process |
| SIGCONT | 18 on many architectures | Continues a stopped process |

Signal numbers can vary across architectures. Signal names are more portable.

### Send SIGTERM

```bash
kill -15 PID
```

This requests the process to terminate gracefully.

### Send SIGKILL

```bash
kill -9 PID
```

This forcibly terminates the process.

### Send SIGSTOP

```bash
kill -STOP PID
```

This stops the process.

### Send SIGCONT

```bash
kill -CONT PID
```

This continues a stopped process.

**Important:**

Always prefer graceful termination with SIGTERM when appropriate.

Use SIGKILL only when necessary because the process cannot handle or clean up after it.

Never terminate an unknown production process without understanding its purpose and impact.

---

## 12. Kill a Process by Name

The `pkill` command sends a signal to processes matching a name or pattern.

Example:

```bash
pkill -15 sleep
```

This sends SIGTERM to matching processes named `sleep`.

To check matching processes first:

```bash
pgrep -a sleep
```

The `killall` command can also send signals to processes by name:

```bash
killall -15 sleep
```

Be careful: these commands may affect multiple matching processes.

---

## 13. What Is a Zombie Process?

A zombie process is a process that has completed execution, but its parent process has not yet collected its exit status.

A zombie:

- Has finished executing.
- Does not consume CPU by executing application code.
- Retains a process-table entry until its parent collects its status.

Check for zombie processes:

```bash
ps aux | awk '$8 ~ /Z/'
```

Display process state and parent PID:

```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
```

### How to investigate a zombie

1. Identify the zombie PID.
2. Identify its parent PID.
3. Inspect the parent process.
4. Investigate why the parent is not collecting child exit statuses.

Example:

```bash
ps -o pid,ppid,stat,cmd -p ZOMBIE_PID
```

A zombie cannot be removed by sending SIGKILL to the zombie itself because it has already exited.

The parent process normally needs to collect its exit status.

---

## 14. What Is a Daemon Process?

A daemon is a background process that provides a service or performs work without requiring an interactive terminal.

Examples:

- SSH server
- Cron service
- Web server
- Database server

Common examples:

| Daemon | Purpose |
|---|---|
| `sshd` | Handles SSH connections |
| `cron` | Runs scheduled jobs |
| `systemd` | Manages system services and processes |
| `nginx` | Web server and reverse proxy |
| `mysqld` | MySQL database server |

A daemon is not necessarily the same thing as a systemd service. A service is a managed unit, and its main process may run as a daemon or in the foreground.

---

## 15. Process vs Service

A process and a service are related but different concepts.

| Process | Service |
|---|---|
| A running instance of a program | A system-managed unit that provides functionality |
| Identified by PID | Commonly managed through systemd |
| Can be started from a terminal | Often starts automatically or on demand |
| Monitored with `ps` or `top` | Managed with `systemctl` |

Example:

Nginx can run as a process and be managed as a systemd service.

Check Nginx service:

```bash
sudo systemctl status nginx
```

Check Nginx processes:

```bash
ps aux | grep nginx
```

---

## 16. Practical DevOps Scenario

### Scenario: Application Consuming High CPU

You deployed an application on an Ubuntu EC2 instance.

Users report that the application is responding slowly.

Your first step should be to investigate system and process resource usage.

### Step 1: Check CPU and memory

```bash
top
```

### Step 2: List processes sorted by CPU usage

```bash
ps aux --sort=-%cpu | head
```

### Step 3: Identify the application PID

```bash
pgrep -a python
```

### Step 4: Inspect the process

```bash
ps -p PID -o pid,ppid,%cpu,%mem,stat,cmd
```

### Step 5: Investigate application logs and resource usage

Check the application logs, configuration, and relevant dependencies.

Do not immediately kill the process.

First understand why it is consuming resources.

---

## 17. Important Process Commands Reference

| Command | Purpose |
|---|---|
| `ps aux` | Display running processes |
| `ps -ef` | Display processes in full format |
| `ps -p PID -f` | Display details for a specific PID |
| `pgrep nginx` | Find process IDs by name |
| `pgrep -a nginx` | Find PIDs and command lines |
| `pstree` | Display process hierarchy |
| `top` | Monitor processes in real time |
| `htop` | Interactive process monitoring |
| `jobs` | Display current shell jobs |
| `bg` | Resume a stopped job in the background |
| `fg` | Bring a job to the foreground |
| `kill PID` | Send the default SIGTERM signal |
| `kill -9 PID` | Forcefully terminate a process |
| `pkill nginx` | Send a signal to matching processes |
| `nice` | Start a process with a specified scheduling priority |
| `renice` | Change the priority of a running process |

---

## 18. Interview Questions and Answers

### Q1. What is a Linux process?

A process is a running instance of a program. Every process has a Process ID (PID).

### Q2. What is PID?

PID stands for Process ID. It uniquely identifies a process while it exists.

### Q3. What is PPID?

PPID stands for Parent Process ID. It identifies the parent process that created a child process.

### Q4. What is the difference between a program and a process?

A program is stored instructions, while a process is an executing instance of that program.

### Q5. What is the difference between foreground and background processes?

A foreground process normally occupies the terminal. A background process runs without holding the terminal in the same way.

### Q6. What is the difference between SIGTERM and SIGKILL?

- SIGTERM requests graceful termination.
- SIGKILL forcibly terminates a process.

### Q7. What is a zombie process?

A zombie is a process that has finished execution but whose parent has not collected its exit status.

### Q8. What is a daemon?

A daemon is a background process that provides a service or performs tasks without an interactive terminal.

### Q9. How do you check CPU-consuming processes?

```bash
ps aux --sort=-%cpu | head
```

### Q10. How do you monitor Linux processes in real time?

```bash
top
```

Or:

```bash
htop
```

### Q11. What is the difference between a process and a service?

A process is a running program. A service is a managed unit that provides functionality and is commonly controlled using a service manager such as systemd.

---

## 19. Practical Exercises

Perform these exercises on your Linux machine.

### Exercise 1: Process Basics

1. Start a process using `sleep 300`.
2. Find its PID.
3. Display its PID and PPID.
4. Check its process state.
5. Terminate it using SIGTERM.

Commands to explore:

```bash
sleep 300 &
pgrep -a sleep
ps -p PID -o pid,ppid,stat,cmd
kill -15 PID
```

Replace `PID` with the actual process ID.

### Exercise 2: Foreground and Background

1. Run `sleep 200` in the foreground.
2. Press Ctrl + Z.
3. Run `bg`.
4. Check the job using `jobs`.
5. Bring it back using `fg`.
6. Press Ctrl + C to stop it.

### Exercise 3: Process Monitoring

1. Run `top`.
2. Identify the CPU usage.
3. Identify the memory usage.
4. Find a process consuming high CPU.
5. Display the top 10 CPU-consuming processes using `ps`.

### Exercise 4: Process Troubleshooting

Imagine your application is consuming high CPU.

Write down:

1. Which command will you use to identify the process?
2. How will you find its PID?
3. How will you check its memory usage?
4. How will you inspect its parent process?
5. Why should you investigate before killing it?

---

## 20. Key Takeaways

- A process is a running instance of a program.
- Every process has a PID.
- PPID identifies the parent process.
- Processes can run in the foreground or background.
- Linux processes have different states.
- `ps`, `top`, and `htop` help monitor processes.
- Signals are used to communicate with processes.
- SIGTERM requests graceful termination.
- SIGKILL forces termination.
- A zombie process has already finished execution.
- Daemons provide background functionality.
- Services are commonly managed using systemd.

**DevOps Best Practice:** Always investigate process behavior, CPU usage, memory usage, and application logs before terminating a production process.
