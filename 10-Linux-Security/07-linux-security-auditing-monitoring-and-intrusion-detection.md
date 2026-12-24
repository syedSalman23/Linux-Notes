
# Linux Security Auditing, Monitoring, and Intrusion Detection

## 1. Introduction

Linux security does not end with configuring users, permissions, firewalls, and updates.

Administrators must continuously monitor systems to identify suspicious activity and investigate security incidents.

Security auditing and monitoring help answer questions such as:

- Who logged into the server?
- Were there repeated failed login attempts?
- Which user modified an important configuration file?
- Is an unknown process running?
- Is an unexpected network connection active?
- Were important system files changed?
- Is someone attempting unauthorized access?

These activities help administrators detect problems early and respond appropriately.

---

## 2. Understand Security Auditing

Security auditing is the process of reviewing and recording activities performed on a system.

It helps establish what happened, when it happened, and which account or process was involved.

Examples of activities to audit:

- User account creation.
- Password changes.
- Login attempts.
- sudo usage.
- Changes to important configuration files.
- Changes to file permissions.
- Execution of important administrative commands.

### Why Is Security Auditing Important?

Security auditing helps with:

1. Detecting suspicious activity.
2. Investigating security incidents.
3. Identifying unauthorized changes.
4. Tracking administrative actions.
5. Meeting organizational security requirements.
6. Maintaining accountability.

### Example

Suppose someone modifies:

```text
/etc/ssh/sshd_config
```

An administrator may need to identify:

- When the file was modified.
- Whether the change was authorized.
- Which account performed the action.
- Whether SSH behavior changed afterward.

Security auditing helps collect evidence for this investigation.

---

## 3. Understand Security Monitoring

Security monitoring is the continuous observation of system activity to identify suspicious behavior, failures, and possible security threats.

Common monitoring areas include:

| Area | What to Monitor |
|---|---|
| Authentication | Successful and failed login attempts |
| Users | New accounts and privilege changes |
| Processes | Unexpected processes |
| Network | Listening ports and connections |
| Files | Changes to sensitive files |
| Services | Unexpected service failures |
| System resources | CPU, memory, and disk usage |
| Security events | Audit records and suspicious activity |

Security monitoring can be performed using local Linux tools or centralized monitoring platforms.

---

## 4. Understand Intrusion Detection

An intrusion is an attempt to gain unauthorized access or perform unauthorized activity on a system.

An Intrusion Detection System (IDS) monitors system or network activity for suspicious behavior.

An IDS can help detect:

- Repeated login attempts.
- Unexpected file modifications.
- Suspicious processes.
- Unusual network traffic.
- Known attack patterns.
- Unexpected changes to system configuration.

An IDS usually generates alerts rather than automatically blocking the activity.

### Types of Intrusion Detection Systems

#### 4.1 Host-Based Intrusion Detection System (HIDS)

A HIDS monitors activity on an individual host.

It may monitor:

- File integrity.
- System logs.
- User activity.
- Process activity.
- System configuration changes.

Examples:

- AIDE.
- OSSEC.
- Wazuh agent.

#### 4.2 Network-Based Intrusion Detection System (NIDS)

A NIDS monitors network traffic to identify suspicious communication patterns.

It can help detect:

- Port scanning.
- Suspicious connections.
- Known malicious traffic patterns.
- Unexpected network behavior.

Examples:

- Suricata.
- Snort.

### HIDS vs NIDS

| HIDS | NIDS |
|---|---|
| Monitors an individual host | Monitors network traffic |
| Reviews host activity | Reviews network communication |
| Can monitor file changes | Can detect network attack patterns |
| Installed or configured on monitored hosts | Usually deployed at suitable network observation points |

Both approaches can complement each other.

---

## 5. Monitor Linux Authentication Logs

Authentication logs are important for investigating user access.

On Ubuntu, authentication messages are commonly available through:

```text
/var/log/auth.log
```

### 5.1 View Authentication Logs

```bash
sudo less /var/log/auth.log
```

This opens the authentication log for inspection.

### 5.2 View Recent Authentication Events

```bash
sudo tail -n 50 /var/log/auth.log
```

This displays the latest 50 lines.

### 5.3 Monitor Authentication Logs in Real Time

```bash
sudo tail -f /var/log/auth.log
```

This continuously displays new log entries.

Press `Ctrl + C` to stop following the log.

### 5.4 Search Failed Password Attempts

```bash
sudo grep -i "Failed password" /var/log/auth.log
```

This searches for messages containing `Failed password`.

### 5.5 Search Successful SSH Authentication

```bash
sudo grep -i "Accepted" /var/log/auth.log
```

This searches for successful authentication messages.

### Important

Authentication logging depends on the system's logging configuration.

Some systems may store these events primarily in the systemd journal rather than in a traditional log file.

---

## 6. Use journalctl for Security Monitoring

`journalctl` reads logs collected by systemd-journald.

It is useful for investigating authentication, services, and system activity.

### 6.1 View Recent System Logs

```bash
sudo journalctl -n 50
```

Displays the latest 50 journal entries.

### 6.2 View Logs from the Current Boot

```bash
sudo journalctl -b
```

Displays logs from the current boot.

### 6.3 View SSH Service Logs

On Ubuntu:

```bash
sudo journalctl -u ssh
```

### 6.4 View Recent SSH Logs

```bash
sudo journalctl -u ssh --since "1 hour ago"
```

### 6.5 Follow SSH Logs in Real Time

```bash
sudo journalctl -u ssh -f
```

### 6.6 View Warning and Error Messages

```bash
sudo journalctl -p warning
```

### 6.7 View Error Messages

```bash
sudo journalctl -p err
```

### Why This Is Useful

During a security investigation, journalctl helps identify:

- SSH authentication problems.
- Unexpected service failures.
- Application errors.
- Service startup issues.
- System warnings.

The journal's retention depends on the system configuration.

---

## 7. Review Login Activity

Administrators should regularly review login activity.

### 7.1 Show Currently Logged-In Users

```bash
who
```

### 7.2 Show Recent Login History

```bash
last
```

### 7.3 Display Recent Login History with IP Addresses

```bash
last -i
```

### 7.4 Display Failed Login Attempts

```bash
sudo lastb
```

This uses the failed-login database when available.

### 7.5 Show the Current User

```bash
whoami
```

### 7.6 Show User Identity and Groups

```bash
id
```

### What Should You Investigate?

Look for:

- Unknown usernames.
- Unexpected login locations.
- Unusual login times.
- Repeated failed attempts.
- Unexpected administrative access.
- Login activity from unfamiliar source addresses.

A failed login does not automatically prove an attack.

Correlate login records with other evidence before drawing conclusions.

---

## 8. Monitor sudo Activity

sudo allows authorized users to execute administrative commands.

Monitoring sudo activity helps identify privileged operations.

### Search sudo Activity in Ubuntu Authentication Logs

```bash
sudo grep -i sudo /var/log/auth.log
```

### Search sudo Activity Using journalctl

```bash
sudo journalctl | grep -i sudo
```

### View Logs for the Current User

```bash
sudo journalctl _COMM=sudo
```

The exact messages depend on the system's sudo and logging configuration.

### What Should You Investigate?

- Unexpected users executing sudo.
- Unusual administrative commands.
- Repeated authentication failures.
- Administrative activity outside normal maintenance windows.
- Unexpected changes to privileged configuration.

Do not assume that every sudo command is suspicious. Administrative work normally generates sudo activity.

---

## 9. Use auditd for Linux Security Auditing

`auditd` is the Linux Audit daemon.

It collects and records security-related events according to configured audit rules.

It can help monitor:

- Changes to important files.
- User and group changes.
- Permission changes.
- Selected system calls.
- Security-related administrative activity.

Audit records are commonly stored in:

```text
/var/log/audit/audit.log
```

### 9.1 Check Whether auditd Is Installed

```bash
dpkg -l auditd
```

### 9.2 Install auditd on Ubuntu

If your system requires it:

```bash
sudo apt update
sudo apt install auditd
```

### 9.3 Check auditd Status

```bash
sudo systemctl status auditd
```

### 9.4 Start and Enable auditd

```bash
sudo systemctl enable --now auditd
```

This configures the service to start at boot and starts it now.

### 9.5 Check Active Audit Rules

```bash
sudo auditctl -l
```

### 9.6 Check Audit Service Status

```bash
sudo auditctl -s
```

This displays audit subsystem status information.

---

## 10. Configure auditd Rules

Audit rules tell Linux which events should be recorded.

For example, administrators may want to monitor changes to account-related files.

Important files include:

```text
/etc/passwd
/etc/group
/etc/shadow
/etc/gshadow
```

### 10.1 Create an Audit Rule File

Create a persistent rules file:

```bash
sudo nano /etc/audit/rules.d/50-identity.rules
```

Add:

```text
-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/gshadow -p wa -k identity
```

Explanation:

| Option | Meaning |
|---|---|
| `-w` | Watch a file or path |
| `-p w` | Monitor write access |
| `-p a` | Monitor attribute changes |
| `-k identity` | Assign a search key to these events |

These are traditional audit watch-rule examples. Some newer audit configurations prefer syscall-based rules because watch rules are deprecated in newer audit tooling.

### 10.2 Load Persistent Audit Rules

On Ubuntu systems using `augenrules`:

```bash
sudo augenrules --load
```

### 10.3 Verify Rules

```bash
sudo auditctl -l
```

Look for the identity rules.

### 10.4 Search Identity Events

```bash
sudo ausearch -k identity -i
```

This searches for events associated with the `identity` key.

### Important

Audit rules can generate additional log entries.

Monitor audit log growth and configure suitable retention.

Do not change important account files just to test auditing on a production server.

---

## 11. Search and Report Audit Events

Linux provides commands for searching and summarizing audit records.

### 11.1 Search Audit Events

```bash
sudo ausearch -m USER_LOGIN
```

This searches audit records for the selected event type when such records are available.

### 11.2 Search Events for Today

```bash
sudo ausearch --start today
```

### 11.3 Search a Specific Key

```bash
sudo ausearch -k identity
```

### 11.4 Display Audit Reports

```bash
sudo aureport
```

### 11.5 Display Login Authentication Reports

```bash
sudo aureport -au
```

### 11.6 Display File Access Reports

```bash
sudo aureport -f
```

### 11.7 Generate a Summary Report

```bash
sudo aureport --summary
```

### Why auditd Is Useful

Suppose someone changes `/etc/passwd`.

An audit rule can record the event.

An administrator can search the associated audit key and review the available event details.

The audit log may help identify:

- Event time.
- User identity.
- Process information.
- The associated audit rule key.
- Other relevant event details.

Audit records are useful evidence, but they do not automatically explain the intention behind an action.

---

## 12. Monitor Important System Files

File integrity monitoring helps identify unexpected changes to important files.

Examples of important files include:

```text
/etc/passwd
/etc/shadow
/etc/group
/etc/sudoers
/etc/ssh/sshd_config
```

Monitoring these files helps detect unexpected configuration modifications.

### Check File Metadata

```bash
stat /etc/passwd
```

### Check Modification Time

```bash
ls -l /etc/passwd
```

### Compare File Checksums

```bash
sha256sum /etc/ssh/sshd_config
```

This calculates a SHA-256 checksum.

If the file changes, its checksum will normally change.

However, a checksum command by itself does not provide continuous monitoring.

It is useful when comparing a trusted baseline with a later state.

---

## 13. Use AIDE for File Integrity Monitoring

AIDE stands for Advanced Intrusion Detection Environment.

It is a host-based file integrity monitoring tool.

AIDE creates a baseline database of selected files and their attributes.

Later, it compares the current system state against that baseline.

It can help identify:

- Unexpected file modifications.
- New files.
- Deleted files.
- Permission changes.
- Ownership changes.
- Changes to file contents.

### 13.1 Install AIDE on Ubuntu

```bash
sudo apt update
sudo apt install aide
```

### 13.2 Understand AIDE Configuration

The main configuration file is commonly:

```text
/etc/aide/aide.conf
```

It defines which files and directories should be monitored and which attributes should be checked.

### 13.3 Initialize the AIDE Database

On Ubuntu installations that provide the `aideinit` helper:

```bash
sudo aideinit
```

This initializes the baseline database.

The exact database paths and activation procedure can vary by package version and distribution.

Read the command output and package documentation.

### 13.4 Check File Integrity

On systems configured with the standard AIDE database path:

```bash
sudo aide --check
```

This compares the current filesystem state with the configured baseline database.

### Important Security Practice

Create the original baseline on a trusted, properly configured system.

If an attacker has already modified the system before the baseline is created, those changes may become part of the trusted baseline.

After approved system changes, update the baseline through a controlled process.

Do not automatically accept every detected change.

Investigate unexpected modifications first.

---

## 14. Understand Fail2ban

Fail2ban is a tool that monitors logs and applies temporary bans to source addresses that match configured patterns.

It is commonly used to reduce repeated unauthorized login attempts.

Example:

A source address repeatedly attempts SSH authentication.

Fail2ban can detect the configured failure pattern and apply a temporary firewall ban.

### 14.1 Install Fail2ban on Ubuntu

```bash
sudo apt update
sudo apt install fail2ban
```

### 14.2 Check Service Status

```bash
sudo systemctl status fail2ban
```

### 14.3 Start and Enable the Service

```bash
sudo systemctl enable --now fail2ban
```

### 14.4 Check Fail2ban Status

```bash
sudo fail2ban-client status
```

### 14.5 Check SSH Jail Status

```bash
sudo fail2ban-client status sshd
```

The `sshd` jail must be enabled and correctly configured for this command to show its monitoring details.

### 14.6 Configure an SSH Jail

A common configuration location is:

```text
/etc/fail2ban/jail.local
```

Example:

```ini
[sshd]
enabled = true
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
```

Explanation:

| Setting | Meaning |
|---|---|
| `enabled` | Enables the SSH jail |
| `backend` | Uses the systemd journal |
| `maxretry` | Maximum failed attempts within the window |
| `findtime` | Time window for counting failures |
| `bantime` | Duration of the temporary ban |

This is an example policy, not a universal recommendation.

The correct settings depend on the environment.

Before enabling a ban policy on a remote server, ensure administrators have a recovery path and are not unintentionally locking themselves out.

### 14.7 Reload Fail2ban Configuration

After making an approved configuration change:

```bash
sudo fail2ban-client reload
```

### 14.8 Check Banned Addresses

```bash
sudo fail2ban-client status sshd
```

### Important

Fail2ban is not a replacement for:

- Strong authentication.
- SSH access restrictions.
- Security updates.
- Firewall configuration.
- Continuous security monitoring.

It helps reduce repeated attempts matching its configured filters.

---

## 15. Monitor Running Processes

Unexpected processes may indicate an application problem or suspicious activity.

### 15.1 List Running Processes

```bash
ps aux
```

### 15.2 Monitor Processes in Real Time

```bash
top
```

If installed:

```bash
htop
```

### 15.3 Display Process Tree

```bash
pstree -p
```

### 15.4 Check Processes Owned by a User

```bash
ps -u ubuntu
```

### 15.5 Identify a Process Using a Port

```bash
sudo ss -tulnp
```

### What Should You Investigate?

- Unknown processes.
- Unexpected processes running as root.
- Applications consuming unusual resources.
- Processes executing from unusual directories.
- Unexpected network connections.
- Services that were not part of the approved configuration.

Do not terminate an unfamiliar process immediately.

First identify its executable, parent process, owner, purpose, and service dependencies.

---

## 16. Monitor Network Connections

Network monitoring helps identify unexpected communication.

### 16.1 Display Listening Ports

```bash
sudo ss -tulnp
```

### 16.2 Display TCP Connections

```bash
ss -tnp
```

### 16.3 Display UDP Sockets

```bash
ss -unp
```

### 16.4 Display Routing Information

```bash
ip route
```

### 16.5 Display Network Interfaces

```bash
ip addr
```

### 16.6 Identify Processes Using Network Sockets

```bash
sudo lsof -i -P -n
```

The `lsof` command may need to be installed separately.

### What Should You Investigate?

- Unexpected listening ports.
- Connections to unknown external addresses.
- Applications listening on public interfaces unnecessarily.
- Unexpected outbound traffic.
- Processes associated with unusual ports.

An unfamiliar network connection is not automatically malicious.

Compare it with the server's expected application and infrastructure design.

---

## 17. Rootkit Detection Tools

A rootkit is a type of malicious software designed to hide its presence or maintain unauthorized access.

Rootkits may attempt to hide:

- Processes.
- Files.
- Network connections.
- System modifications.
- Malicious activities.

Some rootkits operate with high privileges and can manipulate what normal system tools report.

### Common Rootkit Detection Tools

| Tool | Purpose |
|---|---|
| rkhunter | Checks for indicators associated with rootkits and suspicious system changes |
| chkrootkit | Checks for known rootkit indicators |
| Lynis | Performs security configuration auditing |

### Important Limitations

Rootkit scanners can produce false positives.

They may also miss unknown or sophisticated threats.

A clean scan does not prove that a Linux server is uncompromised.

Use scanner results alongside:

- Log analysis.
- File integrity monitoring.
- Package verification.
- Network investigation.
- Incident response procedures.

For a suspected compromise, avoid relying only on tools running on the potentially compromised host. Their results may not be trustworthy.

---

## 18. Understand Intrusion Detection vs Intrusion Prevention

These concepts are closely related but have different purposes.

### IDS - Intrusion Detection System

An IDS monitors activity and generates alerts when suspicious behavior is detected.

Example:

A monitoring tool detects unusual network traffic and sends an alert.

### IPS - Intrusion Prevention System

An IPS can actively block or prevent activity identified by its detection rules.

Example:

A network prevention system detects matching malicious traffic and blocks it.

### Difference

| IDS | IPS |
|---|---|
| Detects suspicious activity | Detects and can prevent suspicious activity |
| Usually generates alerts | Can block traffic or actions |
| Helps security investigation | Helps stop selected threats |
| May operate passively | Typically operates inline or through prevention controls |

An IDS or IPS should be configured and tested carefully.

Incorrect rules can produce false positives or block legitimate traffic.

---

## 19. Centralized Security Monitoring

Monitoring each Linux server manually becomes difficult when infrastructure grows.

Centralized monitoring collects logs and security events from multiple systems.

Examples of platforms and technologies include:

| Tool | Purpose |
|---|---|
| Wazuh | Security monitoring, detection, and compliance capabilities |
| Elastic Stack | Centralized log collection and analysis |
| Splunk | Log analysis and security monitoring |
| Grafana Loki | Log aggregation and querying |
| Prometheus | Metrics monitoring and alerting |
| Suricata | Network threat detection |
| OSSEC | Host-based intrusion detection |

### Example: Centralized Monitoring Architecture

```text
Linux Server 1 -----+
                    |
Linux Server 2 -----+----> Log Collection ----> Central Monitoring
                    |                               |
Linux Server 3 -----+                               |
                                                    v
                                                 Alerts
                                                    |
                                                    v
                                             Security Team
```

### Why Centralized Monitoring Is Useful

It helps teams:

- Monitor multiple servers.
- Search logs in one location.
- Identify recurring security events.
- Create alerts.
- Investigate incidents.
- Track infrastructure activity.

For important environments, logs should be protected against unauthorized alteration and retained according to organizational policy.

---

## 20. Security Monitoring in DevOps

Security monitoring is important throughout the DevOps lifecycle.

### Linux Servers

Monitor:

- SSH login attempts.
- sudo activity.
- File changes.
- Running processes.
- Unexpected services.
- System logs.

### AWS EC2

Monitor:

- Instance access.
- Operating system logs.
- Network traffic.
- IAM-related activity.
- Security Group changes.
- Systems Manager activity.

AWS services such as CloudTrail, GuardDuty, and CloudWatch can help monitor different aspects of AWS infrastructure.

They serve different purposes and do not replace Linux host-level monitoring.

### Docker

Monitor:

- Container processes.
- Published ports.
- Container image vulnerabilities.
- Container logs.
- Unexpected container changes.
- Privileged container execution.

### Kubernetes

Monitor:

- API server audit events.
- RBAC changes.
- Pod and container activity.
- Workload security alerts.
- Network communication.
- Application logs.

### CI/CD Pipelines

Monitor:

- Pipeline execution.
- Credential usage.
- Deployment changes.
- Build failures.
- Dependency vulnerabilities.
- Unauthorized pipeline modifications.

Security monitoring should cover both infrastructure and application activity.

---

## 21. Common Security Monitoring Scenarios

### Scenario 1: Repeated Failed SSH Login Attempts

Observation:

```text
Failed password for invalid user
```

Possible investigation:

1. Review authentication logs.
2. Identify source addresses.
3. Check whether the targeted usernames are valid.
4. Review firewall rules.
5. Check Fail2ban status if installed.
6. Determine whether successful logins occurred from the same sources.

Useful command:

```bash
sudo grep -i "Failed password" /var/log/auth.log
```

### Scenario 2: Unexpected User Account

Observation:

A new user account appears unexpectedly.

Investigation:

```bash
getent passwd username
```

Check its groups:

```bash
id username
```

Check account details:

```bash
sudo chage -l username
```

Review relevant logs:

```bash
sudo journalctl --since "1 hour ago"
```

Determine whether the account creation was authorized.

### Scenario 3: Unexpected File Modification

Observation:

An important SSH configuration file has changed.

Investigation:

```bash
stat /etc/ssh/sshd_config
```

Check the file checksum:

```bash
sha256sum /etc/ssh/sshd_config
```

Review audit records if appropriate rules are configured:

```bash
sudo ausearch -k identity -i
```

Compare the current configuration with a trusted backup or approved baseline.

### Scenario 4: Unexpected Listening Port

Observation:

A new service is listening on a network port.

Investigation:

```bash
sudo ss -tulnp
```

Identify the process:

```bash
ps aux
```

Check its service:

```bash
systemctl status service-name
```

Determine whether the service is expected before taking action.

### Scenario 5: Unexpected High CPU Usage

Observation:

A Linux server shows unusually high CPU usage.

Investigation:

```bash
top
```

Check processes:

```bash
ps aux --sort=-%cpu | head
```

Review logs:

```bash
sudo journalctl -p warning --since "1 hour ago"
```

High CPU usage can have many causes, including legitimate workloads and application problems.

Do not assume malware without further evidence.

---

## 22. Basic Security Incident Response

When suspicious activity is detected, follow a structured process.

### Step 1: Identify

Determine what triggered the alert.

Examples:

- Unknown login.
- Unexpected process.
- Suspicious network connection.
- Unauthorized file change.

### Step 2: Collect Evidence

Collect relevant information:

- Timestamps.
- Usernames.
- Source IP addresses.
- Process information.
- Relevant log entries.
- File metadata.
- System configuration.

Do not unnecessarily modify or delete evidence.

### Step 3: Assess Impact

Determine:

- Which system is affected?
- Which accounts may be compromised?
- What services are affected?
- Is sensitive data exposed?
- Are other systems potentially affected?

### Step 4: Contain

Follow the organization's incident response process.

Depending on the situation, containment may involve:

- Restricting network access.
- Disabling compromised credentials.
- Isolating an affected machine.
- Blocking confirmed malicious activity.

Containment actions should be coordinated to avoid unnecessary service disruption.

### Step 5: Remediate

Address the confirmed cause.

Examples:

- Remove unauthorized access.
- Apply required security patches.
- Replace compromised credentials.
- Rebuild a compromised server from a trusted image when necessary.

### Step 6: Recover

Restore services using trusted configurations and verified backups.

### Step 7: Review

Document:

- What happened.
- How it was detected.
- What systems were affected.
- What actions were taken.
- What changes are needed to prevent recurrence.

---

## 23. Practical Lab: Inspect Linux Security Activity

This lab uses mostly read-only commands.

Some tools may not be installed on your Ubuntu machine.

### Step 1: Review Authentication Logs

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

### Step 2: Review Failed Login Attempts

```bash
sudo lastb
```

### Step 3: Review Recent Login History

```bash
last -n 10
```

### Step 4: Review sudo Activity

```bash
sudo journalctl _COMM=sudo --since "24 hours ago"
```

### Step 5: Check Running Processes

```bash
ps aux
```

### Step 6: Check Listening Ports

```bash
sudo ss -tulnp
```

### Step 7: Check Failed Services

```bash
systemctl --failed
```

### Step 8: Check auditd Status

```bash
sudo systemctl status auditd
```

### Step 9: Check Active Audit Rules

```bash
sudo auditctl -l
```

### Step 10: Check Fail2ban Status

```bash
sudo fail2ban-client status
```

### Step 11: Check File Metadata

```bash
stat /etc/passwd
```

### Step 12: Check the Firewall

```bash
sudo ufw status verbose
```

### Lab Questions

1. Are there failed SSH login attempts?
2. Which users have logged into the system recently?
3. Is there any unexpected sudo activity?
4. Which processes are currently running?
5. Which ports are listening?
6. Are any systemd services in a failed state?
7. Is auditd installed and running?
8. Are audit rules configured?
9. Is Fail2ban installed and active?
10. Are the firewall rules appropriate for the server?

Do not automatically terminate processes, delete accounts, or block IP addresses based only on these inspection results.

---

## 24. Best Practices for Security Auditing and Monitoring

Follow these practices:

- Review authentication logs regularly.
- Monitor successful and failed login attempts.
- Audit privileged account activity.
- Monitor important configuration files.
- Use auditd when detailed host auditing is required.
- Use file integrity monitoring for important system files.
- Consider Fail2ban for repeated authentication failures.
- Monitor listening ports and network connections.
- Use centralized logging for multiple servers.
- Protect logs from unauthorized modification.
- Configure appropriate log retention.
- Review security alerts instead of ignoring them.
- Investigate suspicious activity before taking action.
- Document security incidents and remediation steps.
- Test monitoring and alerting configurations regularly.

---

## 25. Interview Questions

**1. What is security auditing?**

Security auditing is the process of recording and reviewing activities to identify unauthorized or suspicious changes and access.

**2. What is security monitoring?**

Security monitoring is the continuous observation of system activity to identify possible security threats and operational problems.

**3. What is an IDS?**

An Intrusion Detection System monitors host or network activity for suspicious behavior and generates alerts.

**4. What is an IPS?**

An Intrusion Prevention System can detect and actively block selected suspicious activities.

**5. What is HIDS?**

A Host-Based Intrusion Detection System monitors activity on an individual computer or server.

**6. What is NIDS?**

A Network-Based Intrusion Detection System monitors network traffic for suspicious activity.

**7. What is auditd?**

auditd is the Linux Audit daemon that records security-related events according to configured rules.

**8. Where are auditd logs commonly stored?**

```text
/var/log/audit/audit.log
```

**9. What is AIDE?**

AIDE is a file integrity monitoring tool that compares the current filesystem state with a previously created baseline.

**10. What is Fail2ban?**

Fail2ban monitors configured log sources and can temporarily ban source addresses that match repeated failure patterns.

**11. What is a rootkit?**

A rootkit is malicious software designed to hide its presence or maintain unauthorized access to a system.

**12. What is file integrity monitoring?**

It detects changes to files by comparing their current properties or contents against a trusted baseline.

**13. Why is centralized logging important?**

It allows administrators to collect and investigate logs from multiple systems in one place.

**14. What is the difference between auditd and AIDE?**

auditd records selected system events. AIDE checks filesystem integrity against a baseline.

**15. Why should logs be protected?**

Logs may contain important evidence for security investigations. Unauthorized modification or deletion can affect incident analysis.

**16. Does a clean rootkit scan prove that a system is secure?**

No. Scanners have limitations and may not detect every threat.

**17. What should you do when suspicious activity is detected?**

Collect evidence, assess impact, follow the incident response process, contain the threat, remediate the cause, and document the incident.

---

## 26. Key Takeaways

- Security auditing records and reviews system activity.
- Security monitoring helps identify suspicious behavior.
- IDS detects suspicious activity.
- IPS can actively prevent selected threats.
- HIDS monitors individual hosts.
- NIDS monitors network traffic.
- Authentication logs help investigate login activity.
- journalctl helps inspect system and service logs.
- auditd records configured security events.
- AIDE helps detect unexpected file changes.
- Fail2ban can temporarily block repeated suspicious login sources.
- Process and network monitoring help identify unusual activity.
- Centralized monitoring is useful for large infrastructure environments.
- Security incidents require structured investigation and response.
