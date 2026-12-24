
# Linux Performance Monitoring and Troubleshooting for DevOps

## 1. Introduction

Linux performance monitoring is the process of checking how efficiently a server uses its resources.

A DevOps engineer must monitor system performance to maintain application availability and stability.

The main resources to monitor are:

- CPU.
- Memory.
- Disk space.
- Disk I/O.
- Network.
- Running processes.
- System load.
- Application response time.

### Example

Suppose an application running on an AWS EC2 instance becomes slow.

Possible areas to investigate include:

- High CPU usage.
- Memory pressure.
- Disk I/O delays.
- Network connectivity problems.
- Application errors.
- Database response time.
- Too many running processes.

The objective is to collect evidence and identify the actual bottleneck instead of immediately assuming the cause.

---

## 2. Understand Linux Performance Metrics

Linux performance can be reviewed through several important metrics.

| Metric | What it tells you |
|---|---|
| CPU utilization | How much CPU processing capacity is being used |
| Memory usage | How much physical memory is being used |
| Swap usage | How much swap space is being used |
| Disk usage | How much filesystem space is occupied |
| Disk I/O | How much data is being read from or written to storage |
| Network traffic | How much data is being transmitted and received |
| Load average | Number of tasks running or waiting for CPU and certain uninterruptible operations |
| Response time | How long an application takes to respond |

No single metric is enough to explain every performance problem.

Always investigate related metrics together.

---

## 3. Monitor CPU Usage

CPU is responsible for executing instructions and processing workloads.

High CPU utilization can affect application response time.

### 3.1 View CPU Usage with top

```bash
top
```

This displays:

- Running processes.
- CPU utilization.
- Memory usage.
- System load.
- Process IDs.
- Process owners.

Press `q` to exit.

### 3.2 Find Processes Using the Most CPU

```bash
ps aux --sort=-%cpu | head
```

This lists processes in descending CPU usage order.

### 3.3 Check CPU Information

```bash
lscpu
```

This displays information about the processor architecture and available CPUs.

### 3.4 Check Number of Available CPUs

```bash
nproc
```

This displays the number of processing units available to the current environment.

### 3.5 Understand CPU Time Categories

The `top` command displays CPU time categories such as:

| Category | Meaning |
|---|---|
| `us` | CPU time spent running user processes |
| `sy` | CPU time spent running kernel code |
| `ni` | CPU time spent running processes with adjusted priority |
| `id` | Idle CPU time |
| `wa` | Time CPU is idle while I/O is outstanding |
| `hi` | Time handling hardware interrupts |
| `si` | Time handling software interrupts |
| `st` | Time taken by the hypervisor from a virtual CPU |

These categories help identify where CPU time is being spent.

For example:

- High `us` may indicate CPU-intensive applications.
- High `sy` may indicate substantial kernel activity.
- High `wa` may indicate storage or I/O delays.
- High `st` may indicate CPU scheduling contention on a virtualized host.

High `wa` does not automatically prove that the disk is the root cause. Investigate storage and application behavior as well.

---

## 4. Understand Load Average

Load average represents the average number of tasks that are running or waiting for CPU time, along with tasks in certain uninterruptible states.

Check load average:

```bash
uptime
```

Example output:

```text
load average: 1.25, 0.95, 0.80
```

The three values represent:

- Last 1 minute.
- Last 5 minutes.
- Last 15 minutes.

### 4.1 Compare Load Average with CPU Count

Check CPU count:

```bash
nproc
```

Suppose the system has 2 CPUs.

A load average of 2 may indicate that the number of runnable or uninterruptible tasks is approximately equal to the available CPU count.

A load average consistently above 2 may indicate contention, but it is not enough on its own to prove CPU overload.

### Important

Load average can include tasks waiting in uninterruptible sleep, often associated with I/O.

Therefore:

- High load does not always mean high CPU utilization.
- Low CPU utilization does not always mean the server is healthy.
- Investigate CPU, disk I/O, and process states together.

---

## 5. Use mpstat for CPU Monitoring

`mpstat` is part of the `sysstat` package.

It provides detailed CPU statistics.

### Install sysstat on Ubuntu

```bash
sudo apt update
sudo apt install sysstat
```

### Check Overall CPU Statistics

```bash
mpstat
```

### Check CPU Statistics Every Second

```bash
mpstat 1
```

### Check Each CPU Separately

```bash
mpstat -P ALL 1
```

This helps identify whether one CPU is heavily loaded while others are less busy.

Press `Ctrl + C` to stop continuous monitoring.

---

## 6. Monitor Memory Usage

Memory is used by applications, the kernel, caches, and other system components.

Insufficient available memory can cause performance problems.

### 6.1 Check Memory Usage

```bash
free -h
```

Example:

```text
               total        used        free      shared  buff/cache   available
Mem:            7.6Gi       2.1Gi       1.2Gi       120Mi       4.3Gi       5.0Gi
Swap:           1.0Gi          0B       1.0Gi
```

The actual values depend on the server.

Important fields:

| Field | Meaning |
|---|---|
| `total` | Total memory |
| `used` | Memory in use, excluding some reclaimable cache |
| `free` | Completely unused memory |
| `shared` | Memory mainly used by shared memory mechanisms |
| `buff/cache` | Memory used for buffers and cache |
| `available` | Estimated memory available for new applications without swapping |

### Important

Linux uses available memory for filesystem caching.

Low `free` memory does not automatically mean the server is running out of memory.

Check the `available` value and overall application behavior.

### 6.2 Find Processes Using the Most Memory

```bash
ps aux --sort=-%mem | head
```

### 6.3 View Memory Information

```bash
cat /proc/meminfo
```

This displays detailed kernel memory statistics.

### 6.4 View Memory Usage in top

```bash
top
```

Look at:

- Total memory.
- Used memory.
- Available memory.
- Swap usage.
- Process memory consumption.

---

## 7. Understand Swap Usage

Swap is disk space used as an extension of memory management.

When memory pressure increases, Linux may move some memory pages from RAM to swap.

Check swap usage:

```bash
free -h
```

Check active swap devices:

```bash
swapon --show
```

### Why Does Swap Matter?

Swap can help the operating system continue operating when memory is under pressure.

However, disk access is generally much slower than RAM access.

Heavy swapping can affect application performance.

### Check Swap Activity

```bash
vmstat 1
```

Important columns:

| Column | Meaning |
|---|---|
| `si` | Memory swapped in per second |
| `so` | Memory swapped out per second |
| `free` | Available free memory in the reported units |
| `r` | Runnable tasks |
| `b` | Tasks blocked waiting for I/O |

Repeated, sustained swap activity alongside low available memory may indicate memory pressure.

A non-zero swap allocation alone does not mean a problem exists.

---

## 8. Use vmstat for System Performance

`vmstat` provides information about:

- Processes.
- Memory.
- Swap.
- I/O.
- CPU activity.

Check current statistics:

```bash
vmstat
```

Refresh every second:

```bash
vmstat 1
```

Display five reports, one second apart:

```bash
vmstat 1 5
```

### Important vmstat Columns

| Column | Meaning |
|---|---|
| `r` | Runnable tasks |
| `b` | Blocked tasks |
| `swpd` | Used virtual memory |
| `free` | Free memory |
| `si` | Swap in |
| `so` | Swap out |
| `bi` | Blocks received from a block device |
| `bo` | Blocks sent to a block device |
| `us` | User CPU time |
| `sy` | System CPU time |
| `id` | Idle CPU time |
| `wa` | I/O wait |
| `st` | Stolen CPU time |

The first report can represent averages since boot, so focus on subsequent reports when investigating current activity.

---

## 9. Monitor Disk Space

Disk space problems can cause applications to fail.

For example:

- Applications cannot write logs.
- Databases cannot store new data.
- Temporary files cannot be created.
- Deployment processes fail.
- Services may stop working correctly.

### 9.1 Check Filesystem Usage

```bash
df -h
```

This displays filesystem usage in human-readable units.

### 9.2 Check Inode Usage

```bash
df -i
```

A filesystem can run out of inodes even when it still has free disk space.

### 9.3 Find Large Directories

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

This helps identify large directories under `/var`.

### 9.4 Find Large Files

```bash
sudo find /var -type f -size +100M -print
```

This finds files larger than 100 MB under `/var`.

### Important

Do not delete files simply because they are large.

First identify:

- Which application created the file.
- Whether it is currently being used.
- Whether it contains important data.
- Whether a backup exists.
- Whether a safe retention or cleanup policy exists.

---

## 10. Monitor Disk I/O Performance

Disk I/O measures how data is read from and written to storage.

Storage delays can affect:

- Databases.
- Application logs.
- Docker container storage.
- Build processes.
- Backup jobs.

### 10.1 Use iostat

`iostat` is part of the `sysstat` package.

If it is not installed:

```bash
sudo apt update
sudo apt install sysstat
```

Check disk statistics:

```bash
iostat
```

Display extended statistics:

```bash
iostat -xz
```

Refresh every second:

```bash
iostat -xz 1
```

### Important iostat Fields

| Field | Meaning |
|---|---|
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rkB/s` | Read throughput |
| `wkB/s` | Write throughput |
| `await` | Average time for I/O requests to be served, including queueing |
| `aqu-sz` | Average queue length |
| `%util` | Percentage of time the device had I/O requests in progress |

### Important

High `%util` alone does not prove that a storage device is overloaded.

Its interpretation depends on the storage device, virtualization, and workload.

For AWS EBS, compare operating system observations with relevant EBS volume metrics such as:

- Read and write operations.
- Read and write throughput.
- Queue length.
- Latency-related metrics.
- Burst balance or performance limits where applicable.

---

## 11. Monitor Network Performance

Network performance affects communication between:

- Applications.
- Databases.
- Microservices.
- Load balancers.
- External APIs.
- Cloud services.

### 11.1 Check Network Interfaces

```bash
ip addr
```

### 11.2 Check Routing

```bash
ip route
```

### 11.3 Check Listening Ports

```bash
sudo ss -tulnp
```

### 11.4 View Active TCP Connections

```bash
ss -tnp
```

### 11.5 Check DNS Resolution

```bash
getent hosts example.com
```

### 11.6 Test Network Connectivity

```bash
ping -c 4 example.com
```

Some systems block ICMP, so a failed ping alone does not prove that a service is unreachable.

### 11.7 Test Application Connectivity

```bash
curl -I --max-time 5 https://example.com
```

### 11.8 Test a TCP Port

```bash
nc -vz SERVER_IP 8080
```

Replace the address and port with the actual destination.

### Troubleshooting Network Problems

Investigate:

1. DNS resolution.
2. Destination IP.
3. Routing.
4. Network interface status.
5. Listening port.
6. Firewall rules.
7. Cloud network controls.
8. Application health.

---

## 12. Monitor Processes

A process is a running instance of a program.

Processes consume resources such as:

- CPU.
- Memory.
- File descriptors.
- Network connections.
- Disk I/O.

### 12.1 List Processes

```bash
ps aux
```

### 12.2 Find High CPU Processes

```bash
ps aux --sort=-%cpu | head
```

### 12.3 Find High Memory Processes

```bash
ps aux --sort=-%mem | head
```

### 12.4 Search for a Process

```bash
pgrep -af java
```

### 12.5 Inspect a Process

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

### 12.6 Check Open Files

If `lsof` is installed:

```bash
sudo lsof -p PID
```

### Important

A process consuming significant CPU or memory is not automatically faulty.

Investigate its purpose, workload, runtime behavior, and application logs before taking action.

---

## 13. Check File Descriptor Usage

File descriptors are handles used by processes to access resources such as:

- Files.
- Sockets.
- Pipes.
- Other I/O objects.

A process can encounter errors if it reaches its file descriptor limit.

### 13.1 Check the Current Shell Limit

```bash
ulimit -n
```

This shows the maximum number of open file descriptors available to the current shell and its child processes under the applicable limit.

### 13.2 Check a Process's File Descriptor Limit

```bash
cat /proc/PID/limits
```

Look for:

```text
Max open files
```

### 13.3 Count Open File Descriptors

```bash
sudo ls /proc/PID/fd | wc -l
```

Replace `PID` with the process ID.

### 13.4 Check System File Handle Statistics

```bash
cat /proc/sys/fs/file-nr
```

This provides system-wide file handle information.

### Troubleshooting

If an application reports errors such as:

```text
Too many open files
```

Investigate:

- The process file descriptor limit.
- Number of open files.
- Number of active connections.
- Application resource cleanup.
- Service configuration.

Do not increase limits immediately without understanding why the application is consuming so many file descriptors.

---

## 14. Use sar for Historical Performance Monitoring

`sar` is part of the `sysstat` package.

It collects and reports system activity statistics.

It can help identify performance problems that happened earlier.

### 14.1 Check CPU History

```bash
sar -u
```

### 14.2 Check Memory History

```bash
sar -r
```

### 14.3 Check Network Interface Statistics

```bash
sar -n DEV
```

### 14.4 Check Block Device Statistics

```bash
sar -d
```

### 14.5 Collect Statistics Every Second

```bash
sar -u 1 5
```

This reports CPU statistics once per second for five reports.

### Important

Historical reports are available only when collection is enabled and data files exist.

Check the sysstat configuration and service or timer status if historical data is missing.

---

## 15. Monitor Linux Performance with pidstat

`pidstat` provides performance information about individual processes.

It is included in the `sysstat` package.

### 15.1 Check CPU Usage by Process

```bash
pidstat -u 1
```

### 15.2 Check Memory Usage by Process

```bash
pidstat -r 1
```

### 15.3 Check Disk I/O by Process

```bash
pidstat -d 1
```

### Why pidstat Is Useful

Suppose the server has high CPU usage.

`top` may show the current processes, while `pidstat` can help observe process-level usage over time.

This can help identify which application is responsible for resource consumption.

---

## 16. Understand Performance Bottlenecks

A performance bottleneck happens when one resource limits the performance of an application or system.

Common bottlenecks include:

| Bottleneck | Possible Symptoms |
|---|---|
| CPU | High CPU usage, slow processing |
| Memory | Low available memory, swapping |
| Disk I/O | Storage delays, high I/O wait |
| Network | Timeouts, packet loss, slow communication |
| Application | Slow queries, inefficient code, thread contention |
| External dependency | Slow database or API responses |

### Example: High CPU

Possible investigation:

```bash
top
```

```bash
ps aux --sort=-%cpu | head
```

```bash
mpstat -P ALL 1
```

### Example: Memory Pressure

Possible investigation:

```bash
free -h
```

```bash
ps aux --sort=-%mem | head
```

```bash
vmstat 1
```

### Example: Disk I/O Delays

Possible investigation:

```bash
iostat -xz 1
```

```bash
vmstat 1
```

### Example: Network Delays

Possible investigation:

```bash
ss -s
```

```bash
ip route
```

```bash
curl -v --max-time 5 https://example.com
```

Use multiple observations to identify the bottleneck.

---

## 17. Understand OOM Killer

OOM stands for Out of Memory.

Linux may invoke the Out Of Memory Killer when the system is under severe memory pressure and cannot satisfy memory allocation requirements.

The kernel may terminate selected processes to recover memory.

### Check Kernel Logs for OOM Events

```bash
sudo journalctl -k | grep -i -E 'out of memory|oom|killed process'
```

Alternative:

```bash
dmesg -T | grep -i -E 'out of memory|oom|killed process'
```

Access to kernel messages may be restricted.

### Possible Symptoms

- Application process unexpectedly exits.
- Container terminates.
- Database becomes unavailable.
- System logs show OOM events.
- Memory usage remains unusually high.

### Investigation

Check memory:

```bash
free -h
```

Find memory-intensive processes:

```bash
ps aux --sort=-%mem | head
```

Review application logs:

```bash
sudo journalctl -u myapp -n 100
```

For Docker:

```bash
sudo docker stats --no-stream
```

For Kubernetes:

```bash
kubectl get pods -A
```

Check container termination information where relevant:

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

### Important

An OOM event does not automatically mean that the physical server has permanently run out of RAM.

Container memory limits, cgroups, and other memory constraints can also cause a workload to be terminated.

Investigate the memory limit and resource context.

---

## 18. Understand CPU and Memory Pressure

Linux can experience resource pressure even when a basic usage percentage does not fully explain the problem.

Pressure Stall Information (PSI) provides information about time tasks spend waiting for CPU, memory, or I/O resources.

### Check CPU Pressure

```bash
cat /proc/pressure/cpu
```

### Check Memory Pressure

```bash
cat /proc/pressure/memory
```

### Check I/O Pressure

```bash
cat /proc/pressure/io
```

PSI availability depends on kernel support and configuration.

### Why PSI Is Useful

It can help identify whether tasks are experiencing delays because resources are unavailable.

For example:

- CPU pressure can indicate CPU scheduling contention.
- Memory pressure can indicate memory reclaim delays.
- I/O pressure can indicate storage-related waiting.

PSI should be interpreted alongside application response time and other performance metrics.

---

## 19. Linux Performance Troubleshooting Scenarios

### Scenario 1: Application Is Slow

Observation:

Users report that application responses are slow.

Investigation:

```bash
uptime
```

```bash
top
```

```bash
free -h
```

```bash
df -h
```

```bash
sudo ss -tulnp
```

Check application logs:

```bash
sudo journalctl -u myapp --since "15 minutes ago"
```

Possible causes:

- High CPU usage.
- Memory pressure.
- Disk I/O delays.
- Database response delays.
- Network latency.
- Application-level bottlenecks.

Do not assume that every slow application is caused by high CPU usage.

### Scenario 2: CPU Usage Is Very High

Observation:

The server has sustained high CPU utilization.

Investigation:

```bash
top
```

```bash
ps aux --sort=-%cpu | head
```

```bash
mpstat -P ALL 1
```

Identify the responsible process.

Then inspect:

- Application logs.
- Process behavior.
- Recent deployments.
- Request volume.
- Application configuration.

Possible causes include a legitimate workload increase, inefficient code, a stuck loop, or a background task.

### Scenario 3: Memory Usage Is Increasing

Observation:

Memory availability is decreasing over time.

Investigation:

```bash
free -h
```

```bash
ps aux --sort=-%mem | head
```

```bash
vmstat 1
```

Check OOM events:

```bash
sudo journalctl -k | grep -i oom
```

Possible causes:

- Application memory growth.
- Memory leak.
- Increased workload.
- Excessive caching.
- Container memory limits.

Compare memory usage over time before concluding that a memory leak exists.

### Scenario 4: Disk Space Is Full

Observation:

Application cannot write new files.

Investigation:

```bash
df -h
```

```bash
df -i
```

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

Possible causes:

- Large application logs.
- Backup files.
- Container images and layers.
- Temporary files.
- Database growth.

Do not remove active database or application files without understanding their purpose.

### Scenario 5: High Disk I/O Wait

Observation:

Applications are slow and CPU `wa` time is elevated.

Investigation:

```bash
iostat -xz 1
```

```bash
vmstat 1
```

Possible causes:

- Heavy database activity.
- Slow storage.
- Large backup operations.
- High-volume logging.
- Storage queueing.

Review the workload and storage metrics before changing disk or application configuration.

### Scenario 6: Network Response Is Slow

Observation:

The application cannot communicate reliably with another service.

Investigation:

```bash
ip addr
```

```bash
ip route
```

```bash
ss -s
```

```bash
getent hosts database.internal
```

```bash
curl -v --max-time 5 https://example.com
```

Possible causes:

- DNS issues.
- Network congestion.
- Routing problems.
- Firewall restrictions.
- Remote service delays.
- Packet loss.

Investigate the entire communication path.

### Scenario 7: Application Is Killed Unexpectedly

Observation:

An application process disappears without an expected shutdown.

Investigation:

```bash
sudo journalctl -k | grep -i -E 'oom|killed process'
```

```bash
sudo journalctl -u myapp --since "1 hour ago"
```

```bash
free -h
```

Possible causes:

- OOM Killer.
- Application crash.
- Manual process termination.
- Service management restart.
- Container resource limit.

Use logs and process evidence to identify the actual reason.

---

## 20. Performance Monitoring in AWS EC2

AWS EC2 performance monitoring should include both Linux-level metrics and cloud infrastructure metrics.

### Linux-Level Monitoring

Use:

```bash
top
free -h
df -h
iostat -xz 1
ss -s
```

These help inspect the operating system.

### Amazon CloudWatch

CloudWatch provides metrics and monitoring capabilities for AWS resources.

Common EC2 metrics include:

- CPU utilization.
- Network bytes in and out.
- Network packets in and out.
- Status check results.

Additional memory and disk metrics generally require an agent or another configured monitoring mechanism because they are not available as standard EC2 host metrics in the same way as CPU utilization.

### EBS Monitoring

For EBS-backed storage, review relevant metrics such as:

- Read operations.
- Write operations.
- Read throughput.
- Write throughput.
- Queue length.
- Burst balance for applicable volume types.

### Recommended Approach

Combine:

1. Linux resource monitoring.
2. CloudWatch metrics.
3. Application monitoring.
4. Database monitoring.
5. Network diagnostics.

This helps distinguish operating system problems from infrastructure and application problems.

---

## 21. Performance Monitoring in Docker

Containers consume host resources but can also have configured resource limits.

### Check Running Containers

```bash
sudo docker ps
```

### Monitor Container Resource Usage

```bash
sudo docker stats
```

### Display a Single Snapshot

```bash
sudo docker stats --no-stream
```

### Inspect Container Configuration

```bash
sudo docker inspect CONTAINER_NAME
```

### Check Container Logs

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

### Important Monitoring Areas

- CPU consumption.
- Memory usage.
- Memory limits.
- Container restarts.
- Disk usage.
- Network traffic.
- Container health.

A container can reach its memory limit even when the host still has free memory.

Check container-level resource limits before changing host memory settings.

---

## 22. Performance Monitoring in Kubernetes

Kubernetes workloads also require resource monitoring.

### Check Node Resources

```bash
kubectl top nodes
```

### Check Pod Resources

```bash
kubectl top pods -A
```

These commands require the Metrics Server or another compatible metrics API provider.

### Check Pod Status

```bash
kubectl get pods -A
```

### Inspect a Pod

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

### Check Pod Logs

```bash
kubectl logs POD_NAME -n NAMESPACE --tail=100
```

### Check Previous Container Logs

```bash
kubectl logs POD_NAME -n NAMESPACE --previous
```

This is useful when a container has restarted and previous logs are available.

### Important

Kubernetes resource troubleshooting should include:

- Node capacity.
- Pod resource requests.
- Pod resource limits.
- Container restarts.
- OOMKilled status.
- Application logs.
- Node-level resource usage.

---

## 23. Monitoring with Prometheus and Grafana

Prometheus and Grafana are commonly used for infrastructure monitoring.

### Node Exporter

Node Exporter collects operating system metrics such as:

- CPU.
- Memory.
- Filesystems.
- Disk I/O.
- Network interfaces.
- System load.

### Prometheus

Prometheus scrapes metrics from configured targets and stores time-series data.

### Grafana

Grafana visualizes collected metrics using dashboards and alerts.

### Monitoring Architecture

```text
Linux Server
     |
     v
Node Exporter
     |
     v
Prometheus
     |
     v
Grafana
     |
     v
Dashboards and Alerts
```

### Why This Is Useful

Instead of manually executing monitoring commands on every server, a DevOps engineer can observe metrics from multiple systems in centralized dashboards.

### Important

Metrics show what is happening, but they do not always explain why it is happening.

Combine metrics with:

- Application logs.
- System logs.
- Deployment history.
- Traces.
- Network diagnostics.

---

## 24. Practical Lab: Linux Performance Investigation

Perform these checks on your Ubuntu environment.

### Step 1: Check CPU Information

```bash
lscpu
```

### Step 2: Check System Load

```bash
uptime
```

### Step 3: Monitor Processes

```bash
top
```

Press `q` to exit.

### Step 4: Find High CPU Processes

```bash
ps aux --sort=-%cpu | head
```

### Step 5: Check Memory

```bash
free -h
```

### Step 6: Find High Memory Processes

```bash
ps aux --sort=-%mem | head
```

### Step 7: Check Swap

```bash
swapon --show
```

### Step 8: Check Disk Usage

```bash
df -h
```

### Step 9: Check Inode Usage

```bash
df -i
```

### Step 10: Check Block Devices

```bash
lsblk
```

### Step 11: Check Disk I/O

If sysstat is installed:

```bash
iostat -xz 1 5
```

### Step 12: Check System Statistics

```bash
vmstat 1 5
```

### Step 13: Check Network Sockets

```bash
sudo ss -tulnp
```

### Step 14: Check Network Routes

```bash
ip route
```

### Step 15: Check Failed Services

```bash
systemctl --failed
```

### Step 16: Check OOM Events

```bash
sudo journalctl -k | grep -i -E 'oom|out of memory|killed process'
```

### Step 17: Check CPU Pressure

```bash
cat /proc/pressure/cpu
```

### Step 18: Check Memory Pressure

```bash
cat /proc/pressure/memory
```

### Step 19: Check I/O Pressure

```bash
cat /proc/pressure/io
```

### Step 20: Check Application Logs

Replace `myapp` with the actual service name:

```bash
sudo journalctl -u myapp -n 100
```

### Lab Questions

1. How many CPUs are available?
2. What is the current load average?
3. Which process uses the most CPU?
4. Which process uses the most memory?
5. How much memory is available?
6. Is swap configured?
7. Which filesystem has the highest usage?
8. Is inode usage high?
9. Are there any signs of disk I/O delays?
10. Which network ports are listening?
11. Are any services in a failed state?
12. Are there OOM events in the kernel logs?
13. Does the system expose PSI metrics?
14. What do the application logs show?

Do not kill processes, delete files, or change system resource limits just because a metric looks high. Investigate the workload first.

---

## 25. Best Practices for Linux Performance Monitoring

Follow these practices:

- Monitor CPU, memory, disk, and network together.
- Understand the difference between load average and CPU utilization.
- Review memory availability rather than relying only on free memory.
- Monitor swap activity.
- Track disk usage and inode usage.
- Investigate disk I/O delays.
- Identify high-resource processes.
- Check file descriptor limits when applications report resource errors.
- Review OOM events.
- Monitor application response time.
- Use historical metrics to identify recurring issues.
- Combine Linux metrics with application logs.
- Use CloudWatch for AWS infrastructure monitoring.
- Use Prometheus and Grafana for metrics collection and visualization.
- Monitor Docker and Kubernetes resource limits.
- Establish baseline performance before declaring a system unhealthy.

---

## 26. Interview Questions

**1. What is Linux performance monitoring?**

It is the process of observing system resources and application behavior to identify performance problems.

**2. How do you check CPU usage?**

```bash
top
```

**3. How do you find the process using the most CPU?**

```bash
ps aux --sort=-%cpu | head
```

**4. How do you check memory usage?**

```bash
free -h
```

**5. What is load average?**

It represents the average number of runnable and certain uninterruptible tasks over 1, 5, and 15 minutes.

**6. Does high load average always mean CPU overload?**

No. Load average can also include tasks waiting in uninterruptible states, often related to I/O.

**7. What is swap?**

Swap is disk-backed space used by Linux as part of its virtual memory management.

**8. What is vmstat?**

vmstat displays statistics about processes, memory, swap, I/O, and CPU activity.

**9. What is iostat?**

iostat displays CPU and block device I/O statistics.

**10. What is sar?**

sar collects and reports historical system activity statistics.

**11. What is pidstat?**

pidstat displays resource usage statistics for individual processes.

**12. What is the OOM Killer?**

It is a Linux kernel mechanism that may terminate selected processes when memory allocation cannot be satisfied under severe memory pressure.

**13. How do you check disk usage?**

```bash
df -h
```

**14. How do you check inode usage?**

```bash
df -i
```

**15. How do you identify high disk usage directories?**

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

**16. What does high I/O wait indicate?**

It indicates that CPU time is being spent idle while I/O is outstanding. Storage or other I/O delays may be involved.

**17. How do you monitor Docker resource usage?**

```bash
sudo docker stats
```

**18. How do you check Kubernetes resource usage?**

```bash
kubectl top nodes
kubectl top pods -A
```

**19. What is Node Exporter?**

Node Exporter collects Linux system metrics for Prometheus.

**20. Why should performance monitoring use multiple metrics?**

A single metric may not reveal the actual bottleneck. Combining CPU, memory, disk, network, and application metrics provides better diagnostic evidence.

---

## 27. Key Takeaways

- Linux performance depends on CPU, memory, disk, network, and application behavior.
- `top` monitors processes and system activity.
- `ps` helps identify resource-intensive processes.
- `free` displays memory information.
- `vmstat` provides system performance statistics.
- `iostat` monitors storage I/O.
- `mpstat` provides CPU statistics.
- `sar` helps analyze historical performance.
- `pidstat` provides process-level statistics.
- `df` and `du` help investigate disk usage.
- OOM Killer events can terminate processes under memory pressure.
- PSI provides additional information about resource pressure.
- CloudWatch monitors AWS infrastructure metrics.
- Docker and Kubernetes have their own resource limits.
- Prometheus and Grafana help centralize performance monitoring.

**Final takeaway:** A DevOps engineer should not simply react to high CPU, memory, or disk usage. They should collect evidence, identify the actual bottleneck, understand its impact, and verify that the corrective action improves application performance.
