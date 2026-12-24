
# Linux and Docker Container Networking

## 1. Introduction

Networking is an important part of Linux system administration and DevOps.

Applications running inside containers often need to communicate with:

- Other containers.
- The Linux host.
- External servers.
- Databases.
- APIs.
- Load balancers.
- Cloud services.

DevOps engineers must understand how Linux networking works and how Docker connects containers.

This document covers:

- Linux network interfaces.
- Linux bridges and virtual Ethernet pairs.
- Docker networking architecture.
- Docker network drivers.
- Container-to-container communication.
- Port publishing.
- Docker DNS.
- Docker Compose networking.
- Firewall and NAT concepts.
- Container network troubleshooting.
- Practical networking labs.

---

## 2. Basic Networking Concepts

Before learning Docker networking, understand a few basic networking terms.

### 2.1 IP Address

An IP address identifies a network interface on an IP network.

Example:

```text
192.168.1.10
```

An IP address helps systems communicate with each other.

### 2.2 Private IP Address

Private IP addresses are commonly used inside private networks.

Examples:

| Private range | Address range |
|---|---|
| 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

Docker commonly creates private networks for containers.

### 2.3 Subnet

A subnet defines a smaller network within an IP address range.

Example:

```text
192.168.10.0/24
```

This represents a network with 256 total IPv4 addresses, including the network and broadcast addresses.

### 2.4 Gateway

A gateway forwards traffic from one network to another.

For example:

```text
Container
   |
Docker Bridge Gateway
   |
Host Network
   |
External Network
```

### 2.5 Port

A port identifies a communication endpoint used by an application.

Examples:

| Port | Common use |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 8080 | Common application or development port |

A port number alone does not identify the application. The service configuration determines which application uses it.

### 2.6 TCP and UDP

**TCP** provides connection-oriented communication.

It is commonly used by:

- HTTP and HTTPS.
- SSH.
- MySQL.
- PostgreSQL.

**UDP** provides datagram-based communication without TCP-style connection establishment.

It is commonly used by:

- DNS queries.
- Some monitoring and streaming protocols.
- Certain real-time applications.

---

## 3. Linux Network Interfaces

A network interface allows a Linux system to communicate over a network.

Examples include:

- Physical Ethernet interfaces.
- Wireless interfaces.
- Virtual Ethernet interfaces.
- Bridge interfaces.
- Loopback interfaces.

### List Network Interfaces

```bash
ip link show
```

Displays network interfaces and their link status.

### Display IP Addresses

```bash
ip addr show
```

Displays IP addresses assigned to interfaces.

### Display Routing Table

```bash
ip route
```

Displays the routing table.

Example output:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0
```

Explanation:

- `default`: Default route for destinations without a more specific route.
- `via`: Gateway address.
- `dev`: Network interface used for the route.

### Display a Specific Interface

```bash
ip addr show eth0
```

Replace `eth0` with the actual interface name on your server.

Modern Linux distributions may use names such as:

```text
ens5
enp0s3
eth0
wlan0
```

Do not assume every server uses `eth0`.

### Check Interface Statistics

```bash
ip -s link show
```

Displays packet and error statistics for a network interface.

These statistics can help identify dropped packets and interface errors.

---

## 4. Linux Loopback Interface

The loopback interface allows a system to communicate with itself.

The common IPv4 loopback address is:

```text
127.0.0.1
```

The common IPv6 loopback address is:

```text
::1
```

### Check Loopback Interface

```bash
ip addr show lo
```

### Test Loopback Connectivity

```bash
ping -c 4 127.0.0.1
```

### Important Docker Concept

Inside a container:

```text
127.0.0.1
```

refers to that container's own network namespace.

It does not normally refer to:

- The Docker host.
- Another container.
- A database container.

Example:

```text
Application Container
 |
127.0.0.1:3306
 |
Application Container itself
```

If MySQL is running in a separate container, the application normally needs to use the database container's reachable service name or network address.

This is a very common source of container connectivity problems.

---

## 5. Linux Routing Fundamentals

Linux uses routing tables to decide where network packets should go.

### Display Routes

```bash
ip route
```

### Display Default Gateway

```bash
ip route show default
```

### Check the Route to a Destination

```bash
ip route get 8.8.8.8
```

This displays the route Linux would use to reach the destination.

### Why Routing Matters in Docker

A container may have:

- Its own IP address.
- Its own routing table.
- A default gateway connected to a Docker network.

Example:

```text
Container
IP:      172.20.0.2
Gateway: 172.20.0.1
   |
Docker Bridge
   |
Linux Host
   |
External Network
```

The exact addresses depend on the Docker network configuration.

Do not hardcode example Docker IP addresses in scripts or application configurations. Use service discovery or inspect the actual network.

---

## 6. What Is a Linux Bridge?

A Linux bridge is a Layer 2 virtual network device.

It connects multiple network interfaces so they can communicate at the Ethernet layer.

A bridge works similarly to a virtual network switch.

Example:

```text
             Linux Bridge
                  |
        +---------+---------+
        |                   |
     Interface A        Interface B
        |                   |
      System A            System B
```

Docker commonly creates a Linux bridge for its default bridge network.

### List Bridge Interfaces

```bash
ip link show type bridge
```

### Display Bridge Information

On systems with the `bridge` command installed:

```bash
bridge link show
```

### List Bridge Forwarding Information

```bash
bridge fdb show
```

This displays the forwarding database, which contains learned Ethernet address information.

### Install Bridge Utilities on Ubuntu

If the `bridge` command is not available:

```bash
sudo apt update
sudo apt install iproute2
```

`iproute2` provides commands such as `ip` and `bridge`.

---

## 7. Virtual Ethernet Pairs (veth)

A veth pair is a pair of interconnected virtual Ethernet interfaces.

A packet transmitted through one end can be received from the other end.

Docker uses virtual Ethernet devices to connect container network namespaces to Linux bridges.

Simplified example:

```text
Container Network Namespace
          |
       eth0
          |
       veth pair
          |
       Linux Host
          |
      Docker Bridge
```

A typical Docker bridge network may look like:

```text
                  Linux Host
                      |
                Docker Bridge
                  docker0
                      |
             +--------+--------+
             |                 |
           veth A            veth B
             |                 |
        Container A       Container B
          eth0               eth0
```

The actual interface names are assigned by the system and can change.

### Why Are veth Pairs Important?

They allow containers to communicate through virtual networking without requiring a separate physical network card for every container.

### Inspect Network Interfaces

```bash
ip link show
```

You may see interfaces such as:

```text
docker0
br-xxxxxxxxxxxx
vethxxxxxxxx
```

The exact names depend on the host and Docker configuration.

---

## 8. Docker Networking Architecture

Docker provides networking features that allow containers to communicate with each other and external systems.

A simplified Docker bridge networking architecture:

```text
                    External Network
                           |
                       Linux Host
                           |
                    Docker Networking
                           |
                     Linux Bridge
                           |
                +----------+----------+
                |                     |
          Container A           Container B
           Application              MySQL
```

Docker manages network creation and connects containers to the selected networks.

Docker networking may use:

- Linux bridges.
- Virtual Ethernet pairs.
- Network namespaces.
- IP forwarding.
- Firewall rules.
- Network address translation (NAT).
- DNS-based service discovery.

The exact implementation depends on the network driver, Docker version, host configuration, and platform.

---

## 9. Docker Network Drivers

Docker supports different network drivers.

Important drivers include:

1. Bridge
2. Host
3. None
4. Overlay
5. Macvlan

### 9.1 Bridge Network

Bridge networking is commonly used for containers running on the same Docker host.

Example:

```bash
docker network create app-network
```

Run a container on the network:

```bash
docker run -d \
  --name web \
  --network app-network \
  nginx:stable
```

Run another container on the same network:

```bash
docker run -d \
  --name test-client \
  --network app-network \
  busybox:1.36 \
  sleep 3600
```

Containers on a user-defined bridge network can normally communicate using their container names.

For example:

```text
web:80
```

### 9.2 Host Network

Host networking allows a container to use the host's network namespace rather than an isolated container network namespace.

Example:

```bash
docker run --network host nginx:stable
```

In this mode, the application uses the host network directly.

Important points:

- Container and host share the same network namespace.
- Port publishing options such as `-p` are not used in the same way.
- Port conflicts can occur with host applications.
- Network isolation is reduced.

Host networking behavior differs across operating systems and Docker environments. The example is most directly applicable to native Linux Docker Engine.

### 9.3 None Network

The `none` network driver provides a container with no normal external network connectivity through Docker.

Example:

```bash
docker run --rm --network none busybox:1.36 ip addr
```

This is useful for workloads that should not require network access.

The container still has local network-interface information, typically including loopback.

### 9.4 Overlay Network

Overlay networks allow containers connected to the same overlay network to communicate across multiple Docker hosts.

They are commonly associated with Docker Swarm.

Simplified example:

```text
Docker Host 1                  Docker Host 2
     |                              |
 Container A                    Container B
     |                              |
     +--------- Overlay ------------+
                 Network
```

Overlay networking across hosts requires appropriate cluster and network configuration.

### 9.5 Macvlan Network

Macvlan allows containers to appear as separate devices on a physical network by assigning them distinct MAC addresses.

This can be useful when containers need to be directly reachable from an existing network.

However, macvlan has additional host connectivity and network configuration considerations.

Do not choose macvlan unless the network requirements justify it.

---

## 10. Default Bridge vs User-Defined Bridge

Docker commonly provides a default bridge network.

Check available networks:

```bash
docker network ls
```

A default installation may show:

```text
bridge
host
none
```

### Default Bridge

The default bridge is commonly named:

```text
bridge
```

Containers can be attached to it without explicitly creating another network.

Example:

```bash
docker run -d --name web-default nginx:stable
```

The container normally joins the default bridge network.

### User-Defined Bridge

Create a custom bridge:

```bash
docker network create app-network
```

Start a container on it:

```bash
docker run -d \
  --name web-app \
  --network app-network \
  nginx:stable
```

User-defined bridge networks provide automatic DNS resolution between containers by their names or network aliases.

### Main Difference

| Feature | Default Bridge | User-Defined Bridge |
|---|---|---|
| Available by default | Yes | Must be created |
| Container name DNS | Not normally provided by default | Supported |
| Network configuration | Less flexible | More flexible |
| Application isolation | Shared default network | Separate custom networks possible |
| Recommended for applications | Usually less convenient | Generally preferred |

**DevOps practice:** Prefer user-defined bridge networks for applications that require container-to-container communication.

---

## 11. Create and Inspect Docker Networks

### List Networks

```bash
docker network ls
```

### Create a Network

```bash
docker network create app-network
```

### Inspect a Network

```bash
docker network inspect app-network
```

This displays information such as:

- Network driver.
- Subnet.
- Gateway.
- Connected containers.
- Network options.

### Connect a Running Container to a Network

```bash
docker network connect app-network my-container
```

Replace `my-container` with an existing container name.

### Disconnect a Container

```bash
docker network disconnect app-network my-container
```

Do not disconnect production containers unless you understand the impact.

### Remove a Network

```bash
docker network rm app-network
```

Docker normally refuses to remove a network while containers are connected to it.

Inspect the network and its connected containers before removing it.

---

## 12. Container-to-Container Communication

Applications frequently use multiple containers.

Example:

```text
                 Docker Network
                       |
             +---------+---------+
             |                   |
        Application           Database
         Container             Container
             |                   |
          Port 8080            Port 3306
```

The application needs to reach the database over the Docker network.

### Example

Create a network:

```bash
docker network create employee-network
```

Run a MySQL container:

```bash
docker run -d \
  --name mysql \
  --network employee-network \
  -e MYSQL_ROOT_PASSWORD=lab-password \
  mysql:8.4
```

This is a lab example. Do not use the example password in a real environment.

Run another container on the same network:

```bash
docker run -d \
  --name app \
  --network employee-network \
  nginx:stable
```

The application container can resolve the database container name:

```text
mysql
```

For a real application, its database configuration would generally use:

```text
DB_HOST=mysql
DB_PORT=3306
```

### Important

Do not assume that successful DNS resolution means the database is ready to accept connections.

Also verify:

- Database startup completed.
- The database is listening on the expected port.
- The application has correct credentials.
- Both containers share a suitable network.
- Firewall and database settings permit the connection.

---

## 13. Docker Port Publishing

A container may have an application listening internally, but that does not automatically make it reachable through a host port.

Port publishing maps a host port to a container port.

Example:

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx:stable
```

Explanation:

```text
Host Port:      8080
Container Port: 80
```

Traffic sent to the published host port is forwarded to the container port.

### Access the Application

```bash
curl -i http://localhost:8080
```

### Publish on a Specific Host Address

```bash
docker run -d \
  --name local-web \
  -p 127.0.0.1:8080:80 \
  nginx:stable
```

This binds the published port to the host's loopback address.

It is generally useful when the service should be reachable only through the host itself.

### Publish on All Host IPv4 Interfaces

```bash
docker run -d \
  --name public-web \
  -p 0.0.0.0:8080:80 \
  nginx:stable
```

This requests publishing on all host IPv4 interfaces.

External reachability still depends on routing, host firewall rules, cloud security rules, and other network controls.

### Check Published Ports

```bash
docker port web
```

### Important Security Point

Publishing a port can expose an application beyond the local host.

Before publishing a production application, confirm:

- Which host address is used.
- Which host port is published.
- Whether the application requires public access.
- Whether the firewall allows access.
- Whether AWS Security Groups permit the traffic.
- Whether authentication and HTTPS are configured where required.

---

## 14. Docker DNS and Service Discovery

DNS translates names into IP addresses.

Docker provides DNS-based service discovery on user-defined networks.

For example:

```text
Application Container
       |
       | DNS query: mysql
       |
Docker Embedded DNS
       |
Database Container IP
```

On user-defined Docker networks, containers can normally resolve other containers by name or network alias.

### Check DNS Configuration Inside a Container

```bash
docker exec -it my-container cat /etc/resolv.conf
```

On many user-defined Docker networks, the container uses Docker's embedded DNS resolver:

```text
127.0.0.11
```

This is an internal Docker DNS service address inside the container's network namespace.

### Test Name Resolution

If the image has `getent` installed:

```bash
docker exec my-container getent hosts mysql
```

Replace `my-container` and `mysql` with the actual container names.

Some minimal images do not include `getent`, `nslookup`, or `dig`.

### Important: DNS vs Connectivity

If a container resolves another container's name, it proves that name resolution worked.

It does not prove:

- The destination application is running.
- The destination port is open.
- The network path is available.
- The application is accepting connections.

Test the application connection separately.

---

## 15. Docker Compose Networking

Docker Compose makes multi-container networking easier.

By default, Compose creates a project network for the services in the Compose file.

Services can normally communicate using their service names.

### Example Compose File

```yaml
services:
  app:
    image: nginx:stable
    ports:
      - "8080:80"
    networks:
      - app-network

  mysql:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: lab-password
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

This is a basic networking example. A real application needs suitable database credentials, secret handling, persistent storage, and application-specific configuration.

### Start Services

```bash
docker compose up -d
```

### Check Containers

```bash
docker compose ps
```

### View Networks

```bash
docker network ls
```

Compose commonly creates a network with the project name followed by the network name.

### Service-to-Service Communication

The application should use the MySQL service name:

```text
DB_HOST=mysql
DB_PORT=3306
```

It should not use:

```text
DB_HOST=127.0.0.1
```

when MySQL is running in a separate container.

### Why?

Inside the application container:

```text
127.0.0.1
```

refers to the application container itself.

The MySQL service is a separate container and is reached through the Compose network.

### Compose Service Names

If the service is named:

```yaml
services:
  database:
    image: mysql:8.4
```

the application should generally use:

```text
DB_HOST=database
```

The service name, not the image name, is the normal service discovery name.

---

## 16. Docker Networking and Linux NAT

NAT stands for Network Address Translation.

Docker commonly uses NAT rules to support outbound connectivity and published ports with bridge networks.

A simplified outbound traffic flow:

```text
Container
   |
Container IP
   |
Docker Bridge
   |
Linux Host
   |
NAT
   |
External Network
```

A container may have a private IP address, while external systems see traffic using an address associated with the host.

### What Is IP Forwarding?

IP forwarding allows a Linux system to forward packets between network interfaces.

Check IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Example:

```text
net.ipv4.ip_forward = 1
```

A value of `1` means IPv4 forwarding is enabled.

A value of `0` means IPv4 forwarding is disabled.

Docker manages networking settings as part of its configuration, but the exact requirements depend on the setup.

Do not change forwarding settings without understanding the host's networking design.

### What Is Firewall NAT?

Linux firewall frameworks can perform:

- Packet filtering.
- Source NAT.
- Destination NAT.
- Masquerading.

Docker may configure firewall rules to implement network isolation and port publishing.

The exact rules depend on the Docker firewall backend and host configuration.

---

## 17. Docker Networking and Linux Firewall

Linux firewalls control network traffic.

Common tools include:

- UFW
- iptables
- nftables

### Check UFW Status

```bash
sudo ufw status verbose
```

### List iptables Rules

```bash
sudo iptables -L -n -v
```

### List NAT Rules

```bash
sudo iptables -t nat -L -n -v
```

### List nftables Rules

```bash
sudo nft list ruleset
```

Not every Linux system uses the same firewall backend.

Docker's interaction with firewall rules also depends on its configuration.

### Important

Do not blindly change firewall rules to fix Docker networking.

First identify:

1. The source IP and destination IP.
2. The source port and destination port.
3. The protocol.
4. The expected network path.
5. The rule or security control blocking the traffic.

Changing firewall rules without understanding their purpose can expose services or disrupt existing workloads.

---

## 18. Docker Networking on AWS EC2

When Docker runs on an AWS EC2 instance, traffic may pass through several network layers.

Example:

```text
Internet
   |
Internet Gateway
   |
AWS Security Group
   |
EC2 Network Interface
   |
Linux Host
   |
Docker Networking
   |
Container
```

The actual path depends on the EC2 networking configuration and where the traffic originates.

### Example: Accessing a Published Application

Suppose Nginx runs with:

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx:stable
```

The application is published on host port 8080.

To access it remotely, verify:

**1. Container status**

```bash
docker ps
```

**2. Port mapping**

```bash
docker port web
```

**3. Local host response**

```bash
curl -i http://localhost:8080
```

**4. Host firewall**

```bash
sudo ufw status verbose
```

**5. AWS Security Group**

Check that the inbound rules allow the required TCP port from an appropriate source.

For example, TCP 8080 from a trusted test IP address.

Avoid opening application ports to the entire internet unless public access is required.

### AWS Networking Layers

| Component | Purpose |
|---|---|
| VPC | Provides an isolated virtual network |
| Subnet | Divides the VPC address range |
| Route table | Controls network routing |
| Internet Gateway | Provides internet connectivity for eligible public subnet resources |
| Security Group | Controls allowed inbound and outbound traffic |
| Network ACL | Provides subnet-level traffic filtering |
| EC2 Network Interface | Connects the instance to the VPC |

A successful Docker port mapping does not guarantee external access. AWS networking and host firewall rules must also allow the traffic.

---

## 19. Container Network Isolation

Network isolation helps control which containers can communicate.

Example:

```text
                  Docker Host
                       |
          +------------+------------+
          |                         |
      frontend-network          backend-network
          |                         |
      Frontend                  Application
                                    |
                               Database
```

A frontend container may need access to an application container but not direct access to the database.

The database can be placed on a separate network shared only with the application.

### Create Separate Networks

```bash
docker network create frontend-network
docker network create backend-network
```

### Attach Containers

```bash
docker network connect frontend-network frontend
docker network connect frontend-network app

docker network connect backend-network app
docker network connect backend-network mysql
```

This is a conceptual example. The containers must already exist.

### Why Is Network Segmentation Useful?

- Limits unnecessary communication.
- Reduces the impact of compromised containers.
- Separates application tiers.
- Makes network architecture easier to understand.
- Helps enforce security boundaries.

A container attached to multiple networks can communicate through each network. Consider this when designing isolation.

---

## 20. Common Docker Network Troubleshooting Commands

| Command | Purpose |
|---|---|
| `ip addr show` | Display Linux IP addresses |
| `ip route` | Display Linux routing table |
| `ip link show` | Display network interfaces |
| `ip -s link show` | Display interface statistics |
| `ip link show type bridge` | Display Linux bridges |
| `bridge link show` | Display bridge port information |
| `ss -lntup` | Display listening TCP and UDP sockets |
| `ping -c 4 HOST` | Test ICMP connectivity |
| `curl -i URL` | Test an application response |
| `getent hosts HOST` | Test name resolution |
| `docker network ls` | List Docker networks |
| `docker network inspect NAME` | Inspect a Docker network |
| `docker port CONTAINER` | Display published ports |
| `docker inspect CONTAINER` | Inspect container configuration |
| `docker logs CONTAINER` | Display container logs |
| `docker exec CONTAINER COMMAND` | Execute a command in a container |
| `docker stats` | Display container resource usage |

Not every troubleshooting command is available inside every container image. Minimal images often omit diagnostic tools.

---

## 21. Real-World Docker Networking Troubleshooting

### Scenario 1: Application Cannot Reach MySQL

Error:

```text
ECONNREFUSED 127.0.0.1:3306
```

Do not immediately conclude that MySQL is stopped.

First establish where the application and database are running.

If they are separate containers on the same Docker Compose network, check whether the application uses the database service name.

Example:

```text
DB_HOST=mysql
DB_PORT=3306
```

Check services:

```bash
docker compose ps
```

Check the application logs:

```bash
docker compose logs app
```

Check database logs:

```bash
docker compose logs mysql
```

Inspect the network:

```bash
docker network ls
```

Inspect the relevant network:

```bash
docker network inspect <network-name>
```

Possible causes:

- Incorrect database hostname.
- Database is not ready.
- Containers are not connected to the same network.
- Database is not listening on the expected port.
- Application configuration is incorrect.
- Connection is blocked by another network or security control.

**Important:** `ECONNREFUSED` means a connection attempt was refused. It does not by itself prove why the refusal happened.

### Scenario 2: Container Cannot Resolve Another Container Name

Example:

```text
Could not resolve host: mysql
```

Check whether both containers use the same user-defined network.

```bash
docker inspect <container-name>
```

Inspect the network:

```bash
docker network inspect <network-name>
```

Check DNS configuration inside the application container:

```bash
docker exec <container-name> cat /etc/resolv.conf
```

If `getent` is available:

```bash
docker exec <container-name> getent hosts mysql
```

Possible causes:

- Containers are on different networks.
- Incorrect service or container name.
- Network alias is missing.
- DNS configuration problem.

### Scenario 3: Container Cannot Access the Internet

Check the container's network configuration:

```bash
docker inspect <container-name>
```

Check its route table if the tools are available:

```bash
docker exec <container-name> ip route
```

Check DNS resolution:

```bash
docker exec <container-name> getent hosts example.com
```

Check host routing:

```bash
ip route
```

Check IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Possible causes:

- DNS failure.
- Host routing problem.
- Firewall restrictions.
- Missing or incorrect NAT rules.
- External network restrictions.
- Proxy configuration problems.

Separate DNS problems from IP connectivity problems during investigation.

### Scenario 4: Container Is Running but Host Cannot Access the Application

Check:

```bash
docker ps
```

Check port mapping:

```bash
docker port <container-name>
```

Check application logs:

```bash
docker logs <container-name>
```

Check whether the application responds locally:

```bash
curl -i http://localhost:8080
```

Possible causes:

- Port mapping is missing.
- Wrong host port.
- Application is not listening.
- Application is bound only to an unexpected interface.
- Host firewall is blocking traffic.
- AWS Security Group is not permitting access.

### Scenario 5: Port Already in Use

Example:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Check the host:

```bash
sudo ss -lntp | grep ':8080'
```

Check containers:

```bash
docker ps
```

Possible solutions:

- Use another available host port.
- Identify which process owns the port.
- Review existing Docker port mappings.

Do not terminate an unknown service just to free the port.

### Scenario 6: Containers Cannot Communicate

Check:

```bash
docker network ls
```

Inspect the network:

```bash
docker network inspect <network-name>
```

Inspect each container:

```bash
docker inspect <container-name>
```

Verify:

- Both containers are attached to the expected network.
- The destination service is listening.
- The correct destination port is used.
- The application uses the correct service name.
- Container-level security configuration permits access.

---

## 22. Practical Lab 1: Create a Docker Bridge Network

This lab creates a disposable network and two test containers.

**Safety:** These commands use the names `linux-notes-net`, `linux-notes-web`, and temporary BusyBox test containers. They do not require restarting Docker or changing existing application containers.

### Step 1: Check Docker

```bash
docker version
```

### Step 2: Create a Network

```bash
docker network create linux-notes-net
```

### Step 3: Verify the Network

```bash
docker network ls
```

### Step 4: Inspect the Network

```bash
docker network inspect linux-notes-net
```

Observe:

- Network driver.
- Subnet.
- Gateway.
- Connected containers.

### Step 5: Start an Nginx Container

```bash
docker run -d \
  --name linux-notes-web \
  --network linux-notes-net \
  nginx:stable
```

### Step 6: Verify the Container

```bash
docker ps
```

### Step 7: Inspect the Network Again

```bash
docker network inspect linux-notes-net
```

You should see the Nginx container attached to the network.

### Step 8: Test Container-to-Container Communication

Run a temporary BusyBox container on the same network:

```bash
docker run --rm \
  --network linux-notes-net \
  busybox:1.36 \
  wget -qO- http://linux-notes-web:80
```

The command should retrieve the Nginx default page if:

- The image is available.
- The test container can start.
- Docker DNS resolves the container name.
- Nginx is responding.

This tests name resolution and application connectivity together.

### Step 9: Inspect Container Network Configuration

```bash
docker inspect linux-notes-web
```

Look at the `NetworkSettings` section.

### Step 10: Clean Up the Test Container

```bash
docker stop linux-notes-web
```

Remove it:

```bash
docker rm linux-notes-web
```

### Step 11: Remove the Test Network

```bash
docker network rm linux-notes-net
```

The temporary BusyBox container was automatically removed because the test used `--rm`.

### Step 12: Verify Cleanup

```bash
docker network ls
docker ps -a
```

The lab network and named test container should no longer appear.

---

## 23. Practical Lab 2: Publish a Container Port

This lab demonstrates how to access Nginx through a host port.

**Safety:** The lab uses one disposable container named `linux-notes-port-test`.

### Step 1: Check Whether Port 8088 Is Available

```bash
sudo ss -lntp | grep ':8088'
```

If port 8088 is already in use, choose another available host port and use it consistently in the remaining commands.

### Step 2: Start Nginx

```bash
docker run -d \
  --name linux-notes-port-test \
  -p 127.0.0.1:8088:80 \
  nginx:stable
```

The host port is bound to loopback, so this example is intended for access from the host itself.

### Step 3: Verify Port Mapping

```bash
docker port linux-notes-port-test
```

### Step 4: Test the Application

```bash
curl -i http://127.0.0.1:8088
```

You should receive an HTTP response from Nginx.

### Step 5: Stop and Remove the Test Container

```bash
docker stop linux-notes-port-test
docker rm linux-notes-port-test
```

### Step 6: Verify

```bash
docker ps -a
```

---

## 24. Practical Lab 3: Inspect Linux Network Interfaces

This lab helps you understand how Docker networking appears on the Linux host.

### Step 1: List Interfaces

```bash
ip link show
```

Look for Docker-related interfaces such as:

```text
docker0
br-xxxxxxxxxxxx
vethxxxxxxxx
```

These names may differ on your system.

### Step 2: Display IP Addresses

```bash
ip addr show
```

### Step 3: Display Bridge Interfaces

```bash
ip link show type bridge
```

### Step 4: Display Routes

```bash
ip route
```

### Step 5: Display Listening Ports

```bash
sudo ss -lntup
```

### Step 6: Display Docker Networks

```bash
docker network ls
```

### Step 7: Inspect the Default Bridge

```bash
docker network inspect bridge
```

Compare the Docker network information with the Linux interfaces and routes.

---

## 25. Docker Networking Best Practices

1. Use user-defined bridge networks for applications that need container-to-container communication.
2. Use service names instead of hardcoding container IP addresses.
3. Publish only the ports that need to be reachable.
4. Bind services to loopback when external access is not required.
5. Use separate networks to isolate application tiers.
6. Avoid unnecessary use of host networking.
7. Protect Docker daemon and socket access.
8. Review Linux firewall and NAT rules before making changes.
9. Check AWS Security Groups when applications are hosted on EC2.
10. Keep application and database communication on appropriate private networks.
11. Monitor network errors and connection failures.
12. Avoid exposing database ports directly to the internet.
13. Do not assume a running container means its application is reachable.
14. Do not assume DNS resolution proves application connectivity.
15. Test each layer separately during troubleshooting.

---

## 26. Important Interview Questions

### Q1. What is Docker networking?

Docker networking allows containers to communicate with each other, the host, and external networks.

### Q2. What is a Linux bridge?

A Linux bridge is a virtual Layer 2 network device that connects multiple network interfaces.

### Q3. What is a veth pair?

A veth pair is a pair of interconnected virtual Ethernet interfaces commonly used to connect container network namespaces to host networking.

### Q4. What are Docker network drivers?

Docker network drivers define how containers connect and communicate.

Common drivers include bridge, host, none, overlay, and macvlan.

### Q5. What is the default Docker bridge?

It is the default bridge network commonly created by Docker for containers that do not specify another network.

### Q6. What is a user-defined bridge network?

It is a custom Docker bridge network that provides features such as automatic DNS-based container name resolution.

### Q7. Why is a user-defined bridge usually preferred?

It provides better network organization, isolation, and container name-based communication.

### Q8. What is port publishing?

Port publishing maps a port on the Docker host to a port inside a container.

### Q9. What does `-p 8080:80` mean?

It maps host port 8080 to container port 80.

### Q10. What does `-p 127.0.0.1:8080:80` mean?

It publishes container port 80 on host loopback address 127.0.0.1 at port 8080.

### Q11. What is Docker DNS?

Docker DNS provides name resolution for containers on supported Docker networks, including user-defined bridge networks.

### Q12. How do containers communicate in Docker Compose?

Containers on a shared Compose network can generally communicate using their service names.

### Q13. Why should an application not use `127.0.0.1` to reach a separate database container?

Because 127.0.0.1 inside the application container refers to the application container itself.

### Q14. What is NAT?

Network Address Translation modifies IP address information in packets, commonly allowing private network addresses to communicate through another network address.

### Q15. What is IP forwarding?

IP forwarding allows a system to forward packets between network interfaces.

### Q16. What is an overlay network?

An overlay network provides virtual networking across multiple hosts. Docker Swarm can use overlay networks for communication between services.

### Q17. What is host networking?

Host networking allows a container to use the host's network namespace rather than a separate container network namespace.

### Q18. What is the `none` network?

It is a Docker network driver that provides no normal external network connectivity to the container.

### Q19. How do you inspect Docker network configuration?

```bash
docker network inspect <network-name>
```

### Q20. How do you troubleshoot a container that cannot connect to another container?

Check network membership, DNS resolution, destination service status, listening ports, and application configuration.

### Q21. What is the difference between DNS resolution and connectivity?

DNS resolution translates a name into an IP address. Connectivity testing verifies whether communication with the destination actually works.

### Q22. Why can a Docker application work locally but not remotely?

Possible reasons include host port binding, firewall rules, cloud Security Groups, routing, or application listening configuration.

---

## 27. Key Takeaways

- Linux networking provides the foundation for Docker networking.
- IP addresses identify network interfaces.
- Routing determines where packets are sent.
- Loopback addresses refer to the local network namespace.
- Linux bridges connect network interfaces at Layer 2.
- veth pairs connect container network namespaces to host networking.
- Docker uses network namespaces and other Linux networking features.
- Bridge networking is commonly used for single-host applications.
- User-defined bridge networks support container name-based DNS.
- Host networking shares the host network namespace.
- The none driver provides no normal external network connectivity.
- Overlay networking supports communication across multiple hosts.
- Port publishing maps host ports to container ports.
- Docker Compose creates networks for application services by default.
- Compose services can normally communicate using their service names.
- Docker uses firewall and NAT mechanisms for many networking operations.
- AWS Security Groups and Linux firewall rules can affect container access.
- A running container does not guarantee application connectivity.
- DNS success does not guarantee that the destination application is healthy.
- Troubleshoot networking one layer at a time.

---

## 28. Next Topic

Next file:

**Linux Kernel Namespaces and Cgroups**

Topics will include:

- Linux process isolation.
- PID namespaces.
- Network namespaces.
- Mount namespaces.
- User namespaces.
- IPC and UTS namespaces.
- Control groups.
- CPU and memory limits.
- cgroups v1 and v2.
- Container resource management.
- Practical Linux namespace and cgroup exercises.
