# ⚠️ Duplicate IP Address Troubleshooting

## Overview

Use this runbook when Windows reports an IP address conflict or when network connectivity becomes unreliable because multiple devices may be using the same IPv4 address.

Common symptoms include:

- Windows reports an IP address conflict
- Network works intermittently
- Connectivity disappears when another device comes online
- A static-IP device becomes unreachable
- ARP entries unexpectedly change
- Two devices appear to respond for the same address

> **Troubleshooting principle:** Do not solve an IP conflict by assigning a random static address. Determine whether DHCP, a static configuration, or an incorrect reservation created the conflict.

---

# 1. Record the Current Configuration

Run:

```powershell
ipconfig /all
```

Record:

```text
IPv4 address:
Subnet:
Default gateway:
DHCP enabled:
DHCP server:
MAC address:
Lease obtained:
Lease expires:
```

---

# 2. Determine DHCP vs Static

Check:

```text
DHCP Enabled
```

If:

```text
Yes
```

the address was probably assigned through DHCP.

If:

```text
No
```

determine whether the static configuration is intentional.

Do not change an intentionally static business device without understanding why it uses that address.

---

# 3. Record the MAC Address

Run:

```powershell
Get-NetAdapter |
    Select-Object Name, Status, MacAddress
```

Record the MAC address of the affected adapter.

This can be compared with:

- DHCP lease information
- ARP tables
- Switch information
- The suspected conflicting device

---

# 4. Check the ARP Table

Run:

```powershell
arp -a
```

or:

```powershell
Get-NetNeighbor -AddressFamily IPv4
```

Locate the affected IP address.

Record the MAC address associated with it.

Example:

```text
IP:
10.20.30.45

MAC:
00-11-22-33-44-55
```

Compare this MAC with the affected computer.

---

# 5. Disconnect the Affected Device

When practical, disconnect the affected computer from the network.

From another device, test:

```text
ping <affected-IP>
```

If the affected computer is disconnected but the IP still responds, another device may be using the same address.

This is strong evidence of a duplicate address.

Remember that ping may be blocked, so combine this test with ARP or infrastructure information.

---

# 6. Clear and Recheck ARP When Appropriate

To remove a stale ARP entry:

```powershell
arp -d *
```

Administrator privileges may be required.

Then communicate with the suspected address again and check:

```powershell
arp -a
```

Do not treat clearing ARP as the resolution.

It only forces the computer to relearn address-to-MAC mappings.

---

# 7. Renew a DHCP Address

For a DHCP client, when safe:

```powershell
ipconfig /release
```

Then:

```powershell
ipconfig /renew
```

Check:

```powershell
ipconfig /all
```

> Do not use `/release` casually during remote support because it may disconnect your session.

If DHCP assigns a different valid address and the problem disappears, investigate why the original address was duplicated.

---

# 8. Investigate Static Addresses

Common cause:

```text
DHCP scope:
10.20.30.20 - 10.20.30.200

Static device:
10.20.30.45
```

If `.45` is also available to DHCP, DHCP may assign it to another client.

Static devices should use addressing coordinated with the organization’s DHCP/IP-management design.

Potential fixes include:

- Move static address outside dynamic pool
- Create appropriate DHCP reservation
- Correct incorrect static configuration

These changes should be handled by the network administrator.

---

# 9. Check DHCP Reservations

If the organization uses DHCP reservations, compare:

```text
Reserved IP
Reserved MAC address
Actual device MAC
```

A reservation associated with the wrong MAC address can create confusing behavior.

---

# 10. Determine the Root Cause

Example:

```text
Workstation:
DHCP client

Assigned IP:
10.20.30.45

Printer:
Statically configured as 10.20.30.45

Result:
Both devices were using the same address.
```

Root cause:

```text
Static printer address overlapped the DHCP pool.
```

---

# 11. Verify

After remediation:

```powershell
ipconfig /all
```

Then:

```text
ping <default-gateway>
```

Check:

```powershell
arp -a
```

Confirm:

- Device has expected IP
- No conflict warning appears
- Gateway works
- Connectivity remains stable
- Conflicting device remains accessible

---

# Escalation Criteria

Escalate when:

- DHCP scope/reservation requires modification
- Static-IP inventory requires investigation
- Switch MAC tables are required
- Conflict repeatedly returns
- Multiple devices are affected
- Network infrastructure access is required

---

# Quick Checklist

- [ ] Recorded affected IP
- [ ] Recorded MAC address
- [ ] Determined DHCP vs static
- [ ] Checked ARP
- [ ] Tested with affected device disconnected
- [ ] Renewed DHCP lease when appropriate
- [ ] Checked for static overlap
- [ ] Checked reservation when applicable
- [ ] Confirmed new IP configuration
- [ ] Verified stable connectivity
- [ ] Documented root cause
