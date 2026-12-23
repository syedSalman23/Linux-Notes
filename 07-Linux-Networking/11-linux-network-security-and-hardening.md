
# Linux Network Security and Hardening

## 1. Introduction

Linux network security protects servers, applications, and network communication from unauthorized access and attacks.

Network hardening means reducing unnecessary access and improving the security of a Linux server.

As a DevOps Engineer, you should know how to:

- Secure SSH access.
- Configure firewall rules.
- Identify exposed ports.
- Protect network communication using TLS.
- Restrict access to services.
- Monitor network-related security events.
- Secure AWS network resources.

## 2. Important Network Security Principles

### 2.1 Principle of Least Privilege

Give users, applications, and services only the permissions they need.

Example:

If a web application needs HTTP and HTTPS access, do not expose unnecessary ports such as database or administrative ports to the public internet.

### 2.2 Minimize the Attack Surface

The attack surface is the set of points through which an unauthorized person could try to access a system.

You can reduce the attack surface by:

- Disabling services that are not required.
- Closing unused ports.
- Restricting SSH access.
- Keeping software updated.
- Using a firewall.
- Avoiding unnecessary public network exposure.

### 2.3 Defense in Depth

Do not depend on only one security control.

Use multiple layers:

1. AWS Security Groups.
2. Network ACLs where appropriate.
3. Linux firewall.
4. SSH authentication.
5. Application-level authentication.
6. Monitoring and logging.

If one layer fails, other layers can still provide protection.

## 3. Identify Exposed Ports and Services

Before changing firewall rules, understand what is listening on the server.

### 3.1 Check Listening Ports

```bash
sudo ss -tulnp
```

Explanation:

- `-t` - Show TCP sockets.
- `-u` - Show UDP sockets.
- `-l` - Show listening sockets.
- `-n` - Show numeric addresses and ports.
- `-p` - Show process information.

Example output:

```text
Netid  State   Local Address:Port
tcp    LISTEN  0.0.0.0:22
tcp    LISTEN  0.0.0.0:80
tcp    LISTEN  127.0.0.1:3306
```

Interpretation:

- Port `22` - Commonly used for SSH.
- Port `80` - Commonly used for HTTP.
- Port `3306` - Commonly used for MySQL.
- `0.0.0.0` - Listening on all IPv4 interfaces.
- `127.0.0.1` - Listening only on the local IPv4 loopback interface.

A service listening on `0.0.0.0` is not automatically reachable from the internet. Firewalls and network routing also determine accessibility.

### 3.2 Identify the Process Using a Port

```bash
sudo lsof -i :80
```

This identifies processes using port 80.

Another option:

```bash
sudo fuser -v 80/tcp
```

Use these commands to understand which application owns a listening port before changing its configuration.

## 4. Secure SSH Access

SSH provides encrypted remote access to Linux servers.

The default SSH port is usually `22`.

### 4.1 Use SSH Key Authentication

Generate an SSH key pair on your local machine:

```bash
ssh-keygen -t ed25519
```

This creates:

- Private key: `id_ed25519`
- Public key: `id_ed25519.pub`

The public key can be added to the server's `~/.ssh/authorized_keys` file.

Connect to the server:

```bash
ssh -i my-key.pem ubuntu@SERVER_PUBLIC_IP
```

Important:

- Never share your private key.
- Protect private key files.
- Do not upload private keys to GitHub.
- Use appropriate file permissions.

For example:

```bash
chmod 600 my-key.pem
```

### 4.2 Restrict SSH Access

On Ubuntu, the SSH server configuration is commonly stored at:

```bash
/etc/ssh/sshd_config
```

You can also have additional configuration files under:

```bash
/etc/ssh/sshd_config.d/
```

Check the effective configuration:

```bash
sudo sshd -T
```

Some settings that can improve SSH security include:

```text
PermitRootLogin no
PubkeyAuthentication yes
AllowUsers ubuntu
```

Explanation:

- `PermitRootLogin no` - Prevents direct SSH login as root.
- `PubkeyAuthentication yes` - Enables public-key authentication.
- `AllowUsers ubuntu` - Restricts SSH login to the specified user.

These are configuration examples, not instructions to apply blindly. Make sure the listed user exists and has the required access.

### 4.3 Test SSH Configuration

Before reloading or restarting SSH, validate the configuration:

```bash
sudo sshd -t
```

No output normally means the configuration passed the syntax check.

Check SSH service status:

```bash
sudo systemctl status ssh
```

### Important SSH Safety Warning

When hardening a remote server:

1. Keep your current SSH session open.
2. Make one configuration change at a time.
3. Check the configuration using `sshd -t`.
4. Open a second SSH session to verify access.
5. Only then consider removing older authentication methods.

Do not disable password authentication or root access until you have confirmed that another working administrative login is available.

Changing SSH configuration incorrectly can lock you out of a remote server.

## 5. Linux Firewall Security

A firewall controls network traffic entering, leaving, or passing through a system.

Common Linux firewall technologies include:

- UFW
- iptables
- nftables

UFW is a beginner-friendly firewall management tool commonly used on Ubuntu.

### 5.1 Check UFW Status

```bash
sudo ufw status verbose
```

### 5.2 Allow SSH

```bash
sudo ufw allow 22/tcp
```

This allows incoming TCP traffic on port 22.

For a remote server, verify that your SSH access is allowed before enabling or changing firewall rules.

### 5.3 Allow HTTP and HTTPS

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

These ports are commonly used for:

- HTTP - Port 80
- HTTPS - Port 443

### 5.4 Restrict SSH to a Specific IP

```bash
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
```

Replace `203.0.113.10` with the actual trusted source IP address.

This rule allows SSH connections from that source address.

Be careful when using this rule on a remote server. Your source IP may change.

### 5.5 Deny Unnecessary Access

Example:

```bash
sudo ufw deny 3306/tcp
```

This blocks incoming TCP traffic on port 3306 through UFW.

Important:

A firewall rule does not replace application-level authentication. Also, a local database may need to communicate with an application on the same server or through a private container network.

### 5.6 Default Firewall Policies

A common server policy is:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Meaning:

- Incoming connections are denied by default.
- Outgoing connections are allowed by default.

Before applying default-deny rules, identify every required inbound service and make sure remote administration will remain accessible.

### 5.7 Review Firewall Rules

```bash
sudo ufw status numbered
```

This displays rules with numbers.

To delete a specific rule:

```bash
sudo ufw delete RULE_NUMBER
```

Replace `RULE_NUMBER` with the actual rule number displayed by UFW.

Review the rule carefully before deleting it.

## 6. Secure Network Services

A Linux server may run several network services.

Examples:

- SSH
- Nginx
- Apache
- MySQL
- PostgreSQL
- Docker-related services

### 6.1 Identify Running Services

```bash
systemctl list-units --type=service --state=running
```

This lists currently running systemd services.

### 6.2 Check Whether a Service Is Listening

```bash
sudo ss -tulnp
```

Use this command to identify services accepting network connections.

### 6.3 Stop Unnecessary Services Carefully

For example:

```bash
sudo systemctl status SERVICE_NAME
```

Understand what the service does before stopping or disabling it.

Do not randomly stop services on a production server. Some services are dependencies of other applications or system components.

## 7. Secure Applications Using Network Binding

Applications can listen on different network interfaces.

### 7.1 Localhost Binding

Example:

```bash
127.0.0.1:8000
```

The application accepts connections through the local loopback interface.

It is generally not directly reachable through the server's external network interfaces.

### 7.2 All-Interface Binding

Example:

```bash
0.0.0.0:8000
```

The application listens on all available IPv4 interfaces.

This does not automatically make it publicly accessible. Firewall rules and network-level controls still apply.

### 7.3 DevOps Example

A common architecture:

```text
Internet
   |
   v
Nginx
Port 80 / 443
   |
   v
Application
Port 8000
   |
   v
Database
Port 3306
```

Recommended design:

- Allow public HTTP/HTTPS access to Nginx.
- Restrict application access to the required internal network.
- Allow database access only from approved application sources.
- Do not expose database ports publicly without a specific and justified requirement.

## 8. TLS and Encrypted Communication

TLS (Transport Layer Security) protects network communication.

HTTPS uses HTTP over TLS.

TLS helps provide:

- Encryption - Protects information while it travels across the network.
- Authentication - Helps verify the identity of the server.
- Integrity - Helps detect unauthorized changes to transmitted data.

### 8.1 Check HTTPS Connection

```bash
curl -I https://example.com
```

This sends an HTTP HEAD request and displays response headers.

### 8.2 Verify a TLS Certificate

```bash
openssl s_client -connect example.com:443 -servername example.com
```

This opens a TLS connection and displays certificate and handshake information.

Use `Ctrl + C` to exit.

### 8.3 Check Certificate Expiry

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -dates
```

This displays certificate validity dates when the certificate is successfully retrieved.

### 8.4 Avoid Disabling Certificate Verification

Avoid using this as a permanent solution:

```bash
curl -k https://example.com
```

The `-k` option disables certificate verification.

It may help isolate a certificate-related problem during controlled troubleshooting, but it removes an important security check.

The correct solution is to investigate the certificate, hostname, certificate chain, and trusted CA configuration.

## 9. Network Security in AWS

For an EC2 instance, network security should be configured at multiple layers.

### 9.1 Security Groups

Security Groups are stateful virtual firewalls associated with AWS resources such as EC2 instances.

Example inbound rules:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Trusted administrator IP |
| HTTP | 80 | 0.0.0.0/0, if public web access is required |
| HTTPS | 443 | 0.0.0.0/0, if public web access is required |

Avoid allowing SSH from `0.0.0.0/0` unless there is a specific, controlled requirement.

Prefer restricting administrative access to trusted IP addresses or using AWS Systems Manager Session Manager where appropriate.

### 9.2 Network ACLs

Network ACLs are associated with VPC subnets.

Important differences:

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Resource/network interface | Subnet |
| Stateful | Yes | No |
| Rules | Allow rules | Allow and deny rules |
| Return traffic | Automatically allowed for tracked connections | Must be allowed by rules |

### 9.3 Use Private Subnets

A private subnet is commonly used for resources that should not accept direct inbound connections from the public internet.

Example architecture:

```text
Internet
   |
   v
Internet Gateway
   |
   v
Public Subnet
   |
   v
Application Load Balancer
   |
   v
Private Subnet
   |
   v
Application EC2
   |
   v
Database Subnet
   |
   v
RDS Database
```

A private subnet alone is not a complete security control. Route tables, Security Groups, Network ACLs, and other access mechanisms must also be configured correctly.

### 9.4 Avoid Public Database Exposure

Databases such as MySQL and PostgreSQL should normally be placed in private network locations.

Restrict database access to approved application resources.

For example:

```text
Application Security Group
          |
          | Allowed database connection
          v
Database Security Group
```

Avoid opening database ports to the entire internet.

### 9.5 AWS Systems Manager Session Manager

Systems Manager Session Manager can provide managed access to EC2 instances without requiring inbound SSH access.

It can help reduce the need to expose port 22 publicly.

It requires appropriate IAM permissions, instance configuration, and connectivity to the Systems Manager service.

## 10. Network Security Monitoring and Logs

Monitoring helps identify suspicious or unexpected network activity.

### 10.1 Check Authentication Logs

On Ubuntu:

```bash
sudo tail -f /var/log/auth.log
```

This displays new authentication log entries as they are written.

It can help investigate SSH authentication activity.

### 10.2 Check SSH Service Logs

```bash
sudo journalctl -u ssh
```

Display recent logs:

```bash
sudo journalctl -u ssh -n 50
```

### 10.3 Check Login History

```bash
last
```

Displays recorded login sessions.

To inspect recorded failed login attempts:

```bash
sudo lastb
```

The availability of these records depends on system logging and configuration.

### 10.4 Review Firewall Logs

```bash
sudo journalctl -k
```

This displays kernel journal messages.

For UFW-related logs, you can also inspect:

```bash
sudo grep -i ufw /var/log/ufw.log
```

The UFW log file may not exist or may not contain entries if firewall logging is not enabled or configured.

### 10.5 Check Current Network Connections

```bash
sudo ss -tunap
```

This displays TCP and UDP sockets, including process information where available.

Investigate unexpected listening ports and connections before taking action.

## 11. Network Security Scanning

Network scanning can help identify exposed services.

### 11.1 Check Whether Nmap Is Installed

```bash
nmap --version
```

### 11.2 Scan Your Own Server

Example:

```bash
nmap -sT -p 22,80,443 SERVER_IP
```

This checks the specified TCP ports on the target.

Only scan systems and networks for which you have explicit authorization.

Important:

- A port scan shows what is reachable from the scanning location.
- A closed port is different from a filtered port.
- Results may differ depending on firewall rules and network location.
- A scan does not prove that an application is secure.

## 12. Fail2ban

Fail2ban is a security tool that monitors log files and can temporarily block IP addresses after repeated suspicious authentication attempts.

It is commonly used to help protect services such as SSH.

Install on Ubuntu:

```bash
sudo apt update
sudo apt install fail2ban
```

Check service status:

```bash
sudo systemctl status fail2ban
```

Check SSH jail status, when configured:

```bash
sudo fail2ban-client status sshd
```

Important:

- Confirm that the SSH jail is enabled and configured.
- Make sure legitimate administrators are not accidentally blocked.
- Fail2ban does not replace SSH key authentication, firewall rules, or other security controls.

## 13. Linux Network Security Troubleshooting

### Scenario 1: Unexpected Port Is Open

Check listening ports:

```bash
sudo ss -tulnp
```

Identify the process:

```bash
sudo lsof -i :PORT
```

Replace `PORT` with the actual port number.

Investigate the service before changing firewall or application configuration.

### Scenario 2: SSH Access Is Not Working

Check SSH status:

```bash
sudo systemctl status ssh
```

Validate SSH configuration:

```bash
sudo sshd -t
```

Check whether SSH is listening:

```bash
sudo ss -tulnp | grep ':22'
```

Review authentication logs:

```bash
sudo tail -n 50 /var/log/auth.log
```

Also inspect:

- AWS Security Group inbound rules.
- Network ACL rules.
- UFW or other host firewall rules.
- SSH username and authentication method.
- Route and network connectivity.

Do not disable security controls just to make the connection work.

### Scenario 3: Application Is Accessible Publicly but Should Be Private

Check its listening address:

```bash
sudo ss -tulnp
```

Inspect:

- Application bind address.
- Host firewall rules.
- AWS Security Group rules.
- Load balancer configuration.
- VPC routing.

Configure the application to listen only on the required interface and restrict network access at the appropriate layers.

### Scenario 4: TLS Certificate Verification Fails

Test the HTTPS connection:

```bash
curl -v https://example.com
```

Inspect the certificate:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Possible areas to investigate:

- Certificate expiration.
- Incorrect hostname.
- Missing intermediate certificate.
- Untrusted certificate authority.
- Incorrect system time.
- Application or proxy TLS configuration.

Do not permanently disable certificate verification to hide the problem.

## 14. Linux Network Security Hardening Checklist

Use this checklist when preparing a Linux server for production.

### SSH Security

- [ ] Use SSH key authentication where appropriate.
- [ ] Protect private SSH keys.
- [ ] Restrict SSH access to trusted users.
- [ ] Disable direct root SSH login where appropriate.
- [ ] Validate SSH configuration before applying changes.
- [ ] Test a second administrative session before closing the existing one.

### Firewall Security

- [ ] Identify required network ports.
- [ ] Block unnecessary incoming traffic.
- [ ] Restrict administrative access by source IP where possible.
- [ ] Review IPv4 and IPv6 firewall rules.
- [ ] Avoid exposing database ports publicly.

### Service Security

- [ ] Identify listening ports.
- [ ] Investigate unnecessary network services.
- [ ] Restrict application interfaces.
- [ ] Keep applications and packages updated.

### AWS Security

- [ ] Review Security Group inbound rules.
- [ ] Review Network ACL rules when used.
- [ ] Place internal applications in private subnets where appropriate.
- [ ] Keep databases private.
- [ ] Consider Systems Manager Session Manager for administrative access.

### Monitoring

- [ ] Review SSH authentication logs.
- [ ] Monitor unexpected listening ports.
- [ ] Monitor firewall events.
- [ ] Monitor network connections.
- [ ] Configure appropriate log retention and alerting.

## 15. Practical Exercises

### Exercise 1: Identify Listening Ports

Run:

```bash
sudo ss -tulnp
```

Tasks:

1. Identify all listening TCP ports.
2. Identify all listening UDP ports.
3. Find the process using port 22, if SSH is running.
4. Identify services listening on `127.0.0.1`.
5. Identify services listening on `0.0.0.0`.

### Exercise 2: Inspect Firewall Rules

Run:

```bash
sudo ufw status verbose
```

Tasks:

1. Check whether UFW is active.
2. Identify allowed ports.
3. Identify restricted ports.
4. Understand whether SSH access is permitted.

Do not change firewall rules on a remote server without a safe access plan.

### Exercise 3: Inspect SSH Configuration

Run:

```bash
sudo sshd -T
```

Tasks:

1. Find the root login setting.
2. Check whether public-key authentication is enabled.
3. Identify the password authentication setting.
4. Understand how SSH access is configured.

### Exercise 4: Inspect HTTPS

Run:

```bash
curl -I https://example.com
```

Then:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Tasks:

1. Check the HTTP response status.
2. Inspect the TLS certificate.
3. Identify the certificate validity dates.
4. Understand why certificate verification is important.

### Exercise 5: Inspect Authentication Logs

Run:

```bash
sudo tail -n 50 /var/log/auth.log
```

Tasks:

1. Find successful SSH authentication events.
2. Look for failed authentication attempts.
3. Identify timestamps and usernames.
4. Understand how authentication logs support troubleshooting.

## 16. Interview Questions and Answers

### Q1. What is Linux network hardening?

Linux network hardening means improving server security by reducing unnecessary network exposure, restricting access, securing services, and monitoring activity.

### Q2. What is the principle of least privilege?

It means giving each user, application, and service only the access required to perform its task.

### Q3. What is the purpose of a firewall?

A firewall controls incoming and outgoing network traffic based on configured rules.

### Q4. What is the difference between UFW and iptables?

UFW provides a simpler interface for managing firewall rules. iptables is a lower-level firewall management interface. Modern Linux systems may use nftables as the underlying packet-filtering framework.

### Q5. Why should SSH access be restricted?

SSH provides remote administrative access. Restricting it reduces the number of systems and users that can attempt to access the server.

### Q6. Why should we avoid exposing database ports publicly?

Public database exposure increases the number of possible sources that can attempt to access the database. Database access should normally be restricted to approved application systems.

### Q7. What is TLS?

TLS is a security protocol that protects communication through encryption, authentication, and integrity checks.

### Q8. What is the difference between a Security Group and a Network ACL?

A Security Group is a stateful firewall associated with a resource's network interface. A Network ACL is a stateless firewall associated with a subnet.

### Q9. Why is `0.0.0.0` important?

For a listening socket, `0.0.0.0` generally means the application listens on all IPv4 interfaces. It does not automatically mean the application is publicly reachable.

### Q10. How do you identify open listening ports in Linux?

Use:

```bash
sudo ss -tulnp
```

### Q11. What is Fail2ban?

Fail2ban monitors configured logs and can temporarily block IP addresses after repeated suspicious activity.

### Q12. How do you troubleshoot SSH authentication failures?

Check SSH service status, validate configuration, inspect listening ports, review authentication logs, and verify firewall and AWS network rules.

## 17. Important Commands Reference

| Command | Purpose |
|---|---|
| `ss -tulnp` | Identify listening TCP and UDP ports |
| `lsof -i :PORT` | Identify processes using a port |
| `fuser -v PORT/tcp` | Identify processes using a TCP port |
| `ufw status verbose` | Check UFW status and rules |
| `ufw allow 22/tcp` | Allow incoming SSH traffic |
| `sshd -t` | Validate SSH server configuration |
| `sshd -T` | Display effective SSH server settings |
| `systemctl status ssh` | Check SSH service status |
| `journalctl -u ssh` | View SSH service logs |
| `tail -f /var/log/auth.log` | Monitor authentication logs |
| `last` | Review recorded login sessions |
| `curl -I URL` | Check HTTP response headers |
| `openssl s_client` | Inspect a TLS connection |
| `nmap -sT` | Perform a TCP connect scan |

## 18. Key Takeaways

- Network hardening reduces unnecessary network exposure.
- Use the principle of least privilege.
- Identify listening ports before changing firewall rules.
- Protect SSH access and private keys.
- Keep database services private whenever possible.
- Use TLS to protect network communication.
- Apply security controls at both Linux and cloud-network levels.
- Monitor logs and investigate unexpected activity.
- Test configuration changes carefully to avoid losing remote access.
- Never assume that an open listening port is automatically publicly accessible.

---

**Next Topic:** Linux Logging and Troubleshooting
