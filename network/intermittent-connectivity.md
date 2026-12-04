# 🐌 Slow Network Troubleshooting

## Overview

Use this runbook when a Windows computer has network connectivity but network-dependent activity is unusually slow.

Common symptoms include:

- Websites load slowly
- Downloads or uploads take too long
- Video or audio calls freeze
- Network shares respond slowly
- Cloud applications take a long time to load
- VPN resources perform poorly
- Remote Desktop is delayed
- Wi-Fi performance is inconsistent
- File transfers are slower than expected
- Applications time out even though the network remains connected

The objective is to determine whether the problem is caused by:

- High latency
- Packet loss
- Low throughput
- Weak Wi-Fi signal
- Wireless interference
- Network congestion
- VPN overhead
- DNS delay
- Network adapter or driver
- Dock, cable, or Ethernet-port problems
- Server or application performance
- Internet service or network infrastructure
- Local computer resource pressure

> **Troubleshooting principle:** “Slow network” is a symptom, not a diagnosis. Identify whether the problem involves latency, packet loss, throughput, name resolution, or a specific service.

---

# 1. Confirm What Is Slow

Ask the user:

- What specifically is slow?
- Are websites, downloads, file shares, calls, or applications affected?
- Is everything slow or only one resource?
- When did the issue begin?
- Is the issue constant or intermittent?
- Does it occur on Wi-Fi, Ethernet, VPN, or all connections?
- Does it occur in one physical location?
- Are other users affected?
- Does the computer itself also feel slow?
- Is the problem worse at a particular time?
- Does restarting temporarily improve performance?

Record:

```text
Computer:
User:
Location:
Connection type:
Affected resource:
Issue started:
Constant/intermittent:
VPN connected:
Other users affected:
Specific time pattern:
```

---

# 2. Define the Performance Problem

Network performance is commonly evaluated using:

```text
Latency
Packet loss
Throughput
Jitter
```

## Latency

Latency is the time required for network traffic to travel between endpoints.

It is commonly measured in:

```text
Milliseconds
ms
```

Higher latency produces noticeable delay.

---

## Packet Loss

Packet loss occurs when network packets fail to reach their destination.

It can cause:

- Choppy calls
- Frozen video
- Slow file transfers
- Retransmissions
- Remote-session delays
- Application timeouts

---

## Throughput

Throughput is the amount of data successfully transferred over time.

It may be measured in:

```text
Mbps
Gbps
MB/s
```

Remember:

```text
8 bits = 1 byte
```

A connection transferring at:

```text
80 Mbps
```

has a theoretical maximum of roughly:

```text
10 MB/s
```

before protocol and environmental overhead.

---

## Jitter

Jitter is variation in packet delay.

A connection may have acceptable average latency but still perform poorly for voice and video if latency varies significantly.

---

# 3. Determine the Scope

Identify whether the issue affects:

```text
One application
One destination
One user
One computer
One connection type
One location
Multiple users
Entire network
```

Examples:

```text
One website is slow
Other websites are normal
```

Focus on:

```text
Website/service
DNS result
Application
Destination path
```

Compared with:

```text
All internet services are slow
Multiple users are affected
```

Focus on:

```text
Internet circuit
Network congestion
Firewall/proxy
Access point
Network infrastructure
```

---

# 4. Separate Computer Slowness from Network Slowness

Before changing network settings, check whether the computer itself is under resource pressure.

Open:

```text
Task Manager
```

Review:

```text
CPU
Memory
Disk
Network
```

If local applications, File Explorer, and Windows settings are also slow, follow:

```text
windows/slow-computer.md
```

A computer with:

```text
100% disk utilization
90% memory usage
High CPU usage
```

may make network applications appear slow even when the network is functioning normally.

---

# 5. Record the Network Configuration

Run:

```powershell
ipconfig /all
```

Record for the active adapter:

```text
IPv4 address:
Subnet mask:
Default gateway:
DHCP server:
DNS servers:
Lease:
```

Check for:

- `169.254.x.x` address
- Missing gateway
- Unexpected DNS servers
- Wrong subnet
- Multiple default gateways
- Unexpected VPN or virtual adapters

If the device lacks valid addressing, follow:

```text
networking/dhcp-ip-address.md
```

---

# 6. Check the Active Adapter

Run:

```powershell
Get-NetAdapter |
    Select-Object `
        Name,
        InterfaceDescription,
        Status,
        LinkSpeed,
        MacAddress
```

Record:

```text
Adapter:
Status:
Reported link speed:
```

Example:

```text
Adapter:    Ethernet
Status:     Up
LinkSpeed:  1 Gbps
```

A reported link speed is not the same as actual application throughput.

However, an Ethernet adapter unexpectedly negotiating at:

```text
100 Mbps
```

instead of:

```text
1 Gbps
```

can indicate:

- Cable problem
- Port limitation
- Dock limitation
- Adapter configuration
- Failed cable pair
- Switch negotiation issue

---

# 7. Check Wi-Fi Details

For wireless connections:

```powershell
netsh wlan show interfaces
```

Record:

```text
SSID:
BSSID:
Signal:
Radio type:
Channel:
Receive rate:
Transmit rate:
```

Example:

```text
SSID:          Corporate-WiFi
Signal:        48%
Radio type:    802.11ax
Channel:       44
Receive rate:  216 Mbps
Transmit rate: 144 Mbps
```

Weak or fluctuating signal can reduce throughput and increase retransmissions.

If the problem is primarily wireless, follow:

```text
networking/wifi-connectivity.md
```

---

# 8. Test the Default Gateway

The default gateway is usually the first routed network device the computer reaches.

Identify it:

```powershell
Get-NetIPConfiguration
```

Test it:

```text
ping <default-gateway> -n 20
```

Example:

```text
ping 10.20.30.1 -n 20
```

Review:

```text
Minimum latency
Maximum latency
Average latency
Packet loss
```

Example:

```text
Packets: Sent = 20, Received = 20, Lost = 0

Minimum = 1ms
Maximum = 4ms
Average = 2ms
```

High latency or packet loss to the local gateway suggests investigating:

- Wi-Fi signal
- Ethernet cable
- Dock
- Switch port
- Access point
- Local network congestion

---

# 9. Test a Remote Destination

Test a known reachable destination:

```text
ping <destination> -n 20
```

Example:

```text
ping server01.contoso.com -n 20
```

Comparison:

```text
Gateway:
2 ms, 0% loss

Remote server:
95 ms, 4% loss
```

This suggests the problem begins beyond the local connection.

Compared with:

```text
Gateway:
80 ms, 10% loss
```

which points much more strongly toward:

```text
Wi-Fi
Cable
Dock
Access point
Local LAN
```

Some destinations block ping, so combine this with other tests.

---

# 10. Compare Latency at Multiple Points

Use several test points:

```text
1. Loopback
2. Local IP
3. Default gateway
4. Internal server
5. External destination
```

Example:

```text
127.0.0.1          <1 ms
Local gateway       2 ms
Internal server     8 ms
External service   35 ms
```

This establishes a baseline.

A sudden increase at a particular point can help identify where the delay begins.

---

# 11. Run a Continuous Ping

For an intermittent problem:

```text
ping <destination> -t
```

Stop using:

```text
Ctrl + C
```

The summary shows:

```text
Packets sent
Packets received
Packets lost
Minimum latency
Maximum latency
Average latency
```

Record the exact time when the user notices slowness and compare it with the ping results.

Do not leave continuous pings running indefinitely.

---

# 12. Use PathPing

Run:

```text
pathping <destination>
```

Example:

```text
pathping server01.contoso.com
```

`pathping` combines route discovery with packet-loss measurements.

It may take several minutes to complete.

Review:

- Hops
- Latency
- Packet-loss values
- Where loss begins

Be careful interpreting intermediate-hop loss.

Some routers deprioritize or block diagnostic ICMP responses while continuing to forward normal traffic.

A hop showing loss is more meaningful when the loss continues through later hops and the final destination.

---

# 13. Use Tracert

Run:

```text
tracert <destination>
```

Example:

```text
tracert server01.contoso.com
```

This shows the sequence of network hops toward the destination.

Use it to identify:

- Routing path
- Where delay increases
- Unexpected route
- VPN path
- Failed hop
- Internet-versus-internal routing

An asterisk does not automatically mean the route is broken.

Some network devices do not reply to traceroute probes.

---

# 14. Test the Required Port

Ping does not test the application's actual service.

Use:

```powershell
Test-NetConnection <hostname> -Port <port>
```

Examples:

### HTTPS

```powershell
Test-NetConnection app.contoso.com -Port 443
```

### SMB

```powershell
Test-NetConnection fileserver.contoso.com -Port 445
```

### Remote Desktop

```powershell
Test-NetConnection remotehost.contoso.com -Port 3389
```

Record:

```text
Remote address:
Source address:
TCP test succeeded:
```

If the port test succeeds but the application remains slow, investigate application or server performance.

---

# 15. Check DNS Resolution Time

A slow DNS response can make applications appear slow before the connection begins.

Test:

```powershell
Measure-Command {
    Resolve-DnsName microsoft.com
}
```

For the affected resource:

```powershell
Measure-Command {
    Resolve-DnsName app.contoso.com
}
```

Record:

```text
Hostname:
Resolved address:
Lookup duration:
DNS server:
```

Compare another hostname.

If DNS is slow or failing, follow:

```text
networking/dns-issues.md
```

Do not confuse:

```text
Slow name resolution
```

with:

```text
Slow data transfer after connection
```

---

# 16. Test a File Transfer

When investigating file-share performance, use a representative test file and approved destination.

Record:

```text
File size:
Source:
Destination:
Transfer time:
Approximate transfer rate:
```

Example:

```text
File size:
1 GB

Transfer time:
100 seconds

Approximate rate:
10 MB/s
```

Do not use sensitive data as a test file.

Compare:

```text
Local disk to local disk
Local disk to network share
Network share to local disk
```

This helps separate disk performance from network performance.

---

# 17. Understand Mbps vs MB/s

Network links are commonly advertised in:

```text
Megabits per second
Mbps
```

File copying tools may report:

```text
Megabytes per second
MB/s
```

Approximate conversion:

```text
Mbps ÷ 8 = MB/s
```

Examples:

| Network rate | Approximate theoretical file-transfer rate |
|---|---:|
| 100 Mbps | 12.5 MB/s |
| 500 Mbps | 62.5 MB/s |
| 1 Gbps | 125 MB/s |

Actual throughput will normally be lower because of:

- Protocol overhead
- Wireless conditions
- Storage speed
- Encryption
- Server load
- Network congestion
- VPN overhead

---

# 18. Check Current Network Utilization

Open:

```text
Task Manager
→ Performance
→ Wi-Fi or Ethernet
```

Then:

```text
Task Manager
→ Processes
→ Network
```

Look for processes consuming bandwidth.

PowerShell:

```powershell
Get-NetAdapterStatistics |
    Select-Object `
        Name,
        ReceivedBytes,
        SentBytes,
        ReceivedDiscardedPackets,
        OutboundDiscardedPackets,
        ReceivedPacketErrors,
        OutboundPacketErrors
```

Increasing errors or discarded packets may support investigation of:

- Adapter
- Driver
- Cable
- Dock
- Switch port
- Wireless quality

One static snapshot is less useful than comparing values over time.

---

# 19. Check Background Transfers

Possible bandwidth consumers include:

- OneDrive synchronization
- Windows Update
- Software deployment
- Cloud backup
- Antivirus updates
- Large downloads
- Teams or video calls
- Large file-copy operations

Check Task Manager's **Network** column.

Do not stop:

- Endpoint protection
- Device management
- Approved software deployment
- Corporate backup

without authorization.

Instead determine whether expected background activity explains the slowdown.

---

# 20. Compare Wi-Fi and Ethernet

Where possible, test the same workload using both connections.

```text
Wi-Fi slow
Ethernet normal
```

Focus on:

- Signal
- Interference
- Access point
- Wireless band
- Wireless driver
- Roaming

Compared with:

```text
Wi-Fi slow
Ethernet slow
```

Focus on:

- Computer
- VPN
- DNS
- Server
- Internet circuit
- Firewall/proxy
- Wider network

Use the same destination and test method for a meaningful comparison.

---

# 21. Check Ethernet Negotiation

Run:

```powershell
Get-NetAdapter |
    Select-Object Name, Status, LinkSpeed
```

If the expected link is:

```text
1 Gbps
```

but Windows reports:

```text
100 Mbps
```

test:

1. Known-good cable
2. Another approved port
3. Direct connection without dock
4. Another dock
5. Adapter driver

Do not manually force speed and duplex unless required by an approved network procedure.

Auto-negotiation is typically preferred on modern Ethernet networks.

---

# 22. Check the Dock

For a laptop connected through a dock:

```text
Laptop
  ↓
USB-C / Thunderbolt
  ↓
Dock
  ↓
Ethernet
```

Compare:

```text
Dock Ethernet
Wi-Fi
Direct USB Ethernet adapter
Another dock
```

If only dock Ethernet is slow, investigate:

- Dock firmware
- Dock driver
- Dock power
- USB-C/Thunderbolt link
- Ethernet cable
- Dock hardware

Follow:

```text
windows/external-monitor-dock.md
```

when multiple dock functions are also failing.

---

# 23. Test Without VPN

If organizational policy permits, compare performance:

```text
VPN disconnected
```

and:

```text
VPN connected
```

Use the same destination and activity.

VPN can add:

- Encryption overhead
- Additional routing distance
- Inspection
- Split-tunnel or full-tunnel behavior
- Concentrator load
- Different DNS path

If performance becomes poor only on VPN, follow:

```text
networking/vpn-issues.md
```

Do not classify every VPN slowdown as a local Wi-Fi problem.

---

# 24. Check the Route

Run:

```powershell
tracert <destination>
```

Also inspect Windows routes:

```powershell
Get-NetRoute -AddressFamily IPv4 |
    Sort-Object DestinationPrefix, RouteMetric |
    Select-Object `
        DestinationPrefix,
        NextHop,
        InterfaceAlias,
        RouteMetric
```

Check the default route:

```powershell
Get-NetRoute -DestinationPrefix '0.0.0.0/0' |
    Sort-Object RouteMetric |
    Select-Object `
        InterfaceAlias,
        NextHop,
        RouteMetric
```

Unexpected routes can be introduced by:

- VPN
- Virtualization
- Multiple active adapters
- Static routes
- Network-management software

Do not delete routes without understanding why they exist.

---

# 25. Check Proxy Configuration

Run:

```powershell
netsh winhttp show proxy
```

Also review:

```text
Settings
→ Network & internet
→ Proxy
```

A proxy or security inspection service can affect web traffic while other network traffic remains normal.

If only websites are slow but file shares and internal services are normal, investigate:

- Browser
- Proxy
- Web filter
- Security inspection
- DNS
- Destination website

Do not remove an organization-managed proxy configuration without authorization.

---

# 26. Check the Network Driver

Open:

```text
Device Manager
→ Network adapters
→ Adapter
→ Properties
→ Driver
```

Record:

```text
Adapter:
Driver provider:
Driver version:
Driver date:
```

PowerShell:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
    Where-Object {
        $_.DeviceClass -eq 'NET'
    } |
    Select-Object `
        DeviceName,
        DriverProviderName,
        DriverVersion,
        DriverDate
```

If performance degraded immediately after a driver update, consider an approved rollback.

Follow:

```text
windows/device-driver-issues.md
```

---

# 27. Check Network Adapter Power Management

If performance becomes poor after sleep or on battery:

```text
Device Manager
→ Network adapters
→ Adapter
→ Properties
→ Power Management
```

Depending on the device, you may see:

```text
Allow the computer to turn off this device to save power
```

Also review:

```text
Settings
→ System
→ Power & battery
```

Do not change organization-managed power settings without authorization.

Update approved BIOS, firmware, and adapter drivers when evidence supports doing so.

---

# 28. Check Wi-Fi Band and Channel

Use:

```powershell
netsh wlan show interfaces
```

and:

```powershell
netsh wlan show networks mode=bssid
```

Record:

```text
Radio type:
Channel:
Signal:
BSSID:
```

General characteristics:

```text
2.4 GHz
Longer range but often more congested

5 GHz
Higher potential throughput and more channels, but shorter range

6 GHz
Additional spectrum on supported hardware, with shorter practical range
```

Do not assume one band is always better.

The best result depends on:

- Distance
- Walls
- Client capability
- Access-point placement
- Channel use
- Interference

---

# 29. Investigate Wireless Congestion

Possible indicators include:

- Performance worsens during busy periods
- Many nearby access points use overlapping channels
- Signal is strong but throughput is poor
- Multiple users in one area report slowness
- Performance improves when moving locations

Collect:

```text
Location
SSID
BSSID
Channel
Signal
Time
Affected users
```

Escalate infrastructure changes to the wireless/network team.

Do not reconfigure corporate access points from the workstation.

---

# 30. Check for Packet Errors

Run:

```powershell
Get-NetAdapterStatistics
```

Record an initial snapshot.

Reproduce the slow behavior.

Run the command again.

Compare:

```text
ReceivedPacketErrors
OutboundPacketErrors
ReceivedDiscardedPackets
OutboundDiscardedPackets
```

Increasing errors may point toward:

- Physical link
- Adapter
- Driver
- Dock
- Switch port
- Wireless interference

Counters should be interpreted alongside actual symptoms and comparison testing.

---

# 31. Check Server or Destination Performance

If only one destination is slow, the network may not be the root cause.

Example:

```text
Internet browsing:
Normal

Teams:
Normal

Specific file server:
Slow
```

Investigate:

- Server resource usage
- Storage performance
- Application service
- Server network interface
- Destination-side logs
- Authentication delays
- File locks
- Backup or maintenance activity

A successful network test does not prove the destination application is healthy.

---

# 32. Check Time Patterns

Ask whether the issue occurs:

```text
Every morning
During lunch
At end of day
During backups
During software deployments
During video meetings
Only after sleep
Only while docked
```

A repeatable time pattern can reveal:

- Scheduled backup
- Synchronization
- Windows Update
- Security scan
- Network congestion
- Maintenance job
- ISP utilization
- Server workload

Record exact times rather than “sometimes slow.”

---

# 33. Avoid Uncontrolled Internet Speed Tests

Public internet speed-test websites may be inappropriate on managed computers and do not necessarily measure internal network performance.

A speed test can be affected by:

- Selected test server
- Internet circuit
- Browser
- VPN
- Proxy
- Wi-Fi
- Local computer
- Security inspection

Use organization-approved testing tools and destinations.

Do not treat one public speed-test result as proof of the root cause.

---

# 34. Use iPerf3 When Approved

For controlled throughput testing, network teams may use:

```text
iPerf3
```

This requires:

```text
iPerf3 client
iPerf3 server
Approved test endpoint
```

Example client command:

```text
iperf3 -c <server-address>
```

Reverse-direction test:

```text
iperf3 -c <server-address> -R
```

An approved internal `iPerf3` test is generally more useful than a public internet test when investigating LAN or VPN throughput.

Do not install or run unapproved testing software on a corporate device.

---

# 35. Consider MTU Problems

MTU means:

```text
Maximum Transmission Unit
```

MTU problems can affect:

- VPN
- Encapsulated traffic
- Large transfers
- Applications that send larger packets
- Connections where small tests work but larger transfers fail

Advanced testing may use:

```text
ping <destination> -f -l <size>
```

Example:

```text
ping server01.contoso.com -f -l 1472
```

If fragmentation is required, reduce the payload size gradually.

Remember that the ping payload excludes some protocol overhead.

Do not change the interface MTU without evidence and an approved network configuration.

---

# 36. Reset the Network Stack Only When Justified

After collecting baseline evidence, advanced client-side repair may include:

```powershell
netsh winsock reset
```

```powershell
netsh int ip reset
```

Restart Windows afterward.

These commands may help repair Windows networking configuration.

They do not fix:

- Weak Wi-Fi
- Bad Ethernet cable
- Network congestion
- Overloaded server
- Access-point coverage
- Internet-provider outage
- Failed dock

Do not use network-stack reset as the first troubleshooting step.

---

# 37. Build the Root-Cause Evidence

### Example: Wi-Fi signal problem

```text
Gateway latency near access point:
2 ms, 0% loss

Gateway latency in affected room:
70 ms average, 8% loss

Signal in affected room:
32%

Multiple devices affected:
Yes
```

Likely direction:

```text
Wireless coverage or interference
```

---

### Example: Ethernet-cable problem

```text
Expected link:
1 Gbps

Actual link:
100 Mbps

Known-good cable:
Link returned to 1 Gbps

File-transfer speed:
Returned to expected range
```

Root cause:

```text
Defective or unsuitable Ethernet cable
```

---

### Example: VPN performance problem

```text
Without VPN:
Normal performance

With VPN:
High latency and low throughput

Gateway latency:
Normal

VPN destination path:
High delay

Multiple VPN users affected:
Yes
```

Likely direction:

```text
VPN concentrator, routing, inspection, or internet path
```

---

### Example: Server problem

```text
Internet:
Normal

Other internal servers:
Normal

One file server:
Slow

Other users:
Same server slow

Network path:
No packet loss
```

Likely direction:

```text
File server, storage, or application performance
```

---

# 38. Apply the Appropriate Resolution

Possible resolutions include:

### Weak Wi-Fi signal

```text
Move closer to access point or escalate coverage issue.
```

### Wireless congestion

```text
Escalate with location, BSSID, channel, time, and affected users.
```

### Cable or port issue

```text
Replace cable or test another approved port.
```

### Dock issue

```text
Power-cycle, update approved firmware, or replace dock.
```

### Driver issue

```text
Update, reinstall, or roll back the approved adapter driver.
```

### Background bandwidth use

```text
Allow legitimate transfer to complete or reschedule according to policy.
```

### DNS delay

```text
Follow the DNS troubleshooting runbook.
```

### VPN-specific problem

```text
Follow the VPN troubleshooting runbook.
```

### Destination server problem

```text
Escalate to the server/application owner with network evidence.
```

### Infrastructure congestion

```text
Escalate to networking with scope, timestamps, path, loss, and latency.
```

---

# 39. Verify the Resolution

Repeat the original test using the same:

```text
Computer
Location
Connection
Destination
File size
VPN state
Application
```

Compare before and after results.

Example:

```text
Before:
Gateway latency: 45 ms average
Packet loss: 6%
File transfer: 4 MB/s

After:
Gateway latency: 2 ms average
Packet loss: 0%
File transfer: 42 MB/s
```

Also confirm:

1. User's original application performs normally.
2. Multiple test attempts are consistent.
3. No new adapter errors occur.
4. Wi-Fi remains stable when applicable.
5. Sleep/wake works when relevant.
6. User confirms normal performance.

---

# Escalation Criteria

Escalate when:

- Multiple users experience slow performance.
- Packet loss begins within network infrastructure.
- One VLAN, location, or access point is affected.
- Internet circuit congestion is suspected.
- DHCP, DNS, firewall, proxy, or VPN infrastructure is involved.
- Access-point coverage or interference requires investigation.
- A server or business application is consistently slow.
- Adapter errors continue after driver and hardware isolation.
- Managed switch, router, wireless controller, or firewall access is required.
- The problem requires packet capture or infrastructure monitoring.
- A network circuit or service provider must be engaged.

Include:

```text
Location:
Connection type:
SSID/BSSID:
Adapter:
Link speed:
Signal:
IP address:
Gateway:
DNS:
VPN state:
Affected destination:
Latency:
Packet loss:
Route:
Port test:
Transfer result:
Other-user result:
Time pattern:
```

---

# Ticket Documentation Template

```text
Issue:
User reported slow network performance when [activity].

Computer:
User:
Location:
Connection:
VPN:

Scope:
One application/all applications:
One destination/all destinations:
One user/multiple users:
One location/multiple locations:

Adapter:
Name:
Driver:
Link speed:

Wi-Fi, if applicable:
SSID:
BSSID:
Signal:
Channel:
Radio type:

IP configuration:
IPv4:
Gateway:
DNS:

Performance testing:

Gateway latency:
[Minimum / Maximum / Average / Loss]

Remote latency:
[Minimum / Maximum / Average / Loss]

PathPing:
[Result]

Traceroute:
[Result]

Required port:
[Result]

File-transfer test:
[Size / Time / Rate]

Wi-Fi vs Ethernet:
[Result]

VPN connected vs disconnected:
[Result]

Other-user/device test:
[Result]

Troubleshooting performed:
-
-
-

Root cause:
[Confirmed cause or evidence-based conclusion.]

Resolution:
[Action performed.]

Verification:
Repeated the original activity using the same connection and destination.
Latency, packet loss, and transfer performance returned to expected levels,
and the user confirmed normal operation.

Escalation:
[If applicable.]
```

---

# Quick Troubleshooting Checklist

- [ ] Defined what “slow” means
- [ ] Determined affected application or destination
- [ ] Determined one-user vs multiple-user scope
- [ ] Checked local computer performance
- [ ] Recorded IP configuration
- [ ] Checked active adapter and link speed
- [ ] Recorded Wi-Fi details when applicable
- [ ] Tested default gateway latency
- [ ] Tested remote latency
- [ ] Checked packet loss
- [ ] Used continuous ping when appropriate
- [ ] Used `pathping` when appropriate
- [ ] Used `tracert` when appropriate
- [ ] Tested required service port
- [ ] Checked DNS response
- [ ] Performed controlled transfer test when appropriate
- [ ] Converted Mbps and MB/s correctly
- [ ] Checked current bandwidth usage
- [ ] Checked background transfers
- [ ] Compared Wi-Fi and Ethernet
- [ ] Checked Ethernet link negotiation
- [ ] Bypassed dock when appropriate
- [ ] Compared VPN connected/disconnected when permitted
- [ ] Checked routes
- [ ] Checked proxy
- [ ] Recorded network-driver information
- [ ] Checked adapter statistics
- [ ] Considered wireless band, channel, and congestion
- [ ] Considered server/application performance
- [ ] Identified time patterns
- [ ] Used approved throughput testing when necessary
- [ ] Used network reset only as later-stage remediation
- [ ] Repeated the original test after remediation
- [ ] Documented before-and-after evidence
