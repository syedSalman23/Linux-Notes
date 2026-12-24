
# Linux Networking for DevOps and Production Troubleshooting

## 1. Introduction

Networking is one of the most important skills for a DevOps engineer.

Applications, databases, containers, cloud servers, and microservices communicate through networks.

When communication fails, DevOps engineers must identify where the problem exists.

Common networking problems include:

- Application ports are not listening.
- DNS resolution fails.
- Servers cannot communicate.
- Firewall rules block connections.
- Applications bind to the wrong IP address.
- Docker containers cannot communicate.
- AWS Security Groups block traffic.
- TLS certificate verification fails.
- Network latency affects application performance.

The goal is to troubleshoot each network layer systematically instead of randomly changing configurations.

---

## 2. Understand Basic Linux Networking

A Linux server communicates through network interfaces.

A network interface can be:

- Physical Ethernet interface.
- Wireless interface.
- Virtual network interface.
- Loopback interface.
- Docker bridge interface.
- VPN interface.

### Important Network Components

| Component | Purpose |
|---|---|
| IP address | Identifies a network interface |
| Subnet | Defines an IP network range |
| Gateway | Provides a path to another network |
| Routing table | Determines where packets are sent |
| DNS | Resolves hostnames into IP addresses |
| Port | Identifies a service endpoint |
| Socket | Represents a communication endpoint |
| Firewall | Controls network traffic |

### Example

An application server has:

```text
IP Address: 10.0.1.25
Subnet:     10.0.1.0/24
Gateway:    10.0.1.1
```

The server can communicate with systems on its local network and use its routing configuration to reach other networks.

---

## 3. Check Linux Network Interfaces

Network interfaces provide connectivity to different networks.

### Display IP Addresses

```bash
ip addr
```

### Display Network Interfaces

```bash
ip link
```

### Display Interface Statistics

```bash
ip -s link
```

This displays packet and error statistics for network interfaces.

### Display a Specific Interface

```bash
ip addr show eth0
```

Replace `eth0` with the actual interface name.

### Check Loopback Interface

```bash
ip addr show lo
```

The loopback interface is commonly assigned:

```text
127.0.0.1
```

### Understand Common Interface Names

Examples:

```text
lo
eth0
ens5
enp0s3
docker0
```

Names depend on the Linux distribution and environment.

### Important

Do not assume that every Linux server uses `eth0`.

Always inspect the actual interface names using `ip link` or `ip addr`.

---

## 4. Understand IP Addresses and Subnets

An IP address identifies a network interface.

Two common IP address versions are:

- IPv4.
- IPv6.

### IPv4 Example

```text
192.168.1.10
```

IPv4 addresses use 32 bits.

### IPv6 Example

```text
2001:db8::10
```

IPv6 addresses use 128 bits.

### Understand Subnets

A subnet divides an IP network into smaller network ranges.

Example:

```text
192.168.1.0/24
```

This is a network with a 24-bit prefix.

The subnet mask is:

```text
255.255.255.0
```

### Check IP Configuration

```bash
ip addr
```

### Check Network Routes

```bash
ip route
```

### Why Subnets Matter in DevOps

Subnets help organize infrastructure.

For example, an AWS VPC may contain:

- Public subnets.
- Private application subnets.
- Private database subnets.

Correct subnet and routing configuration is essential for communication between application components.

---

## 5. Understand Routing and Default Gateway

Routing determines where network packets should be sent.

Linux uses a routing table to choose the next hop for network traffic.

### Display Routing Table

```bash
ip route
```

Example output:

```text
default via 10.0.1.1 dev eth0
10.0.1.0/24 dev eth0 proto kernel scope link
```

Explanation:

| Entry | Meaning |
|---|---|
| `default` | Default route |
| `via 10.0.1.1` | Gateway address |
| `dev eth0` | Network interface |
| `10.0.1.0/24` | Local network route |

### Check the Route to a Specific Destination

```bash
ip route get 8.8.8.8
```

This shows how the kernel would route traffic to the specified destination.

### Check the Default Route

```bash
ip route show default
```

### Why Routing Matters

Suppose an application server cannot communicate with a database in another subnet.

Possible causes include:

- Missing route.
- Incorrect gateway.
- Network ACL restriction.
- Firewall restriction.
- Destination service unavailable.

A correct IP address alone does not guarantee connectivity.

---

## 6. Understand DNS in Linux

DNS stands for Domain Name System.

DNS translates domain names into IP addresses.

Example:

```text
example.com -> IP address
```

Applications commonly use DNS when connecting to remote services.

### 6.1 Resolve a Hostname

```bash
getent hosts example.com
```

This uses the system's configured name service resolution.

### 6.2 Query DNS Using dig

If `dig` is installed:

```bash
dig example.com
```

Display only the returned IP addresses:

```bash
dig +short example.com
```

### 6.3 Query DNS Using nslookup

```bash
nslookup example.com
```

### 6.4 Check DNS Configuration

```bash
cat /etc/resolv.conf
```

On systems using systemd-resolved:

```bash
resolvectl status
```

### 6.5 Check Hostname Resolution Configuration

```bash
cat /etc/nsswitch.conf
```

The `hosts` entry controls the order of name-resolution sources used by the system.

### 6.6 Understand /etc/hosts

Linux can use a local hosts file for hostname resolution.

Location:

```text
/etc/hosts
```

View it:

```bash
cat /etc/hosts
```

Example:

```text
127.0.0.1 localhost
127.0.1.1 ubuntu-server
```

### Why DNS Matters in DevOps

Applications often connect to services using names such as:

```text
mysql
redis
database.internal
api.example.com
```

When DNS fails, an application may be unable to locate its dependency even when that dependency is running.

---

## 7. Understand Ports and Listening Services

A port identifies a service endpoint on a system.

Examples:

| Service | Common Port |
|---|---:|
| SSH | 22 |
| DNS | 53 |
| HTTP | 80 |
| HTTPS | 443 |
| MySQL | 3306 |
| PostgreSQL | 5432 |
| Redis | 6379 |
| Spring Boot | 8080 |
| Jenkins | 8080 by default, when configured that way |

These are common defaults. Services can be configured to use other ports.

### 7.1 Display Listening TCP and UDP Sockets

```bash
sudo ss -tulnp
```

### 7.2 Display Listening TCP Ports

```bash
sudo ss -tlnp
```

### 7.3 Display Listening UDP Ports

```bash
sudo ss -ulnp
```

### 7.4 Find a Specific Port

```bash
sudo ss -tulnp | grep ':8080'
```

### 7.5 Identify Processes Using a Port

If `lsof` is installed:

```bash
sudo lsof -i :8080
```

### Important

A service can be running without listening on the expected network interface.

For example:

```text
127.0.0.1:8080
```

means the service is listening only on loopback.

It will not normally accept connections through the server's external network interface.

---

## 8. Understand TCP and UDP

TCP and UDP are transport-layer protocols.

### TCP

TCP provides connection-oriented communication.

Important characteristics include:

- Connection establishment.
- Ordered data delivery.
- Error detection and retransmission.
- Flow control.

Common applications include:

- SSH.
- HTTP and HTTPS.
- MySQL.
- PostgreSQL.

### UDP

UDP provides connectionless datagram communication.

It does not provide the same delivery and ordering guarantees as TCP.

Common uses include:

- DNS queries.
- Real-time communication.
- Some monitoring and service discovery protocols.

### Check TCP Connections

```bash
ss -tnp
```

### Check UDP Sockets

```bash
ss -unp
```

Understanding the protocol is important when troubleshooting firewall rules and connectivity.

---

## 9. Test Network Connectivity

Linux provides several commands for connectivity troubleshooting.

### 9.1 Ping

```bash
ping -c 4 8.8.8.8
```

This sends four ICMP echo requests.

It can help test IP-level reachability.

### 9.2 Test DNS and Network Connectivity

```bash
ping -c 4 example.com
```

This also requires successful name resolution.

### 9.3 Test HTTP Connectivity

```bash
curl -I https://example.com
```

This retrieves response headers.

### 9.4 Test TCP Port Connectivity

If netcat is installed:

```bash
nc -vz SERVER_IP 8080
```

Replace the IP and port with the actual destination.

### 9.5 Test with a Timeout

```bash
curl --max-time 5 -I https://example.com
```

This limits how long curl waits for the operation.

### Important

A failed ping does not automatically mean that a server is unreachable.

ICMP traffic may be blocked even when TCP application traffic is working.

Test the actual application protocol and port when possible.

---

## 10. Understand Common Network Errors

Different connection errors can provide useful clues.

### Connection Refused

Example:

```text
Connection refused
```

This generally means that the destination actively rejected the connection.

Possible causes:

- No service listening on the destination port.
- Service listening only on another interface.
- Firewall actively rejecting the connection.
- Service configuration problem.

Check the destination:

```bash
sudo ss -tulnp
```

### Connection Timed Out

Example:

```text
Connection timed out
```

The connection did not complete within the allowed time.

Possible causes:

- Firewall dropping packets.
- Network routing issue.
- Security Group restriction.
- Network ACL restriction.
- Destination unavailable.
- Connectivity problems between networks.

### Name or Service Not Known

Example:

```text
Name or service not known
```

Possible causes:

- Incorrect hostname.
- DNS configuration issue.
- DNS server unavailable.
- Incorrect name-resolution configuration.

Check:

```bash
getent hosts hostname
```

### No Route to Host

Possible causes:

- Missing route.
- Incorrect network configuration.
- Network interface problem.
- Network unreachable.
- Firewall-generated rejection.

Check:

```bash
ip route
```

### Important

These error messages are clues, not complete root-cause explanations.

Always collect additional evidence.

---

## 11. Understand Linux Firewall Troubleshooting

A firewall controls which connections are allowed or blocked.

Ubuntu commonly uses UFW as a firewall management interface.

### Check UFW Status

```bash
sudo ufw status verbose
```

### List Numbered Rules

```bash
sudo ufw status numbered
```

### Check iptables Rules

```bash
sudo iptables -L -n -v
```

### Check nftables Rules

```bash
sudo nft list ruleset
```

### Important

Different firewall tools may interact with the same packet filtering infrastructure.

Do not modify rules through multiple tools without understanding how they are configured.

### Example

An application listens on port 8080, but remote clients cannot connect.

Investigate:

1. Is the application running?
2. Is port 8080 listening?
3. Which interface is the application bound to?
4. Does the host firewall allow the traffic?
5. Does the cloud firewall allow the traffic?
6. Is the routing correct?

This avoids assuming that the firewall is always the cause.

---

## 12. Understand Docker Networking

Docker provides networking capabilities for containers.

Containers use virtual network interfaces and networking components to communicate.

### Common Docker Network Types

| Network Type | Purpose |
|---|---|
| Bridge | Connects containers through a virtual bridge |
| Host | Uses the host network namespace |
| None | Disables normal container network connectivity |
| Overlay | Supports communication across Docker hosts in suitable configurations |

### 12.1 List Docker Networks

```bash
sudo docker network ls
```

### 12.2 Inspect a Network

```bash
sudo docker network inspect bridge
```

### 12.3 Display Running Containers

```bash
sudo docker ps
```

### 12.4 Display Published Ports

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

### 12.5 Inspect a Container

```bash
sudo docker inspect CONTAINER_NAME
```

### 12.6 Understand Published Ports

Example:

```bash
sudo docker run -d -p 8080:80 nginx
```

This publishes container port 80 on host port 8080.

A request to the host's published port can be forwarded to the container.

### Bind a Published Port to Localhost

```bash
sudo docker run -d -p 127.0.0.1:8080:80 nginx
```

This binds the published port to the host's loopback interface instead of all host interfaces.

### Important

Docker networking is not identical to ordinary Linux process networking.

Docker may configure network interfaces, routes, and packet filtering rules automatically.

---

## 13. Docker Container-to-Container Communication

Containers on a user-defined bridge network can communicate using container names or network aliases through Docker's embedded DNS.

### Example Architecture

```text
Employee API Container
        |
        v
Docker Network
        |
        v
MySQL Container
```

Create a user-defined network:

```bash
sudo docker network create app-network
```

Start a MySQL container on the network, using approved credentials and configuration:

```bash
sudo docker run -d \
  --name mysql-db \
  --network app-network \
  -e MYSQL_ROOT_PASSWORD='example-for-lab-only' \
  mysql:8
```

This is a lab example only. Do not use the example password in a real environment.

Connect another container to the same network:

```bash
sudo docker run --rm \
  --network app-network \
  mysql:8 \
  mysqladmin ping -h mysql-db -uroot -pexample-for-lab-only
```

The container can resolve `mysql-db` through Docker's network DNS.

### Important

For application containers communicating with MySQL:

- Use the MySQL container or service name as the hostname.
- Use the database's container port.
- Ensure both containers share a network.
- Confirm the database is ready to accept connections.
- Use secure credentials.

Do not use `127.0.0.1` to reach a separate container.

Inside a container, `127.0.0.1` refers to that same container's network namespace.

---

## 14. Understand Docker Compose Networking

Docker Compose commonly creates a default application network.

Example:

```yaml
services:
  employee-api:
    build: .
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
    depends_on:
      - mysql

  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: example-for-lab-only
```

The application can normally reach the database using:

```text
mysql:3306
```

### Important

`depends_on` controls service startup ordering in its basic form.

It does not necessarily guarantee that MySQL is ready to accept connections.

Use an appropriate health check and application retry logic where needed.

### Common Compose Networking Problems

- Incorrect database hostname.
- Services are not on the same network.
- Database is still initializing.
- Incorrect database port.
- Container DNS or network configuration problem.
- Application is trying to connect to its own localhost.

### Troubleshooting Commands

```bash
sudo docker compose ps
```

```bash
sudo docker network ls
```

```bash
sudo docker compose logs employee-api
```

```bash
sudo docker compose logs mysql
```

```bash
sudo docker inspect CONTAINER_NAME
```

Do not restart or recreate production containers simply because connectivity fails. First collect the current network and application information.

---

## 15. Understand AWS VPC Networking

AWS VPC provides logically isolated networks for AWS resources.

An EC2 instance uses a network interface associated with a VPC subnet.

### Important AWS Networking Components

| Component | Purpose |
|---|---|
| VPC | Provides the virtual network |
| Subnet | Divides a VPC IP address range |
| Route Table | Controls network routing |
| Internet Gateway | Enables internet communication for appropriately routed public subnets |
| NAT Gateway | Allows resources in private subnets to initiate certain outbound internet connections |
| Security Group | Stateful network access control |
| Network ACL | Stateless subnet-level network access control |
| Elastic IP | Static public IPv4 address for supported resources |

### Example AWS Architecture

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
              Load Balancer
                    |
                    v
            Private App Subnet
                    |
                    v
            Private DB Subnet
```

The actual routes, traffic rules, and subnet placement must be configured correctly.

### Important

A subnet is considered public when its route table provides a route to an Internet Gateway.

Having a public IP address alone does not guarantee internet connectivity.

### Common AWS Connectivity Problems

- Incorrect Security Group rules.
- Incorrect route table.
- Network ACL blocking traffic.
- Missing Internet Gateway route.
- Incorrect NAT Gateway configuration.
- Missing public IP where required.
- Host firewall blocking traffic.
- Application listening on the wrong interface.

---

## 16. Understand AWS Security Groups and Network ACLs

Security Groups and Network ACLs control network traffic at different levels.

### Security Groups

Security Groups are stateful.

They allow traffic according to configured rules.

Return traffic for an allowed connection is automatically permitted by connection tracking.

### Network ACLs

Network ACLs are stateless.

They evaluate inbound and outbound traffic independently.

For some connections, return traffic must be allowed through separate rules.

### Comparison

| Security Groups | Network ACLs |
|---|---|
| Stateful | Stateless |
| Associated with network interfaces | Associated with subnets |
| Supports allow rules | Supports allow and deny rules |
| Return traffic is automatically tracked | Return traffic must be permitted by applicable rules |

### Example

An EC2 instance accepts HTTPS traffic.

To establish connectivity, review:

1. Security Group inbound rules.
2. Security Group outbound rules.
3. Subnet Network ACL rules.
4. Route tables.
5. Linux firewall.
6. Application listening port.

Do not investigate only the Security Group and ignore the rest of the network path.

---

## 17. Troubleshoot AWS EC2 Connectivity

Suppose an application runs on an EC2 instance using port 8080.

A remote client cannot connect.

Follow this investigation.

### Step 1: Check Application Status

```bash
sudo systemctl status myapp
```

### Step 2: Check Listening Ports

```bash
sudo ss -tulnp | grep ':8080'
```

### Step 3: Check Application Locally

```bash
curl -i http://127.0.0.1:8080/health
```

### Step 4: Check the Instance IP

```bash
ip addr
```

### Step 5: Check Routes

```bash
ip route
```

### Step 6: Check Linux Firewall

```bash
sudo ufw status verbose
```

### Step 7: Review AWS Security Group

Check whether the appropriate source is allowed to access the application port.

### Step 8: Review Network ACL

Verify inbound and outbound rules, including return traffic requirements.

### Step 9: Review Subnet Route Table

Check whether the subnet has the required route for the intended connectivity.

### Step 10: Review Application Logs

```bash
sudo journalctl -u myapp -n 100
```

### Important

A service that works locally but cannot be accessed remotely may have a binding or network access issue.

A service that does not work locally requires investigation before cloud networking is considered the root cause.

---

## 18. Understand TLS and HTTPS Troubleshooting

TLS provides encrypted communication between clients and servers.

HTTPS uses HTTP over TLS.

Common TLS troubleshooting areas include:

- Expired certificates.
- Invalid certificate chains.
- Incorrect hostnames.
- Untrusted certificate authorities.
- Unsupported protocol settings.
- TLS handshake failures.

### 18.1 Check HTTPS Response

```bash
curl -Iv https://example.com
```

This displays connection and TLS-related details.

### 18.2 Inspect a TLS Certificate

```bash
openssl s_client -connect example.com:443 -servername example.com
```

This displays TLS connection information and the presented certificate chain.

Press `Ctrl + C` to exit.

### 18.3 Check Certificate Dates

```bash
echo | openssl s_client \
  -connect example.com:443 \
  -servername example.com 2>/dev/null |
  openssl x509 -noout -dates
```

### 18.4 Check Certificate Subject and Issuer

```bash
echo | openssl s_client \
  -connect example.com:443 \
  -servername example.com 2>/dev/null |
  openssl x509 -noout -subject -issuer
```

### Important

A successful TLS handshake does not necessarily prove that the application is working correctly.

Check certificate validation, hostname matching, HTTP response, and application health separately.

Do not routinely bypass TLS verification using insecure options in production troubleshooting.

---

## 19. Monitor Network Performance

Network performance affects how quickly applications communicate.

Useful areas to investigate:

- Packet loss.
- Latency.
- Throughput.
- Connection failures.
- Retransmissions.
- Interface errors.
- DNS delays.

### 19.1 Check Interface Statistics

```bash
ip -s link
```

Review dropped packets and errors.

### 19.2 Check TCP Statistics

```bash
ss -s
```

This displays a summary of socket statistics.

### 19.3 Check Network Routes

```bash
ip route
```

### 19.4 Check Path to a Destination

If tracepath is installed:

```bash
tracepath example.com
```

Alternatively, if traceroute is installed:

```bash
traceroute example.com
```

Intermediate routers may not respond to these probes, so missing responses do not automatically prove packet loss.

### 19.5 Inspect Network Traffic

If tcpdump is installed:

```bash
sudo tcpdump -i any -nn port 8080
```

This captures traffic involving port 8080 on available interfaces.

Press `Ctrl + C` to stop.

### Important

Packet captures may contain sensitive information.

Capture only what is necessary, use suitable permissions, protect the output, and follow organizational security policies.

---

## 20. Common DevOps Networking Troubleshooting Scenarios

### Scenario 1: Application Cannot Connect to MySQL

Error:

```text
ECONNREFUSED 127.0.0.1:3306
```

### Confirmed Information

The connection attempt to `127.0.0.1` on TCP port 3306 was refused.

### Possible Causes

- No service is listening on that address and port.
- MySQL is listening on another interface.
- Application database host is incorrect.
- A firewall is actively rejecting the connection.
- The database service is unavailable.
- The application is running inside a separate container.

### Investigation

Check the listener:

```bash
sudo ss -tulnp | grep ':3306'
```

Check the database service if it runs on the host:

```bash
sudo systemctl status mysql
```

If using Docker:

```bash
sudo docker ps
```

Check the application database configuration without exposing credentials.

### Important Docker Detail

When an application runs in one container and MySQL runs in another container:

```text
127.0.0.1
```

inside the application container refers to the application container itself.

The application should normally connect using the MySQL Compose service name or Docker network alias.

A connection error alone does not prove that MySQL is stopped.

---

### Scenario 2: DNS Resolution Fails

Error:

```text
Could not resolve host
```

### Investigation

```bash
getent hosts example.com
```

```bash
cat /etc/resolv.conf
```

If available:

```bash
resolvectl status
```

### Possible Causes

- Incorrect hostname.
- DNS server unavailable.
- DNS routing problem.
- Incorrect resolver configuration.
- Upstream DNS service problem.

Compare DNS resolution with direct IP connectivity when appropriate.

---

### Scenario 3: Connection Refused

Error:

```text
Connection refused
```

### Investigation

Check whether the destination port is listening on the server:

```bash
sudo ss -tulnp
```

Check application service status:

```bash
sudo systemctl status myapp
```

Check application logs:

```bash
sudo journalctl -u myapp -n 100
```

### Possible Causes

- Application not listening.
- Incorrect destination port.
- Incorrect interface binding.
- Firewall actively rejecting the connection.

---

### Scenario 4: Connection Timed Out

Error:

```text
Connection timed out
```

### Investigation

Check the network route:

```bash
ip route
```

Test the destination port:

```bash
nc -vz SERVER_IP 8080
```

Review:

- Firewall rules.
- AWS Security Groups.
- Network ACLs.
- Routing.
- Destination availability.

A timeout does not identify which network control is blocking the connection.

---

### Scenario 5: Docker Containers Cannot Communicate

### Investigation

List containers:

```bash
sudo docker ps
```

List networks:

```bash
sudo docker network ls
```

Inspect the network:

```bash
sudo docker network inspect NETWORK_NAME
```

Inspect container network information:

```bash
sudo docker inspect CONTAINER_NAME
```

### Possible Causes

- Containers use different networks.
- Wrong hostname.
- Incorrect destination port.
- Application binds only to localhost.
- Database is not ready.
- Network alias is incorrect.

Use a shared Docker network and service-name resolution where appropriate.

---

### Scenario 6: Nginx Returns 502 Bad Gateway

### Investigation

Check Nginx:

```bash
sudo systemctl status nginx
```

Check backend application:

```bash
sudo systemctl status myapp
```

Check backend listener:

```bash
sudo ss -tulnp | grep ':8080'
```

Check backend locally:

```bash
curl -i http://127.0.0.1:8080/health
```

Review Nginx error logs:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

### Possible Causes

- Backend application is unavailable.
- Upstream hostname is wrong.
- Backend port is incorrect.
- Application listens on a different interface.
- Nginx cannot reach the backend.

---

### Scenario 7: Application Works Locally but Not Remotely

### Investigation

Check application binding:

```bash
sudo ss -tulnp | grep ':8080'
```

Check local connectivity:

```bash
curl -i http://127.0.0.1:8080/health
```

Check firewall:

```bash
sudo ufw status verbose
```

Review cloud network controls if applicable.

### Possible Causes

- Application is bound only to localhost.
- Host firewall blocks external traffic.
- Security Group does not permit the connection.
- Network ACL or route configuration prevents traffic.

---

## 21. A Systematic Network Troubleshooting Method

When a network problem occurs, follow this sequence.

### Step 1: Identify the Source and Destination

Record:

- Source system.
- Destination system.
- Source IP.
- Destination IP or hostname.
- Destination port.
- Protocol.
- Error message.

### Step 2: Check Name Resolution

```bash
getent hosts DESTINATION_HOSTNAME
```

### Step 3: Check Routing

```bash
ip route get DESTINATION_IP
```

### Step 4: Check Destination Service

On the destination server, where access is available:

```bash
sudo ss -tulnp
```

### Step 5: Test the Required Port

```bash
nc -vz DESTINATION_IP PORT
```

### Step 6: Test the Application Protocol

For HTTP:

```bash
curl -v --max-time 5 http://DESTINATION_HOSTNAME:PORT/
```

For HTTPS:

```bash
curl -Iv --max-time 5 https://DESTINATION_HOSTNAME/
```

### Step 7: Review Network Controls

Check:

- Linux firewall.
- Cloud Security Groups.
- Network ACLs.
- Route tables.
- VPN configuration.
- Container network configuration.

### Step 8: Review Application Logs

```bash
sudo journalctl -u SERVICE_NAME -n 100
```

### Step 9: Verify the Result

Repeat the original connectivity test after an approved change.

### Step 10: Document the Finding

Record:

- Confirmed facts.
- Possible causes investigated.
- Root cause, if established.
- Changes performed.
- Verification result.

This approach helps avoid unnecessary configuration changes.

---

## 22. Practical Lab: Linux Network Troubleshooting

Run these commands on your Ubuntu environment.

The exercises are mainly for inspection and testing.

### Step 1: Check IP Addresses

```bash
ip addr
```

### Step 2: Check Interfaces

```bash
ip link
```

### Step 3: Check Routing

```bash
ip route
```

### Step 4: Check Default Gateway

```bash
ip route show default
```

### Step 5: Check DNS Resolution

```bash
getent hosts example.com
```

### Step 6: Check DNS Configuration

```bash
cat /etc/resolv.conf
```

### Step 7: Check Listening Ports

```bash
sudo ss -tulnp
```

### Step 8: Check TCP Connections

```bash
ss -tnp
```

### Step 9: Test Network Connectivity

```bash
ping -c 4 8.8.8.8
```

### Step 10: Test HTTPS Connectivity

```bash
curl -Iv --max-time 5 https://example.com
```

### Step 11: Test TCP Port Connectivity

If netcat is installed:

```bash
nc -vz example.com 443
```

### Step 12: Check Firewall Status

```bash
sudo ufw status verbose
```

### Step 13: Check Network Statistics

```bash
ip -s link
```

### Step 14: Check Socket Summary

```bash
ss -s
```

### Step 15: Review Network-Related Logs

```bash
sudo journalctl -k -n 100
```

### Lab Questions

1. Which IP addresses are assigned to the system?
2. Which network interfaces are available?
3. What is the default gateway?
4. Which DNS resolver is configured?
5. Can the system resolve `example.com`?
6. Which TCP and UDP ports are listening?
7. Can the system reach an external IP?
8. Can the system establish an HTTPS connection?
9. Is UFW active?
10. Are there interface errors or dropped packets?
11. What is the current TCP socket summary?
12. Which network-related kernel messages are present?

---

## 23. Best Practices for DevOps Networking

Follow these practices:

- Understand IP addressing and subnetting.
- Know how Linux routing works.
- Troubleshoot DNS independently.
- Verify that applications listen on the expected interface.
- Check ports before changing firewall rules.
- Understand TCP and UDP.
- Use `ss` instead of relying on older networking tools.
- Understand Docker networking.
- Use service names for communication between containers on suitable Docker networks.
- Understand AWS VPC routes, Security Groups, and Network ACLs.
- Verify the complete network path.
- Protect TLS certificates and private keys.
- Monitor interface errors and network performance.
- Use packet captures only when necessary and protect the captured data.
- Separate confirmed facts from possible causes.
- Verify every network configuration change.

---

## 24. Interview Questions

**1. What is an IP address?**

An IP address identifies a network interface for communication over an IP network.

**2. What is a subnet?**

A subnet is a logical division of an IP network.

**3. What is a default gateway?**

It is the next-hop router used for destinations that do not match more specific routing entries.

**4. What is DNS?**

DNS resolves hostnames into IP addresses and provides other types of name-related records.

**5. How do you check an IP address in Linux?**

```bash
ip addr
```

**6. How do you check Linux routing?**

```bash
ip route
```

**7. How do you check listening ports?**

```bash
sudo ss -tulnp
```

**8. What is the difference between TCP and UDP?**

TCP is connection-oriented and provides ordered, reliable delivery. UDP is connectionless and does not provide the same delivery guarantees.

**9. What is the difference between connection refused and connection timed out?**

Connection refused means the connection was actively rejected. A timeout means the connection did not complete within the allowed time.

**10. What is Docker bridge networking?**

It connects containers through a virtual bridge network and supports communication between attached containers.

**11. Why should containers use service names for communication?**

Docker provides name resolution for containers on user-defined networks, allowing services to communicate without depending on changing container IP addresses.

**12. What is an AWS Security Group?**

It is a stateful virtual firewall associated with supported AWS resources.

**13. What is the difference between a Security Group and a Network ACL?**

Security Groups are stateful and associated with network interfaces. Network ACLs are stateless and associated with subnets.

**14. What is a reverse proxy?**

A reverse proxy receives client requests and forwards them to backend servers.

**15. What is TLS?**

TLS is a protocol that provides encrypted communication and authentication between communicating endpoints.

**16. How do you test a TCP port?**

```bash
nc -vz SERVER_IP PORT
```

**17. How do you troubleshoot DNS resolution?**

Use `getent`, `dig`, or `nslookup`, and inspect resolver configuration and DNS connectivity.

**18. Why can an application work locally but fail remotely?**

Possible causes include localhost-only binding, firewall rules, cloud network controls, routing, or incorrect application port configuration.

**19. What is packet loss?**

Packet loss occurs when network packets fail to reach their destination.

**20. Why should network troubleshooting follow a structured process?**

It helps identify the actual failure point and avoids unnecessary changes to applications, firewalls, and infrastructure.

---

## 25. Key Takeaways

- Linux networking is essential for DevOps infrastructure.
- `ip addr` displays IP addresses.
- `ip route` displays routing information.
- `getent`, `dig`, and `nslookup` help investigate DNS.
- `ss` displays listening sockets and network connections.
- `curl` tests application-level connectivity.
- `nc` tests TCP connectivity.
- TCP and UDP have different communication characteristics.
- Docker containers can communicate through shared networks.
- Docker Compose services can resolve each other using service names.
- AWS VPC networking includes subnets, routes, gateways, Security Groups, and Network ACLs.
- TLS helps secure network communication.
- Network errors must be investigated using evidence.
- A systematic troubleshooting method helps identify the real cause.

**Final takeaway:** A DevOps engineer should be able to trace communication from the application to the destination service, checking DNS, routing, ports, firewalls, container networking, cloud controls, and application health along the way.
