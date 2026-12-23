
# Linux Firewall Management Using UFW and iptables

## 1. What Is a Firewall?

A firewall is a security mechanism that controls incoming and outgoing network traffic based on configured rules.

It helps protect servers by allowing or blocking network connections.

Example:

A Linux server runs:
- SSH on port 22.
- HTTP on port 80.
- HTTPS on port 443.
- MySQL on port 3306.

You want remote users to access the website but do not want MySQL directly accessible from the internet.

A firewall can control which connections are permitted.

```text
             Internet
                 |
                 v
            Linux Server
                 |
              Firewall
                 |
       +---------+---------+
       |         |         |
       v         v         v
    SSH 22    HTTP 80   HTTPS 443
       |         |         |
       v         v         v
     Allowed   Allowed   Allowed

        MySQL 3306
             |
             v
           Blocked
```

This is an illustrative firewall policy.

As a DevOps engineer, firewall knowledge is important for:

- Securing Linux servers.
- Controlling SSH access.
- Protecting databases.
- Managing application ports.
- Troubleshooting connection failures.
- Configuring AWS EC2 security.
- Managing Docker and Kubernetes networking.

---

## 2. What Does a Firewall Do?

A firewall examines network traffic and applies configured rules.

Common firewall actions include:

| Action | Purpose |
|---|---|
| ACCEPT / ALLOW | Permit traffic |
| DROP / DENY | Silently discard traffic |
| REJECT | Refuse traffic, usually with a response |
| LOG | Record matching traffic |

### Incoming traffic

Incoming traffic means traffic arriving at your server.

Example:

A user connects to an application running on port 8080.

```text
User
  |
  v
Server IP:8080
  |
  v
Firewall
  |
  v
Allow or Block
  |
  v
Application
```

### Outgoing traffic

Outgoing traffic means traffic leaving your server.

Example:

An application connects to a remote MySQL database.

```text
Application Server
       |
       v
Outgoing Traffic
       |
       v
Firewall
       |
       v
Database Server
```

A firewall can have separate policies for incoming, outgoing, and forwarded traffic.

---

## 3. What Is Host-Based Firewall Management?

A host-based firewall runs on an individual server.

Examples:
- UFW
- iptables
- nftables
- firewalld

These tools control network traffic at the operating-system level.

Example:

An Ubuntu EC2 instance can use UFW to control which ports are accessible through its network interfaces.

Important:

A host-based firewall is different from an AWS security group.

Both can control network traffic, and both need to be configured correctly.

---

## 4. What Is UFW?

UFW stands for Uncomplicated Firewall.

It is a user-friendly command-line firewall management tool commonly used on Ubuntu.

UFW makes it easier to configure firewall rules without writing complex low-level firewall commands.

Common tasks include:

- Allowing ports.
- Blocking ports.
- Allowing traffic from specific IP addresses.
- Configuring incoming and outgoing policies.
- Checking firewall status.
- Removing firewall rules.

### Check whether UFW is installed

```bash
which ufw
```

### Check UFW status

```bash
sudo ufw status
```

Display detailed status:

```bash
sudo ufw status verbose
```

Display numbered rules:

```bash
sudo ufw status numbered
```

### Install UFW on Ubuntu

If it is not installed:

```bash
sudo apt update
sudo apt install ufw
```

Important:

Before enabling a firewall on a remote server, make sure the SSH connection is explicitly allowed. Otherwise, you may lose remote access.

---

## 5. Understand UFW Firewall Status

Run:

```bash
sudo ufw status verbose
```

Possible output:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
```

Explanation:

| Setting | Meaning |
|---|---|
| Status: active | UFW is enabled |
| Logging: on | Firewall logging is enabled |
| deny (incoming) | Incoming traffic is denied by default |
| allow (outgoing) | Outgoing traffic is allowed by default |
| disabled (routed) | Routed traffic is not enabled by default |

A firewall can have custom rules that permit selected traffic even when the default incoming policy is deny.

---

## 6. What Is a Default Firewall Policy?

A default policy determines what happens to traffic that does not match a more specific firewall rule.

Common policies:

- Allow incoming.
- Deny incoming.
- Reject incoming.
- Allow outgoing.
- Deny outgoing.

For a typical Ubuntu server, a common starting policy is:

```bash
sudo ufw default deny incoming
```

Allow outgoing traffic:

```bash
sudo ufw default allow outgoing
```

Explanation:

- Incoming connections are denied unless explicitly allowed.
- Outgoing connections are allowed unless explicitly denied.

Important:

These policy changes should be planned alongside the required application and administration rules.

Do not apply a deny policy to a remote server without first ensuring that SSH and other required access are permitted.

---

## 7. Allow SSH Through UFW

SSH commonly uses TCP port 22.

Before enabling UFW on a remote server, allow SSH.

### Allow SSH using the service profile

```bash
sudo ufw allow OpenSSH
```

### Allow SSH using the port

```bash
sudo ufw allow 22/tcp
```

Both commands allow SSH traffic when the service uses TCP port 22.

If SSH is configured on a custom port, allow the actual port instead.

Example:

```bash
sudo ufw allow 2222/tcp
```

Verify the rules:

```bash
sudo ufw status numbered
```

Important:

Do not assume SSH always uses port 22. Check the actual SSH configuration and current connection before changing firewall rules.

---

## 8. Enable UFW

After configuring the required firewall rules, UFW can be enabled.

```bash
sudo ufw enable
```

The command may ask for confirmation because enabling the firewall can interrupt existing network connections.

On a remote server, allow the actual SSH port first and maintain an alternative recovery method.

Check the status:

```bash
sudo ufw status verbose
```

To disable UFW:

```bash
sudo ufw disable
```

Important:

Disabling UFW removes its firewall filtering and can expose services that were previously protected.

Do not disable it as a routine troubleshooting shortcut on production systems.

---

## 9. Allow HTTP and HTTPS Traffic

Common web application ports:

| Service | Port | Protocol |
|---|---|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |

### Allow HTTP

```bash
sudo ufw allow 80/tcp
```

### Allow HTTPS

```bash
sudo ufw allow 443/tcp
```

### Allow both ports

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

### Verify

```bash
sudo ufw status numbered
```

These rules allow the specified traffic at the host firewall level.

Other network security controls may still block access.

---

## 10. Allow a Specific Application Port

Suppose your application runs on port 8080.

Allow TCP port 8080:

```bash
sudo ufw allow 8080/tcp
```

Check the rule:

```bash
sudo ufw status
```

To allow another application port, use its actual configured port.

Example:

```bash
sudo ufw allow 3000/tcp
```

Important:

Only expose application ports that need external access.

Applications that should only be accessed through a reverse proxy may not need their internal application ports exposed to the internet.

---

## 11. Deny a Specific Port

Suppose you want to block incoming connections to port 3306.

You can add:

```bash
sudo ufw deny 3306/tcp
```

This creates a deny rule for that TCP port.

Verify:

```bash
sudo ufw status numbered
```

Important:

- MySQL port 3306 should generally not be exposed publicly without a strong, justified security design.
- Prefer restricting database access to trusted application servers or private networks.
- A deny rule can override an allow rule depending on rule ordering and how the firewall processes rules.

For complex rule sets, inspect the full numbered status and actual firewall configuration.

---

## 12. Allow Traffic From a Specific IP Address

Sometimes only a particular source IP should be allowed to connect to a service.

Example:

Allow SSH from a trusted address:

```bash
sudo ufw allow from 203.0.113.10 to any port 22 proto tcp
```

The IP address is reserved for documentation and must be replaced with the actual trusted address.

### Allow a specific subnet

```bash
sudo ufw allow from 10.0.0.0/16 to any port 3306 proto tcp
```

This permits TCP connections from that source subnet to the local port 3306.

### Allow all traffic from a specific source IP

```bash
sudo ufw allow from 192.168.1.100
```

This permits traffic from the specified source address under the applicable UFW rules.

Use narrow rules whenever possible.

Do not allow broad network ranges unless they are required and trusted.

---

## 13. Delete UFW Rules

Sometimes a firewall rule is no longer required.

### Display numbered rules

```bash
sudo ufw status numbered
```

Example:

```text
[ 1] 22/tcp    ALLOW IN    Anywhere
[ 2] 80/tcp    ALLOW IN    Anywhere
[ 3] 8080/tcp  ALLOW IN    Anywhere
```

### Delete a rule by number

```bash
sudo ufw delete 3
```

This removes rule number 3 from the current numbered list.

Always check the rule numbering again before deleting multiple rules because the numbers may change after deletion.

### Delete a rule by specification

```bash
sudo ufw delete allow 8080/tcp
```

Verify:

```bash
sudo ufw status numbered
```

Important:

Do not remove the SSH rule that protects your current remote access session.

---

## 14. Allow Application Profiles Using UFW

UFW supports application profiles.

These profiles define firewall rules for common applications.

Display available profiles:

```bash
sudo ufw app list
```

Example output:

```text
Available applications:
  OpenSSH
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
```

The available profiles depend on installed packages and local configuration.

### Display an application's firewall information

```bash
sudo ufw app info Nginx Full
```

### Allow the Nginx Full profile

```bash
sudo ufw allow 'Nginx Full'
```

This normally allows HTTP and HTTPS traffic according to the profile.

Verify:

```bash
sudo ufw status
```

Application profiles are useful because they provide named rules instead of requiring you to remember individual ports.

---

## 15. UFW Logging

Firewall logs help investigate allowed or blocked network traffic.

Enable UFW logging:

```bash
sudo ufw logging on
```

Set a logging level:

```bash
sudo ufw logging low
```

Other supported levels include:

- off
- low
- medium
- high
- full

Check firewall status:

```bash
sudo ufw status verbose
```

### View kernel firewall messages

On systems that record these messages in the system journal:

```bash
sudo journalctl -k
```

Filter for common UFW log prefixes:

```bash
sudo journalctl -k | grep UFW
```

Depending on the Ubuntu logging configuration, messages may also be available through system log files.

Check:

```bash
sudo grep UFW /var/log/ufw.log
```

The log file may not exist or may not receive messages on every system.

Important:

High-volume firewall logging can consume storage. Use appropriate logging levels and retention settings.

---

## 16. What Is iptables?

iptables is a Linux command-line utility used to manage packet-filtering rules.

It allows administrators to configure firewall rules for:

- Incoming traffic.
- Outgoing traffic.
- Forwarded traffic.
- Network address translation (NAT).

iptables gives administrators more detailed control than a basic UFW configuration.

It is commonly encountered in:
- Linux server administration.
- Docker networking.
- Kubernetes networking implementations.
- Advanced firewall troubleshooting.

Important:

Modern Linux systems commonly use the nftables framework.

On many systems, the `iptables` command operates through an nftables compatibility backend. Other systems may use the legacy backend.

Check the installed version:

```bash
sudo iptables --version
```

You may see output mentioning `nf_tables` or `legacy`.

Do not mix multiple firewall management methods without understanding which framework controls the active rules.

---

## 17. Understand iptables Tables and Chains

iptables organizes firewall rules into tables and chains.

### Common tables

| Table | Purpose |
|---|---|
| filter | Filters packets |
| nat | Performs network address translation |
| mangle | Modifies packet-related information |
| raw | Controls connection tracking behaviour for selected traffic |

### Common chains

| Chain | Purpose |
|---|---|
| INPUT | Traffic destined for the local system |
| OUTPUT | Traffic generated by the local system |
| FORWARD | Traffic routed through the system |
| PREROUTING | Rules applied before routing decisions |
| POSTROUTING | Rules applied after routing decisions |

The filter table commonly contains:

```text
INPUT
OUTPUT
FORWARD
```

Simple architecture:

```text
              Incoming Packet
                     |
                     v
                   INPUT
                     |
              Local Application
```

For outgoing traffic:

```text
             Local Application
                     |
                     v
                   OUTPUT
                     |
                     v
              Outgoing Packet
```

For forwarded traffic:

```text
        Incoming Network Interface
                     |
                     v
                  FORWARD
                     |
                     v
        Outgoing Network Interface
```

---

## 18. Check Existing iptables Rules

Before changing firewall rules, inspect the existing configuration.

### Display all filter rules

```bash
sudo iptables -L
```

### Display numeric addresses and ports

```bash
sudo iptables -L -n
```

### Display rules with counters

```bash
sudo iptables -L -n -v
```

### Display line numbers

```bash
sudo iptables -L -n -v --line-numbers
```

### Display rules in command format

```bash
sudo iptables -S
```

### Inspect NAT rules

```bash
sudo iptables -t nat -L -n -v
```

### Inspect IPv6 firewall rules

```bash
sudo ip6tables -L -n -v
```

Important:

IPv4 and IPv6 firewall rules are separate when using iptables and ip6tables.

Inspect both where IPv6 is enabled.

---

## 19. Understand Common iptables Options

| Option | Purpose |
|---|---|
| `-A` | Append a rule |
| `-I` | Insert a rule |
| `-D` | Delete a rule |
| `-L` | List rules |
| `-F` | Flush rules |
| `-P` | Set default chain policy |
| `-p` | Specify protocol |
| `--dport` | Match destination port |
| `-s` | Match source IP or network |
| `-d` | Match destination IP or network |
| `-i` | Match incoming interface |
| `-o` | Match outgoing interface |
| `-j` | Specify the rule action |

Common actions include:

- ACCEPT
- DROP
- REJECT
- LOG

Example:

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
```

Explanation:

- `-A INPUT`: Append a rule to the INPUT chain.
- `-p tcp`: Match TCP traffic.
- `--dport 80`: Match destination port 80.
- `-j ACCEPT`: Allow matching traffic.

This is a runtime rule change. It does not automatically make the rule persistent after reboot.

---

## 20. Allow SSH Using iptables

SSH commonly uses TCP port 22.

Example command:

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

This appends a rule to allow incoming TCP traffic to port 22.

Check the rule:

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

Important:

iptables rules are evaluated in order.

If an earlier rule blocks the traffic, adding an allow rule at the end may not help.

Before modifying a remote firewall, inspect existing rules and make sure your SSH access is protected.

---

## 21. Allow HTTP and HTTPS Using iptables

### Allow HTTP

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
```

### Allow HTTPS

```bash
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

Check the rules:

```bash
sudo iptables -L INPUT -n -v
```

These rules permit matching IPv4 traffic if no earlier rule blocks it.

You must also consider IPv6 rules when the service is reachable over IPv6.

---

## 22. Allow Traffic From a Specific IP Using iptables

Example:

Allow SSH from a trusted source IP:

```bash
sudo iptables -A INPUT -p tcp -s 203.0.113.10 --dport 22 -j ACCEPT
```

Replace the documentation-only IP address with the actual trusted source.

Allow MySQL traffic from an application subnet:

```bash
sudo iptables -A INPUT -p tcp -s 10.0.0.0/16 --dport 3306 -j ACCEPT
```

This allows matching TCP traffic from the specified source subnet.

The database service must also be listening on an appropriate address.

Firewall permission alone does not start or configure MySQL.

---

## 23. Understand Established Connections

iptables can use connection tracking to match packets belonging to established or related connections.

Example:

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

Explanation:

- `-m conntrack`: Uses connection tracking.
- `--ctstate ESTABLISHED,RELATED`: Matches established or related traffic.
- `-j ACCEPT`: Allows matching packets.

This is commonly part of a stateful firewall policy.

A complete policy must also handle new connections, loopback traffic, required services, and other necessary traffic.

Do not copy isolated rules into a production firewall without considering the complete rule ordering and policy.

---

## 24. Understand iptables Default Policies

iptables supports default policies for built-in chains.

Example:

```bash
sudo iptables -P INPUT DROP
```

This sets the default INPUT policy to DROP.

Other examples:

```bash
sudo iptables -P OUTPUT ACCEPT
sudo iptables -P FORWARD DROP
```

Important:

Setting INPUT to DROP without correctly allowing SSH and other required traffic can immediately interrupt remote access.

Before changing a default policy:

1. Inspect the complete existing ruleset.
2. Allow loopback traffic where required.
3. Allow established and related traffic.
4. Explicitly allow required new connections.
5. Confirm SSH access.
6. Use an out-of-band recovery method.
7. Apply the policy only after reviewing the complete configuration.

Do not run default-policy changes as a beginner exercise on a remote server.

---

## 25. What Is the Difference Between UFW and iptables?

| Feature | UFW | iptables |
|---|---|---|
| Full form | Uncomplicated Firewall | Internet Protocol Tables |
| Interface | High-level command-line tool | Lower-level packet-filtering interface |
| Ease of use | Beginner-friendly | Requires more detailed rule knowledge |
| Rule configuration | Simple commands and profiles | Detailed chains, matches, and actions |
| Common use | Ubuntu host firewall management | Advanced firewall management and troubleshooting |
| Rule ordering | Managed through UFW | Explicitly managed through chains |
| Backend | Uses the Linux firewall framework | May use legacy or nftables compatibility backend |

### Simple explanation

UFW provides a simpler interface for managing firewall rules.

iptables provides more detailed control over packet-filtering behaviour.

For basic Ubuntu server firewall management, UFW is often easier to maintain.

---

## 26. What Is nftables?

nftables is the modern Linux framework for packet filtering and firewall rules.

It is designed to replace older firewall frameworks such as iptables.

The `nft` command is used to inspect and manage nftables rules.

### Check the nft command

```bash
which nft
```

### Display existing nftables rules

```bash
sudo nft list ruleset
```

### Check iptables backend

```bash
sudo iptables --version
```

Output may include:

```text
iptables v1.8.x (nf_tables)
```

This indicates that iptables is using the nftables compatibility backend.

Important:

- UFW is a higher-level firewall management tool.
- iptables is a command-line interface for firewall rules.
- nftables is the modern Linux packet-filtering framework.
- Do not directly change nftables and iptables rules without understanding how they interact on your system.

We will primarily use UFW for beginner Ubuntu firewall administration.

---

## 27. Firewall Troubleshooting Scenario

### Scenario: Application Is Not Accessible on Port 8080

You deployed a web application on an Ubuntu EC2 instance.

The application is supposed to listen on TCP port 8080.

Users cannot access it.

Do not immediately assume that UFW is blocking the connection.

### Step 1: Check whether the application is listening

```bash
sudo ss -tulnp | grep ':8080'
```

If there is no listener, investigate the application before changing firewall rules.

### Step 2: Test the application locally

```bash
curl -v http://127.0.0.1:8080
```

If the application is listening only on loopback, external users may not be able to connect through the instance's network IP.

### Step 3: Check UFW status

```bash
sudo ufw status verbose
```

### Step 4: Inspect iptables rules

```bash
sudo iptables -L -n -v
```

### Step 5: Check AWS security group rules

Confirm that the security group allows the required incoming TCP port from the appropriate trusted source.

### Step 6: Check other network controls

Investigate:

- Network ACLs.
- VPC routes.
- Host firewall policies.
- Application bind address.
- Load balancer configuration, if applicable.

### Step 7: Identify the actual cause

Possible causes:

- Application is not running.
- Application listens on the wrong port.
- Application listens only on loopback.
- UFW blocks incoming traffic.
- Another host firewall rule blocks traffic.
- AWS security group blocks traffic.
- Network ACL or routing configuration prevents connectivity.

### Step 8: Apply the correct fix

For example, when UFW is the confirmed issue and external access to TCP 8080 is required:

```bash
sudo ufw allow 8080/tcp
```

Do not open the port to the entire internet if access can be restricted to a trusted source network.

### Step 9: Verify

```bash
sudo ufw status
```

Check the listening socket:

```bash
sudo ss -tulnp | grep ':8080'
```

Test locally:

```bash
curl -v http://127.0.0.1:8080
```

Finally, test from an authorized remote system.

---

## 28. AWS Security Group vs Network ACL vs Linux Firewall

In AWS, multiple security layers can control traffic.

### 1. Security Group

A security group is a virtual firewall associated with supported AWS resources such as EC2 network interfaces.

Characteristics:
- Controls inbound and outbound traffic.
- Is stateful.
- Allows rules; it does not provide explicit deny rules.
- Applies to associated network interfaces.

### 2. Network ACL

A Network ACL is associated with a subnet.

Characteristics:
- Controls inbound and outbound subnet traffic.
- Is stateless.
- Supports allow and deny rules.
- Evaluates rules in order.

### 3. Linux Host Firewall

A Linux host firewall runs inside the operating system.

Examples:
- UFW
- iptables
- nftables

### Comparison

| Feature | Security Group | Network ACL | Linux Host Firewall |
|---|---|---|---|
| Level | Network interface/resource | Subnet | Operating system |
| Stateful | Yes | No | Depends on configuration |
| Explicit deny | No | Yes | Yes |
| Example | EC2 security group | VPC subnet ACL | UFW |
| Administration | AWS | AWS | Linux server |

### Example architecture

```text
Internet
   |
   v
AWS Security Group
   |
   v
Network ACL
   |
   v
EC2 Network Interface
   |
   v
Linux Firewall (UFW)
   |
   v
Application
```

Actual traffic evaluation and routing involve additional AWS and Linux components.

Important:

Allowing a port in the AWS security group does not automatically mean that the Linux host firewall allows it.

Likewise, allowing a port in UFW does not override an AWS security group that blocks the traffic.

---

## 29. Firewall Security Best Practices

As a DevOps engineer, follow these practices:

### 1. Follow Least Privilege

Allow only the ports and source addresses required.

### 2. Restrict SSH Access

Allow SSH from trusted administration networks whenever possible.

### 3. Protect Databases

Avoid exposing database ports directly to the public internet.

### 4. Avoid Unnecessary Open Ports

Do not expose application development or debugging ports without a valid requirement.

### 5. Review Firewall Rules Regularly

Remove outdated rules after confirming they are no longer needed.

### 6. Enable Appropriate Logging

Use firewall logs to investigate unexpected network traffic.

### 7. Protect IPv6 Traffic

Review IPv6 firewall rules when IPv6 is enabled.

### 8. Preserve Administrative Access

Avoid changing SSH firewall rules remotely without a recovery method.

### 9. Understand Rule Ordering

An earlier deny rule can prevent a later allow rule from working.

### 10. Test Changes

Verify that required application and administration connections work after every firewall change.

---

## 30. Important Commands Summary

### UFW Commands

| Command | Purpose |
|---|---|
| `sudo ufw status` | Check firewall status |
| `sudo ufw status verbose` | Display detailed status |
| `sudo ufw status numbered` | Display numbered rules |
| `sudo ufw enable` | Enable UFW |
| `sudo ufw disable` | Disable UFW |
| `sudo ufw allow 22/tcp` | Allow SSH port |
| `sudo ufw allow 80/tcp` | Allow HTTP |
| `sudo ufw allow 443/tcp` | Allow HTTPS |
| `sudo ufw deny 3306/tcp` | Deny MySQL port |
| `sudo ufw allow from IP` | Allow traffic from a source IP |
| `sudo ufw app list` | List application profiles |
| `sudo ufw logging on` | Enable firewall logging |
| `sudo ufw delete RULE_NUMBER` | Delete a numbered rule |

### iptables Commands

| Command | Purpose |
|---|---|
| `sudo iptables -L` | List firewall rules |
| `sudo iptables -L -n -v` | Display detailed numeric rules |
| `sudo iptables -S` | Display rules in command format |
| `sudo iptables -L --line-numbers` | Display rule numbers |
| `sudo iptables -A INPUT ...` | Append an INPUT rule |
| `sudo iptables -I INPUT ...` | Insert an INPUT rule |
| `sudo iptables -D INPUT ...` | Delete an INPUT rule |
| `sudo iptables -P INPUT DROP` | Set default INPUT policy |
| `sudo iptables -t nat -L -n -v` | Display NAT rules |
| `sudo ip6tables -L -n -v` | Inspect IPv6 firewall rules |

### nftables Commands

| Command | Purpose |
|---|---|
| `sudo nft list ruleset` | Display current nftables rules |
| `nft --version` | Display nftables version |

Important:

iptables commands usually modify runtime rules. Persistence requires an appropriate firewall management configuration.

Do not run rule-flushing commands such as `iptables -F` on production servers without understanding their impact.

---

## 31. Practical Exercises

### Exercise 1: Explore UFW

Run:

```bash
which ufw
sudo ufw status
sudo ufw status verbose
```

Answer:

1. Is UFW installed?
2. Is UFW active or inactive?
3. What is its default incoming policy?
4. What is its default outgoing policy?

Do not enable or disable the firewall during this exercise.

### Exercise 2: Explore UFW Application Profiles

Run:

```bash
sudo ufw app list
```

If profiles are available, inspect one:

```bash
sudo ufw app info OpenSSH
```

Answer:

1. What is a UFW application profile?
2. Which port does the OpenSSH profile normally use?
3. Why are application profiles useful?

### Exercise 3: Inspect iptables

Run:

```bash
sudo iptables --version
sudo iptables -L -n -v
sudo iptables -S
```

Answer:

1. Is the backend nftables or legacy?
2. Which chains are configured?
3. What is the default INPUT policy?
4. Are any rules configured?

Do not change the rules during this exercise.

### Exercise 4: Understand Firewall Policies

Answer:

1. What is the difference between ACCEPT and DROP?
2. What is the difference between DROP and REJECT?
3. What does INPUT mean?
4. What does OUTPUT mean?
5. What does FORWARD mean?

### Exercise 5: Understand AWS Firewall Layers

Compare:

- AWS Security Groups.
- AWS Network ACLs.
- Linux UFW.

Answer:

1. Which layer does each protect?
2. Which one is stateful?
3. Which one supports explicit deny rules?
4. Why should firewall rules be checked at multiple layers?

### Exercise 6: Troubleshoot a Blocked Port

Suppose your application listens on TCP port 8080, but remote users cannot access it.

Write down the commands you would use to check:

1. Application listener.
2. Local firewall.
3. IP routing.
4. AWS security group.
5. Network ACL.
6. Remote TCP connectivity.

Do not change firewall configuration on a production server just to complete this exercise.

---

## 32. Interview Questions and Answers

### Q1. What is a firewall?

A firewall controls incoming, outgoing, and forwarded network traffic based on configured security rules.

### Q2. What is UFW?

UFW stands for Uncomplicated Firewall. It provides a simple interface for managing Linux firewall rules.

### Q3. What is iptables?

iptables is a Linux command-line utility used to manage packet-filtering and related network rules.

### Q4. What is nftables?

nftables is the modern Linux framework used for packet filtering and network address translation.

### Q5. What is the difference between UFW and iptables?

UFW provides a high-level interface.

iptables provides more detailed control over firewall rules and chains.

### Q6. How do you check UFW status?

```bash
sudo ufw status verbose
```

### Q7. How do you allow SSH using UFW?

```bash
sudo ufw allow 22/tcp
```

### Q8. How do you allow HTTP and HTTPS?

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

### Q9. How do you check iptables rules?

```bash
sudo iptables -L -n -v
```

### Q10. What is the INPUT chain?

It handles packets destined for the local system.

### Q11. What is the OUTPUT chain?

It handles packets generated by the local system.

### Q12. What is the FORWARD chain?

It handles packets being routed through the system.

### Q13. What is the difference between DROP and REJECT?

DROP silently discards matching traffic.

REJECT actively refuses matching traffic, usually by sending an error response.

### Q14. What is a default firewall policy?

It defines the action taken for traffic that does not match a more specific rule.

### Q15. What is the difference between a security group and a Network ACL?

Security groups are stateful and associated with network interfaces.

Network ACLs are stateless and associated with subnets.

### Q16. Why should SSH be allowed before enabling UFW on an EC2 instance?

Without an appropriate SSH allow rule, the firewall may block the remote administration connection.

### Q17. What is the purpose of firewall logging?

Firewall logging helps administrators investigate allowed or blocked traffic and identify unexpected network activity.

### Q18. Does allowing port 8080 in UFW guarantee remote access?

No. Application listeners, routing, AWS security groups, Network ACLs, and other network controls must also permit the connection.

### Q19. How do you inspect the nftables ruleset?

```bash
sudo nft list ruleset
```

### Q20. Why should firewall rule changes be tested?

Incorrect rules can block application traffic or administrative access and may make a server unreachable.

---

## 33. Key Takeaways

- A firewall controls network traffic.
- UFW is a beginner-friendly firewall management tool on Ubuntu.
- iptables provides lower-level firewall rule management.
- nftables is the modern Linux packet-filtering framework.
- INPUT handles traffic destined for the local system.
- OUTPUT handles traffic generated by the local system.
- FORWARD handles routed traffic.
- ACCEPT allows traffic.
- DROP silently discards traffic.
- REJECT refuses traffic.
- Always allow the correct SSH port before enabling a firewall remotely.
- Allow only the ports and source addresses that are required.
- AWS Security Groups, Network ACLs, and host firewalls operate at different layers.
- Firewall rules should be inspected and tested after configuration changes.
- Never change production firewall rules without understanding their impact.

**Next Topic:** Linux Network Troubleshooting and Connectivity Diagnostics.
