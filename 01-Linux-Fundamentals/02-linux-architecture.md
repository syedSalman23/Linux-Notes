
# Linux Architecture

## 1. Introduction

Linux architecture explains how different components of a Linux operating system work together.

When you execute a command, Linux processes it through different layers before interacting with hardware.

Understanding Linux architecture helps DevOps engineers troubleshoot system-level issues.

## 2. Linux Architecture Overview

Linux architecture can be divided into four main layers:

1. Hardware
2. Kernel
3. System Libraries and Utilities
4. User Applications

```text
+--------------------------------------+
|          User Applications           |
|   Browser, Docker, Nginx, Jenkins    |
+--------------------------------------+
|       System Libraries & Utilities   |
|       Bash, GNU Tools, Libraries     |
+--------------------------------------+
|                Kernel                |
|  Process | Memory | Device | Network |
+--------------------------------------+
|               Hardware               |
|       CPU | RAM | Disk | Network     |
+--------------------------------------+
```

### 2.1 Hardware

Hardware refers to the physical components of a computer.

Examples:

- CPU
- RAM
- Hard disk or SSD
- Network interface card
- Keyboard and mouse

The Linux kernel manages communication between software and hardware.

### 2.2 Kernel

The kernel is the core component of Linux.

It manages system resources and allows applications to interact with hardware through controlled interfaces.

Main responsibilities:

- Process management
- Memory management
- Device management
- File system management
- Network management
- Security and access control

Example:

When you execute a command that reads a file, the kernel handles the underlying file access.

Check the running kernel version:

```bash
uname -r
```

Display complete kernel and system information:

```bash
uname -a
```

### 2.3 System Libraries and Utilities

System libraries provide reusable functions that applications can use to interact with the operating system.

Utilities are programs that help users perform system tasks.

Examples:

- GNU Core Utilities
- Bash
- systemd utilities
- iproute2 networking tools

Common commands:

```bash
ls
cp
mv
mkdir
grep
find
```

### 2.4 User Applications

User applications are programs that run on Linux.

Examples:

- Nginx
- Docker
- Jenkins
- MySQL
- Python applications
- Prometheus

Applications use operating system interfaces to request resources and services.

## 3. User Space and Kernel Space

Linux separates memory and execution privileges into two important areas.

### 3.1 User Space

User space is where normal applications and user programs run.

Examples:

- Bash shell
- Python scripts
- Nginx
- Docker CLI

Applications generally cannot directly access protected kernel memory or hardware.

They request services from the kernel through system calls.

### 3.2 Kernel Space

Kernel space is where the Linux kernel executes with privileged access.

It manages:

- CPU scheduling
- Memory allocation
- Hardware devices
- File systems
- Network operations

### Difference Between User Space and Kernel Space

| User Space | Kernel Space |
|---|---|
| Runs normal applications | Runs kernel code |
| Limited privileges | Privileged access |
| Cannot directly access protected kernel memory | Manages system resources |
| Example: Bash | Example: Linux kernel |

## 4. What Is a System Call?

A system call is a controlled way for an application to request a service from the Linux kernel.

Examples of operations that use system calls:

- Reading a file
- Writing a file
- Creating a process
- Opening a network connection
- Allocating memory

Common system calls include:

| System Call | Purpose |
|---|---|
| `open()` | Open a file |
| `read()` | Read data |
| `write()` | Write data |
| `close()` | Close a file descriptor |
| `fork()` | Create a process |
| `execve()` | Execute a program |

Example:

When a program reads a file, it requests the kernel to perform the underlying operation.

The kernel checks permissions and handles the file access.

## 5. What Is a Shell?

A shell is a command interpreter.

It accepts commands from the user, interprets them, and starts the requested programs.

Popular Linux shells:

- Bash
- Zsh
- Fish
- Dash

Check your current shell:

```bash
echo $SHELL
```

Check the running shell process:

```bash
ps -p $$
```

Check available shells:

```bash
cat /etc/shells
```

## 6. What Is a Terminal?

A terminal provides an interface where you can interact with a shell.

Examples:

- Ubuntu Terminal
- Windows Terminal
- GNOME Terminal
- SSH terminal session

### Difference Between Terminal and Shell

| Terminal | Shell |
|---|---|
| Provides the interface | Interprets commands |
| Displays command output | Executes command instructions |
| Accepts keyboard input | Processes that input |
| Example: Ubuntu Terminal | Example: Bash |

Remember:

Terminal = Interface

Shell = Command Interpreter

## 7. How Does a Linux Command Work?

Consider this command:

```bash
ls -l
```

What happens?

1. You enter `ls -l` in the terminal.
2. The terminal sends the input to the shell.
3. The shell interprets the command.
4. The shell finds and starts the `ls` program.
5. The program requests the required file information from the operating system.
6. The kernel handles the underlying requests.
7. The program displays the directory listing in the terminal.

This is a simplified explanation of command execution.

## 8. Important Commands to Understand Your System

### Check CPU information

```bash
lscpu
```

Displays CPU architecture, processor count, and other CPU details.

### Check memory usage

```bash
free -h
```

Displays RAM and swap usage in a human-readable format.

### Check disk devices

```bash
lsblk
```

Displays available block devices and their partitions.

### Check running processes

```bash
ps aux
```

Displays running processes.

### Check system uptime

```bash
uptime
```

Displays how long the system has been running and the load averages.

### Check kernel version

```bash
uname -r
```

Displays the current Linux kernel version.

## 9. Why Linux Architecture Matters in DevOps

DevOps engineers work with applications, services, containers, and infrastructure.

Understanding Linux architecture helps with:

- Troubleshooting high CPU usage
- Investigating memory issues
- Understanding running processes
- Troubleshooting disk and file system problems
- Understanding network communication
- Diagnosing application permission issues
- Understanding how containers interact with the host kernel

Example:

If a Docker container runs an application, the application runs in an isolated environment but shares the host Linux kernel.

This is one important difference between containers and virtual machines.

## 10. Practical Exercises

Run these commands on your Ubuntu system.

### Exercise 1: Identify the kernel version

```bash
uname -r
```

Question: Which Linux kernel version is running?

### Exercise 2: Identify CPU information

```bash
lscpu
```

Question: How many CPUs are available to your system?

### Exercise 3: Check memory usage

```bash
free -h
```

Question: How much total RAM is available?

### Exercise 4: Check disk devices

```bash
lsblk
```

Question: What block devices are visible?

### Exercise 5: Identify your shell

```bash
echo $SHELL
```

Question: Which shell are you using?

### Exercise 6: View running processes

```bash
ps aux
```

Question: Which processes are currently running?

## 11. Interview Questions

**Q1. What is Linux architecture?**

Linux architecture describes how hardware, the kernel, system libraries, utilities, and applications work together.

**Q2. What is a Linux kernel?**

The kernel is the core of Linux. It manages CPU, memory, devices, processes, and other system resources.

**Q3. What is the difference between user space and kernel space?**

User space runs normal applications with limited privileges. Kernel space runs the kernel with privileged access to system resources.

**Q4. What is a system call?**

A system call is an interface that allows an application to request services from the kernel.

**Q5. What is a shell?**

A shell is a command interpreter that processes user commands and starts programs.

**Q6. What is the difference between a terminal and a shell?**

A terminal provides the interface, while a shell interprets and executes commands.

**Q7. Does Docker have its own Linux kernel?**

A normal Linux container shares the host Linux kernel. It does not need a separate kernel like a virtual machine.

**Q8. Which command displays the Linux kernel version?**

```bash
uname -r
```

## 12. Key Takeaways

- Linux architecture has multiple layers.
- The kernel is the core of Linux.
- The kernel manages system resources.
- User applications run in user space.
- The kernel runs in kernel space.
- System calls provide access to kernel services.
- A shell interprets commands.
- A terminal provides the user interface.
- Linux containers share the host kernel.

## 13. Completion Checklist

- [ ] Understand Linux architecture.
- [ ] Understand the role of the kernel.
- [ ] Understand user space and kernel space.
- [ ] Understand system calls.
- [ ] Understand the difference between terminal and shell.
- [ ] Execute all practical commands.
- [ ] Answer the interview questions.

## Next Topic

**Linux Note 03 – Linux Distributions**
