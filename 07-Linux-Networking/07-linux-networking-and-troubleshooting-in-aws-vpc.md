
# Linux Networking and Troubleshooting in AWS VPC

## 1. Introduction

AWS networking is an important skill for DevOps and Cloud Engineers.

When deploying applications on AWS, we need to understand how EC2 instances communicate with other resources.

Common AWS networking components include:

- VPC
- Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Network ACLs
- Elastic Network Interfaces
- Private IP Addresses
- Public IP Addresses

As a DevOps engineer, you should understand how these components work together.

This knowledge helps troubleshoot:

- EC2 instances that cannot access the internet.
- Applications that cannot connect to databases.
- SSH connectivity problems.
- Load balancer connectivity issues.
- Private subnet communication problems.
- Security group and routing issues.

---

## 2. What Is AWS VPC?

VPC stands for Virtual Private Cloud.

A VPC is a logically isolated virtual network in AWS where you can launch resources such as EC2 instances.

You can configure:

- IP address ranges.
- Subnets.
- Route tables.
- Internet gateways.
- NAT gateways.
- Network ACLs.
- Security groups.

Example:

```text
AWS Region
    |
    v
VPC: 10.0.0.0/16
    |
    +-----------------------+
    |                       |
    v                       v
Public Subnet           Private Subnet
10.0.1.0/24             10.0.2.0/24
    |                       |
    v                       v
EC2 Web Server          EC2 App Server
```

This is an example network architecture.

The VPC provides an isolated network environment for AWS resources.

### Example VPC configuration

```text
VPC CIDR: 10.0.0.0/16
Region: ap-south-1
```

The CIDR range defines the private IPv4 address space of the VPC.

Important:

- A VPC belongs to an AWS Region.
- A subnet belongs to one Availability Zone.
- Multiple subnets can exist within one VPC.
- Resources communicate according to their routes and security rules.

---

## 3. What Is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR notation defines an IP address range using an IP address and prefix length.

Example:

```text
10.0.0.0/16
```

The `/16` represents the number of network prefix bits.

Common CIDR examples:

| CIDR | Total IPv4 Addresses |
|---|---:|
| `10.0.0.0/8` | 16,777,216 |
| `10.0.0.0/16` | 65,536 |
| `10.0.1.0/24` | 256 |
| `10.0.1.0/25` | 128 |
| `10.0.1.0/26` | 64 |

AWS reserves five IPv4 addresses in each IPv4 subnet.

For example, a subnet with CIDR `10.0.1.0/24` has 251 IPv4 addresses available for assigning to resources.

### Example

```text
VPC CIDR: 10.0.0.0/16

Subnet 1: 10.0.1.0/24
Subnet 2: 10.0.2.0/24
Subnet 3: 10.0.3.0/24
```

All three subnets belong to the VPC address range.

Important:

Subnet CIDR ranges must fit inside the VPC range and must not overlap with other subnets in that VPC.

---

## 4. What Is an AWS Subnet?

A subnet is a smaller network range created inside a VPC.

Subnets help organize resources and control network routing.

Two common subnet categories are:

1. Public subnet.
2. Private subnet.

### Public Subnet

A public subnet has a route to an Internet Gateway for internet traffic.

Example:

```text
Internet
   |
   v
Internet Gateway
   |
   v
Public Route Table
   |
   v
Public Subnet
   |
   v
Web Server EC2
```

An EC2 instance also needs an appropriate public IP address or Elastic IP, security rules, and host configuration to be reachable from the internet.

### Private Subnet

A private subnet does not have a direct route to an Internet Gateway for direct internet access.

Example:

```text
Private Subnet
      |
      v
Application EC2
      |
      v
Database EC2
```

Private subnet resources can communicate with other permitted VPC resources.

A private subnet may use a NAT Gateway for outbound IPv4 internet access.

### Public vs Private Subnet

| Feature | Public Subnet | Private Subnet |
|---|---|---|
| Direct Internet Gateway route | Yes, typically | No |
| Public IP for EC2 | Can be assigned | Usually not required |
| Internet access | Can be directly routed | Usually through NAT for outbound IPv4 |
| Common use | Web servers, NAT Gateway | Application and database servers |

Important:

A subnet is considered public or private based primarily on its routing configuration, not simply because an EC2 instance has a public IP address.

---

## 5. What Is a Route Table?

A route table contains rules that determine where network traffic should be directed.

Each route contains information about:

- Destination CIDR.
- Target.

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

Explanation:

- `10.0.0.0/16`: Traffic within the VPC uses the local route.
- `0.0.0.0/0`: Other IPv4 destinations use the Internet Gateway.

### Public subnet route table

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         Internet Gateway
```

### Private subnet route table

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         NAT Gateway
```

The private route table sends default-route IPv4 traffic through the NAT Gateway.

Important:

- The local route allows communication within the VPC according to other network controls.
- A route table does not automatically permit traffic through a security group or network ACL.
- AWS uses the most specific matching route when selecting a route.

### Check routes in Linux

From an EC2 instance:

```bash
ip route show
```

This displays the routes configured inside the guest operating system.

Important distinction:

The Linux routing table and AWS VPC route table are separate routing layers. Check both when investigating connectivity.

---

## 6. What Is an Internet Gateway?

An Internet Gateway (IGW) is an AWS VPC component that enables communication between a VPC and the internet.

An Internet Gateway must be attached to a VPC.

Example:

```text
Internet
    |
    v
Internet Gateway
    |
    v
Public Route Table
    |
    v
Public Subnet
    |
    v
EC2 Instance
```

For an EC2 instance to communicate directly with the internet through an Internet Gateway, the required conditions include:

- An attached Internet Gateway.
- A suitable route to the Internet Gateway.
- A public IPv4 address or Elastic IP for IPv4 internet communication.
- Security group rules.
- Network ACL rules.
- Appropriate guest operating system configuration.

An Internet Gateway alone does not make every EC2 instance publicly accessible.

---

## 7. What Is a NAT Gateway?

NAT stands for Network Address Translation.

A NAT Gateway allows resources in a private subnet to initiate connections to external IPv4 destinations without allowing those destinations to initiate unsolicited connections directly to the private resource.

Example:

```text
             Internet
                 |
                 v
           Internet Gateway
                 |
                 v
             NAT Gateway
                 |
                 v
            Private Subnet
                 |
                 v
             EC2 Instance
```

### Why do we need a NAT Gateway?

Suppose an application server is running in a private subnet.

It needs to download software updates from the internet.

However, the instance should not be directly accessible from the internet.

A NAT Gateway provides outbound IPv4 internet connectivity.

### NAT Gateway requirements

For a public NAT Gateway:

- It is created in a public subnet.
- The public subnet has a route to an Internet Gateway.
- The NAT Gateway is associated with an Elastic IP.
- The private subnet route table directs internet-bound IPv4 traffic to the NAT Gateway.

Example private route:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         NAT Gateway
```

Important:

A NAT Gateway is not the same as a normal Linux firewall or an Internet Gateway.

It provides address translation and outbound connectivity for supported private-subnet use cases.

---

## 8. What Is a Security Group?

A Security Group is a virtual firewall associated with an AWS resource's network interface.

It controls incoming and outgoing traffic.

Security groups are stateful.

This means return traffic for an allowed connection is automatically permitted, regardless of whether a matching reverse-direction rule exists.

### Example

An EC2 web server requires:

- SSH on port 22.
- HTTP on port 80.
- HTTPS on port 443.

Example inbound rules:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Trusted administration IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

Example outbound rule:

| Type | Protocol | Port | Destination |
|---|---|---:|---|
| All traffic | All | All | 0.0.0.0/0 |

These are illustrative rules. In production, restrict traffic to the minimum required sources and destinations.

### Check security groups in AWS

In the AWS Console:

1. Open EC2.
2. Select Instances.
3. Select the EC2 instance.
4. Open the Security tab.
5. Review inbound and outbound rules.

Important:

A security group does not start an application or make a service listen on a port.

The application must be running and listening on the correct interface.

---

## 9. What Is a Network ACL?

NACL stands for Network Access Control List.

A Network ACL is a security layer associated with a subnet.

It controls inbound and outbound traffic at the subnet level.

Network ACLs are stateless.

This means inbound and outbound traffic must be permitted separately.

### Example inbound rules

| Rule | Protocol | Port | Source | Action |
|---|---|---:|---|---|
| 100 | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW |
| * | All | All | All | DENY |

The example includes ephemeral ports for illustrative return-traffic requirements. Actual rules must be designed according to traffic flows and security requirements.

### How do NACLs work?

- Rules are evaluated in ascending rule-number order.
- The first matching rule determines the action.
- Allow and deny rules can be configured.
- Inbound and outbound rules are evaluated separately.

### Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Network interface/resource | Subnet |
| Stateful | Yes | No |
| Explicit DENY rules | No | Yes |
| Rule evaluation | Allow rules | Ordered numbered rules |
| Return traffic | Automatically tracked | Must be allowed separately |

Important:

A correct inbound NACL rule may not be enough if the response traffic is blocked by the outbound NACL.

---

## 10. What Is an Elastic Network Interface?

An Elastic Network Interface (ENI) is a virtual network interface that can be attached to an EC2 instance.

It can have:

- Private IPv4 addresses.
- A primary private IP address.
- Secondary private IP addresses.
- Security groups.
- A MAC address.
- An associated subnet.

Example:

```text
EC2 Instance
      |
      v
Elastic Network Interface
      |
      +------------------+
      |                  |
      v                  v
Primary Private IP   Security Groups
```

### Why are ENIs useful?

They help with:

- Network separation.
- Multiple private IP addresses.
- Network appliance designs.
- Moving an interface between supported instances.
- Associating different security groups.

### Check Linux network interfaces

```bash
ip link show
```

### Check assigned IP addresses

```bash
ip addr show
```

### Check MAC address information

```bash
ip link show
```

For AWS-specific ENI details, inspect the network interface through the AWS Console or AWS CLI.

---

## 11. What Is an Elastic IP?

An Elastic IP (EIP) is a static public IPv4 address allocated to your AWS account.

It can be associated with supported AWS resources, including an EC2 network interface.

Common uses:

- A stable public IPv4 address.
- Internet-facing server configurations.
- Network address management.

### Public IP vs Elastic IP

| Feature | Public IP | Elastic IP |
|---|---|---|
| Purpose | Public IPv4 connectivity | Static public IPv4 address |
| Assignment | May be automatically assigned | Allocated to the AWS account |
| Persistence | Can change after stop/start in common configurations | Remains allocated until released |
| Association | Assigned through AWS resource configuration | Can be associated with supported resources |

Important:

Public IPv4 addresses and Elastic IP addresses may incur charges. Check current AWS pricing and your account's usage.

---

## 12. Example AWS Three-Tier Architecture

A common DevOps architecture separates web, application, and database components.

Example:

```text
                        Internet
                           |
                           v
                     Internet Gateway
                           |
                           v
                    Public Subnet
                     10.0.1.0/24
                           |
                           v
                    Load Balancer
                           |
                           v
                  Application Subnet
                     10.0.2.0/24
                           |
                           v
                     EC2 Instances
                           |
                           v
                    Database Subnet
                     10.0.3.0/24
                           |
                           v
                         RDS
```

### Tier 1: Web Layer

Contains:
- Application Load Balancer.
- Public entry point.
- Incoming HTTP and HTTPS traffic.

### Tier 2: Application Layer

Contains:
- Application EC2 instances.
- Backend services.
- Application processing.

The application layer accepts traffic only from trusted sources such as the load balancer.

### Tier 3: Database Layer

Contains:
- RDS database.
- Private database storage.
- Database access restricted to the application layer.

The database should not normally be directly exposed to the public internet.

### Example security group communication

```text
Internet
   |
   v
ALB Security Group
   |
   | TCP 80 / 443
   v
Application Security Group
   |
   | TCP 8080
   v
Database Security Group
   |
   | TCP 3306
   v
MySQL
```

In a three-tier architecture, security group rules can reference other security groups to restrict communication between tiers.

---

## 13. How Linux Networking Works Inside an EC2 Instance

When an EC2 instance is launched, AWS provides a virtual network interface.

Linux sees that interface as a network device.

Example:

```text
AWS VPC
   |
   v
EC2 Network Interface
   |
   v
Linux Interface: ens5
   |
   v
Private IP Address
   |
   v
Linux Routing Table
   |
   v
Application Traffic
```

Check interface information:

```bash
ip -br link
```

Check IP addresses:

```bash
ip -br addr
```

Check routes:

```bash
ip route show
```

Check the default gateway:

```bash
ip route show default
```

Check listeners:

```bash
sudo ss -tulnp
```

Important:

AWS manages parts of the virtual networking infrastructure, while Linux manages the guest operating system's interface and routing configuration.

Changing Linux networking configuration does not automatically change the VPC route table or security group rules.

---

## 14. AWS EC2 Cannot Access the Internet

### Scenario

You launch an EC2 instance and try:

```bash
curl https://example.com
```

But the request fails.

Possible causes:

- The subnet does not have a route to an Internet Gateway or NAT Gateway.
- The VPC does not have an attached Internet Gateway.
- The EC2 instance lacks an appropriate public IPv4 address for direct IPv4 internet access.
- Security group egress rules block traffic.
- Network ACL rules block traffic.
- Linux firewall rules block traffic.
- DNS resolution is failing.
- The destination is unavailable.

### Step 1: Check IP configuration

```bash
ip -br addr
```

### Step 2: Check Linux routing

```bash
ip route show
```

### Step 3: Check the route to an internet destination

```bash
ip route get 1.1.1.1
```

### Step 4: Check DNS

```bash
getent hosts example.com
```

### Step 5: Test IP connectivity

```bash
ping -c 4 1.1.1.1
```

ICMP may be blocked. A failed ping is not conclusive.

### Step 6: Test HTTPS connectivity

```bash
curl -v https://example.com
```

### Step 7: Check AWS network configuration

Verify:

1. VPC configuration.
2. Subnet association.
3. Route table.
4. Internet Gateway or NAT Gateway.
5. Security group outbound rules.
6. Network ACL inbound and outbound rules.

### Step 8: Identify the actual cause

Do not assume that an EC2 instance needs a public IP.

A private EC2 instance may have outbound internet access through a properly configured NAT Gateway.

---

## 15. AWS EC2 SSH Connection Troubleshooting

### Scenario

You cannot connect to an Ubuntu EC2 instance using SSH.

Example:

```bash
ssh -i my-key.pem ubuntu@PUBLIC_IP
```

Possible causes:

- Incorrect public IP.
- Incorrect SSH username.
- Incorrect private key.
- SSH service not running.
- Security group blocks TCP 22.
- Network ACL blocks traffic.
- Missing route.
- Host firewall blocks SSH.
- Instance is unavailable.

### Step 1: Check the EC2 instance state

In AWS Console, verify that the instance is running.

### Step 2: Check the public IP

Confirm that the instance has the expected public IPv4 address or Elastic IP.

### Step 3: Check the security group

Verify that inbound TCP port 22 is permitted from your current public IP address or trusted source network.

### Step 4: Check subnet route table

For direct public IPv4 SSH connectivity, verify:

- Internet Gateway is attached.
- Route table has a route to the Internet Gateway.
- The EC2 instance has an appropriate public IPv4 address.

### Step 5: Check Network ACLs

Verify inbound SSH traffic and the outbound response traffic.

### Step 6: Check the instance if console or recovery access is available

```bash
sudo systemctl status ssh
```

Check the listening port:

```bash
sudo ss -tlnp | grep ':22'
```

### Step 7: Check host firewall

```bash
sudo ufw status verbose
```

### Step 8: Check SSH logs

On Ubuntu:

```bash
sudo journalctl -u ssh -b
```

You can also inspect:

```bash
sudo tail -50 /var/log/auth.log
```

The actual log content depends on the SSH connection attempt and system logging configuration.

Important:

Do not disable the firewall or expose SSH to the entire internet as a quick fix.

Consider AWS Systems Manager Session Manager or another supported recovery method when SSH access is unavailable.

---

## 16. AWS Application Cannot Connect to RDS

### Scenario

Your application is running on an EC2 instance.

Your RDS MySQL database is located in a private subnet.

The application reports a database connection failure.

Example:

```text
ECONNREFUSED database.example.internal:3306
```

The error alone does not establish whether the problem is caused by routing, a firewall, DNS, or MySQL.

### Step 1: Check database hostname resolution

From the application EC2 instance:

```bash
getent hosts database.example.internal
```

### Step 2: Check application-server IP configuration

```bash
ip -br addr
```

### Step 3: Check routing

```bash
ip route show
```

### Step 4: Test database TCP port

```bash
nc -vz DATABASE_ENDPOINT 3306
```

Replace `DATABASE_ENDPOINT` with the actual RDS endpoint.

### Step 5: Check application security group

The application server's security group must permit outbound traffic to the database connection.

### Step 6: Check RDS security group

The RDS security group must allow inbound TCP port 3306 from the application server's security group or another appropriate trusted source.

### Step 7: Check network ACLs

Verify that the subnet ACL rules allow:
- Outbound database connection traffic.
- Inbound database connection traffic.
- Required response traffic.

### Step 8: Check VPC routing

Verify that the application and database subnets have appropriate routes.

### Step 9: Check RDS status

In AWS Console, verify:
- RDS instance status.
- Database endpoint.
- Database port.
- VPC association.
- Subnet group.
- Security groups.

### Step 10: Verify the application connection

After resolving the issue, test using the actual application or a database client with the correct credentials.

Important:

RDS manages the database host. You generally do not SSH into an RDS database instance to run Linux commands.

---

## 17. Useful AWS CLI Commands for Network Troubleshooting

The AWS CLI can help inspect VPC networking resources.

These are read-only inspection commands.

### Check EC2 instances

```bash
aws ec2 describe-instances
```

### Check EC2 network interfaces

```bash
aws ec2 describe-network-interfaces
```

### Check VPCs

```bash
aws ec2 describe-vpcs
```

### Check subnets

```bash
aws ec2 describe-subnets
```

### Check route tables

```bash
aws ec2 describe-route-tables
```

### Check security groups

```bash
aws ec2 describe-security-groups
```

### Check network ACLs

```bash
aws ec2 describe-network-acls
```

### Check Internet Gateways

```bash
aws ec2 describe-internet-gateways
```

### Check NAT Gateways

```bash
aws ec2 describe-nat-gateways
```

### Example: Inspect the default VPC

```bash
aws ec2 describe-vpcs --filters Name=isDefault,Values=true
```

### Example: Inspect subnets in a VPC

```bash
aws ec2 describe-subnets --filters Name=vpc-id,Values=VPC_ID
```

Replace `VPC_ID` with the actual VPC ID.

### Example: Inspect route tables

```bash
aws ec2 describe-route-tables --filters Name=vpc-id,Values=VPC_ID
```

Important:

- AWS CLI must be installed and configured.
- The identity used must have permission to view the requested resources.
- Specify the correct AWS Region.
- These commands display configuration; they do not automatically fix networking problems.

---

## 18. What Are VPC Flow Logs?

VPC Flow Logs capture information about IP traffic going to and from network interfaces, subnets, or VPCs.

They are useful for investigating network communication.

Flow log records can include information such as:

- Source IP address.
- Destination IP address.
- Source port.
- Destination port.
- Protocol.
- Packet and byte counts.
- Traffic start and end times.
- Action such as ACCEPT or REJECT.

### Example

```text
Source IP:       10.0.1.10
Destination IP:  10.0.2.20
Source Port:     45000
Destination Port: 3306
Protocol:        TCP
Action:          REJECT
```

This is illustrative data.

The REJECT action indicates that the traffic was rejected by the relevant network controls.

### Why are VPC Flow Logs useful?

They help investigate:

- Rejected traffic.
- Unexpected traffic flows.
- Security group and network ACL issues.
- Communication between EC2 instances.
- Application connectivity problems.

Important:

Flow Logs do not capture every detail of an application connection.

They are traffic metadata, not packet captures.

---

## 19. Practical Troubleshooting Workflow for AWS

When an application cannot communicate with another AWS resource, follow this sequence.

```text
Application Connection Failure
             |
             v
Check Application Configuration
             |
             v
Check DNS Resolution
             |
             v
Check Linux IP Address
             |
             v
Check Linux Routing
             |
             v
Check Destination Listener
             |
             v
Check EC2 Security Groups
             |
             v
Check Network ACLs
             |
             v
Check VPC Route Tables
             |
             v
Check NAT Gateway / IGW
             |
             v
Check VPC Flow Logs
             |
             v
Identify Root Cause
             |
             v
Apply Correct Fix
             |
             v
Verify Application Connectivity
```

Do not change multiple networking components at the same time.

Make one justified change, then verify the result.

---

## 20. Important AWS Networking Commands Summary

### Linux Commands

| Command | Purpose |
|---|---|
| `ip -br addr` | Display interface IP addresses |
| `ip link show` | Display network interfaces |
| `ip route show` | Display Linux routing table |
| `ip route get IP` | Check route to destination |
| `getent hosts DOMAIN` | Check hostname resolution |
| `ping -c 4 IP` | Test ICMP connectivity |
| `nc -vz IP PORT` | Test TCP connectivity |
| `curl -v URL` | Test application connectivity |
| `sudo ss -tulnp` | Display listening ports |
| `sudo ufw status verbose` | Check host firewall |

### AWS CLI Commands

| Command | Purpose |
|---|---|
| `aws ec2 describe-instances` | Inspect EC2 instances |
| `aws ec2 describe-network-interfaces` | Inspect ENIs |
| `aws ec2 describe-vpcs` | Inspect VPCs |
| `aws ec2 describe-subnets` | Inspect subnets |
| `aws ec2 describe-route-tables` | Inspect route tables |
| `aws ec2 describe-security-groups` | Inspect security groups |
| `aws ec2 describe-network-acls` | Inspect Network ACLs |
| `aws ec2 describe-internet-gateways` | Inspect Internet Gateways |
| `aws ec2 describe-nat-gateways` | Inspect NAT Gateways |

---

## 21. Practical Exercises

### Exercise 1: Understand VPC Architecture

Study this example:

```text
VPC: 10.0.0.0/16
    |
    +--------------------------+
    |                          |
    v                          v
Public Subnet              Private Subnet
10.0.1.0/24                10.0.2.0/24
    |                          |
    v                          v
Web Server                Application Server
```

Answer:

1. What is a VPC?
2. What is a subnet?
3. What is the difference between a public and private subnet?
4. What is a CIDR range?

### Exercise 2: Understand Route Tables

Study:

```text
Public Route Table
10.0.0.0/16 -> local
0.0.0.0/0   -> Internet Gateway
```

Answer:

1. What is the local route?
2. What does `0.0.0.0/0` mean?
3. Why is an Internet Gateway required for direct IPv4 internet access?

### Exercise 3: Understand Security Groups

Suppose an EC2 web server needs:

```text
SSH:   22
HTTP:  80
HTTPS: 443
```

Answer:

1. Which inbound rules are required?
2. Why should SSH access be restricted?
3. What does stateful mean?
4. Can a security group have explicit DENY rules?

### Exercise 4: Understand Network ACLs

Answer:

1. What is a Network ACL?
2. Why is it stateless?
3. Why should you check both inbound and outbound rules?
4. How are NACL rules evaluated?

### Exercise 5: Linux Networking on EC2

On an Ubuntu EC2 instance, run:

```bash
ip -br addr
ip route show
sudo ss -tulnp
```

Answer:

1. What is the primary network interface?
2. What is the private IP?
3. What is the default gateway?
4. Which ports are listening?

### Exercise 6: AWS Application Connectivity

Scenario:

Your application EC2 instance cannot connect to RDS MySQL on port 3306.

Write the commands and AWS console checks you would use to investigate:

1. DNS resolution.
2. Linux routing.
3. TCP connectivity.
4. Application security group.
5. RDS security group.
6. Network ACL.
7. VPC routing.

Do not change production network rules during the exercise.

---

## 22. Interview Questions and Answers

### Q1. What is a VPC?

A VPC is a logically isolated virtual network in AWS where AWS resources can be launched.

### Q2. What is a subnet?

A subnet is a smaller network range created within a VPC.

### Q3. What is the difference between public and private subnets?

A public subnet has a route to an Internet Gateway.

A private subnet does not have a direct Internet Gateway route for direct internet access.

### Q4. What is an Internet Gateway?

An Internet Gateway enables communication between a VPC and the internet.

### Q5. What is a NAT Gateway?

A NAT Gateway allows private subnet resources to initiate outbound IPv4 connections to external networks without accepting unsolicited inbound connections directly from the internet.

### Q6. What is a route table?

A route table contains rules that determine where network traffic should be directed.

### Q7. What is a Security Group?

A Security Group is a stateful virtual firewall associated with supported AWS resources through their network interfaces.

### Q8. What is a Network ACL?

A Network ACL is a stateless subnet-level firewall that supports allow and deny rules.

### Q9. What is the difference between Security Groups and Network ACLs?

Security groups are stateful and associated with network interfaces.

Network ACLs are stateless and associated with subnets.

### Q10. What is an ENI?

An Elastic Network Interface is a virtual network interface that can be attached to an EC2 instance.

### Q11. What is an Elastic IP?

An Elastic IP is a static public IPv4 address allocated to an AWS account.

### Q12. Why can't a private EC2 instance directly access the internet?

A private subnet normally lacks a direct route through an Internet Gateway. Outbound IPv4 internet access can be provided through a properly configured NAT Gateway.

### Q13. What is VPC Flow Logs?

VPC Flow Logs capture metadata about IP traffic flowing to and from selected VPC resources.

### Q14. How do you troubleshoot an EC2 connectivity problem?

Check:

1. Linux IP configuration.
2. Linux routing.
3. DNS resolution.
4. Destination service.
5. Security Groups.
6. Network ACLs.
7. VPC route tables.
8. Internet or NAT Gateway configuration.

### Q15. What is the purpose of the local route in a VPC route table?

The local route enables communication between resources within the VPC's routed address space, subject to other network controls.

### Q16. Can an EC2 instance have a private IP without a public IP?

Yes. EC2 instances in private subnets commonly use private IP addresses without public IP addresses.

### Q17. Does an Internet Gateway automatically provide internet access to every EC2 instance in a VPC?

No. Routing, addressing, security groups, Network ACLs, and operating system configuration must also be correct.

### Q18. Does an AWS security group override a Linux firewall?

No. They are separate security layers. Traffic must be permitted by all relevant controls.

---

## 23. Key Takeaways

- VPC provides an isolated virtual network in AWS.
- Subnets divide VPC address space.
- CIDR defines IP address ranges.
- Public subnets have routes to an Internet Gateway.
- Private subnets do not have direct Internet Gateway routes.
- Route tables determine network traffic paths.
- Internet Gateways provide direct internet connectivity for appropriately configured resources.
- NAT Gateways provide outbound IPv4 connectivity for private resources.
- Security groups are stateful.
- Network ACLs are stateless.
- ENIs provide virtual network connectivity to EC2 instances.
- Elastic IPs provide static public IPv4 addresses.
- Linux and AWS maintain separate networking configurations.
- VPC Flow Logs help investigate network traffic.
- Always check routing and security rules at multiple layers.
- Verify application connectivity after making network changes.

**Next Topic:** Linux SSH Configuration and Remote Server Administration.
