
# Linux Process Management Commands

## 1. Introduction

Process management means monitoring, controlling, and managing running processes in Linux.

As a DevOps Engineer, you use process management when:

- Monitoring application processes.
- Troubleshooting high CPU usage.
- Identifying memory-consuming applications.
- Stopping unresponsive processes.
- Managing background jobs.
- Investigating application failures.

In this document, we will learn practical Linux process management commands.

---

## 2. Understanding the ps Command

The `ps` command displays information about running processes.

### Display processes in the current terminal

```bash
ps
```

### Display all processes

```bash
ps aux
```

### Display processes in full format

```bash
ps -ef
```

### Understanding ps aux output

```text
USER    PID   %CPU  %MEM   VSZ    RSS   TTY   STAT  START  TIME  COMMAND
```

| Column | Meaning |
|---|---|
| USER | User running the process |
| PID | Process ID |
| %CPU | CPU usage percentage |
| %MEM | Memory usage percentage |
| VSZ | Virtual memory size |
| RSS | Resident physical memory |
| TTY | Controlling terminal |
| STAT | Process state |
| START | Process start time |
| TIME | Accumulated CPU time |
| COMMAND | Command used to start the process |

### Display a specific process

```bash
ps -p 1234 -f
```

Replace `1234` with the actual PID.

### Display selected process columns

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,cmd
```

This is useful when troubleshooting application processes.

---

## 3. Finding Processes

Linux provides different commands to search for processes.

### Using pgrep

```bash
pgrep nginx
```

Displays the PIDs of processes matching `nginx`.

### Display PID and command

```bash
pgrep -a nginx
```

### Using pidof

```bash
pidof nginx
```

Displays the PIDs associated with the specified program name when available.

### Using ps and grep

```bash
ps aux | grep nginx
```

This searches the process output for the word `nginx`.

Note: The output may include the grep command itself.

---

## 4. Understanding the kill Command

The `kill` command sends a signal to a process.

Despite its name, it does not always terminate a process. The result depends on the signal sent.

### Basic syntax

```bash
kill PID
```

By default, this sends SIGTERM (15).

### Gracefully terminate a process

```bash
kill -15 PID
```

This requests the process to terminate.

### Forcefully terminate a process

```bash
kill -9 PID
```

This sends SIGKILL.

The process cannot catch or handle SIGKILL.

### Check whether a process exists

```bash
ps -p PID
```

### Important

Prefer SIGTERM first.

Use SIGKILL only when necessary.

Before sending a signal, verify that the PID belongs to the intended process.

Never kill an unknown production process.

---

## 5. Important Linux Signals

Signals are notifications sent to processes.

| Signal | Number on common Linux architectures | Purpose |
|---|---:|---|
| SIGHUP | 1 | Hangup; may trigger reload behavior if supported |
| SIGINT | 2 | Interrupt |
| SIGQUIT | 3 | Quit |
| SIGKILL | 9 | Force termination |
| SIGTERM | 15 | Graceful termination request |
| SIGSTOP | 19 | Stop process |
| SIGCONT | 18 | Continue stopped process |

Use signal names where possible because numeric values can vary across architectures.

### List available signals

```bash
kill -l
```

### Send SIGTERM

```bash
kill -TERM PID
```

### Send SIGKILL

```bash
kill -KILL PID
```

### Stop a process

```bash
kill -STOP PID
```

### Continue a stopped process

```bash
kill -CONT PID
```

---

## 6. Understanding pkill

The `pkill` command sends a signal to processes matching a name or pattern.

### Find matching processes first

```bash
pgrep -a nginx
```

### Send SIGTERM to matching processes

```bash
pkill -TERM nginx
```

### Send SIGKILL to matching processes

```bash
pkill -KILL nginx
```

**Warning:** These commands can affect multiple matching processes.

Always inspect the matching processes before sending signals.

---

## 7. Understanding killall

The `killall` command sends a signal to processes by name.

Example:

```bash
killall -TERM sleep
```

This sends SIGTERM to processes matching the name `sleep`.

Force termination:

```bash
killall -KILL sleep
```

Be careful when using this command on production systems because multiple processes can have the same name.

---

## 8. Foreground and Background Job Management

Linux shells support job control.

A job is a command or pipeline managed by the current shell.

### Start a foreground process

```bash
sleep 300
```

The terminal waits while the process runs.

### Start a background process

```bash
sleep 300 &
```

The process runs in the background.

### Display background jobs

```bash
jobs
```

### Suspend a foreground job

Press:

```text
Ctrl + Z
```

### Resume a suspended job in the background

```bash
bg
```

### Bring a job to the foreground

```bash
fg
```

### Bring a specific job to the foreground

```bash
fg %1
```

Here, `%1` refers to job number 1.

### Terminate a job

```bash
kill %1
```

This sends the default SIGTERM signal to job number 1.

Note: Shell jobs belong to the current shell. They are not automatically persistent services.

---

## 9. Understanding nohup

The `nohup` command allows a command to ignore the hangup signal.

It is useful when you want a command to continue running after the terminal session closes.

Example:

```bash
nohup python3 app.py &
```

By default, output is written to a file named `nohup.out` in the current directory, if possible.

### Save output to a specific log file

```bash
nohup python3 app.py > app.log 2>&1 &
```

Explanation:

| Part | Purpose |
|---|---|
| `nohup` | Ignore hangup signal |
| `python3 app.py` | Application command |
| `>` | Redirect standard output |
| `app.log` | Output log file |
| `2>&1` | Redirect standard error to the same destination |
| `&` | Run in the background |

### Find the process

```bash
pgrep -a -f "python3 app.py"
```

**Important:**

`nohup` does not provide full service management, automatic restart, or reliable lifecycle supervision.

For long-running production applications, use an appropriate service manager such as systemd or a container orchestrator.

---

## 10. Understanding nice and renice

Linux uses process scheduling priorities.

The `nice` value influences the scheduling priority of normal processes.

The range is generally:

```text
-20 to 19
```

| Nice value | Meaning |
|---|---|
| -20 | Higher scheduling priority |
| 0 | Default nice value |
| 19 | Lower scheduling priority |

### Start a process with a nice value

```bash
nice -n 10 sleep 300 &
```

This starts the process with a nice value of 10.

### Check process nice value

```bash
ps -o pid,ni,pri,cmd -p PID
```

### Change priority of an existing process

```bash
renice 10 -p PID
```

This sets the process nice value to 10.

**Important:**

Normal users generally cannot assign more favorable negative nice values without the required privileges.

Nice values influence CPU scheduling. They do not directly control memory usage or guarantee CPU allocation.

---

## 11. Understanding the /proc Filesystem

Linux provides process and kernel information through the `/proc` virtual filesystem.

It is not a normal disk directory containing permanent files.

Each running process has a directory named after its PID.

Example:

```text
/proc/1234/
```

Important files:

| File | Purpose |
|---|---|
| `/proc/PID/status` | Process status information |
| `/proc/PID/cmdline` | Command-line arguments |
| `/proc/PID/cwd` | Symbolic link to current working directory |
| `/proc/PID/exe` | Symbolic link to executable |
| `/proc/PID/fd/` | File descriptors |
| `/proc/PID/environ` | Process environment |

### Example: Check process status

```bash
cat /proc/1/status
```

### Example: Check process command

```bash
tr '\0' ' ' < /proc/1/cmdline
```

### Example: Check current working directory

```bash
readlink /proc/1/cwd
```

**Security note:** Process environment information can contain credentials or other sensitive values. Do not expose or share `/proc/PID/environ` output.

---

## 12. Understanding lsof

`lsof` stands for List Open Files.

Linux treats many resources as files, including:

- Regular files
- Directories
- Network sockets
- Pipes

The `lsof` command helps identify which processes have files or network resources open.

Install on Ubuntu if needed:

```bash
sudo apt install lsof
```

### Display open files

```bash
lsof
```

### Display files opened by a process

```bash
lsof -p PID
```

### Find which process is using a file

```bash
sudo lsof /var/log/syslog
```

### Find processes using a port

```bash
sudo lsof -i :8080
```

This can help investigate port conflicts.

---

## 13. Understanding fuser

The `fuser` command identifies processes using a file, directory, or socket.

### Find processes using port 8080

```bash
sudo fuser -v 8080/tcp
```

### Find processes using a directory

```bash
fuser -v /var/log
```

Use `fuser` to identify processes first.

Do not automatically use its termination options. Understand what the process is doing before stopping it.

---

## 14. Practical DevOps Scenario: Port Already in Use

### Scenario

You are starting a Python application on port 8000.

The application reports:

```text
Address already in use
```

This may mean another process is already listening on the requested port.

### Step 1: Check which process is using port 8000

```bash
sudo ss -ltnp | grep ':8000'
```

### Step 2: Identify the process

```bash
sudo lsof -i :8000
```

### Step 3: Check process details

```bash
ps -p PID -o pid,ppid,user,%cpu,%mem,stat,cmd
```

Replace `PID` with the actual process ID.

### Step 4: Understand the process

Check:

- Which application is running?
- Who started it?
- Is it managed by systemd?
- Is it part of a Docker container?
- Is it required by another application?

### Step 5: Choose the correct action

Possible solutions:

- Use another available port.
- Stop the application through its service manager if appropriate.
- Correct the application's configuration.
- Investigate a duplicate application instance.

Do not kill the process just because it is using the port.

---

## 15. Important Commands Reference

| Command | Purpose |
|---|---|
| `ps aux` | Display processes |
| `ps -ef` | Display processes in full format |
| `pgrep nginx` | Find process IDs |
| `pgrep -a nginx` | Find PIDs and command lines |
| `pidof nginx` | Find process IDs by program name |
| `kill PID` | Send SIGTERM |
| `kill -9 PID` | Send SIGKILL |
| `pkill nginx` | Send signal to matching processes |
| `killall nginx` | Send signal to processes by name |
| `jobs` | Display current shell jobs |
| `bg` | Resume a stopped job in the background |
| `fg` | Bring a job to the foreground |
| `nohup` | Run a command ignoring hangup |
| `nice` | Start a process with a nice value |
| `renice` | Change a process nice value |
| `lsof` | List open files |
| `fuser` | Identify processes using files or sockets |
| `top` | Monitor processes |
| `htop` | Interactive process monitoring |

---

## 16. Interview Questions and Answers

### Q1. What is the purpose of the kill command?

The `kill` command sends a signal to a process. It can request termination, stop a process, or send other supported signals.

### Q2. What is the difference between kill and pkill?

- `kill` normally targets a process using its PID.
- `pkill` targets processes using a name or pattern.

### Q3. What is nohup?

`nohup` runs a command while ignoring the hangup signal, allowing it to continue after a terminal session closes.

### Q4. What is the difference between nohup and systemd?

`nohup` helps keep a command running after terminal disconnection.

`systemd` manages services and supports features such as startup configuration, restart policies, dependencies, and service status.

### Q5. What is nice?

`nice` starts a process with a specified scheduling nice value.

### Q6. What is renice?

`renice` changes the nice value of an existing process.

### Q7. What is lsof?

`lsof` lists open files and can help identify processes using files or network ports.

### Q8. How do you identify which process is using port 8080?

```bash
sudo ss -ltnp | grep ':8080'
```

Or:

```bash
sudo lsof -i :8080
```

### Q9. What is /proc?

`/proc` is a virtual filesystem that exposes process and kernel information.

### Q10. Why should we avoid kill -9 as the first option?

SIGKILL does not allow the process to perform normal cleanup. Prefer SIGTERM first and investigate if the process does not exit.

---

## 17. Practical Exercises

Perform these exercises on your Linux machine.

### Exercise 1: Process Management

1. Start a background process using `sleep 300`.
2. Find its PID using `pgrep`.
3. Display its details using `ps`.
4. Check its nice value.
5. Terminate it using SIGTERM.

Commands:

```bash
sleep 300 &
pgrep -a sleep
ps -p PID -o pid,ppid,ni,stat,cmd
kill -TERM PID
```

Replace `PID` with the actual process ID.

### Exercise 2: nohup

1. Start a command using `nohup`.
2. Redirect its output to a log file.
3. Find the running process.
4. Inspect the output file.
5. Stop your test process gracefully.

Example:

```bash
nohup bash -c 'for i in {1..10}; do echo "Test $i"; sleep 5; done' > test.log 2>&1 &
```

Check the output:

```bash
cat test.log
```

### Exercise 3: Open Files

1. Run a long-lived test process.
2. Find its PID.
3. Use `lsof -p PID`.
4. Identify the files opened by the process.

### Exercise 4: Port Troubleshooting

1. Start a Python HTTP server on port 8000:

```bash
python3 -m http.server 8000
```

2. Open another terminal.
3. Identify the process using port 8000:

```bash
sudo ss -ltnp | grep ':8000'
```

4. Inspect its PID:

```bash
ps -p PID -f
```

5. Return to the first terminal and press `Ctrl + C` to stop the test server.

---

## 18. Key Takeaways

- `ps` displays process information.
- `pgrep` finds processes by name or pattern.
- `kill` sends signals to processes.
- `pkill` and `killall` target processes by name.
- `nohup` helps commands continue after terminal disconnection.
- `nice` and `renice` influence CPU scheduling priority.
- `/proc` provides process and kernel information.
- `lsof` identifies open files and network resources.
- `fuser` identifies processes using files and sockets.
- Process investigation should happen before termination.

**DevOps Best Practice:** Always identify the process, understand its purpose, and investigate its resource usage before taking action on a production server.
