
# Linux Troubleshooting in Real-World DevOps Production Environments

## 1. Introduction

Troubleshooting is one of the most important responsibilities of a DevOps engineer.

In production environments, applications can fail for different reasons.

Examples:

- Application is not starting.
- Server CPU usage is high.
- Memory usage is increasing.
- Disk space is full.
- Database connections are failing.
- Docker containers are restarting.
- Kubernetes pods are failing.
- Jenkins builds are failing.
- Network connectivity is unavailable.
- Application response time is increasing.

The responsibility of a DevOps engineer is to investigate the problem, identify the actual cause, apply a safe solution, and verify the result.

**Important principle:**

Do not assume the root cause based only on an error message.

First collect evidence. Then identify possible causes and test them.

---

## 2. Follow a Structured Troubleshooting Methodology

Use a consistent process whenever a production problem occurs.

### Step 1: Understand the Problem

Identify:

- What is failing?
- When did the problem start?
- Which application or server is affected?
- Is the problem affecting one user or multiple users?
- Was there a recent deployment or configuration change?
- Is the entire application down or only one feature?

### Step 2: Identify the Impact

Determine:

- Which environment is affected?
- Is production affected?
- How many services are affected?
- Is customer traffic impacted?
- Is data at risk?
- Is there an existing workaround?

### Step 3: Collect Evidence

Use Linux commands to inspect the system.

Examples:

```bash
uptime
free -h
df -h
ps aux
systemctl --failed
sudo ss -tulnp
```

Collect application and system logs.

### Step 4: Separate Facts from Possible Causes

Example:

Reported error:

```text
ECONNREFUSED 127.0.0.1:3306
```

Confirmed information:

- A connection attempt was made to `127.0.0.1`.
- The destination port was `3306`.
- The connection was refused.

Possible causes:

- No service is listening on that address and port.
- The database is listening on a different interface.
- The application is using the wrong hostname.
- The database service is unavailable.
- A firewall is actively rejecting the connection.
- The application is running inside a container and using the wrong network address.

The error alone does not prove that MySQL is stopped.

### Step 5: Identify the Actual Cause

Use the collected evidence to test possible causes.

Do not make unrelated configuration changes.

### Step 6: Apply a Safe Fix

Before changing anything:

- Understand the impact.
- Confirm the correct target.
- Check whether a backup is required.
- Follow change-management procedures.
- Identify a rollback method.

### Step 7: Verify the Result

Repeat the original test.

Check application health, logs, connectivity, and resource usage.

### Step 8: Document the Incident

Record:

- Problem description.
- Impact.
- Confirmed observations.
- Root cause, if established.
- Corrective action.
- Verification results.
- Preventive measures.

---

## 3. Essential Linux Troubleshooting Commands

A DevOps engineer should be comfortable using these commands.

### System Information

```bash
hostname
cat /etc/os-release
uname -r
uptime
```

### CPU and Memory

```bash
top
free -h
vmstat 1 5
```

### Disk

```bash
df -h
df -i
lsblk
```

### Processes

```bash
ps aux
pgrep -af java
```

### Services

```bash
systemctl status SERVICE_NAME
systemctl --failed
```

### Logs

```bash
journalctl -n 100
journalctl -u SERVICE_NAME -n 100
journalctl -p err
```

### Networking

```bash
ip addr
ip route
sudo ss -tulnp
getent hosts example.com
```

### Application Connectivity

```bash
curl -I https://example.com
nc -vz SERVER_IP PORT
```

These commands help collect initial information before making changes.

---

## 4. Scenario 1: Linux Server Is Not Reachable

### Problem

A DevOps engineer cannot connect to an AWS EC2 Ubuntu instance.

Example:

```bash
ssh -i my-key.pem ubuntu@SERVER_IP
```

Error:

```text
ssh: connect to host SERVER_IP port 22: Connection timed out
```

### Confirmed Information

The SSH connection did not complete within the allowed time.

### Possible Causes

1. Incorrect destination IP.
2. EC2 instance is unavailable.
3. Security Group blocks the connection.
4. Network ACL blocks traffic.
5. Incorrect route configuration.
6. Linux firewall blocks traffic.
7. SSH server is unavailable.
8. Client network blocks outbound SSH.

### Investigation

Check the EC2 instance state using the AWS console or an authorized AWS CLI workflow.

If another management path is available, inspect the Linux server.

Check SSH service:

```bash
sudo systemctl status ssh
```

Check listening ports:

```bash
sudo ss -tlnp | grep ':22'
```

Check firewall:

```bash
sudo ufw status verbose
```

Check network configuration:

```bash
ip addr
ip route
```

### AWS Checks

Review:

- Instance state.
- Public or private IP address.
- Security Group inbound rules.
- Network ACL rules.
- Subnet route table.
- Internet Gateway or VPN connectivity.
- Client source IP address.

### Important

A timeout does not automatically mean the Linux server is down.

Investigate the complete network path.

---

## 5. Scenario 2: SSH Permission Denied

### Problem

An engineer cannot authenticate to an EC2 instance.

Error:

```text
Permission denied (publickey).
```

### Confirmed Information

The public key authentication attempt was unsuccessful.

### Possible Causes

- Incorrect username.
- Wrong private key.
- Missing public key on the server.
- Incorrect ownership or permissions.
- SSH authentication restrictions.
- Incorrect key configuration.

### Investigation

Check private key permissions:

```bash
ls -l my-key.pem
```

For a private key file that requires restrictive permissions:

```bash
chmod 400 my-key.pem
```

Try verbose SSH:

```bash
ssh -v -i my-key.pem ubuntu@SERVER_IP
```

On the server, through an available administrative access method:

```bash
ls -ld ~ ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Review SSH logs:

```bash
sudo journalctl -u ssh --since "15 minutes ago"
```

### Important

Do not use:

```bash
chmod 777 ~/.ssh
```

SSH checks file permissions and ownership for security reasons.

Investigate the actual issue rather than applying broad permissions.

---

## 6. Scenario 3: Linux Server CPU Usage Is High

### Problem

An application server becomes slow, and the CPU utilization is unusually high.

### Investigation

Check system load:

```bash
uptime
```

Check CPU usage:

```bash
top
```

Find processes using the most CPU:

```bash
ps aux --sort=-%cpu | head
```

Check individual CPU statistics:

```bash
mpstat -P ALL 1
```

Check process information:

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

### Possible Causes

- Increased application traffic.
- CPU-intensive code.
- Infinite loop.
- Background job.
- Excessive application threads.
- Unexpected process.
- Virtualized CPU contention.

### Recommended Investigation

1. Identify the process using CPU.
2. Identify which application owns the process.
3. Review application logs.
4. Check recent deployments.
5. Compare traffic with normal activity.
6. Check CPU usage over time.
7. Determine whether the workload is expected.

### Important

Do not immediately kill a process because it consumes high CPU.

It may be a legitimate production workload.

---

## 7. Scenario 4: Linux Server Memory Is High

### Problem

The server is reporting low available memory.

### Investigation

Check memory:

```bash
free -h
```

Find processes consuming the most memory:

```bash
ps aux --sort=-%mem | head
```

Check memory and swap activity:

```bash
vmstat 1 5
```

Check swap:

```bash
swapon --show
```

Search for OOM events:

```bash
sudo journalctl -k | grep -i -E 'oom|out of memory|killed process'
```

### Possible Causes

- Application memory growth.
- Memory leak.
- Increased workload.
- Excessive caching.
- Insufficient server memory.
- Container memory limit reached.

### Recommended Investigation

- Identify memory-intensive processes.
- Compare memory usage over time.
- Check application logs.
- Review container resource limits.
- Investigate OOM events.
- Check whether memory usage returns to normal after workload decreases.

### Important

Linux uses available memory for caching.

Low `free` memory alone does not prove that the server is running out of memory.

Check available memory and application behavior.

---

## 8. Scenario 5: Linux Disk Space Is Full

### Problem

An application cannot write new files.

Error:

```text
No space left on device
```

### Investigation

Check filesystem usage:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Identify large directories:

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

Find large files:

```bash
sudo find /var -type f -size +100M -print
```

Check log directory size:

```bash
sudo du -sh /var/log
```

### Possible Causes

- Application logs growing continuously.
- Backup files.
- Docker image layers.
- Temporary files.
- Database storage growth.
- Large application artifacts.

### Recommended Investigation

1. Identify the affected filesystem.
2. Find large directories.
3. Identify large files.
4. Determine which application created them.
5. Check log rotation.
6. Check backup retention.
7. Confirm whether cleanup is safe.

### Important

Do not delete database files or active application files to free disk space.

Also remember that a full inode table can produce `No space left on device` even when filesystem capacity is available.

---

## 9. Scenario 6: Application Service Is Not Running

### Problem

A Java application is not responding.

### Investigation

Check service status:

```bash
sudo systemctl status myapp
```

Check recent logs:

```bash
sudo journalctl -u myapp -n 100
```

Check the application process:

```bash
pgrep -af java
```

Check whether the required port is listening:

```bash
sudo ss -tulnp | grep ':8080'
```

### Possible Causes

- Application startup exception.
- Missing JAR file.
- Incorrect Java version.
- Missing environment variable.
- Incorrect file permissions.
- Port already in use.
- Database connection failure.

### Verify the Application Artifact

```bash
ls -lh /opt/myapp/current/application.jar
```

Check Java:

```bash
java -version
```

Check service configuration:

```bash
sudo systemctl cat myapp
```

### Recommended Investigation

Identify the actual startup error from the service logs before changing the application configuration.

---

## 10. Scenario 7: Application Port Is Not Listening

### Problem

The application should listen on port 8080, but remote users cannot connect.

### Investigation

Check listening sockets:

```bash
sudo ss -tulnp | grep ':8080'
```

Check the application:

```bash
sudo systemctl status myapp
```

Test locally:

```bash
curl -i http://127.0.0.1:8080/health
```

### Understand Interface Binding

Example 1:

```text
127.0.0.1:8080
```

The application listens only on loopback.

Example 2:

```text
0.0.0.0:8080
```

The application listens on all IPv4 interfaces.

Example 3:

```text
10.0.1.25:8080
```

The application listens on a specific interface address.

### Possible Causes

- Application is not running.
- Incorrect port.
- Application binds to localhost.
- Incorrect application configuration.
- Firewall blocks external traffic.
- AWS Security Group blocks traffic.

### Recommended Investigation

Check application binding before changing firewall rules.

A locally accessible application that is not remotely accessible may have an interface-binding or network access issue.

---

## 11. Scenario 8: Nginx Returns 502 Bad Gateway

### Problem

A user opens the application URL and receives:

```text
502 Bad Gateway
```

### Architecture

```text
User
  |
  v
Nginx :80 or :443
  |
  v
Backend Application :8080
```

### Investigation

Check Nginx:

```bash
sudo systemctl status nginx
```

Check Nginx error logs:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

Check the backend application:

```bash
sudo systemctl status myapp
```

Check backend port:

```bash
sudo ss -tulnp | grep ':8080'
```

Test backend:

```bash
curl -i http://127.0.0.1:8080/health
```

Validate Nginx configuration:

```bash
sudo nginx -t
```

### Possible Causes

- Backend application is stopped.
- Wrong upstream address.
- Wrong application port.
- Connection refused.
- Backend timeout.
- Nginx cannot resolve the upstream hostname.

### Recommended Investigation

Check the backend directly before changing Nginx configuration.

A 502 response indicates an upstream communication problem in a typical reverse-proxy setup, but the exact cause must be confirmed from the logs and configuration.

---

## 12. Scenario 9: Application Cannot Connect to MySQL

### Problem

The application reports:

```text
ECONNREFUSED 127.0.0.1:3306
```

### Confirmed Information

- The application attempted a TCP connection.
- Destination IP was `127.0.0.1`.
- Destination port was `3306`.
- The connection was refused.

### Possible Causes

1. No MySQL process is listening on the target address and port.
2. MySQL listens on another IP address.
3. Database host configuration is incorrect.
4. Database service is unavailable.
5. A firewall actively rejects the connection.
6. Application and database use different network namespaces.

### Investigation

If MySQL runs directly on the host:

```bash
sudo systemctl status mysql
```

Check listening port:

```bash
sudo ss -tulnp | grep ':3306'
```

Check application configuration without printing credentials:

```bash
grep -E '^(DB_HOST|DB_PORT|DB_NAME)=' /path/to/config.env
```

If the application and database run in Docker:

```bash
sudo docker ps
```

Check Docker networks:

```bash
sudo docker network ls
```

Check Compose services:

```bash
sudo docker compose ps
```

### Important Docker Concept

Inside a container:

```text
127.0.0.1
```

refers to that same container.

If the application container and MySQL container are separate, use the database service name or network alias on their shared Docker network.

For example:

```text
DB_HOST=mysql
DB_PORT=3306
```

The exact hostname depends on the Compose service or Docker network configuration.

A connection error alone does not establish whether MySQL is running or stopped.

---

## 13. Scenario 10: Docker Container Is Restarting

### Problem

A container repeatedly exits and restarts.

### Investigation

List all containers:

```bash
sudo docker ps -a
```

Check container status:

```bash
sudo docker inspect CONTAINER_NAME
```

View container logs:

```bash
sudo docker logs --tail 100 CONTAINER_NAME
```

Follow container logs:

```bash
sudo docker logs -f CONTAINER_NAME
```

Check Docker events:

```bash
sudo docker events --since 30m
```

### Possible Causes

- Application startup failure.
- Missing environment variables.
- Incorrect application command.
- Database connectivity failure.
- Container resource limits.
- OOM termination.
- Missing mounted files.
- Incorrect permissions.

### Check Container Exit Information

```bash
sudo docker inspect \
  --format '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}' \
  CONTAINER_NAME
```

### Recommended Investigation

Compare:

- Container logs.
- Exit code.
- OOMKilled status.
- Environment configuration.
- Mounted volumes.
- Recent image changes.

Do not restart Docker or recreate the container without understanding the failure and impact.

---

## 14. Scenario 11: Kubernetes Pod Is in CrashLoopBackOff

### Problem

A Kubernetes pod repeatedly fails and restarts.

### Investigation

List pods:

```bash
kubectl get pods -A
```

Describe the pod:

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

Check logs:

```bash
kubectl logs POD_NAME -n NAMESPACE --tail=100
```

Check previous container logs:

```bash
kubectl logs POD_NAME -n NAMESPACE --previous
```

Check events:

```bash
kubectl get events -n NAMESPACE --sort-by=.lastTimestamp
```

### Possible Causes

- Application startup failure.
- Missing configuration.
- Incorrect image.
- Missing secrets.
- Failed health probes.
- Database dependency failure.
- Container memory limit reached.

### Recommended Investigation

Review:

1. Container exit code.
2. Previous container logs.
3. Pod events.
4. Liveness and readiness probes.
5. Resource limits.
6. Application configuration.

### Important

CrashLoopBackOff is a pod status indicating repeated container restart attempts with increasing delay.

It is not the root cause.

---

## 15. Scenario 12: Jenkins Build Fails Due to Permission Denied

### Problem

A Jenkins pipeline reports:

```text
Permission denied
```

### Investigation

Identify the user running the process:

```bash
ps -eo user,pid,cmd | grep jenkins
```

Check the workspace:

```bash
ls -ld /var/lib/jenkins/workspace
```

Check the affected file:

```bash
ls -l /path/to/file
```

Check parent directory permissions:

```bash
namei -l /path/to/file
```

Check available disk space:

```bash
df -h
```

Review Jenkins service logs:

```bash
sudo journalctl -u jenkins -n 100
```

### Possible Causes

- Jenkins user lacks directory access.
- Wrong file ownership.
- Incorrect parent directory permissions.
- Workspace permissions are inconsistent.
- Files were created by another user.
- Filesystem is mounted read-only.

### Recommended Investigation

1. Identify the exact failing command.
2. Identify the Jenkins service account.
3. Check file and parent directory permissions.
4. Review how the affected files were created.
5. Identify the minimum required permission change.

### Important

Do not immediately use:

```bash
chmod -R 777 /var/lib/jenkins
```

Do not restart Jenkins merely because a permission error occurred.

First identify the exact permission problem and the smallest safe corrective action.

---

## 16. Scenario 13: DNS Resolution Is Failing

### Problem

An application cannot reach a remote service by hostname.

Error:

```text
Could not resolve host
```

### Investigation

Check hostname resolution:

```bash
getent hosts example.com
```

If available:

```bash
dig example.com
```

Check resolver configuration:

```bash
cat /etc/resolv.conf
```

On systems using systemd-resolved:

```bash
resolvectl status
```

Check routing:

```bash
ip route
```

### Possible Causes

- Incorrect hostname.
- DNS server unavailable.
- Incorrect resolver configuration.
- DNS routing problem.
- Upstream DNS issue.

### Recommended Investigation

Check whether other hostnames resolve.

Compare name resolution with direct IP connectivity where appropriate.

A successful IP connectivity test does not prove that DNS works.

---

## 17. Scenario 14: HTTPS or TLS Certificate Error

### Problem

An application cannot establish an HTTPS connection.

Possible error:

```text
SSL certificate problem: certificate has expired
```

### Investigation

Check HTTPS connection details:

```bash
curl -Iv https://example.com
```

Inspect certificate information:

```bash
echo | openssl s_client \
  -connect example.com:443 \
  -servername example.com 2>/dev/null |
  openssl x509 -noout -dates -subject -issuer
```

Check system time:

```bash
date
timedatectl status
```

### Possible Causes

- Expired certificate.
- Incorrect certificate chain.
- Hostname mismatch.
- Untrusted certificate authority.
- Incorrect system clock.
- Incorrect server certificate configuration.

### Recommended Investigation

Check:

- Certificate validity dates.
- Certificate hostname.
- Certificate issuer.
- Chain verification.
- System time.
- Reverse-proxy configuration.

Do not disable certificate verification as a permanent workaround.

---

## 18. Scenario 15: Application Is Slow

### Problem

Users report that an application is responding slowly.

### Investigation

Check system load:

```bash
uptime
```

Check CPU:

```bash
top
```

Check memory:

```bash
free -h
```

Check disk:

```bash
df -h
```

Check disk I/O if available:

```bash
iostat -xz 1 5
```

Check listening sockets:

```bash
sudo ss -s
```

Check application logs:

```bash
sudo journalctl -u myapp --since "15 minutes ago"
```

### Possible Causes

- CPU contention.
- Memory pressure.
- Disk I/O latency.
- High application request volume.
- Slow database queries.
- External API delays.
- Network problems.
- Application code bottlenecks.

### Recommended Investigation

Compare current performance with a normal baseline.

Investigate application response time, dependencies, and resource usage together.

Do not assume high CPU is the only explanation for slow application responses.

---

## 19. Scenario 16: Docker Host Disk Space Is Full

### Problem

Docker cannot create new containers or store additional data because the host filesystem is full.

### Investigation

Check filesystem usage:

```bash
df -h
```

Check Docker disk usage:

```bash
sudo docker system df
```

Check Docker storage directory size:

```bash
sudo du -sh /var/lib/docker
```

Check container status:

```bash
sudo docker ps -a
```

### Possible Causes

- Unused images.
- Unused build cache.
- Old container logs.
- Unused volumes.
- Large writable container layers.

### Recommended Investigation

Identify the actual storage consumer before removing anything.

Review:

- Container logs.
- Images.
- Volumes.
- Build cache.
- Application data.

### Important

Docker volumes may contain persistent database or application data.

Do not run broad cleanup commands such as:

```bash
sudo docker system prune -a --volumes
```

without understanding exactly what will be deleted.

Do not remove volumes unless their data has been verified as unnecessary and backed up where required.

---

## 20. Scenario 17: Application Cannot Connect to an External API

### Problem

An application reports that an external API is unreachable.

### Investigation

Check DNS:

```bash
getent hosts api.example.com
```

Check route:

```bash
ip route
```

Test HTTPS:

```bash
curl -Iv --max-time 10 https://api.example.com
```

Check system proxy configuration where applicable:

```bash
env | grep -i proxy
```

Check DNS and network logs if available.

### Possible Causes

- DNS failure.
- Missing default route.
- Outbound firewall restriction.
- Proxy configuration problem.
- TLS certificate issue.
- Remote API unavailable.
- Rate limiting or authentication failure.

### Recommended Investigation

Separate network connectivity from application authentication.

For example, a successful TCP connection does not prove that the API credentials are valid.

Review the HTTP response, application logs, and external service status.

---

## 21. Scenario 18: Systemd Service Fails After Deployment

### Problem

An application service worked before deployment but fails after a new release.

### Investigation

Check service state:

```bash
systemctl status myapp
```

Check recent logs:

```bash
sudo journalctl -u myapp -n 100
```

Check service configuration:

```bash
sudo systemctl cat myapp
```

Check the application file:

```bash
ls -lh /opt/myapp/current/
```

Check environment file permissions:

```bash
ls -l /etc/myapp/myapp.env
```

Check runtime version:

```bash
java -version
```

### Possible Causes

- Incorrect application artifact.
- Missing environment variable.
- Wrong Java version.
- Application configuration error.
- Database compatibility issue.
- File permission problem.
- Port conflict.

### Recommended Investigation

Compare the new release with the previous working release.

If a rollback is needed, follow the tested rollback procedure.

A rollback may not be safe when database schema changes are incompatible with the previous application version.

---

## 22. Scenario 19: Application Fails After a Linux Update

### Problem

An application stops working after package updates.

### Investigation

Check update history:

```bash
less /var/log/apt/history.log
```

Check installed package versions:

```bash
dpkg -l
```

Check failed services:

```bash
systemctl --failed
```

Check application logs:

```bash
sudo journalctl -u myapp -n 100
```

Check kernel version:

```bash
uname -r
```

### Possible Causes

- Runtime package version changed.
- Configuration changed.
- Application dependency became incompatible.
- Service requires restart.
- Kernel update requires reboot.
- Filesystem or driver behavior changed.

### Recommended Investigation

Identify which packages changed and correlate those changes with the application failure.

Do not automatically downgrade packages or reboot without understanding the impact.

Follow the approved rollback and recovery procedure.

---

## 23. Scenario 20: Kubernetes Node Is Not Ready

### Problem

A Kubernetes node shows:

```text
NotReady
```

### Investigation

Check node status:

```bash
kubectl get nodes
```

Describe the node:

```bash
kubectl describe node NODE_NAME
```

Check workloads:

```bash
kubectl get pods -A -o wide
```

On the affected Linux node, check kubelet:

```bash
sudo systemctl status kubelet
```

Check kubelet logs:

```bash
sudo journalctl -u kubelet -n 100
```

Check container runtime:

```bash
sudo systemctl status containerd
```

Check disk and memory:

```bash
df -h
free -h
```

### Possible Causes

- Kubelet unavailable.
- Container runtime problem.
- Node resource pressure.
- Network connectivity problem.
- Disk pressure.
- Node configuration issue.

### Recommended Investigation

Check Kubernetes node conditions and correlate them with Linux service and resource information.

Do not assume that a NotReady node always means kubelet is stopped.

---

# Part 2: Production Troubleshooting Best Practices

## 24. Separate Confirmed Facts from Possible Causes

This is one of the most important troubleshooting practices.

### Example

Problem:

```text
No space left on device
```

Confirmed fact:

The attempted operation could not obtain the required filesystem space or another required filesystem resource.

Possible causes:

- Filesystem capacity is exhausted.
- Inodes are exhausted.
- A specific mount or quota limit is reached.
- The application is writing to an unexpected filesystem.

Investigation:

```bash
df -h
df -i
```

Also review applicable quotas and mount information.

Do not assume that disk capacity is always the cause.

### Example Troubleshooting Template

```text
Problem:
What is failing?

Impact:
Which applications or users are affected?

Confirmed facts:
What evidence have we collected?

Possible causes:
What explanations could fit the evidence?

Investigation:
Which commands or checks will distinguish the causes?

Root cause:
What has been established?

Action:
What change was applied?

Verification:
How was the result tested?

Prevention:
What will reduce the chance of recurrence?
```

---

## 25. Use Logs Before Restarting Services

A common troubleshooting mistake is restarting a service immediately.

This may temporarily restore the application while hiding useful evidence.

Before restarting:

1. Check service status.
2. Review recent logs.
3. Check resource usage.
4. Check listening ports.
5. Check configuration.
6. Understand the failure.

Useful commands:

```bash
systemctl status SERVICE_NAME
```

```bash
journalctl -u SERVICE_NAME -n 100
```

```bash
ps aux
```

```bash
sudo ss -tulnp
```

Restart a production service only when the cause and expected impact are understood and the action is approved.

---

## 26. Understand Incident Severity

Production problems should be prioritized based on their impact.

An organization may define incident levels such as:

| Severity | Example |
|---|---|
| Critical | Entire production application unavailable |
| High | Major application function unavailable |
| Medium | Partial degradation affecting some users |
| Low | Minor issue with a workaround |

Severity definitions vary between organizations.

### Important

Do not prioritize only by technical error messages.

Consider:

- Number of affected users.
- Business impact.
- Data integrity.
- Security exposure.
- Availability of a workaround.
- Scope of affected infrastructure.

---

## 27. Understand Change Management

Production changes must be controlled.

Examples of changes:

- Firewall modifications.
- SSH configuration updates.
- Package upgrades.
- Service restarts.
- Database configuration changes.
- Docker network changes.
- Kubernetes deployment changes.

Before applying a change, document:

1. What will change?
2. Why is the change required?
3. Which services may be affected?
4. How will the change be tested?
5. How will it be rolled back?
6. Who approved the change?

### Example: Configuration Backup

Before modifying an important configuration file:

```bash
sudo cp -a /etc/nginx/nginx.conf \
    /etc/nginx/nginx.conf.backup
```

After modification, validate it:

```bash
sudo nginx -t
```

If the validation succeeds, apply the change through the approved service reload procedure.

A backup is useful only when its recovery procedure is also understood.

---

## 28. Build a Troubleshooting Runbook

A runbook is a documented procedure that explains how to investigate and respond to a specific operational problem.

Example: Application unavailable.

```text
Runbook: Application Unavailable

1. Check application service status.
2. Review recent application logs.
3. Check process status.
4. Check listening ports.
5. Test application locally.
6. Check reverse proxy.
7. Check database connectivity.
8. Check firewall and cloud networking.
9. Identify the cause.
10. Apply an approved fix.
11. Verify application health.
12. Record the incident.
```

### Benefits

- Consistent troubleshooting.
- Faster incident response.
- Easier knowledge sharing.
- Reduced repeated mistakes.
- Better operational documentation.

Runbooks should include expected outputs, escalation contacts, permissions, and rollback instructions where appropriate.

---

## 29. Use Observability for Production Troubleshooting

Observability helps engineers understand the internal state of an application using available telemetry.

The three commonly discussed pillars are:

### Logs

Explain individual events.

Example:

```text
ERROR Database connection failed
```

### Metrics

Show numerical measurements over time.

Examples:

- CPU utilization.
- Memory usage.
- HTTP request rate.
- Error rate.
- Request duration.

### Traces

Show how a request travels through different services.

Example:

```text
API Gateway
    |
    v
Employee Service
    |
    v
Database
```

### Common DevOps Tools

| Tool | Purpose |
|---|---|
| Prometheus | Metrics collection and querying |
| Grafana | Dashboards and visualization |
| Node Exporter | Linux system metrics |
| Grafana Loki | Log aggregation |
| Grafana Alloy | Telemetry collection and forwarding |
| OpenTelemetry | Instrumentation and telemetry standards |
| Jaeger | Distributed tracing |

### Example Troubleshooting Flow

Suppose an API becomes slow.

1. Check Grafana response-time metrics.
2. Identify when the slowdown started.
3. Review Prometheus CPU and memory metrics.
4. Search Loki for application errors.
5. Inspect traces to locate slow dependencies.
6. Compare the incident with recent deployments.
7. Verify the actual cause before remediation.

---

## 30. Common Troubleshooting Mistakes

| Mistake | Better Approach |
|---|---|
| Restarting services immediately | Inspect status and logs first |
| Assuming the cause from one error message | Collect additional evidence |
| Using `chmod 777` | Fix the specific permission problem |
| Deleting large files without investigation | Identify ownership and purpose |
| Disabling firewalls to test connectivity | Check specific rules and network paths |
| Killing high-CPU processes | Identify the process and workload |
| Restarting Docker unnecessarily | Inspect container and network state |
| Rebooting immediately after updates | Check reboot requirements and maintenance impact |
| Changing multiple settings simultaneously | Make controlled, testable changes |
| Skipping verification | Repeat the original test |
| Ignoring documentation | Record findings and corrective actions |

---

# Part 3: Practical Troubleshooting Lab

## 31. Linux Production Troubleshooting Assessment

Use your Ubuntu environment to perform the following checks.

These are primarily inspection commands.

### Exercise 1: System Information

```bash
hostname
cat /etc/os-release
uname -r
uptime
```

### Exercise 2: Resource Usage

```bash
top
free -h
df -h
df -i
```

### Exercise 3: High CPU Processes

```bash
ps aux --sort=-%cpu | head
```

### Exercise 4: High Memory Processes

```bash
ps aux --sort=-%mem | head
```

### Exercise 5: Service Status

```bash
systemctl --failed
```

### Exercise 6: Listening Ports

```bash
sudo ss -tulnp
```

### Exercise 7: Network Routes

```bash
ip route
```

### Exercise 8: DNS Resolution

```bash
getent hosts example.com
```

### Exercise 9: Application Logs

Replace `myapp` with an actual service:

```bash
sudo journalctl -u myapp -n 100
```

### Exercise 10: SSH Logs

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

### Exercise 11: Firewall Status

```bash
sudo ufw status verbose
```

### Exercise 12: Check Docker

When Docker is available:

```bash
sudo docker ps -a
sudo docker stats --no-stream
sudo docker system df
```

### Exercise 13: Check Kubernetes

When kubectl is configured:

```bash
kubectl get nodes
kubectl get pods -A
kubectl get events -A
```

### Exercise 14: Check Kernel Errors

```bash
sudo journalctl -k -p err
```

### Exercise 15: Check Failed Services

```bash
systemctl --failed
```

---

## 32. Practical Scenario Questions

For each scenario, explain:

- What is confirmed?
- What are the possible causes?
- Which commands will you execute?
- What evidence will identify the root cause?
- What would be a safe corrective action?
- How will you verify the result?

### Scenario A

A Linux server is reachable through SSH, but the application is unavailable.

### Scenario B

An application reports `Connection refused` while connecting to MySQL.

### Scenario C

A Docker container repeatedly restarts.

### Scenario D

A Kubernetes pod is in `CrashLoopBackOff`.

### Scenario E

Nginx returns HTTP 502.

### Scenario F

A Jenkins pipeline reports `Permission denied`.

### Scenario G

An EC2 instance cannot be reached from the internet.

### Scenario H

An application becomes slow after a deployment.

### Scenario I

The root filesystem reaches 100% usage.

### Scenario J

An application cannot resolve an internal database hostname.

### Scenario K

A Linux server reports high load average but relatively low CPU utilization.

### Scenario L

A security scanner reports an outdated package even after an update.

Use the structured troubleshooting methodology to investigate these scenarios.

---

## 33. Key Takeaways

- Troubleshooting begins with understanding the reported problem.
- Separate confirmed facts from possible causes.
- Collect logs and system information before making changes.
- Investigate CPU, memory, disk, and network together.
- Understand service and application dependencies.
- Check Docker and Kubernetes separately from host-level services.
- Understand AWS Security Groups, routes, and Network ACLs.
- Use logs, metrics, and traces together.
- Avoid unnecessary restarts and destructive commands.
- Apply controlled changes with a rollback plan.
- Verify the result after remediation.
- Document incidents and create reusable runbooks.

**Final takeaway:** A good DevOps engineer does not guess at production problems. They investigate systematically, identify the actual cause using evidence, apply the smallest safe corrective action, and verify that the problem is resolved.
