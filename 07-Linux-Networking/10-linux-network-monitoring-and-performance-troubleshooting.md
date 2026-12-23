
# Linux Network Monitoring and Performance Troubleshooting

## 1. What Is Network Monitoring?

Network monitoring is the process of observing network activity and performance to identify connectivity and performance problems.

It helps administrators understand how a Linux server communicates with other systems.

Important areas to monitor:

- Network bandwidth.
- Incoming and outgoing traffic.
- Packet drops.
- Packet errors.
- Network connections.
- TCP retransmissions.
- Network latency.
- Interface status.
- Network utilization.

As a DevOps engineer, network monitoring is important when managing:

- AWS EC2 instances.
- Application servers.
- Database servers.
- Docker hosts.
- Kubernetes nodes.
- Load balancers.
- Microservices.

---

## 2. Why Is Network Monitoring Important?

Suppose an application is running on an Ubuntu EC2 instance.

Users report that the application is responding slowly.

Possible reasons:

- High network traffic.
- Network packet loss.
- TCP retransmissions.
- Network interface errors.
- High latency.
- Application overload.
- Slow database communication.

Network monitoring helps identify whether the issue is related to the network or another component.

### Example monitoring architecture

```text
Linux Server
     |
     v
Network Interface
     |
     v
Network Metrics
     |
     v
Monitoring Agent
     |
     v
Prometheus / CloudWatch
     |
     v
Grafana Dashboard
     |
     v
Alerts and Investigation
```

---

## 3. What Is Network Bandwidth?

Network bandwidth is the maximum data transfer capacity of a network connection.

It is commonly measured in:

- bps: Bits per second.
- Kbps: Kilobits per second.
- Mbps: Megabits per second.
- Gbps: Gigabits per second.

Example:

```text
Network Bandwidth: 1 Gbps
```

This represents a theoretical capacity of one billion bits per second.

Actual application throughput can be lower because of:

- Protocol overhead.
- Network congestion.
- Packet loss.
- Server limitations.
- Storage performance.
- Application processing.

### Bandwidth vs Throughput

| Feature | Bandwidth | Throughput |
|---|---|---|
| Meaning | Available network capacity | Actual data transferred per unit of time |
| Measurement | bps, Mbps, Gbps | bps, Mbps, Gbps |
| Purpose | Describes capacity | Measures actual performance |

Example:

A server has a network capacity of 1 Gbps.

An application currently transfers data at 200 Mbps.

Here:

- Bandwidth capacity: 1 Gbps.
- Actual throughput: 200 Mbps.

Important:

Do not assume that low throughput automatically means the network interface is faulty. The application, remote server, network path, and other resources may also limit throughput.

---

## 4. What Is Network Latency?

Network latency is the time taken for data to travel between two endpoints.

It is commonly measured in milliseconds (ms).

Example:

```text
Network Latency: 25 ms
```

Lower latency generally means a faster response between endpoints.

High latency can cause:

- Slow application responses.
- Delayed database queries.
- Slow API communication.
- Poor user experience.
- Increased request processing time.

### Check latency using ping

```bash
ping -c 4 8.8.8.8
```

Example:

```text
64 bytes from 8.8.8.8: icmp_seq=1 ttl=117 time=20.5 ms
```

Explanation:

- `icmp_seq`: ICMP packet sequence.
- `ttl`: Time to Live value.
- `time`: Measured round-trip time.

Important:

Ping measures ICMP round-trip time. It does not directly measure application response time.

ICMP traffic may also be filtered or deprioritized.

---

## 5. What Is Packet Loss?

Packet loss occurs when network packets fail to reach their intended destination.

Example:

```text
Packets transmitted: 100
Packets received:    95
Packet loss:          5%
```

Possible causes:

- Network congestion.
- Hardware or interface problems.
- Network configuration errors.
- Firewall policies.
- Overloaded network devices.
- Problems in the network path.

Packet loss can affect:
- Application communication.
- File transfers.
- Voice and video applications.
- TCP performance.
- Real-time services.

### Check packet loss using ping

```bash
ping -c 20 example.com
```

Example output:

```text
20 packets transmitted, 19 received, 5% packet loss
```

This indicates that one of the twenty probes did not receive a reply.

Important:

A missing ping response does not always indicate actual application packet loss. ICMP responses may be filtered or rate-limited.

Use application-level tests and other monitoring evidence to investigate further.

---

## 6. What Is Network Jitter?

Network jitter is the variation in packet delay over time.

Example:

```text
Packet 1: 10 ms
Packet 2: 12 ms
Packet 3: 35 ms
Packet 4: 15 ms
```

The response times vary.

High jitter can affect:

- Voice calls.
- Video conferencing.
- Real-time applications.
- Interactive services.

Jitter is different from latency.

| Feature | Latency | Jitter |
|---|---|---|
| Meaning | Network delay | Variation in network delay |
| Unit | Milliseconds | Milliseconds |
| Example | Average delay is 20 ms | Delay varies between 10 and 50 ms |

Some monitoring tools report latency variation or standard deviation as indicators related to jitter.

---

## 7. What Is a Network Interface Counter?

Linux maintains statistics for network interfaces.

These statistics help identify:

- Received packets.
- Transmitted packets.
- Received bytes.
- Transmitted bytes.
- Packet errors.
- Dropped packets.

### Check interface statistics

```bash
ip -s link show
```

Check one interface:

```bash
ip -s link show dev ens5
```

Replace `ens5` with your actual interface name.

Example:

```text
RX: bytes  packets  errors  dropped  overrun  mcast
     1000    100      0        0        0       10

TX: bytes  packets  errors  dropped  carrier  collsns
      800     90      0        0        0       0
```

This is illustrative output.

### Understand the counters

| Counter | Meaning |
|---|---|
| RX bytes | Total received bytes |
| RX packets | Total received packets |
| RX errors | Receive errors |
| RX dropped | Received packets dropped |
| TX bytes | Total transmitted bytes |
| TX packets | Total transmitted packets |
| TX errors | Transmit errors |
| TX dropped | Transmitted packets dropped |

Important:

These counters are generally cumulative since the interface was initialized.

To understand current activity, compare the values at two different times.

A nonzero counter does not automatically mean the interface currently has a problem. Look for abnormal increases and investigate the cause.

---

## 8. Check Network Statistics Using /proc/net/dev

Linux provides network interface statistics through:

```text
/proc/net/dev
```

Display the information:

```bash
cat /proc/net/dev
```

The output includes:
- Interface names.
- Received bytes.
- Received packets.
- Receive errors.
- Receive drops.
- Transmitted bytes.
- Transmitted packets.
- Transmit errors.
- Transmit drops.

This file is useful for inspecting network interface statistics directly.

You can also run:

```bash
watch -n 2 cat /proc/net/dev
```

The `watch` command refreshes the output every two seconds.

Press `Ctrl+C` to stop watching.

---

## 9. What Is ethtool?

`ethtool` is a Linux utility used to inspect and manage Ethernet device settings.

It can display:
- Link status.
- Speed.
- Duplex mode.
- Interface capabilities.
- Driver information.
- Hardware-related statistics.

### Install ethtool

```bash
sudo apt update
sudo apt install ethtool
```

### Display interface information

```bash
sudo ethtool ens5
```

### Check link status

```bash
sudo ethtool ens5 | grep "Link detected"
```

### Display driver information

```bash
sudo ethtool -i ens5
```

### Display interface statistics

```bash
sudo ethtool -S ens5
```

Important:

- Not every interface exposes all statistics.
- Virtual network interfaces may provide different information from physical NICs.
- Do not change interface speed or duplex settings on a cloud virtual interface without a documented requirement.

---

## 10. What Is sar?

`sar` stands for System Activity Reporter.

It is part of the `sysstat` package.

It can collect and report system performance statistics, including network activity.

### Install sysstat

```bash
sudo apt update
sudo apt install sysstat
```

### Monitor network interface traffic

```bash
sar -n DEV 1 5
```

Explanation:

- `-n DEV`: Display network interface statistics.
- `1`: Collect statistics every one second.
- `5`: Produce five reports.

### Monitor TCP statistics

```bash
sar -n TCP 1 5
```

### Monitor TCP error statistics

```bash
sar -n ETCP 1 5
```

### Monitor network device errors

```bash
sar -n EDEV 1 5
```

Common fields depend on the requested report.

For device traffic, you may see:
- `rxpck/s`: Received packets per second.
- `txpck/s`: Transmitted packets per second.
- `rxkB/s`: Received kilobytes per second.
- `txkB/s`: Transmitted kilobytes per second.
- `rxerr/s`: Receive errors per second.
- `txerr/s`: Transmit errors per second.

`sar` is useful for observing performance over time.

---

## 11. What Is iftop?

`iftop` is a command-line tool that shows network bandwidth usage by connection.

It helps identify which remote systems are consuming network bandwidth.

### Install iftop

```bash
sudo apt update
sudo apt install iftop
```

### Monitor network traffic

```bash
sudo iftop -i ens5
```

Replace `ens5` with the actual interface.

### Useful information

iftop can display:
- Source and destination hosts.
- Network connections.
- Data transfer rates.
- Recent traffic averages.

Press `q` to exit.

### When is iftop useful?

Suppose an application server is experiencing high network usage.

iftop can help identify which remote endpoints are transferring significant amounts of data.

Important:

- Root privileges may be required to capture traffic.
- Network traffic visibility depends on the interface and permissions.
- Use packet monitoring tools only on systems and networks you are authorized to inspect.

---

## 12. What Is nload?

`nload` is a command-line network monitoring tool.

It displays incoming and outgoing traffic rates for network interfaces.

### Install nload

```bash
sudo apt update
sudo apt install nload
```

### Monitor an interface

```bash
nload ens5
```

It displays:
- Incoming traffic.
- Outgoing traffic.
- Current transfer rate.
- Average transfer rate.
- Peak transfer rate.

Press `q` to exit.

### When is nload useful?

It is useful for quickly understanding whether an interface is transmitting or receiving large amounts of data.

Unlike iftop, nload focuses on interface-level traffic rather than individual network connections.

---

## 13. What Is vnstat?

`vnstat` is a network traffic monitoring tool that maintains traffic statistics over time.

It can report:
- Hourly traffic.
- Daily traffic.
- Monthly traffic.
- Total received traffic.
- Total transmitted traffic.

### Install vnstat

```bash
sudo apt update
sudo apt install vnstat
```

### Check service status

```bash
systemctl status vnstat
```

### Display traffic statistics

```bash
vnstat
```

### Display daily traffic

```bash
vnstat --days
```

### Display monthly traffic

```bash
vnstat --months
```

### Monitor live traffic

```bash
vnstat --live -i ens5
```

Replace `ens5` with the appropriate interface.

Important:

vnstat collects traffic statistics after it has been configured and started.

It does not automatically provide historical information from before monitoring began.

---

## 14. What Is TCP Retransmission?

TCP retransmission occurs when TCP sends data again because the sender has not received the required acknowledgement or recovery signal.

Possible causes:
- Packet loss.
- Network congestion.
- Unstable connections.
- Network path problems.
- Destination overload.

Example:

```text
Client
  |
  | TCP Data
  v
Network
  |
  X Packet Lost
  |
  v
Server
```

The sender may retransmit the missing data according to TCP's recovery mechanisms.

High retransmission activity can reduce network performance.

### Check TCP statistics

```bash
ss -s
```

### Check TCP connection details

```bash
ss -ti
```

### Check TCP extended statistics

```bash
nstat -az
```

### Check TCP statistics using sar

```bash
sar -n ETCP 1 5
```

Important:

Some retransmissions are normal.

Investigate trends and compare them with application latency, packet loss, and interface counters.

Do not assume the Linux server's network interface is the root cause. The problem may be elsewhere on the network path.

---

## 15. What Is Connection Tracking?

Connection tracking keeps information about network connections and their states.

It is commonly used by stateful firewall systems and NAT.

Linux provides connection tracking functionality through the kernel's networking stack.

### Check whether conntrack is installed

```bash
which conntrack
```

Install the utility on Ubuntu:

```bash
sudo apt update
sudo apt install conntrack
```

### Display connection tracking entries

```bash
sudo conntrack -L
```

### Display connection tracking statistics

```bash
sudo conntrack -S
```

### Count tracked connections

```bash
sudo conntrack -C
```

Important:

- Connection tracking tables have finite capacity.
- Very high connection counts can create resource pressure.
- Container networking and NAT may also use connection tracking.
- Do not flush the connection tracking table as a routine troubleshooting action.

These commands may require root privileges and may not provide identical information on every Linux system.

---

## 16. What Is tc?

`tc` stands for Traffic Control.

It is a Linux utility used to configure and inspect traffic control mechanisms.

It supports:
- Traffic shaping.
- Traffic scheduling.
- Rate limiting.
- Queue management.
- Packet classification.

### Display queueing disciplines

```bash
sudo tc qdisc show
```

### Display queue information for an interface

```bash
sudo tc -s qdisc show dev ens5
```

### Why is traffic control useful?

It can be used to:
- Limit network bandwidth.
- Control packet scheduling.
- Manage traffic classes.
- Reduce queue congestion.
- Simulate network conditions in controlled labs.

Important:

Do not add traffic-control rules to a production interface without understanding their impact.

Incorrect traffic shaping can slow down or interrupt application communication.

---

## 17. What Is iperf3?

`iperf3` is a tool used to measure network performance between two systems.

It can test:
- TCP throughput.
- UDP throughput.
- Network transfer performance.

It requires two systems:

1. iperf3 server.
2. iperf3 client.

### Install iperf3

```bash
sudo apt update
sudo apt install iperf3
```

### Start the server

On the server system:

```bash
iperf3 -s
```

By default, the server listens on TCP port 5201.

### Run the client

On another system:

```bash
iperf3 -c SERVER_IP
```

Replace `SERVER_IP` with the actual server address.

### Test reverse direction

```bash
iperf3 -c SERVER_IP -R
```

This tests data transfer in the reverse direction.

### Run a UDP test

```bash
iperf3 -c SERVER_IP -u -b 10M
```

This requests a UDP test with a target bitrate of 10 Mbps.

### Important considerations

- The server must be running.
- Network firewalls must allow the required traffic.
- Use only systems and networks you are authorized to test.
- Avoid heavy throughput tests on production systems without approval.
- iperf3 measures network performance between the tested endpoints, not necessarily the full application's performance.

---

## 18. Network Monitoring in AWS EC2

AWS provides network monitoring through Amazon CloudWatch.

For EC2 instances, commonly used network metrics include:

| Metric | Purpose |
|---|---|
| NetworkIn | Bytes received by the instance |
| NetworkOut | Bytes sent by the instance |
| NetworkPacketsIn | Packets received |
| NetworkPacketsOut | Packets transmitted |
| Network Performance | Instance network performance information, where available |

These metrics help monitor instance-level network activity.

### Example monitoring workflow

```text
EC2 Instance
     |
     v
AWS Network Interface
     |
     v
CloudWatch Metrics
     |
     v
CloudWatch Dashboard
     |
     v
CloudWatch Alarm
     |
     v
DevOps Engineer
```

### Important distinction

CloudWatch EC2 network metrics are not the same as Linux process-level network monitoring.

CloudWatch can show instance-level traffic.

Linux tools such as iftop, ss, and tcpdump can help investigate specific connections and processes.

You can also use VPC Flow Logs to investigate network traffic metadata.

---

## 19. Network Monitoring Using Prometheus and Node Exporter

Prometheus can collect Linux network metrics through Node Exporter.

### Monitoring architecture

```text
Ubuntu EC2 Instance
        |
        v
Node Exporter
        |
        v
Prometheus
        |
        v
Grafana
        |
        v
Network Dashboard
        |
        v
Alerts
```

### Useful Node Exporter metrics

| Metric | Purpose |
|---|---|
| `node_network_receive_bytes_total` | Total received bytes |
| `node_network_transmit_bytes_total` | Total transmitted bytes |
| `node_network_receive_packets_total` | Total received packets |
| `node_network_transmit_packets_total` | Total transmitted packets |
| `node_network_receive_drop_total` | Total received packets dropped |
| `node_network_transmit_drop_total` | Total transmitted packets dropped |
| `node_network_receive_errs_total` | Total receive errors |
| `node_network_transmit_errs_total` | Total transmit errors |

These are cumulative counters.

To calculate a rate, PromQL uses functions such as `rate()`.

### Example 1: Incoming Network Traffic

```promql
rate(node_network_receive_bytes_total[5m])
```

This calculates the average incoming byte rate over five minutes.

### Example 2: Outgoing Network Traffic

```promql
rate(node_network_transmit_bytes_total[5m])
```

This calculates the average outgoing byte rate over five minutes.

### Example 3: Incoming Traffic in Mbps

```promql
rate(node_network_receive_bytes_total[5m]) * 8 / 1000000
```

This converts bytes per second into megabits per second.

### Example 4: Outgoing Traffic in Mbps

```promql
rate(node_network_transmit_bytes_total[5m]) * 8 / 1000000
```

This converts outgoing bytes per second into megabits per second.

### Example 5: Receive Packet Drops Per Second

```promql
rate(node_network_receive_drop_total[5m])
```

### Example 6: Transmit Packet Drops Per Second

```promql
rate(node_network_transmit_drop_total[5m])
```

### Example 7: Receive Errors Per Second

```promql
rate(node_network_receive_errs_total[5m])
```

Important:

- Prometheus rates require sufficient samples within the selected time range.
- Filter out irrelevant interfaces such as loopback where appropriate.
- Confirm that the exporter exposes the required metrics.
- A rate of zero does not mean the network is necessarily healthy.
- Packet drops and errors need investigation in the context of the workload and interface.

---

## 20. Create a Network Monitoring Alert in Prometheus

Prometheus alerting rules can notify the operations team when selected network conditions occur.

Example: Alert when receive errors increase.

```yaml
groups:
  - name: network-alerts
    rules:
      - alert: NetworkReceiveErrors
        expr: rate(node_network_receive_errs_total[5m]) > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Network receive errors detected"
          description: "Network receive errors have continued for 5 minutes."
```

This is an illustrative alert rule.

Before using it in production:

- Filter out interfaces that should not be monitored.
- Identify normal interface behaviour.
- Review the alert sensitivity.
- Include instance and interface information.
- Configure an appropriate notification receiver.

An alert should identify an issue worth investigating, not generate unnecessary noise.

---

## 21. Practical DevOps Scenario

### Scenario: EC2 Application Server Has High Network Traffic

You manage an Ubuntu EC2 instance.

Monitoring reports unexpectedly high network traffic.

Your task is to investigate.

### Step 1: Identify the network interface

```bash
ip -br addr
```

### Step 2: Check interface counters

```bash
ip -s link show
```

Look for:
- Received packets.
- Transmitted packets.
- Dropped packets.
- Error counters.

### Step 3: Observe traffic rates

```bash
sar -n DEV 1 5
```

Identify whether traffic is incoming or outgoing.

### Step 4: Identify active network connections

```bash
sudo ss -tan
```

Display summary:

```bash
ss -s
```

### Step 5: Identify bandwidth-heavy connections

```bash
sudo iftop -i ens5
```

Replace `ens5` with your interface.

### Step 6: Identify application processes

```bash
sudo ss -tulnp
```

Also inspect active connections with process information:

```bash
sudo ss -tanp
```

### Step 7: Check packet errors and drops

```bash
ip -s link show dev ens5
```

### Step 8: Check TCP retransmissions

```bash
ss -ti
```

You can also check:

```bash
nstat -az
```

### Step 9: Check AWS monitoring

In CloudWatch, inspect:
- NetworkIn.
- NetworkOut.
- NetworkPacketsIn.
- NetworkPacketsOut.

Compare the traffic trend with the time of the reported issue.

### Step 10: Identify the cause

Possible causes:

- Unexpected application traffic.
- Large file transfers.
- Backup activity.
- High client request volume.
- Network retransmissions.
- Incorrect application behaviour.
- Container or service traffic growth.

### Step 11: Apply the appropriate fix

Depending on the investigation:

- Correct application behaviour.
- Optimize unnecessary network requests.
- Schedule large transfers appropriately.
- Investigate packet loss.
- Review server resource usage.
- Adjust application or infrastructure capacity.

### Step 12: Verify

Check again:

```bash
sar -n DEV 1 5
ip -s link show
```

Compare the new results with the original measurements.

Important:

Do not assume that high network traffic is automatically a network failure. High traffic may be normal for the application's workload.

---

## 22. Practical DevOps Scenario: Network Packet Drops

### Scenario

An application server reports intermittent connection problems.

You suspect packets may be getting dropped.

Follow these steps.

### Step 1: Check interface statistics

```bash
ip -s link show
```

### Step 2: Record RX and TX drop counters

Identify the interface and record its current counters.

### Step 3: Monitor the counters over time

```bash
watch -n 2 'ip -s link show dev ens5'
```

Replace `ens5` with the actual interface.

Press `Ctrl+C` to exit.

### Step 4: Inspect driver statistics

```bash
sudo ethtool -S ens5
```

### Step 5: Check TCP statistics

```bash
nstat -az
```

### Step 6: Check network path

```bash
mtr -r -c 10 DESTINATION_IP
```

Replace the destination with the actual remote IP.

### Step 7: Capture relevant traffic if necessary

```bash
sudo tcpdump -i ens5 -c 100 host DESTINATION_IP
```

### Step 8: Investigate possible causes

Possible causes include:

- Interface-level problems.
- Network congestion.
- Remote system problems.
- Packet filtering.
- Network path issues.
- TCP retransmissions.

Important:

A nonzero drop counter alone does not prove where the packet loss occurred.

Use multiple sources of evidence to identify the actual cause.

---

## 23. Network Monitoring Best Practices

As a DevOps engineer, follow these practices:

### 1. Monitor Network Traffic

Observe both incoming and outgoing traffic.

### 2. Monitor Packet Drops

Watch interface counters and investigate unusual increases.

### 3. Monitor Packet Errors

Check whether errors are increasing over time.

### 4. Monitor Network Latency

Use suitable probes and application-level measurements.

### 5. Monitor TCP Retransmissions

Investigate unusual retransmission trends.

### 6. Monitor Active Connections

Use `ss` to understand connection counts and states.

### 7. Monitor Bandwidth

Use interface statistics and traffic monitoring tools.

### 8. Use Cloud Monitoring

Collect instance-level network metrics using AWS CloudWatch.

### 9. Use Prometheus and Grafana

Create dashboards and alerts for Linux network statistics.

### 10. Compare Historical Trends

A single measurement may not reveal the problem. Compare current and historical traffic.

### 11. Avoid Unnecessary Packet Captures

Capture only the traffic required for troubleshooting.

### 12. Protect Monitoring Data

Network captures and connection information can contain sensitive operational details.

---

## 24. Important Commands Summary

| Command | Purpose |
|---|---|
| `ip -s link show` | Display network interface counters |
| `ip -s link show dev ens5` | Inspect a specific interface |
| `cat /proc/net/dev` | Display interface statistics |
| `sudo ethtool ens5` | Display interface link information |
| `sudo ethtool -S ens5` | Display interface driver statistics |
| `sar -n DEV 1 5` | Monitor interface traffic |
| `sar -n TCP 1 5` | Monitor TCP activity |
| `sar -n ETCP 1 5` | Monitor TCP error statistics |
| `sar -n EDEV 1 5` | Monitor network device errors |
| `sudo iftop -i ens5` | Monitor traffic by connection |
| `nload ens5` | Display interface traffic rates |
| `vnstat` | Display collected traffic statistics |
| `ss -s` | Display socket summary |
| `ss -ti` | Display TCP connection details |
| `nstat -az` | Display network statistics |
| `sudo conntrack -L` | Display tracked connections |
| `sudo tc -s qdisc show dev ens5` | Display traffic control statistics |
| `iperf3 -s` | Start an iperf3 server |
| `iperf3 -c SERVER_IP` | Test TCP throughput |
| `sudo tcpdump -i ens5 port 8080` | Capture selected network traffic |

---

## 25. Practical Exercises

### Exercise 1: Check Interface Statistics

Run:

```bash
ip -s link show
cat /proc/net/dev
```

Answer:

1. What are RX bytes?
2. What are TX bytes?
3. What are RX drops?
4. What are TX errors?
5. Why should you compare counters over time?

### Exercise 2: Monitor Network Traffic

Install sysstat if required:

```bash
sudo apt update
sudo apt install sysstat
```

Run:

```bash
sar -n DEV 1 5
```

Answer:

1. Which interface has traffic?
2. What is the received traffic rate?
3. What is the transmitted traffic rate?
4. What do `rxerr/s` and `txerr/s` mean?

### Exercise 3: Explore iftop and nload

Install:

```bash
sudo apt install iftop nload
```

Run:

```bash
sudo iftop -i INTERFACE
```

And:

```bash
nload INTERFACE
```

Replace `INTERFACE` with your actual interface name.

Answer:

1. What information does iftop display?
2. What information does nload display?
3. Which tool helps identify bandwidth-heavy connections?

### Exercise 4: Check TCP Statistics

Run:

```bash
ss -s
ss -ti
nstat -az
```

Answer:

1. What does `ss -s` display?
2. What does `ss -ti` display?
3. What is TCP retransmission?
4. Why can retransmissions affect performance?

### Exercise 5: Understand Network Throughput

Install iperf3:

```bash
sudo apt update
sudo apt install iperf3
```

Read its manual:

```bash
man iperf3
```

Understand:

1. What is an iperf3 server?
2. What is an iperf3 client?
3. What does TCP throughput represent?
4. Why should network performance testing be controlled?

Do not run heavy throughput tests against production systems without approval.

### Exercise 6: Understand Prometheus Network Metrics

Study these metrics:

```text
node_network_receive_bytes_total
node_network_transmit_bytes_total
node_network_receive_drop_total
node_network_transmit_drop_total
node_network_receive_errs_total
node_network_transmit_errs_total
```

Answer:

1. Which metric measures incoming bytes?
2. Which metric measures outgoing bytes?
3. Which metrics track dropped packets?
4. Why do we use `rate()` with cumulative counters?

---

## 26. Interview Questions and Answers

### Q1. What is network monitoring?

Network monitoring is the process of observing network traffic, connections, and performance to identify problems.

### Q2. What is bandwidth?

Bandwidth is the maximum data-transfer capacity of a network connection.

### Q3. What is throughput?

Throughput is the actual amount of data transferred per unit of time.

### Q4. What is network latency?

Network latency is the delay experienced when data travels between endpoints.

### Q5. What is packet loss?

Packet loss occurs when transmitted packets fail to reach their intended destination.

### Q6. What is network jitter?

Jitter is the variation in packet delay over time.

### Q7. How do you check Linux network interface statistics?

```bash
ip -s link show
```

### Q8. What is ethtool?

`ethtool` is a Linux utility used to inspect and manage Ethernet interface settings and statistics.

### Q9. What is sar?

`sar` is a system activity reporting tool used to collect and display performance statistics.

### Q10. What is iftop?

`iftop` displays network bandwidth usage by connection.

### Q11. What is nload?

`nload` displays incoming and outgoing network traffic rates for an interface.

### Q12. What is vnstat?

`vnstat` collects and reports network traffic statistics over time.

### Q13. What is TCP retransmission?

TCP retransmission occurs when data is sent again because the sender has not received the required acknowledgement or recovery signal.

### Q14. What is iperf3?

iperf3 is a tool used to measure network performance and throughput between two systems.

### Q15. What is tcpdump?

`tcpdump` captures and displays network packets for troubleshooting.

### Q16. What is connection tracking?

Connection tracking maintains information about network connections and their states.

### Q17. What is traffic shaping?

Traffic shaping controls the rate and scheduling of network traffic.

### Q18. How do you monitor Linux network traffic using Prometheus?

Use Node Exporter to expose network metrics, Prometheus to collect them, and Grafana to visualize them.

### Q19. What is the difference between CloudWatch and Node Exporter?

CloudWatch provides AWS infrastructure monitoring, including EC2 instance-level network metrics.

Node Exporter exposes Linux operating system metrics, including network interface statistics.

### Q20. How do you troubleshoot high network usage?

Check interface counters, measure traffic rates, inspect active connections, identify bandwidth-heavy endpoints, examine application activity, and compare CloudWatch or Prometheus metrics.

---

## 27. Key Takeaways

- Network monitoring helps identify connectivity and performance issues.
- Bandwidth represents network capacity.
- Throughput represents actual data transfer.
- Latency measures network delay.
- Packet loss occurs when packets fail to reach their destination.
- Jitter measures variations in packet delay.
- `ip -s link` displays interface counters.
- `ethtool` provides interface and driver statistics.
- `sar` monitors network activity over time.
- `iftop` helps identify bandwidth-heavy connections.
- `nload` displays incoming and outgoing traffic rates.
- `vnstat` tracks traffic statistics over time.
- `ss` and `nstat` help inspect connection and TCP statistics.
- TCP retransmissions can affect application performance.
- `iperf3` measures network throughput.
- `tcpdump` helps investigate packet-level problems.
- AWS CloudWatch monitors EC2-level network activity.
- Node Exporter and Prometheus collect Linux network metrics.
- Grafana visualizes network performance.
- Always compare monitoring data over time before deciding on the root cause.

**Next Topic:** Linux Network Security and Hardening.
