
# Introduction to Linux Security

## 1. What Is Linux Security?

Linux security is the process of protecting a Linux system from unauthorized access, attacks, data loss, and misuse.

It involves protecting:

- Users and accounts.
- Files and directories.
- Running processes.
- Network connections.
- Applications and services.
- System configurations.
- Sensitive information.

Linux security helps ensure that only authorized users and applications can access system resources.

### Example

Consider an Ubuntu EC2 instance running an application.

A secure configuration should ensure:

- Only authorized users can access the server.
- SSH access is restricted.
- Unnecessary ports are not exposed.
- Application files have appropriate permissions.
- Security updates are applied.
- Logs are monitored for suspicious activity.

---

## 2. Why Is Linux Security Important?

Linux servers are widely used in:

- Cloud infrastructure.
- Web hosting.
- Application deployment.
- Database servers.
- Docker containers.
- Kubernetes clusters.
- CI/CD pipelines.

If a Linux server is compromised, attackers may:

- Access sensitive information.
- Steal credentials.
- Modify application files.
- Install malicious software.
- Disrupt application services.
- Use the server to attack other systems.

Security reduces these risks.

---

## 3. Common Linux Security Threats

### 3.1 Unauthorized Access

Unauthorized access happens when someone accesses a system without permission.

Example:

An attacker obtains valid SSH credentials and logs into a server.

Prevention:

- Use SSH keys.
- Restrict SSH access.
- Disable unnecessary accounts.
- Use strong authentication.
- Monitor login activity.

### 3.2 Weak Passwords

Weak passwords are easier to guess or compromise.

Examples:

```text
admin123
password
ubuntu123
```

Prevention:

- Use strong, unique passwords.
- Avoid sharing passwords.
- Use multi-factor authentication where supported.
- Prefer SSH key-based authentication for server administration.

### 3.3 Privilege Escalation

Privilege escalation happens when a user or process obtains permissions beyond those originally assigned.

Example:

A normal user exploits a vulnerable application to gain root-level access.

Prevention:

- Apply security updates.
- Avoid unnecessary sudo permissions.
- Use appropriate file permissions.
- Monitor privileged activity.

### 3.4 Malware

Malware is malicious software designed to damage systems, steal information, or perform unauthorized activities.

Examples include:

- Rootkits.
- Ransomware.
- Trojan programs.
- Cryptomining malware.

Prevention:

- Install software from trusted sources.
- Keep systems updated.
- Restrict unnecessary privileges.
- Monitor unexpected processes and network connections.

### 3.5 Network Attacks

Network attacks target services exposed over a network.

Examples:

- Unauthorized connection attempts.
- Denial-of-service attacks.
- Network traffic interception.
- Exploitation of vulnerable services.

Prevention:

- Configure firewalls.
- Expose only required ports.
- Use encrypted communication.
- Restrict access using network security controls.

---

## 4. Linux Security Principles

### 4.1 Principle of Least Privilege

Users and applications should receive only the permissions required to perform their tasks.

Example:

A developer who only needs to read application logs should not automatically receive root access.

Check the current user:

```bash
whoami
```

Check user identity and groups:

```bash
id
```

### 4.2 Defense in Depth

Defense in depth means using multiple security layers instead of depending on a single security control.

Example:

An AWS EC2 Linux server may use:

1. AWS IAM for administrative identity and permissions.
2. Security Groups to control network access.
3. SSH key authentication.
4. Linux user permissions.
5. Host-based firewall rules.
6. Security updates.
7. Log monitoring.

If one security layer fails, other layers may still reduce the impact.

### 4.3 Minimize Attack Surface

Attack surface means the different ways an attacker could interact with or attack a system.

Reduce it by:

- Removing unnecessary software.
- Disabling unused services.
- Closing unnecessary ports.
- Restricting user access.
- Avoiding unnecessary network exposure.

List running services:

```bash
systemctl list-units --type=service --state=running
```

List listening ports:

```bash
sudo ss -tulnp
```

Investigate services before disabling them. A service may be required by the operating system or an application.

### 4.4 Secure by Default

Systems should start with safe configurations.

Examples:

- Restrict access to sensitive files.
- Avoid unnecessary open ports.
- Require authentication.
- Use appropriate permissions.
- Disable unused services when safe.

---

## 5. Important Linux Security Components

Linux provides several mechanisms to protect a system.

| Component | Purpose |
|---|---|
| Users and groups | Control account access |
| File permissions | Control file and directory access |
| sudo | Provide controlled administrative access |
| SSH | Secure remote administration |
| Firewall | Control network traffic |
| PAM | Manage authentication policies |
| SELinux | Enforce mandatory access controls |
| AppArmor | Restrict application capabilities |
| systemd | Manage system services |
| Audit system | Record selected security-related activity |

These components work together to protect Linux systems.

---

## 6. Authentication vs Authorization

These are two important security concepts.

### Authentication

Authentication verifies who you are.

Example:

Logging into a Linux server using an SSH key.

### Authorization

Authorization determines what you are allowed to do.

Example:

A user may log in successfully but may not have permission to read `/etc/shadow`.

Check file permissions:

```bash
ls -l /etc/shadow
```

The file contains sensitive password-related account information and should not be readable by ordinary users.

**Remember:**

- Authentication = Who are you?
- Authorization = What are you allowed to access?

---

## 7. Important Linux Security Commands

### Check the current user

```bash
whoami
```

### Display user identity and group membership

```bash
id
```

### Display logged-in users

```bash
who
```

### Display recent login history

```bash
last
```

### Check file permissions

```bash
ls -l /etc/passwd
```

### Check listening network ports

```bash
sudo ss -tulnp
```

### Check running services

```bash
systemctl list-units --type=service --state=running
```

### Check failed SSH login attempts on Ubuntu

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

The available logs depend on the system's SSH service and logging configuration.

---

## 8. Linux Security in DevOps

Security is an important part of DevOps because infrastructure and applications are continuously built, deployed, and operated.

Examples:

| DevOps Area | Security Responsibility |
|---|---|
| Linux servers | Secure accounts and permissions |
| AWS EC2 | Restrict administrative access |
| Docker | Avoid unnecessary container privileges |
| Kubernetes | Apply RBAC and security controls |
| Jenkins | Protect credentials and access |
| CI/CD | Protect pipeline secrets |
| Terraform | Protect infrastructure configuration and state |
| Monitoring | Detect suspicious activity |

### Example: Secure an EC2 server

A basic security approach includes:

1. Allow SSH only from trusted IP addresses where practical.
2. Use SSH key authentication.
3. Avoid direct root login.
4. Use separate Linux accounts for administrators.
5. Apply security updates.
6. Expose only required application ports.
7. Monitor system logs.
8. Review user accounts and permissions.

Security Groups and Linux firewall rules should be configured carefully because both can affect connectivity.

---

## 9. Practical Exercise

Perform these read-only checks on your Ubuntu system.

### Exercise 1: Check current user

```bash
whoami
```

Question: Which user are you currently using?

### Exercise 2: Check user identity

```bash
id
```

Question: Which groups does your user belong to?

### Exercise 3: Check logged-in users

```bash
who
```

Question: Are there any other logged-in users?

### Exercise 4: Check listening ports

```bash
sudo ss -tulnp
```

Question: Which services are listening for network connections?

### Exercise 5: Check running services

```bash
systemctl list-units --type=service --state=running
```

Question: Which services are currently running?

### Exercise 6: Check sensitive file permissions

```bash
ls -l /etc/shadow
```

Question: Can an ordinary user read this file?

Do not change any permissions during this exercise.

---

## 10. Interview Questions

**1. What is Linux security?**

Linux security is the process of protecting Linux systems, users, files, applications, and network resources from unauthorized access and attacks.

**2. What is the principle of least privilege?**

It means giving users and applications only the permissions they need.

**3. What is privilege escalation?**

It is when a user or process obtains higher permissions than originally assigned.

**4. What is the difference between authentication and authorization?**

Authentication verifies identity. Authorization determines access permissions.

**5. What is defense in depth?**

It is the practice of using multiple security layers to protect a system.

**6. What is the Linux attack surface?**

It is the collection of interfaces, services, applications, and other components that could be targeted by an attacker.

**7. Why should unnecessary services be disabled?**

They can increase the attack surface and introduce additional security risks.

**8. What is the purpose of a Linux firewall?**

A firewall controls incoming and outgoing network traffic according to configured rules.

**9. Why should root access be restricted?**

Root has extensive administrative privileges. Unnecessary root access increases the potential impact of mistakes or compromised accounts.

**10. Why is Linux security important in DevOps?**

DevOps systems manage infrastructure, applications, credentials, and deployment pipelines. Security helps protect these resources throughout the software delivery lifecycle.

---

## 11. Key Takeaways

- Linux security protects systems from unauthorized access and attacks.
- Authentication verifies identity.
- Authorization controls access.
- Least privilege reduces unnecessary permissions.
- Defense in depth uses multiple security layers.
- Firewalls control network traffic.
- SSH provides secure remote access.
- Logs help identify suspicious activity.
- Security is an ongoing responsibility in DevOps.
