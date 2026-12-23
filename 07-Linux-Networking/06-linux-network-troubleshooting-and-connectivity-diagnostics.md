
# Linux Network Troubleshooting and Connectivity Diagnostics

## 1. What Is Network Troubleshooting?

Network troubleshooting is the process of identifying and resolving problems that prevent systems and applications from communicating over a network.

Common networking problems include:

- Server is unreachable.
- Application connection is refused.
- Connection times out.
- DNS resolution fails.
- Incorrect IP address or gateway.
- Firewall blocks traffic.
- Destination port is not listening.
- Network packet loss.
- High network latency.

As a DevOps engineer, networking troubleshooting is important when managing:

- AWS EC2 instances.
- Application servers.
- Database servers.
- Docker containers.
- Kubernetes clusters.
- Load balancers.
- Jenkins servers.
- Microservices.

---

## 2. Understand Common Network Errors

Before running commands, understand what the error means.

### 1. Connection Refused

Example:

```text
connect ECONNREFUSED 192.168.1.20:8080
```

This generally means the connection attempt was actively refused by the destination or an intermediate network component.

Possible causes:

- No application is listening on the destination port.
- Application is listening on a different address.
- A firewall actively rejects the connection.
- The application service is not running.

### 2. Connection Timed Out

Example:

```text
Connection timed out
```

This means the connection attempt did not receive a response within the allowed time.

Possible causes:

- Firewall silently drops traffic.
- Network route is unavailable.
- Destination server is unreachable.
- Network path has a problem.
- Application or server is overloaded.

### 3. Host Not Found

Example:

```text
Could not resolve host
```

This generally indicates a hostname resolution problem.

Possible causes:

- Incorrect hostname.
- DNS server unavailable.
- Missing DNS record.
- Incorrect DNS configuration.

### 4. No Route to Host

Example:

```text
No route to host
```

This indicates that the system cannot establish a usable network path to the destination, or that network equipment actively reports the destination as unreachable.

Possible causes:

- Missing route.
- Incorrect gateway.
- Network interface problem.
- Firewall or network policy.
- Destination network unavailable.

### Error comparison

| Error | General Meaning |
|---|---|
| Connection refused | Connection was actively refused |
| Connection timed out | No response arrived within the allowed time |
| Host not found | Hostname resolution failed |
| No route to host | Destination network path is unavailable or reported unreachable |
| Network is unreachable | No usable route to the destination network |

Important:

These errors indicate different failure categories. They do not always identify the exact root cause.

Investigate the full network path before deciding on a solution.

---

## 3. Follow a Structured Network Troubleshooting Approach

Do not randomly execute commands.

Follow a logical troubleshooting sequence.

```text
Network Problem
      |
      v
Check Network Interface
      |
      v
Check IP Address
      |
      v
Check Routing Table
      |
      v
Check DNS Resolution
      |
      v
Test Basic Connectivity
      |
      v
Check Destination Port
      |
      v
Check Firewall Rules
      |
      v
Check Application Service
      |
      v
Identify the Actual Cause
      |
      v
Apply the Correct Fix
      |
      v
Verify Connectivity
```

A systematic approach reduces unnecessary changes and helps identify the real problem.

---

## 4. Step 1: Check Network Interface Status

First verify that the network interface exists and is operational.

Display interfaces:

```bash
ip link show
```

Display interfaces in short format:

```bash
ip -br link
```

Example:

```text
lo      UNKNOWN
ens5    UP
```

Display interface details:

```bash
ip addr show
```

Check a particular interface:

```bash
ip addr show ens5
```

Investigate:

- Is the expected interface present?
- Is it administratively enabled?
- Does it have an IP address?
- Is the link operational?

Important:

An interface being UP does not guarantee connectivity to another server or the internet.

---

## 5. Step 2: Check IP Address Configuration

Use:

```bash
ip -br addr
```

Or:

```bash
ip addr show
```

Check:

- IPv4 address.
- IPv6 address.
- Subnet prefix.
- Interface name.

Example:

```text
ens5    UP    172.31.10.25/20
```

This means:

- Interface: `ens5`
- IPv4 address: `172.31.10.25`
- Prefix: `/20`

Check IPv4 addresses only:

```bash
ip -4 addr show
```

Check IPv6 addresses only:

```bash
ip -6 addr show
```

Possible problems:

- No IP address assigned.
- Incorrect subnet.
- Wrong interface configuration.
- Duplicate IP address.
- Unexpected DHCP configuration.

---

## 6. Step 3: Check the Routing Table

Routing determines where network packets should be sent.

Display routes:

```bash
ip route show
```

Display the default route:

```bash
ip route show default
```

Example:

```text
default via 172.31.0.1 dev ens5
172.31.0.0/20 dev ens5 proto kernel scope link
```

This example shows:

- Default gateway: `172.31.0.1`
- Interface: `ens5`
- Directly connected subnet: `172.31.0.0/20`

### Check the route to a particular destination

```bash
ip route get 8.8.8.8
```

This asks Linux which route it would use to reach the specified IP address.

Example output may show:

- Next-hop gateway.
- Network interface.
- Source IP address.

This is useful when a server has multiple network interfaces or routing rules.

Possible problems:

- Missing default route.
- Incorrect gateway.
- Wrong outgoing interface.
- Incorrect routing table.
- Destination network not reachable.

---

## 7. Step 4: Check DNS Resolution

If an application connects using a hostname, verify that the hostname resolves correctly.

Use:

```bash
getent hosts example.com
```

Query DNS directly:

```bash
dig example.com
```

Display a short DNS response:

```bash
dig +short example.com
```

Check configured DNS servers:

```bash
resolvectl status
```

Check local hostname mappings:

```bash
cat /etc/hosts
```

Possible problems:

- Incorrect DNS server.
- Missing DNS record.
- Incorrect hostname.
- Private DNS zone unavailable.
- Incorrect local hosts-file entry.
- DNS connectivity blocked.

Important:

DNS resolution and network connectivity are separate checks.

A hostname can resolve successfully even when the destination server is unreachable.

---

## 8. Step 5: Test Basic Connectivity Using ping

`ping` sends ICMP Echo Request messages and waits for Echo Replies.

It helps test basic IP connectivity.

### Test loopback

```bash
ping -c 4 127.0.0.1
```

This tests local loopback networking.

### Test a remote IP

```bash
ping -c 4 8.8.8.8
```

This tests whether ICMP communication with the destination is possible.

### Test a hostname

```bash
ping -c 4 example.com
```

This also requires hostname resolution.

### Understand ping output

Example:

```text
4 packets transmitted, 4 received, 0% packet loss
```

This indicates that all four ICMP Echo Requests received replies.

Important:

- Ping uses ICMP, not TCP.
- Firewalls may block ICMP.
- A failed ping does not always mean the server is unreachable.
- A successful ping does not prove that SSH, HTTP, or database ports are accessible.

---

## 9. Step 6: Check the Network Path Using traceroute

`traceroute` helps identify the network hops between a source and a destination.

It is useful for investigating where packets may stop receiving responses.

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install traceroute
```

Run:

```bash
traceroute example.com
```

### What is a network hop?

A hop is a router or Layer 3 network device through which a packet passes toward its destination.

Example:

```text
Source Server
      |
      v
Router 1
      |
      v
Router 2
      |
      v
Router 3
      |
      v
Destination Server
```

### Limit the number of hops

```bash
traceroute -m 10 example.com
```

The `-m` option sets the maximum number of hops.

### Use TCP probes

Some networks block the probes used by the default traceroute method.

You can try TCP-based tracing:

```bash
sudo traceroute -T -p 443 example.com
```

This uses TCP probes targeting port 443.

Important:

Some routers do not respond to traceroute probes, so `* * *` does not always mean traffic is blocked or the network is broken.

---

## 10. Step 7: Monitor the Network Path Using mtr

`mtr` combines repeated connectivity measurements with route tracing.

It helps investigate:

- Packet loss.
- Network latency.
- Unresponsive hops.
- Changes in network performance.

Install it:

```bash
sudo apt update
sudo apt install mtr-tiny
```

Run:

```bash
mtr example.com
```

### Display report output

```bash
mtr -r -c 10 example.com
```

Explanation:

- `-r`: Generates report output.
- `-c 10`: Sends ten probe cycles.

### Understand important columns

| Column | Meaning |
|---|---|
| Loss% | Percentage of probes without a response |
| Snt | Number of probes sent |
| Last | Last measured response time |
| Avg | Average response time |
| Best | Lowest response time |
| Wrst | Highest response time |
| StDev | Standard deviation |

Important:

A router may limit or deprioritize responses to diagnostic probes.

Packet loss shown at an intermediate hop does not necessarily mean that the router is dropping normal application traffic.

Investigate end-to-end behaviour before concluding that a particular network hop is responsible.

---

## 11. Step 8: Check TCP Port Connectivity Using nc

`nc` stands for Netcat.

It can help test whether a TCP connection can be established to a destination port.

### General syntax

```bash
nc -vz DESTINATION_IP PORT
```

Example: Test SSH.

```bash
nc -vz 192.168.1.20 22
```

Test HTTP:

```bash
nc -vz 192.168.1.20 80
```

Test HTTPS:

```bash
nc -vz 192.168.1.20 443
```

Test MySQL:

```bash
nc -vz 192.168.1.20 3306
```

Replace the example IP address with the actual destination.

### Install Netcat on Ubuntu

```bash
sudo apt update
sudo apt install netcat-openbsd
```

### What does the result mean?

A successful connection indicates that the TCP connection could be established.

A failure can have several possible causes:

- Destination service is not listening.
- Firewall blocks the connection.
- Incorrect destination IP.
- Network route is unavailable.
- Security group blocks traffic.
- Destination system is unavailable.

Important:

Netcat tests TCP connectivity. It does not verify database credentials or application health.

---

## 12. Step 9: Test Application Connectivity Using curl

`curl` is useful for testing HTTP and HTTPS communication.

### Test a local application

```bash
curl -v http://127.0.0.1:8080
```

### Test a health endpoint

```bash
curl -v http://127.0.0.1:8080/health
```

### Test a remote application

```bash
curl -v http://192.168.1.20:8080
```

### Display HTTP response headers

```bash
curl -I https://example.com
```

### Show detailed connection information

```bash
curl -v https://example.com
```

The verbose output can help investigate:

- DNS resolution.
- TCP connection.
- TLS negotiation.
- HTTP request and response.

Important:

An HTTP response such as 401, 403, or 500 means that an HTTP server responded.

It does not necessarily indicate a network connectivity failure.

---

## 13. Step 10: Check Listening Ports on the Destination Server

If a TCP connection fails, check whether the destination service is listening.

On the destination server:

```bash
sudo ss -tulnp
```

Check a specific port:

```bash
sudo ss -tulnp | grep ':8080'
```

For MySQL:

```bash
sudo ss -tulnp | grep ':3306'
```

Investigate:

- Is the service running?
- Is the port correct?
- Is the application listening on the expected IP address?
- Is it listening only on loopback?
- Is the process healthy?

Example:

```text
127.0.0.1:8080
```

This listener is bound to loopback.

Another server generally cannot connect directly through the destination server's external interface to this listener.

Example:

```text
0.0.0.0:8080
```

This IPv4 listener is bound to all IPv4 interfaces.

Firewall and routing rules still determine remote accessibility.

---

## 14. Step 11: Check Firewall Rules

A firewall can block network communication even when the application is working.

### Check UFW

```bash
sudo ufw status verbose
```

### Check iptables rules

```bash
sudo iptables -L -n -v
```

### Check nftables rules

```bash
sudo nft list ruleset
```

### Check AWS Security Groups

For an EC2 instance, verify:

- Required inbound rules.
- Required outbound rules.
- Correct source addresses.
- Correct destination port.
- Correct security group association.

### Check Network ACLs

Verify:

- Inbound rules.
- Outbound rules.
- Rule ordering.
- Return traffic rules.

Remember:

Security groups are stateful.

Network ACLs are stateless, so both request and response traffic must be permitted.

Important:

Do not disable firewalls simply to test connectivity. Inspect the rules and identify the specific traffic that needs to be permitted.

---

## 15. Step 12: Check Network Traffic Using tcpdump

`tcpdump` captures and displays network packets.

It is useful when other commands are not enough to identify where communication is failing.

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install tcpdump
```

### Display available interfaces

```bash
sudo tcpdump -D
```

### Capture traffic on an interface

```bash
sudo tcpdump -i ens5
```

Replace `ens5` with the actual interface name.

### Capture traffic for a specific port

```bash
sudo tcpdump -i ens5 port 8080
```

### Capture TCP traffic for a specific host

```bash
sudo tcpdump -i ens5 host 192.168.1.20 and tcp
```

### Capture traffic for MySQL port 3306

```bash
sudo tcpdump -i ens5 port 3306
```

### Limit the number of packets

```bash
sudo tcpdump -i ens5 -c 20 port 8080
```

The `-c 20` option stops capture after 20 packets.

### Write captured packets to a file

```bash
sudo tcpdump -i ens5 -w network-capture.pcap
```

### Read a capture file

```bash
sudo tcpdump -r network-capture.pcap
```

Important:

- Packet captures can contain sensitive information.
- Protect capture files.
- Capture only the required traffic.
- Use appropriate filters.
- Avoid collecting unnecessary production traffic.

---

## 16. Understand What tcpdump Can Reveal

Suppose an application sends a TCP connection request to a database.

A simplified TCP communication sequence is:

```text
Application Server
       |
       | SYN
       v
Database Server
       |
       | SYN-ACK
       v
Application Server
       |
       | ACK
       v
TCP Connection Established
```

### Case 1: TCP handshake succeeds

You may observe:

- SYN
- SYN-ACK
- ACK

This indicates that the TCP connection was established.

### Case 2: Connection is refused

You may observe:

- SYN
- RST or RST-ACK

This commonly indicates an active refusal.

### Case 3: No response

You may observe:

- SYN
- Retransmitted SYN packets
- No response

This can indicate packet filtering, routing problems, destination unavailability, or other network issues.

Important:

Packet observations provide evidence, but they must be interpreted along with server, application, and firewall information.

---

## 17. Step 13: Check TLS and HTTPS Connectivity

Sometimes the TCP connection works, but HTTPS communication fails.

Possible reasons:

- Invalid certificate.
- Certificate hostname mismatch.
- Expired certificate.
- TLS protocol incompatibility.
- Incorrect certificate chain.
- TLS negotiation failure.

### Check HTTPS using curl

```bash
curl -v https://example.com
```

### Inspect the TLS certificate using OpenSSL

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Explanation:

- `s_client`: Starts an OpenSSL client session.
- `-connect`: Specifies the destination host and port.
- `-servername`: Sends the hostname using Server Name Indication (SNI).

The connection output helps inspect:

- TLS handshake.
- Certificate chain.
- Protocol information.
- Verification results.

Press `Ctrl+C` to exit.

### Display the certificate dates

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -dates
```

This displays the certificate's validity dates when a certificate is successfully received.

Important:

A successful TCP connection to port 443 does not guarantee that the TLS handshake or HTTPS request will succeed.

---

## 18. Common Network Troubleshooting Commands

### Check interfaces

```bash
ip link show
ip -br addr
```

### Check routing

```bash
ip route show
```

### Check route to a destination

```bash
ip route get 8.8.8.8
```

### Check DNS

```bash
getent hosts example.com
dig example.com
```

### Test basic connectivity

```bash
ping -c 4 8.8.8.8
```

### Trace network path

```bash
traceroute example.com
```

### Monitor network path

```bash
mtr -r -c 10 example.com
```

### Test a TCP port

```bash
nc -vz DESTINATION_IP PORT
```

### Test an application

```bash
curl -v http://DESTINATION_IP:PORT
```

### Check listening sockets

```bash
sudo ss -tulnp
```

### Capture packets

```bash
sudo tcpdump -i ens5 port 8080
```

### Inspect firewall rules

```bash
sudo ufw status verbose
sudo iptables -L -n -v
```

---

## 19. Practical DevOps Scenario 1

### Scenario: Application Cannot Connect to a Remote MySQL Database

You deployed an application on an Ubuntu EC2 instance.

The application connects to a MySQL database on another server.

The error is:

```text
connect ECONNREFUSED 10.0.2.20:3306
```

Your task is to identify the actual cause.

### Step 1: Check the database hostname resolution

If the application uses a hostname:

```bash
getent hosts mysql.example.internal
```

If the application already uses an IP address, DNS resolution is not needed for that connection.

### Step 2: Check the route

```bash
ip route get 10.0.2.20
```

This shows which interface and source address Linux would use.

### Step 3: Test TCP connectivity

```bash
nc -vz 10.0.2.20 3306
```

Record the actual result.

### Step 4: Check the database server listener

On the database server:

```bash
sudo ss -tulnp | grep ':3306'
```

Check which address MySQL is listening on.

### Step 5: Check the database service

On the database server:

```bash
systemctl status mysql
```

The service name can differ depending on the database installation.

### Step 6: Check host firewall rules

```bash
sudo ufw status verbose
```

Also inspect applicable firewall rules.

### Step 7: Check AWS network controls

Verify:

- Application server security group outbound rules.
- Database server security group inbound rules.
- Network ACLs.
- VPC routes.
- Private IP connectivity.

### Step 8: Capture packets if required

On the database server:

```bash
sudo tcpdump -i any port 3306
```

Observe whether connection attempts arrive.

### Step 9: Identify the actual cause

Possible causes include:

- MySQL is not running.
- MySQL is listening on loopback only.
- Incorrect database IP or port.
- Firewall actively rejects the connection.
- Database service is not accepting connections.

Do not assume the cause based only on `ECONNREFUSED`.

### Step 10: Verify after the fix

From the application server:

```bash
nc -vz 10.0.2.20 3306
```

Then verify the actual application-to-database connection.

---

## 20. Practical DevOps Scenario 2

### Scenario: Website Is Not Accessible on an EC2 Instance

You deployed Nginx on an Ubuntu EC2 instance.

Users report that the website is unavailable.

### Step 1: Check the Nginx service

```bash
systemctl status nginx
```

### Step 2: Check the listening port

```bash
sudo ss -tulnp | grep ':80'
```

### Step 3: Test locally

```bash
curl -I http://127.0.0.1
```

### Step 4: Check the private IP

```bash
ip -br addr
```

### Step 5: Test using the private IP

```bash
curl -I http://PRIVATE_IP
```

Replace `PRIVATE_IP` with the actual private IP address.

### Step 6: Check UFW

```bash
sudo ufw status verbose
```

### Step 7: Check AWS Security Group

Confirm that HTTP traffic is allowed from the intended source.

### Step 8: Check Network ACLs and routing

Verify whether network traffic can reach the EC2 instance and whether return traffic is allowed.

### Step 9: Test from an external authorized system

```bash
curl -v http://PUBLIC_IP
```

Replace `PUBLIC_IP` with the actual public IP address or use the configured domain.

### Step 10: Identify the actual cause

Possible causes:

- Nginx is stopped.
- Nginx is listening on the wrong interface.
- Host firewall blocks port 80.
- AWS security group blocks HTTP.
- Incorrect route or network ACL.
- Application or web server configuration issue.

### Step 11: Verify the website

Check the HTTP response and Nginx logs after the correction.

The goal is to verify the full path from the client to the application.

---

## 21. Network Troubleshooting Best Practices

As a DevOps engineer, follow these practices:

1. Start with the exact error message.
2. Confirm the source and destination addresses.
3. Check interface status and IP configuration.
4. Check the routing table.
5. Test DNS separately from connectivity.
6. Check the destination port.
7. Verify the application listener.
8. Inspect firewall rules at every relevant layer.
9. Use packet capture when necessary.
10. Avoid changing multiple settings at the same time.
11. Record the results of each test.
12. Verify the application after fixing the problem.

Important:

Do not treat every network problem as a firewall problem.

A connection failure can originate from DNS, routing, the application, the destination service, or the network itself.

---

## 22. Important Commands Summary

| Command | Purpose |
|---|---|
| `ip -br addr` | Display IP addresses |
| `ip link show` | Check interfaces |
| `ip route show` | Display routing table |
| `ip route get IP` | Check the route to a destination |
| `getent hosts DOMAIN` | Test system hostname resolution |
| `dig DOMAIN` | Query DNS |
| `ping -c 4 IP` | Test ICMP connectivity |
| `traceroute DOMAIN` | Explore network path |
| `mtr -r -c 10 DOMAIN` | Monitor network path |
| `nc -vz IP PORT` | Test TCP port connectivity |
| `curl -v URL` | Test application-level communication |
| `sudo ss -tulnp` | Display listening sockets |
| `sudo lsof -i :PORT` | Identify processes using a port |
| `sudo tcpdump -i any port PORT` | Capture traffic on a port |
| `sudo ufw status verbose` | Check UFW rules |
| `sudo iptables -L -n -v` | Inspect iptables rules |
| `openssl s_client -connect HOST:443 -servername HOST` | Inspect TLS connectivity |

---

## 23. Practical Exercises

### Exercise 1: Basic Network Diagnostics

Run:

```bash
ip -br addr
ip route show
ping -c 4 127.0.0.1
```

Answer:

1. What is your main network interface?
2. What is its IP address?
3. What is the default gateway?
4. What does a successful loopback ping prove?

### Exercise 2: DNS and Connectivity

Run:

```bash
getent hosts example.com
dig example.com
ping -c 4 example.com
```

Answer:

1. Does the hostname resolve?
2. Does ping receive replies?
3. Can DNS work even when ping fails?
4. Why should DNS and ICMP be tested separately?

### Exercise 3: Trace Network Paths

Run:

```bash
traceroute example.com
```

If installed, also run:

```bash
mtr -r -c 10 example.com
```

Answer:

1. What is a network hop?
2. What does packet loss mean?
3. Why might an intermediate router not respond?
4. Why should intermediate-hop loss not automatically be treated as end-to-end packet loss?

### Exercise 4: Test TCP Connectivity

Choose a known service and test:

```bash
nc -vz example.com 443
```

Answer:

1. Was the TCP connection established?
2. Which port was tested?
3. Does this test verify the full application response?
4. What else could you check using curl?

### Exercise 5: Explore Packet Capture

On a system and network you are authorized to inspect:

```bash
sudo tcpdump -D
```

Then:

```bash
sudo tcpdump -i any -c 10 port 443
```

Answer:

1. What is packet capture?
2. What does `-i any` mean?
3. What does `-c 10` mean?
4. Why should packet capture files be protected?

Only capture traffic you are authorized to inspect.

### Exercise 6: Troubleshooting an Application

Imagine your application reports:

```text
Connection timed out
```

Write down the commands you would use to check:

1. Network interface.
2. IP address.
3. Routing.
4. DNS.
5. Destination port.
6. Firewall.
7. Application listener.
8. Packet flow.

Explain what each result would tell you.

---

## 24. Interview Questions and Answers

### Q1. What is network troubleshooting?

It is the process of identifying and resolving network communication problems.

### Q2. What is the purpose of ping?

`ping` tests IP connectivity using ICMP Echo messages.

### Q3. What is traceroute?

`traceroute` helps identify the network hops between a source and a destination.

### Q4. What is mtr?

`mtr` combines repeated network measurements with route tracing to help investigate latency and packet loss.

### Q5. What is the purpose of Netcat?

Netcat can test TCP connectivity and perform other network communication tasks.

### Q6. What is the difference between ping and nc?

`ping` tests ICMP connectivity.

`nc -vz` can test whether a TCP connection can be established to a specific port.

### Q7. What is the purpose of tcpdump?

`tcpdump` captures and displays network packets for troubleshooting and analysis.

### Q8. How do you identify the route to a destination?

```bash
ip route get DESTINATION_IP
```

### Q9. What does Connection Refused mean?

The connection attempt was actively refused by the destination or a network component.

### Q10. What does Connection Timed Out mean?

A response was not received within the configured time limit.

### Q11. What does No Route to Host mean?

The network path is unavailable or a network component reported the destination as unreachable.

### Q12. Can ping fail while an application works?

Yes. ICMP may be blocked while TCP or UDP application traffic is permitted.

### Q13. Can a TCP port be reachable while an application is unhealthy?

Yes. The application may accept TCP connections but return application errors or fail to complete its work.

### Q14. Why is tcpdump useful?

It helps observe packets and investigate where communication may be failing.

### Q15. How do you troubleshoot an inaccessible website?

Check:
- Web server status.
- Listening ports.
- Local application response.
- IP configuration.
- Firewall rules.
- AWS security groups.
- Network ACLs.
- Routing.
- Remote connectivity.

### Q16. Why should you check DNS separately?

Because hostname resolution and network connectivity are different operations. A hostname can resolve successfully while the destination remains unreachable.

### Q17. What is a TCP handshake?

It is the process used by TCP to establish a connection using SYN, SYN-ACK, and ACK messages.

### Q18. What is the purpose of openssl s_client?

It helps test TLS connections and inspect certificate and handshake information.

---

## 25. Key Takeaways

- Network troubleshooting should follow a systematic process.
- `ip addr` checks IP configuration.
- `ip route` checks routing.
- `getent` and `dig` help investigate DNS.
- `ping` tests ICMP connectivity.
- `traceroute` and `mtr` investigate network paths.
- `nc` tests TCP port connectivity.
- `curl` tests application-level communication.
- `ss` identifies listening sockets and network connections.
- `tcpdump` captures packets for detailed analysis.
- `openssl s_client` helps investigate TLS connections.
- Connection refused and connection timeout indicate different failure conditions.
- Firewall, routing, DNS, and application problems must be investigated separately.
- Verify the application after applying a fix.

**Next Topic:** Linux Network Configuration and Troubleshooting in AWS VPC.
