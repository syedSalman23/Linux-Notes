
# Linux Ports, Sockets, and Network Connections

## 1. What Is a Network Port?

A network port is a logical communication endpoint used by applications and services.

Ports help the operating system identify which application or service should receive incoming network traffic.

Example:

A Linux server runs multiple services:

```text
Linux Server
     |
     |-- SSH       : Port 22
     |
     |-- HTTP      : Port 80
     |
     |-- HTTPS     : Port 443
     |
     |-- MySQL     : Port 3306
     |
     |-- Node.js   : Port 3000
     |
     |-- Spring    : Port 8080
```

Each service can use a different port.

As a DevOps engineer, understanding ports is important for:

- Application deployment.
- Database connectivity.
- Firewall configuration.
- Docker networking.
- Kubernetes services.
- Troubleshooting connection errors.
- Configuring load balancers.

---

## 2. What Is a Port Number?

A port number identifies a communication endpoint within a transport protocol.

TCP and UDP each have their own port-number space.

Port numbers range from 0 to 65535.

They are generally divided into three categories:

| Range | Category | Purpose |
|---|---|---|
| 0–1023 | Well-known ports | Common standard services |
| 1024–49151 | Registered ports | Registered application services |
| 49152–65535 | Dynamic/private ports | Commonly used for temporary client connections |

The operating system may use a configurable range for automatically allocated local ports.

Check the Linux ephemeral port range:

```bash
cat /proc/sys/net/ipv4/ip_local_port_range
```

Example output:

```text
32768 60999
```

The actual range depends on system configuration.

---

## 3. Common Network Ports

As a DevOps engineer, you should recognize commonly used ports.

| Port | Protocol | Service |
|---|---|---|
| 20 | TCP | FTP data |
| 21 | TCP | FTP control |
| 22 | TCP | SSH |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67 | UDP | DHCP server |
| 68 | UDP | DHCP client |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | Common application HTTP port |
| 9090 | TCP | Common Prometheus server port |
| 3000 | TCP | Common development application port |

Important:

These are common default or conventional ports. Applications can often be configured to use different ports.

---

## 4. What Is TCP?

TCP stands for Transmission Control Protocol.

TCP is a connection-oriented transport protocol.

It provides:

- Reliable data delivery.
- Ordered data delivery.
- Error detection.
- Retransmission of lost data.
- Flow control.

Example applications and protocols commonly using TCP:

- SSH
- HTTP
- HTTPS
- MySQL
- PostgreSQL

### Simple TCP communication

```text
Client
   |
   | TCP Connection Request
   v
Server
   |
   | Connection Accepted
   v
Data Exchange
   |
   v
Connection Closed
```

TCP establishes a connection before normal application data is exchanged.

---

## 5. What Is UDP?

UDP stands for User Datagram Protocol.

UDP is a connectionless transport protocol.

It does not provide the same built-in delivery guarantees as TCP.

Characteristics:

- Lower protocol overhead.
- No TCP-style connection establishment.
- No built-in guarantee of delivery.
- No built-in guarantee that packets arrive in order.

Common uses include:

- DNS queries.
- DHCP.
- Network time synchronization.
- Voice and video applications.
- Real-time communication.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Delivery guarantee | Reliable delivery mechanisms | No built-in delivery guarantee |
| Ordering | Maintains ordered delivery | No built-in ordering |
| Retransmission | Supported | Not provided by UDP itself |
| Common uses | SSH, HTTP, databases | DNS, DHCP, NTP, streaming |

Important:

UDP is not automatically faster or better than TCP for every application. The choice depends on the application's requirements.

---

## 6. What Is a Socket?

A socket is a communication endpoint used by applications to exchange data.

A network socket is commonly associated with:

- Transport protocol.
- Local IP address.
- Local port.
- Remote IP address.
- Remote port.

Example:

```text
Client
IP: 192.168.1.10
Port: 50000
       |
       |
       v
Server
IP: 192.168.1.20
Port: 8080
```

The client uses a local port to communicate with the server's listening port.

A socket is not the same thing as a port.

A port number is one part of the network endpoint information.

### Common socket types

1. TCP sockets.
2. UDP sockets.
3. Unix domain sockets.

Unix domain sockets allow processes on the same system to communicate without using an IP network.

Example Unix socket path:

```text
/run/docker.sock
```

---

## 7. What Is a Listening Port?

A listening socket is a socket waiting for incoming connection requests or data.

For a TCP server, the application binds to a local address and port and listens for connections.

Example:

A web application listens on port 8080.

```text
Linux Server
     |
     v
Application
     |
     v
Listening on TCP 8080
     |
     v
Waiting for Client Connections
```

A client can attempt to connect to that port.

Important:

A service listening on a port does not automatically mean that it is accessible from other computers.

The listening address, routing, and firewall rules also matter.

---

## 8. What Is the ss Command?

`ss` stands for Socket Statistics.

It is a Linux utility used to inspect network sockets and connections.

It is commonly used instead of the older `netstat` command.

### Display TCP listening sockets

```bash
sudo ss -tln
```

Options:

- `-t`: TCP sockets.
- `-l`: Listening sockets.
- `-n`: Numeric addresses and ports.

### Display UDP sockets

```bash
sudo ss -uln
```

### Display TCP and UDP listening sockets

```bash
sudo ss -tuln
```

### Display listening ports with process information

```bash
sudo ss -tulnp
```

The `-p` option displays process information when permissions and process details are available.

Example output:

```text
Netid State  Local Address:Port  Process
tcp   LISTEN 0.0.0.0:22         sshd
tcp   LISTEN 0.0.0.0:80         nginx
tcp   LISTEN 127.0.0.1:3306     mysqld
```

This is illustrative output.

### Check a specific port

```bash
sudo ss -tulnp | grep ':8080'
```

This helps identify a socket using port 8080.

---

## 9. Understand Listening Addresses

The address on which an application listens is very important.

### 1. 127.0.0.1

Example:

```text
127.0.0.1:8080
```

The application listens only on the IPv4 loopback interface.

It can normally be accessed from the same network namespace, but not directly through the server's external network interface.

### 2. 0.0.0.0

Example:

```text
0.0.0.0:8080
```

The application listens on all IPv4 interfaces.

This can allow connections through different IPv4 interface addresses, subject to routing and firewall rules.

### 3. Specific IP address

Example:

```text
192.168.1.20:8080
```

The application listens on that specific local address.

### 4. IPv6 wildcard address

Example:

```text
[::]:8080
```

The application listens on the IPv6 wildcard address.

Whether it also accepts IPv4 connections depends on the system and socket configuration.

### Important comparison

| Address | Meaning |
|---|---|
| `127.0.0.1` | IPv4 loopback only |
| `0.0.0.0` | All IPv4 interfaces |
| `192.168.1.20` | Specific IPv4 address |
| `::1` | IPv6 loopback |
| `[::]` | IPv6 wildcard address |

DevOps example:

If an application listens only on `127.0.0.1:8080`, another server may not be able to connect to it through the server's private IP.

Check the listener before changing firewall rules.

---

## 10. What Is netstat?

`netstat` is an older networking utility used to display network connections, routing information, and network statistics.

It has largely been replaced by the `ss` command on modern Linux systems.

Install it on Ubuntu if needed:

```bash
sudo apt update
sudo apt install net-tools
```

### Display listening TCP and UDP ports

```bash
sudo netstat -tuln
```

### Display process information

```bash
sudo netstat -tulnp
```

### Display TCP connections

```bash
netstat -ant
```

### Display routing table

```bash
netstat -rn
```

For modern Linux troubleshooting, prefer:

```bash
ip route show
```

and:

```bash
ss -tuln
```

---

## 11. How to Identify Which Process Is Using a Port

Scenario:

You try to start an application on port 8080.

But you receive:

```text
Error: listen EADDRINUSE: address already in use :::8080
```

This means the application cannot bind to the requested address and port because the address is already in use.

### Method 1: Use ss

```bash
sudo ss -tulnp | grep ':8080'
```

This displays matching listening sockets and associated process details when available.

### Method 2: Use lsof

```bash
sudo lsof -i :8080
```

This shows processes using port 8080.

To look specifically for TCP listeners:

```bash
sudo lsof -iTCP:8080 -sTCP:LISTEN -n -P
```

### Method 3: Use fuser

```bash
sudo fuser -v 8080/tcp
```

This identifies processes using the specified TCP port.

### Check the process

If the command shows PID 1234:

```bash
ps -fp 1234
```

Replace `1234` with the actual PID.

### Important

Do not immediately kill the process.

First identify:

- Which application is running?
- Is it a production service?
- Is it managed by systemd?
- Is another deployment already using the port?
- Can the new application use another port?

---

## 12. What Is a Network Connection?

A network connection represents communication between endpoints.

For TCP, an established connection is identified by information including:

- Source IP address.
- Source port.
- Destination IP address.
- Destination port.

Example:

```text
Client
192.168.1.10:50000
       |
       v
Server
192.168.1.20:8080
```

A server can have many simultaneous TCP connections to the same listening port.

### Display all TCP connections

```bash
ss -tan
```

### Display established TCP connections

```bash
ss -tan state established
```

### Display listening TCP sockets

```bash
ss -tln
```

### Display connections with process information

```bash
sudo ss -tanp
```

Important:

UDP sockets do not use TCP connection states in the same way. A UDP socket can send and receive datagrams without establishing a TCP-style connection.

---

## 13. Important TCP Connection States

Linux reports different TCP states.

| State | Meaning |
|---|---|
| LISTEN | Waiting for incoming connections |
| ESTAB | Connection is established |
| SYN-SENT | Connection request has been sent |
| SYN-RECV | Connection request has been received |
| FIN-WAIT-1 | Waiting for connection termination to progress |
| FIN-WAIT-2 | Waiting for the peer to close its side |
| TIME-WAIT | Waiting before the connection is fully released |
| CLOSE-WAIT | Peer has closed its side; local application has not completed closing |
| CLOSED | No active connection |

### Check listening sockets

```bash
ss -tan state listening
```

### Check established connections

```bash
ss -tan state established
```

### Check TIME-WAIT connections

```bash
ss -tan state time-wait
```

### Check CLOSE-WAIT connections

```bash
ss -tan state close-wait
```

### What does TIME-WAIT mean?

TIME-WAIT is a normal TCP state used after connection termination.

It helps ensure that delayed packets from an older connection do not interfere with a later connection using the same endpoint combination.

A small number of TIME-WAIT connections is normal.

### What does CLOSE-WAIT mean?

CLOSE-WAIT occurs after the remote side has closed its connection, while the local application has not yet completed closing its socket.

A large and continuously increasing number of CLOSE-WAIT sockets may indicate an application that is not closing connections properly.

Investigate the process and application behaviour rather than immediately changing kernel settings.

---

## 14. What Is a Port Conflict?

A port conflict occurs when an application cannot bind to an address and port because it is already being used or because the requested bind configuration is incompatible with an existing socket.

Example:

Application A listens on:

```text
0.0.0.0:8080
```

Application B tries to listen on:

```text
0.0.0.0:8080
```

Application B may fail with an address-in-use error.

### Troubleshooting

**Step 1: Check the port**

```bash
sudo ss -tulnp | grep ':8080'
```

**Step 2: Identify the process**

```bash
sudo lsof -i :8080
```

**Step 3: Inspect the process**

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

**Step 4: Check service status**

For a systemd-managed application:

```bash
systemctl status SERVICE_NAME
```

**Step 5: Decide on the solution**

Possible solutions:

- Use another port for the new application.
- Correct an application configuration conflict.
- Investigate an unexpected duplicate process.
- Stop an obsolete service using its proper management procedure.

Do not terminate an unknown process just to make the port available.

---

## 15. What Is a Unix Domain Socket?

A Unix domain socket allows processes on the same Linux system to communicate.

Unlike TCP or UDP network sockets, it does not require an IP address and network port.

Example:

```text
/run/docker.sock
```

Docker clients commonly communicate with the Docker daemon through this socket.

### Display Unix domain sockets

```bash
ss -lx
```

Display process details:

```bash
sudo ss -lxnp
```

### Check a socket file

```bash
ls -l /run/docker.sock
```

Important:

Unix socket permissions matter.

Access to `/run/docker.sock` can provide powerful control over Docker and potentially the host system.

Do not make Docker socket permissions world-writable as a troubleshooting shortcut.

---

## 16. How to Test Port Connectivity Using nc

`nc` stands for Netcat.

It is a command-line networking tool used to test network connections and transfer data.

### Test a TCP port

```bash
nc -vz DESTINATION_IP PORT
```

Example:

```bash
nc -vz 192.168.1.20 3306
```

Explanation:

- `-v`: Verbose output.
- `-z`: Check whether a port is reachable without sending application data.

### Test an HTTP application port

```bash
nc -vz 192.168.1.20 8080
```

### Test a local port

```bash
nc -vz 127.0.0.1 8080
```

### Install Netcat on Ubuntu

```bash
sudo apt update
sudo apt install netcat-openbsd
```

### Important

A successful TCP connection test indicates that a TCP connection could be established.

It does not prove that the application is healthy or returning correct responses.

A failed connection can be caused by:

- No service listening.
- Incorrect destination address.
- Routing failure.
- Firewall restrictions.
- Security group restrictions.
- Network ACL restrictions.
- Host-level security policies.

UDP testing with Netcat is less conclusive because UDP has no TCP-style connection handshake.

---

## 17. Test Application Connectivity Using curl

`curl` is useful for testing HTTP and HTTPS applications.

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
curl -v http://192.168.1.20:8080/health
```

### Display response headers only

```bash
curl -I http://127.0.0.1:8080
```

### Test HTTPS

```bash
curl -v https://example.com
```

Remember:

`curl` tests application-level communication, whereas `nc` can test whether a TCP port accepts a connection.

---

## 18. What Is /etc/services?

Linux provides a file that maps common service names to port numbers and protocols.

The file is:

```text
/etc/services
```

View it:

```bash
cat /etc/services
```

Search for SSH:

```bash
grep -w ssh /etc/services
```

Search for HTTP:

```bash
grep -w http /etc/services
```

Search for MySQL:

```bash
grep -i mysql /etc/services
```

Example entries may look like:

```text
ssh       22/tcp
http      80/tcp
https     443/tcp
mysql     3306/tcp
```

Important:

`/etc/services` is a local name-to-port mapping file.

It does not start services, open firewall rules, or guarantee that a service is listening on a port.

---

## 19. Practical DevOps Scenario

### Scenario: Application Cannot Start Because Port 8080 Is Already in Use

You deployed an application on an Ubuntu EC2 instance.

When starting the application, you receive:

```text
Error: EADDRINUSE: address already in use :::8080
```

Your task is to identify the process using port 8080.

### Step 1: Check listening TCP ports

```bash
sudo ss -tlnp
```

### Step 2: Filter port 8080

```bash
sudo ss -tlnp | grep ':8080'
```

### Step 3: Identify the process

```bash
sudo lsof -iTCP:8080 -sTCP:LISTEN -n -P
```

### Step 4: Inspect the process

```bash
ps -fp PID
```

Replace `PID` with the actual process ID.

### Step 5: Check service status

If the process belongs to a systemd service:

```bash
systemctl status SERVICE_NAME
```

### Step 6: Understand the situation

Possible reasons:

- An older application instance is still running.
- Another service uses port 8080.
- A deployment started two application instances.
- The configured application port is incorrect.

### Step 7: Choose a safe solution

Depending on the investigation:

- Use an available port.
- Correct the deployment configuration.
- Stop an obsolete service using its proper service manager.
- Resolve duplicate application processes.

Do not use `kill -9` as the first action.

### Step 8: Verify the application

```bash
sudo ss -tlnp | grep ':8080'
```

Test the application:

```bash
curl -v http://127.0.0.1:8080/health
```

The goal is to confirm that the correct application is listening and responding.

---

## 20. Practical DevOps Scenario: Remote Database Connection Failure

### Scenario

Your application runs on an Ubuntu EC2 instance.

It needs to connect to a MySQL database on another server.

The database hostname resolves, but the application cannot establish the TCP connection.

### Step 1: Check hostname resolution

```bash
getent hosts mysql.example.internal
```

### Step 2: Check TCP port connectivity

```bash
nc -vz DATABASE_IP 3306
```

Replace `DATABASE_IP` with the actual database server IP.

### Step 3: Check the database server listener

On the database server:

```bash
sudo ss -tlnp | grep ':3306'
```

### Step 4: Check the database listening address

A database listening only on `127.0.0.1:3306` will not accept direct connections through its other network interfaces.

Check the actual MySQL configuration before making changes.

### Step 5: Check firewall and network rules

Investigate:

- Database host firewall.
- AWS security groups.
- Network ACLs.
- VPC routing.
- Database access rules.

### Step 6: Test the application port

From the application server:

```bash
nc -vz DATABASE_IP 3306
```

### Step 7: Investigate the actual result

Possible causes:

- MySQL is not listening.
- MySQL listens only on loopback.
- TCP port 3306 is blocked.
- Routing is incorrect.
- Database host is unavailable.
- Network security rules reject the traffic.

Important:

A listening port does not guarantee remote connectivity. The application server, database server, and intervening network controls must all permit communication.

---

## 21. Important Commands Summary

| Command | Purpose |
|---|---|
| `sudo ss -tuln` | Display listening TCP and UDP sockets |
| `sudo ss -tulnp` | Display listening sockets with process information |
| `ss -tan` | Display TCP sockets |
| `ss -tan state established` | Display established TCP connections |
| `ss -tan state time-wait` | Display TIME-WAIT connections |
| `ss -tan state close-wait` | Display CLOSE-WAIT connections |
| `sudo ss -lxnp` | Display Unix domain sockets and process information |
| `sudo lsof -i :8080` | Find processes using port 8080 |
| `sudo lsof -iTCP:8080 -sTCP:LISTEN -n -P` | Find TCP listeners on port 8080 |
| `sudo fuser -v 8080/tcp` | Identify processes using TCP port 8080 |
| `nc -vz IP PORT` | Test TCP connectivity |
| `curl -v URL` | Test application-level communication |
| `sudo netstat -tulnp` | Display sockets using netstat |
| `cat /proc/sys/net/ipv4/ip_local_port_range` | Display the ephemeral port range |
| `cat /etc/services` | Display service and port mappings |

---

## 22. Practical Exercises

### Exercise 1: Identify Listening Ports

Run:

```bash
sudo ss -tuln
```

Answer:

1. Which TCP ports are listening?
2. Which UDP sockets are shown?
3. What is the difference between TCP and UDP?
4. What does the LISTEN state mean?

### Exercise 2: Identify Processes Using Ports

Run:

```bash
sudo ss -tulnp
```

Answer:

1. Which services are listening?
2. Which process uses SSH port 22?
3. Which process uses port 80, if Nginx or Apache is installed?
4. What does the `-p` option do?

### Exercise 3: Check a Specific Port

Choose a port and run:

```bash
sudo ss -tulnp | grep ':PORT'
```

Replace `PORT` with the port number.

Answer:

1. Is anything listening on the port?
2. Which address is it listening on?
3. Which process owns the listener, if shown?

### Exercise 4: Explore TCP Connection States

Run:

```bash
ss -tan
```

Then:

```bash
ss -tan state established
```

And:

```bash
ss -tan state time-wait
```

Answer:

1. What is ESTAB?
2. What is TIME-WAIT?
3. Why might TIME-WAIT connections be visible after web requests?

### Exercise 5: Test Application Connectivity

If you have a local application listening on a port, test it:

```bash
nc -vz 127.0.0.1 PORT
curl -v http://127.0.0.1:PORT
```

Replace `PORT` with the actual application port.

Answer:

1. What does Netcat test?
2. What does curl test?
3. Can the TCP port be reachable while the application returns an HTTP error?

### Exercise 6: Explore Unix Domain Sockets

Run:

```bash
ss -lx
```

If Docker is installed, inspect:

```bash
ls -l /run/docker.sock
```

Answer:

1. What is a Unix domain socket?
2. How is it different from a TCP socket?
3. Why should Docker socket permissions be protected?

---

## 23. Interview Questions and Answers

### Q1. What is a network port?

A port is a logical communication endpoint used by applications to send and receive network traffic.

### Q2. What is a socket?

A socket is a communication endpoint used by applications. A network socket includes protocol and address information.

### Q3. What is the difference between TCP and UDP?

TCP provides connection-oriented reliable and ordered data delivery.

UDP is connectionless and does not provide the same built-in delivery guarantees.

### Q4. What is a listening port?

A listening TCP socket waits for incoming connection requests on a local address and port.

### Q5. How do you check listening ports in Linux?

```bash
sudo ss -tuln
```

### Q6. How do you identify the process using port 8080?

```bash
sudo ss -tulnp | grep ':8080'
```

You can also use:

```bash
sudo lsof -i :8080
```

### Q7. What does 0.0.0.0 mean when an application listens on it?

For an IPv4 listener, it means the application is bound to all local IPv4 interfaces.

### Q8. What does 127.0.0.1 mean when an application listens on it?

It means the application accepts connections through the IPv4 loopback interface only.

### Q9. What is EADDRINUSE?

It indicates that an application cannot bind to the requested address and port because that address and port combination is already in use or conflicts with an existing socket.

### Q10. What is the ss command?

`ss` is a Linux utility used to display socket and network connection information.

### Q11. What is the difference between ss and netstat?

Both display network information.

`ss` is the modern tool commonly preferred on Linux, while `netstat` is an older utility.

### Q12. What is the ESTABLISHED state?

It indicates that a TCP connection has been established between endpoints.

### Q13. What is TIME-WAIT?

TIME-WAIT is a TCP state used after connection termination to handle delayed packets and prevent problems with connection reuse.

### Q14. What is CLOSE-WAIT?

CLOSE-WAIT indicates that the peer has closed its side of a TCP connection, but the local application has not yet completed closing its socket.

### Q15. What is a Unix domain socket?

A Unix domain socket allows processes on the same system to communicate without using an IP network.

### Q16. How do you test whether a TCP port is reachable?

```bash
nc -vz IP PORT
```

### Q17. What is the difference between nc and curl?

`nc` can test basic TCP connectivity.

`curl` makes application-level requests such as HTTP and HTTPS requests.

### Q18. Does an open port guarantee application availability?

No. The application may still return errors, fail authentication, or be unable to access its dependencies.

### Q19. Why might an application listen on 127.0.0.1 instead of 0.0.0.0?

It may be intentionally restricted to local access, such as when another local service acts as a reverse proxy.

### Q20. How do you troubleshoot a port conflict?

Identify the listener with `ss` or `lsof`, inspect its process and service, and choose an appropriate configuration or deployment correction.

---

## 24. Key Takeaways

- Ports allow applications to communicate through transport protocols.
- TCP and UDP have separate port spaces.
- TCP is connection-oriented.
- UDP is connectionless.
- A socket is a communication endpoint.
- Listening sockets wait for incoming communication.
- `ss` displays socket information.
- `lsof` and `fuser` help identify processes using ports.
- `nc` can test TCP connectivity.
- `curl` tests application-level communication.
- `127.0.0.1` is the IPv4 loopback address.
- `0.0.0.0` means all local IPv4 interfaces when used as a bind address.
- `LISTEN`, `ESTAB`, `TIME-WAIT`, and `CLOSE-WAIT` are important TCP states.
- Unix domain sockets provide local process communication.
- A listening port does not automatically mean remote access is allowed.
- Always investigate a process before stopping it.

**Next Topic:** Linux Firewall Management Using UFW and iptables.
