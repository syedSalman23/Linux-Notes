
# Linux Kernel Namespaces and Cgroups

## 1. Introduction

Linux containers depend on features provided by the Linux kernel.

Two important kernel features are:

1. **Namespaces** – provide isolation by controlling what a process can see.
2. **Control groups (cgroups)** – manage and limit the resources that processes can use.

These features help make containers possible.

For example, Docker can use Linux namespaces to give containers separate views of:

- Processes.
- Network interfaces.
- Hostnames.
- Mount points.
- User and group IDs.
- Inter-process communication resources.

Docker can use cgroups to control resources such as:

- CPU.
- Memory.
- Process count.
- Disk I/O.

### Why Should DevOps Engineers Understand These Concepts?

Understanding namespaces and cgroups helps when troubleshooting:

- Containers that cannot access expected files.
- Applications that cannot communicate over the network.
- Containers with unexpected process visibility.
- Containers that consume too much memory.
- CPU throttling.
- Out-of-memory termination.
- Process-limit errors.
- Kubernetes resource limits.

---

## 2. What Are Linux Namespaces?

A namespace is a Linux kernel feature that provides an isolated view of a particular system resource.

Processes inside different namespaces can have separate views of the same resource type.

For example, two containers can have different hostnames even though they run on the same Linux host.

### Example: PID Namespace

Imagine a Linux host running several processes.

```text
Linux Host
 |
 ├── Process A
 ├── Process B
 └── Process C
```

A container can have its own process namespace.

```text
Linux Host
 |
 ├── Host Process A
 |
 └── Container
      |
      ├── Process 1
      └── Process 2
```

A process inside the container may see itself as PID 1.

On the host, that same process has a different process ID.

### Important

Namespaces provide isolation, but they do not automatically make a container completely secure.

Container security also depends on:

- Linux capabilities.
- User permissions.
- Seccomp.
- AppArmor or SELinux.
- Filesystem permissions.
- Runtime configuration.
- Kernel security.

---

## 3. Types of Linux Namespaces

Linux provides several namespace types.

| Namespace | Purpose |
|---|---|
| PID | Isolates process ID numbers and process visibility |
| NET | Isolates network interfaces, routes, and network-related resources |
| MNT | Isolates mount points and filesystem mount views |
| UTS | Isolates hostname and NIS domain name |
| IPC | Isolates inter-process communication resources |
| USER | Isolates user and group ID mappings and related privilege views |
| CGROUP | Isolates the view of the cgroup hierarchy |
| TIME | Provides isolated views of certain system clocks |

The TIME namespace is available on modern Linux kernels, but it is less commonly discussed in basic container troubleshooting.

---

## 4. PID Namespace

PID stands for Process Identifier.

Every process running on Linux has a process ID.

A PID namespace provides an isolated view of process IDs.

### Without PID Namespace Isolation

Processes on the host share the host's PID namespace.

### With PID Namespace Isolation

A container can have its own process ID view.

Example:

```text
Host PID Namespace

PID 1
 |
PID 2500
 |
PID 2510


Container PID Namespace

PID 1
 |
PID 2
```

The process shown as PID 1 inside the container can have a different PID on the host.

### Check Host Processes

```bash
ps aux
```

Displays processes visible in the current PID namespace.

### Display Process IDs

```bash
ps -ef
```

Displays process information in a detailed format.

### Check Current Process ID

```bash
echo $$
```

Displays the process ID of the current shell.

### Inspect the PID Namespace

```bash
readlink /proc/self/ns/pid
```

Example output:

```text
pid:[4026531836]
```

The namespace identifier is system-specific.

### View Process Namespace Information

```bash
lsns -t pid
```

Displays PID namespaces known to the system, subject to permissions and process availability.

### Important: PID 1 Inside a Container

The first process in a new PID namespace is assigned PID 1.

It has special responsibilities.

For example:

- It can receive signals such as SIGTERM.
- It should handle or forward signals appropriately.
- It should reap orphaned child processes.

Some applications do not behave like full init systems.

This is why some container deployments use a small init process to help manage child processes and signals.

### Docker Example

```bash
docker run -d --name pid-test nginx:stable
```

Check the process list inside the container:

```bash
docker exec pid-test ps -ef
```

The available `ps` command and its output depend on the container image.

Check the host-visible container process:

```bash
docker top pid-test
```

`docker top` displays processes running in the specified container from the host's perspective.

---

## 5. Network Namespace

A network namespace provides an isolated network environment.

It can have its own:

- Network interfaces.
- IP addresses.
- Routing tables.
- Firewall rules.
- Network sockets.
- Network-related protocol configuration.

### Example

```text
Linux Host Network Namespace
 |
 ├── eth0
 └── docker0


Container Network Namespace
 |
 ├── lo
 └── eth0
```

A container's `eth0` is separate from the host's physical network interface.

Docker connects container networking to host networking using mechanisms such as virtual Ethernet pairs and Linux bridges.

### Check Host Network Interfaces

```bash
ip addr show
```

### Check Container Network Interfaces

```bash
docker exec <container-name> ip addr show
```

Replace `<container-name>` with the actual container name.

The container image must include the `ip` command.

### Check Host Routing Table

```bash
ip route
```

### Check Container Routing Table

```bash
docker exec <container-name> ip route
```

### Inspect Docker Network Configuration

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect <network-name>
```

### Inspect Container Network Settings

```bash
docker inspect <container-name>
```

Look for the `NetworkSettings` section.

### Important

A container network namespace provides isolation, but containers can still communicate through networks to which they are connected.

Network isolation depends on the actual network configuration and firewall rules.

---

## 6. Mount Namespace

A mount namespace isolates the mount points visible to a process.

It allows different processes to have different views of mounted filesystems.

### Example

```text
Host Mount Namespace
 |
 ├── /
 ├── /var
 └── /data


Container Mount Namespace
 |
 ├── /
 ├── /proc
 └── /app
```

A container can have its own filesystem view even though it uses the host kernel.

### Why Is This Important?

A container should normally see only the filesystem paths made available to it.

Docker commonly uses:

- Image filesystem layers.
- A writable container layer.
- Bind mounts.
- Named volumes.
- Other mount configuration.

### Check Filesystem Mounts on the Host

```bash
findmnt
```

### Check Mounts Inside a Container

```bash
docker exec <container-name> mount
```

The container image must include the `mount` command.

### Inspect Container Mounts

```bash
docker inspect <container-name>
```

Look for the `Mounts` section.

### Example: Bind Mount

```bash
docker run -d \
  --name web \
  -v /opt/app-data:/app/data \
  nginx:stable
```

This mounts the host path `/opt/app-data` inside the container at `/app/data`.

The actual data and permissions depend on the host directory and mount configuration.

### Security Warning

Do not mount sensitive host directories into containers unless required.

For example, mounting the Docker socket or sensitive system directories can give a container significant access to the host.

---

## 7. UTS Namespace

UTS stands for Unix Time-Sharing.

The UTS namespace isolates the hostname and NIS domain name.

### Why Is It Useful?

Different containers can have different hostnames while running on the same Linux host.

Example:

```text
Linux Host
Hostname: ubuntu-server


Container A
Hostname: web-server


Container B
Hostname: database-server
```

### Check Hostname

```bash
hostname
```

### Check Container Hostname

```bash
docker exec <container-name> hostname
```

### Run a Container with a Custom Hostname

```bash
docker run -d \
  --name hostname-test \
  --hostname app-server \
  nginx:stable
```

Check the hostname:

```bash
docker exec hostname-test hostname
```

Expected output:

```text
app-server
```

The hostname inside the container does not change the host's hostname.

---

## 8. IPC Namespace

IPC stands for Inter-Process Communication.

IPC namespaces isolate certain IPC resources.

These include:

- System V IPC objects.
- POSIX message queues.

Processes in different IPC namespaces have separate views of these resources.

### Why Is IPC Isolation Important?

Applications use IPC mechanisms to communicate between processes.

Namespaces help prevent unrelated groups of processes from sharing the same IPC resources unintentionally.

### Inspect IPC Namespace

```bash
readlink /proc/self/ns/ipc
```

Example output:

```text
ipc:[4026531839]
```

The actual namespace identifier varies.

### List IPC Resources

```bash
ipcs -a
```

Displays System V IPC resources visible in the current IPC namespace.

---

## 9. User Namespace

A user namespace isolates user and group ID mappings.

It allows a process to have different user IDs inside and outside a namespace.

### Example

A process can appear as:

```text
Inside Namespace:
UID 0
```

But map to an unprivileged user ID on the host.

This allows certain operations to be performed with namespace-scoped privileges rather than host-wide root privileges.

### Why Is It Useful?

User namespaces can reduce the impact of running container processes with elevated privileges inside the container.

They are also used by rootless container configurations.

### Inspect User Namespace

```bash
readlink /proc/self/ns/user
```

### Inspect UID Mapping

```bash
cat /proc/self/uid_map
```

### Inspect GID Mapping

```bash
cat /proc/self/gid_map
```

The mappings show how user and group IDs are translated between namespaces.

### Important Security Point

Root inside a user namespace is not necessarily root on the host.

However, the exact privileges depend on the configured mappings, capabilities, kernel behavior, and access to host resources.

User namespaces improve isolation but should not be treated as a complete security boundary by themselves.

---

## 10. Cgroup Namespace

The cgroup namespace isolates the view of the cgroup hierarchy.

A process inside a cgroup namespace can see a different cgroup path view from the host.

This does not mean the namespace creates CPU or memory limits.

Resource accounting and control are handled by cgroups.

### Inspect Cgroup Namespace

```bash
readlink /proc/self/ns/cgroup
```

### View Process Cgroup Membership

```bash
cat /proc/self/cgroup
```

The output describes the cgroup membership of the current process.

---

## 11. Time Namespace

Time namespaces provide isolated views of certain system clocks.

They can affect:

- Monotonic clock offsets.
- Boot-time clock offsets.

They do not create a completely independent system clock for every application.

Time namespaces are less commonly needed in normal Docker troubleshooting.

### Inspect Time Namespace

```bash
readlink /proc/self/ns/time
```

### Inspect Time Namespace For Children

```bash
readlink /proc/self/ns/time_for_children
```

The availability of these files depends on the Linux kernel and system configuration.

---

## 12. How to Inspect Linux Namespaces

Linux exposes namespace information through the `/proc` filesystem.

Each process has namespace references under:

```text
/proc/<PID>/ns/
```

### Inspect Current Process Namespaces

```bash
ls -l /proc/self/ns/
```

You may see entries such as:

```text
cgroup
ipc
mnt
net
pid
pid_for_children
time
time_for_children
user
uts
```

The entries available depend on the kernel.

### Inspect a Specific Process

```bash
ls -l /proc/1/ns/
```

This displays namespace references for PID 1 in the current PID namespace.

### Inspect Namespace Information Using lsns

```bash
lsns
```

Displays namespace information.

Display only network namespaces:

```bash
lsns -t net
```

Display only mount namespaces:

```bash
lsns -t mnt
```

Display only user namespaces:

```bash
lsns -t user
```

Display only PID namespaces:

```bash
lsns -t pid
```

`lsns` is provided by the `util-linux` package on common Linux distributions.

### Compare Namespace IDs

```bash
readlink /proc/self/ns/net
```

```bash
readlink /proc/1/ns/net
```

Different identifiers indicate different network namespaces.

If the identifiers match, both processes refer to the same network namespace.

---

## 13. What Are Control Groups (cgroups)?

Control groups, commonly called cgroups, are a Linux kernel feature used to organize processes and control their resource usage.

They allow administrators and container runtimes to:

- Limit resource usage.
- Monitor resource consumption.
- Prioritize workloads.
- Control process allocation.

### Example

Imagine a Linux server running three containers.

```text
Linux Host
 |
 +-- Container A
 |     CPU: Limited
 |     Memory: 512 MB
 |
 +-- Container B
 |     CPU: Limited
 |     Memory: 1 GB
 |
 +-- Container C
       CPU: Limited
       Memory: 256 MB
```

Cgroups can be used to enforce resource controls for these workloads.

### Why Are cgroups Important?

Without resource controls, a process could consume excessive host resources.

For example:

- One application could consume most available memory.
- A process could use excessive CPU.
- A workload could create too many processes.
- Heavy I/O could affect other workloads.

Cgroups help manage these situations.

---

## 14. Difference Between Namespaces and Cgroups

This is an important interview topic.

| Feature | Namespaces | Cgroups |
|---|---|---|
| Main purpose | Isolation | Resource management |
| Controls visibility | Yes | No, not its main purpose |
| Separates process views | Yes | No |
| CPU limits | No | Yes |
| Memory limits | No | Yes |
| Process ID isolation | Yes | No |
| Process count limits | No | Yes, using the pids controller |
| Network namespace isolation | Yes | No |

### Simple Explanation

Namespaces answer:

"What can this process see?"

Cgroups answer:

"How much of the system's resources can this process use?"

Both are important for container isolation and resource management.

---

## 15. Cgroup Versions

Linux supports two major cgroup versions.

1. cgroups v1
2. cgroups v2

### cgroups v1

cgroups v1 uses separate hierarchies for resource controllers in many configurations.

For example:

- CPU hierarchy.
- Memory hierarchy.
- Block I/O hierarchy.

This can make resource organization more complex.

### cgroups v2

cgroups v2 uses a unified hierarchy.

It provides a more consistent model for managing resources.

Common controllers include:

- CPU.
- Memory.
- I/O.
- PIDs.

### Check the Cgroup Filesystem

```bash
mount | grep cgroup
```

### Check for cgroups v2

```bash
stat -fc %T /sys/fs/cgroup
```

On a cgroups v2 system, the output is commonly:

```text
cgroup2fs
```

On a cgroups v1 system, the output may differ.

### Check Available Controllers

On a cgroups v2 system:

```bash
cat /sys/fs/cgroup/cgroup.controllers
```

The output depends on the kernel and system configuration.

You may see controllers such as:

```text
cpuset cpu io memory pids
```

Not every controller is necessarily available or enabled for every cgroup.

---

## 16. Important cgroups v2 Files

On systems using cgroups v2, resource information is exposed through files under:

```text
/sys/fs/cgroup/
```

The exact hierarchy depends on systemd and other cgroup configuration.

Important files include:

| File | Purpose |
|---|---|
| `cgroup.controllers` | Controllers available to the cgroup |
| `cgroup.subtree_control` | Controllers enabled for child cgroups |
| `cpu.max` | CPU bandwidth limit |
| `cpu.stat` | CPU usage and throttling statistics |
| `memory.current` | Current memory usage |
| `memory.max` | Memory limit |
| `memory.events` | Memory event counters |
| `pids.current` | Current number of processes |
| `pids.max` | Process limit |
| `io.stat` | I/O statistics, when supported |

### Check Current Cgroup

```bash
cat /proc/self/cgroup
```

On a typical cgroups v2 system, output may look like:

```text
0::/user.slice/user-1000.slice/session-2.scope
```

The exact path is system-specific.

### Check Root Cgroup Memory

```bash
cat /sys/fs/cgroup/memory.current
```

Displays current memory usage for the root cgroup.

### Check Root Cgroup Memory Limit

```bash
cat /sys/fs/cgroup/memory.max
```

The value may be:

```text
max
```

This indicates no explicit maximum is configured at that cgroup level.

### Check CPU Limit

```bash
cat /sys/fs/cgroup/cpu.max
```

Example:

```text
200000 100000
```

This represents a CPU quota of 200,000 microseconds in a period of 100,000 microseconds.

That corresponds to a limit of approximately two CPUs' worth of CPU time.

### Check Process Limit

```bash
cat /sys/fs/cgroup/pids.current
```

Displays the current number of processes counted by the PIDs controller.

```bash
cat /sys/fs/cgroup/pids.max
```

Displays the process limit.

A value of `max` means no explicit maximum is configured at that cgroup level.

**Important:** These root-level values describe the root cgroup, not necessarily a specific container. Inspect the relevant process or container cgroup to understand its actual limits.

---

## 17. CPU Resource Management

The CPU controller allows resource management for processes.

In cgroups v2, CPU limits can be controlled using:

```text
cpu.max
```

The format is:

```text
MAX PERIOD
```

Example:

```text
50000 100000
```

This represents 50% of one CPU's processing capacity over the configured period.

### Docker CPU Limit Example

```bash
docker run -d \
  --name cpu-test \
  --cpus=0.5 \
  nginx:stable
```

The container is limited to approximately half of one CPU's capacity.

### CPU Shares or Weight

CPU weight controls relative CPU allocation when workloads compete for CPU time.

It does not represent a strict CPU percentage limit.

### Check CPU Usage

```bash
docker stats
```

This displays live resource usage for running containers.

### Important

A CPU limit does not guarantee that an application will use that much CPU.

The application must have enough work to consume the available CPU capacity.

---

## 18. Memory Resource Management

The memory controller allows Linux to track and limit memory consumption.

### Docker Memory Limit

```bash
docker run -d \
  --name memory-test \
  --memory=512m \
  nginx:stable
```

This sets a memory limit of 512 MB.

### Check Container Memory Usage

```bash
docker stats memory-test
```

### Check Host Memory

```bash
free -h
```

Pay attention to the `available` column.

### What Happens When a Container Exceeds Its Memory Limit?

Depending on the cgroup and kernel configuration, an allocation may fail or the kernel may invoke memory reclaim and OOM handling.

A process may be terminated by an out-of-memory mechanism.

The container may then exit or restart according to its restart policy.

### Check Kernel Messages

```bash
sudo dmesg -T | grep -i -E 'oom|out of memory|killed process'
```

Access to kernel messages depends on permissions and system configuration.

### Important

A container memory limit is not the same as guaranteed memory reservation.

Also consider:

- Memory used by the host.
- Memory used by other containers.
- Kernel memory accounting behavior.
- Application memory requirements.
- Memory available to the whole machine.

---

## 19. Process Limits Using the PIDs Controller

The PIDs controller limits the number of processes that can be created in a cgroup.

This can help prevent a process from creating an excessive number of child processes.

### Docker Example

```bash
docker run -d \
  --name process-test \
  --pids-limit=100 \
  nginx:stable
```

This sets a process limit for the container.

### Inspect Process Information

```bash
docker top process-test
```

### Why Is This Useful?

A misbehaving application might create too many processes.

This can cause:

- Resource exhaustion.
- Difficulty starting new processes.
- Application failures.
- Host instability.

A process limit can reduce the impact of this type of problem.

---

## 20. I/O Resource Management

The cgroup I/O controller supports resource accounting and, where available and configured, I/O control.

It can help manage disk-related workloads.

Examples include:

- Database containers.
- Log processing workloads.
- Backup jobs.
- Data processing applications.

On cgroups v2 systems, I/O information may be available through:

```text
io.stat
```

### Inspect I/O Statistics

```bash
cat /sys/fs/cgroup/io.stat
```

The output depends on the devices and cgroup configuration.

### Docker I/O Controls

Docker supports certain block I/O controls, but availability and behavior depend on the storage driver, kernel, device, and cgroup configuration.

Do not assume that a particular I/O limit works identically on every Linux host.

---

## 21. How Docker Uses Namespaces and Cgroups

Docker uses Linux kernel features to provide container isolation and resource management.

### Simplified Architecture

```text
Docker CLI
    |
Docker Daemon
    |
containerd
    |
runc
    |
Linux Kernel
    |
    +-- Namespaces
    |     |
    |     +-- PID
    |     +-- NET
    |     +-- MNT
    |     +-- UTS
    |     +-- IPC
    |     +-- USER
    |
    +-- cgroups
          |
          +-- CPU
          +-- Memory
          +-- PIDs
          +-- I/O
```

### Namespaces Provide Isolation

For example:

- Separate process views.
- Separate network interfaces.
- Separate hostnames.
- Separate mount views.

### Cgroups Provide Resource Controls

For example:

- CPU limits.
- Memory limits.
- Process count limits.
- I/O controls.

### Important

Docker is not the only technology that uses namespaces and cgroups.

Other container platforms and system-management tools can also use these Linux kernel features.

---

## 22. Inspect Docker Resource Configuration

### Check Running Containers

```bash
docker ps
```

### Display Resource Usage

```bash
docker stats
```

### Inspect a Container

```bash
docker inspect <container-name>
```

Look for the `HostConfig` section.

Important configuration fields may include:

- `Memory`
- `NanoCpus`
- `CpuQuota`
- `CpuPeriod`
- `PidsLimit`

The values depend on how the container was started.

### Inspect Memory Limit

```bash
docker inspect -f '{{.HostConfig.Memory}}' <container-name>
```

The result is normally expressed in bytes.

A result of `0` generally means no explicit memory limit was configured through that field.

### Inspect CPU Configuration

```bash
docker inspect -f '{{.HostConfig.NanoCpus}}' <container-name>
```

A value of `0` generally means no CPU limit was set through that field.

Docker may use other CPU configuration fields depending on how the container was started.

### Inspect PID Limit

```bash
docker inspect -f '{{.HostConfig.PidsLimit}}' <container-name>
```

The exact field value depends on Docker configuration and version.

### Important

The requested Docker configuration does not always tell the complete story of actual resource consumption.

Use `docker stats`, host monitoring, and cgroup information together.

---

## 23. Docker Resource Limit Examples

### Limit Memory

```bash
docker run -d \
  --name app-memory \
  --memory=256m \
  nginx:stable
```

### Limit CPU

```bash
docker run -d \
  --name app-cpu \
  --cpus=0.5 \
  nginx:stable
```

### Limit Process Count

```bash
docker run -d \
  --name app-process \
  --pids-limit=100 \
  nginx:stable
```

### Combine Resource Limits

```bash
docker run -d \
  --name limited-app \
  --memory=512m \
  --cpus=1.0 \
  --pids-limit=100 \
  nginx:stable
```

This configures:

- 512 MB maximum memory.
- Approximately one CPU's capacity.
- A process limit of 100.

The values are examples. Choose production limits based on application behavior, workload testing, and available host resources.

---

## 24. systemd and cgroups

Modern Linux distributions commonly use systemd to manage services and organize processes into cgroups.

For example:

```text
system.slice
 |
 +-- ssh.service
 |
 +-- docker.service
 |
 +-- nginx.service
```

Each systemd service can have its own cgroup.

This helps systemd organize and monitor service resource usage.

### View the Cgroup Tree

```bash
systemd-cgls
```

Displays the cgroup hierarchy.

### Monitor Cgroup Resource Usage

```bash
systemd-cgtop
```

Displays resource usage by cgroup.

### Check a Service

```bash
systemctl status docker
```

This checks the Docker service on systems where it is managed by systemd.

### View Service Cgroup Information

```bash
systemctl show docker -p ControlGroup
```

This displays the cgroup path associated with the Docker service.

### Important

Docker containers may have their own cgroups beneath a systemd-managed hierarchy.

The exact layout depends on the cgroup driver and system configuration.

---

## 25. Container Security and Namespaces

Namespaces help isolate processes, but they do not provide complete security by themselves.

Container security also depends on several mechanisms.

### 25.1 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller units.

A container should receive only the capabilities it requires.

Docker supports dropping capabilities.

Example:

```bash
docker run -d \
  --name secure-web \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  nginx:stable
```

This example drops all capabilities and adds `NET_BIND_SERVICE`.

Whether an application works with this configuration depends on its actual requirements.

Do not copy capability settings into production without testing.

### 25.2 Seccomp

Seccomp restricts which system calls a process can use.

Docker commonly applies a default seccomp profile unless configured otherwise.

A restricted system-call set can reduce the kernel attack surface available to a container.

### 25.3 AppArmor and SELinux

These Linux security mechanisms provide additional access-control policies.

They can restrict which files, resources, and operations a process can access.

### 25.4 Rootless Containers

Rootless container configurations reduce the need for a root-owned container daemon.

They can improve security by reducing the privileges held by container-management processes.

### 25.5 Practical Security Principle

Use multiple security layers:

```text
Container Security
 |
 +-- Namespaces
 +-- cgroups
 +-- Linux Capabilities
 +-- Seccomp
 +-- AppArmor / SELinux
 +-- User Permissions
 +-- Filesystem Permissions
 +-- Network Controls
```

No single mechanism replaces the others.

---

## 26. Troubleshooting Namespaces and Cgroups

### Scenario 1: Container Cannot See an Expected Process

Check container processes:

```bash
docker exec <container-name> ps -ef
```

Check host-visible processes:

```bash
docker top <container-name>
```

Possible reasons:

- PID namespace isolation.
- The process is not running.
- The container uses a different process namespace.
- The application process has exited.

Remember that process visibility differs between namespaces.

### Scenario 2: Container Cannot Access a Host File

Check mounts:

```bash
docker inspect <container-name>
```

Look at the `Mounts` section.

Check container filesystem:

```bash
docker exec <container-name> ls -l /path/to/file
```

Check host filesystem:

```bash
ls -l /path/to/file
```

Possible causes:

- The host path is not mounted.
- Incorrect container destination path.
- File ownership or permission issue.
- SELinux or AppArmor restrictions.
- The container is using a different mount namespace.

Do not change host permissions broadly without understanding the access requirement.

### Scenario 3: Container Cannot Communicate With Another Container

Check:

```bash
docker network ls
```

Inspect the network:

```bash
docker network inspect <network-name>
```

Inspect container network configuration:

```bash
docker inspect <container-name>
```

Possible causes:

- Different network namespaces.
- Containers are not attached to the same network.
- Incorrect service name.
- Application not listening.
- Port or firewall issue.

### Scenario 4: Container Uses Too Much CPU

Check:

```bash
docker stats
```

Check host CPU usage:

```bash
top
```

Check process-level CPU usage:

```bash
ps aux --sort=-%cpu | head
```

Possible causes:

- CPU-intensive workload.
- Infinite loop or runaway process.
- High request volume.
- Missing resource limits.
- Application performance problem.

### Scenario 5: Container Uses Too Much Memory

Check:

```bash
docker stats
```

Check host memory:

```bash
free -h
```

Check kernel messages:

```bash
sudo dmesg -T | grep -i -E 'oom|out of memory|killed process'
```

Possible causes:

- Memory leak.
- Large workload.
- Excessive application concurrency.
- Incorrect memory limit.
- Host memory pressure.

### Scenario 6: Container Fails to Create More Processes

Check:

```bash
docker top <container-name>
```

Inspect the configured PID limit:

```bash
docker inspect -f '{{.HostConfig.PidsLimit}}' <container-name>
```

On a cgroups v2 system, inspect the relevant cgroup's `pids.current` and `pids.max` files.

Possible causes:

- Process limit reached.
- Application creating too many child processes.
- Resource exhaustion.
- A process management problem.

### Scenario 7: Container Is Being Killed Due to Memory Pressure

Check container status:

```bash
docker ps -a
```

Check container logs:

```bash
docker logs <container-name>
```

Check resource usage:

```bash
docker stats
```

Check kernel messages:

```bash
sudo dmesg -T | grep -i -E 'oom|out of memory|killed process'
```

Possible causes:

- Container memory limit reached.
- Host-wide memory pressure.
- Application memory leak.
- Workload requires more memory.
- Another process is consuming host memory.

Do not assume every container exit is caused by OOM. Check the exit status, logs, and kernel evidence.

---

## 27. Practical Lab 1: Inspect Linux Namespaces

This lab uses inspection commands and does not change namespace configuration.

### Step 1: Check Current Process ID

```bash
echo $$
```

### Step 2: Inspect Current Process Namespaces

```bash
ls -l /proc/self/ns/
```

### Step 3: Inspect Host PID 1 Namespaces

```bash
ls -l /proc/1/ns/
```

### Step 4: Inspect Network Namespace

```bash
readlink /proc/self/ns/net
```

### Step 5: Inspect PID Namespace

```bash
readlink /proc/self/ns/pid
```

### Step 6: Inspect Mount Namespace

```bash
readlink /proc/self/ns/mnt
```

### Step 7: Inspect User Namespace

```bash
readlink /proc/self/ns/user
```

### Step 8: List Network Namespaces

```bash
lsns -t net
```

### Step 9: List PID Namespaces

```bash
lsns -t pid
```

### Step 10: Check Namespace Information for Docker

If a test container is already running:

```bash
docker inspect <container-name>
```

You can also inspect the container's host-visible process ID and compare namespace information under `/proc/<PID>/ns/`.

Replace `<PID>` with the container's host process ID.

---

## 28. Practical Lab 2: Inspect Cgroups

This lab reads cgroup information without changing resource limits.

### Step 1: Check Cgroup Membership

```bash
cat /proc/self/cgroup
```

### Step 2: Check Cgroup Filesystem

```bash
stat -fc %T /sys/fs/cgroup
```

### Step 3: Check Available Controllers

```bash
cat /sys/fs/cgroup/cgroup.controllers
```

This file is available on cgroups v2 systems.

### Step 4: Check Current Memory Usage

```bash
cat /sys/fs/cgroup/memory.current
```

This command applies to cgroups v2.

### Step 5: Check Memory Limit

```bash
cat /sys/fs/cgroup/memory.max
```

### Step 6: Check CPU Configuration

```bash
cat /sys/fs/cgroup/cpu.max
```

### Step 7: Check Process Count

```bash
cat /sys/fs/cgroup/pids.current
```

### Step 8: Check Process Limit

```bash
cat /sys/fs/cgroup/pids.max
```

### Step 9: View systemd Cgroups

```bash
systemd-cgls
```

### Step 10: Monitor Cgroup Usage

```bash
systemd-cgtop
```

**Important:** The root cgroup values are not necessarily the limits for a particular container. Inspect the correct cgroup path before drawing conclusions.

---

## 29. Practical Lab 3: Run a Container with Resource Limits

This lab creates a disposable container with example CPU, memory, and process limits.

**Safety:** The lab uses a container named `linux-notes-limited`. It does not require restarting Docker or changing existing containers.

### Step 1: Start a Limited Container

```bash
docker run -d \
  --name linux-notes-limited \
  --memory=256m \
  --cpus=0.5 \
  --pids-limit=100 \
  nginx:stable
```

### Step 2: Check Container Status

```bash
docker ps
```

### Step 3: Check Resource Usage

```bash
docker stats linux-notes-limited
```

Press `Ctrl+C` to exit the live statistics view.

### Step 4: Inspect Memory Configuration

```bash
docker inspect -f '{{.HostConfig.Memory}}' linux-notes-limited
```

The result is expressed in bytes.

### Step 5: Inspect CPU Configuration

```bash
docker inspect -f '{{.HostConfig.NanoCpus}}' linux-notes-limited
```

### Step 6: Inspect Process Limit

```bash
docker inspect -f '{{.HostConfig.PidsLimit}}' linux-notes-limited
```

### Step 7: Inspect Container Processes

```bash
docker top linux-notes-limited
```

### Step 8: Clean Up the Test Container

```bash
docker stop linux-notes-limited
```

```bash
docker rm linux-notes-limited
```

### Step 9: Verify Cleanup

```bash
docker ps -a
```

The named test container should no longer appear.

---

## 30. Practical Lab 4: Explore a Separate Namespace with unshare

The `unshare` command starts a process with selected namespaces separated from the caller's namespaces.

This lab demonstrates a separate network namespace.

### Step 1: Check Whether unshare Is Available

```bash
which unshare
```

### Step 2: Inspect the Current Network Namespace

```bash
readlink /proc/self/ns/net
```

### Step 3: Create a Temporary Network Namespace

```bash
unshare --net sh
```

This opens a shell in a new network namespace.

Depending on system configuration, the command may require privileges or may be restricted.

### Step 4: Inspect Interfaces Inside the New Namespace

From the new shell, run:

```bash
ip addr show
```

You will normally see a loopback interface.

It may be down.

### Step 5: Check the Network Namespace Identifier

```bash
readlink /proc/self/ns/net
```

Compare the result with the value from the original shell.

### Step 6: Exit the Temporary Shell

```bash
exit
```

The process and its temporary namespace are released when no processes reference that namespace.

### Important

The new network namespace does not automatically receive an external network connection.

This lab is intended to demonstrate isolation, not internet connectivity.

If `unshare` fails, do not change host security settings just to make the lab work. The system may restrict namespace creation, including in some managed or WSL environments.

---

## 31. Best Practices for DevOps Engineers

1. Understand the difference between namespaces and cgroups.
2. Use namespaces to reason about process and network isolation.
3. Apply CPU limits to workloads where appropriate.
4. Apply memory limits based on measured application requirements.
5. Use process limits to reduce the impact of runaway process creation.
6. Monitor container resource usage.
7. Inspect cgroup information when investigating resource limits.
8. Understand whether the host uses cgroups v1 or v2.
9. Do not assume root inside a container is host root.
10. Use user namespaces or rootless containers where appropriate.
11. Avoid unnecessary Linux capabilities.
12. Use seccomp and AppArmor or SELinux where suitable.
13. Do not expose sensitive host filesystem paths to containers.
14. Investigate OOM evidence before concluding that memory caused a container exit.
15. Avoid modifying cgroup files directly on production systems without understanding the resource hierarchy.

---

## 32. Important Interview Questions

### Q1. What are Linux namespaces?

Namespaces are Linux kernel features that provide isolated views of system resources to processes.

### Q2. What are cgroups?

Cgroups are Linux kernel features used to organize processes and manage their resource consumption.

### Q3. What is the difference between namespaces and cgroups?

Namespaces provide isolation. Cgroups manage and limit resource usage.

### Q4. What is a PID namespace?

It provides an isolated view of process IDs and process visibility.

### Q5. What is a network namespace?

It provides an isolated network environment with separate network interfaces, routes, and network resources.

### Q6. What is a mount namespace?

It provides an isolated view of filesystem mount points.

### Q7. What is a UTS namespace?

It isolates the hostname and NIS domain name.

### Q8. What is a user namespace?

It provides isolated user and group ID mappings.

### Q9. What is an IPC namespace?

It isolates certain inter-process communication resources.

### Q10. What is a cgroup namespace?

It provides an isolated view of the cgroup hierarchy.

### Q11. What is cgroups v2?

It is a unified cgroup hierarchy that provides resource management through controllers such as CPU, memory, I/O, and PIDs.

### Q12. What is the purpose of the memory controller?

It accounts for memory usage and can enforce memory limits for a cgroup.

### Q13. What is the purpose of the CPU controller?

It supports CPU resource accounting and controls such as CPU bandwidth limits and relative weights.

### Q14. What is the PIDs controller?

It limits the number of processes that can be created within a cgroup.

### Q15. What happens when a container exceeds its memory limit?

The kernel may reclaim memory, reject allocations, or invoke OOM handling. A process may be terminated depending on the situation and configuration.

### Q16. How do you check Docker container resource usage?

```bash
docker stats
```

### Q17. How do you inspect a container's CPU and memory configuration?

```bash
docker inspect <container-name>
```

Look at the relevant `HostConfig` fields.

### Q18. How do you check cgroup membership?

```bash
cat /proc/self/cgroup
```

### Q19. How do you check the cgroup version?

```bash
stat -fc %T /sys/fs/cgroup
```

A result of `cgroup2fs` normally indicates cgroups v2.

### Q20. How do you inspect Linux namespaces?

```bash
ls -l /proc/self/ns/
```

You can also use:

```bash
lsns
```

### Q21. Does running a container as root mean it is host root?

Not necessarily. User namespace mappings and other security controls can change the privileges available to the process on the host.

### Q22. Are namespaces alone enough to secure containers?

No. Container security also depends on capabilities, seccomp, AppArmor or SELinux, filesystem permissions, user configuration, and other controls.

### Q23. Why are cgroups important in Kubernetes?

Cgroups help enforce resource controls for workloads, including CPU and memory requests and limits as implemented by the container runtime and operating system.

---

## 33. Key Takeaways

- Linux namespaces provide isolation.
- Cgroups manage and limit resource usage.
- PID namespaces isolate process ID views.
- Network namespaces isolate networking resources.
- Mount namespaces isolate filesystem mount views.
- UTS namespaces isolate hostnames.
- IPC namespaces isolate communication resources.
- User namespaces isolate user and group ID mappings.
- Cgroup namespaces isolate the view of the cgroup hierarchy.
- Time namespaces provide isolated views of certain system clocks.
- cgroups v1 uses separate resource hierarchies in many configurations.
- cgroups v2 provides a unified hierarchy.
- CPU controllers manage CPU allocation and limits.
- Memory controllers track and limit memory usage.
- PIDs controllers limit process creation.
- Docker uses namespaces and cgroups for container isolation and resource management.
- `docker stats` helps monitor container resources.
- `/proc` exposes useful process and namespace information.
- `lsns` helps inspect Linux namespaces.
- `systemd-cgls` displays the cgroup hierarchy.
- Namespace and cgroup concepts are important for Docker and Kubernetes troubleshooting.

---

## 34. Next Topic

Next file:

**Linux Security in Containerized Environments**

Topics will include:

- Container security risks.
- Root and non-root containers.
- Docker socket security.
- Linux capabilities.
- Seccomp.
- AppArmor and SELinux.
- Read-only filesystems.
- Privileged containers.
- Image security.
- Secrets management.
- Container hardening.
- Practical security checks and troubleshooting.
