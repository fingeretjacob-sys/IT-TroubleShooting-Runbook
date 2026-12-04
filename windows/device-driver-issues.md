# ⚙️ Device Driver Issues Troubleshooting

## Overview

Use this runbook when hardware is detected by Windows but is not functioning correctly, disappears intermittently, produces a Device Manager warning, or begins malfunctioning after a driver or Windows update.

Examples include:

- Network adapter not working
- Display problems
- Audio device missing
- Webcam not detected
- USB device malfunctioning
- Bluetooth unavailable
- Docking station problems
- Storage controller errors
- Device Manager warning symbols
- Device stops working after an update

The objective is to determine whether the problem is caused by:

- Missing driver
- Corrupted driver
- Incorrect driver
- Outdated driver
- Incompatible driver
- Failed driver update
- Device configuration
- Firmware
- Windows
- Physical hardware

> **Troubleshooting principle:** Identify the device, driver version, Device Manager status, and recent changes before updating or removing anything.

---

# 1. Confirm the Problem

Ask the user:

- Which device is not working?
- When did the issue begin?
- Did the device work previously?
- Did Windows Update recently run?
- Was a driver recently installed?
- Was BIOS or firmware updated?
- Is the problem constant or intermittent?
- Does restarting temporarily fix it?
- Is the device internal or external?
- Does the device work on another computer?
- Does another known-good device work on this computer?

Record:

```text
Device:
Manufacturer:
Issue:
Issue started:
Previously working:
Recent driver change:
Recent Windows update:
Recent firmware change:
Recent hardware change:
```

---

# 2. Determine the Scope

Before changing drivers, determine whether the problem follows:

```text
Device
Computer
Port
Cable
Dock
User
Operating system
```

Example:

```text
USB headset fails on Laptop A
        ↓
Test headset on Laptop B
        ↓
Headset works
        ↓
Investigate Laptop A
```

Or:

```text
Headset fails on Laptop A
        ↓
Headset fails on Laptop B
        ↓
Known-good headset works
        ↓
Investigate original headset
```

This helps prevent unnecessary driver changes.

---

# 3. Restart the Computer

If appropriate, restart Windows:

```text
Start
→ Power
→ Restart
```

This can resolve:

- Driver initialization problems
- Device enumeration problems
- Temporary resource conflicts
- Drivers remaining loaded in memory

For example, Microsoft documents Device Manager **Code 38** as a condition where a previous instance of the driver remains in memory, with restarting Windows as the recommended resolution. 【2-c047c8】

If the problem returns after restart, continue troubleshooting.

---

# 4. Open Device Manager

Run:

```text
devmgmt.msc
```

or:

```text
Start
→ Device Manager
```

Locate the affected hardware.

Look for:

```text
Yellow warning symbol
Unknown device
Disabled device
Missing device
Duplicate device
Unexpected device category
```

Open:

```text
Device
→ Properties
→ General
```

Check:

```text
Device status
```

Microsoft exposes Device Manager error codes in this Device Status field. 【2-c047c8】

Record:

```text
Device name:
Device status:
Error code:
Device category:
```

---

# 5. Understand Common Device Manager Codes

Common examples include:

| Code | General direction |
|---|---|
| Code 1 | Driver missing or incorrectly configured |
| Code 3 | Driver/resource problem |
| Code 18 | Driver should be reinstalled |
| Code 22 | Device is disabled |
| Code 28 | Drivers are not installed |
| Code 31 | Windows cannot load required drivers |
| Code 37 | Driver initialization failed |
| Code 38 | Previous driver instance remains loaded |
| Code 39 | Driver may be corrupted or missing |
| Code 43 | Device/driver reported a failure |

Microsoft specifically recommends reinstalling the driver for several of these errors, including Codes 18, 28, 37, and 39. 【2-c047c8】

Do not treat every yellow warning symbol the same way.

Record the actual code.

---

# 6. Check Driver Information

In Device Manager:

```text
Device
→ Properties
→ Driver
```

Record:

```text
Driver Provider:
Driver Date:
Driver Version:
Digital Signer:
```

This information becomes important when comparing:

```text
Working driver
vs.
Problem driver
```

Especially document the version before:

```text
Updating
Rolling back
Uninstalling
Reinstalling
```

---

# 7. Inspect Drivers with PowerShell

List installed signed drivers:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
    Select-Object `
        DeviceName,
        DriverProviderName,
        DriverVersion,
        DriverDate
```

Sort by driver date:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
    Where-Object DriverDate |
    Sort-Object DriverDate -Descending |
    Select-Object -First 30 `
        DeviceName,
        DriverProviderName,
        DriverVersion,
        DriverDate
```

This can help identify recently changed drivers.

---

# 8. Check Plug-and-Play Devices

PowerShell can display Plug-and-Play device status:

```powershell
Get-PnpDevice |
    Select-Object Status, Class, FriendlyName, InstanceId
```

Look for devices that do not report normal status.

Example:

```powershell
Get-PnpDevice |
    Where-Object Status -ne 'OK' |
    Select-Object Status, Class, FriendlyName, InstanceId
```

This is particularly helpful when several devices have warnings.

---

# 9. Identify Unknown Hardware

For an unknown device:

```text
Device Manager
→ Device
→ Properties
→ Details
```

Select:

```text
Hardware Ids
```

You may see identifiers similar to:

```text
PCI\VEN_8086&DEV_XXXX
```

or:

```text
USB\VID_XXXX&PID_XXXX
```

These identify the hardware vendor and device.

Use the hardware ID to determine which approved driver package the device requires.

Do not install a random driver simply because its description sounds similar.

---

# 10. Check Windows Update

Windows Update is the normal source for many Windows hardware drivers. 【1-779b32】

Open:

```text
Settings
→ Windows Update
```

Check:

```text
Check for updates
```

Also review:

```text
Windows Update
→ Advanced options
→ Optional updates
```

when driver updates are available there.

Record any driver installed around the time the issue started.

---

# 11. Update the Driver

In Device Manager:

```text
Device
→ Properties
→ Driver
→ Update Driver
```

Windows can search for an updated driver.

Microsoft also recommends checking the hardware manufacturer's driver when Windows cannot locate an appropriate newer driver. 【1-779b32】【3-d12953】

For business hardware, prefer approved sources such as:

```text
Dell
HP
Lenovo
Intel
AMD
NVIDIA
Microsoft
```

or your organization's deployment system.

Avoid third-party driver-download websites.

---

# 12. Restart and Test

After updating a driver:

```text
Restart Windows
        ↓
Test affected device
        ↓
Reproduce original problem
```

Then check Device Manager again.

You want:

```text
Device status:
This device is working properly.
```

Do not assume installation success means the issue is resolved.

Test the actual device function.

---

# 13. Roll Back a Driver

If the problem began immediately after a driver update, rolling back may be appropriate.

Open:

```text
Device Manager
→ Device
→ Properties
→ Driver
→ Roll Back Driver
```

Microsoft specifically supports driver rollback when a recent driver update introduced the problem. 【1-779b32】【4-45b861】

Then:

```text
Restart
      ↓
Test
```

Document:

```text
Problem driver:
Version:

Rolled-back driver:
Version:
```

This provides strong evidence if functionality returns after the rollback.

---

# 14. Reinstall the Driver

When the driver appears damaged or incorrectly configured:

```text
Device Manager
→ Device
→ Uninstall device
```

Restart Windows.

Windows will attempt to reinstall the driver after restart. Microsoft documents this as a supported driver-reinstallation workflow. 【1-779b32】

If Windows does not reinstall the correct driver:

```text
Install approved manufacturer driver
```

then retest.

---

# 15. Be Careful with "Delete the Driver"

During device removal, Windows may provide an option to remove the driver package.

Do not select this casually.

There is a difference between:

```text
Uninstall device
```

and removing the driver package from Windows.

Before completely removing a driver package, verify:

- You have the approved replacement driver.
- You know the device model.
- You understand the impact.
- The computer will remain usable after removal.

This is particularly important for:

```text
Network adapters
Storage controllers
Graphics adapters
USB controllers
```

---

# 16. Check Recently Installed Drivers

If the issue began recently, compare:

```text
When problem started
        ↓
Driver date/version
        ↓
Windows Update history
        ↓
Recent software installation
```

A driver installed immediately before the problem is meaningful evidence.

However:

```text
Recent driver ≠ automatically bad driver
```

Verify by:

```text
Rollback
        ↓
Restart
        ↓
Retest
```

---

# 17. Check Event Viewer

Open:

```text
eventvwr.msc
```

Review:

```text
Windows Logs
→ System
```

Look around the time the device stopped working.

Investigate events involving:

```text
Kernel-PnP
DriverFrameworks
Display
Disk
Network adapter
USB
Bluetooth
Storage controller
```

Record:

```text
Time:
Provider:
Event ID:
Message:
Device:
```

Correlate the timestamps with the user's symptoms.

---

# 18. Check Device Installation Logs

Windows records detailed device and driver installation information.

A useful log is:

```text
C:\Windows\INF\setupapi.dev.log
```

This can contain information about:

```text
Driver package installation
Device matching
Driver Store activity
Failed installations
Driver versions
```

Microsoft also uses SetupAPI device logs when diagnosing driver installation failures. 【5-cb50f5】

Search for:

```text
Device name
Hardware ID
Driver INF
Failure timestamp
```

This is particularly useful when Device Manager does not explain why a driver installation failed.

---

# 19. Check the Driver Store

Use:

```powershell
pnputil /enum-drivers
```

This displays third-party driver packages in the Windows Driver Store.

Information may include:

```text
Published name
Original name
Provider
Class
Driver version/date
Signer
```

Example:

```text
Published Name: oem42.inf
Original Name: drivername.inf
Provider Name: Vendor
```

This can help determine which driver packages are actually available on the machine.

Use caution when modifying the Driver Store.

---

# 20. Check BIOS and Firmware

Some apparent driver problems are actually firmware compatibility issues.

Check BIOS information:

```powershell
Get-CimInstance Win32_BIOS |
    Select-Object `
        Manufacturer,
        SMBIOSBIOSVersion,
        ReleaseDate
```

Firmware is especially relevant for:

```text
USB-C
Thunderbolt
Docking
Graphics
Storage
Power management
Bluetooth
Wi-Fi
```

Windows can also surface some firmware devices through Device Manager, and Microsoft notes that firmware-update failures can present a warning symbol and error information in device properties. 【3-d12953】

Use manufacturer-approved firmware.

---

# 21. Test Without the Dock or Peripheral

For external devices:

```text
Laptop
 ↓
Dock
 ↓
Monitor / Ethernet / USB
```

remove the dock from the equation.

Example:

```text
Ethernet through dock fails
        ↓
Laptop Wi-Fi works
        ↓
Direct Ethernet adapter works
        ↓
Dock Ethernet fails
```

Investigate:

```text
Dock
Dock driver
Dock firmware
USB-C / Thunderbolt
```

rather than assuming Windows networking is broken.

---

# 22. Test Known-Good Hardware

When possible:

```text
Problem device
        ↓
Test another computer
```

and:

```text
Known-good device
        ↓
Test affected computer
```

This helps isolate:

```text
Hardware
vs.
Windows/driver
```

Example:

```text
Known-good USB mouse fails on the same USB port
```

suggests the problem may involve:

```text
USB port
USB controller
Driver
Hardware
```

rather than the original mouse.

---

# 23. Driver Problems and BSODs

A faulty kernel-mode driver can cause:

```text
Blue screens
System freezes
Unexpected restarts
Startup failures
```

If the computer is blue-screening, follow:

```text
windows/blue-screen-bsod.md
```

Look for:

```text
BugCheck code
Memory dump
MODULE_NAME
IMAGE_NAME
Driver version
```

Microsoft's advanced stop-error guidance recommends investigating the specific driver when crash evidence points toward one, along with Windows updates, BIOS/firmware, and relevant hardware testing. 【6-359953】

---

# 24. Driver Problems and Windows Startup

If a driver prevents Windows from starting normally:

```text
Normal boot fails
        ↓
Safe Mode works
```

the driver becomes a strong investigation target.

Follow:

```text
windows/boot-startup-issues.md
```

Safe Mode can allow you to:

```text
Roll back driver
Uninstall driver
Remove problematic software
```

and then attempt normal startup again.

---

# 25. Apply the Appropriate Resolution

Possible resolutions include:

### Missing driver

```text
Install approved driver.
```

### Corrupt driver

```text
Uninstall and reinstall driver.
```

### Problem after driver update

```text
Roll back driver.
```

### Outdated driver

```text
Update from Windows Update or approved manufacturer source.
```

### Firmware compatibility issue

```text
Update approved BIOS/device firmware.
```

### Physical device failure

```text
Replace device or escalate for hardware service.
```

### Unknown device

```text
Identify hardware ID and install correct approved package.
```

---

# 26. Verify the Resolution

After remediation:

1. Restart Windows.
2. Open Device Manager.
3. Confirm no warning icon remains.
4. Check Device Status.
5. Verify the expected driver version.
6. Test the actual hardware.
7. Repeat the action that originally failed.
8. Check for new Event Viewer errors.
9. Confirm with the user.

Example:

```text
Original problem:
Wi-Fi adapter disappeared intermittently.

Resolution:
Rolled back recently installed wireless driver.

Verification:
Restarted laptop twice.
Wi-Fi adapter remained visible in Device Manager.
Connected successfully to Wi-Fi.
Maintained connectivity during testing.
No additional driver errors recorded.
```

---

# Determine the Root Cause

Good documentation:

```text
Root cause:
Wireless adapter issue began after driver version X was installed.
Rolling back to driver version Y restored normal operation.
```

Not:

```text
Updated some drivers and rebooted.
Seems fixed.
```

The goal is to connect:

```text
Symptom
   ↓
Evidence
   ↓
Driver/device
   ↓
Change
   ↓
Result
```

---

# Escalation Criteria

Escalate when:

- Device remains unavailable after reinstalling the approved driver.
- Manufacturer hardware diagnostics fail.
- Device repeatedly disappears from Device Manager.
- Firmware update fails.
- Storage-controller problems are present.
- Network driver failure prevents required connectivity.
- Driver repeatedly produces BSODs.
- Multiple computers experience the same driver issue.
- The required driver is unavailable.
- Hardware replacement is required.
- BIOS or firmware remediation requires another support team.

Include:

```text
Device name
Hardware ID
Device Manager error code
Driver version
Driver provider
Driver date
Event Viewer findings
SetupAPI findings
Troubleshooting performed
```

---

# Ticket Documentation Template

```text
Issue:
User reported [device] was not functioning correctly.

Device:
Manufacturer:
Model:
Hardware ID:

Device Manager:
Status:
Error code:

Original driver:
Provider:
Version:
Date:

Recent changes:
Windows update:
Driver update:
Firmware:
Hardware:

Troubleshooting performed:
-
-
-

Event Viewer:
Provider:
Event ID:
Message:

Resolution:
[Updated / rolled back / reinstalled driver / hardware replacement]

Final driver:
Provider:
Version:
Date:

Verification:
Restarted device and tested [hardware/function].
Device Manager reported normal status and the original issue could
not be reproduced.

Root cause:
[Confirmed cause or evidence-based theory.]

Escalation:
[If applicable.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed affected device
- [ ] Determined whether issue follows device or computer
- [ ] Restarted Windows
- [ ] Checked Device Manager
- [ ] Recorded Device Manager error code
- [ ] Recorded driver provider/version/date
- [ ] Checked device with PowerShell
- [ ] Retrieved hardware ID when necessary
- [ ] Checked Windows Update
- [ ] Checked Optional Updates when appropriate
- [ ] Updated driver when justified
- [ ] Rolled back recent problematic driver when justified
- [ ] Reinstalled corrupted/missing driver when justified
- [ ] Reviewed Event Viewer
- [ ] Reviewed SetupAPI log when needed
- [ ] Checked Driver Store when needed
- [ ] Checked BIOS/firmware
- [ ] Tested without dock/peripheral when appropriate
- [ ] Tested known-good hardware when possible
- [ ] Considered BSOD/startup relationship
- [ ] Restarted after remediation
- [ ] Verified actual device functionality
- [ ] Documented root cause
