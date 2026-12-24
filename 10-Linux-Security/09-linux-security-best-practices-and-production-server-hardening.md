
# Linux Security Best Practices and Production Server Hardening

## 1. Introduction

Linux server hardening is the process of configuring a Linux system to reduce security risks.

A production server may run important applications, databases, APIs, containers, and infrastructure services.

A weak configuration can expose these resources to unauthorized access.

Production server hardening focuses on:

- Controlling user access.
- Protecting SSH connections.
- Restricting network traffic.
- Securing files and directories.
- Applying security updates.
- Disabling unnecessary services.
- Monitoring system activity.
- Protecting application secrets.
- Maintaining backups.
- Reviewing security configurations regularly.

The goal is to make the server secure while keeping required applications and services working.

---

## 2. Start with a Security Baseline

Before hardening a server, understand its current configuration.

Collect basic system information.

### Check the hostname

```bash
hostname
```

### Check the operating system

```bash
cat /etc/os-release
```

### Check the kernel version

```bash
uname -r
```

### Check system uptime

```bash
uptime
```

### Check the current user

```bash
whoami
```

### Check user identity and groups

```bash
id
```

### Check disk usage

```bash
df -h
```

### Check memory usage

```bash
free -h
```

### Check running services

```bash
systemctl list-units --type=service --state=running
```

### Check listening ports

```bash
sudo ss -tulnp
```

### Why This Is Important

Before making security changes, identify:

- Which applications run on the server.
- Which ports must remain accessible.
- Which users require access.
- Which services are necessary.
- Which security controls are already enabled.
- Which changes could affect application availability.

Do not modify a production server without understanding its purpose and dependencies.

---

## 3. Secure Linux User Accounts

User account management is one of the most important security controls.

### Recommended practices

- Avoid sharing Linux accounts.
- Use individual administrator accounts.
- Remove or disable unused accounts through an approved process.
- Restrict root access.
- Give users only the required privileges.
- Review sudo group membership.
- Use dedicated service accounts where appropriate.
- Monitor account changes.

### Check User Accounts

```bash
getent passwd
```

### Check sudo Group Membership on Ubuntu

```bash
getent group sudo
```

### Check the Current User's Privileges

```bash
sudo -l
```

### Check a Specific User

```bash
id developer
```

### Security Recommendation

Do not give every developer unrestricted sudo access.

For example, an application developer who only needs to inspect application logs may not need full administrative privileges.

Follow the principle of least privilege.

---

## 4. Secure SSH Access

SSH is commonly used to manage production Linux servers.

An insecure SSH configuration can expose administrative access.

### Recommended practices

- Prefer SSH key authentication where appropriate.
- Protect private keys.
- Disable direct root SSH login when the administrative workflow supports it.
- Restrict SSH access to trusted networks.
- Remove obsolete authorized keys.
- Monitor SSH authentication logs.
- Keep OpenSSH updated.

### Check SSH Service Status

On Ubuntu:

```bash
sudo systemctl status ssh
```

### Check Listening SSH Ports

```bash
sudo ss -tlnp | grep ssh
```

### Inspect Effective SSH Settings

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

### Example Security Settings

Common SSH hardening settings include:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
```

These settings must match the authentication methods supported by the environment.

**Important before changing SSH configuration:**

1. Confirm that key-based access works.
2. Back up the existing configuration.
3. Keep the current SSH session open.
4. Validate changes using `sudo sshd -t`.
5. Reload SSH only after validation.
6. Test a new connection.
7. Keep an alternative recovery method available.

Never disable your only working access method before testing the replacement.

---

## 5. Configure Firewall Rules

A production server should expose only the ports required by its applications.

### Check UFW Status

```bash
sudo ufw status verbose
```

### Check Listening Ports

```bash
sudo ss -tulnp
```

Example of commonly required application ports:

| Service | Port | Typical purpose |
|---|---:|---|
| SSH | 22 | Remote administration |
| HTTP | 80 | Web traffic |
| HTTPS | 443 | Secure web traffic |
| MySQL | 3306 | Database communication |
| PostgreSQL | 5432 | Database communication |
| Redis | 6379 | Cache communication |
| Spring Boot | 8080 | Application traffic |

These are common defaults, not a requirement to expose every port.

### Recommended firewall approach

- Allow SSH only from trusted administrator networks where possible.
- Allow HTTP and HTTPS when required.
- Restrict database ports to trusted application systems.
- Avoid exposing internal application ports unnecessarily.
- Review firewall rules regularly.

### Example UFW Rules

For an application server that requires public web access and SSH from a trusted administrator IP:

```bash
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

`203.0.113.10` is an example documentation address. Replace it with an approved administrator IP.

Do not enable UFW or change default firewall policies on a remote server until you have reviewed the complete rules and verified that SSH access will remain available.

### AWS Security Groups

For AWS EC2 servers, also review Security Group rules.

A common architecture is:

- SSH allowed only from trusted administrator IPs.
- HTTP and HTTPS allowed from required clients.
- Database access limited to application servers.
- Internal service ports not exposed publicly.

Linux firewall rules and AWS Security Groups may both control the connection.

---

## 6. Secure Files and Directories

Incorrect file permissions can expose sensitive information.

Important files include:

- SSH private keys.
- Application configuration files.
- Database credentials.
- System configuration.
- Backup files.
- Log files.

### Check File Permissions

```bash
ls -l application.conf
```

### Check Ownership

```bash
stat application.conf
```

### Common Permission Examples

| Permission | Typical purpose |
|---|---|
| `600` | Private configuration or key files |
| `640` | Owner and group read access |
| `644` | Files intended to be publicly readable |
| `700` | Private directories |
| `750` | Directories shared with an approved group |
| `755` | Publicly readable and traversable directories |

Choose permissions according to application requirements.

### Secure SSH Private Keys

```bash
chmod 600 ~/.ssh/id_ed25519
```

### Secure SSH Directory

```bash
chmod 700 ~/.ssh
```

### Important

Avoid using:

```bash
chmod -R 777 /some-directory
```

This gives broad access and can introduce serious security risks.

Do not apply recursive permission or ownership changes to important system or application directories without understanding their contents.

---

## 7. Apply Security Updates Regularly

Outdated software may contain known vulnerabilities.

Regular patching helps reduce exposure.

### Refresh Package Metadata

```bash
sudo apt update
```

### Check Available Updates

```bash
apt list --upgradable
```

### Review Package Information

```bash
apt-cache policy openssh-server
```

### Upgrade Packages

```bash
sudo apt upgrade
```

Review the proposed changes before confirming.

### Check Kernel Version

```bash
uname -r
```

### Check Whether a Reboot Is Required

```bash
if [ -f /var/run/reboot-required ]; then
    echo "Reboot required"
else
    echo "No reboot-required marker found"
fi
```

### Recommended practices

- Monitor security advisories.
- Patch supported operating systems.
- Test updates before production deployment.
- Schedule maintenance windows.
- Verify package versions after updates.
- Restart affected services when required.
- Document patching activities.

For environments with multiple EC2 instances, AWS Systems Manager Patch Manager can help centralize patch management for supported managed instances.

---

## 8. Disable Unnecessary Services

Every unnecessary service can increase the server's attack surface.

### Check Running Services

```bash
systemctl list-units --type=service --state=running
```

### Check Enabled Services

```bash
systemctl list-unit-files --type=service --state=enabled
```

### Check Listening Ports

```bash
sudo ss -tulnp
```

For each service, investigate:

1. What is its purpose?
2. Is it required by the application?
3. Does it need network access?
4. Which user runs it?
5. Is it configured securely?

### Important

Do not disable services just because you do not recognize their names.

Some operating system and application services are necessary for normal server operation.

Disable a service only after confirming that it is unnecessary and testing the change.

---

## 9. Use Appropriate System Security Controls

Linux provides several security mechanisms that can reduce risk.

### AppArmor

AppArmor restricts application access using security profiles.

Check its status:

```bash
sudo aa-status
```

### Kernel Parameters

Check ASLR:

```bash
sysctl kernel.randomize_va_space
```

Check kernel log restrictions:

```bash
sysctl kernel.dmesg_restrict
```

### Check Secure Boot

On supported systems:

```bash
mokutil --sb-state
```

The command may not be available or applicable in every cloud or virtualized environment.

### Check Audit Service

```bash
sudo systemctl status auditd
```

### Recommendation

Use security mechanisms that are supported by the operating system and appropriate for the workload.

Do not blindly apply kernel settings or security profiles without testing application compatibility.

---

## 10. Protect Application Secrets

Applications often require sensitive information such as:

- Database passwords.
- API keys.
- AWS credentials.
- Access tokens.
- Private keys.
- Third-party service credentials.

Exposing these secrets can allow unauthorized access to infrastructure or applications.

### Bad Practice: Hardcoding Secrets

Example:

```bash
DB_PASSWORD="my-database-password"
```

Hardcoded secrets may be exposed through source control, logs, backups, or configuration files.

### Better Practices

- Keep secrets outside source code.
- Use an approved secret management system.
- Restrict access to secret files.
- Never commit secrets to Git repositories.
- Avoid printing secrets in logs.
- Rotate credentials when compromise is suspected.

### AWS Example

Use IAM roles for EC2 applications when appropriate instead of storing long-lived AWS access keys on the server.

AWS Secrets Manager or Systems Manager Parameter Store can be used for supported secret and configuration management workflows.

### GitHub Secret Check

Before pushing code, review the repository for:

- `.env` files containing secrets.
- Private SSH keys.
- AWS access keys.
- Database passwords.
- API tokens.

Adding a file to `.gitignore` does not remove secrets that were already committed.

If a secret has been exposed, revoke or rotate it.

---

## 11. Secure Docker on Linux Servers

Docker security depends on both the host and container configuration.

### Recommended practices

- Use trusted container images.
- Avoid unnecessary privileged containers.
- Do not expose Docker's API publicly without strong access controls.
- Restrict access to the Docker socket.
- Avoid mounting sensitive host directories unnecessarily.
- Use read-only filesystems when practical.
- Drop unnecessary Linux capabilities.
- Scan images for known vulnerabilities.
- Keep the Docker host updated.

### Check Running Containers

```bash
sudo docker ps
```

### Check Container Configuration

```bash
sudo docker inspect container_name
```

Review important settings such as:

- Privileged mode.
- Published ports.
- Mounted volumes.
- User configuration.
- Capabilities.
- Network mode.

### Important Docker Security Note

On a conventional rootful Docker installation, membership in the Docker group can provide privileges effectively equivalent to root.

Give Docker access only to trusted users.

Also remember that published container ports can interact with Linux firewall rules. Verify actual network exposure rather than assuming UFW alone blocks every Docker-published port.

---

## 12. Secure Kubernetes Workloads

Linux security is also important when running Kubernetes workloads.

Important practices include:

- Use Kubernetes RBAC.
- Avoid running containers as root where practical.
- Use non-root container users.
- Apply appropriate Pod Security Standards.
- Restrict container capabilities.
- Use NetworkPolicies where supported by the network plugin.
- Protect Kubernetes secrets.
- Scan container images.
- Keep cluster components updated.
- Monitor Kubernetes audit logs.

### Example Container Security Context

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-example
spec:
  containers:
    - name: app
      image: nginx:1.27
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
```

This example demonstrates security context settings. The image must be compatible with the specified non-root user, and the configuration should be tested before deployment.

Kubernetes security controls should be applied according to workload requirements.

---

## 13. Enable Security Monitoring

Monitoring helps detect suspicious activity and unexpected system changes.

### Check Authentication Logs

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

### Check Failed Login Attempts

```bash
sudo lastb
```

### Check sudo Activity

```bash
sudo journalctl _COMM=sudo --since "1 hour ago"
```

### Check Running Processes

```bash
ps aux
```

### Check Listening Ports

```bash
sudo ss -tulnp
```

### Check Failed Services

```bash
systemctl --failed
```

### Review Audit Rules

```bash
sudo auditctl -l
```

### Security Monitoring Tools

| Tool | Purpose |
|---|---|
| auditd | Records configured security-related system events |
| AIDE | Detects filesystem changes against a baseline |
| Fail2ban | Temporarily bans sources matching configured repeated-failure patterns |
| Wazuh | Security monitoring and detection |
| Lynis | Linux security auditing |
| Trivy | Vulnerability scanning |
| Suricata | Network threat detection |

Monitoring systems should have suitable logging, alerting, and retention policies.

---

## 14. Secure Logging and Time Synchronization

Logs are important for troubleshooting and security investigations.

### Recommended practices

- Keep relevant system and application logs.
- Configure log rotation.
- Restrict access to sensitive logs.
- Use centralized log collection where appropriate.
- Protect logs from unauthorized modification.
- Maintain reliable time synchronization.

### Check Current Date and Time

```bash
date
```

### Check Time Synchronization Status

```bash
timedatectl status
```

### Check Journal Logs

```bash
sudo journalctl -p warning
```

### Check Log Rotation Configuration

```bash
ls -l /etc/logrotate.d/
```

Accurate timestamps help correlate events across servers, applications, and cloud services.

---

## 15. Secure Backups and Recovery

Backups are important for recovering from:

- Accidental deletion.
- Hardware failure.
- Application corruption.
- Ransomware.
- Unauthorized changes.
- Failed deployments.

### Backup Security Practices

- Restrict backup access.
- Encrypt sensitive backups.
- Store backups separately from the original system.
- Use appropriate retention policies.
- Test recovery regularly.
- Monitor backup failures.
- Protect backup credentials.
- Prevent unauthorized deletion of backups where possible.

### Example Backup Verification

A backup file may exist but still be unusable.

For a compressed tar archive:

```bash
tar -tzf backup.tar.gz
```

This lists the archive contents without extracting them.

For production systems, perform regular restoration tests in a safe environment.

A successful backup job does not prove that recovery will work.

---

## 16. Use a Repeatable Server Hardening Process

Hardening should follow a controlled process rather than a collection of random commands.

### Step 1: Identify the Server Purpose

Determine whether the server is:

- Web server.
- Application server.
- Database server.
- Jenkins server.
- Docker host.
- Kubernetes node.

### Step 2: Identify Required Access

Document:

- Required users.
- Administrative groups.
- SSH access sources.
- Required network ports.
- Application dependencies.

### Step 3: Review Existing Security

Inspect:

- User accounts.
- File permissions.
- Firewall rules.
- Running services.
- Package versions.
- SSH configuration.
- Logging configuration.

### Step 4: Prepare a Change Plan

For each proposed change, document:

- Current configuration.
- Desired configuration.
- Reason for the change.
- Expected impact.
- Rollback method.
- Validation steps.

### Step 5: Back Up Important Configuration

Before modifying system settings, preserve the current configuration and ensure recovery options are available.

### Step 6: Test Changes

Apply changes in a non-production environment where possible.

Verify:

- Application health.
- Network connectivity.
- SSH access.
- Service behavior.
- Log collection.
- Monitoring.

### Step 7: Apply Approved Changes

Deploy the tested configuration through an approved maintenance process.

### Step 8: Verify the Result

Confirm that the server is still operational and that the expected security controls are active.

### Step 9: Document the Configuration

Keep a record of:

- Security settings.
- Firewall rules.
- Authorized users.
- Installed security tools.
- Patch status.
- Approved exceptions.
- Review date.

### Step 10: Review Regularly

Security hardening is an ongoing process.

Review configurations after:

- Operating system updates.
- Application deployments.
- Infrastructure changes.
- Changes in access requirements.
- Security incidents.

---

## 17. Production Linux Server Hardening Checklist

Use this checklist when reviewing a Linux server.

### Operating System

- [ ] Supported Linux release.
- [ ] Security updates reviewed.
- [ ] Kernel version reviewed.
- [ ] Unnecessary packages reviewed.
- [ ] Automatic update policy reviewed.

### User Security

- [ ] Individual user accounts.
- [ ] Unused accounts reviewed.
- [ ] sudo access restricted.
- [ ] Root access appropriately restricted.
- [ ] Service accounts reviewed.
- [ ] Password policies reviewed.

### SSH Security

- [ ] SSH access restricted.
- [ ] Private keys protected.
- [ ] Obsolete public keys removed.
- [ ] Root SSH login restricted where appropriate.
- [ ] Authentication logs monitored.
- [ ] Recovery access available.

### Network Security

- [ ] Required ports identified.
- [ ] Unnecessary ports not exposed.
- [ ] Firewall rules reviewed.
- [ ] AWS Security Groups reviewed where applicable.
- [ ] Database ports restricted.
- [ ] Network connections monitored.

### File Security

- [ ] Sensitive file permissions reviewed.
- [ ] File ownership reviewed.
- [ ] SSH directory permissions checked.
- [ ] Application secrets protected.
- [ ] Backup access restricted.
- [ ] Unnecessary world-writable files investigated.

### Services and Applications

- [ ] Unnecessary services reviewed.
- [ ] Application privileges restricted.
- [ ] Docker access controlled where applicable.
- [ ] Container images scanned.
- [ ] Application dependencies reviewed.
- [ ] Kubernetes access controls reviewed where applicable.

### Monitoring and Recovery

- [ ] Authentication logs monitored.
- [ ] Security auditing considered.
- [ ] Failed services reviewed.
- [ ] Centralized logging configured where required.
- [ ] Time synchronization checked.
- [ ] Backups completed.
- [ ] Recovery tested.
- [ ] Security exceptions documented.

---

## 18. Common Production Hardening Mistakes

| Mistake | Why It Is Risky | Better Practice |
|---|---|---|
| Using `chmod 777` | Gives everyone broad permissions | Apply minimum required permissions |
| Exposing SSH publicly without restrictions | Increases administrative attack surface | Restrict trusted sources |
| Giving every user sudo access | Provides unnecessary privileges | Apply least privilege |
| Disabling services without investigation | Can break applications | Review dependencies first |
| Applying updates without testing | May cause application failures | Test and plan patching |
| Disabling SSH password login before testing keys | Can lock out administrators | Test key access first |
| Exposing database ports publicly | Increases database attack exposure | Use private access and source restrictions |
| Storing secrets in Git | Exposes credentials | Use secret management |
| Ignoring security logs | Delays detection | Monitor and review logs |
| Applying hardening rules blindly | Can break required functionality | Test against application requirements |
| Relying only on a firewall | Leaves other security areas unprotected | Use multiple security layers |
| Keeping untested backups | Recovery may fail | Perform restoration tests |

---

## 19. Practical Lab: Linux Server Security Review

This exercise uses inspection commands to review your Ubuntu server.

Do not change firewall policies, SSH settings, user permissions, or kernel parameters during this exercise.

### Step 1: Check Operating System

```bash
cat /etc/os-release
```

### Step 2: Check Kernel

```bash
uname -r
```

### Step 3: Check Current User

```bash
whoami
```

### Step 4: Check User Groups

```bash
id
```

### Step 5: Review sudo Permissions

```bash
sudo -l
```

### Step 6: Review SSH Configuration

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

### Step 7: Check Firewall

```bash
sudo ufw status verbose
```

### Step 8: Check Listening Ports

```bash
sudo ss -tulnp
```

### Step 9: Check Running Services

```bash
systemctl list-units --type=service --state=running
```

### Step 10: Check AppArmor

```bash
sudo aa-status
```

### Step 11: Check Audit Service

```bash
sudo systemctl status auditd
```

### Step 12: Check Available Updates

First refresh package metadata:

```bash
sudo apt update
```

Then inspect upgrades:

```bash
apt list --upgradable
```

### Step 13: Check Failed Services

```bash
systemctl --failed
```

### Step 14: Check Disk and Memory

```bash
df -h
free -h
```

### Step 15: Review Recent Authentication Events

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

### Lab Questions

1. Which Ubuntu version is running?
2. Which kernel version is active?
3. Which user are you logged in as?
4. Does the user have sudo privileges?
5. Is SSH key authentication enabled?
6. Is password authentication enabled?
7. Is UFW active?
8. Which ports are listening?
9. Are unnecessary services running?
10. Is AppArmor active?
11. Is auditd running?
12. Are package updates available?
13. Are any services in a failed state?
14. Is the server's authentication activity being logged?

Write down the findings before deciding whether any security changes are necessary.

---

## 20. Interview Questions

**1. What is Linux server hardening?**

Linux server hardening is the process of applying secure configurations to reduce unnecessary security risks.

**2. Why is least privilege important?**

It ensures that users and applications receive only the permissions required to perform their tasks.

**3. Why should unnecessary services be disabled?**

Unnecessary services can increase the attack surface and introduce additional security risks.

**4. Why should SSH access be restricted?**

SSH provides remote administrative access. Restricting it reduces unnecessary exposure.

**5. Why is firewall configuration important?**

A firewall controls network access and helps prevent unauthorized connections.

**6. What is defense in depth?**

Defense in depth uses multiple security controls instead of relying on one security mechanism.

**7. Why should security updates be installed?**

Updates fix known vulnerabilities and improve software security and reliability.

**8. Why should application secrets not be stored in Git?**

Credentials committed to repositories may be exposed to unauthorized users and can remain in repository history.

**9. What is AppArmor?**

AppArmor is a Linux security mechanism that restricts application behavior using security profiles.

**10. Why is centralized logging useful?**

It allows security teams to collect and investigate activity across multiple servers.

**11. Why is Docker access sensitive?**

On a conventional rootful Docker installation, Docker group membership can provide control effectively equivalent to root access.

**12. What is a production hardening checklist?**

It is a documented list of security controls used to review and verify a server's security configuration.

**13. Why should hardening changes be tested?**

Testing helps prevent security changes from breaking applications or remote access.

**14. What is the purpose of a security baseline?**

It defines the expected secure configuration against which a system can be reviewed.

**15. Is Linux hardening a one-time activity?**

No. It must be reviewed continuously as systems, applications, threats, and operational requirements change.

---

## 21. Key Takeaways

- Linux server hardening reduces security risks.
- Start by understanding the server's purpose and current configuration.
- Restrict user and administrative access.
- Secure SSH authentication.
- Expose only required network ports.
- Apply updates through a controlled patching process.
- Protect sensitive files and application secrets.
- Review unnecessary services.
- Use AppArmor and other supported security controls.
- Monitor authentication and system activity.
- Secure Docker and Kubernetes workloads.
- Maintain protected and tested backups.
- Test changes before production deployment.
- Document security settings and approved exceptions.
- Review server security regularly.
