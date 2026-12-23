
# Linux Troubleshooting Interview Questions and Practical Exercises

## 1. Introduction

Linux troubleshooting is one of the most important skills for a DevOps Engineer.

Interviewers often ask scenario-based questions to understand how you investigate problems in real environments.

They want to know:

- Which commands you use.
- How you identify the problem.
- How you investigate possible causes.
- How you confirm the root cause.
- How you apply a safe fix.
- How you verify the result.

This document contains practical Linux troubleshooting questions and exercises.

## 2. Basic Linux Troubleshooting Questions

### Q1. A Linux server is running slowly. How do you troubleshoot it?

**Answer:**

First, I check overall system health and identify which resource may be causing the slowdown.

Commands:

```bash
uptime
top
free -h
df -h
```

Check CPU-consuming processes:

```bash
ps aux --sort=-%cpu | head -n 10
```

Check memory-consuming processes:

```bash
ps aux --sort=-%mem | head -n 10
```

Check disk I/O:

```bash
iostat -xz 1 5
```

**Investigation:**

1. Check load average.
2. Identify CPU-intensive processes.
3. Check available memory.
4. Check disk usage.
5. Investigate disk I/O.
6. Review application logs.

Do not assume the cause without collecting evidence.

### Q2. How do you identify a process consuming high CPU?

**Answer:**

Use:

```bash
top
```

Or:

```bash
ps aux --sort=-%cpu | head -n 10
```

To inspect a specific process:

```bash
ps -p PID -o pid,ppid,user,%cpu,%mem,cmd
```

Replace `PID` with the actual process ID.

### Q3. How do you identify a process consuming high memory?

**Answer:**

Use:

```bash
free -h
```

Then:

```bash
ps aux --sort=-%mem | head -n 10
```

Investigate the process and its memory usage over time.

### Q4. How do you check disk space?

**Answer:**

```bash
df -h
```

To check inode usage:

```bash
df -i
```

To identify large directories:

```bash
sudo du -xhd1 / | sort -h
```

### Q5. What is the difference between `df` and `du`?

**Answer:**

| Command | Purpose |
|---|---|
| `df -h` | Displays filesystem-level disk usage |
| `du -sh DIRECTORY` | Displays disk space used by a directory |

Example:

```bash
df -h
du -sh /var/log
```

### Q6. How do you check running processes?

**Answer:**

```bash
ps aux
```

For real-time process monitoring:

```bash
top
```

To find a specific process:

```bash
pgrep -a nginx
```

### Q7. How do you check whether a Linux service is running?

**Answer:**

```bash
systemctl status SERVICE_NAME
```

Example:

```bash
sudo systemctl status nginx
```

### Q8. How do you identify failed systemd services?

**Answer:**

```bash
systemctl --failed
```

This lists systemd units in a failed state.

### Q9. How do you check Linux logs?

**Answer:**

For system logs:

```bash
sudo journalctl -b
```

For service logs:

```bash
sudo journalctl -u nginx
```

For recent log entries:

```bash
sudo journalctl -u nginx -n 100
```

### Q10. How do you check the last system boot time?

**Answer:**

```bash
who -b
```

For uptime:

```bash
uptime
```

## 3. Linux Networking Troubleshooting Questions

### Q11. A server cannot access the internet. How do you troubleshoot it?

**Answer:**

I investigate network configuration, routing, DNS, and connectivity.

Check network interfaces:

```bash
ip addr
```

Check routing:

```bash
ip route
```

Test connectivity to an IP address:

```bash
ping -c 4 8.8.8.8
```

Check DNS:

```bash
getent hosts google.com
```

Test HTTPS connectivity:

```bash
curl -I https://google.com
```

**Investigation:**

- Check whether the interface has an IP address.
- Check the default route.
- Test IP connectivity.
- Check DNS resolution.
- Investigate firewall and cloud networking rules.

### Q12. What is the difference between connection refused and connection timed out?

**Answer:**

**Connection refused:**

The connection attempt was actively rejected. A common reason is that no process is listening on the destination port.

**Connection timed out:**

The connection attempt did not receive a response within the allowed time.

Possible causes include:

- Firewall filtering.
- Network routing problems.
- Unreachable destination.
- Remote system not responding.

The error message alone does not confirm the root cause.

### Q13. How do you check whether a port is listening?

**Answer:**

```bash
sudo ss -tulnp
```

To check a specific port:

```bash
sudo ss -tulnp | grep ':8080'
```

### Q14. How do you identify which process is using a port?

**Answer:**

```bash
sudo lsof -i :8080
```

Or:

```bash
sudo ss -tulnp | grep ':8080'
```

### Q15. How do you troubleshoot DNS resolution failure?

**Answer:**

Check DNS resolution:

```bash
getent hosts example.com
```

Query DNS:

```bash
dig example.com
```

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Check name service configuration:

```bash
cat /etc/nsswitch.conf
```

Compare DNS resolution with direct IP connectivity.

### Q16. How do you check network connectivity to a particular port?

**Answer:**

```bash
nc -vz SERVER_IP PORT
```

Example:

```bash
nc -vz 192.168.1.10 3306
```

This checks whether a TCP connection can be established to the destination port.

## 4. Linux Permission Troubleshooting Questions

### Q17. An application reports Permission Denied. How do you troubleshoot it?

**Answer:**

First, check the file permissions and ownership.

```bash
ls -l FILE_NAME
```

Check directory permissions:

```bash
namei -l /path/to/file
```

Check ownership:

```bash
stat FILE_NAME
```

Check ACL:

```bash
getfacl FILE_NAME
```

Then investigate the user running the application.

**Important:**

Do not immediately use `chmod 777`.

Identify the actual permission problem and apply the least-privilege correction.

### Q18. What is the difference between `chmod` and `chown`?

**Answer:**

| Command | Purpose |
|---|---|
| `chmod` | Changes file permissions |
| `chown` | Changes file ownership |

Examples:

```bash
chmod 640 file.txt
```

```bash
sudo chown appuser:appgroup file.txt
```

### Q19. How do you check which user is running an application?

**Answer:**

```bash
ps -eo user,pid,cmd | grep APPLICATION_NAME
```

For a systemd service:

```bash
systemctl show SERVICE_NAME -p User
```

## 5. Linux Service and Boot Troubleshooting Questions

### Q20. A service is failing to start. What do you check?

**Answer:**

Check service status:

```bash
sudo systemctl status nginx
```

Check service logs:

```bash
sudo journalctl -u nginx -n 100
```

Check configuration:

```bash
sudo nginx -t
```

Check whether the required port is already in use:

```bash
sudo ss -tulnp | grep ':80'
```

Investigate the actual error before making changes.

### Q21. How do you check boot errors?

**Answer:**

```bash
sudo journalctl -b -p err
```

Check failed services:

```bash
systemctl --failed
```

### Q22. How do you investigate slow Linux boot?

**Answer:**

```bash
systemd-analyze
```

```bash
systemd-analyze blame
```

```bash
systemd-analyze critical-chain
```

These commands help investigate boot timing and service dependencies.

### Q23. What is emergency mode?

**Answer:**

Emergency mode is a minimal recovery environment used when Linux cannot complete normal startup.

Possible causes include:

- Filesystem problems.
- Incorrect `/etc/fstab`.
- Missing required storage devices.
- Root filesystem problems.

Useful commands:

```bash
journalctl -xb
```

```bash
systemctl --failed
```

```bash
lsblk -f
```

### Q24. How do you investigate a failed filesystem mount?

**Answer:**

Check the mount configuration:

```bash
cat /etc/fstab
```

Check block devices:

```bash
lsblk -f
```

Check UUIDs:

```bash
sudo blkid
```

Inspect boot logs:

```bash
sudo journalctl -b
```

Review the failing mount before making changes.

## 6. Docker Troubleshooting Questions

### Q25. A Docker container is not running. How do you investigate it?

**Answer:**

List all containers:

```bash
sudo docker ps -a
```

Check container logs:

```bash
sudo docker logs CONTAINER_NAME
```

Inspect container details:

```bash
sudo docker inspect CONTAINER_NAME
```

Check exit code:

```bash
sudo docker inspect --format '{{.State.ExitCode}}' CONTAINER_NAME
```

Investigate application startup errors and container configuration.

### Q26. A Docker container is running, but the application is not accessible. What do you check?

**Answer:**

Check container status:

```bash
sudo docker ps
```

Check port mapping:

```bash
sudo docker port CONTAINER_NAME
```

Inspect container logs:

```bash
sudo docker logs CONTAINER_NAME
```

Check application listening address inside the container:

```bash
sudo docker exec CONTAINER_NAME ss -tulnp
```

Also investigate:

- Host port mapping.
- Application bind address.
- Host firewall.
- Cloud Security Group.
- Network configuration.

### Q27. Two Docker containers cannot communicate. What do you check?

**Answer:**

List Docker networks:

```bash
sudo docker network ls
```

Inspect a network:

```bash
sudo docker network inspect NETWORK_NAME
```

Check containers:

```bash
sudo docker ps
```

Investigate:

- Whether both containers share a network.
- Whether the correct service name is used.
- Whether the destination service is listening.
- Whether the application uses the correct port.

### Q28. How do you check Docker logs?

**Answer:**

```bash
sudo docker logs CONTAINER_NAME
```

Display the latest 100 lines:

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

Follow logs:

```bash
sudo docker logs -f CONTAINER_NAME
```

### Q29. A Docker container exits immediately after starting. Why?

**Answer:**

A container normally stops when its main process exits.

Possible causes:

- Application startup failure.
- Invalid command or entrypoint.
- Missing environment variables.
- Missing dependencies.
- Configuration errors.

Investigate using:

```bash
sudo docker logs CONTAINER_NAME
```

```bash
sudo docker inspect CONTAINER_NAME
```

## 7. Application Troubleshooting Questions

### Q30. An application is not responding. How do you troubleshoot it?

**Answer:**

First, identify whether the problem is with the application, server, or network.

Check service status:

```bash
systemctl status APPLICATION_NAME
```

Check application logs:

```bash
sudo journalctl -u APPLICATION_NAME -n 100
```

Check listening ports:

```bash
sudo ss -tulnp
```

Test the local application:

```bash
curl -v http://127.0.0.1:8080
```

Check resource usage:

```bash
top
free -h
df -h
```

Then investigate the actual failure.

### Q31. An application works locally but not from outside. What do you check?

**Answer:**

Check the listening address:

```bash
sudo ss -tulnp | grep ':8080'
```

Test locally:

```bash
curl -v http://127.0.0.1:8080
```

Investigate:

- Application bind address.
- Host firewall.
- Cloud Security Group.
- Network ACL.
- Routing.
- Port mapping, if using Docker.

### Q32. How do you troubleshoot ECONNREFUSED 127.0.0.1:3306?

**Answer:**

This error means the application attempted to connect to `127.0.0.1` on TCP port `3306`, but the connection was refused.

Possible causes:

- No database process is listening there.
- Database is listening on a different address or port.
- Incorrect application database configuration.
- Application and database are in separate containers.

Commands:

```bash
sudo ss -tulnp | grep ':3306'
```

```bash
sudo docker ps -a
```

```bash
sudo docker network ls
```

```bash
sudo docker logs DATABASE_CONTAINER
```

If application and MySQL are separate containers, verify that they share a suitable Docker network and that the application uses the correct database service hostname.

Do not assume the database is stopped without checking.

## 8. AWS EC2 Troubleshooting Questions

### Q33. An EC2 instance is running, but SSH is unavailable. What do you check?

**Answer:**

Investigate:

1. EC2 instance state.
2. EC2 status checks.
3. Security Group inbound rules.
4. Network ACL.
5. Route table.
6. Public IP or private connectivity.
7. SSH service.
8. Host firewall.

If another access method is available, inspect the operating system:

```bash
sudo systemctl status ssh
```

```bash
sudo ss -tulnp | grep ':22'
```

### Q34. An EC2 application is not accessible through its public IP. What do you check?

**Answer:**

Check:

- Application process.
- Application listening address.
- Application port.
- Host firewall.
- Security Group inbound rules.
- Network ACL.
- Subnet route table.
- Internet Gateway and public IP configuration.

Test locally:

```bash
curl -v http://127.0.0.1:8080
```

Check listening ports:

```bash
sudo ss -tulnp | grep ':8080'
```

### Q35. An EC2 root filesystem is full. What do you do?

**Answer:**

Check:

```bash
df -h
```

```bash
df -i
```

```bash
sudo du -xhd1 / | sort -h
```

Investigate large logs, application files, Docker storage, and backup files.

If the underlying EBS volume needs expansion:

1. Review the current volume and filesystem layout.
2. Take a suitable snapshot.
3. Increase the EBS volume size.
4. Extend the partition if one exists and needs expansion.
5. Grow the filesystem using the correct filesystem-specific procedure.
6. Verify with `lsblk` and `df -h`.

## 9. Practical Exercises

Complete these exercises on a Linux system or a test EC2 instance.

### Exercise 1: Identify High CPU Usage

Run:

```bash
uptime
top
ps aux --sort=-%cpu | head -n 10
```

Tasks:

1. Identify system load average.
2. Identify the highest CPU-consuming process.
3. Record its PID.
4. Inspect the process command.

### Exercise 2: Investigate Memory Usage

Run:

```bash
free -h
```

```bash
ps aux --sort=-%mem | head -n 10
```

Tasks:

1. Identify total memory.
2. Identify available memory.
3. Find the largest memory-consuming processes.
4. Explain why cached memory is not automatically a problem.

### Exercise 3: Investigate Disk Usage

Run:

```bash
df -h
```

```bash
df -i
```

```bash
sudo du -xhd1 / | sort -h
```

Tasks:

1. Identify filesystems with high usage.
2. Check inode usage.
3. Find large directories.
4. Explain the difference between disk capacity and inode exhaustion.

### Exercise 4: Investigate a Service

Run:

```bash
systemctl --failed
```

Then select an available service:

```bash
systemctl status SERVICE_NAME
```

Inspect its logs:

```bash
sudo journalctl -u SERVICE_NAME -n 50
```

Tasks:

1. Identify the service state.
2. Find recent error messages.
3. Explain the service's purpose.

### Exercise 5: Investigate Network Connectivity

Run:

```bash
ip addr
ip route
```

Test IP connectivity:

```bash
ping -c 4 8.8.8.8
```

Check DNS:

```bash
getent hosts google.com
```

Test HTTPS:

```bash
curl -I https://google.com
```

Tasks:

1. Identify the default route.
2. Check IP connectivity.
3. Check DNS resolution.
4. Explain what each test proves and what it does not prove.

### Exercise 6: Investigate a Listening Port

Run:

```bash
sudo ss -tulnp
```

Check a specific port:

```bash
sudo ss -tulnp | grep ':22'
```

Tasks:

1. Identify listening ports.
2. Identify associated processes where visible.
3. Understand the difference between TCP and UDP listeners.

### Exercise 7: Investigate Application Logs

Run:

```bash
sudo journalctl -b -p err
```

For a particular service:

```bash
sudo journalctl -u SERVICE_NAME -n 100
```

Tasks:

1. Identify error messages.
2. Find the service that generated them.
3. Separate confirmed facts from possible causes.

### Exercise 8: Investigate Docker Container Status

If Docker is available:

```bash
sudo docker ps -a
```

Select a container:

```bash
sudo docker logs CONTAINER_NAME
```

Inspect it:

```bash
sudo docker inspect CONTAINER_NAME
```

Tasks:

1. Identify container state.
2. Review application logs.
3. Check its exit code if stopped.
4. Identify possible startup problems.

Do not restart or remove containers during this exercise.

## 10. Scenario-Based Interview Practice

### Scenario 1

A Linux server is showing 95% CPU usage.

What do you check first?

Expected investigation:

```bash
uptime
top
ps aux --sort=-%cpu | head
```

Identify the process responsible and investigate its workload.

### Scenario 2

A server has 2 GB of free disk space, but an application cannot create files.

What do you investigate?

Expected investigation:

```bash
df -h
df -i
findmnt -T /path/to/application
```

Possible causes include inode exhaustion, filesystem permissions, read-only mounts, or application-specific limits.

### Scenario 3

An application reports connection refused on port 8080.

What do you check?

Expected investigation:

```bash
sudo ss -tulnp | grep ':8080'
```

```bash
curl -v http://127.0.0.1:8080
```

Also investigate application logs, listening address, and network configuration.

### Scenario 4

A service works manually but fails after reboot.

What do you check?

Expected investigation:

```bash
sudo journalctl -u SERVICE_NAME -b
```

```bash
systemctl cat SERVICE_NAME
```

```bash
systemctl list-dependencies SERVICE_NAME
```

Investigate startup dependencies, environment files, mounts, and service configuration.

### Scenario 5

An EC2 instance is running, but the application cannot be accessed externally.

What do you check?

Expected investigation:

```bash
sudo ss -tulnp
```

```bash
curl -v http://127.0.0.1:8080
```

Also inspect Security Groups, network ACLs, routing, and the host firewall.

### Scenario 6

A Docker application cannot connect to a MySQL container.

What do you check?

Expected investigation:

```bash
sudo docker ps -a
```

```bash
sudo docker network ls
```

```bash
sudo docker inspect APPLICATION_CONTAINER
```

```bash
sudo docker logs DATABASE_CONTAINER
```

Investigate container networking, database availability, service names, ports, and application configuration.

## 11. How to Explain Troubleshooting in an Interview

Use this structure when answering a troubleshooting question:

### 1. Understand

Explain the reported problem.

### 2. Investigate

Mention the commands you would use.

### 3. Analyze

Explain what information you expect from those commands.

### 4. Identify

Describe possible causes and how you would confirm the root cause.

### 5. Fix

Explain the controlled correction based on the evidence.

### 6. Verify

Explain how you would confirm that the issue is resolved.

### Example Answer

**Question:** A Linux server is running slowly. How do you troubleshoot it?

**Answer:**

First, I check overall system health using `uptime`, `top`, `free -h`, and `df -h`.

Then I identify whether the issue is related to CPU, memory, disk, or network resources.

If CPU usage is high, I identify the responsible process using `ps` or `top`.

If memory usage is high, I inspect available memory and check for possible OOM events.

If disk usage is high, I use `df` and `du` to identify large files and directories.

I also check application and system logs.

After identifying the actual cause, I apply a controlled fix and verify the application and system health.

## 12. Important Troubleshooting Commands Reference

| Command | Purpose |
|---|---|
| `uptime` | Check system load and uptime |
| `top` | Monitor processes and resources |
| `ps aux` | List processes |
| `free -h` | Check memory |
| `vmstat` | Check system resource statistics |
| `iostat` | Check disk I/O |
| `df -h` | Check filesystem usage |
| `df -i` | Check inode usage |
| `du -sh` | Check directory size |
| `lsblk -f` | Inspect block devices |
| `ip addr` | Check network interfaces |
| `ip route` | Check routing table |
| `ping` | Test ICMP connectivity |
| `getent hosts` | Test name resolution through system configuration |
| `dig` | Query DNS |
| `curl` | Test application and HTTP connectivity |
| `nc` | Test TCP or UDP connectivity |
| `ss -tulnp` | Inspect listening sockets |
| `lsof` | Inspect open files and sockets |
| `systemctl status` | Check service status |
| `systemctl --failed` | List failed units |
| `journalctl` | Inspect systemd journal |
| `dmesg` | Inspect kernel messages |
| `docker ps -a` | List Docker containers |
| `docker logs` | Inspect container logs |
| `docker inspect` | Inspect container configuration and state |
| `kubectl logs` | Inspect Kubernetes container logs |

## 13. Final Takeaways

- Linux troubleshooting requires a systematic approach.
- Understand the problem before selecting commands.
- Check CPU, memory, disk, and network resources.
- Use logs to investigate application and service failures.
- Understand the difference between connection refused and connection timed out.
- Check permissions and ownership before changing file access.
- Investigate Docker and AWS networking separately from application issues.
- Do not assume a root cause from one error message.
- Avoid unnecessary restarts and destructive commands.
- Verify the system after every corrective change.
- Explain your troubleshooting process clearly during interviews.
