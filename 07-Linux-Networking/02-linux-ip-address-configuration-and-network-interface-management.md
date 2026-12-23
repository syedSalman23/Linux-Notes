
# Linux IP Address Configuration and Network Interface Management

## 1. Introduction

Linux networking requires network interfaces and IP addresses to communicate with other devices.

As a DevOps engineer, you should understand how to:

- Identify network interfaces.
- Check assigned IP addresses.
- Enable and disable network interfaces.
- Configure temporary IP addresses.
- Configure static IP addresses.
- Understand DHCP.
- Configure network settings using Netplan.
- Troubleshoot network configuration problems.

These skills are useful when managing Ubuntu servers, AWS EC2 instances, Docker hosts, and other Linux systems.

---

## 2. What Is a Network Interface?

A network interface is a connection point through which a Linux system sends and receives network traffic.

Examples:

```text
eth0
ens5
enp0s3
wlan0
lo
docker0
```

Network interfaces can be:

- Physical Ethernet interfaces.
- Wireless interfaces.
- Loopback interfaces.
- Virtual network interfaces.
- Docker bridge interfaces.

The interface names depend on the operating system and environment.

### Display all network interfaces

```bash
ip link show
```

### Display interfaces in a short format

```bash
ip -br link
```

### Display IP addresses

```bash
ip addr show
```

### Display IPv4 addresses only

```bash
ip -4 addr show
```

### Display IPv6 addresses only

```bash
ip -6 addr show
```

---

## 3. Understand Network Interface Status

A network interface can have different operational states.

Example:

```text
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP>
```

Important terms:

| State or Flag | Meaning |
|---|---|
| UP | Interface is administratively enabled |
| DOWN | Interface is administratively disabled |
| LOWER_UP | Lower network layer reports an active link |
| NO-CARRIER | No usable carrier or link is detected |
| UNKNOWN | Operational state cannot be determined reliably |

### Check interface status

```bash
ip link show
```

Example:

```text
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP>
```

This indicates that the interface is enabled and its lower layer reports an active link.

Important:

An interface being UP does not guarantee internet connectivity.

Routing, DNS, firewall rules, gateway availability, and remote services must also be working.

---

## 4. Enable a Network Interface

Linux provides the `ip link` command to manage network interfaces.

General syntax:

```bash
sudo ip link set dev INTERFACE up
```

Example:

```bash
sudo ip link set dev ens5 up
```

This enables the interface administratively.

Verify:

```bash
ip link show ens5
```

Important:

Replace `ens5` with your actual interface name.

---

## 5. Disable a Network Interface

To disable an interface:

```bash
sudo ip link set dev ens5 down
```

This administratively disables the interface.

Verify:

```bash
ip link show ens5
```

Important safety warning:

Disabling the network interface through which you are connected over SSH can immediately disconnect your session.

Never run this command on a remote production server without confirming an alternative management path.

The `ip link` commands change runtime state. A network management service may restore the interface according to its configuration.

---

## 6. What Is DHCP?

DHCP stands for Dynamic Host Configuration Protocol.

DHCP automatically provides network configuration to a device.

A DHCP server can provide:

- IP address.
- Subnet information.
- Default gateway.
- DNS server information.
- Lease duration.

### Example

A Linux server connects to a network.

The DHCP server assigns:

```text
IP Address:     192.168.1.100
Subnet:         255.255.255.0
Gateway:        192.168.1.1
DNS Server:     192.168.1.1
```

The system can then communicate using the assigned network configuration.

The addresses above are examples.

### Benefits of DHCP

- Automatic IP configuration.
- Less manual configuration.
- Centralized address management.
- Reduced risk of accidentally assigning duplicate addresses.

### Check the IP assigned by DHCP

```bash
ip addr show
```

Check the default route:

```bash
ip route show
```

Check DNS configuration:

```bash
resolvectl status
```

The exact method for identifying DHCP lease details depends on the network management service.

---

## 7. What Is a Static IP Address?

A static IP address is an address configured to remain assigned to a network interface rather than being dynamically assigned for that connection.

Static addressing is useful when a server needs a predictable IP address.

Examples:

- Internal application servers.
- Database servers.
- Network appliances.
- Servers that other systems must reach using a fixed address.

Example:

```text
IP Address: 192.168.1.50
Subnet:     /24
Gateway:    192.168.1.1
DNS:        1.1.1.1
```

These are illustrative values. Use addresses appropriate for your actual network.

### DHCP vs Static IP

| Feature | DHCP | Static IP |
|---|---|---|
| Assignment | Automatic | Configured manually or by reservation |
| IP changes | May change | Intended to remain consistent |
| Configuration | Requires DHCP service | Requires correct network settings |
| Administration | Centralized | Requires careful planning |
| Common use | General client systems | Servers and infrastructure |

Important:

A manually configured static IP must not conflict with another device's IP address.

An alternative is a DHCP reservation, where the DHCP server consistently assigns a particular address to a device.

---

## 8. Temporarily Assign an IP Address Using ip

The `ip addr` command can temporarily add an IP address to an interface.

General syntax:

```bash
sudo ip addr add IP_ADDRESS/PREFIX dev INTERFACE
```

Example using a documentation-only IP address:

```bash
sudo ip addr add 192.0.2.10/24 dev ens5
```

This adds the example address to `ens5`.

The address range `192.0.2.0/24` is reserved for documentation and should not be used as a real production network assignment.

### Verify the IP address

```bash
ip addr show dev ens5
```

### Display IPv4 addresses

```bash
ip -4 addr show dev ens5
```

Important:

This is a temporary runtime configuration.

It may be lost when the interface is reconfigured or the system reboots.

Do not use an arbitrary example IP on a live network.

---

## 9. Remove an IP Address

The `ip addr del` command removes an assigned IP address.

General syntax:

```bash
sudo ip addr del IP_ADDRESS/PREFIX dev INTERFACE
```

Example:

```bash
sudo ip addr del 192.0.2.10/24 dev ens5
```

Verify:

```bash
ip addr show dev ens5
```

Important:

Only remove an address after confirming that it is not required by the system or application.

Removing the IP address used by your active SSH session can disconnect you.

---

## 10. What Is Netplan?

Netplan is a network configuration tool used by Ubuntu.

It reads YAML configuration files and generates configuration for a supported networking backend.

Common backends include:

- systemd-networkd.
- NetworkManager.

Netplan configuration files are commonly stored in:

```text
/etc/netplan/
```

List configuration files:

```bash
ls -l /etc/netplan/
```

Display their contents:

```bash
sudo cat /etc/netplan/*.yaml
```

The actual filenames depend on the system.

Netplan is commonly used on Ubuntu Server, but not every Linux distribution uses it.

---

## 11. Configure DHCP Using Netplan

Suppose your Ubuntu server uses Netplan.

You want the interface to receive its IP configuration automatically through DHCP.

### Step 1: Identify the interface name

```bash
ip -br link
```

Example interface:

```text
ens5
```

Use your actual interface name.

### Step 2: Check existing Netplan configuration

```bash
ls -l /etc/netplan/
```

Read the configuration:

```bash
sudo cat /etc/netplan/CONFIG_FILE.yaml
```

Replace `CONFIG_FILE.yaml` with the actual filename.

### Step 3: Back up the configuration

Before modifying an existing network configuration:

```bash
sudo cp -a /etc/netplan /etc/netplan.backup
```

### Step 4: Edit the configuration file

```bash
sudo nano /etc/netplan/CONFIG_FILE.yaml
```

Example DHCP configuration:

```yaml
network:
  version: 2
  ethernets:
    ens5:
      dhcp4: true
```

Explanation:

- `network`: Top-level network configuration.
- `version: 2`: Netplan configuration format.
- `ethernets`: Ethernet interface configuration.
- `ens5`: Interface name.
- `dhcp4: true`: Enable DHCP for IPv4.

Replace `ens5` with the actual interface name.

### Step 5: Validate the configuration

```bash
sudo netplan generate
```

This generates the backend configuration and reports configuration errors.

### Step 6: Safely test the configuration

```bash
sudo netplan try
```

Netplan attempts the configuration and asks for confirmation.

Confirm the change only when connectivity is working.

If the configuration is not confirmed, Netplan attempts to roll back the change.

### Step 7: Verify network configuration

```bash
ip addr show
```

Check the route:

```bash
ip route show
```

Check DNS:

```bash
resolvectl status
```

Important:

Be careful when changing remote EC2 network configuration. Incorrect settings can interrupt SSH access.

---

## 12. Configure a Static IP Using Netplan

Suppose you need to configure a predictable IP address.

Example network settings:

```text
IP Address:  192.168.1.50/24
Gateway:     192.168.1.1
DNS:         1.1.1.1
```

These are examples for an illustrative private network.

Do not copy them into your EC2 or production server without checking the correct network range, routing, and DNS requirements.

### Step 1: Identify the interface

```bash
ip -br addr
```

### Step 2: Back up the configuration

```bash
sudo cp -a /etc/netplan /etc/netplan.backup
```

### Step 3: Edit the Netplan file

```bash
sudo nano /etc/netplan/CONFIG_FILE.yaml
```

Example static IP configuration:

```yaml
network:
  version: 2
  ethernets:
    ens5:
      dhcp4: false
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

Explanation:

- `dhcp4: false`: Disable DHCP for IPv4 on this interface.
- `addresses`: Configure the static IP address and prefix.
- `routes`: Configure the default route.
- `via`: Specifies the gateway.
- `nameservers`: Configures DNS server addresses.

### Step 4: Validate the configuration

```bash
sudo netplan generate
```

### Step 5: Test safely

```bash
sudo netplan try
```

Confirm the configuration only if connectivity works.

### Step 6: Verify IP address

```bash
ip addr show ens5
```

### Step 7: Verify routing

```bash
ip route show
```

### Step 8: Verify DNS

```bash
resolvectl status
```

Important:

- Use an IP address that belongs to the correct subnet.
- Confirm that the address is not already assigned to another device.
- Use the correct gateway.
- Check for conflicting configuration files.
- Avoid making remote network changes without recovery access.

---

## 13. What Is NetworkManager?

NetworkManager is a service that manages network connections on Linux systems.

It is commonly used on desktop Linux systems and can also be used on servers.

It manages:

- Ethernet connections.
- Wi-Fi connections.
- Network profiles.
- IP configuration.
- DNS configuration.

### Check NetworkManager status

```bash
systemctl status NetworkManager
```

### Check whether nmcli is available

```bash
which nmcli
```

### Display network devices

```bash
nmcli device status
```

### Display network connections

```bash
nmcli connection show
```

### Display active connections

```bash
nmcli connection show --active
```

### Display details about an interface

```bash
nmcli device show
```

Important:

Netplan and NetworkManager are not the same tool.

On systems using Netplan with NetworkManager as the backend, Netplan generates configuration that NetworkManager applies.

Do not manage the same interface using conflicting network managers.

---

## 14. Check Network Service Status

Different Linux systems use different network management services.

### Check NetworkManager

```bash
systemctl status NetworkManager
```

### Check systemd-networkd

```bash
systemctl status systemd-networkd
```

### Check systemd-resolved

```bash
systemctl status systemd-resolved
```

These services have different responsibilities.

| Service | Purpose |
|---|---|
| NetworkManager | Manages network connections |
| systemd-networkd | Configures and manages network interfaces |
| systemd-resolved | Provides DNS resolution services |

A particular system may use some or all of these services depending on its configuration.

---

## 15. What Is the Difference Between Temporary and Persistent IP Configuration?

### Temporary configuration

Example:

```bash
sudo ip addr add 192.0.2.10/24 dev ens5
```

This adds an address at runtime.

It does not automatically create persistent configuration.

The address can be lost during reboot or interface reconfiguration.

### Persistent configuration

Persistent IP configuration is stored in the appropriate network management configuration.

On Ubuntu using Netplan, this is commonly done through YAML files under:

```text
/etc/netplan/
```

Example:

```yaml
network:
  version: 2
  ethernets:
    ens5:
      dhcp4: true
```

### Comparison

| Feature | Temporary | Persistent |
|---|---|---|
| Configuration | Runtime command | Configuration file or network profile |
| Survives reboot | Normally no | Yes, when configured correctly |
| Common tool | `ip` | Netplan or NetworkManager |
| Use case | Testing and troubleshooting | Permanent network configuration |

---

## 16. Common Network Configuration Problems

### Problem 1: Incorrect IP Address

Possible symptoms:

- Cannot communicate with expected network devices.
- Duplicate IP address problems.
- Connection to the wrong subnet.

Check:

```bash
ip addr show
```

Verify the IP address and prefix.

### Problem 2: Incorrect Default Gateway

Possible symptoms:

- Local network communication works.
- Remote network communication fails.

Check:

```bash
ip route show
```

Verify the default route and gateway.

### Problem 3: Incorrect DNS Configuration

Possible symptoms:

- Accessing an IP address works.
- Accessing a domain name fails.

Check:

```bash
resolvectl status
```

Test hostname resolution:

```bash
getent hosts example.com
```

### Problem 4: Interface Is Down

Check:

```bash
ip link show
```

If appropriate, enable the interface:

```bash
sudo ip link set dev ens5 up
```

Do not do this blindly on a remote production server.

### Problem 5: Invalid Netplan Configuration

Check the YAML files:

```bash
ls -l /etc/netplan/
```

Validate:

```bash
sudo netplan generate
```

Safely test:

```bash
sudo netplan try
```

Review the configuration for:

- YAML indentation errors.
- Incorrect interface names.
- Incorrect IP addresses.
- Incorrect subnet prefix.
- Incorrect gateway.
- Invalid DNS configuration.

---

## 17. Practical DevOps Scenario

### Scenario: Ubuntu EC2 Instance Has an IP Configuration Problem

You are managing an Ubuntu EC2 instance.

After a network configuration change, the application cannot communicate with another server.

You must inspect the current configuration.

### Step 1: Check interfaces

```bash
ip -br link
```

### Step 2: Check assigned IP addresses

```bash
ip -br addr
```

### Step 3: Check routing

```bash
ip route show
```

### Step 4: Check DNS

```bash
resolvectl status
```

### Step 5: Test gateway connectivity

Identify the actual default gateway:

```bash
ip route show default
```

Then test the gateway if ICMP is permitted:

```bash
ping -c 4 GATEWAY_IP
```

Replace `GATEWAY_IP` with the real gateway address.

### Step 6: Check destination connectivity

```bash
ping -c 4 DESTINATION_IP
```

Remember that ICMP may be blocked.

### Step 7: Check hostname resolution

```bash
getent hosts DESTINATION_HOSTNAME
```

### Step 8: Inspect Netplan

```bash
ls -l /etc/netplan/
```

Review the configuration:

```bash
sudo cat /etc/netplan/CONFIG_FILE.yaml
```

### Step 9: Identify the actual problem

Possible causes:

- Incorrect interface configuration.
- Incorrect IP address or subnet.
- Incorrect gateway.
- DNS resolution failure.
- Route configuration problem.
- Firewall or security group restriction.
- Remote service unavailable.

### Step 10: Apply the appropriate correction

Make changes only after identifying the cause.

For Netplan configuration:

```bash
sudo netplan generate
sudo netplan try
```

Confirm the change only after verifying connectivity.

### Step 11: Verify application connectivity

Use the appropriate test for the application.

For example:

```bash
nc -vz DESTINATION_IP PORT
```

This checks whether a TCP connection can be established to the destination port.

The final goal is to verify that the application can communicate successfully, not merely that the network interface is UP.

---

## 18. Important Commands Summary

| Command | Purpose |
|---|---|
| `ip link show` | Display network interfaces |
| `ip -br link` | Display interfaces in short format |
| `ip addr show` | Display IP addresses |
| `ip -4 addr show` | Display IPv4 addresses |
| `ip -6 addr show` | Display IPv6 addresses |
| `sudo ip link set dev ens5 up` | Enable an interface |
| `sudo ip link set dev ens5 down` | Disable an interface |
| `sudo ip addr add IP/PREFIX dev ens5` | Temporarily add an IP address |
| `sudo ip addr del IP/PREFIX dev ens5` | Remove an IP address |
| `ip route show` | Display routes |
| `ip route show default` | Display the default route |
| `ls -l /etc/netplan/` | List Netplan files |
| `sudo netplan generate` | Generate and validate backend configuration |
| `sudo netplan try` | Safely test Netplan changes with rollback |
| `nmcli device status` | Display NetworkManager devices |
| `nmcli connection show` | Display NetworkManager connections |
| `resolvectl status` | Display DNS resolver status |
| `getent hosts example.com` | Test hostname resolution |
| `systemctl status NetworkManager` | Check NetworkManager status |
| `systemctl status systemd-networkd` | Check systemd-networkd status |

---

## 19. Practical Exercises

### Exercise 1: Inspect Network Interfaces

Run:

```bash
ip link show
ip -br link
```

Answer:

1. How many interfaces are present?
2. Which interface is your primary network interface?
3. Which interface represents loopback?
4. Which interfaces are UP?

### Exercise 2: Inspect IP Addresses

Run:

```bash
ip addr show
ip -br addr
```

Answer:

1. What is the IPv4 address of your primary interface?
2. What is its subnet prefix?
3. Is the address private or public?
4. Does the interface have an IPv6 address?

### Exercise 3: Understand DHCP

Run:

```bash
ip addr show
ip route show
resolvectl status
```

Answer:

1. What is DHCP?
2. Which IP address is assigned to the interface?
3. What is the default gateway?
4. Which DNS servers are configured?

### Exercise 4: Explore Netplan

Run:

```bash
ls -l /etc/netplan/
```

If Netplan is installed, inspect its configuration:

```bash
sudo netplan get
```

Answer:

1. How many Netplan configuration files exist?
2. Which interface is configured?
3. Is DHCP enabled?
4. Is a static IP configured?

Do not change your network configuration during this exercise.

### Exercise 5: Explore NetworkManager

If NetworkManager is installed, run:

```bash
nmcli device status
nmcli connection show
```

Answer:

1. What devices are managed?
2. Which connections are active?
3. What is the difference between a device and a connection profile?

---

## 20. Interview Questions and Answers

### Q1. What is a network interface?

A network interface is a connection point through which a Linux system sends and receives network traffic.

### Q2. How do you check network interfaces?

```bash
ip link show
```

### Q3. How do you check IP addresses?

```bash
ip addr show
```

### Q4. How do you enable a network interface?

```bash
sudo ip link set dev ens5 up
```

### Q5. How do you disable a network interface?

```bash
sudo ip link set dev ens5 down
```

### Q6. What is DHCP?

DHCP automatically assigns network configuration such as IP addresses, gateways, and DNS server information.

### Q7. What is a static IP address?

A static IP address is manually configured or consistently assigned through a reservation so that the address remains predictable.

### Q8. What is Netplan?

Netplan is a network configuration tool used by Ubuntu to generate configuration for supported network management backends.

### Q9. Where are Netplan configuration files stored?

```text
/etc/netplan/
```

### Q10. How do you test Netplan configuration safely?

```bash
sudo netplan try
```

### Q11. What is NetworkManager?

NetworkManager is a Linux service that manages network connections and network devices.

### Q12. What is the difference between temporary and persistent IP configuration?

Temporary configuration is applied at runtime and normally does not survive reboot.

Persistent configuration is stored in the network configuration system and is applied again when the system starts or networking is reconfigured.

### Q13. How do you check the default gateway?

```bash
ip route show default
```

### Q14. What happens if the wrong gateway is configured?

The system may fail to communicate with destinations outside its directly connected networks.

### Q15. Why should you be careful when disabling a network interface over SSH?

Disabling the interface used by the SSH connection can disconnect the session and prevent remote access.

---

## 21. Key Takeaways

- A network interface provides network connectivity.
- `ip link` displays interface information.
- `ip addr` displays assigned IP addresses.
- `ip route` displays routing information.
- DHCP assigns network settings automatically.
- Static IP configuration provides a predictable address.
- Netplan is commonly used for network configuration on Ubuntu.
- Netplan files are stored under `/etc/netplan/`.
- NetworkManager manages network devices and connection profiles.
- `netplan generate` validates and generates configuration.
- `netplan try` provides a safer way to test network changes.
- Temporary `ip` commands do not normally survive reboot.
- Always check IP, gateway, routing, and DNS when troubleshooting.
- Avoid network configuration changes on remote servers without recovery access.

**Next Topic:** Linux DNS Configuration and Troubleshooting.
