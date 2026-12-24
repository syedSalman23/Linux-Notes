
# Linux Security Interview Questions and Practical Scenarios

## 1. Introduction

Linux security is an important responsibility for Linux and DevOps engineers.

In real-world environments, engineers must know how to:

- Secure Linux user accounts.
- Manage file permissions.
- Protect SSH access.
- Configure firewalls.
- Apply security updates.
- Monitor suspicious activity.
- Investigate security incidents.
- Harden production servers.

This document covers common interview questions and practical scenarios.

---

# Part 1: Linux Security Fundamentals

## 2. Basic Linux Security Interview Questions

### Q1. What is Linux security?

Linux security is the process of protecting a Linux system, its users, files, applications, and network resources from unauthorized access and attacks.

### Q2. Why is Linux security important?

Linux servers often run important applications, databases, containers, and cloud infrastructure.

Security helps protect these resources from:

- Unauthorized access.
- Data theft.
- Malware.
- Privilege escalation.
- Service disruption.
- Exploitation of software vulnerabilities.

### Q3. What is the principle of least privilege?

It means giving users and applications only the permissions they need to perform their tasks.

Example:

A developer who only needs to read application logs should not automatically receive root privileges.

### Q4. What is defense in depth?

Defense in depth means using multiple security layers rather than depending on a single security control.

Example:

A production Linux server may use:

- AWS IAM.
- AWS Security Groups.
- Linux firewall.
- SSH key authentication.
- File permissions.
- Security updates.
- Log monitoring.

### Q5. What is system hardening?

System hardening is the process of reducing security risks by applying secure configurations.

Examples:

- Disabling unnecessary services.
- Restricting SSH access.
- Applying security updates.
- Protecting sensitive files.
- Restricting user privileges.

### Q6. What is an attack surface?

An attack surface is the collection of interfaces, services, applications, and other components that could be targeted by an attacker.

Reducing unnecessary services and open ports helps reduce the attack surface.

---

# Part 2: Linux User and Account Security

## 3. User Security Interview Questions

### Q7. What is the difference between root and a regular user?

Root is the Linux superuser with UID 0 and extensive administrative privileges.

A regular user has permissions based on its ownership, groups, and assigned privileges.

### Q8. What is UID?

UID stands for User ID.

It is the numeric identifier assigned to a Linux user.

Check:

```bash
id
```

### Q9. What is GID?

GID stands for Group ID.

It identifies a Linux group.

Check:

```bash
id
```

### Q10. What is the purpose of `/etc/passwd`?

It stores user account information, including:

- Username.
- UID.
- Primary GID.
- Home directory.
- Login shell.

### Q11. What is the purpose of `/etc/shadow`?

It stores protected password hashes and password-aging information.

Access is restricted because it contains sensitive authentication information.

### Q12. What is sudo?

sudo allows authorized users to run permitted commands with elevated privileges.

Example:

```bash
sudo systemctl status nginx
```

### Q13. Why should we avoid giving every user sudo access?

Because unnecessary administrative privileges increase the impact of mistakes or compromised accounts.

Follow the principle of least privilege.

### Q14. How do you check a user's group membership?

```bash
id username
```

Or:

```bash
groups username
```

### Q15. How do you check sudo permissions?

```bash
sudo -l
```

This shows the commands the current user is allowed to execute through sudo.

### Q16. How do you check recently logged-in users?

```bash
last
```

### Q17. How do you identify users with UID 0?

```bash
awk -F: '$3 == 0 {print $1}' /etc/passwd
```

Normally, only the root account should have UID 0.

Investigate any additional accounts with this UID.

---

# Part 3: Linux File and Directory Security

## 4. File Permission Interview Questions

### Q18. What are Linux file permissions?

Linux permissions control who can read, write, or execute files and access directories.

The three permission categories are:

- Owner.
- Group.
- Others.

### Q19. What does `chmod 755` mean?

```bash
chmod 755 script.sh
```

Meaning:

| Category | Permission |
|---|---|
| Owner | Read, write, execute |
| Group | Read, execute |
| Others | Read, execute |

### Q20. What does `chmod 600` mean?

```bash
chmod 600 application.conf
```

Meaning:

- Owner can read and write.
- Group has no access.
- Others have no access.

### Q21. Why is `chmod 777` risky?

It grants read, write, and execute permissions to the owner, group, and others.

This may allow unauthorized users to modify or access files.

### Q22. What is umask?

umask controls which permission bits are removed when new files and directories are created.

Check:

```bash
umask
```

For example, a typical umask of `027` results in:

- Files: `640`.
- Directories: `750`.

Actual permissions may also be affected by default ACLs and the permissions requested by the application.

### Q23. What is SUID?

SUID is a special permission that allows an executable to run with the effective user ID of its file owner.

Find SUID files:

```bash
sudo find / -xdev -type f -perm -4000 -print 2>/dev/null
```

### Q24. What is SGID?

SGID is a special permission.

On executable files, it affects the effective group ID.

On directories, new files and subdirectories generally inherit the directory's group.

### Q25. What is the sticky bit?

The sticky bit is commonly used on shared directories.

It restricts deletion and renaming of entries to authorized owners and privileged users.

Example:

```bash
ls -ld /tmp
```

### Q26. What is ACL?

ACL stands for Access Control List.

It provides additional permissions for specific users and groups beyond the traditional owner-group-others model.

Check ACL:

```bash
getfacl application.conf
```

---

# Part 4: SSH Security

## 5. SSH Interview Questions

### Q27. What is SSH?

SSH stands for Secure Shell.

It is a protocol used to securely access and manage remote systems over an encrypted connection.

The default SSH port is TCP 22.

### Q28. What is SSH key-based authentication?

It is an authentication method using a public and private key pair.

- Private key: Remains with the client.
- Public key: Is installed on the remote server.

The client proves possession of the private key during authentication.

### Q29. Where is the public key stored on the remote server?

Commonly:

```text
~/.ssh/authorized_keys
```

### Q30. What is known_hosts?

It is a client-side file that stores SSH server host key information.

Common location:

```text
~/.ssh/known_hosts
```

### Q31. What is the difference between authorized_keys and known_hosts?

| File | Purpose |
|---|---|
| authorized_keys | Stores public keys allowed to authenticate to a user account |
| known_hosts | Stores SSH server host key information on the client |

### Q32. How do you generate an SSH key pair?

```bash
ssh-keygen -t ed25519 -C "devops-admin"
```

### Q33. How do you connect using a private key?

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@SERVER_IP
```

### Q34. How do you check SSH server status on Ubuntu?

```bash
sudo systemctl status ssh
```

### Q35. How do you validate SSH server configuration?

```bash
sudo sshd -t
```

If the syntax is valid, the command normally exits successfully without printing an error.

### Q36. Why should direct root SSH login generally be restricted?

It reduces direct remote access to the most privileged account.

Administrators can use an authorized regular account and controlled sudo access.

### Q37. What should you do before disabling SSH password authentication?

1. Confirm that key-based authentication works.
2. Keep the existing SSH session open.
3. Back up the SSH configuration.
4. Validate the configuration.
5. Reload SSH.
6. Test a new SSH connection.
7. Keep an alternative recovery method.

Never disable your only working authentication method before testing the replacement.

---

# Part 5: Firewall and Network Security

## 6. Firewall Interview Questions

### Q38. What is a firewall?

A firewall controls incoming, outgoing, and forwarded network traffic based on configured rules.

### Q39. What is UFW?

UFW stands for Uncomplicated Firewall.

It provides a simplified interface for managing firewall rules on Ubuntu.

### Q40. How do you check UFW status?

```bash
sudo ufw status verbose
```

### Q41. How do you allow SSH using UFW?

```bash
sudo ufw allow 22/tcp
```

### Q42. How do you allow HTTP and HTTPS?

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

### Q43. What is iptables?

iptables is a command-line interface historically used to configure Linux packet filtering rules.

### Q44. What is nftables?

nftables is a modern Linux packet filtering framework.

### Q45. What is the difference between INPUT, OUTPUT, and FORWARD chains?

| Chain | Purpose |
|---|---|
| INPUT | Traffic destined for the local system |
| OUTPUT | Traffic generated by the local system |
| FORWARD | Traffic routed through the system |

### Q46. What is a stateful firewall?

A stateful firewall tracks connection state and recognizes packets that belong to established connections.

### Q47. What are AWS Security Groups?

AWS Security Groups are virtual firewalls associated with supported AWS resources, such as EC2 network interfaces.

They control allowed inbound and outbound traffic.

### Q48. Why should database ports not be exposed publicly?

Public database access increases the attack surface and the risk of unauthorized access.

Database connectivity should generally be restricted to authorized application systems or trusted networks.

---

# Part 6: Security Updates and Vulnerability Management

## 7. Patch Management Interview Questions

### Q49. What is patch management?

Patch management is the process of identifying, testing, deploying, and verifying software updates.

### Q50. What is a security patch?

A security patch is an update that fixes one or more software vulnerabilities.

### Q51. What is CVE?

CVE stands for Common Vulnerabilities and Exposures.

It provides identifiers for publicly known cybersecurity vulnerabilities.

### Q52. What is CVSS?

CVSS stands for Common Vulnerability Scoring System.

It provides a standardized way to communicate vulnerability severity.

### Q53. What is the difference between CVE and CVSS?

- CVE identifies a vulnerability.
- CVSS communicates its technical severity.

### Q54. What does `apt update` do?

```bash
sudo apt update
```

It refreshes package metadata from configured repositories.

It does not install package upgrades.

### Q55. What does `apt upgrade` do?

```bash
sudo apt upgrade
```

It upgrades installed packages where possible without removing installed packages to resolve dependency changes.

### Q56. What is unattended-upgrades?

It is an Ubuntu package that can automatically install configured package updates, commonly including security updates.

### Q57. Why might a server need a reboot after updates?

Some kernel and system updates require a reboot before the updated components become active.

### Q58. What is vulnerability management?

It is the continuous process of identifying, evaluating, prioritizing, remediating, and monitoring security weaknesses.

---

# Part 7: Security Monitoring and Auditing

## 8. Security Monitoring Interview Questions

### Q59. What is security auditing?

Security auditing is the process of recording and reviewing system activities to identify unauthorized or suspicious actions.

### Q60. What is security monitoring?

Security monitoring is the continuous observation of system activity to identify possible threats and operational problems.

### Q61. What is IDS?

IDS stands for Intrusion Detection System.

It monitors host or network activity for suspicious behavior and generates alerts.

### Q62. What is IPS?

IPS stands for Intrusion Prevention System.

It can detect and actively block selected suspicious activity.

### Q63. What is auditd?

auditd is the Linux Audit daemon.

It records security-related events according to configured audit rules.

### Q64. What is AIDE?

AIDE is a file integrity monitoring tool.

It compares the current filesystem state against a previously created baseline.

### Q65. What is Fail2ban?

Fail2ban monitors configured logs and can temporarily ban source addresses that match repeated failure patterns.

### Q66. How do you check SSH logs?

On Ubuntu:

```bash
sudo journalctl -u ssh
```

Or, when traditional authentication logging is configured:

```bash
sudo tail -f /var/log/auth.log
```

### Q67. How do you check failed login attempts?

```bash
sudo lastb
```

This depends on the failed-login database being available and populated.

### Q68. How do you check listening network ports?

```bash
sudo ss -tulnp
```

### Q69. Why is centralized logging important?

It allows administrators to collect and investigate logs from multiple servers in one location.

---

# Part 8: Kernel and System Hardening

## 9. Kernel Security Interview Questions

### Q70. What is the Linux kernel?

The Linux kernel is the core operating system component that manages hardware, processes, memory, filesystems, and networking.

### Q71. What is a kernel module?

A kernel module is code that can be loaded into the kernel to provide additional functionality.

### Q72. How do you list loaded kernel modules?

```bash
lsmod
```

### Q73. What is sysctl?

sysctl is a command used to inspect and modify Linux kernel parameters.

Example:

```bash
sysctl kernel.randomize_va_space
```

### Q74. What is ASLR?

ASLR stands for Address Space Layout Randomization.

It makes memory locations less predictable to help make certain attacks more difficult.

### Q75. What is AppArmor?

AppArmor is a Linux security mechanism that restricts application behavior using security profiles.

### Q76. What is Secure Boot?

Secure Boot is a UEFI feature that helps verify trusted components during the boot process.

### Q77. Why is kernel security important for Docker?

Docker containers share the host Linux kernel.

Therefore, host kernel vulnerabilities can affect container workloads.

---

# Part 9: Practical Linux Security Scenarios

## 10. Scenario 1: SSH Connection Fails with Permission Denied

### Problem

A developer is trying to connect to an Ubuntu EC2 instance.

Command:

```bash
ssh -i my-key.pem ubuntu@SERVER_IP
```

Error:

```text
Permission denied (publickey).
```

### Confirmed Information

- The SSH client reached an SSH authentication stage.
- Public key authentication was not successful.

### Possible Causes

1. Incorrect username.
2. Wrong private key.
3. Public key missing from `authorized_keys`.
4. Incorrect file ownership or permissions.
5. SSH server configuration restrictions.
6. Incorrect key format or unsupported key configuration.

### Investigation

Check the private key path and permissions:

```bash
ls -l my-key.pem
```

Check the connection with verbose output:

```bash
ssh -v -i my-key.pem ubuntu@SERVER_IP
```

On the server, using an available administrative access method:

```bash
ls -ld ~ ~/.ssh
```

```bash
ls -l ~/.ssh/authorized_keys
```

Review server logs:

```bash
sudo journalctl -u ssh --since "15 minutes ago"
```

### Important

Do not immediately use `chmod 777`.

Identify the actual permission, ownership, username, or authentication problem first.

---

## 11. Scenario 2: SSH Connection Times Out

### Problem

An administrator cannot connect to an EC2 instance.

Error:

```text
ssh: connect to host SERVER_IP port 22: Connection timed out
```

### Confirmed Information

The SSH connection did not complete within the allowed time.

A timeout alone does not identify the root cause.

### Possible Causes

- Incorrect IP address.
- AWS Security Group restrictions.
- Network ACL restrictions.
- Routing problems.
- Host firewall dropping traffic.
- SSH server unavailable.
- Server or network unavailable.

### Investigation

Check the SSH destination and port:

```bash
ssh -v -i my-key.pem ubuntu@SERVER_IP
```

If server access is available through another channel, check SSH service:

```bash
sudo systemctl status ssh
```

Check listening ports:

```bash
sudo ss -tlnp | grep ':22'
```

Review:

- AWS Security Group inbound rules.
- Network ACL rules.
- Route tables.
- Linux firewall rules.
- Server availability.

### Important

Do not assume that every SSH timeout is caused by the Linux firewall.

Investigate the network path and server state.

---

## 12. Scenario 3: Application Port Is Publicly Accessible

### Problem

A backend application runs on port 8080.

The team discovers that the port is directly reachable from the public internet, but public access is not required.

### Investigation

Check the listening socket:

```bash
sudo ss -tulnp | grep ':8080'
```

Possible output:

```text
LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:*
```

This indicates that the process is listening on all IPv4 interfaces.

Check firewall rules:

```bash
sudo ufw status numbered
```

On AWS, check the EC2 Security Group and other applicable network controls.

### Possible Remediation

Depending on the architecture:

- Bind the application to localhost.
- Allow access only from the required private network.
- Restrict Security Group access.
- Remove unnecessary public firewall rules.

### Example

For an application intended to be accessed only locally:

```text
127.0.0.1:8080
```

For an application that needs private network access, bind it to the appropriate private interface.

### Important

Do not change the binding address before confirming how the reverse proxy and other application components connect to the service.

---

## 13. Scenario 4: A User Has Unexpected sudo Privileges

### Problem

A developer reports that they can execute administrative commands even though they should not have root-level access.

### Investigation

Check the user's group membership:

```bash
id developer
```

Check sudo permissions:

```bash
sudo -l -U developer
```

On Ubuntu, inspect sudo group membership:

```bash
getent group sudo
```

Review sudo configuration:

```bash
sudo visudo -c
```

### Possible Causes

- User belongs to the sudo group.
- A sudoers rule grants additional permissions.
- A rule under `/etc/sudoers.d/` grants access.
- The user's access is managed through another identity or group configuration.

### Remediation

After confirming the cause and approval, update the appropriate access configuration.

For example, removing a user from the Ubuntu sudo group:

```bash
sudo gpasswd -d developer sudo
```

This does not remove permissions granted through other sudoers rules or groups.

Verify the result using a new login session and a fresh privilege check.

Do not remove access from an active administrative account without ensuring that another approved administrator remains available.

---

## 14. Scenario 5: Sensitive File Has Incorrect Permissions

### Problem

An application configuration file contains sensitive information.

Its permissions are:

```text
-rw-r--r--
```

Other local users can read it.

### Investigation

Check permissions:

```bash
ls -l application.conf
```

Check ownership:

```bash
stat application.conf
```

Identify which application user needs access.

### Possible Remediation

If the application only needs access through the owning user:

```bash
chmod 600 application.conf
```

If an authorized application group also requires read access:

```bash
chmod 640 application.conf
```

Ensure the owner and group are correct.

### Important

Do not assume `600` is suitable for every configuration file.

The correct permissions depend on the application's runtime user and access requirements.

---

## 15. Scenario 6: Repeated Failed SSH Login Attempts

### Problem

The administrator notices many failed SSH authentication attempts.

### Investigation

Check Ubuntu authentication logs:

```bash
sudo grep -i "Failed password" /var/log/auth.log
```

Check journal logs:

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

Review failed login history:

```bash
sudo lastb
```

Check the source addresses and targeted usernames.

### Possible Causes

- Automated login attempts.
- Incorrect credentials from legitimate users.
- Misconfigured SSH automation.
- Unauthorized access attempts.

### Possible Remediation

Depending on the findings:

- Restrict SSH source networks.
- Review SSH authentication settings.
- Remove obsolete public keys.
- Use Fail2ban where appropriate.
- Review account security.
- Follow the organization's incident response process.

### Important

Repeated failed login attempts do not prove that the server has been compromised.

Check for successful access and other suspicious activity.

---

## 16. Scenario 7: An Unknown Process Is Running

### Problem

A Linux server shows an unfamiliar process consuming significant CPU.

### Investigation

Display high CPU processes:

```bash
ps aux --sort=-%cpu | head
```

Inspect a process:

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

Inspect executable information where accessible:

```bash
sudo readlink -f /proc/PID/exe
```

Check its parent process:

```bash
ps -o pid,ppid,user,cmd -p PID
```

Check associated network connections:

```bash
sudo ss -tulnp
```

### Possible Causes

- Legitimate application workload.
- A stuck application process.
- A background job.
- Unexpected or unauthorized software.
- A misconfigured service.

### Response

Identify the process owner, executable, parent process, and service dependencies.

Do not immediately kill a process just because its name is unfamiliar.

For suspected compromise, preserve relevant evidence and follow the incident response process.

---

## 17. Scenario 8: A Security Scanner Reports an Open Port

### Problem

A security assessment reports that a Linux server exposes port 3306.

### Investigation

Check the listening socket:

```bash
sudo ss -tulnp | grep ':3306'
```

Check which process owns the socket:

```bash
sudo lsof -i :3306
```

Check firewall rules:

```bash
sudo ufw status numbered
```

Check AWS Security Groups if the server runs on EC2.

### Possible Causes

- MySQL listens on a public interface.
- A firewall allows unnecessary database traffic.
- A container publishes port 3306.
- The scanner detected a reachable service through another network path.

### Recommended Approach

Determine which application systems actually require database access.

Restrict connections to approved sources.

Check both host and cloud network controls.

### Important

An open port is not automatically proof of a vulnerability, but unnecessary exposure should be investigated.

---

## 18. Scenario 9: Vulnerability Scanner Reports an Outdated Package

### Problem

A vulnerability scanner reports that an application package has a known CVE.

### Investigation

Check the installed package version:

```bash
dpkg-query -W package-name
```

Check package policy:

```bash
apt-cache policy package-name
```

Replace `package-name` with the actual package.

Review the relevant vendor security advisory.

For Ubuntu packages, check:

https://ubuntu.com/security/notices

### Possible Causes

- The package is genuinely outdated.
- A security update is available but not installed.
- The scanner uses upstream version detection that does not account for a vendor backport.
- The package is not affected in the installed configuration.
- The scanner database is outdated.

### Recommended Approach

1. Confirm the affected package.
2. Confirm the Ubuntu release.
3. Review the vendor advisory.
4. Identify the fixed package version.
5. Apply the approved update.
6. Verify the installed version.
7. Re-scan the system.

Do not assume a vulnerability is fixed or unresolved based only on an upstream version number.

---

## 19. Scenario 10: Docker Container Port Is Still Accessible

### Problem

An administrator creates a UFW deny rule for port 8080, but a Docker-published service is still reachable.

### Investigation

Check running containers:

```bash
sudo docker ps
```

Check published ports:

```bash
sudo docker port CONTAINER_NAME
```

Inspect the container:

```bash
sudo docker inspect CONTAINER_NAME
```

Check host listening sockets:

```bash
sudo ss -tulnp | grep ':8080'
```

Review Docker and host firewall configuration.

### Possible Cause

Docker manages packet filtering rules for container networking.

Published ports can interact with or bypass some UFW rule paths, depending on the Docker and firewall configuration.

### Recommended Approach

- Publish only required ports.
- Bind services to localhost when external access is unnecessary.
- Restrict external access with appropriate network controls.
- Understand Docker's packet filtering behavior.
- Validate the effective network exposure.

### Important

Do not restart Docker or change its firewall rules blindly on a production server.

Such changes can disrupt running applications and container networking.

---

## 20. Scenario 11: A System Update Requires a Reboot

### Problem

An administrator applies a Linux security update and discovers that a reboot is required.

### Investigation

Check the reboot marker:

```bash
if [ -f /var/run/reboot-required ]; then
    echo "Reboot required"
else
    echo "No reboot-required marker found"
fi
```

Check requested packages:

```bash
cat /var/run/reboot-required.pkgs
```

The second file may not exist.

Check the running kernel:

```bash
uname -r
```

### Recommended Approach

1. Review the affected components.
2. Check application dependencies.
3. Confirm maintenance requirements.
4. Ensure backups and recovery access are available.
5. Schedule the reboot.
6. Verify application health afterward.

### Important

Do not reboot a production server just because an update command has completed.

Follow the approved maintenance process.

---

## 21. Scenario 12: Important Configuration File Was Modified

### Problem

An administrator discovers that `/etc/ssh/sshd_config` has changed unexpectedly.

### Investigation

Check file metadata:

```bash
stat /etc/ssh/sshd_config
```

Check the current file checksum:

```bash
sha256sum /etc/ssh/sshd_config
```

Review recent SSH and system logs:

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

Check audit records if suitable audit rules are configured:

```bash
sudo ausearch -f /etc/ssh/sshd_config -i
```

Compare the current configuration with a trusted backup or approved baseline.

### Possible Causes

- Authorized administrator change.
- Configuration automation.
- Package update.
- Unauthorized modification.
- Application or management tool activity.

### Recommended Approach

Identify the cause before restoring the file.

If unauthorized activity is suspected, preserve evidence and follow the incident response process.

---

# Part 10: Practical Security Assessment

## 22. Practical Lab: Linux Security Review

Perform a security review of your Ubuntu system using the following commands.

These commands are primarily for inspection. Do not modify server security settings during this assessment.

### 1. Check Operating System

```bash
cat /etc/os-release
```

### 2. Check Kernel Version

```bash
uname -r
```

### 3. Check Current User

```bash
whoami
```

### 4. Check User Privileges

```bash
id
sudo -l
```

### 5. Check SSH Service

```bash
sudo systemctl status ssh
```

### 6. Inspect SSH Configuration

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

### 7. Check Firewall Status

```bash
sudo ufw status verbose
```

### 8. Check Listening Ports

```bash
sudo ss -tulnp
```

### 9. Check Running Services

```bash
systemctl list-units --type=service --state=running
```

### 10. Check Sensitive File Permissions

```bash
ls -l /etc/passwd /etc/shadow /etc/sudoers
```

### 11. Check AppArmor

```bash
sudo aa-status
```

### 12. Check auditd

```bash
sudo systemctl status auditd
```

### 13. Check Available Updates

```bash
sudo apt update
apt list --upgradable
```

### 14. Check Recent SSH Logs

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

### 15. Check Failed Services

```bash
systemctl --failed
```

### Assessment Questions

1. Is the Linux operating system supported?
2. Which kernel version is running?
3. Does the current account have only the required privileges?
4. Is SSH configured appropriately?
5. Are only required ports exposed?
6. Are sensitive files protected?
7. Is AppArmor active?
8. Is auditd configured?
9. Are security updates available?
10. Are there any suspicious authentication events?
11. Are there unexpected services or processes?
12. Are failed services present?

---

# Part 11: Production Troubleshooting Approach

## 23. How to Approach a Linux Security Problem

When investigating security issues, follow a structured process.

### Step 1: Understand the Reported Problem

Examples:

- SSH login failed.
- Application port exposed.
- Unexpected user account.
- Suspicious process.
- File permission issue.
- Vulnerability scanner alert.

### Step 2: Separate Facts from Possible Causes

Example:

Reported error:

```text
Permission denied (publickey).
```

Confirmed fact:

The SSH public key authentication attempt did not succeed.

Possible causes:

- Wrong username.
- Incorrect private key.
- Missing authorized public key.
- Permission problems.
- Server authentication restrictions.

Do not assume a root cause before collecting evidence.

### Step 3: Collect Evidence

Use relevant commands:

```bash
id
```

```bash
sudo ss -tulnp
```

```bash
sudo journalctl -u ssh --since "15 minutes ago"
```

```bash
sudo ufw status verbose
```

### Step 4: Understand the Impact

Check:

- Which user is affected?
- Which application is affected?
- Is the server publicly exposed?
- Are other systems affected?
- Is sensitive information at risk?

### Step 5: Select a Safe Remediation

Understand the consequences of every proposed change.

Avoid:

- Unnecessary server restarts.
- Broad permission changes.
- Removing accounts without approval.
- Disabling firewalls.
- Deleting suspicious files before collecting evidence.
- Changing SSH authentication without a recovery path.

### Step 6: Verify the Result

Repeat the relevant checks and confirm that the issue is resolved.

### Step 7: Document the Incident

Record:

- Problem.
- Evidence.
- Root cause, if established.
- Corrective action.
- Verification.
- Remaining risks.

---

# Part 12: Common Linux Security Commands

## 24. Quick Reference

| Purpose | Command |
|---|---|
| Current user | `whoami` |
| User identity | `id` |
| Current login sessions | `who` |
| Recent login history | `last` |
| Failed login history | `sudo lastb` |
| User information | `getent passwd username` |
| sudo permissions | `sudo -l` |
| File permissions | `ls -l file` |
| File ownership and metadata | `stat file` |
| Change permissions | `chmod` |
| Change ownership | `chown` |
| Check ACL | `getfacl file` |
| Check SSH service | `systemctl status ssh` |
| Validate SSH configuration | `sudo sshd -t` |
| Check UFW | `sudo ufw status` |
| Check listening ports | `sudo ss -tulnp` |
| Check firewall rules | `sudo iptables -L -n -v` |
| Check nftables | `sudo nft list ruleset` |
| Check package updates | `apt list --upgradable` |
| Check kernel | `uname -r` |
| Check kernel parameters | `sysctl -a` |
| Check loaded modules | `lsmod` |
| Check AppArmor | `sudo aa-status` |
| Check audit rules | `sudo auditctl -l` |
| Search audit events | `sudo ausearch` |
| Check Fail2ban | `sudo fail2ban-client status` |
| Check system logs | `sudo journalctl` |
| Check failed services | `systemctl --failed` |

---

# Part 13: Final Interview Preparation

## 25. Additional Scenario-Based Questions

### Q78. A user can read a sensitive application file. How do you investigate?

Check file permissions:

```bash
ls -l application.conf
```

Check ownership:

```bash
stat application.conf
```

Review ACL entries:

```bash
getfacl application.conf
```

Identify the required application access and apply the minimum necessary permissions.

### Q79. A Linux server has an unknown listening port. What do you do?

Check listening sockets:

```bash
sudo ss -tulnp
```

Identify the process and its owner.

Then investigate the executable, systemd service, application logs, and expected network architecture.

Do not immediately kill the process.

### Q80. A user reports that SSH access stopped after a security change. What do you check?

Investigate:

- SSH service status.
- SSH server configuration.
- Authentication logs.
- File permissions.
- Firewall rules.
- Cloud Security Groups.
- Network connectivity.

Use an alternative access method if necessary.

### Q81. A server is missing security patches. What do you do?

Identify the operating system and installed package versions.

Review vendor security advisories, prioritize vulnerabilities, test updates, schedule patching, and verify installation.

### Q82. A vulnerability scanner reports a critical vulnerability, but the package appears updated. What do you do?

Check the exact package version and vendor advisory.

Determine whether the distribution has backported the security fix.

Check scanner data freshness and confirm whether the detected component is actually affected.

### Q83. A developer requests root access to deploy an application. What do you do?

Understand why root is needed.

Check whether the deployment can be performed with a dedicated account and limited permissions.

Avoid granting unrestricted root access when a safer permission model is possible.

### Q84. A Docker container is publicly exposing an internal application port. How do you investigate?

Check:

```bash
sudo docker ps
```

```bash
sudo docker port CONTAINER_NAME
```

```bash
sudo docker inspect CONTAINER_NAME
```

Then review host firewall rules and cloud network controls.

Determine which clients require access before changing port publishing.

### Q85. A production server shows suspicious login activity. What do you do?

Collect authentication logs and login history.

Identify source addresses and affected accounts.

Check for successful logins, unusual sudo activity, and other suspicious processes or network connections.

Follow the organization's incident response procedure.

---

## 26. Final Linux Security Checklist

Before considering a Linux production server ready for deployment, review:

### Access Security

- [ ] Individual user accounts are used.
- [ ] Administrative privileges are restricted.
- [ ] Unused accounts are reviewed.
- [ ] SSH access is secured.
- [ ] Private keys are protected.

### File Security

- [ ] Sensitive file permissions are reviewed.
- [ ] Ownership is appropriate.
- [ ] ACL entries are reviewed where applicable.
- [ ] Application secrets are protected.
- [ ] Backup files are secured.

### Network Security

- [ ] Only required ports are exposed.
- [ ] Firewall rules are reviewed.
- [ ] SSH access is restricted where practical.
- [ ] Database access is restricted.
- [ ] Cloud network controls are reviewed.

### System Security

- [ ] Supported operating system is used.
- [ ] Security updates are applied.
- [ ] Kernel version is reviewed.
- [ ] Unnecessary services are investigated.
- [ ] AppArmor or another suitable security control is considered.

### Monitoring and Recovery

- [ ] Authentication logs are reviewed.
- [ ] Security events are monitored.
- [ ] Audit requirements are considered.
- [ ] Centralized logging is configured where required.
- [ ] Backups are protected.
- [ ] Recovery procedures are tested.
- [ ] Security changes are documented.

---

## 27. Final Takeaways

Linux security is not one command or one configuration.

It requires multiple layers of protection.

Remember:

1. Secure user accounts.
2. Apply least privilege.
3. Protect sensitive files.
4. Use secure SSH authentication.
5. Restrict network access.
6. Apply security patches.
7. Monitor authentication and system activity.
8. Audit important changes.
9. Harden the kernel and operating system.
10. Protect application secrets.
11. Secure Docker and Kubernetes workloads.
12. Maintain backups and recovery procedures.
13. Test security changes before production deployment.
14. Review security continuously.

**A good Linux security engineer does not simply apply security commands. They understand the risk, investigate the system, choose a safe solution, and verify the result.**
