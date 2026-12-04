# 📡 DHCP & IP Address Troubleshooting

## Overview

Use this runbook when a Windows computer cannot obtain a valid IP address, receives an unexpected IP configuration, shows limited connectivity, or cannot communicate with the local network because of an addressing problem.

Common symptoms include:

- Computer receives a `169.254.x.x` address
- No default gateway is assigned
- DHCP lease cannot be renewed
- User connects to Wi-Fi but has no network access
- Ethernet connects but receives an incorrect address
- Device receives an address from the wrong subnet
- IP address conflict occurs
- Network works after reconnecting but repeatedly fails
- VPN or virtual adapters interfere with addressing

The objective is to determine whether the problem is caused by:

- DHCP failure
- Network adapter
- Wi-Fi or Ethernet connection
- DHCP scope exhaustion
- Incorrect VLAN
- Incorrect static IP configuration
- Duplicate IP address
- Stale DHCP lease
- Dock or physical connection
- DHCP server or relay
- Network infrastructure

> **Troubleshooting principle:** Before troubleshooting DNS or applications, confirm that the device has a valid IP address, subnet mask, default gateway, and expected network configuration.

---

# 1. Confirm the Problem

Ask:

- Is the computer using Wi-Fi or Ethernet?
- Does Windows show connected or disconnected?
- When did the issue begin?
- Has the computer worked on this network before?
- Are other users affected?
- Does another network work?
- Was the computer recently moved to another location?
- Is the computer connected through a dock?
- Is VPN connected?
- Was the network adapter recently changed or updated?

Record:

```text
Computer:
User:
Connection type:
Location:
Issue started:
Other users affected:
Dock connected:
VPN connected:
```

---

# 2. Understand DHCP

DHCP stands for:

```text
Dynamic Host Configuration Protocol
```

It automatically provides network configuration to clients.

A DHCP client commonly receives:

```text
IP address
Subnet mask/prefix
Default gateway
DNS servers
DNS suffix
Lease duration
```

Without valid addressing information, the computer may be physically connected to the network but unable to communicate normally.

---

# 3. Understand the DORA Process

The basic DHCP process is commonly remembered as:

```text
DORA
```

which stands for:

```text
Discover
Offer
Request
Acknowledge
```

Conceptually:

```text
Client
   |
   | DHCP DISCOVER
   ↓
Network
   |
   | DHCP OFFER
   ↓
Client
   |
   | DHCP REQUEST
   ↓
DHCP Server
   |
   | DHCP ACK
   ↓
Client receives lease
```

### Discover

The client asks:

```text
Is there a DHCP server available?
```

### Offer

A DHCP server offers:

```text
IP address
Subnet information
Lease
Other DHCP options
```

### Request

The client requests the offered address.

### Acknowledge

The DHCP server approves the lease.

If this process fails, the Windows client may be unable to obtain normal network configuration.

---

# 4. Check the Current IP Configuration

Run:

```powershell
ipconfig /all
```

Locate the active network adapter.

Record:

```text
Adapter:
IPv4 Address:
Subnet Mask:
Default Gateway:
DHCP Enabled:
DHCP Server:
DNS Servers:
Lease Obtained:
Lease Expires:
```

Example of a normal configuration:

```text
IPv4 Address:       10.20.30.45
Subnet Mask:        255.255.255.0
Default Gateway:    10.20.30.1
DHCP Enabled:       Yes
DHCP Server:        10.20.1.20
DNS Servers:        10.20.1.10
                    10.20.1.11
```

---

# 5. Recognize an APIPA Address

A common sign of DHCP failure is:

```text
169.254.x.x
```

This is an:

```text
APIPA
Automatic Private IP Addressing
```

address.

Windows may assign itself an address in:

```text
169.254.0.0/16
```

when it cannot obtain normal IPv4 configuration through DHCP.

Example:

```text
IPv4 Address:
169.254.87.24

Subnet Mask:
255.255.0.0

Default Gateway:
<blank>
```

This strongly suggests investigating:

```text
DHCP
Physical/network connection
Wi-Fi
Ethernet
VLAN
Switch port
Dock
Adapter
```

Do not start with:

```powershell
ipconfig /flushdns
```

for a `169.254.x.x` problem.

DNS is not the primary problem if the device does not have valid IP configuration.

---

# 6. Check the Network Adapter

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

Look for the active adapter.

Example:

```text
Name      Status   LinkSpeed
----      ------   ---------
Wi-Fi     Up       866 Mbps
Ethernet  Down     0 bps
```

If the intended adapter reports:

```text
Disconnected
Disabled
Not Present
```

investigate the adapter before troubleshooting DHCP.

---

# 7. Check Detailed IP Configuration

Run:

```powershell
Get-NetIPConfiguration
```

This provides a useful summary of:

```text
Interface
IP address
Default gateway
DNS servers
```

You can also display IPv4 addresses:

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object `
        InterfaceAlias,
        IPAddress,
        PrefixLength,
        AddressState
```

Look for:

```text
169.254.x.x
Unexpected subnet
Duplicate/tentative address
Multiple active adapters
```

---

# 8. Confirm DHCP Is Enabled

Run:

```powershell
Get-NetIPInterface -AddressFamily IPv4 |
    Select-Object `
        InterfaceAlias,
        Dhcp,
        ConnectionState
```

For a normally DHCP-managed workstation, the active adapter may show:

```text
Dhcp:
Enabled
```

If the adapter unexpectedly uses static configuration, investigate before changing anything.

Some servers, network devices, specialized workstations, or lab systems are intentionally configured with static addresses.

Do not automatically enable DHCP on a device without understanding its intended configuration.

---

# 9. Check for Static IP Configuration

Run:

```powershell
ipconfig /all
```

Look at:

```text
DHCP Enabled
```

If:

```text
DHCP Enabled: No
```

the adapter may be statically configured.

You can also inspect:

```text
Settings
→ Network & internet
→ Wi-Fi or Ethernet
→ Hardware properties
→ IP assignment
```

Determine whether the static address is intentional.

Incorrect static configuration can produce:

```text
Wrong subnet
Wrong gateway
Wrong DNS
IP conflicts
No internet
No internal access
```

---

# 10. Check the Expected Subnet

Compare the affected computer with a known-good computer on the same network.

Example:

```text
Working computer:

10.20.30.52
255.255.255.0
Gateway: 10.20.30.1
```

Affected computer:

```text
10.80.15.25
255.255.255.0
Gateway: 10.80.15.1
```

If both computers are supposed to be on the same network, investigate:

```text
VLAN
Wi-Fi SSID
Switch port
DHCP scope
Dock/network connection
```

Do not manually assign the working computer's subnet configuration to the affected device as a workaround.

---

# 11. Test the Default Gateway

Find the gateway using:

```powershell
Get-NetIPConfiguration
```

Then test it:

```text
ping <default-gateway>
```

Example:

```text
ping 10.20.30.1
```

Interpretation:

```text
Valid IP
      +
Gateway reachable
```

means local Layer 3 connectivity is likely working.

Compare with:

```text
Valid IP
      +
Gateway unreachable
```

which may indicate:

```text
Local network issue
Incorrect subnet
Wrong gateway
VLAN issue
Wi-Fi problem
Ethernet problem
```

Remember that some network equipment may block ICMP.

Use ping as one piece of evidence.

---

# 12. Check the DHCP Lease

From:

```powershell
ipconfig /all
```

look for:

```text
Lease Obtained
Lease Expires
DHCP Server
```

Example:

```text
DHCP Server:     10.20.1.20

Lease Obtained:
12/4/2026 8:00 AM

Lease Expires:
12/5/2026 8:00 AM
```

This confirms the client previously obtained DHCP configuration.

If the lease cannot be renewed, investigate why the client cannot communicate with the DHCP infrastructure.

---

# 13. Release the DHCP Lease

When appropriate:

```powershell
ipconfig /release
```

This releases the client's current DHCP lease.

> **Remote support warning:** Do not casually run `ipconfig /release` while remotely connected to the user's computer.

The command can immediately disconnect the machine from the network and terminate your remote session.

Use it when:

- You have local access, or
- You have another safe method of maintaining/recovering access.

---

# 14. Renew the DHCP Lease

Request a new lease:

```powershell
ipconfig /renew
```

Then check:

```powershell
ipconfig /all
```

Compare:

```text
Old IP:
New IP:

Old gateway:
New gateway:

Old DHCP server:
New DHCP server:

Old DNS:
New DNS:
```

If renewal succeeds and a valid address is assigned, test connectivity.

---

# 15. Interpret DHCP Renewal Errors

If:

```powershell
ipconfig /renew
```

fails, record the **exact error**.

Possible directions include:

```text
DHCP server unreachable
Adapter disconnected
DHCP scope unavailable
VLAN problem
Physical connection problem
Wireless authentication problem
DHCP relay/infrastructure problem
```

Do not repeatedly run `/renew` without determining why it fails.

---

# 16. Disable and Re-enable the Adapter

If the adapter appears stuck, it can be reset when appropriate.

First identify it:

```powershell
Get-NetAdapter
```

Example:

```text
Wi-Fi
```

Disable:

```powershell
Disable-NetAdapter -Name 'Wi-Fi' -Confirm:$false
```

Enable:

```powershell
Enable-NetAdapter -Name 'Wi-Fi'
```

Then:

```powershell
ipconfig /all
```

> **Remote support warning:** Disabling the active adapter can terminate your remote session.

Do this only when you can safely restore connectivity.

---

# 17. Check the DHCP Client Service

Run:

```powershell
Get-Service Dhcp
```

Typical output should show the DHCP Client service.

Record:

```text
Status:
StartType:
```

If the service cannot run, investigate the failure.

Do not permanently change service startup configuration without understanding organizational management policies.

---

# 18. Test Wi-Fi vs Ethernet

When available, compare connections.

Example:

```text
Wi-Fi:
169.254.x.x

Ethernet:
10.20.30.50
```

This suggests the problem is likely specific to:

```text
Wi-Fi
Wireless adapter
SSID
Wireless VLAN
Wireless DHCP path
```

Compare with:

```text
Wi-Fi:
169.254.x.x

Ethernet:
169.254.x.x
```

This may indicate:

```text
Wider DHCP/network problem
Device configuration
Infrastructure issue
```

depending on the environment.

---

# 19. Check Dock Ethernet

For business laptops using USB-C docks:

```text
Laptop
   ↓
USB-C
   ↓
Dock
   ↓
Ethernet
```

Test:

```text
Dock Ethernet
```

against:

```text
Wi-Fi
```

If:

```text
Wi-Fi receives valid IP
Dock Ethernet receives APIPA
```

investigate:

```text
Dock
Ethernet cable
Dock NIC
USB-C connection
Dock driver
Dock firmware
Switch port
```

Do not immediately blame the DHCP server.

---

# 20. Test a Known-Good Cable and Port

For Ethernet:

1. Test a known-good Ethernet cable.
2. Test another approved wall jack or switch connection when possible.
3. Check link lights when hardware provides them.
4. Check adapter status.

PowerShell:

```powershell
Get-NetAdapter |
    Select-Object Name, Status, LinkSpeed
```

If:

```text
Status:
Disconnected
```

DHCP cannot work because there is no network link.

---

# 21. Check the Wi-Fi Connection

For wireless devices:

```powershell
netsh wlan show interfaces
```

Review:

```text
State
SSID
Signal
Radio type
Channel
Receive rate
Transmit rate
```

Confirm the device is connected to the intended SSID.

Being connected to the wrong wireless network can result in a different DHCP scope and IP range.

---

# 22. Check for Multiple Active Adapters

List adapters:

```powershell
Get-NetAdapter |
    Where-Object Status -eq 'Up' |
    Select-Object Name, InterfaceDescription, LinkSpeed
```

A computer may simultaneously have:

```text
Wi-Fi
Dock Ethernet
VPN
Virtual adapters
Hyper-V
VMware
```

Check which adapter owns the default route.

Run:

```powershell
Get-NetRoute -DestinationPrefix '0.0.0.0/0' |
    Sort-Object RouteMetric |
    Select-Object `
        InterfaceAlias,
        NextHop,
        RouteMetric
```

This helps identify which interface Windows is attempting to use for outbound traffic.

---

# 23. Check VPN and Virtual Adapters

VPN clients and virtualization software may create additional adapters.

Examples:

```text
VPN adapter
Hyper-V virtual Ethernet
VMware adapter
VirtualBox adapter
```

These are often legitimate.

Do not disable or delete them merely because they appear in:

```powershell
Get-NetAdapter
```

Instead determine whether they are affecting:

```text
Routing
DNS
Default gateway
Interface priority
```

---

# 24. Check for an IP Address Conflict

Possible symptoms include:

```text
Intermittent connectivity
Windows duplicate-IP warning
Network works and then drops
Another device becomes unreachable
```

Check the local ARP cache:

```powershell
arp -a
```

You can also display neighbor entries with:

```powershell
Get-NetNeighbor -AddressFamily IPv4
```

If a statically assigned address conflicts with a DHCP-issued address, the network configuration needs to be corrected.

Do not simply assign the workstation another random static IP.

---

# 25. Compare Another Device

Test another device on the same connection.

Example:

```text
Laptop A on network:
169.254.x.x

Laptop B on same network:
10.20.30.55
```

This points more strongly toward Laptop A.

Compare with:

```text
Laptop A:
169.254.x.x

Laptop B:
169.254.x.x

Laptop C:
169.254.x.x
```

This points toward:

```text
DHCP infrastructure
VLAN
Switch
Wireless network
DHCP relay
Scope availability
```

rather than three unrelated workstation failures.

---

# 26. Consider DHCP Scope Exhaustion

A DHCP server has a finite pool of addresses that it can lease.

Example:

```text
Scope:
10.20.30.1 - 10.20.30.254

Reserved/infrastructure addresses:
Several

Active leases:
Near available capacity
```

If the scope has no available addresses, new clients may be unable to receive leases.

Client symptoms may include:

```text
APIPA address
DHCP renewal failure
New devices unable to connect
Existing leased devices still working
```

The workstation cannot fix scope exhaustion.

Escalate to the networking/server team responsible for DHCP.

---

# 27. Consider the DHCP Relay

In routed enterprise networks, the DHCP server may not exist on the same subnet as the client.

Conceptually:

```text
Client VLAN
     ↓
Router / Layer 3 switch
     ↓
DHCP relay
     ↓
DHCP server
```

If DHCP fails only on one VLAN:

```text
VLAN 10 → works
VLAN 20 → works
VLAN 30 → fails
```

investigate infrastructure such as:

```text
DHCP relay/helper configuration
VLAN configuration
DHCP scope
Routing
Firewall/ACL
```

This is an infrastructure issue rather than something to repair individually on every workstation.

---

# 28. Recognize DHCP Ports

DHCPv4 traditionally uses:

```text
UDP 67 - Server
UDP 68 - Client
```

This becomes useful when diagnosing:

```text
Firewall rules
DHCP relay
Network ACLs
Packet captures
Infrastructure problems
```

You typically should not need to modify workstation firewall rules just to obtain an ordinary DHCP lease.

---

# 29. Understand DHCP vs DNS

These are related but different services.

```text
DHCP
 ↓
Provides IP configuration
```

```text
DNS
 ↓
Resolves names to addresses
```

Example:

```text
IP address:
169.254.50.10

Gateway:
None
```

Do not begin with DNS troubleshooting.

The device does not yet have valid network configuration.

Compare with:

```text
IP:
10.20.30.45

Gateway:
10.20.30.1

Can ping server IP:
Yes

Hostname resolution:
Fails
```

Now follow:

```text
networking/dns-issues.md
```

---

# 30. Build the Root-Cause Evidence

### Example: Workstation issue

```text
Affected laptop:
169.254.50.20

Other laptop on same network:
10.20.30.51

Affected laptop Wi-Fi:
Valid address

Affected laptop dock Ethernet:
APIPA

Known-good cable:
Still fails

Likely direction:
Dock Ethernet / dock driver / dock hardware
```

---

### Example: Network infrastructure issue

```text
User A:
169.254.x.x

User B:
169.254.x.x

User C:
169.254.x.x

All connected to same office network segment.

Other network segments:
Working normally.

Likely direction:
DHCP scope / VLAN / relay / network infrastructure
```

---

### Example: Wrong network

```text
Expected subnet:
10.20.30.0/24

Affected computer:
10.80.10.45

User connected to:
Guest Wi-Fi

Root cause:
Computer connected to wrong wireless network.
```

---

# 31. Apply the Appropriate Resolution

Possible resolutions include:

### Stale lease

```text
Release/renew DHCP lease
```

### Adapter problem

```text
Restart/reset adapter
Update approved driver
```

### Wrong Wi-Fi network

```text
Connect to correct SSID
```

### Dock problem

```text
Power-cycle dock
Update approved dock firmware/driver
Replace faulty dock
```

### Incorrect static configuration

```text
Restore approved DHCP/static configuration
```

### DHCP scope exhausted

```text
Escalate to DHCP/network administrator
```

### VLAN/relay problem

```text
Escalate to networking team
```

### Physical Ethernet problem

```text
Replace cable
Test port
Escalate damaged infrastructure
```

---

# 32. Verify the Resolution

Run:

```powershell
ipconfig /all
```

Confirm:

```text
Valid IP:
Expected subnet:
Correct gateway:
Expected DHCP server:
Expected DNS servers:
```

Then test the gateway:

```text
ping <default-gateway>
```

Test another network destination:

```powershell
Test-NetConnection <known-host>
```

Then test DNS:

```powershell
Resolve-DnsName <known-hostname>
```

Finally, test the user's original application or service.

---

# Escalation Criteria

Escalate when:

- Multiple users receive APIPA addresses.
- DHCP scope exhaustion is suspected.
- DHCP relay/helper failure is suspected.
- One VLAN cannot obtain leases.
- DHCP server is unavailable.
- Clients receive addresses from the wrong scope.
- Switch-port or VLAN configuration appears incorrect.
- Duplicate addresses repeatedly occur.
- Corporate DHCP configuration requires modification.
- Network infrastructure access is required.
- The issue affects an entire office, SSID, VLAN, or subnet.

Include:

```text
Computer:
MAC address:
Connection:
IP address:
Subnet:
Gateway:
DHCP server:
DNS servers:
Lease obtained:
Lease expires:
SSID:
Adapter status:
Affected network/VLAN:
Other-device test:
```

---

# Ticket Documentation Template

```text
Issue:
User reported [no network / limited connectivity / invalid IP address].

Computer:
Connection:
SSID / Ethernet:
Dock:

IP configuration:
IPv4 address:
Subnet:
Default gateway:
DHCP enabled:
DHCP server:
DNS servers:

Lease:
Obtained:
Expires:

Adapter:
Name:
Status:
MAC address:

Testing:

Gateway:
[Result]

DHCP renew:
[Result]

Wi-Fi vs Ethernet:
[Result]

Known-good cable:
[Result]

Other device:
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
Device received a valid address from the expected DHCP scope,
reached the default gateway, resolved DNS, and successfully accessed
the required network resources.

Escalation:
[If applicable.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed connection type
- [ ] Ran `ipconfig /all`
- [ ] Recorded IP address
- [ ] Checked for `169.254.x.x`
- [ ] Recorded subnet mask/prefix
- [ ] Recorded default gateway
- [ ] Confirmed DHCP status
- [ ] Recorded DHCP server
- [ ] Recorded DNS servers
- [ ] Checked DHCP lease times
- [ ] Checked adapter status
- [ ] Checked expected subnet
- [ ] Tested default gateway
- [ ] Released/renewed lease only when safe
- [ ] Recorded DHCP renewal errors
- [ ] Checked DHCP Client service
- [ ] Compared Wi-Fi vs Ethernet
- [ ] Checked dock Ethernet when applicable
- [ ] Tested known-good cable/port
- [ ] Confirmed correct Wi-Fi SSID
- [ ] Checked multiple active adapters
- [ ] Considered VPN/virtual adapters
- [ ] Investigated possible IP conflict
- [ ] Tested another device
- [ ] Considered DHCP scope exhaustion
- [ ] Considered VLAN/DHCP relay problems
- [ ] Determined workstation vs infrastructure issue
- [ ] Verified new DHCP lease
- [ ] Verified gateway connectivity
- [ ] Verified DNS after IP connectivity worked
- [ ] Tested original user workflow
- [ ] Documented root cause
