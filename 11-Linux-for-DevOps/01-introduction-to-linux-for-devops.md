
# Introduction to Linux for DevOps

## 1. What Is Linux in DevOps?

Linux is one of the most important operating systems used in DevOps environments.

DevOps engineers use Linux to manage servers, deploy applications, automate tasks, troubleshoot problems, and operate cloud infrastructure.

Many DevOps tools and platforms run on Linux.

Examples:

- AWS EC2 Linux instances.
- Docker containers.
- Kubernetes worker nodes.
- Jenkins servers.
- GitHub Actions self-hosted runners.
- Terraform execution environments.
- Prometheus and Grafana servers.
- Nginx web servers.
- Database servers.

Understanding Linux helps DevOps engineers manage infrastructure and troubleshoot real-world application problems.

---

## 2. Why Linux Is Important for DevOps Engineers

DevOps involves continuous software development, testing, deployment, and infrastructure management.

Linux supports these activities because it provides:

- Command-line administration.
- Bash scripting.
- Process and service management.
- Network configuration.
- File and permission management.
- Package management.
- Log analysis.
- Automation support.
- Container runtime support.

### Example

Suppose a team deploys a Spring Boot application on an AWS EC2 Ubuntu server.

A DevOps engineer may need to:

1. Connect to the server using SSH.
2. Install required packages.
3. Configure application environment variables.
4. Start the application.
5. Check whether the application process is running.
6. Verify the listening port.
7. Inspect application logs.
8. Configure reverse proxy access.
9. Monitor system resources.
10. Troubleshoot failures.

These activities require practical Linux knowledge.

---

## 3. Where Linux Is Used in the DevOps Lifecycle

Linux is involved in different stages of the software delivery lifecycle.

| DevOps Stage | Linux Usage |
|---|---|
| Development | Run applications and development tools |
| Source control | Use Git and repository tools |
| Build | Run Maven, Gradle, npm, and other build tools |
| Testing | Execute automated tests |
| CI/CD | Run Jenkins agents and pipeline commands |
| Containerization | Build and run Docker containers |
| Orchestration | Operate Kubernetes nodes and workloads |
| Deployment | Deploy applications to Linux servers |
| Monitoring | Collect logs, metrics, and system information |
| Troubleshooting | Investigate application and infrastructure failures |

Linux is not limited to server administration. It is part of the entire DevOps workflow.

---

## 4. Linux in AWS Cloud Infrastructure

AWS provides different services that use or support Linux workloads.

### AWS EC2

EC2 provides virtual machines on which you can run Linux distributions such as Ubuntu.

Common administrative tasks:

- Connect through SSH.
- Install packages.
- Manage services.
- Configure firewalls.
- Monitor disk and memory.
- Review system logs.
- Apply security updates.

Useful commands:

```bash
uname -r
hostname
uptime
free -h
df -h
```

### AWS VPC

A Linux server communicates through network interfaces and IP addresses inside an AWS VPC.

Useful commands:

```bash
ip addr
ip route
ss -tulnp
```

### AWS EBS

EBS provides block storage volumes for EC2 instances.

Linux administrators manage attached storage using tools such as:

```bash
lsblk
df -h
mount
findmnt
```

### AWS Systems Manager

Systems Manager can provide managed access and administration capabilities for supported EC2 instances.

Linux administration can be performed through supported Systems Manager features without relying entirely on SSH.

---

## 5. Linux in Docker

Docker uses Linux kernel features to run isolated containers.

Linux provides important container functionality through mechanisms such as:

- Namespaces.
- Control groups (cgroups).
- Capabilities.
- Seccomp.
- Filesystem isolation.

### Example

Run an Nginx container:

```bash
sudo docker run -d -p 8080:80 --name nginx-test nginx
```

Check running containers:

```bash
sudo docker ps
```

View container logs:

```bash
sudo docker logs nginx-test
```

Open a shell inside a container when the image provides one:

```bash
sudo docker exec -it nginx-test sh
```

### Why Linux Knowledge Is Important for Docker

A DevOps engineer needs to understand:

- Container processes.
- Container networking.
- Mounted volumes.
- File permissions.
- Container resource usage.
- Container logs.
- Host and container connectivity.

Docker does not eliminate the need for Linux knowledge.

Containers share the host Linux kernel, so understanding the host is important.

---

## 6. Linux in Kubernetes

Kubernetes uses Linux infrastructure to run containerized workloads on Linux nodes.

A Linux worker node provides the operating system environment for:

- Kubelet.
- Container runtime.
- Network components.
- Storage components.
- Container processes.

### Common Kubernetes-Related Linux Tasks

Check services:

```bash
systemctl status kubelet
```

Check container runtime processes:

```bash
ps aux | grep containerd
```

Inspect network interfaces:

```bash
ip addr
```

Check disk usage:

```bash
df -h
```

Check memory:

```bash
free -h
```

### Why Linux Knowledge Is Important for Kubernetes

When a Kubernetes workload fails, the problem may involve:

- Node resource exhaustion.
- Container runtime problems.
- Filesystem space.
- Network connectivity.
- Permissions.
- Kernel behavior.
- System services.

Understanding Linux helps investigate these problems beyond Kubernetes commands alone.

---

## 7. Linux in CI/CD Pipelines

CI/CD pipelines commonly execute commands on Linux environments.

A pipeline may perform:

1. Source code checkout.
2. Dependency installation.
3. Application compilation.
4. Automated testing.
5. Docker image building.
6. Image publishing.
7. Application deployment.

Example Linux commands in a pipeline:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "Checking application files"

pwd
ls -la

echo "Checking Java version"

java -version

echo "Building application"

mvn clean package

echo "Build completed"
```

### Why Linux Is Important in CI/CD

DevOps engineers need to troubleshoot:

- Permission denied errors.
- Missing executables.
- Incorrect environment variables.
- Disk space issues.
- Build failures.
- Process failures.
- Network connectivity problems.
- Incorrect file paths.

Many CI/CD failures require Linux troubleshooting skills.

---

## 8. Linux Automation with Bash

Bash scripting helps automate repetitive administration tasks.

Examples:

- Disk usage monitoring.
- Memory monitoring.
- Application health checks.
- Log cleanup.
- Backup operations.
- Service monitoring.
- Deployment preparation.

### Example: Check Disk Usage

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

df -h /
```

### Example: Check Application Service

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

SERVICE_NAME="nginx"

if systemctl is-active --quiet "$SERVICE_NAME"; then
    echo "$SERVICE_NAME is running"
else
    echo "$SERVICE_NAME is not running"
    exit 1
fi
```

### Example: Check Application Health

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_URL="http://127.0.0.1:8080/health"

if curl -fsS --max-time 5 "$APP_URL" > /dev/null; then
    echo "Application is healthy"
else
    echo "Application health check failed"
    exit 1
fi
```

Automation should include input validation, error handling, logging, and appropriate permissions.

---

## 9. Important Linux Commands for DevOps Engineers

A DevOps engineer should be comfortable with these command categories.

### 9.1 File and Directory Management

```bash
pwd
ls -la
cd
mkdir
touch
cp
mv
rm
find
```

Used for managing application files, configurations, and deployment directories.

### 9.2 User and Permission Management

```bash
whoami
id
groups
chmod
chown
sudo
```

Used for managing access and fixing permission-related problems.

### 9.3 Process Management

```bash
ps aux
top
pgrep
kill
jobs
```

Used for identifying and managing running processes.

### 9.4 Service Management

```bash
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl enable nginx
```

Used for managing system services.

Use restart commands only when required and approved, especially on production systems.

### 9.5 Log Management

```bash
journalctl
tail
grep
less
head
```

Used to investigate application and operating system events.

### 9.6 Network Troubleshooting

```bash
ip addr
ip route
ping
curl
ss
getent
```

Used to investigate connectivity, DNS, ports, and network interfaces.

### 9.7 Storage Management

```bash
lsblk
df -h
du -sh
findmnt
mount
```

Used to inspect disks, filesystems, mounts, and disk usage.

### 9.8 Package Management

```bash
apt update
apt upgrade
apt install
apt remove
dpkg -l
```

Used to install, update, and inspect software on Ubuntu.

---

## 10. Linux Troubleshooting in Real DevOps Scenarios

### Scenario 1: Application Is Not Running

Check the application process:

```bash
ps aux | grep application
```

Check the service:

```bash
systemctl status application
```

Check service logs:

```bash
journalctl -u application -n 100
```

The objective is to identify whether the application process is running and what errors appear in its logs.

### Scenario 2: Application Port Is Not Listening

Check listening ports:

```bash
sudo ss -tulnp
```

If the expected port is missing, investigate:

- Application startup.
- Configuration.
- Application logs.
- Network binding.
- Service dependencies.

### Scenario 3: Disk Space Is Full

Check filesystem usage:

```bash
df -h
```

Find large directories:

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

Investigate:

- Application logs.
- Temporary files.
- Old backups.
- Container storage.
- Unused application data.

Do not delete files simply because they are large. Confirm their purpose first.

### Scenario 4: High CPU Usage

Check system activity:

```bash
top
```

List processes by CPU usage:

```bash
ps aux --sort=-%cpu | head
```

Identify the responsible process and investigate its application logs and workload.

### Scenario 5: High Memory Usage

Check memory:

```bash
free -h
```

Identify processes:

```bash
ps aux --sort=-%mem | head
```

Investigate memory consumption and application behavior before taking action.

### Scenario 6: Permission Denied During Deployment

Check the current user:

```bash
whoami
```

Check file ownership:

```bash
ls -l application.sh
```

Check directory permissions:

```bash
ls -ld /opt/application
```

Investigate the deployment user and the permissions required by the application.

Do not immediately use `chmod 777`.

### Scenario 7: Application Cannot Connect to MySQL

Check whether MySQL is listening:

```bash
sudo ss -tulnp | grep 3306
```

Check name resolution where a hostname is used:

```bash
getent hosts mysql
```

Test TCP connectivity:

```bash
nc -vz mysql 3306
```

Investigate:

- Database availability.
- Database listening address.
- Application database host configuration.
- Container networking.
- Firewall rules.
- Credentials and database permissions.

A connection error alone does not prove that MySQL is stopped.

---

## 11. Linux Monitoring in DevOps

Linux monitoring provides information about the health of a server.

Common monitoring areas:

| Resource | Command |
|---|---|
| CPU | `top` |
| Memory | `free -h` |
| Disk | `df -h` |
| Directory usage | `du -sh` |
| Processes | `ps aux` |
| Network sockets | `ss -tulnp` |
| Services | `systemctl --failed` |
| System logs | `journalctl` |

### Monitoring with Prometheus and Node Exporter

Node Exporter collects Linux system metrics and exposes them for Prometheus to scrape.

Metrics can include:

- CPU usage.
- Memory information.
- Disk filesystem statistics.
- Network statistics.
- System load.

Prometheus stores and evaluates metrics.

Grafana can visualize the metrics using dashboards.

### Typical Monitoring Architecture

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

Linux fundamentals help engineers understand the underlying metrics and investigate problems.

---

## 12. Linux Security in DevOps

Security must be considered while managing Linux infrastructure.

Important practices:

- Use individual user accounts.
- Restrict sudo privileges.
- Secure SSH.
- Configure firewalls.
- Apply security updates.
- Protect application secrets.
- Monitor authentication logs.
- Use appropriate file permissions.
- Secure container workloads.
- Maintain backups.

### Example: Protect Application Secrets

Avoid storing passwords directly in scripts or Git repositories.

Use an approved secret management system and restrict access to application configuration.

### Example: Secure Docker Access

Do not grant Docker access to untrusted users.

On a conventional rootful Docker installation, Docker group membership can provide privileges effectively equivalent to root.

### Example: Secure AWS Access

Use IAM roles for EC2 applications when appropriate instead of storing long-lived AWS access keys directly on a server.

---

## 13. A Practical Linux Workflow for a DevOps Engineer

Consider an application deployment to an Ubuntu EC2 server.

A possible operational workflow:

### Step 1: Connect to the Server

```bash
ssh -i my-key.pem ubuntu@SERVER_IP
```

### Step 2: Check System Information

```bash
hostname
uptime
uname -r
```

### Step 3: Check Disk and Memory

```bash
df -h
free -h
```

### Step 4: Check Application Files

```bash
ls -la /opt/application
```

### Step 5: Check Application Service

```bash
systemctl status application
```

### Step 6: Check Listening Port

```bash
sudo ss -tulnp
```

### Step 7: Review Application Logs

```bash
sudo journalctl -u application -n 100
```

### Step 8: Test Application Health

```bash
curl -fsS http://127.0.0.1:8080/health
```

The exact endpoint depends on the application.

### Step 9: Check Network Connectivity

```bash
ip route
```

### Step 10: Review Firewall

```bash
sudo ufw status verbose
```

### Step 11: Document Findings

Record:

- Application state.
- Resource usage.
- Listening ports.
- Relevant log messages.
- Connectivity results.
- Changes made.
- Verification results.

This workflow provides a structured starting point for Linux-based DevOps troubleshooting.

---

## 14. Practical Lab: Linux Commands for DevOps

Run the following commands on your Ubuntu environment.

These commands are primarily for system inspection.

### Exercise 1: Identify the Operating System

```bash
cat /etc/os-release
```

### Exercise 2: Check Kernel Version

```bash
uname -r
```

### Exercise 3: Check System Uptime

```bash
uptime
```

### Exercise 4: Check CPU and Memory

```bash
top
```

Press `q` to exit.

```bash
free -h
```

### Exercise 5: Check Disk Usage

```bash
df -h
```

### Exercise 6: Check Running Processes

```bash
ps aux
```

### Exercise 7: Check Running Services

```bash
systemctl --type=service --state=running
```

### Exercise 8: Check Listening Ports

```bash
sudo ss -tulnp
```

### Exercise 9: Review Recent System Logs

```bash
sudo journalctl -n 50
```

### Exercise 10: Check Network Interfaces

```bash
ip addr
```

### Exercise 11: Check Routing Table

```bash
ip route
```

### Exercise 12: Check Application Connectivity

```bash
curl -I https://example.com
```

### Exercise 13: Check Failed Services

```bash
systemctl --failed
```

### Lab Questions

1. Which Linux distribution are you using?
2. Which kernel version is running?
3. How long has the system been running?
4. How much memory is available?
5. Which filesystem has the most usage?
6. Which processes consume the most CPU?
7. Which services are running?
8. Which ports are listening?
9. Which network interfaces are available?
10. What is the default route?
11. Are any services in a failed state?
12. Can the system reach the external website?

---

## 15. Important DevOps Linux Interview Questions

**1. Why is Linux important in DevOps?**

Linux is widely used for servers, cloud infrastructure, containers, automation, and CI/CD systems.

**2. How do you check disk usage on Linux?**

```bash
df -h
```

**3. How do you identify high CPU-consuming processes?**

```bash
ps aux --sort=-%cpu | head
```

**4. How do you check memory usage?**

```bash
free -h
```

**5. How do you check whether a service is running?**

```bash
systemctl status service_name
```

**6. How do you check listening ports?**

```bash
sudo ss -tulnp
```

**7. How do you check application logs?**

```bash
journalctl -u application -n 100
```

**8. How do you troubleshoot a permission denied error?**

Check the current user, file ownership, file permissions, directory permissions, and the specific operation that failed.

**9. How do you troubleshoot an application that is not reachable?**

Check application health, process status, listening ports, firewall rules, routing, DNS, and cloud network controls.

**10. Why is Bash scripting important for DevOps?**

Bash scripting automates repetitive administration, monitoring, deployment, and troubleshooting tasks.

**11. What is the role of Linux in Docker?**

Linux provides the kernel features used for container isolation and resource management.

**12. Why is Linux knowledge important for Kubernetes?**

Kubernetes nodes run operating system services, container runtimes, networking components, and container processes that often require Linux troubleshooting.

**13. What is Node Exporter?**

Node Exporter collects system metrics from Linux and other supported systems for Prometheus monitoring.

**14. Why do DevOps engineers need to understand Linux networking?**

They need to troubleshoot connectivity, DNS, ports, routing, firewalls, and application communication.

**15. Why is Linux security important in CI/CD?**

CI/CD environments access source code, credentials, build artifacts, and deployment infrastructure. Linux security helps protect these resources.

---

## 16. Key Takeaways

- Linux is a core technology in DevOps environments.
- Linux is used in AWS, Docker, Kubernetes, and CI/CD systems.
- Bash automates repetitive operational tasks.
- Process and service management help troubleshoot application problems.
- Log analysis is important for operational support.
- Linux networking helps identify connectivity issues.
- Storage and resource monitoring help maintain server health.
- Linux permissions and security controls protect infrastructure.
- Prometheus and Node Exporter provide system monitoring.
- Practical Linux knowledge improves DevOps troubleshooting.
- Always investigate before changing a production server.

**Final takeaway:** A DevOps engineer should be comfortable using Linux to deploy applications, manage infrastructure, automate tasks, and troubleshoot production systems.
