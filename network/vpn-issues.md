# 🔒 VPN Troubleshooting

## Overview

Use this runbook when a Windows computer cannot establish a VPN connection, repeatedly disconnects from VPN, or connects successfully but cannot reach required internal resources.

Common symptoms include:

- VPN client cannot connect
- Authentication repeatedly fails
- MFA completes but VPN fails
- VPN connects and immediately disconnects
- VPN repeatedly reconnects
- Internet works but VPN does not
- VPN connects but internal resources are unavailable
- Internal hostnames fail to resolve over VPN
- Network drives fail while connected
- VPN performance is unusually slow
- Internet connectivity disappears after VPN connection

The objective is to determine whether the problem is caused by:

- Underlying internet connectivity
- User authentication or MFA
- VPN client
- VPN profile/configuration
- DNS
- Routing
- IP addressing
- Required ports/protocols
- Certificates
- Local firewall/security software
- VPN gateway/concentrator
- Split-tunnel/full-tunnel configuration
- Network overlap
- VPN infrastructure

> **Troubleshooting principle:** First prove the underlying internet connection works without VPN. Then determine whether the failure occurs during VPN establishment or after the tunnel is already connected.

---

# 1. Confirm the Exact Symptom

Ask:

- Which VPN client is being used?
- What exact error appears?
- When did the issue begin?
- Has VPN worked previously?
- Does normal internet access work without VPN?
- Does authentication succeed?
- Does MFA succeed?
- Does the VPN show Connected?
- Can any internal resources be reached?
- Are only certain internal resources affected?
- Does VPN disconnect intermittently?
- Does the issue occur on multiple networks?
- Are other users affected?
- Was the VPN client recently updated?

Record:

```text
Computer:
User:
VPN client:
VPN profile/gateway:
Issue started:
Exact error:
Internet without VPN:
Authentication:
MFA:
VPN status:
Affected resource:
Other users affected:
```

---

# 2. Identify the Failure Stage

Separate the issue into one of these stages:

```text
Internet unavailable
        ↓
VPN cannot even begin

Internet works
        ↓
VPN authentication fails

Authentication works
        ↓
Tunnel establishment fails

VPN connects
        ↓
Internal resources unavailable

VPN works
        ↓
Intermittent disconnects / poor performance
```

This determines what you investigate next.

---

# 3. Test Internet Without VPN

Disconnect the VPN.

Test basic connectivity:

```powershell
Test-NetConnection microsoft.com -Port 443
```

Test DNS:

```powershell
Resolve-DnsName microsoft.com
```

Check configuration:

```powershell
ipconfig /all
```

If normal internet connectivity is unavailable:

```text
STOP VPN troubleshooting
```

Fix the underlying network first.

Possible runbooks:

```text
networking/no-internet.md
networking/wifi-connectivity.md
networking/dhcp-ip-address.md
networking/dns-issues.md
```

The VPN depends on an already functioning network connection.

---

# 4. Check Local Network Stability

VPNs are sensitive to unstable underlying connections.

Check the default gateway:

```powershell
Get-NetIPConfiguration
```

Test:

```text
ping <default-gateway> -n 20
```

Look for:

```text
Packet loss
High latency
Large latency spikes
```

If Wi-Fi itself repeatedly disconnects, follow:

```text
networking/intermittent-connectivity.md
```

Do not troubleshoot a VPN tunnel while the underlying connection is dropping.

---

# 5. Record the VPN Error

Do not document only:

```text
VPN doesn't work.
```

Record the exact error.

Examples of useful information:

```text
Error number
Authentication error
Gateway unavailable
Certificate error
Timeout
DNS error
Connection refused
Tunnel failed
```

Also record:

```text
Date:
Time:
VPN gateway/profile:
```

Exact timestamps help correlate client errors with server-side VPN logs.

---

# 6. Check Authentication

Determine whether the failure occurs before or after authentication.

Possible authentication mechanisms include:

```text
Username/password
Microsoft Entra ID
MFA
Certificate
Smart card
SAML
RADIUS
```

Possible authentication issues include:

- Incorrect password
- Password expired
- Account locked
- MFA failure
- User not authorized for VPN
- Expired certificate
- Missing certificate
- Conditional Access restriction
- RADIUS/NPS rejection

Do not repeatedly retry authentication if the account may be locked.

---

# 7. Check Date and Time

Certificate and authentication systems can fail when the client's clock is incorrect.

Run:

```powershell
Get-Date
```

Then:

```powershell
Get-TimeZone
```

Check:

```powershell
Get-Service W32Time
```

Verify:

```text
Date
Time
Time zone
```

are correct.

---

# 8. Check VPN Adapter

Run:

```powershell
Get-NetAdapter |
    Select-Object `
        Name,
        InterfaceDescription,
        Status,
        LinkSpeed
```

Compare before and after connecting to VPN.

Depending on the VPN client, you may see a virtual adapter.

Examples may include adapters created by products such as:

```text
Cisco Secure Client
GlobalProtect
FortiClient
Windows VPN
```

Do not disable unfamiliar virtual adapters before identifying what created them.

---

# 9. Compare IP Configuration Before and After VPN

Before connecting:

```powershell
ipconfig /all
```

Save or record:

```text
Physical IP:
Gateway:
DNS:
```

Connect to VPN.

Run again:

```powershell
ipconfig /all
```

Look for changes in:

```text
VPN IP
DNS servers
DNS suffix
Routes
Adapter configuration
```

This shows what the VPN changed.

---

# 10. Check the VPN IP Address

After connecting, identify whether the VPN tunnel received an address.

Run:

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object `
        InterfaceAlias,
        IPAddress,
        PrefixLength,
        AddressState
```

Look for the VPN interface.

Record:

```text
VPN adapter:
VPN IP:
Prefix:
```

If the tunnel reports connected but never receives the expected configuration, investigate the VPN client or VPN infrastructure.

---

# 11. Test an Internal Resource by IP

If VPN shows connected but an internal resource is unavailable, test the resource by IP.

Example:

```text
ping <internal-IP>
```

or test its actual service:

```powershell
Test-NetConnection <internal-IP> -Port 443
```

For SMB:

```powershell
Test-NetConnection <internal-IP> -Port 445
```

Interpretation:

```text
Internal IP works
Internal hostname fails
```

Strongly suggests:

```text
DNS / DNS suffix
```

Compared with:

```text
Internal IP fails
Hostname fails
```

Investigate:

```text
Routing
Firewall
VPN policy
Tunnel
Destination
```

---

# 12. Check Internal DNS

If internal resources fail by hostname:

```powershell
Resolve-DnsName server01.contoso.com
```

Record:

```text
DNS server:
Resolved IP:
Result:
```

Check configured DNS servers:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, ServerAddresses
```

Compare:

```text
VPN disconnected
```

versus:

```text
VPN connected
```

A corporate VPN may supply internal DNS servers while connected.

---

# 13. Check the DNS Suffix

Run:

```powershell
ipconfig /all
```

Look at the VPN adapter for:

```text
Connection-specific DNS Suffix
DNS Suffix Search List
```

Compare:

```powershell
Resolve-DnsName server01
```

with:

```powershell
Resolve-DnsName server01.contoso.com
```

If:

```text
Short name fails
FQDN works
```

investigate the VPN's DNS suffix/search configuration.

Follow:

```text
networking/dns-issues.md
```

for detailed DNS troubleshooting.

---

# 14. Inspect the Routing Table

Run:

```powershell
route print
```

PowerShell alternative:

```powershell
Get-NetRoute -AddressFamily IPv4 |
    Sort-Object DestinationPrefix, RouteMetric |
    Select-Object `
        DestinationPrefix,
        NextHop,
        InterfaceAlias,
        RouteMetric
```

Look for routes to required corporate networks.

Example:

```text
Corporate network:
10.20.0.0/16

Expected route:
Through VPN adapter
```

If no VPN route exists for the required network, the client may have a routing or VPN-policy problem.

Do not manually add corporate routes as a permanent workaround unless authorized.

---

# 15. Understand Split Tunneling

With split tunneling:

```text
Corporate traffic
        ↓
VPN

Internet traffic
        ↓
Local internet connection
```

Conceptually:

```text
Laptop
 ├── Corporate resources → VPN
 └── Internet → Local ISP
```

This can reduce VPN bandwidth usage.

---

# 16. Understand Full Tunneling

With full tunneling:

```text
Corporate traffic
        ↓
VPN

Internet traffic
        ↓
VPN
```

Conceptually:

```text
Laptop
    ↓
VPN
    ↓
Corporate network
 ├── Internal resources
 └── Internet
```

Full tunneling can introduce:

```text
Higher latency
Additional inspection
VPN gateway load
Additional routing distance
```

Do not modify split/full-tunnel policy from the client unless authorized.

---

# 17. Compare Routes Before and After VPN

Before connecting:

```powershell
Get-NetRoute -AddressFamily IPv4
```

Connect.

Run again:

```powershell
Get-NetRoute -AddressFamily IPv4
```

Look for:

```text
New corporate routes
Default-route change
VPN interface routes
Route metrics
```

This can explain why:

```text
One internal subnet works
Another does not
```

---

# 18. Check for Overlapping Networks

A common VPN problem occurs when the user's home network uses the same subnet as a corporate network.

Example:

```text
Home network:
192.168.1.0/24

Corporate resource network:
192.168.1.0/24
```

Windows may not know whether:

```text
192.168.1.50
```

belongs to:

```text
Home network
```

or:

```text
Corporate VPN network
```

Symptoms may include:

- VPN connects
- Some corporate resources work
- One subnet does not
- Resource works from another network

Test the device on another approved network.

If the resource works there, overlapping addressing becomes a strong suspect.

Do not redesign network addressing from the endpoint.

Escalate with the local and destination subnets.

---

# 19. Check the Path

Run:

```text
tracert <internal-destination>
```

Compare:

```text
VPN disconnected
```

with:

```text
VPN connected
```

Observe whether traffic enters the expected VPN path.

Remember that some VPNs or firewalls suppress traceroute responses.

An incomplete traceroute does not automatically mean the route is broken.

---

# 20. Test Required Ports

A VPN connection can be healthy while a specific internal application is blocked.

Examples:

### HTTPS

```powershell
Test-NetConnection app.contoso.com -Port 443
```

### SMB

```powershell
Test-NetConnection fileserver.contoso.com -Port 445
```

### RDP

```powershell
Test-NetConnection remotehost.contoso.com -Port 3389
```

### SQL Server example

```powershell
Test-NetConnection sqlserver.contoso.com -Port 1433
```

Use the actual port required by the application.

If:

```text
VPN connected
DNS works
Destination resolves
Required port fails
```

investigate:

```text
Firewall
VPN access policy
Server
Network ACL
Application service
```

---

# 21. Check the VPN Client Version

Open the VPN client and record:

```text
Product:
Version:
Profile:
```

Examples of enterprise VPN clients include:

```text
Cisco Secure Client
Palo Alto GlobalProtect
Fortinet FortiClient
Windows built-in VPN
```

Check whether the installed version matches the organization's approved deployment.

Do not independently install a newer client from the internet on a managed computer.

Use the approved software-management process.

---

# 22. Restart the VPN Client

First disconnect normally.

Then reconnect.

If the client appears stuck, close and reopen the application.

If required:

```text
Restart Windows
```

This can clear:

- Stuck virtual adapters
- Cached authentication state
- Hung client services
- Temporary network conditions

If restarting repeatedly fixes the problem temporarily, continue investigating the underlying cause.

---

# 23. Check VPN Services

Service names differ by VPN product.

List services that may relate to the installed product:

```powershell
Get-Service |
    Where-Object {
        $_.DisplayName -match 'VPN|Cisco|GlobalProtect|Forti'
    } |
    Select-Object `
        Status,
        Name,
        DisplayName
```

Verify the required client's services are running.

Do not restart or reconfigure unfamiliar security services without identifying them first.

---

# 24. Check VPN Logs

Enterprise VPN clients normally maintain diagnostic logs.

Use the product's approved diagnostic interface when available.

Capture:

```text
Connection time
Failure time
Gateway
Authentication result
Tunnel result
Disconnect reason
Error code
```

Do not publish VPN logs directly to GitHub or public repositories.

They may contain:

```text
Internal hostnames
Gateway addresses
User identifiers
Certificate information
Network configuration
```

---

# 25. Check Windows Event Viewer

Open:

```text
eventvwr.msc
```

For Windows-native VPN connections, inspect relevant networking and remote-access events.

Potential areas include:

```text
Applications and Services Logs
→ Microsoft
→ Windows
→ RasClient
```

Also examine:

```text
Windows Logs
→ System
```

Look around the exact connection failure time.

Record:

```text
Time:
Provider:
Event ID:
Message:
```

---

# 26. Check Windows VPN Events with PowerShell

For Windows Remote Access client events:

```powershell
Get-WinEvent `
    -LogName 'Microsoft-Windows-RasClient/Operational' `
    -ErrorAction SilentlyContinue |
    Sort-Object TimeCreated -Descending |
    Select-Object -First 30 `
        TimeCreated,
        Id,
        LevelDisplayName,
        Message
```

The available logs depend on the VPN technology and client.

Third-party clients may use their own logs instead.

---

# 27. Check Certificate Problems

Some VPN environments use certificates for:

```text
Device authentication
User authentication
802.1X
Mutual TLS
```

Open the current user's certificate manager:

```text
certmgr.msc
```

For computer certificates:

```text
certlm.msc
```

Check only the appropriate certificate store for the environment.

Look for:

```text
Expected certificate
Expiration date
Issuer
Intended purpose
```

Do not export private keys or remove certificates without authorization.

---

# 28. Check MFA

If the VPN uses MFA, determine whether:

```text
Prompt appears
Approval succeeds
Prompt times out
User receives repeated prompts
Authentication succeeds but tunnel fails afterward
```

If MFA completes successfully but the tunnel still fails:

```text
Authentication may not be the actual problem
```

Continue into:

```text
VPN client
Gateway
Certificate
Tunnel
Routing
```

---

# 29. Test Another Network

When permitted, compare:

```text
Home Wi-Fi
Mobile hotspot
Another approved network
```

Example:

```text
VPN fails from home Wi-Fi
VPN works from mobile hotspot
```

This suggests investigating:

```text
Home router
ISP
Network overlap
Blocked VPN protocol
Local network configuration
```

Compared with:

```text
VPN fails everywhere
```

which points more strongly toward:

```text
Device
VPN client
Account
Certificate
VPN infrastructure
```

Do not transmit sensitive corporate data over an unapproved network during testing.

---

# 30. Check Home Router Addressing

For remote users, run:

```powershell
ipconfig /all
```

Record:

```text
Local IP:
Subnet:
Default gateway:
```

Compare the local subnet with the corporate destination subnet.

This is especially useful for detecting overlapping private address ranges such as:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

Do not assume private addresses automatically conflict. Compare the actual prefixes.

---

# 31. Check VPN Performance

If VPN works but is slow, compare the same activity:

```text
VPN disconnected
```

and:

```text
VPN connected
```

Where organizational policy permits.

Test latency:

```text
ping <destination> -n 20
```

Trace the path:

```text
tracert <destination>
```

Test required ports:

```powershell
Test-NetConnection <destination> -Port <port>
```

Follow:

```text
networking/slow-network.md
```

for deeper performance analysis.

---

# 32. Investigate Intermittent VPN Drops

Record exact disconnect times.

Determine:

```text
Did Wi-Fi/Ethernet also disconnect?
```

If yes:

```text
Underlying network problem
```

If no:

```text
VPN tunnel/client/infrastructure problem
```

Compare continuous tests:

```text
Gateway ping
Remote internet ping
VPN resource
```

Follow:

```text
networking/intermittent-connectivity.md
```

for detailed time-correlation techniques.

---

# 33. Check Firewall and Security Software

VPN traffic may interact with:

```text
Windows Defender Firewall
Endpoint security
Web filtering
Network inspection
Third-party firewalls
Zero Trust clients
```

Do not disable corporate security controls as a troubleshooting shortcut.

Instead:

1. Record the security product.
2. Capture the exact failure.
3. Compare timestamps with logs.
4. Follow approved security troubleshooting procedures.
5. Escalate if security policy appears responsible.

---

# 34. Avoid Immediate Network Reset

Do not begin VPN troubleshooting with:

```powershell
netsh winsock reset
```

or:

```powershell
netsh int ip reset
```

because resetting the network stack may:

- Remove useful evidence
- Affect virtual adapters
- Affect VPN configuration
- Affect static network settings
- Require a restart

First collect:

```text
VPN error
IP configuration
DNS
Routes
Adapter status
Client version
Logs
```

---

# 35. Network Reset as a Later Step

If evidence points toward damaged local Windows networking configuration:

```text
Settings
→ Network & internet
→ Advanced network settings
→ Network reset
```

Be careful.

Network Reset can affect:

```text
VPN adapters
Virtual switches
Custom DNS
Static addressing
Network profiles
Virtualization software
```

Confirm that the VPN client can be restored before proceeding.

---

# 36. Reinstall the VPN Client

Consider reinstalling only after:

```text
Internet verified
Authentication checked
DNS checked
Routes checked
Client configuration checked
Logs reviewed
Client repair/restart unsuccessful
```

Before uninstalling:

- Record client version.
- Record VPN profile/gateway.
- Confirm approved installer availability.
- Confirm the profile can be restored.
- Preserve useful logs.
- Follow organizational software policy.

Then:

```text
Uninstall
   ↓
Restart
   ↓
Install approved version
   ↓
Restore approved profile
   ↓
Connect
   ↓
Verify
```

---

# 37. Determine the Scope

### One user affected

Investigate:

```text
Account
MFA
Certificate
User policy
Client configuration
```

### One computer affected

Investigate:

```text
VPN client
Adapter
Certificate
Routes
Windows
```

### Multiple users affected

Investigate:

```text
VPN gateway
Identity provider
RADIUS/NPS
Firewall
Internet circuit
Infrastructure
Policy deployment
```

Scope can prevent hours of unnecessary workstation troubleshooting.

---

# 38. Build the Root-Cause Evidence

### Example: DNS issue

```text
VPN:
Connected

Internal IP:
Reachable

Internal hostname:
Fails

Resolve-DnsName:
Fails using VPN DNS

Result:
VPN DNS configuration requires investigation
```

---

### Example: Missing route

```text
VPN:
Connected

Corporate subnet A:
Works

Corporate subnet B:
Fails

Route table:
No route for subnet B through VPN
```

Likely direction:

```text
VPN route/policy configuration
```

---

### Example: Overlapping network

```text
Home subnet:
192.168.1.0/24

Corporate resource:
192.168.1.50

VPN:
Connected

Resource unavailable from home Wi-Fi

Same resource works from another network
```

Likely direction:

```text
Overlapping local/corporate addressing
```

---

### Example: VPN infrastructure

```text
Internet:
Working

Multiple users:
Unable to establish VPN

Authentication:
Working

Same gateway:
Affected

Problem began:
Same time
```

Likely direction:

```text
VPN gateway/concentrator/infrastructure
```

---

# 39. Apply the Appropriate Resolution

Possible resolutions include:

### Internet unavailable

```text
Fix underlying network first.
```

### Authentication

```text
Correct account, MFA, certificate, or authorization issue.
```

### VPN client

```text
Restart, repair, update, or reinstall approved client.
```

### DNS

```text
Correct VPN DNS/suffix configuration or escalate.
```

### Routing

```text
Correct approved VPN route/policy configuration.
```

### Overlapping subnet

```text
Use a non-conflicting approved local network or escalate VPN routing design.
```

### Certificate

```text
Renew/redeploy approved certificate.
```

### VPN infrastructure

```text
Escalate with timestamps, users, gateway, and errors.
```

---

# 40. Verify the Resolution

After remediation:

1. Verify normal internet works without VPN.
2. Connect to VPN.
3. Confirm authentication succeeds.
4. Confirm VPN receives expected configuration.
5. Check the route table.
6. Resolve an internal hostname.
7. Test the required port.
8. Open the affected internal resource.
9. Test internet access while VPN is connected.
10. Monitor for disconnects.
11. Confirm with the user.

Example:

```text
Original problem:
VPN connected, but user could not access fileserver.

Verification:
VPN connected successfully.
Internal DNS resolved fileserver correctly.
SMB port 445 was reachable.
User opened the required network share.
VPN remained connected during testing.
```

---

# Escalation Criteria

Escalate when:

- Multiple users cannot establish VPN.
- VPN gateway or concentrator appears unavailable.
- Authentication infrastructure is failing.
- RADIUS/NPS investigation is required.
- VPN routes are missing centrally.
- VPN DNS configuration is incorrect.
- Certificate deployment is failing.
- Conditional Access or identity policy requires investigation.
- Firewall/ACL changes are required.
- Client and corporate subnets overlap.
- VPN repeatedly drops despite a stable underlying connection.
- Infrastructure logs are required.
- VPN works from some networks but consistently fails from a specific ISP/location.

Include:

```text
Computer:
User:
VPN client/version:
Gateway/profile:
Exact error:
Failure time:
Authentication result:
MFA result:
Local IP/subnet:
VPN IP:
DNS:
Routes:
Affected destination:
Port test:
Underlying internet:
Other-network result:
Other-user result:
```

---

# Ticket Documentation Template

```text
Issue:
User reported [VPN connection failure / internal resource failure /
intermittent VPN disconnect / poor VPN performance].

Computer:
User:

VPN:
Client:
Version:
Profile/gateway:

Failure:
Exact error:
Failure time:
Authentication:
MFA:
VPN status:

Underlying network:
Connection:
Local IP:
Subnet:
Gateway:
Internet without VPN:

VPN configuration:
VPN IP:
VPN DNS:
DNS suffix:
Relevant routes:

Affected resource:
Hostname:
IP:
Port:

Testing:

Internet without VPN:
[Result]

Internal IP:
[Result]

Internal DNS:
[Result]

Required port:
[Result]

Route:
[Result]

Another network:
[Result]

Other user/device:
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
VPN connected successfully, internal DNS and routes functioned as
expected, the required resource was accessible, and the tunnel
remained stable during testing.

Escalation:
[If applicable.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed exact VPN symptom
- [ ] Recorded exact error
- [ ] Recorded failure timestamp
- [ ] Identified VPN client and version
- [ ] Tested internet without VPN
- [ ] Verified underlying network stability
- [ ] Checked authentication
- [ ] Checked MFA
- [ ] Checked date/time
- [ ] Checked VPN adapter
- [ ] Compared IP configuration before/after VPN
- [ ] Recorded VPN IP
- [ ] Tested internal destination by IP
- [ ] Tested internal DNS
- [ ] Checked DNS suffix
- [ ] Reviewed routing table
- [ ] Determined split vs full tunnel when relevant
- [ ] Checked for overlapping networks
- [ ] Traced affected destination when useful
- [ ] Tested required application port
- [ ] Checked VPN client services
- [ ] Reviewed VPN/client logs
- [ ] Reviewed Windows events when applicable
- [ ] Checked certificate when applicable
- [ ] Tested another network when permitted
- [ ] Compared VPN performance when relevant
- [ ] Separated VPN drops from underlying network drops
- [ ] Avoided disabling corporate security controls
- [ ] Used Network Reset only as later-stage remediation
- [ ] Reinstalled VPN client only when justified
- [ ] Determined one-user vs multi-user scope
- [ ] Verified internal resources after remediation
- [ ] Monitored tunnel stability
- [ ] Documented root cause
