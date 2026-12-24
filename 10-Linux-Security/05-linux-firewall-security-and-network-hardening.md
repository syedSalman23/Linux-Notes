
# Linux Firewall Security and Network Hardening

## 1. Introduction

A firewall is a security mechanism that controls network traffic entering and leaving a system.

It applies rules to decide whether network connections should be:

- Allowed.
- Blocked.
- Rejected.

A firewall helps protect Linux servers from unauthorized network access.

### Example

Imagine an Ubuntu EC2 instance running a web application.

The application requires:

- SSH on port 22 for administration.
- HTTP on port 80 for web traffic.
- HTTPS on port 443 for secure web traffic.

A firewall can restrict access to only the required ports.

Unnecessary services and ports should not be exposed.

---

## 2. What Is Network Hardening?

Network hardening means reducing network security risks by applying secure configurations.

Common practices include:

- Exposing only required ports.
- Restricting SSH access.
- Blocking unnecessary network traffic.
- Removing unused network services.
- Using encrypted protocols.
- Monitoring network connections.
- Applying firewall rules.
- Restricting access to trusted networks.

Network hardening reduces the opportunities for unauthorized users to access a server.

---

## 3. Understanding Firewall Traffic

A firewall generally manages three traffic directions.

| Direction | Meaning | Example |
|---|---|---|
| Incoming | Traffic reaching the server | SSH connection to port 22 |
| Outgoing | Traffic leaving the server | Server accessing an external API |
| Forwarded | Traffic passing through the server | A Linux machine routing traffic between networks |

### Incoming Traffic

Example:

A developer connects to an Ubuntu server:

```bash
ssh ubuntu@192.168.1.100
```

The connection reaches the server on TCP port 22.

The firewall checks whether the connection is allowed.

### Outgoing Traffic

Example:

A Linux server downloads a package:

```bash
sudo apt update
```

The server communicates with package repositories.

The outgoing firewall policy determines whether that traffic is allowed.

### Forwarded Traffic

A Linux machine can forward network traffic between different interfaces or networks.

This is common in:

- Routers.
- Gateways.
- VPN servers.
- Container networking.
- Network appliances.

---

## 4. Stateful and Stateless Firewalls

### Stateful Firewall

A stateful firewall tracks connection state.

It understands whether a packet belongs to an existing connection.

Example:

1. A client initiates an allowed connection.
2. The server responds.
3. The firewall recognizes the response as part of the established connection.

Stateful firewalls are commonly used in Linux firewall configurations and cloud networking.

### Stateless Firewall

A stateless firewall evaluates packets individually against configured rules.

It does not maintain connection state in the same way.

For return traffic, administrators may need to configure separate rules.

### Difference

| Stateful | Stateless |
|---|---|
| Tracks connection state | Evaluates packets individually |
| Understands established connections | Does not track connections in the same way |
| Common in host and cloud firewalls | Common in some network ACL systems |

---

## 5. Understand Linux Firewall Tools

Linux provides different firewall management tools.

| Tool | Purpose |
|---|---|
| UFW | Simplified firewall management |
| iptables | Traditional interface for configuring Linux packet filtering |
| nftables | Modern Linux packet filtering framework |
| firewalld | Firewall management service used by some distributions |

### UFW

UFW stands for Uncomplicated Firewall.

It provides simple commands for managing firewall rules.

It is commonly used on Ubuntu.

### iptables

iptables is a command-line interface historically used to configure Linux packet filtering rules.

It manages rules through tables and chains.

### nftables

nftables is the modern Linux packet filtering framework.

It supports IPv4, IPv6, and other packet filtering operations through a unified framework.

### firewalld

firewalld provides dynamic firewall management.

It is commonly used on distributions such as Red Hat Enterprise Linux and Fedora.

For Ubuntu administration, UFW is a convenient starting point.

---

## 6. Check Firewall Status

Before making changes, inspect the existing firewall configuration.

### 6.1 Check UFW Status

```bash
sudo ufw status
```

Detailed output:

```bash
sudo ufw status verbose
```

Check numbered rules:

```bash
sudo ufw status numbered
```

Example output:

```text
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       192.168.1.10
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
```

This example allows:

- SSH from `192.168.1.10`.
- HTTP from any source.
- HTTPS from any source.

The actual rules depend on the server configuration.

### 6.2 Check Whether UFW Is Installed

```bash
command -v ufw
```

If UFW is not installed, the command may return no path.

Do not assume that every Linux distribution uses UFW.

---

## 7. Configure UFW on Ubuntu

### 7.1 Set Default Incoming Policy

```bash
sudo ufw default deny incoming
```

This blocks incoming connections unless an allow rule permits them.

### 7.2 Set Default Outgoing Policy

```bash
sudo ufw default allow outgoing
```

This permits outgoing traffic unless another rule blocks it.

These are common policies for general-purpose Ubuntu servers, but application and infrastructure requirements may differ.

### 7.3 Allow SSH

For the default SSH port:

```bash
sudo ufw allow 22/tcp
```

This allows incoming TCP traffic on port 22.

Alternatively:

```bash
sudo ufw allow OpenSSH
```

This uses the OpenSSH application profile when available.

### 7.4 Allow HTTP

```bash
sudo ufw allow 80/tcp
```

### 7.5 Allow HTTPS

```bash
sudo ufw allow 443/tcp
```

### 7.6 Deny a Port

Example:

```bash
sudo ufw deny 8080/tcp
```

This creates a rule denying incoming TCP traffic on port 8080.

Be careful: a deny rule can conflict with an existing allow rule. Review the complete ruleset and rule ordering.

### 7.7 Enable UFW

```bash
sudo ufw enable
```

This enables the firewall.

**Important remote-server warning:**

Before enabling UFW on an SSH-managed server:

1. Check existing firewall rules.
2. Confirm the SSH port.
3. Add an allow rule for your trusted SSH source.
4. Confirm the cloud firewall also permits SSH.
5. Keep the current SSH session open.
6. Enable UFW only after verifying the access rules.
7. Test a new SSH connection before closing the original session.

Enabling a firewall with incorrect rules can disconnect you from a remote server.

### 7.8 Check Firewall Status Again

```bash
sudo ufw status verbose
```

---

## 8. Restrict SSH Access to a Specific IP

Allowing SSH from every IP address may expose the service to unnecessary connection attempts.

A better approach is to allow only trusted administrator networks where practical.

Example:

```bash
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
```

Here:

| Component | Meaning |
|---|---|
| `allow` | Permit traffic |
| `from 203.0.113.10` | Trusted source IP |
| `to any` | Destination can be any local address |
| `port 22` | Destination port |
| `proto tcp` | TCP protocol |

`203.0.113.10` is an example documentation address. Replace it with your actual trusted source IP or network.

For a trusted subnet:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

This allows SSH from addresses in the specified subnet.

Check the rules:

```bash
sudo ufw status numbered
```

---

## 9. Allow Application-Specific Ports

Applications may require specific network ports.

Examples:

| Application | Common Port | Protocol |
|---|---:|---|
| SSH | 22 | TCP |
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| MySQL | 3306 | TCP |
| PostgreSQL | 5432 | TCP |
| Redis | 6379 | TCP |
| Node.js development server | 3000 | TCP |
| Common Spring Boot application | 8080 | TCP |

Example: allow an application on port 8080.

```bash
sudo ufw allow 8080/tcp
```

Do not automatically expose every application port to the internet.

For example:

- MySQL usually should accept connections only from authorized application systems.
- Redis should not be exposed publicly without a justified, secure architecture.
- Development ports should generally not be public production endpoints.

Restrict database traffic to trusted sources or private networks.

---

## 10. Delete UFW Rules

Firewall rules should be reviewed and removed when no longer required.

### 10.1 List Numbered Rules

```bash
sudo ufw status numbered
```

Example:

```text
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 8080/tcp                   ALLOW IN    Anywhere
```

### 10.2 Delete a Rule by Number

```bash
sudo ufw delete 3
```

This removes rule number 3 from the current numbered ruleset.

Always check the rules again before deleting because rule numbers can change after deletion.

### 10.3 Delete a Rule by Specification

```bash
sudo ufw delete allow 8080/tcp
```

This removes the matching allow rule.

### 10.4 Check the Updated Rules

```bash
sudo ufw status numbered
```

Do not delete SSH access rules on a remote server unless another verified access path is available.

---

## 11. UFW Application Profiles

UFW can use application profiles to simplify firewall configuration.

List available profiles:

```bash
sudo ufw app list
```

Example output may include:

```text
Available applications:
  OpenSSH
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
```

Display a profile's ports:

```bash
sudo ufw app info OpenSSH
```

Allow the OpenSSH profile:

```bash
sudo ufw allow OpenSSH
```

Allow Nginx HTTP:

```bash
sudo ufw allow 'Nginx HTTP'
```

Application profiles are useful because administrators do not need to remember every port used by a supported application profile.

Available profiles depend on installed packages.

---

## 12. Understand iptables

iptables is a command-line tool for managing Linux packet filtering rules.

It organizes rules into:

- Tables.
- Chains.
- Rules.

### 12.1 Common iptables Tables

| Table | Purpose |
|---|---|
| filter | Controls whether packets are allowed or blocked |
| nat | Handles network address translation |
| mangle | Modifies packet headers and related packet information |
| raw | Controls connection tracking behavior for selected packets |
| security | Supports security-related packet handling where available |

The most commonly discussed table is `filter`.

### 12.2 Common iptables Chains

| Chain | Purpose |
|---|---|
| INPUT | Packets destined for the local system |
| OUTPUT | Packets generated by the local system |
| FORWARD | Packets routed through the system |
| PREROUTING | Processes packets before routing decisions |
| POSTROUTING | Processes packets after routing decisions |

Some chains exist only in particular tables.

For example, INPUT, OUTPUT, and FORWARD belong to the filter table.

### 12.3 View iptables Rules

```bash
sudo iptables -L -n -v
```

Explanation:

| Option | Meaning |
|---|---|
| `-L` | List rules |
| `-n` | Display numeric addresses and ports |
| `-v` | Show detailed information |

List rules with line numbers:

```bash
sudo iptables -L INPUT -n --line-numbers
```

### 12.4 Check iptables Version

```bash
iptables --version
```

On many modern Ubuntu systems, iptables commands use the nftables compatibility backend.

This means that the `iptables` command may operate through nftables infrastructure.

### Important

Avoid managing the same firewall independently through multiple tools without understanding how they interact.

For example, do not assume that UFW, iptables, and nftables maintain separate unrelated rules.

---

## 13. Understand nftables

nftables is the modern Linux packet filtering framework.

It replaces many traditional iptables use cases with a more unified system.

### 13.1 Check nftables Version

```bash
nft --version
```

### 13.2 List nftables Rules

```bash
sudo nft list ruleset
```

This displays the current nftables ruleset.

### 13.3 Understand Basic nftables Structure

nftables uses:

- Tables.
- Chains.
- Rules.

A table groups firewall objects.

A chain processes packets at a particular point in the networking path.

Rules specify what actions should be performed when packets match certain conditions.

### Example: Inspect the Ruleset

```bash
sudo nft list tables
```

This lists configured nftables tables.

List chains:

```bash
sudo nft list chains
```

The output depends on the current configuration.

**Important:** Do not copy a firewall ruleset from an unrelated system and apply it directly.

An incorrect nftables ruleset can block SSH or disrupt application connectivity.

---

## 14. Understand Firewall Logging

Firewall logging helps administrators investigate blocked or suspicious traffic.

### Check UFW Logging Level

```bash
sudo ufw status verbose
```

### Enable UFW Logging

```bash
sudo ufw logging on
```

### Set Logging Level

```bash
sudo ufw logging medium
```

Available levels commonly include:

- off
- low
- medium
- high
- full

Higher logging levels can generate more log entries.

Avoid excessive logging because it can increase disk usage and make important events harder to identify.

### Review Firewall Logs

On systems that send UFW messages to the kernel log:

```bash
sudo journalctl -k
```

Search for UFW messages:

```bash
sudo journalctl -k | grep UFW
```

On systems that use `/var/log/ufw.log`:

```bash
sudo tail -f /var/log/ufw.log
```

Log locations depend on the logging configuration.

---

## 15. Linux Firewall and AWS Security Groups

When running Linux servers on AWS EC2, network security can be controlled at multiple levels.

### AWS Security Groups

Security Groups are virtual firewalls associated with AWS resources such as EC2 network interfaces.

They control allowed inbound and outbound traffic.

Important characteristics:

- They are stateful.
- They contain allow rules.
- They apply to associated network interfaces.
- They can reference other Security Groups as sources or destinations in supported configurations.

Example inbound rules:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Trusted administrator IP |
| HTTP | 80 | `0.0.0.0/0` |
| HTTPS | 443 | `0.0.0.0/0` |

### Linux Firewall

A Linux firewall such as UFW controls traffic at the operating system level.

It can provide another security layer.

### Example: EC2 Application Server

Suppose an EC2 instance runs:

- SSH on port 22.
- Nginx on port 80.
- HTTPS on port 443.
- A backend service on port 8080.

A possible architecture is:

1. Security Group allows SSH only from trusted administrator IPs.
2. Security Group allows HTTP and HTTPS from required clients.
3. Backend port 8080 is not publicly exposed.
4. Nginx communicates with the backend over the appropriate network interface.
5. Linux firewall rules restrict unnecessary connections.

Security Groups and Linux firewalls should be configured consistently.

A connection must pass every relevant network control.

---

## 16. Important: Docker and Linux Firewall Rules

Docker manages network interfaces and packet filtering rules to support container networking.

When a container publishes a port, for example:

```bash
docker run -d -p 8080:80 nginx
```

Docker makes the container service reachable through the published host port, subject to the host's network configuration.

### Important Security Concern

On some Docker configurations, published container ports can bypass or interact unexpectedly with UFW rules because Docker manages packet filtering rules directly.

Therefore, do not assume that a UFW deny rule alone protects every Docker-published port.

### Safer Approaches

- Publish only the ports required.
- Bind a port to localhost when external access is not required.
- Restrict external access using AWS Security Groups or equivalent network controls.
- Understand Docker's packet filtering behavior.
- Use the appropriate Docker firewall integration for your environment.

Example: bind the published port to localhost.

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
```

This binds the published port to the host's loopback interface rather than all host interfaces.

The service can be accessed locally through:

```text
http://127.0.0.1:8080
```

A reverse proxy on the same host can access it locally when configured appropriately.

### Important for Existing Systems

Do not change Docker firewall rules or restart Docker without understanding the impact on running containers and network connectivity.

---

## 17. Network Hardening Practices

### 17.1 Expose Only Required Ports

Check listening ports:

```bash
sudo ss -tulnp
```

Review whether every listening service needs network access.

### 17.2 Restrict Remote Administration

Allow SSH only from trusted networks where possible.

### 17.3 Use Encrypted Protocols

Prefer:

- HTTPS instead of HTTP for sensitive communication.
- SSH instead of Telnet.
- SFTP instead of unencrypted FTP.

### 17.4 Remove Unnecessary Services

List running services:

```bash
systemctl list-units --type=service --state=running
```

Investigate services that are not needed.

Do not stop or disable a service without checking its purpose and dependencies.

### 17.5 Monitor Network Connections

```bash
ss -tunap
```

This displays TCP and UDP sockets with process information where permissions allow.

### 17.6 Keep Systems Updated

On Ubuntu:

```bash
sudo apt update
```

This refreshes package metadata.

Review available upgrades:

```bash
apt list --upgradable
```

Apply updates according to the organization's change-management and maintenance procedures.

---

## 18. Troubleshooting Firewall Issues

### Problem 1: SSH Connection Timed Out

Possible causes:

- Firewall blocks the SSH port.
- AWS Security Group does not allow the source IP.
- Network ACL blocks traffic.
- Incorrect routing.
- SSH server is unavailable.

Useful checks on the server:

```bash
sudo ufw status numbered
```

```bash
sudo ss -tlnp | grep ssh
```

Check the AWS Security Group and network path separately.

### Problem 2: Application Port Is Not Reachable

Example:

An application is listening on port 8080, but clients cannot connect.

Check whether a process is listening:

```bash
sudo ss -tlnp | grep 8080
```

Check firewall rules:

```bash
sudo ufw status numbered
```

Check whether the application is listening on the expected interface.

For example:

- `127.0.0.1:8080` listens only on loopback.
- `0.0.0.0:8080` listens on all IPv4 interfaces.
- A specific private IP binds the service to that interface.

Also verify cloud firewall rules and application health.

### Problem 3: Outgoing Connections Fail

Possible causes:

- Outgoing firewall restrictions.
- DNS resolution failure.
- Routing problems.
- Proxy configuration.
- Remote server unavailable.

Useful checks:

```bash
sudo ufw status verbose
```

```bash
ip route
```

```bash
getent hosts example.com
```

```bash
curl -I https://example.com
```

Investigate each layer rather than assuming the firewall is the cause.

### Problem 4: Firewall Rules Conflict

Possible causes:

- Duplicate rules.
- Incorrect rule ordering.
- Rules managed by multiple tools.
- Docker-managed packet filtering.
- Different IPv4 and IPv6 configurations.

Useful checks:

```bash
sudo ufw status numbered
```

```bash
sudo iptables -L -n -v
```

```bash
sudo nft list ruleset
```

Collect the current rules before changing anything.

---

## 19. Practical Lab: Inspect UFW Safely

This lab uses read-only commands.

Do not enable, disable, or modify firewall rules during this exercise.

### Step 1: Check UFW Status

```bash
sudo ufw status verbose
```

### Step 2: List Numbered Rules

```bash
sudo ufw status numbered
```

### Step 3: Check Listening Ports

```bash
sudo ss -tulnp
```

### Step 4: Check iptables Rules

```bash
sudo iptables -L -n -v
```

### Step 5: Check nftables Rules

```bash
sudo nft list ruleset
```

### Step 6: Check Default Routes

```bash
ip route
```

### Step 7: Test DNS Resolution

```bash
getent hosts example.com
```

### Step 8: Check Application Connectivity

```bash
curl -I https://example.com
```

### Lab Questions

1. Is UFW active or inactive?
2. Which incoming ports are allowed?
3. Which services are listening for network connections?
4. Is the SSH service listening on port 22?
5. Does the system have iptables rules?
6. Does the system have an nftables ruleset?
7. What is the default network route?
8. Can the system resolve `example.com`?

---

## 20. Best Practices for Linux Firewall Security

Follow these practices:

- Use a default-deny incoming policy where appropriate.
- Allow only required network ports.
- Restrict SSH access to trusted sources.
- Avoid unnecessary public database access.
- Review firewall rules regularly.
- Monitor firewall logs.
- Understand IPv4 and IPv6 rules.
- Avoid managing firewall rules through multiple tools without understanding their interaction.
- Check the current rules before modifying them.
- Test remote access after firewall changes.
- Protect Docker-published ports.
- Use AWS Security Groups as an additional network security layer.
- Document important firewall rules.
- Keep firewall configurations consistent with application requirements.

---

## 21. Interview Questions

**1. What is a firewall?**

A firewall controls incoming, outgoing, and forwarded network traffic based on configured rules.

**2. What is UFW?**

UFW stands for Uncomplicated Firewall. It provides a simpler interface for managing firewall rules on Ubuntu and other supported systems.

**3. What is iptables?**

iptables is a command-line interface historically used to configure Linux packet filtering rules.

**4. What is nftables?**

nftables is a modern Linux packet filtering framework that provides a unified way to manage firewall rules.

**5. What is the difference between UFW and iptables?**

UFW provides a simplified management interface. iptables provides a lower-level interface for configuring packet filtering rules.

**6. What is the INPUT chain?**

The INPUT chain processes packets destined for the local system.

**7. What is the OUTPUT chain?**

The OUTPUT chain processes packets generated by the local system.

**8. What is the FORWARD chain?**

The FORWARD chain processes packets routed through the system.

**9. What is a stateful firewall?**

A stateful firewall tracks connection state and can identify packets belonging to established connections.

**10. How do you check UFW status?**

```bash
sudo ufw status verbose
```

**11. How do you allow SSH using UFW?**

```bash
sudo ufw allow 22/tcp
```

**12. Why should SSH access be restricted?**

It reduces unnecessary exposure of remote administration services.

**13. What is the purpose of AWS Security Groups?**

They control allowed inbound and outbound traffic associated with supported AWS resources.

**14. Why can Docker-published ports require special firewall attention?**

Docker manages network packet filtering, and published ports can interact with host firewall rules in ways that are not obvious.

**15. What is network hardening?**

Network hardening reduces network security risks by limiting unnecessary access, restricting ports, and applying secure configurations.

---

## 22. Key Takeaways

- Firewalls control network traffic.
- Incoming, outgoing, and forwarded traffic have different purposes.
- Stateful firewalls track connection state.
- UFW simplifies firewall management on Ubuntu.
- iptables is a traditional packet filtering interface.
- nftables is the modern Linux packet filtering framework.
- Firewall rules should allow only required traffic.
- SSH should be restricted to trusted sources where practical.
- AWS Security Groups provide network-level access control.
- Docker can manage firewall rules for container networking.
- Firewall changes should be tested carefully, especially on remote servers.
- Monitoring helps identify blocked and suspicious network activity.
