# 🚀 Windows Boot & Startup Issues

## Overview

Use this runbook when a Windows computer cannot start normally.

Common symptoms include:

- Computer powers on but Windows does not load
- Black screen during startup
- Windows logo appears but startup freezes
- Automatic Repair repeatedly appears
- Computer enters a restart loop
- Windows boots only into recovery
- Boot device or operating system errors appear
- Windows starts in Safe Mode but not normally
- Startup Repair repeatedly fails

The objective is to determine **where the startup process is failing** before attempting repairs.

> **Important:** Start with the least destructive troubleshooting option. Protect user data and verify the BitLocker recovery key is available before performing advanced recovery operations.

---

# 1. Confirm the Exact Symptom

Ask the user:

- What happens after pressing the power button?
- Does the manufacturer's logo appear?
- Does the Windows logo appear?
- Does the spinning loading indicator appear?
- Is there an error message?
- Does the computer automatically restart?
- Does Windows enter Automatic Repair?
- Does the BitLocker recovery screen appear?
- Did the problem begin after an update?
- Was software or a driver recently installed?
- Was BIOS or firmware recently updated?
- Was hardware recently replaced?
- Was the computer dropped or physically damaged?

Record:

```text
Device:
User:
Issue started:
Last known successful boot:
Error message:
Startup stage reached:
Recent Windows update:
Recent driver change:
Recent firmware change:
Recent hardware change:
BitLocker enabled:
```

---

# 2. Identify How Far the Computer Gets

Think of Windows startup in stages:

```text
POWER
  ↓
BIOS / UEFI
  ↓
Boot device detected
  ↓
Windows Boot Manager
  ↓
Windows Loader
  ↓
Windows kernel
  ↓
Sign-in screen
  ↓
Desktop
```

The point where startup stops gives you an important clue.

---

## No Manufacturer Logo

Possible direction:

```text
Power
System board
Display
RAM
Firmware
Hardware
```

This may not be a Windows problem at all.

---

## Manufacturer Logo Appears but Windows Never Starts

Possible direction:

```text
Boot device
SSD/NVMe
UEFI configuration
Windows Boot Manager
Boot configuration
```

---

## Windows Logo Appears but System Freezes

Possible direction:

```text
Driver
Windows update
System files
Storage
Windows kernel
```

---

## Sign-In Screen Appears

Windows itself successfully booted much further.

Investigate:

```text
User profile
Startup applications
Authentication
Explorer
Group Policy
Network dependencies
```

rather than immediately repairing the Windows boot loader.

---

# 3. Disconnect Unnecessary Hardware

Shut the computer down.

Disconnect unnecessary peripherals:

```text
Dock
USB storage
External monitors
USB adapters
Webcams
Printers
Nonessential USB devices
```

Leave connected only what is necessary.

Then start the computer again.

If Windows now boots normally, reconnect devices individually and test.

Example:

```text
Fails with dock
      ↓
Boots without dock
      ↓
Investigate:

Dock firmware
USB-C / Thunderbolt
Graphics driver
Power delivery
Dock hardware
```

---

# 4. Check BIOS / UEFI

Enter the manufacturer's BIOS/UEFI interface.

Common keys include:

```text
F2
F10
F12
Delete
Esc
```

The exact key depends on the manufacturer.

Check whether the internal storage device is detected.

Look for the:

```text
SSD
NVMe drive
Windows Boot Manager
```

If the system drive is **not detected in BIOS/UEFI**, stop Windows-level troubleshooting.

Possible causes include:

```text
Failed SSD
Loose connection
Storage controller issue
System-board problem
Firmware problem
```

Run manufacturer hardware diagnostics.

---

# 5. Check the Boot Order

In BIOS/UEFI, confirm the expected Windows boot entry exists.

On a typical modern UEFI Windows system, you may see:

```text
Windows Boot Manager
```

Ensure the machine is not unexpectedly attempting to boot from:

```text
USB
Network/PXE
External drive
Incorrect internal drive
```

Do not randomly change:

```text
UEFI/Legacy mode
Secure Boot
TPM
SATA controller mode
```

Changing these settings can create additional startup problems and may trigger BitLocker recovery.

---

# 6. Check BitLocker Before Recovery Work

If BitLocker is enabled, make sure the recovery information is available before performing recovery operations.

If the computer requests a recovery key, follow:

```text
windows/bitlocker-recovery.md
```

Do not:

```text
Clear TPM
Disable Secure Boot
Change firmware security settings
```

simply to bypass the recovery screen.

---

# 7. Enter Windows Recovery Environment

Windows Recovery Environment is abbreviated:

```text
WinRE
```

Windows may automatically enter WinRE after repeated boot failures.

You may see:

```text
Automatic Repair
```

followed by:

```text
Advanced options
```

The recovery environment contains tools including:

```text
Startup Repair
Startup Settings
System Restore
Uninstall Updates
Command Prompt
Reset this PC
```

---

# 8. Run Startup Repair

In WinRE:

```text
Troubleshoot
→ Advanced options
→ Startup Repair
```

Allow Windows to diagnose the startup problem.

Startup Repair may attempt to repair problems involving startup files and boot configuration.

After Startup Repair finishes:

```text
Restart
      ↓
Attempt normal boot
```

If Windows starts, verify system stability before closing the issue.

If Startup Repair fails, continue gathering evidence.

---

# 9. Review the Startup Repair Log

Startup Repair generates a diagnostic log.

Common location:

```text
C:\Windows\System32\LogFiles\Srt\SrtTrail.txt
```

From WinRE Command Prompt, remember that the Windows partition may not be `C:`.

Determine the Windows drive first.

For example:

```cmd
diskpart
```

Then:

```cmd
list volume
```

Exit DiskPart:

```cmd
exit
```

Find the volume containing:

```text
Windows
Program Files
Users
```

For example, if Windows is mounted as `D:` in WinRE:

```cmd
type D:\Windows\System32\LogFiles\Srt\SrtTrail.txt
```

Look for:

```text
Startup Repair result
Boot-related failure
Corrupted file
Disk problems
Repair attempted
```

---

# 10. Start Windows in Safe Mode

From WinRE:

```text
Troubleshoot
→ Advanced options
→ Startup Settings
→ Restart
```

Then select:

```text
4 - Safe Mode
```

or when networking is required:

```text
5 - Safe Mode with Networking
```

Safe Mode loads Windows with a limited set of drivers and services.

---

# 11. Interpret the Safe Mode Test

## Safe Mode Works

If:

```text
Normal boot fails
      ↓
Safe Mode works
```

investigate:

```text
Drivers
Startup applications
Third-party services
Recently installed software
Security software
```

Basic Windows functionality is working.

---

## Safe Mode Also Fails

Investigate more deeply:

```text
Windows system files
Boot configuration
Storage
Windows update
Hardware
```

Safe Mode is an **isolation test**, not the final fix.

---

# 12. Check Recent Drivers

If Safe Mode works and the issue began after a driver change, open:

```text
Device Manager
```

using:

```text
devmgmt.msc
```

Investigate recently changed:

```text
Graphics drivers
Storage drivers
Network drivers
Dock drivers
USB controllers
```

Possible remediation:

```text
Update driver
Reinstall driver
Roll back driver
```

Use the manufacturer's approved driver.

Do not use third-party "driver updater" utilities.

---

# 13. Check Startup Applications

If Windows starts in Safe Mode:

```text
Task Manager
→ Startup apps
```

Review recently added applications.

Also check:

```text
Settings
→ Apps
→ Startup
```

Look for software installed around the time startup problems began.

Disable only nonessential applications during isolation testing.

Do not disable:

```text
Endpoint security
Device management
Encryption software
Required VPN software
Corporate agents
```

without approval.

---

# 14. Check Recent Windows Updates

If startup failure began immediately after an update, use WinRE:

```text
Troubleshoot
→ Advanced options
→ Uninstall Updates
```

Options may include:

```text
Uninstall latest quality update
```

or:

```text
Uninstall latest feature update
```

Start with the option that corresponds to the known change.

Do not uninstall updates simply because one exists. Establish a reasonable timeline first.

Refer to:

```text
windows/windows-updates.md
```

for detailed update troubleshooting.

---

# 15. Use System Restore

If a restore point exists from before the startup problem:

```text
WinRE
→ Troubleshoot
→ Advanced options
→ System Restore
```

Choose an appropriate restore point.

System Restore can roll back changes involving:

```text
System files
Registry
Drivers
Installed applications
System configuration
```

while generally leaving personal files untouched.

Review the affected applications before proceeding.

---

# 16. Check the Windows Volume

From WinRE:

```text
Troubleshoot
→ Advanced options
→ Command Prompt
```

The normal Windows `C:` drive may use another letter inside WinRE.

Use:

```cmd
diskpart
list volume
exit
```

Then inspect likely volumes:

```cmd
dir C:\
```

```cmd
dir D:\
```

You are looking for:

```text
Windows
Users
Program Files
```

Assume for the following examples that Windows was identified as:

```text
D:
```

Replace `D:` with the actual drive letter.

---

# 17. Check the File System

Run:

```cmd
chkdsk D: /f
```

This checks the Windows volume and attempts to repair file-system errors.

Record the final result.

If CHKDSK reports:

```text
Bad sectors
Unrecoverable errors
Repeated file-system corruption
```

investigate the physical storage device.

Do not repeatedly repair a drive that may be failing.

Protect important user data and escalate when hardware failure is suspected.

---

# 18. Check Windows System Files Offline

If Windows cannot boot normally, System File Checker can be run against the offline Windows installation.

Example:

```cmd
sfc /scannow /offbootdir=D:\ /offwindir=D:\Windows
```

Replace `D:` with the actual Windows volume.

Record whether SFC reports:

```text
No integrity violations
```

```text
Corrupted files successfully repaired
```

or:

```text
Corrupted files could not be repaired
```

Restart and test after successful repairs.

---

# 19. Check the Windows Image

When appropriate, Windows system-image repair can also be performed against the offline Windows installation.

Example:

```cmd
DISM /Image:D:\ /Cleanup-Image /RestoreHealth
```

Replace `D:` with the correct Windows volume.

If DISM reports errors that it cannot repair, document the exact message before moving to more destructive recovery options.

---

# 20. Investigate Boot Configuration Errors

Some startup failures explicitly reference:

```text
Boot Configuration Data
BCD
BOOTMGR
Operating system not found
Boot device
```

Examples of boot configuration commands include:

```cmd
bootrec /scanos
```

and:

```cmd
bootrec /rebuildbcd
```

These are **advanced recovery commands**.

Do not rebuild the BCD merely because Windows will not start.

Use these commands when the evidence actually points toward Boot Manager or BCD corruption.

Incorrectly modifying the boot configuration can make the system less bootable.

---

# 21. Check Storage Hardware

If the computer:

```text
Cannot consistently detect the SSD
Freezes during boot
Reports disk errors
Fails CHKDSK
Cannot read Windows files
```

run manufacturer hardware diagnostics.

Test:

```text
SSD/NVMe
Memory
CPU
System board
```

Record:

```text
Test:
Result:
Error code:
Validation code:
```

If storage diagnostics fail:

```text
STOP software repair
        ↓
Protect user data
        ↓
Document diagnostic code
        ↓
Escalate for hardware replacement
```

---

# 22. Test the Memory

Unstable RAM can also prevent Windows from starting reliably.

If Windows is accessible:

```text
mdsched.exe
```

Otherwise use the manufacturer's preboot hardware diagnostics when available.

Investigate memory when you see:

```text
Random startup failures
Different BSOD codes
Freezing during startup
Memory diagnostic errors
Hardware diagnostic failures
```

---

# 23. Check for a Restart Loop

A restart loop may look like:

```text
Power on
   ↓
Windows logo
   ↓
Failure
   ↓
Restart
   ↓
Windows logo
   ↓
Failure
```

Potential areas include:

```text
Failed update
Driver
BSOD
System-file corruption
Storage
Hardware
```

If a blue screen occurs during the loop, follow:

```text
windows/blue-screen-bsod.md
```

Check:

```text
Stop code
Event ID 1001
Memory dump
Driver/module
```

before treating it as a generic boot problem.

---

# 24. Determine the Root Cause

Avoid documenting:

```text
Windows wouldn't boot.
Ran Startup Repair.
Fixed.
```

Try to identify what actually prevented startup.

### Example: Driver

```text
Normal boot failed after graphics driver update.
Safe Mode worked.
Graphics driver was rolled back.
Normal boot restored.
```

Root cause:

```text
Incompatible graphics driver.
```

### Example: Windows Update

```text
Device entered restart loop after quality update.
Update was removed through WinRE.
Windows booted normally.
```

Root cause:

```text
Recent Windows update caused startup failure.
```

### Example: Storage

```text
SSD intermittently missing from BIOS.
Manufacturer diagnostics failed.
```

Root cause:

```text
Storage hardware failure.
```

---

# 25. Reset This PC

Treat reset as a later-stage recovery option.

From WinRE:

```text
Troubleshoot
→ Reset this PC
```

Windows may offer options including:

```text
Keep my files
Remove everything
```

Understand the consequences before proceeding.

**Keep my files** can preserve personal files but removes applications and resets Windows configuration.

It is still a major system change.

Before reset:

- Verify user data is synchronized or backed up.
- Verify BitLocker recovery information.
- Verify required applications can be restored.
- Verify licensing.
- Record troubleshooting already performed.
- Follow organizational reimage procedures.

---

# 26. Reimage / Reinstall Windows

Consider reimaging when:

```text
Hardware passes diagnostics
      +
Windows cannot be repaired
      +
Recovery options fail
      +
Required user data is protected
```

A business device may use:

```text
Intune / Autopilot
OEM recovery
Company imaging system
Windows installation media
```

Follow the organization's standard deployment method.

Do not use reimaging as the first fix for a boot problem.

You lose valuable root-cause evidence once the operating system is replaced.

---

# 27. Verify the Resolution

After Windows successfully starts:

1. Restart the device again.
2. Confirm Windows starts normally.
3. Sign in.
4. Check Device Manager.
5. Check Windows Update.
6. Check Event Viewer.
7. Check Reliability Monitor.
8. Confirm applications load.
9. Confirm networking works.
10. Confirm BitLocker protection is enabled.

Perform at least one additional restart.

A successful boot once does not necessarily prove the startup issue is resolved.

---

# Ticket Documentation Template

```text
Issue:
Device failed to boot into Windows.

Device:
User:
Manufacturer/model:

Startup behavior:
Manufacturer logo:
Windows logo:
Error message:
Automatic Repair:
Restart loop:
BitLocker recovery:

Last known successful boot:
Recent Windows update:
Recent driver:
Recent firmware:
Recent hardware change:

BIOS/UEFI:
Storage detected:
Windows Boot Manager present:

WinRE actions:
Startup Repair:
Safe Mode:
Update removal:
System Restore:

Diagnostics:

CHKDSK:
[Result]

SFC:
[Result]

DISM:
[Result]

Storage diagnostic:
[Result/code]

Memory diagnostic:
[Result/code]

Root cause:
[Confirmed cause or evidence-based theory.]

Resolution:
[Action performed.]

Verification:
Device successfully completed multiple normal startups.
User successfully signed in and confirmed normal operation.

Escalation:
[Include errors, diagnostic codes and completed troubleshooting.]
```

---

# Quick Troubleshooting Checklist

- [ ] Recorded exact startup behavior
- [ ] Determined how far startup progresses
- [ ] Disconnected unnecessary peripherals
- [ ] Confirmed storage appears in BIOS/UEFI
- [ ] Checked boot order
- [ ] Confirmed BitLocker recovery information is available
- [ ] Entered WinRE
- [ ] Ran Startup Repair
- [ ] Reviewed Startup Repair result
- [ ] Tested Safe Mode
- [ ] Investigated recent drivers
- [ ] Investigated recent Windows updates
- [ ] Considered System Restore
- [ ] Identified the correct Windows volume in WinRE
- [ ] Ran CHKDSK when appropriate
- [ ] Ran offline SFC when appropriate
- [ ] Used DISM when appropriate
- [ ] Investigated BCD only when boot evidence supported it
- [ ] Ran storage diagnostics when appropriate
- [ ] Ran memory diagnostics when appropriate
- [ ] Investigated restart loops
- [ ] Identified or documented suspected root cause
- [ ] Used reset/reimage only as a later-stage option
- [ ] Restarted multiple times after repair
- [ ] Confirmed BitLocker remained protected
- [ ] Documented findings
