# 🔌 Network Adapter Troubleshooting

## Overview

Use this runbook when a Windows Ethernet or Wi-Fi adapter is missing, disabled, malfunctioning, or unable to maintain connectivity.

Possible causes include:

- Disabled adapter
- Driver problem
- Device Manager error
- Power management
- Dock
- USB Ethernet adapter
- BIOS/UEFI setting
- Windows networking configuration
- Hardware failure

---

# 1. Check the Adapter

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

Look for:

```text
Up
Disconnected
Disabled
Not Present
```

---

# 2. Check Device Manager

Run:

```text
devmgmt.msc
```

Expand:

```text
Network adapters
```

Check for:

- Missing adapter
- Yellow warning
- Disabled adapter
- Unknown device

Open:

```text
Adapter
→ Properties
→ General
```

Record:

```text
Device status:
Error code:
```

---

# 3. Check the Driver

Under:

```text
Properties
→ Driver
```

record:

```text
Provider:
Version:
Date:
```

PowerShell:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
    Where-Object DeviceClass -eq 'NET' |
    Select-Object `
        DeviceName,
        DriverProviderName,
        DriverVersion,
        DriverDate
```

---

# 4. Enable a Disabled Adapter

List adapters:

```powershell
Get-NetAdapter
```

If an adapter is intentionally supposed to be active but is disabled:

```powershell
Enable-NetAdapter -Name 'Wi-Fi'
```

or:

```powershell
Enable-NetAdapter -Name 'Ethernet'
```

Do not enable intentionally disabled corporate or virtual adapters without understanding their purpose.

---

# 5. Reset the Adapter

When appropriate:

```powershell
Disable-NetAdapter -Name 'Wi-Fi' -Confirm:$false
```

Then:

```powershell
Enable-NetAdapter -Name 'Wi-Fi'
```

> Doing this to the adapter carrying your remote-support session will disconnect you.

---

# 6. Check IP Configuration

Run:

```powershell
Get-NetIPConfiguration
```

Then:

```powershell
ipconfig /all
```

Check:

```text
IP
Gateway
DHCP
DNS
```

If the adapter works but has `169.254.x.x`, follow:

```text
networking/dhcp-ip-address.md
```

---

# 7. Check Physical Link

Ethernet:

```text
Cable
Dock
Wall jack
Switch port
USB Ethernet adapter
```

Check:

```powershell
Get-NetAdapter |
    Select-Object Name, Status, LinkSpeed
```

Test a known-good cable and approved port.

---

# 8. Check Wi-Fi

For wireless adapters:

```powershell
netsh wlan show interfaces
```

If the Wi-Fi adapter is present but wireless connectivity is failing, follow:

```text
networking/wifi-connectivity.md
```

---

# 9. Update, Roll Back, or Reinstall Driver

If the issue began after a driver update:

```text
Device Manager
→ Network adapter
→ Properties
→ Driver
→ Roll Back Driver
```

For corruption:

```text
Uninstall device
→ Restart Windows
```

Then allow Windows or the approved management system to reinstall the driver.

Use:

```text
windows/device-driver-issues.md
```

for deeper driver investigation.

---

# 10. Check Power Management

Open:

```text
Device Manager
→ Network adapter
→ Properties
→ Power Management
```

If failures occur after sleep, investigate:

```text
Driver
Power management
BIOS
Firmware
Dock
```

Do not immediately change managed settings.

---

# 11. Check Dock/USB-C

If Ethernet is provided by a dock:

```text
Laptop
 ↓
USB-C
 ↓
Dock
 ↓
Ethernet
```

Compare dock Ethernet against:

```text
Wi-Fi
Direct Ethernet
Another dock
```

If only dock Ethernet fails, investigate the dock rather than Windows networking generally.

---

# 12. Verify

Confirm:

```powershell
Get-NetAdapter
```

Then:

```powershell
ipconfig /all
```

Test:

```text
Gateway
DNS
Required service
```

The adapter should remain visible and connected after restart and, where relevant, sleep/wake.

---

# Quick Checklist

- [ ] Checked adapter status
- [ ] Checked Device Manager
- [ ] Recorded error code
- [ ] Recorded driver
- [ ] Checked physical link
- [ ] Checked IP configuration
- [ ] Tested cable/port
- [ ] Tested without dock
- [ ] Checked power-management pattern
- [ ] Updated/rolled back driver only when justified
- [ ] Restarted
- [ ] Verified adapter remains stable
