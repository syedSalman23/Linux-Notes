
# Linux Swap Space and Memory Management

## 1. What Is RAM?

RAM stands for Random Access Memory.

RAM is the temporary memory used by the operating system and running applications.

Examples:
- Running applications
- Docker containers
- Database processes
- Linux services
- Kubernetes components

RAM is much faster than disk storage.

When an application runs, it uses RAM to store the data and instructions it needs.

### Check RAM usage

```bash
free -h
```

This displays:
- Total RAM
- Used RAM
- Free RAM
- Shared memory
- Buffer and cache
- Available memory
- Swap usage

Example output:

```text
               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       2.1Gi       3.2Gi       100Mi       2.3Gi       5.1Gi
Swap:          2.0Gi          0B       2.0Gi
```

This is example output, not a reading from your system.

---

## 2. What Is Swap Space?

Swap space is disk storage that Linux can use to hold memory pages that are not currently needed in physical RAM.

It provides additional memory-management capacity when RAM is under pressure.

Swap can be configured as:

1. A swap partition.
2. A swap file.

Example:

```text
Physical RAM: 4 GB
Swap Space:   2 GB
```

Linux has 4 GB of physical RAM and 2 GB of configured swap space.

Important:

Swap is not the same as RAM.

Disk storage is much slower than physical memory. Heavy swap usage can reduce application performance.

---

## 3. Why Does Linux Use Swap?

Linux uses swap as part of its memory-management system.

Possible reasons include:

- Physical RAM is under pressure.
- Less frequently used memory pages can be moved out of RAM.
- The system needs additional flexibility for memory allocation.
- Some memory pages are not actively being used.

Swap can help prevent immediate memory exhaustion, but it does not replace sufficient physical RAM.

### Practical example

Suppose an EC2 instance has:

```text
RAM: 4 GB
Swap: 2 GB
```

Several applications are running:

- Nginx
- Docker
- MySQL
- Python application

If memory pressure increases, Linux may move some inactive memory pages to swap.

This can help the system continue operating, but accessing swapped-out pages is slower than accessing RAM.

---

## 4. Difference Between RAM and Swap

| Feature | RAM | Swap |
|---|---|---|
| Full form | Random Access Memory | Swap space |
| Storage | Physical memory | Disk storage |
| Speed | Very fast | Much slower |
| Purpose | Active working memory | Holds selected memory pages under memory pressure |
| Persistence | Temporary | Stored on disk while configured |
| Typical usage | Application execution | Memory management |

Important:

Having swap available does not mean Linux will always use it.

Linux decides when to move memory pages based on its memory-management policies.

---

## 5. Types of Swap Space

### 1. Swap Partition

A dedicated disk partition configured for swap.

Example:

```text
/dev/nvme0n1p3
```

This partition is configured as swap instead of a normal filesystem.

### 2. Swap File

A regular file configured to be used as swap space.

Example:

```text
/swapfile
```

Swap files are commonly used because they can be easier to create and manage without changing the disk partition layout.

### Swap partition vs swap file

| Feature | Swap Partition | Swap File |
|---|---|---|
| Storage | Dedicated partition | Regular file |
| Setup | Requires a partition | Requires a file |
| Resizing | Usually requires partition changes | Can be recreated or resized through a controlled procedure |
| Management | Partition management tools | Normal file management plus swap tools |
| Common use | Existing dedicated swap partitions | Flexible server configurations |

---

## 6. Check Current Swap Usage

Linux provides several commands to inspect swap.

### Command 1: free -h

```bash
free -h
```

Displays RAM and swap usage.

### Command 2: swapon --show

```bash
sudo swapon --show
```

Displays active swap devices and files.

Example:

```text
NAME      TYPE SIZE USED PRIO
/swapfile file   2G   0B   -2
```

### Command 3: /proc/swaps

```bash
cat /proc/swaps
```

Displays active swap areas.

### Command 4: vmstat

```bash
vmstat 1 5
```

Displays system memory and process statistics.

Important columns:

| Column | Meaning |
|---|---|
| `si` | Memory swapped in per second |
| `so` | Memory swapped out per second |
| `free` | Free memory |
| `swpd` | Used swap memory |

The first `vmstat` report contains averages since boot. Later reports show activity over the requested interval.

### Command 5: /proc/meminfo

```bash
cat /proc/meminfo
```

Displays detailed memory information.

Useful entries include:

```text
MemTotal
MemFree
MemAvailable
SwapTotal
SwapFree
```

---

## 7. How to Check Memory Usage of Processes

Sometimes one application uses more memory than others.

You can inspect memory usage by process.

### Command 1: top

```bash
top
```

Displays running processes and resource usage.

Press `q` to exit.

### Command 2: ps

```bash
ps aux --sort=-%mem | head
```

Displays processes sorted by memory usage, with the highest usage first.

### Command 3: free

```bash
free -h
```

Checks overall memory usage.

### Command 4: vmstat

```bash
vmstat 1 5
```

Helps observe memory and swap activity over time.

---

## 8. What Is swapon?

`swapon` activates swap space.

It can activate a swap partition or a configured swap file.

General syntax:

```bash
sudo swapon DEVICE
```

Example:

```bash
sudo swapon /swapfile
```

Verify:

```bash
sudo swapon --show
```

The swap area must first be prepared using the appropriate swap-formatting procedure.

---

## 9. What Is swapoff?

`swapoff` disables a swap area.

General syntax:

```bash
sudo swapoff DEVICE
```

Example:

```bash
sudo swapoff /swapfile
```

Verify:

```bash
sudo swapon --show
```

Important:

When swap is disabled, Linux needs enough RAM to handle the memory pages currently stored in swap.

Disabling heavily used swap can fail if sufficient memory is unavailable.

On production systems, check memory usage and application impact before disabling swap.

---

## 10. What Is mkswap?

`mkswap` prepares a storage device or file to be used as swap space.

Example:

```bash
sudo mkswap /swapfile
```

This creates the swap-space signature.

Important:

`mkswap` prepares the target for swap use. Make sure the target is the intended swap file or partition.

Do not run it on a disk or partition containing data you need.

---

## 11. Create a Swap File on Ubuntu

Let's understand how to create a swap file.

Example requirement:

Create a 2 GB swap file named:

```text
/swapfile
```

**Step 1: Check current memory and swap**

```bash
free -h
```

Check active swap:

```bash
sudo swapon --show
```

Make sure additional swap is actually required before creating it.

**Step 2: Check available disk space**

```bash
df -h /
```

The root filesystem must have enough free space for the swap file.

**Step 3: Create a 2 GB swap file**

```bash
sudo fallocate -l 2G /swapfile
```

This creates a file with a requested size of 2 GB.

On filesystems where `fallocate` cannot create a suitable swap file, an alternative is to allocate the file using:

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
```

Use one suitable creation method, not both.

**Step 4: Set secure permissions**

```bash
sudo chmod 600 /swapfile
```

This restricts access to the file owner.

Verify:

```bash
ls -lh /swapfile
ls -l /swapfile
```

The file should not be readable or writable by ordinary users.

**Step 5: Prepare the swap file**

```bash
sudo mkswap /swapfile
```

**Step 6: Activate swap**

```bash
sudo swapon /swapfile
```

**Step 7: Verify swap**

```bash
sudo swapon --show
```

Also check:

```bash
free -h
```

You should now see the additional swap capacity.

Important:

- Verify the filesystem supports the chosen swap-file creation method.
- Do not create a swap file on an unsuitable or unsupported filesystem.
- A swap file consumes disk space.
- Heavy swap usage can reduce application performance.

---

## 12. Configure Swap to Activate After Reboot

Swap activated manually using `swapon` may not automatically activate after reboot.

To make a swap file persistent, configure `/etc/fstab`.

**Step 1: Back up fstab**

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
```

**Step 2: Edit fstab**

```bash
sudo nano /etc/fstab
```

Add this entry:

```text
/swapfile none swap sw 0 0
```

Explanation:

| Field | Value | Purpose |
|---|---|---|
| 1 | `/swapfile` | Swap file path |
| 2 | `none` | No filesystem mount point |
| 3 | `swap` | Swap type |
| 4 | `sw` | Swap options |
| 5 | `0` | Dump setting |
| 6 | `0` | Filesystem check is not applicable |

Save the file.

**Step 3: Reload systemd configuration**

```bash
sudo systemctl daemon-reload
```

**Step 4: Test swap configuration**

```bash
sudo swapon -a
```

This activates swap entries from `/etc/fstab` that are not already active.

**Step 5: Verify**

```bash
sudo swapon --show
```

Check memory:

```bash
free -h
```

Important:

Do not add duplicate swap entries. Check `/etc/fstab` before editing it.

---

## 13. What Is vm.swappiness?

`vm.swappiness` is a Linux kernel parameter that influences how the kernel balances swapping memory pages against keeping them in RAM.

Check the current value:

```bash
cat /proc/sys/vm/swappiness
```

Another command:

```bash
sysctl vm.swappiness
```

A common example value is:

```text
vm.swappiness = 60
```

The actual default depends on the Linux distribution and configuration.

### Temporarily change swappiness

```bash
sudo sysctl vm.swappiness=10
```

This changes the value at runtime.

Verify:

```bash
sysctl vm.swappiness
```

### Make the setting persistent

Create a configuration file:

```bash
sudo nano /etc/sysctl.d/99-swappiness.conf
```

Add:

```text
vm.swappiness=10
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl vm.swappiness
```

Important:

- Lower values generally make the kernel less inclined to swap.
- Higher values generally make it more inclined to swap.
- Swappiness is not a percentage of RAM that must be used before swapping starts.
- The best setting depends on workload and system behaviour.

Do not change swappiness without first observing memory pressure and application performance.

---

## 14. What Is the OOM Killer?

OOM stands for Out Of Memory.

When the Linux system cannot satisfy memory demands, the kernel may invoke the OOM killer.

The OOM killer selects processes to terminate to help the system recover memory.

Possible symptoms:
- Application processes unexpectedly stop.
- Database services terminate.
- Containers exit unexpectedly.
- System logs contain out-of-memory messages.

### Check kernel logs

```bash
sudo journalctl -k | grep -iE 'out of memory|oom|killed process'
```

Another command:

```bash
dmesg -T | grep -iE 'out of memory|oom|killed process'
```

Depending on the system's permissions and log configuration, you may need `sudo` or a different log source.

### Check memory usage

```bash
free -h
```

### Check processes using memory

```bash
ps aux --sort=-%mem | head
```

Important:

An OOM event does not automatically mean that swap is missing.

Possible causes include:
- Application memory leaks
- Too many running processes
- Containers using excessive memory
- Insufficient physical RAM
- Workload spikes
- Memory limits configured too low

Investigate the actual cause instead of immediately adding swap.

---

## 15. Swap and DevOps

Understanding swap is useful when managing:

- AWS EC2 instances
- Docker hosts
- Kubernetes worker nodes
- Jenkins servers
- Application servers
- Database servers

### Example: Ubuntu EC2 memory monitoring

You receive an alert that an EC2 instance is experiencing high memory usage.

As a DevOps engineer, investigate:

**Step 1: Check overall memory**

```bash
free -h
```

**Step 2: Check swap usage**

```bash
sudo swapon --show
```

**Step 3: Monitor memory activity**

```bash
vmstat 1 5
```

Look at:
- Free memory
- Swap usage
- Swap-in activity (`si`)
- Swap-out activity (`so`)

**Step 4: Identify memory-heavy processes**

```bash
ps aux --sort=-%mem | head
```

**Step 5: Check OOM events**

```bash
sudo journalctl -k | grep -iE 'oom|killed process'
```

**Step 6: Investigate the application**

Check:
- Application logs
- Database memory usage
- Docker container resource usage
- Recent deployment changes
- Memory usage trends

**Step 7: Decide on the solution**

Possible actions:
- Fix an application memory leak.
- Reduce unnecessary processes.
- Configure suitable application memory limits.
- Increase EC2 instance memory.
- Add swap if it is appropriate for the workload.

Do not assume adding swap is always the correct fix.

### AWS consideration

Swap on an EC2 instance uses the instance's attached storage.

For example, a swap file on the root EBS volume consumes space on that volume.

Swap activity also generates storage I/O, which can affect performance and storage costs.

---

## 16. Swap in Docker and Kubernetes

### Docker

Docker containers use host memory resources.

A container can be configured with memory limits.

Example:

```bash
docker run --memory=512m nginx
```

This sets a memory limit of 512 MB for the container.

Check container usage:

```bash
docker stats
```

Host swap configuration and container swap limits are related but are not identical.

Docker's effective swap behaviour depends on the host kernel, cgroups, Docker configuration, and container runtime settings.

### Kubernetes

Kubernetes traditionally expects worker nodes to operate with swap disabled in standard configurations.

However, newer Kubernetes releases support swap under specific configuration and feature conditions.

Do not assume that enabling host swap automatically means Kubernetes workloads can use it.

Check the Kubernetes version, kubelet configuration, and node swap policy before changing swap settings.

---

## 17. How to Remove a Swap File

Sometimes a swap file is no longer required.

Remove it carefully.

**Step 1: Check active swap**

```bash
sudo swapon --show
```

**Step 2: Check memory availability**

```bash
free -h
```

Make sure the system has enough RAM to handle memory currently stored in swap.

**Step 3: Disable the swap file**

```bash
sudo swapoff /swapfile
```

This can fail if insufficient RAM is available.

**Step 4: Remove its fstab entry**

```bash
sudo nano /etc/fstab
```

Remove the entry:

```text
/swapfile none swap sw 0 0
```

Do not remove unrelated entries.

**Step 5: Reload systemd configuration**

```bash
sudo systemctl daemon-reload
```

**Step 6: Remove the file**

```bash
sudo rm /swapfile
```

Only remove it after confirming that it is no longer active and is the intended swap file.

**Step 7: Verify**

```bash
sudo swapon --show
free -h
```

The removed swap file should no longer appear.

---

## 18. Important Commands Summary

| Command | Purpose |
|---|---|
| `free -h` | Display RAM and swap usage |
| `sudo swapon --show` | Display active swap areas |
| `cat /proc/swaps` | Display active swap devices and files |
| `cat /proc/meminfo` | Display detailed memory information |
| `vmstat 1 5` | Monitor memory and swap activity |
| `top` | Monitor running processes |
| `ps aux --sort=-%mem \| head` | Display processes using the most memory |
| `sudo mkswap /swapfile` | Prepare a swap file |
| `sudo swapon /swapfile` | Activate a swap file |
| `sudo swapoff /swapfile` | Disable a swap file |
| `sysctl vm.swappiness` | Display swappiness |
| `sudo sysctl vm.swappiness=10` | Change swappiness temporarily |
| `sudo sysctl --system` | Reload sysctl configuration |
| `sudo journalctl -k` | Display kernel logs |

---

## 19. Practical Exercises

### Exercise 1: Check RAM and Swap

Run:

```bash
free -h
sudo swapon --show
cat /proc/swaps
```

Answer:

1. How much total RAM is available?
2. How much RAM is currently used?
3. Is swap configured?
4. How much swap is used?

### Exercise 2: Monitor Memory

Run:

```bash
vmstat 1 5
```

Observe:

1. Free memory.
2. Swap-in activity (`si`).
3. Swap-out activity (`so`).
4. Whether swapping is actively happening.

### Exercise 3: Identify Memory-Heavy Processes

Run:

```bash
ps aux --sort=-%mem | head
```

Answer:

1. Which process uses the most memory?
2. What is its PID?
3. What application does it belong to?

### Exercise 4: Understand Swappiness

Run:

```bash
sysctl vm.swappiness
```

Read the manual:

```bash
man 8 sysctl
```

Understand what swappiness controls.

Do not change the value during this exercise.

### Exercise 5: Investigate OOM Events

Run:

```bash
sudo journalctl -k | grep -iE 'oom|killed process'
```

Answer:

1. What is an OOM event?
2. Why might Linux terminate a process?
3. Does every high-memory situation cause an OOM event?

---

## 20. Interview Questions and Answers

### Q1. What is swap space?

Swap space is disk storage used by Linux to hold memory pages that are not currently needed in physical RAM.

### Q2. Why does Linux use swap?

Linux uses swap as part of memory management, especially when physical RAM is under pressure.

### Q3. What is the difference between RAM and swap?

RAM is physical memory and is much faster.

Swap uses disk storage and is significantly slower.

### Q4. What are the two types of swap?

1. Swap partition.
2. Swap file.

### Q5. What is the purpose of mkswap?

`mkswap` prepares a disk partition or file for use as swap space.

### Q6. What is the purpose of swapon?

`swapon` activates configured swap space.

### Q7. What is the purpose of swapoff?

`swapoff` disables an active swap area.

### Q8. How do you check swap usage?

```bash
sudo swapon --show
```

You can also use:

```bash
free -h
```

### Q9. What is vm.swappiness?

It is a Linux kernel parameter that influences the kernel's tendency to move memory pages between RAM and swap.

### Q10. What is the OOM killer?

The OOM killer is a Linux kernel mechanism that terminates selected processes when the system cannot satisfy memory demands.

### Q11. Can swap replace RAM?

No. Swap is much slower than physical RAM and should not be treated as a replacement for sufficient memory.

### Q12. How do you make a swap file persistent?

Add an entry to `/etc/fstab`, such as:

```text
/swapfile none swap sw 0 0
```

Then verify and activate the swap configuration.

---

## 21. Key Takeaways

- RAM is physical memory used by running applications.
- Swap is disk space used to hold selected memory pages.
- Swap can be configured as a partition or a file.
- `free -h` displays RAM and swap usage.
- `swapon --show` displays active swap.
- `mkswap` prepares a swap area.
- `swapon` activates swap.
- `swapoff` disables swap.
- `/etc/fstab` can configure swap activation after reboot.
- `vm.swappiness` influences swapping behaviour.
- The OOM killer may terminate processes when memory cannot be allocated.
- Swap does not replace sufficient physical RAM.
- Always investigate memory pressure before changing swap configuration.

**Next Topic:** Linux LVM (Logical Volume Management).
