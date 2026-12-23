
# Introduction to Linux Networking

## 1. What Is Networking?

Networking is the process of connecting computers, servers, and other devices so they can communicate and exchange data.

Examples:
- A Linux server communicating with a database.
- An EC2 instance communicating with the internet.
- A Docker container communicating with another container.
- A Jenkins server connecting to GitHub.
- An application connecting to a MySQL database.

As a DevOps engineer, networking knowledge is important for:
- Application deployment.
- Server connectivity.
- Troubleshooting connection errors.
- Configuring firewalls.
- Managing Docker networking.
- Managing Kubernetes networking.
- Working with AWS VPCs.

---

## 2. How Does Networking Work?

Consider a simple example.

An application is running on an Ubuntu EC2 instance.

The application needs to communicate with a MySQL database on another server.

The communication flow looks like this:

```text
Application Server
       |
       | Network Request
       v
Network Interface
       |
       v
IP Address
       |
       v
Network
       |
       v
Database Server
       |
       v
MySQL Service
```

The application uses the network to send a request to the database server.

The database server receives the request and responds.

For this communication to work, several things must be configured correctly:

- IP address
- Network route
- Firewall rules
- Destination port
- Application service
- Network connectivity

A problem in any of these areas can prevent communication.

---

## 3. What Is an IP Address?

An IP address is a logical address assigned to a network interface.

It helps identify a device or network interface so that data can be sent to the correct destination.

Example IPv4 address:

```text
192.168.1.10
```

Another example:

```text
10.0.0.15
```

An IP address is used for communication between devices over IP networks.

### Two common IP versions

1. IPv4
2. IPv6

### IPv4

IPv4 uses a 32-bit address.

Example:

```text
192.168.1.10
```

It is written as four decimal numbers separated by dots.

Each number ranges from 0 to 255.

### IPv6

IPv6 uses a 128-bit address.

Example:

```text
2001:db8:abcd:0012::1
```

It was introduced to provide a much larger address space than IPv4.

IPv6 addresses are written using hexadecimal notation and colons.

### IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Separator | Dot (`.`) | Colon (`:`) |
| Example | `192.168.1.10` | `2001:db8::1` |

---

## 4. What Is a Private IP Address?

A private IP address is used inside private networks.

Private IPv4 addresses are not directly routable across the public internet.

The following IPv4 ranges are reserved for private networks:

| Range | CIDR |
|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` |

Examples:

```text
10.0.1.10
172.16.1.20
192.168.1.100
```

### Example in AWS

An EC2 instance inside a VPC can have a private IP address:

```text
172.31.10.25
```

This private address is used for communication inside the VPC and connected networks where routing permits it.

---

## 5. What Is a Public IP Address?

A public IP address is globally routable on the internet, subject to network routing and security controls.

Example:

```text
203.0.113.10
```

This is an example address reserved for documentation, not a real public server address.

In AWS, an EC2 instance may have:
- Private IPv4 address.
- Public IPv4 address.
- Elastic IP address, if assigned.

A public IP allows internet communication when the required routing and security rules are configured.

Important:

Having a public IP does not automatically make an application accessible from the internet. Security groups, network ACLs, routes, host firewalls, and application listeners must also permit the traffic.

---

## 6. What Is a Loopback IP Address?

A loopback address is used by a device to communicate with itself.

The common IPv4 loopback address is:

```text
127.0.0.1
```

The loopback hostname is:

```text
localhost
```

The IPv6 loopback address is:

```text
::1
```

### Example

Run:

```bash
ping 127.0.0.1
```

This tests basic local IP networking.

### Important DevOps example

Suppose an application is running inside a Docker container.

It tries to connect to MySQL using:

```text
127.0.0.1:3306
```

Inside the application container, `127.0.0.1` refers to that same container.

It does not automatically refer to a separate MySQL container.

In a Docker Compose application, the application normally connects to the MySQL service using its Compose service name, provided both containers share a network.

Example:

```text
Application Container
       |
       | DB_HOST=mysql
       v
Docker Network
       |
       v
MySQL Container
       |
       v
Port 3306
```

This distinction is important when troubleshooting connection errors.

---

## 7. What Is a Network Interface?

A network interface is a connection point through which a Linux system sends and receives network traffic.

Examples:

- Ethernet interface
- Wireless interface
- Loopback interface
- Virtual network interface
- Docker bridge interface

Common interface names include:

```text
eth0
ens5
enp0s3
wlan0
lo
docker0
```

The actual interface names depend on the system and network environment.

### Common interface types

| Interface | Purpose |
|---|---|
| `lo` | Loopback interface |
| `eth0` | Common Ethernet interface name |
| `ens5` | Common predictable interface name |
| `wlan0` | Wireless interface name |
| `docker0` | Docker bridge interface |

An interface may be physical or virtual.

---

## 8. Check Network Interfaces Using ip

The `ip` command is the modern Linux utility for inspecting and managing network interfaces, addresses, routes, and other network information.

### Display all interfaces

```bash
ip link show
```

This displays network interfaces and their link information.

### Display IP addresses

```bash
ip addr show
```

This displays IP addresses assigned to interfaces.

### Display interfaces in a short format

```bash
ip -br link
```

### Display IP addresses in a short format

```bash
ip -br addr
```

Example output:

```text
lo      UNKNOWN  127.0.0.1/8 ::1/128
ens5    UP       172.31.10.25/20
```

This is illustrative output.

### Understand the output

- `lo`: Loopback interface.
- `ens5`: Network interface.
- `UP`: Interface is administratively enabled.
- `127.0.0.1`: IPv4 loopback address.
- `172.31.10.25`: Example private IPv4 address.
- `/20`: CIDR prefix length.

Important:

An interface being `UP` does not guarantee that internet connectivity is working.

Routing, DNS, firewall rules, and the remote service must also be checked.

---

## 9. What Is a MAC Address?

MAC stands for Media Access Control.

A MAC address is a link-layer address associated with a network interface.

Example:

```text
02:42:ac:11:00:02
```

MAC addresses are commonly represented as six hexadecimal pairs separated by colons.

### Check MAC addresses

```bash
ip link show
```

You may see output similar to:

```text
link/ether 02:42:ac:11:00:02
```

You can also use:

```bash
ip -br link
```

### IP address vs MAC address

| Feature | IP Address | MAC Address |
|---|---|---|
| Purpose | Identifies an IP network endpoint | Identifies a network interface at the link layer |
| Layer | Network layer | Data link layer |
| Example | `192.168.1.10` | `02:42:ac:11:00:02` |
| Can change? | Yes | Can be changed or overridden in software |

Important:

MAC addresses are used for communication on local network links. Routers forward IP packets between networks.

---

## 10. What Is a Subnet?

A subnet is a logically defined part of an IP network.

Subnetting divides a larger network into smaller networks.

Example:

```text
Network: 192.168.1.0/24
```

This network has 256 IPv4 addresses in total.

For a conventional IPv4 subnet of this size:
- Network address: `192.168.1.0`
- Usable host addresses: `192.168.1.1` to `192.168.1.254`
- Broadcast address: `192.168.1.255`

The conventional usable-host calculation excludes the network and broadcast addresses.

Some special networking configurations have different rules.

### What does /24 mean?

`/24` is a CIDR prefix length.

It means that the first 24 bits represent the network prefix.

A `/24` IPv4 subnet normally uses the subnet mask:

```text
255.255.255.0
```

### Check an interface's subnet information

```bash
ip addr show
```

Example:

```text
inet 192.168.1.10/24
```

This shows the IP address and its prefix length.

---

## 11. What Is a Default Gateway?

A default gateway is the next-hop router used when a system needs to send traffic to a destination that does not match a more specific route.

Example:

```text
Linux Server
IP: 192.168.1.10
       |
       v
Default Gateway
192.168.1.1
       |
       v
Other Networks
```

A system generally needs a suitable route, often a default route, to communicate outside its local network.

### Check the routing table

```bash
ip route show
```

Example output:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

Explanation:

- `default`: Default route.
- `via 192.168.1.1`: Next-hop gateway.
- `dev eth0`: Interface used.
- `192.168.1.0/24`: Local network route.

### Check only the default route

```bash
ip route show default
```

Important:

A default route does not guarantee internet connectivity. The gateway and the upstream network must also be working.

---

## 12. Important Linux Networking Commands

### 1. ip

Displays and manages network configuration.

```bash
ip addr show
```

```bash
ip route show
```

```bash
ip link show
```

### 2. ping

Tests basic IP connectivity to another address.

```bash
ping 127.0.0.1
```

Test a remote IP address:

```bash
ping -c 4 8.8.8.8
```

The `-c 4` option sends four packets.

Important:

A failed ping does not always mean the destination is unreachable. ICMP traffic may be blocked by a firewall or network policy.

A successful ping does not prove that a particular application port is accessible.

### 3. hostname

Displays or manages the system hostname.

```bash
hostname
```

Display the fully qualified domain name, if configured:

```bash
hostname -f
```

Display assigned IP addresses:

```bash
hostname -I
```

### 4. ss

Displays socket and network connection information.

List listening TCP and UDP sockets:

```bash
sudo ss -tuln
```

Options:

- `-t`: TCP sockets.
- `-u`: UDP sockets.
- `-l`: Listening sockets.
- `-n`: Numeric addresses and ports.

Display listening sockets with process information:

```bash
sudo ss -tulnp
```

### 5. curl

Makes HTTP and other supported network requests.

Example:

```bash
curl https://example.com
```

Display response headers:

```bash
curl -I https://example.com
```

Test an application endpoint:

```bash
curl http://127.0.0.1:8080/health
```

### 6. ip neigh

Displays the IP neighbor table, which commonly contains IP-to-MAC mappings on local network links.

```bash
ip neigh show
```

### 7. getent

Queries information through the system's configured name service mechanisms.

Example:

```bash
getent hosts example.com
```

This is useful for checking hostname resolution using the system configuration.

### 8. tracepath

Helps identify the network path to a destination.

```bash
tracepath example.com
```

It may need to be installed:

```bash
sudo apt update
sudo apt install iputils-tracepath
```

Some networks block the traffic used for path discovery, so results may be incomplete.

### 9. mtr

Combines repeated ping-style measurements with route tracing.

```bash
mtr example.com
```

Install it if necessary:

```bash
sudo apt update
sudo apt install mtr-tiny
```

Network filtering can affect the results.

---

## 13. What Is DNS?

DNS stands for Domain Name System.

DNS translates domain names into IP addresses.

Example:

```text
example.com
     |
     v
DNS Resolution
     |
     v
93.184.216.34
```

Applications use DNS to locate services by hostname.

Without working name resolution, an application may fail to connect even when the destination server is reachable by IP address.

### Test DNS resolution

```bash
getent hosts example.com
```

Another command:

```bash
resolvectl query example.com
```

On systems using `systemd-resolved`, this displays DNS query information.

Check resolver configuration:

```bash
resolvectl status
```

You can also inspect:

```bash
cat /etc/resolv.conf
```

Important:

The contents of `/etc/resolv.conf` may be managed automatically by NetworkManager, systemd-resolved, or another network service.

Do not overwrite it without understanding how DNS is configured on the system.

We will cover DNS in detail in a separate document.

---

## 14. Linux Network Configuration Locations

Some important networking-related files include:

| File or Directory | Purpose |
|---|---|
| `/etc/hosts` | Local hostname-to-IP mappings |
| `/etc/hostname` | System hostname configuration |
| `/etc/resolv.conf` | DNS resolver configuration |
| `/etc/netplan/` | Netplan network configuration files on systems using Netplan |
| `/etc/NetworkManager/` | NetworkManager configuration |

### View the hostname

```bash
cat /etc/hostname
```

### View local host mappings

```bash
cat /etc/hosts
```

### View DNS resolver configuration

```bash
cat /etc/resolv.conf
```

### Check Netplan configuration files

```bash
ls -l /etc/netplan/
```

The configuration system depends on the Linux distribution and environment.

Ubuntu Server commonly uses Netplan, but the backend and configuration can vary.

---

## 15. Practical DevOps Scenario

### Scenario: Application Cannot Connect to a Remote Server

You deployed an application on an Ubuntu EC2 instance.

The application reports a connection error when trying to reach another server.

You need to investigate the network configuration.

### Step 1: Check IP addresses

```bash
ip -br addr
```

Identify the IP addresses assigned to the network interfaces.

### Step 2: Check interface status

```bash
ip link show
```

Check whether the relevant interface is enabled.

### Step 3: Check routing information

```bash
ip route show
```

Identify whether the system has an appropriate route to the destination.

### Step 4: Test local networking

```bash
ping -c 4 127.0.0.1
```

This tests the local loopback path.

### Step 5: Test the destination IP

```bash
ping -c 4 DESTINATION_IP
```

Replace `DESTINATION_IP` with the actual destination address.

Remember that ICMP may be blocked.

### Step 6: Check DNS resolution

If the application uses a hostname:

```bash
getent hosts DESTINATION_HOSTNAME
```

Replace `DESTINATION_HOSTNAME` with the actual hostname.

### Step 7: Check destination port connectivity

For a TCP service, use:

```bash
nc -vz DESTINATION_IP PORT
```

For example:

```bash
nc -vz 10.0.2.20 3306
```

Install Netcat if required:

```bash
sudo apt update
sudo apt install netcat-openbsd
```

### Step 8: Check listening services on the local server

```bash
sudo ss -tulnp
```

This displays listening TCP and UDP sockets.

### Step 9: Check the application endpoint

```bash
curl -v http://127.0.0.1:8080/health
```

Replace the address and port with the actual application endpoint.

### Step 10: Identify the actual cause

Possible causes include:

- Incorrect destination IP.
- Incorrect hostname.
- DNS resolution failure.
- Missing route.
- Firewall restrictions.
- Destination service not listening.
- Incorrect destination port.
- Application configuration error.

Do not assume the root cause based on a single failed command.

---

## 16. Important Commands Summary

| Command | Purpose |
|---|---|
| `ip addr show` | Display IP addresses |
| `ip -br addr` | Display addresses in short format |
| `ip link show` | Display network interfaces |
| `ip route show` | Display routing table |
| `ip neigh show` | Display neighbor information |
| `hostname` | Display hostname |
| `hostname -I` | Display assigned IP addresses |
| `ping -c 4 IP` | Test IP connectivity |
| `sudo ss -tuln` | Display listening TCP and UDP sockets |
| `sudo ss -tulnp` | Display listening sockets and process information |
| `curl -I URL` | Display HTTP response headers |
| `getent hosts DOMAIN` | Check hostname resolution |
| `resolvectl status` | Display DNS resolver status |
| `resolvectl query DOMAIN` | Query DNS |
| `findmnt` | Display mounted filesystems |
| `tracepath DOMAIN` | Explore the network path |
| `mtr DOMAIN` | Monitor the network path |

---

## 17. Practical Exercises

### Exercise 1: Explore Network Interfaces

Run:

```bash
ip link show
ip -br link
ip addr show
ip -br addr
```

Answer:

1. How many network interfaces are visible?
2. What is the name of your main network interface?
3. What is its IP address?
4. Is the loopback interface visible?
5. What is the MAC address of the main interface?

### Exercise 2: Understand IP Addresses

Run:

```bash
hostname -I
ip addr show
```

Answer:

1. What is your assigned IPv4 address?
2. Is it a private IP address?
3. What is the purpose of `127.0.0.1`?
4. What does `/24` mean in an IP address?

### Exercise 3: Explore Routing

Run:

```bash
ip route show
ip route show default
```

Answer:

1. What is the default gateway?
2. Which interface is used for the default route?
3. Why do we need routing?
4. What can happen when the default route is missing?

### Exercise 4: Test Connectivity

Run:

```bash
ping -c 4 127.0.0.1
ping -c 4 8.8.8.8
```

Answer:

1. What does the first command test?
2. What does the second command test?
3. Can ping fail even when an application connection works?
4. Does successful ping guarantee that a database port is accessible?

### Exercise 5: Understand DNS

Run:

```bash
getent hosts example.com
```

On systems using systemd-resolved:

```bash
resolvectl query example.com
```

Answer:

1. What is DNS?
2. Why do applications use domain names?
3. What happens when DNS resolution fails?

### Exercise 6: Check Listening Ports

Run:

```bash
sudo ss -tuln
```

Answer:

1. Which TCP ports are listening?
2. Which UDP ports are listening?
3. What does `-l` mean?
4. What does `-n` mean?

---

## 18. Interview Questions and Answers

### Q1. What is networking?

Networking connects computers and devices so they can exchange data.

### Q2. What is an IP address?

An IP address is a logical address used to identify a network interface for IP communication.

### Q3. What is the difference between IPv4 and IPv6?

IPv4 uses 32-bit addresses.

IPv6 uses 128-bit addresses.

### Q4. What is a private IP address?

A private IP address is used within private networks and is not directly routable across the public internet.

### Q5. What is a public IP address?

A public IP address is globally routable on the internet, subject to network routing and security controls.

### Q6. What is a loopback address?

A loopback address allows a system to communicate with itself.

The common IPv4 loopback address is:

```text
127.0.0.1
```

### Q7. What is a network interface?

A network interface is a connection point through which a system sends and receives network traffic.

### Q8. How do you check IP addresses in Linux?

```bash
ip addr show
```

### Q9. How do you check the routing table?

```bash
ip route show
```

### Q10. What is a default gateway?

A default gateway is the next-hop router used for destinations that do not match a more specific route.

### Q11. What is a MAC address?

A MAC address is a link-layer address associated with a network interface.

### Q12. What is DNS?

DNS translates domain names into IP addresses.

### Q13. How do you check listening ports?

```bash
sudo ss -tuln
```

### Q14. What is the difference between ping and curl?

`ping` tests IP connectivity using ICMP Echo messages.

`curl` makes application-level requests such as HTTP or HTTPS requests.

### Q15. How do you check hostname resolution?

```bash
getent hosts example.com
```

### Q16. Does an interface being UP guarantee internet connectivity?

No. Routing, DNS, firewall rules, gateway availability, and upstream connectivity must also be working.

---

## 19. Key Takeaways

- Networking enables communication between devices.
- IP addresses identify network interfaces for IP communication.
- IPv4 uses 32-bit addresses.
- IPv6 uses 128-bit addresses.
- Private IP addresses are used in private networks.
- Public IP addresses are globally routable.
- `127.0.0.1` is the IPv4 loopback address.
- Network interfaces send and receive network traffic.
- MAC addresses operate at the link layer.
- Subnets divide networks into smaller logical networks.
- Default gateways help systems reach other networks.
- `ip addr` displays IP addresses.
- `ip route` displays routing information.
- `ping` tests basic IP connectivity.
- `ss` displays socket information.
- DNS translates domain names into IP addresses.
- Use multiple troubleshooting commands to identify the actual networking problem.

**Next Topic:** Linux IP Address Configuration and Network Interface Management.
