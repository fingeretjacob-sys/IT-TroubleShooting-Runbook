# 📶 Wi-Fi Connectivity Troubleshooting

## Overview

Use this runbook when a Windows computer cannot connect to Wi-Fi, cannot see the expected wireless network, repeatedly disconnects, displays **No Internet**, or experiences unreliable wireless performance.

Common symptoms include:

- Wi-Fi option is missing
- Expected network does not appear
- Computer cannot connect to the SSID
- Authentication repeatedly fails
- Wi-Fi connects but has no network access
- Computer receives a `169.254.x.x` address
- Connection drops intermittently
- Wi-Fi fails after sleep or hibernation
- Signal is weak
- Other devices work but one computer does not
- Wi-Fi works in one location but not another

The objective is to determine whether the problem is caused by:

- Disabled wireless radio
- Airplane mode
- Wireless adapter or driver
- WLAN AutoConfig service
- Saved wireless profile
- Authentication
- DHCP or IP configuration
- DNS
- Weak signal or interference
- Access point
- Network policy
- Windows update
- Hardware failure

> **Troubleshooting principle:** Determine whether the device cannot see the network, cannot authenticate, cannot obtain an IP address, or cannot access resources after connecting. These are different failure stages.

---

# 1. Confirm the Exact Symptom

Ask the user:

- Is the Wi-Fi option visible?
- Can the user see the expected network name?
- What happens when they try to connect?
- Is an error displayed?
- Does Windows report **Connected**, **No Internet**, or **Secured**?
- Does the connection drop after initially working?
- Does the issue occur everywhere or only in one location?
- Are other users affected?
- Does Ethernet work?
- Does another Wi-Fi network or mobile hotspot work?
- Did the issue begin after sleep, an update, or a driver change?
- Is VPN connected?

Record:

```text
Computer:
User:
Location:
SSID:
Issue started:
Connection status:
Error message:
Other users affected:
Ethernet result:
Hotspot result:
VPN connected:
Recent changes:
```

---

# 2. Identify the Failure Stage

Use the symptom to identify the likely troubleshooting direction.

```text
Wi-Fi option missing
        ↓
Adapter / driver / WLAN service / radio

SSID not visible
        ↓
Signal / band / access point / adapter capability

SSID visible but connection fails
        ↓
Profile / authentication / security settings

Connected but receives 169.254.x.x
        ↓
DHCP / VLAN / access point / network infrastructure

Connected with valid IP but no access
        ↓
Gateway / DNS / proxy / firewall / service

Connection repeatedly drops
        ↓
Signal / roaming / driver / power management / access point
```

Do not treat every Wi-Fi symptom as the same problem.

---

# 3. Check Wi-Fi and Airplane Mode

Open:

```text
Settings
→ Network & internet
```

Confirm:

```text
Wi-Fi:
On

Airplane mode:
Off
```

Some laptops also have:

```text
Physical wireless switch
Function key
Keyboard wireless button
BIOS wireless control
```

Confirm the wireless radio has not been disabled through one of these controls.

---

# 4. Check the Wi-Fi Adapter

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

Look for the wireless adapter.

Example:

```text
Name:                  Wi-Fi
InterfaceDescription:  Intel Wi-Fi 6E AX211
Status:                Up
LinkSpeed:             866 Mbps
```

Possible statuses include:

```text
Up
Disconnected
Disabled
Not Present
```

If the adapter is missing entirely, investigate:

- Device Manager
- Driver
- BIOS/UEFI
- Hardware
- WLAN service

---

# 5. Check Device Manager

Open:

```text
devmgmt.msc
```

Expand:

```text
Network adapters
```

Locate the wireless adapter.

Look for:

- Yellow warning symbol
- Disabled device
- Unknown device
- Adapter missing entirely
- Device Manager error code

Open:

```text
Wireless adapter
→ Properties
→ General
```

Record:

```text
Adapter:
Device status:
Error code:
```

Then check:

```text
Driver provider:
Driver version:
Driver date:
```

If a driver problem is identified, follow:

```text
windows/device-driver-issues.md
```

---

# 6. Check the WLAN AutoConfig Service

The WLAN AutoConfig service manages wireless profiles and connections.

Run:

```powershell
Get-Service WlanSvc
```

Record:

```text
Status:
StartType:
```

If the service is unexpectedly stopped, start it:

```powershell
Start-Service WlanSvc
```

Then check whether the Wi-Fi control and available networks return.

Do not permanently change managed service configuration without authorization.

---

# 7. Check the Wireless Interface

Run:

```powershell
netsh wlan show interfaces
```

Review:

```text
State
SSID
BSSID
Network type
Radio type
Authentication
Cipher
Channel
Receive rate
Transmit rate
Signal
```

Example:

```text
State          : connected
SSID           : Corporate-WiFi
Radio type     : 802.11ax
Authentication : WPA2-Enterprise
Channel        : 44
Signal         : 82%
```

This provides more useful information than only checking whether the Wi-Fi icon appears connected.

---

# 8. Check the Wireless Driver and Capabilities

Run:

```powershell
netsh wlan show drivers
```

Record:

```text
Driver:
Vendor:
Provider:
Date:
Version:
Radio types supported:
Authentication and cipher supported:
```

The supported radio types help determine whether the adapter can use the wireless band's technology.

Examples include:

```text
802.11n
802.11ac
802.11ax
```

An older adapter may not support all networks or configurations.

---

# 9. Check Available Networks

Run:

```powershell
netsh wlan show networks mode=bssid
```

This can display:

- SSID
- BSSID
- Signal strength
- Radio type
- Channel
- Authentication
- Encryption

A `BSSID` identifies a particular access point radio.

Several BSSIDs under the same SSID may represent multiple nearby access points broadcasting the same network name.

---

# 10. Interpret a Missing SSID

If the expected SSID does not appear, determine whether:

- Other users can see it
- The computer can see other networks
- The SSID is hidden
- The device is within range
- The access point is operating
- The adapter supports the required band
- Wireless policy is hiding or restricting the network

Comparison examples:

```text
Affected laptop sees other SSIDs
but not Corporate-WiFi
```

Investigate:

```text
Corporate SSID
Access point
Band compatibility
Policy
Location
```

Compared with:

```text
Affected laptop sees no SSIDs
but nearby computers see several
```

Investigate:

```text
Wireless adapter
Driver
Radio
WLAN service
Hardware
```

---

# 11. Check Signal Strength

Run:

```powershell
netsh wlan show interfaces
```

Review:

```text
Signal
```

Use signal values as practical indicators, not absolute guarantees.

| Signal | General interpretation |
|---|---|
| 80–100% | Strong |
| 60–79% | Usually usable |
| 40–59% | Weak; performance may degrade |
| Below 40% | Poor; drops or slow performance likely |

Signal can vary because of:

- Distance
- Walls
- Building materials
- Interference
- User movement
- Access-point placement

Compare performance close to an access point with performance in the affected location.

---

# 12. Connect to the Correct SSID

Confirm the user is connecting to the intended network.

Common environments may provide:

```text
Corporate Wi-Fi
Guest Wi-Fi
IoT network
Personal hotspot
Public network
```

Connecting to the wrong SSID can cause:

- Unexpected IP address
- No access to internal resources
- Different DNS servers
- Authentication differences
- Reduced access

Record the exact SSID rather than writing only “connected to Wi-Fi.”

---

# 13. Check the Saved Wireless Profile

List saved profiles:

```powershell
netsh wlan show profiles
```

View a specific profile:

```powershell
netsh wlan show profile name="Corporate-WiFi"
```

Review:

```text
Connection mode
Authentication
Cipher
Auto-connect behavior
```

Do not display or document saved wireless secrets.

A corporate wireless profile may be deployed through:

- Group Policy
- Microsoft Intune
- Mobile device management
- Certificate-based configuration
- Authentication policy

Do not delete a managed wireless profile before confirming how it will be restored.

---

# 14. Forget and Reconnect to the Network

If a user-managed saved profile is suspected:

```text
Settings
→ Network & internet
→ Wi-Fi
→ Manage known networks
→ Select network
→ Forget
```

Reconnect and enter the approved credentials.

Command-line removal:

```powershell
netsh wlan delete profile name="NetworkName"
```

Use caution.

Deleting an enterprise wireless profile may remove:

- Security configuration
- Certificate settings
- Authentication configuration
- Automatically deployed settings

Collect evidence before deleting the profile.

---

# 15. Investigate Authentication Failure

A connection can fail after Windows sees the network but before network access is established.

Possible causes include:

- Incorrect password
- Expired password
- Account lockout
- Missing certificate
- Expired certificate
- Incorrect time
- 802.1X policy
- RADIUS/NPS failure
- Unsupported authentication method
- Corrupted saved profile

Record the exact error and time.

Useful distinction:

```text
SSID visible
      ↓
Connection attempt begins
      ↓
Authentication fails
```

This is different from the SSID not appearing at all.

---

# 16. Check Date and Time

Certificate-based and enterprise authentication can fail when the device time is incorrect.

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

Verify the date, time, and time zone are correct.

Do not manually change time on a domain-managed computer without understanding the intended time configuration.

---

# 17. Check the IP Address

After Wi-Fi connects, run:

```powershell
ipconfig /all
```

Record for the wireless adapter:

```text
IPv4 address:
Subnet mask:
Default gateway:
DHCP enabled:
DHCP server:
DNS servers:
Lease obtained:
Lease expires:
```

A successful Wi-Fi association does not guarantee that the device received valid IP configuration.

---

# 18. Check for APIPA

If the address begins with:

```text
169.254.x.x
```

Windows did not receive normal IPv4 configuration through DHCP.

Follow:

```text
networking/dhcp-ip-address.md
```

Investigate:

- DHCP
- Wireless VLAN
- Access point
- Authentication state
- Network infrastructure

Do not begin with DNS troubleshooting when the computer has no valid network configuration.

---

# 19. Test the Default Gateway

Find the gateway:

```powershell
Get-NetIPConfiguration
```

Then:

```text
ping <default-gateway>
```

Example:

```text
ping 10.20.30.1
```

Interpretation:

```text
Gateway reachable
        ↓
Local IP connectivity probably works
```

Compared with:

```text
Gateway unreachable
        ↓
Investigate Wi-Fi, addressing, VLAN, or access point
```

Some network devices block ping, so combine this result with other evidence.

---

# 20. Test DNS

If the device has a valid IP address and gateway, test DNS:

```powershell
Resolve-DnsName microsoft.com
```

For an internal resource:

```powershell
Resolve-DnsName server01.contoso.com
```

If IP connectivity works but name resolution fails, follow:

```text
networking/dns-issues.md
```

Do not reset the wireless adapter when the evidence identifies only a DNS issue.

---

# 21. Test the Required Service

If Wi-Fi and DNS work but one application fails, test its port.

HTTPS:

```powershell
Test-NetConnection microsoft.com -Port 443
```

SMB:

```powershell
Test-NetConnection server01.contoso.com -Port 445
```

RDP:

```powershell
Test-NetConnection server01.contoso.com -Port 3389
```

This separates:

```text
Wi-Fi connection
```

from:

```text
Application/service access
```

---

# 22. Compare Wi-Fi with Ethernet

If Ethernet is available, test it.

```text
Wi-Fi fails
Ethernet works
```

Focus on:

- Wireless adapter
- Driver
- Profile
- Authentication
- Signal
- Access point

Compared with:

```text
Wi-Fi fails
Ethernet fails
```

Investigate broader areas:

- DHCP
- DNS
- VPN
- Proxy
- Firewall
- Network outage
- Windows networking

---

# 23. Test Another Wireless Network

When permitted, test a known-good network or mobile hotspot.

```text
Corporate Wi-Fi fails
Hotspot works
```

This suggests the wireless adapter can connect and shifts attention toward:

- Corporate network
- Wireless profile
- Authentication
- Access point
- Network policy

Compared with:

```text
Corporate Wi-Fi fails
Hotspot also fails
```

This points more strongly toward:

- Computer
- Wireless adapter
- Driver
- Windows configuration

Do not transmit company-sensitive data over an unapproved network during testing.

---

# 24. Test Another Device

Compare another device in the same location.

```text
Laptop A fails
Laptop B works
```

Focus on Laptop A.

```text
Laptop A fails
Laptop B fails
Laptop C fails
```

Focus on:

- Access point
- SSID
- Authentication infrastructure
- DHCP
- Network outage
- Location coverage

This is one of the fastest ways to establish scope.

---

# 25. Check the Wireless Report

Generate a Windows wireless report:

```powershell
netsh wlan show wlanreport
```

Windows creates an HTML report, commonly under:

```text
C:\ProgramData\Microsoft\Windows\WlanReport\
```

Open:

```text
wlan-report-latest.html
```

The report may include:

- Wireless sessions
- Connection and disconnection times
- Disconnect reasons
- Adapter information
- Driver information
- Network profiles
- Related events

Record the time of the reported issue so you can match it to the report.

> Wireless reports can contain network names, adapter identifiers, and device information. Handle them according to organizational data-handling requirements.

---

# 26. Check WLAN AutoConfig Events

Open:

```text
eventvwr.msc
```

Navigate to:

```text
Applications and Services Logs
→ Microsoft
→ Windows
→ WLAN-AutoConfig
→ Operational
```

Review events near the failure time.

Look for evidence involving:

- Association
- Authentication
- Profile selection
- Signal changes
- Roaming
- Disconnects
- Driver or adapter errors

Record:

```text
Time:
Event ID:
SSID:
Failure reason:
Message:
```

---

# 27. Retrieve Wireless Events with PowerShell

Run:

```powershell
Get-WinEvent `
    -LogName 'Microsoft-Windows-WLAN-AutoConfig/Operational' `
    -ErrorAction SilentlyContinue |
    Sort-Object TimeCreated -Descending |
    Select-Object -First 40 `
        TimeCreated,
        Id,
        LevelDisplayName,
        Message
```

Focus on events recorded at the same time as the failed connection or disconnect.

Do not treat unrelated historical events as the current root cause.

---

# 28. Check Recent Driver Changes

Run:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
    Where-Object {
        $_.DeviceName -match 'Wireless|Wi-Fi|802.11'
    } |
    Select-Object `
        DeviceName,
        DriverProviderName,
        DriverVersion,
        DriverDate
```

If the problem began after a wireless driver update:

1. Record the current version.
2. Check the laptop manufacturer's approved driver.
3. Roll back or reinstall when justified.
4. Restart.
5. Retest.

Avoid third-party driver-update utilities.

---

# 29. Update or Reinstall the Wireless Driver

Use:

```text
Device Manager
→ Network adapters
→ Wireless adapter
→ Properties
→ Driver
```

Depending on the evidence, use:

```text
Update Driver
Roll Back Driver
Uninstall Device
```

After uninstalling the device, restart Windows so the adapter can be detected again.

Before removing a driver package, confirm that the approved replacement is available.

---

# 30. Check Power Management

If Wi-Fi fails after sleep or randomly disappears:

```text
Device Manager
→ Network adapters
→ Wireless adapter
→ Properties
→ Power Management
```

Depending on the adapter, Windows may provide:

```text
Allow the computer to turn off this device to save power
```

Power-management behavior can contribute to failures after sleep or hibernation.

Do not change organization-managed power settings without authorization.

Also check:

- BIOS
- Laptop firmware
- Wireless driver
- Windows updates

---

# 31. Check Windows Updates and Firmware

Record:

```text
Windows version:
OS build:
Recent update:
Wireless driver:
BIOS version:
```

BIOS information:

```powershell
Get-CimInstance Win32_BIOS |
    Select-Object `
        Manufacturer,
        SMBIOSBIOSVersion,
        ReleaseDate
```

Wireless reliability can be affected by:

- Windows updates
- Wireless drivers
- BIOS
- Laptop firmware
- Access-point firmware
- Security software
- VPN software

Do not update every component simultaneously. Make one justified change and retest.

---

# 32. Investigate Intermittent Disconnects

For recurring drops, record:

```text
Exact disconnect time
Location
SSID
BSSID
Signal
Channel
Whether device moved
Whether device was waking from sleep
Whether VPN was connected
Whether other users disconnected
```

Run:

```powershell
netsh wlan show interfaces
```

before and after the issue when possible.

Then check:

```text
Wireless report
WLAN AutoConfig log
Driver version
Signal strength
Access point
```

Follow:

```text
networking/intermittent-connectivity.md
```

when that runbook is available.

---

# 33. Consider Roaming Problems

In offices with multiple access points, the device may roam between them while using the same SSID.

Symptoms can include:

- Brief disconnects while walking
- Calls dropping
- Slow transition between access points
- Device remaining connected to a distant access point
- Problems only in one physical area

Record the current BSSID:

```powershell
netsh wlan show interfaces
```

If the problem consistently occurs near one location or access point, escalate with:

```text
Location
SSID
BSSID
Channel
Signal
Time
Affected users
```

---

# 34. Consider Wireless Interference

Wi-Fi can be affected by:

- Nearby access points
- Channel congestion
- Bluetooth devices
- Microwaves
- Wireless cameras
- Dense office environments
- Building materials
- USB 3.x interference near some 2.4 GHz devices

Useful comparison tests include:

- Move closer to the access point
- Test another location
- Compare 2.4 GHz, 5 GHz, or 6 GHz availability
- Compare another device in the same location
- Record channel and signal with `netsh`

Do not claim interference without supporting location, channel, signal, or comparison evidence.

---

# 35. Check Proxy and VPN

A device can be connected to Wi-Fi while a VPN or proxy prevents resource access.

Check Windows proxy settings:

```powershell
netsh winhttp show proxy
```

Also review:

```text
Settings
→ Network & internet
→ Proxy
```

Test with VPN connected and disconnected when organizational policy permits.

If Wi-Fi remains associated and has a valid IP address, but only VPN resources fail, follow:

```text
networking/vpn-issues.md
```

---

# 36. Reset TCP/IP Components

Use network-stack reset commands only after collecting baseline evidence.

From an elevated terminal:

```powershell
netsh winsock reset
```

```powershell
netsh int ip reset
```

Then restart Windows.

These commands can help repair certain Windows networking configurations, but they do not fix:

- Weak wireless signal
- Access-point outage
- Incorrect credentials
- Failed hardware
- Missing driver
- DHCP-scope exhaustion

Record why the reset was justified.

---

# 37. Use Network Reset as a Later Step

Windows provides:

```text
Settings
→ Network & internet
→ Advanced network settings
→ Network reset
```

Network Reset removes and reinstalls network adapters and resets related configuration.

It can affect:

- VPN adapters
- Virtual switches
- Static IP configuration
- Custom DNS
- Network profiles
- Virtualization software

Use it as a later-stage option, not the first response to every Wi-Fi problem.

Before proceeding, record the existing network configuration.

---

# 38. Build the Root-Cause Evidence

### Example: Wireless profile issue

```text
SSID visible:
Yes

Other devices:
Working

Affected laptop:
Authentication failure

Hotspot:
Working

After approved profile recreation:
Connected successfully
```

Likely root cause:

```text
Corrupted or outdated wireless profile
```

---

### Example: DHCP issue

```text
Wi-Fi association:
Successful

IP address:
169.254.44.18

Other devices on same SSID:
Also receiving APIPA

Likely direction:
Wireless VLAN / DHCP / infrastructure
```

---

### Example: Driver issue

```text
Wi-Fi fails after sleep

Adapter disappears from Device Manager

Problem began after driver update

Driver rollback:
Restored normal operation
```

Likely root cause:

```text
Wireless driver
```

---

### Example: Coverage problem

```text
Connection works near access point

Signal falls below 40% in conference room

Multiple devices disconnect in same location
```

Likely direction:

```text
Wireless coverage or access-point placement
```

---

# 39. Apply the Appropriate Resolution

Possible resolutions include:

### Wireless disabled

```text
Enable Wi-Fi and disable Airplane mode.
```

### WLAN service stopped

```text
Start WLAN AutoConfig and investigate why it stopped.
```

### Corrupted profile

```text
Remove and recreate the approved wireless profile.
```

### Authentication issue

```text
Correct credentials, certificate, account, time, or policy problem.
```

### DHCP issue

```text
Follow the DHCP/IP runbook or escalate wireless infrastructure.
```

### Driver issue

```text
Update, reinstall, or roll back the approved wireless driver.
```

### Weak signal

```text
Move closer, test another access point/location, or escalate coverage.
```

### Access-point issue

```text
Escalate with SSID, BSSID, location, channel, time, and affected users.
```

### Hardware issue

```text
Run manufacturer diagnostics and repair or replace the wireless adapter/device.
```

---

# 40. Verify the Resolution

After remediation:

1. Confirm the expected SSID is visible.
2. Connect successfully.
3. Confirm authentication completes.
4. Run `ipconfig /all`.
5. Confirm a valid IP address.
6. Confirm the expected gateway and DNS servers.
7. Test the default gateway.
8. Test DNS.
9. Test the user's original application.
10. Disconnect and reconnect.
11. Restart or test sleep/wake when relevant.
12. Confirm with the user.

Example:

```text
Original problem:
Laptop disconnected from Corporate-WiFi after waking from sleep.

Verification:
Restarted laptop.
Connected to Corporate-WiFi.
Confirmed valid DHCP address.
Tested gateway and DNS.
Put laptop to sleep and resumed twice.
Wi-Fi remained connected.
User confirmed normal access.
```

---

# Escalation Criteria

Escalate when:

- Multiple users cannot connect to the same SSID.
- Several users fail near the same access point.
- Authentication infrastructure appears unavailable.
- Certificate-based authentication fails across devices.
- Devices associate but cannot obtain DHCP leases.
- DHCP or VLAN configuration appears incorrect.
- Wireless coverage is consistently poor.
- Access-point or controller investigation is required.
- The adapter repeatedly disappears.
- Manufacturer diagnostics report hardware failure.
- Wi-Fi failures affect one laptop model or driver version.
- Network policy or managed profiles require administrator investigation.

Include:

```text
Computer:
User:
Location:
SSID:
BSSID:
Signal:
Channel:
Radio type:
Authentication:
Adapter:
Driver version:
IP address:
Gateway:
DNS:
Error:
Failure time:
Wireless report:
Other-device result:
```

---

# Ticket Documentation Template

```text
Issue:
User reported [cannot see Wi-Fi / cannot connect / no internet /
intermittent disconnects].

Computer:
User:
Location:

Wireless network:
SSID:
BSSID:
Signal:
Channel:
Radio type:
Authentication:

Adapter:
Model:
Device Manager status:
Driver provider:
Driver version:
Driver date:

IP configuration:
IPv4 address:
Default gateway:
DHCP server:
DNS servers:

Scope testing:
Other users:
Other device:
Ethernet:
Mobile hotspot:
Different location:

Logs:
WLAN AutoConfig event:
Wireless report finding:
Failure time:

Troubleshooting performed:
-
-
-

Root cause:
[Confirmed cause or evidence-based conclusion.]

Resolution:
[Action performed.]

Verification:
Connected to the expected SSID, obtained valid IP configuration,
tested gateway and DNS connectivity, and successfully completed the
user's original workflow.

Escalation:
[If applicable.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed exact wireless symptom
- [ ] Identified failure stage
- [ ] Checked Wi-Fi and Airplane mode
- [ ] Checked wireless adapter
- [ ] Checked Device Manager
- [ ] Recorded driver version
- [ ] Checked WLAN AutoConfig
- [ ] Ran `netsh wlan show interfaces`
- [ ] Ran `netsh wlan show drivers`
- [ ] Checked visible SSIDs and BSSIDs
- [ ] Checked signal and channel
- [ ] Confirmed correct SSID
- [ ] Reviewed wireless profile
- [ ] Recreated profile only when justified
- [ ] Investigated authentication
- [ ] Checked date and time
- [ ] Ran `ipconfig /all`
- [ ] Checked for `169.254.x.x`
- [ ] Tested gateway
- [ ] Tested DNS
- [ ] Compared Wi-Fi with Ethernet
- [ ] Tested another approved network when appropriate
- [ ] Tested another device
- [ ] Generated wireless report
- [ ] Reviewed WLAN AutoConfig events
- [ ] Checked recent driver changes
- [ ] Considered power-management behavior
- [ ] Checked Windows and firmware changes
- [ ] Investigated roaming or signal conditions
- [ ] Checked VPN and proxy
- [ ] Used stack/network reset only as later-stage remediation
- [ ] Verified reconnection
- [ ] Tested sleep/wake when relevant
- [ ] Documented root cause
