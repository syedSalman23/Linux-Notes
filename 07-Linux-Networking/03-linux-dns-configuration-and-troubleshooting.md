
# Linux DNS Configuration and Troubleshooting

## 1. What Is DNS?

DNS stands for Domain Name System.

DNS translates domain names into IP addresses so that computers can locate services over a network.

Example:

```text
Domain Name: example.com
       |
       v
   DNS Lookup
       |
       v
IP Address: 93.184.216.34
```

Instead of remembering IP addresses, users and applications can communicate using domain names.

Examples:

- google.com
- github.com
- aws.amazon.com
- example.com

As a DevOps engineer, DNS knowledge is important for:

- Application connectivity.
- Server communication.
- Domain configuration.
- Load balancers.
- Kubernetes services.
- Troubleshooting connection errors.
- AWS Route 53.

---

## 2. Why Do We Need DNS?

Suppose an application needs to connect to a database server.

The database hostname is:

```text
mysql.example.com
```

The application needs to discover the IP address associated with that hostname.

DNS performs the lookup.

Example communication flow:

```text
Application
    |
    v
mysql.example.com
    |
    v
DNS Resolver
    |
    v
DNS Response
    |
    v
192.168.1.20
    |
    v
Database Server
```

The application can then attempt to connect to the database IP address and port.

Important:

DNS only helps resolve the hostname.

It does not guarantee that the destination server is reachable or that the database service is running.

---

## 3. How Does DNS Resolution Work?

When an application needs to access a domain name, the system performs name resolution.

A simplified DNS lookup process:

```text
Application
    |
    v
System Name Resolution
    |
    v
Configured DNS Resolver
    |
    v
DNS Query
    |
    v
DNS Server
    |
    v
DNS Response
    |
    v
IP Address Returned
```

The process can involve several DNS components:

1. Application requests a hostname lookup.
2. Linux follows its configured name-resolution rules.
3. A local resolver or DNS service may handle the request.
4. The configured DNS server looks up the requested record.
5. The resolver returns the result.
6. The application uses the result to connect to the destination.

DNS results may be cached to reduce repeated lookups.

The exact resolution process depends on the operating system configuration and resolver implementation.

---

## 4. What Is a DNS Resolver?

A DNS resolver is a component that handles DNS lookup requests.

It obtains DNS information and returns the result to the requesting application.

Examples of DNS resolver services include:

- Google Public DNS
- Cloudflare DNS
- Quad9 DNS
- DNS resolvers provided by network administrators
- DNS resolvers provided by cloud environments

Example public DNS server addresses:

| Provider | IPv4 DNS Address |
|---|---|
| Google DNS | `8.8.8.8` |
| Google DNS | `8.8.4.4` |
| Cloudflare DNS | `1.1.1.1` |
| Cloudflare DNS | `1.0.0.1` |
| Quad9 DNS | `9.9.9.9` |

These are public DNS resolver addresses.

Important:

Production servers do not always need public DNS resolvers. Private networks and cloud environments may require specific internal DNS resolvers to resolve private hostnames.

---

## 5. What Is `/etc/resolv.conf`?

`/etc/resolv.conf` is a Linux configuration file containing DNS resolver settings.

View its contents:

```bash
cat /etc/resolv.conf
```

Example output:

```text
nameserver 127.0.0.53
options edns0 trust-ad
search example.internal
```

Explanation:

| Entry | Purpose |
|---|---|
| `nameserver` | Specifies a DNS server address |
| `search` | Defines search domains used for certain unqualified hostname lookups |
| `options` | Configures resolver behaviour |

### What does nameserver mean?

Example:

```text
nameserver 1.1.1.1
```

This tells the resolver to use the specified DNS server.

### What does search mean?

Example:

```text
search example.internal
```

A hostname such as:

```text
database
```

may be searched using the configured search domain:

```text
database.example.internal
```

The exact behaviour depends on the resolver and its configuration.

Important:

On Ubuntu, `/etc/resolv.conf` may be a symbolic link managed by `systemd-resolved` or another network management service.

Do not edit or overwrite it without first understanding how DNS is managed on the system.

---

## 6. What Is systemd-resolved?

`systemd-resolved` is a Linux service that provides DNS resolution and caching.

It is commonly used on Ubuntu systems.

Check its service status:

```bash
systemctl status systemd-resolved
```

Check resolver configuration:

```bash
resolvectl status
```

This displays:
- DNS servers.
- DNS configuration for network interfaces.
- Search domains.
- Resolver settings.

### Check DNS servers

```bash
resolvectl dns
```

### Check search domains

```bash
resolvectl domain
```

### Query a domain

```bash
resolvectl query example.com
```

### Check resolver statistics

```bash
resolvectl statistics
```

Important:

Not every Linux distribution uses `systemd-resolved`.

On some systems, DNS is managed by NetworkManager, another resolver service, or manually configured settings.

---

## 7. What Is the `/etc/hosts` File?

`/etc/hosts` is a local file that maps hostnames to IP addresses.

It can provide hostname resolution without querying a DNS server.

Example:

```text
127.0.0.1 localhost
192.168.1.20 database
192.168.1.30 application
```

If an application requests the hostname `database`, the system may resolve it using this file according to the name-service configuration.

### View the hosts file

```bash
cat /etc/hosts
```

### Add a temporary local hostname mapping

Edit the file:

```bash
sudo nano /etc/hosts
```

Add:

```text
192.168.1.20 database
```

Now test:

```bash
getent hosts database
```

The example IP address is illustrative. Use an actual address from your network.

Important:

- `/etc/hosts` affects only the local system.
- It does not create a DNS record for other servers.
- Incorrect entries can cause applications to connect to the wrong destination.
- Remove temporary entries when they are no longer required.

---

## 8. Difference Between `/etc/hosts` and DNS

| Feature | `/etc/hosts` | DNS |
|---|---|---|
| Purpose | Local hostname mapping | Distributed name resolution |
| Location | Local system | DNS infrastructure |
| Scope | Local machine | Can serve many machines |
| Administration | Manual file editing | DNS record management |
| Example | `192.168.1.20 database` | `database.example.com` |

### Practical example

An administrator adds:

```text
192.168.1.20 database
```

to `/etc/hosts`.

The local system can resolve `database` using this mapping.

Other servers will not automatically receive this configuration.

For centralized hostname management, DNS is generally more appropriate.

---

## 9. What Is `/etc/nsswitch.conf`?

Linux uses the Name Service Switch (NSS) to determine where certain system information should be obtained.

The configuration file is:

```text
/etc/nsswitch.conf
```

It includes rules for:
- User accounts.
- Groups.
- Hostname resolution.
- Other system databases.

View the file:

```bash
cat /etc/nsswitch.conf
```

Find the hosts configuration:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

Example:

```text
hosts: files dns
```

This means the system checks local files such as `/etc/hosts` and DNS according to the configured order.

Some systems include additional sources, such as `resolve` or `myhostname`.

The exact order matters.

### Why is this important?

Suppose:

- DNS returns `192.168.1.50` for `database`.
- `/etc/hosts` maps `database` to `192.168.1.20`.

A system that checks `files` before `dns` may use the local hosts-file mapping.

This can explain why an application connects to an unexpected IP address.

---

## 10. Common DNS Record Types

DNS uses different record types to store different kinds of information.

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Creates an alias for another hostname |
| MX | Specifies mail servers |
| TXT | Stores text information, often used for verification and email security |
| NS | Identifies authoritative name servers |
| PTR | Maps an IP address to a hostname for reverse DNS lookup |
| SOA | Contains information about a DNS zone |

### A record

Example:

```text
example.com -> 192.0.2.10
```

An A record maps a hostname to an IPv4 address.

### AAAA record

Example:

```text
example.com -> 2001:db8::10
```

An AAAA record maps a hostname to an IPv6 address.

### CNAME record

Example:

```text
www.example.com -> example.com
```

A CNAME creates an alias pointing to another hostname.

### MX record

An MX record identifies mail servers for a domain.

### TXT record

TXT records store text values.

Common uses include:
- Domain ownership verification.
- SPF email configuration.
- DKIM-related information.
- DMARC policies.

### NS record

An NS record identifies the authoritative name servers for a DNS zone.

### PTR record

A PTR record is used for reverse DNS lookup.

It maps an IP address to a hostname.

---

## 11. What Is Forward and Reverse DNS Lookup?

### Forward DNS Lookup

Forward lookup resolves a hostname into an IP address.

Example:

```text
example.com
     |
     v
192.0.2.10
```

Command:

```bash
getent hosts example.com
```

### Reverse DNS Lookup

Reverse lookup resolves an IP address into a hostname using a PTR record.

Example:

```text
192.0.2.10
     |
     v
example.com
```

Command:

```bash
dig -x 192.0.2.10
```

The IP address is an example from a documentation-only range.

Important:

A reverse DNS record may not exist. A failed reverse lookup does not necessarily mean forward DNS is broken.

---

## 12. What Is the dig Command?

`dig` stands for Domain Information Groper.

It is a command-line tool used to query DNS servers and inspect DNS records.

Install it on Ubuntu if it is missing:

```bash
sudo apt update
sudo apt install dnsutils
```

### Basic DNS lookup

```bash
dig example.com
```

This displays the DNS response and query details.

### Display only the answer

```bash
dig +short example.com
```

### Query an A record

```bash
dig example.com A
```

### Query an AAAA record

```bash
dig example.com AAAA
```

### Query a CNAME record

```bash
dig www.example.com CNAME
```

### Query an MX record

```bash
dig example.com MX
```

### Query an NS record

```bash
dig example.com NS
```

### Query a TXT record

```bash
dig example.com TXT
```

### Reverse DNS lookup

```bash
dig -x 8.8.8.8
```

### Query a specific DNS server

```bash
dig @1.1.1.1 example.com
```

This sends the DNS query to the specified DNS server.

### Display the DNS response briefly

```bash
dig +noall +answer example.com
```

Important:

DNS answers depend on the domain, resolver, network, and cache state. Different DNS servers may return different results for valid reasons.

---

## 13. What Is nslookup?

`nslookup` is a command-line utility for querying DNS information.

Basic lookup:

```bash
nslookup example.com
```

Query using a specific DNS server:

```bash
nslookup example.com 1.1.1.1
```

Query an MX record:

```bash
nslookup -type=MX example.com
```

Query an NS record:

```bash
nslookup -type=NS example.com
```

`nslookup` is useful for basic DNS testing.

For more detailed DNS information, `dig` is generally more flexible.

---

## 14. What Is the Difference Between dig, nslookup, and getent?

All three commands can help investigate hostname resolution, but they work differently.

| Command | Purpose |
|---|---|
| `dig` | Queries DNS records directly |
| `nslookup` | Queries DNS information |
| `getent hosts` | Uses the system's configured name-service resolution |

### Example 1: DNS record query

```bash
dig example.com
```

### Example 2: DNS lookup using nslookup

```bash
nslookup example.com
```

### Example 3: System hostname resolution

```bash
getent hosts example.com
```

Important distinction:

`dig` and `nslookup` are DNS diagnostic tools. They do not normally use `/etc/hosts` as their source of hostname mappings.

`getent` follows the system's configured name-service rules, which may include `/etc/hosts` and DNS.

This distinction is important when troubleshooting application hostname resolution.

---

## 15. What Is DNS Caching?

DNS caching stores previously resolved DNS information for a period of time.

Caching helps:
- Reduce repeated DNS queries.
- Improve lookup performance.
- Reduce DNS traffic.

DNS records include a TTL (Time To Live) that indicates how long a cached record may be reused.

### Check DNS resolver statistics

On systems using systemd-resolved:

```bash
resolvectl statistics
```

### Flush the local systemd-resolved cache

```bash
sudo resolvectl flush-caches
```

This clears the cache maintained by systemd-resolved.

Important:

- DNS caching can occur at multiple levels.
- Flushing one local cache does not clear every DNS cache across the network.
- A different resolver may still return a cached result.

Do not flush caches as the first troubleshooting step. First verify whether the result is actually stale.

---

## 16. DNS Configuration on Ubuntu

Ubuntu systems can use different networking and DNS management components.

Common components include:

- Netplan.
- systemd-networkd.
- NetworkManager.
- systemd-resolved.

Check the Netplan directory:

```bash
ls -l /etc/netplan/
```

Check resolver service status:

```bash
systemctl status systemd-resolved
```

Check DNS configuration:

```bash
resolvectl status
```

Check the resolver file:

```bash
cat /etc/resolv.conf
```

Check the system hostname-resolution rules:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

Important:

Do not assume that changing `/etc/resolv.conf` directly will be persistent.

Use the network management service that actually controls DNS configuration on your system.

---

## 17. DNS Troubleshooting: Domain Name Not Resolving

### Example error

```text
Could not resolve host: example.com
```

This generally indicates that the hostname could not be resolved by the application.

Possible causes:

- Incorrect domain name.
- DNS server unavailable.
- Incorrect DNS configuration.
- Network connectivity problem.
- Incorrect local `/etc/hosts` entry.
- Resolver service issue.
- DNS queries blocked by a firewall.

### Step 1: Check the domain name

```bash
getent hosts example.com
```

### Step 2: Check DNS resolver configuration

```bash
resolvectl status
```

### Step 3: Check the resolver file

```bash
cat /etc/resolv.conf
```

### Step 4: Query DNS directly

```bash
dig example.com
```

### Step 5: Query a known public DNS server

```bash
dig @1.1.1.1 example.com
```

This test requires the network to permit DNS queries to that server.

### Step 6: Check IP connectivity

```bash
ping -c 4 1.1.1.1
```

ICMP may be blocked, so a failed ping is not conclusive.

### Step 7: Check local hostname mappings

```bash
cat /etc/hosts
```

### Step 8: Check the resolver service

```bash
systemctl status systemd-resolved
```

### Step 9: Check logs

```bash
sudo journalctl -u systemd-resolved -b
```

### Step 10: Identify the actual cause

Possible solutions depend on the evidence:

- Correct the domain name.
- Correct DNS server configuration.
- Investigate connectivity to the DNS resolver.
- Fix incorrect local host mappings.
- Investigate firewall rules.
- Repair the resolver service if it is actually failing.

Do not immediately replace the DNS server with a public DNS address. Private networks may depend on internal DNS servers.

---

## 18. DNS Troubleshooting: IP Works but Domain Name Fails

Scenario:

You can reach a server using its IP address, but cannot reach it using its hostname.

Example:

IP address test:

```bash
curl http://192.0.2.10:8080
```

Hostname test:

```bash
curl http://app.example.internal:8080
```

Suppose the IP-based request works, but the hostname-based request fails.

Possible cause:

DNS or local hostname resolution may be incorrect.

### Troubleshooting steps

**Step 1: Test system hostname resolution**

```bash
getent hosts app.example.internal
```

**Step 2: Query DNS directly**

```bash
dig app.example.internal
```

**Step 3: Check local hosts configuration**

```bash
cat /etc/hosts
```

**Step 4: Check name-service configuration**

```bash
grep '^hosts:' /etc/nsswitch.conf
```

**Step 5: Check DNS configuration**

```bash
resolvectl status
```

**Step 6: Confirm the expected DNS record**

Check with the DNS administrator or the service responsible for the domain.

Important:

A successful IP connection does not prove DNS is working.

Likewise, a DNS lookup returning an IP address does not prove the destination application is reachable.

---

## 19. DNS Troubleshooting: Application Cannot Resolve a Database Hostname

### Scenario

An application running on an Ubuntu server cannot connect to a database.

The error is:

```text
getaddrinfo ENOTFOUND mysql.example.internal
```

This indicates that the application could not resolve the specified hostname.

Possible causes:

- Incorrect database hostname.
- Missing DNS record.
- Incorrect DNS server.
- Private DNS zone is not available to the server.
- Search domain or hostname configuration is incorrect.
- Container DNS configuration is incorrect.

### Step 1: Check hostname resolution from the host

```bash
getent hosts mysql.example.internal
```

### Step 2: Query DNS

```bash
dig mysql.example.internal
```

### Step 3: Check configured DNS servers

```bash
resolvectl status
```

### Step 4: Check network configuration

```bash
ip addr show
ip route show
```

### Step 5: Check the application configuration

Inspect the database hostname configured in the application.

For example:

```text
DB_HOST=mysql.example.internal
DB_PORT=3306
```

Verify that the hostname and port are correct.

### Step 6: If the application runs in Docker, test from inside its container

```bash
sudo docker exec -it CONTAINER_NAME getent hosts mysql.example.internal
```

Replace `CONTAINER_NAME` with the actual application container name.

The container may have different DNS configuration from the host.

### Step 7: Check Docker DNS configuration

```bash
sudo docker inspect CONTAINER_NAME
```

Inspect the network and DNS-related settings in the output.

### Step 8: Identify the actual cause

Possible causes include:

- Database hostname is incorrect.
- DNS record is missing.
- Host DNS works, but container DNS does not.
- Private DNS is unavailable to the container network.
- Network routing or firewall configuration is incorrect.

Important:

A DNS failure is different from a TCP connection refusal.

- `ENOTFOUND` indicates hostname resolution failed.
- `ECONNREFUSED` generally indicates the connection attempt was actively refused at the destination address and port.

Troubleshoot the specific error instead of assuming both have the same cause.

---

## 20. DNS Ports and Protocols

DNS commonly uses port 53.

It can use:

- UDP port 53.
- TCP port 53.

UDP is commonly used for standard DNS queries.

TCP is also used for DNS, including situations involving larger responses, truncation, and zone transfers.

### Check DNS connectivity using Netcat

Test UDP port 53:

```bash
nc -vzu DNS_SERVER_IP 53
```

Test TCP port 53:

```bash
nc -vz DNS_SERVER_IP 53
```

Replace `DNS_SERVER_IP` with the actual DNS server address.

Important:

UDP connectivity tests are not definitive proof that DNS queries work.

A real DNS query provides better evidence:

```bash
dig @DNS_SERVER_IP example.com
```

---

## 21. DNS in AWS

AWS provides DNS-related services through Amazon Route 53 and VPC DNS features.

### Amazon Route 53

Route 53 is an AWS DNS service.

Common uses:
- Domain name registration.
- DNS hosting.
- DNS record management.
- Routing DNS queries to application endpoints.
- Health-check-based routing.

### Example

A domain:

```text
app.example.com
```

Can be configured to direct users to an application load balancer.

```text
User
  |
  v
app.example.com
  |
  v
Route 53
  |
  v
Application Load Balancer
  |
  v
EC2 Application
```

### VPC DNS

AWS VPC provides DNS-related settings that support hostname resolution inside the VPC.

Two important VPC attributes are:

- `enableDnsSupport`
- `enableDnsHostnames`

Their behaviour depends on the VPC configuration and AWS resource type.

For private DNS resolution, also consider:
- Route 53 private hosted zones.
- VPC association.
- DNS resolver settings.
- Network connectivity between VPCs when applicable.

Important:

A publicly accessible domain and a private VPC hostname are not the same thing.

Do not assume that every public DNS resolver can resolve private AWS hostnames.

---

## 22. DNS Troubleshooting Workflow

Use this workflow when a Linux application cannot resolve a hostname.

```text
Application Cannot Resolve Hostname
              |
              v
Check getent hosts
              |
              v
Check /etc/hosts
              |
              v
Check /etc/nsswitch.conf
              |
              v
Check resolvectl status
              |
              v
Query DNS Using dig
              |
              v
Query a Specific DNS Server
              |
              v
Check Network Connectivity
              |
              v
Check DNS Records and Private Zones
              |
              v
Identify the Actual Cause
              |
              v
Apply the Correct Fix
              |
              v
Verify Application Connectivity
```

---

## 23. Important Commands Summary

| Command | Purpose |
|---|---|
| `cat /etc/resolv.conf` | Display resolver configuration |
| `cat /etc/hosts` | Display local hostname mappings |
| `cat /etc/nsswitch.conf` | Display name-service configuration |
| `grep '^hosts:' /etc/nsswitch.conf` | Display hostname-resolution order |
| `resolvectl status` | Display DNS resolver configuration |
| `resolvectl dns` | Display configured DNS servers |
| `resolvectl query DOMAIN` | Query a hostname |
| `resolvectl statistics` | Display resolver statistics |
| `sudo resolvectl flush-caches` | Flush systemd-resolved cache |
| `getent hosts DOMAIN` | Test system hostname resolution |
| `dig DOMAIN` | Query DNS records |
| `dig +short DOMAIN` | Display a short DNS answer |
| `dig @SERVER DOMAIN` | Query a specific DNS server |
| `dig -x IP` | Perform reverse DNS lookup |
| `nslookup DOMAIN` | Query DNS information |
| `systemctl status systemd-resolved` | Check resolver service status |
| `sudo journalctl -u systemd-resolved -b` | Check resolver service logs |

---

## 24. Practical Exercises

### Exercise 1: Check DNS Configuration

Run:

```bash
cat /etc/resolv.conf
resolvectl status
```

Answer:

1. Which DNS servers are configured?
2. Is systemd-resolved running?
3. What is a DNS resolver?
4. What is the purpose of `/etc/resolv.conf`?

### Exercise 2: Test DNS Resolution

Run:

```bash
getent hosts example.com
dig example.com
nslookup example.com
```

Answer:

1. Which command uses the system's name-service configuration?
2. Which command queries DNS records directly?
3. What is the difference between `dig` and `getent`?

### Exercise 3: Explore DNS Records

Run:

```bash
dig example.com A
dig example.com AAAA
dig example.com NS
dig example.com MX
dig example.com TXT
```

Answer:

1. What is an A record?
2. What is an AAAA record?
3. What is an MX record?
4. What is a TXT record?

### Exercise 4: Explore Local Hostname Resolution

Run:

```bash
cat /etc/hosts
getent hosts localhost
```

Answer:

1. What is the purpose of `/etc/hosts`?
2. Does an entry in `/etc/hosts` create a DNS record?
3. What is the role of `/etc/nsswitch.conf`?

Do not modify these configuration files during this exercise.

### Exercise 5: Query a Specific DNS Server

Run:

```bash
dig @1.1.1.1 example.com
```

Answer:

1. What does `@1.1.1.1` mean?
2. Why might two DNS servers return different answers?
3. Does successful DNS resolution guarantee application connectivity?

### Exercise 6: Understand DNS Troubleshooting

Consider this error:

```text
Could not resolve host: example.com
```

Answer:

1. What is the likely category of problem?
2. Which command checks system hostname resolution?
3. Which command checks DNS records?
4. Which file contains local hostname mappings?
5. Which service might manage DNS caching on Ubuntu?

---

## 25. Interview Questions and Answers

### Q1. What is DNS?

DNS stands for Domain Name System. It translates domain names into IP addresses.

### Q2. What is a DNS resolver?

A DNS resolver handles DNS lookup requests and obtains the required DNS information.

### Q3. What is the purpose of `/etc/resolv.conf`?

It contains DNS resolver settings, such as nameserver addresses and search domains.

### Q4. What is the purpose of `/etc/hosts`?

It stores local mappings between hostnames and IP addresses.

### Q5. What is systemd-resolved?

It is a Linux service that provides DNS resolution and caching.

### Q6. What is the difference between DNS and `/etc/hosts`?

DNS provides distributed name resolution.

`/etc/hosts` provides local hostname mappings on an individual system.

### Q7. What is an A record?

An A record maps a hostname to an IPv4 address.

### Q8. What is an AAAA record?

An AAAA record maps a hostname to an IPv6 address.

### Q9. What is a CNAME record?

A CNAME record creates an alias pointing to another hostname.

### Q10. What is an MX record?

An MX record specifies the mail servers responsible for receiving email for a domain.

### Q11. What is the purpose of dig?

`dig` queries DNS servers and displays DNS record information.

### Q12. What is the difference between dig and getent?

`dig` directly queries DNS.

`getent` follows the system's configured name-service resolution rules.

### Q13. What is DNS caching?

DNS caching stores previously resolved DNS information for a period of time to reduce repeated queries.

### Q14. How do you check DNS configuration in Ubuntu?

```bash
resolvectl status
```

### Q15. How do you troubleshoot a domain that cannot be resolved?

Use commands such as:

```bash
getent hosts example.com
dig example.com
resolvectl status
cat /etc/hosts
```

Then investigate the resolver, DNS records, and network connectivity.

### Q16. What is the difference between forward and reverse DNS?

Forward DNS resolves a hostname to an IP address.

Reverse DNS resolves an IP address to a hostname using a PTR record.

### Q17. What is the purpose of port 53?

Port 53 is the standard port used by DNS over UDP and TCP.

### Q18. What is Amazon Route 53?

Amazon Route 53 is an AWS DNS service used for domain registration, DNS hosting, and DNS routing.

### Q19. What does ENOTFOUND mean?

It generally means that the requested hostname could not be resolved.

### Q20. Does successful DNS resolution guarantee a successful application connection?

No. Routing, firewall rules, destination availability, and the service port must also work.

---

## 26. Key Takeaways

- DNS translates domain names into IP addresses.
- DNS allows applications to use hostnames instead of IP addresses.
- `/etc/resolv.conf` contains resolver configuration.
- `/etc/hosts` contains local hostname mappings.
- `/etc/nsswitch.conf` controls name-service lookup order.
- `systemd-resolved` provides DNS resolution and caching on many Ubuntu systems.
- `dig` and `nslookup` are DNS diagnostic tools.
- `getent` tests system hostname resolution.
- A records map hostnames to IPv4 addresses.
- AAAA records map hostnames to IPv6 addresses.
- CNAME records create hostname aliases.
- MX records identify mail servers.
- PTR records are used for reverse DNS.
- DNS commonly uses UDP and TCP port 53.
- Amazon Route 53 provides AWS DNS services.
- DNS resolution and application connectivity are separate troubleshooting steps.

**Next Topic:** Linux Ports, Sockets, and Network Connections.
