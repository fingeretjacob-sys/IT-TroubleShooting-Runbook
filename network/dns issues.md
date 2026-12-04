# 🌐 DNS Troubleshooting

## Overview

Use this runbook when a computer appears to have network connectivity but cannot properly resolve hostnames to IP addresses.

Common symptoms include:

- Websites fail to load by name
- Applications report server-not-found errors
- `ping` works by IP address but not hostname
- Internal servers cannot be reached by name
- Network shares work by IP but not server name
- VPN connects but internal hostnames do not resolve
- DNS lookup commands time out
- Some websites or services resolve while others do not

The objective is to determine whether the problem is caused by:

- Incorrect DNS server configuration
- DNS server availability
- Local DNS cache
- Incorrect DNS record
- VPN configuration
- DHCP configuration
- Network adapter configuration
- DNS suffix/search-domain configuration
- Network connectivity
- A problem with the destination DNS record

> **Troubleshooting principle:** First prove that basic IP connectivity works. If IP connectivity works but hostname resolution fails, DNS becomes a strong suspect.

---

# 1. Confirm the Problem

Ask the user:

- What website, server, or application cannot be reached?
- Is everything affected or only one service?
- When did the issue begin?
- Does the issue occur on Wi-Fi, Ethernet, VPN, or all connections?
- Are other users affected?
- Does reconnecting to the network temporarily fix it?
- Did the user recently connect or disconnect from VPN?
- Can other websites be reached?

Record:

```text
Computer:
User:
Connection:
Affected hostname:
Affected application:
Issue started:
VPN connected:
Other users affected:
```

---

# 2. Understand What DNS Does

DNS translates hostnames such as:

```text
server01.contoso.com
```

into IP addresses such as:

```text
10.20.30.40
```

Simplified:

```text
User enters hostname
        ↓
Computer asks DNS server
        ↓
DNS server returns IP address
        ↓
Computer connects to IP address
```

If DNS fails:

```text
Network may still work
        +
IP connectivity may still work
        +
Hostname access fails
```

This distinction is critical.

---

# 3. Check the Network Configuration

Run:

```powershell
ipconfig /all
```

Locate the active network adapter.

Record:

```text
IPv4 Address:
Subnet Mask:
Default Gateway:
DHCP Enabled:
DHCP Server:
DNS Servers:
DNS Suffix:
```

Example:

```text
IPv4 Address:       10.10.20.45
Subnet Mask:        255.255.255.0
Default Gateway:    10.10.20.1
DNS Servers:        10.10.1.10
                    10.10.1.11
```

Check for obvious problems:

```text
Missing DNS server
Unexpected DNS server
169.254.x.x address
Missing gateway
Incorrect adapter configuration
```

A `169.254.x.x` address usually points toward an IP/DHCP problem rather than DNS.

---

# 4. Check DNS Servers with PowerShell

Run:

```powershell
Get-DnsClientServerAddress |
    Select-Object `
        InterfaceAlias,
        AddressFamily,
        ServerAddresses
```

This shows which DNS servers are configured on each adapter.

For IPv4 only:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, ServerAddresses
```

Focus on the active adapter.

Example:

```text
InterfaceAlias    ServerAddresses
--------------    ---------------
Wi-Fi             {10.10.1.10, 10.10.1.11}
```

Do not immediately replace corporate DNS servers with a public DNS server.

Internal DNS may be required to resolve:

```text
Active Directory
Internal servers
Network shares
Internal applications
VPN resources
```

---

# 5. Confirm Basic IP Connectivity

Before blaming DNS, make sure the network itself works.

Find the default gateway:

```powershell
Get-NetIPConfiguration
```

Then test it:

```text
ping <default-gateway>
```

Example:

```text
ping 10.10.20.1
```

If the gateway cannot be reached:

```text
STOP DNS troubleshooting
        ↓
Investigate local network connectivity
```

Possible causes include:

```text
Wi-Fi
Ethernet
DHCP
Network adapter
VLAN
Switch port
Dock
```

Follow:

```text
networking/no-internet.md
```

when basic connectivity is unavailable.

---

# 6. Test Connectivity by IP Address

Test a known reachable IP address.

Example:

```text
ping <known-IP-address>
```

Interpretation:

```text
IP works
Hostname fails
     ↓
DNS becomes a strong suspect
```

Compared with:

```text
IP fails
Hostname fails
     ↓
Problem may be broader than DNS
```

Remember that some systems intentionally block ICMP/ping.

A failed ping by itself does not prove the destination is unavailable.

---

# 7. Compare Name vs IP

This is one of the most useful DNS tests.

Suppose:

```text
fileserver.company.local
```

should resolve to:

```text
10.20.30.40
```

Test:

```text
ping 10.20.30.40
```

Then:

```text
ping fileserver.company.local
```

If:

```text
IP works
Name fails
```

investigate DNS.

If both fail:

```text
Investigate routing/connectivity/service availability
```

---

# 8. Use nslookup

Run:

```powershell
nslookup microsoft.com
```

A successful response should identify:

```text
DNS server used
Resolved name
IP address
```

You can also query a specific internal hostname:

```powershell
nslookup server01.contoso.com
```

Example successful structure:

```text
Server:  dns01.contoso.com
Address: 10.10.1.10

Name:    server01.contoso.com
Address: 10.20.30.40
```

---

# 9. Interpret Common nslookup Results

## Successful lookup

```text
Name:
Address:
```

DNS returned an answer.

If the application still fails, investigate:

```text
Target service
Port
Firewall
Application
Routing
```

rather than DNS alone.

---

## DNS request timed out

Example:

```text
DNS request timed out.
```

Investigate:

```text
DNS server reachability
Firewall
VPN
Network connection
DNS service
```

---

## Non-existent domain

You may see:

```text
Non-existent domain
```

This can indicate:

```text
Hostname does not exist
Incorrect hostname
DNS record missing
Wrong DNS suffix
Wrong DNS server
```

---

# 10. Use Resolve-DnsName

PowerShell provides:

```powershell
Resolve-DnsName microsoft.com
```

For a specific server:

```powershell
Resolve-DnsName server01.contoso.com
```

This can return information including:

```text
Name
Type
TTL
IPAddress
```

Example:

```text
Name       : server01.contoso.com
Type       : A
TTL        : 1200
IPAddress  : 10.20.30.40
```

This confirms that an IPv4 DNS record was returned.

---

# 11. Query a Specific DNS Server

Sometimes you need to determine whether one DNS server works while another does not.

Example:

```powershell
Resolve-DnsName server01.contoso.com `
    -Server 10.10.1.10
```

Then test another configured server:

```powershell
Resolve-DnsName server01.contoso.com `
    -Server 10.10.1.11
```

Example:

```text
DNS Server 1 → resolves correctly
DNS Server 2 → times out
```

This provides much stronger evidence of a DNS server problem.

Do not change the user's configured DNS servers until you understand whether DHCP, Group Policy, VPN, or another management system controls them.

---

# 12. Test the DNS Server

Ping may not always be allowed, but you can test whether the server is reachable.

Example:

```powershell
Test-NetConnection 10.10.1.10 -Port 53
```

DNS commonly uses:

```text
Port 53
```

Protocol behavior can involve both:

```text
UDP 53
TCP 53
```

`Test-NetConnection -Port 53` specifically tests TCP connectivity.

A successful result confirms TCP port 53 is reachable, but does not by itself prove every DNS query is functioning correctly.

Use it together with:

```text
Resolve-DnsName
nslookup
```

---

# 13. Check the DNS Client Cache

Windows caches DNS responses locally.

View the cache:

```powershell
Get-DnsClientCache
```

or:

```powershell
ipconfig /displaydns
```

The cache may contain:

```text
Previously resolved names
TTL values
Cached records
Negative lookup results
```

A stale cached record can cause Windows to continue using an old address temporarily.

---

# 14. Flush the DNS Cache

When stale local DNS information is suspected:

```powershell
ipconfig /flushdns
```

Expected result:

```text
Successfully flushed the DNS Resolver Cache.
```

Then test again:

```powershell
Resolve-DnsName <hostname>
```

Do not treat `ipconfig /flushdns` as a universal network fix.

It only clears the local DNS resolver cache.

It does not fix:

```text
Broken DNS server
Incorrect DNS record
DHCP problem
Routing problem
Network outage
Firewall problem
```

---

# 15. Restart the DNS Client When Appropriate

Windows handles DNS client functionality through the DNS Client service.

Check:

```powershell
Get-Service Dnscache
```

Record:

```text
Status
StartType
```

Do not disable the DNS Client service as a troubleshooting fix.

On managed Windows systems, service configuration may be controlled or protected.

---

# 16. Check the DNS Suffix

Run:

```powershell
ipconfig /all
```

Look for:

```text
Primary DNS Suffix
Connection-specific DNS Suffix
DNS Suffix Search List
```

This is especially important for internal resources.

For example, the user may enter:

```text
fileserver01
```

while the actual fully qualified domain name is:

```text
fileserver01.contoso.com
```

A configured DNS suffix may allow Windows to automatically try the full name.

Without the correct suffix:

```text
fileserver01
```

may fail while:

```text
fileserver01.contoso.com
```

works.

---

# 17. Test the Fully Qualified Domain Name

Compare:

```powershell
Resolve-DnsName fileserver01
```

with:

```powershell
Resolve-DnsName fileserver01.contoso.com
```

If:

```text
Short name fails
FQDN works
```

investigate:

```text
DNS suffix
Search list
VPN configuration
DHCP options
```

rather than assuming the DNS server itself is unavailable.

---

# 18. Check the Hosts File

Windows also supports local hostname mappings in:

```text
C:\Windows\System32\drivers\etc\hosts
```

View it:

```powershell
Get-Content `
    'C:\Windows\System32\drivers\etc\hosts'
```

Most systems contain primarily comments unless an application or administrator has deliberately added entries.

Look for unexpected mappings such as:

```text
10.10.10.50 server01.contoso.com
```

A hosts-file entry can override normal DNS resolution.

Do not remove an entry until you understand why it exists.

---

# 19. Check Multiple Network Adapters

A computer may have:

```text
Wi-Fi
Ethernet
VPN
Dock Ethernet
Virtual adapters
Hyper-V
VMware
Other VPN adapters
```

List adapters:

```powershell
Get-NetAdapter |
    Select-Object `
        Name,
        InterfaceDescription,
        Status,
        LinkSpeed
```

Check DNS configuration for all adapters:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

A VPN or virtual adapter may introduce different DNS servers or DNS suffixes.

---

# 20. Compare Wi-Fi and Ethernet

If possible, test another connection.

Example:

```text
Wi-Fi → DNS fails

Ethernet → DNS works
```

This suggests investigating:

```text
Wi-Fi configuration
DHCP options
Wi-Fi adapter
Network segment
```

Compared with:

```text
Wi-Fi → DNS fails
Ethernet → DNS fails
```

which points toward a broader configuration or DNS service problem.

---

# 21. Check VPN DNS Behavior

VPNs often modify:

```text
DNS servers
DNS suffixes
Routes
Interface priority
Name-resolution behavior
```

Test:

```text
VPN disconnected
```

and:

```text
VPN connected
```

Example:

```text
Public websites resolve normally without VPN.

Internal server does not resolve without VPN.

Internal server resolves after VPN connection.
```

This may be expected.

Compare with:

```text
Internal hostname worked previously over VPN.
Now fails only while VPN is connected.
```

Investigate:

```text
VPN DNS server
VPN DNS suffix
VPN routes
VPN configuration
```

Follow:

```text
networking/vpn-issues.md
```

once that runbook is available.

---

# 22. Check DHCP-Provided DNS

Most business workstations obtain network information through DHCP.

`ipconfig /all` can show:

```text
DHCP Enabled
DHCP Server
DNS Servers
```

If many devices on the same network receive an incorrect DNS server:

```text
Multiple devices
      ↓
Same wrong DNS configuration
      ↓
Investigate DHCP/network configuration
```

Do not manually correct every workstation if DHCP is distributing the wrong configuration.

Fix or escalate the central configuration instead.

---

# 23. Renew the DHCP Lease When Appropriate

If the device appears to have stale network configuration:

```powershell
ipconfig /release
```

then:

```powershell
ipconfig /renew
```

After renewal:

```powershell
ipconfig /all
```

Compare:

```text
IP address
Gateway
DNS servers
DNS suffix
```

with the previous configuration.

Be careful doing this remotely.

`ipconfig /release` can immediately disconnect the computer from the network and terminate your remote-support session.

---

# 24. Test the Actual Service

Successful DNS does not mean the destination service is available.

Example:

```powershell
Resolve-DnsName server01.contoso.com
```

works.

But:

```text
Application still cannot connect.
```

Test the required port.

HTTPS:

```powershell
Test-NetConnection server01.contoso.com -Port 443
```

SMB:

```powershell
Test-NetConnection server01.contoso.com -Port 445
```

RDP:

```powershell
Test-NetConnection server01.contoso.com -Port 3389
```

Interpretation:

```text
DNS works
        ↓
Required port fails
        ↓
Probably not primarily a DNS issue
```

Investigate:

```text
Firewall
Service availability
Routing
Server
Access controls
```

---

# 25. Determine Whether One Name or Everything Is Affected

This distinction is critical.

## One hostname fails

Example:

```text
microsoft.com resolves
google.com resolves
server01.contoso.com fails
```

Investigate:

```text
Specific DNS record
Hostname spelling
DNS zone
Internal/external DNS
Record propagation
```

---

## Every hostname fails

Example:

```text
microsoft.com fails
google.com fails
server01 fails
```

Investigate:

```text
Configured DNS servers
DNS-server reachability
VPN
Adapter configuration
DHCP
Network availability
```

---

# 26. Check for Incorrect DNS Records

If the hostname resolves, verify whether it resolves to the expected address.

Example:

```powershell
Resolve-DnsName server01.contoso.com
```

returns:

```text
10.20.30.50
```

but the server actually uses:

```text
10.20.30.40
```

The issue may be an incorrect or stale DNS record.

Possible record types include:

```text
A       IPv4 address
AAAA    IPv6 address
CNAME   Alias
PTR     Reverse lookup
MX      Mail routing
SRV     Service location
```

Do not change centralized DNS records from the workstation.

Document the evidence and escalate to the team responsible for DNS.

---

# 27. Test Another Device

From another computer on the same network:

```powershell
Resolve-DnsName <affected-hostname>
```

Compare:

```text
Computer A → fails
Computer B → works
```

Focus on Computer A:

```text
DNS cache
Adapter
VPN
DNS configuration
Hosts file
```

If:

```text
Computer A → fails
Computer B → fails
Computer C → fails
```

investigate:

```text
DNS server
DNS record
DHCP
Network infrastructure
Service outage
```

This is one of the most useful methods for determining scope.

---

# 28. Build the Root-Cause Evidence

Example:

```text
User cannot access:
fileserver01.contoso.com

IP configuration:
Valid

Gateway:
Reachable

Server IP:
Reachable

DNS lookup:
Fails

Other hostnames:
Resolve successfully

Second computer:
Same hostname also fails

Conclusion:
Likely DNS record/server-side issue for fileserver01.
```

Compare with:

```text
User cannot resolve any hostname.

DNS server:
10.10.1.10

Resolve-DnsName using 10.10.1.10:
Times out

Secondary DNS:
10.10.1.11

Resolve-DnsName using 10.10.1.11:
Successful

Conclusion:
Primary DNS server requires investigation.
```

---

# 29. Apply the Appropriate Resolution

Possible resolutions include:

### Stale DNS cache

```text
Flush local DNS cache
```

### Incorrect DHCP configuration

```text
Renew DHCP lease or correct central DHCP configuration
```

### Incorrect DNS server

```text
Correct the approved adapter/DHCP/VPN configuration
```

### Missing DNS record

```text
Escalate for DNS record creation/correction
```

### Incorrect hosts-file entry

```text
Remove or correct the entry according to approved configuration
```

### VPN-specific DNS issue

```text
Correct VPN DNS/suffix/routing configuration
```

### DNS server unavailable

```text
Escalate DNS server/network infrastructure issue
```

Do not permanently use a public DNS server as a workaround on a corporate computer unless approved.

---

# 30. Verify the Resolution

After remediation:

```powershell
Resolve-DnsName <affected-hostname>
```

Then:

```powershell
nslookup <affected-hostname>
```

If a service depends on the hostname:

```powershell
Test-NetConnection <affected-hostname> -Port <port>
```

Finally, test the user's original workflow.

Example:

```text
Original problem:
User could not access fileserver01 by hostname.

Verification:
Resolve-DnsName returned expected server IP.
SMB port 445 was reachable.
User successfully accessed the network share by hostname.
```

---

# Escalation Criteria

Escalate when:

- Multiple users cannot resolve the same hostname.
- Multiple clients receive incorrect DNS servers.
- A required DNS record is missing or incorrect.
- A DNS server does not respond.
- Internal DNS zones require investigation.
- DHCP is distributing incorrect DNS configuration.
- VPN DNS configuration appears incorrect.
- Active Directory DNS problems are suspected.
- DNS failures affect multiple locations or network segments.
- Administrative DNS-server access is required.

Include:

```text
Computer
IP address
DNS servers
DNS suffix
Affected hostname
Expected IP
Actual IP
nslookup result
Resolve-DnsName result
Gateway connectivity
VPN status
Other-device test
```

---

# Ticket Documentation Template

```text
Issue:
User reported that [hostname/service] could not be reached.

Computer:
Connection:
VPN:

Network configuration:
IP address:
Default gateway:
DNS server(s):
DNS suffix:

Affected hostname:
Expected IP:
Resolved IP:

Testing:

Gateway:
[Result]

Known IP:
[Result]

nslookup:
[Result]

Resolve-DnsName:
[Result]

Specific DNS server:
[Result]

Required service port:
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
Affected hostname resolved to the expected IP address and the user
successfully accessed the original service.

Escalation:
[If applicable.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed affected hostname/service
- [ ] Determined whether one or all hostnames are affected
- [ ] Ran `ipconfig /all`
- [ ] Recorded DNS servers
- [ ] Recorded DNS suffix
- [ ] Confirmed valid IP address
- [ ] Tested default gateway
- [ ] Tested basic IP connectivity
- [ ] Compared access by IP vs hostname
- [ ] Ran `nslookup`
- [ ] Ran `Resolve-DnsName`
- [ ] Queried specific DNS server when needed
- [ ] Checked DNS cache
- [ ] Flushed DNS cache only when justified
- [ ] Tested FQDN vs short hostname
- [ ] Checked hosts file when appropriate
- [ ] Checked active adapters
- [ ] Compared Wi-Fi/Ethernet when appropriate
- [ ] Checked VPN behavior
- [ ] Checked DHCP-provided DNS configuration
- [ ] Tested required service port
- [ ] Tested another computer
- [ ] Determined local vs infrastructure scope
- [ ] Applied targeted resolution
- [ ] Verified DNS result
- [ ] Verified original application/service
- [ ] Documented root cause
