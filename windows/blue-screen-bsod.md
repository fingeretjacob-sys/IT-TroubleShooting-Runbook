# 🔵 Blue Screen (BSOD) Troubleshooting

## Overview

Use this runbook when a Windows computer displays a blue screen, stop error, or unexpectedly restarts because of a system crash.

The objective is to:

1. Confirm that a Windows crash occurred.
2. Record the stop code.
3. Find the crash evidence.
4. Locate and analyze the memory dump.
5. Determine whether the likely cause is a driver, Windows component, memory, storage, firmware, or hardware.
6. Apply a targeted fix.
7. Verify system stability.

> **Important:** A BSOD is a symptom. Do not assume the stop code alone identifies the root cause.

---

# 1. Gather Information from the User

Ask:

- What were you doing when the blue screen occurred?
- What time did it happen?
- Was a stop code displayed?
- Was a `.sys` file displayed?
- Did the computer restart automatically?
- Has this happened more than once?
- Does it happen during a specific activity?
- Did this begin after an update?
- Were any drivers or applications recently installed?
- Was the computer docked?
- Was the computer unusually hot?

Record:

```text
Crash date:
Crash time:
Stop code:
Displayed driver/file:
User activity:
Applications running:
Docked/undocked:
Recent changes:
Number of crashes:
```

If possible, ask the user to take a picture of the BSOD.

---

# 2. Record System Information

Run:

```powershell
Get-ComputerInfo |
    Select-Object `
        CsName,
        CsManufacturer,
        CsModel,
        WindowsProductName,
        WindowsVersion,
        OsBuildNumber,
        BiosBIOSVersion,
        CsTotalPhysicalMemory
```

Record:

```text
Computer:
Manufacturer:
Model:
Windows version:
Windows build:
BIOS version:
Installed RAM:
```

---

# 3. Check Reliability Monitor

Open:

```text
perfmon /rel
```

Look at the date and time of the reported crash.

Look for:

```text
Windows failures
Hardware errors
Application failures
Unexpected shutdowns
Recent driver installations
Recent Windows updates
```

Select the failure and choose:

```text
View technical details
```

Record anything that corresponds with the reported crash.

---

# 4. Check Event Viewer

Open:

```text
eventvwr.msc
```

Navigate to:

```text
Windows Logs
→ System
```

Important events include:

```text
Event ID 1001 - BugCheck
Event ID 41   - Kernel-Power
Event ID 6008 - Unexpected Shutdown
```

---

## Event ID 1001 - BugCheck

This is one of the most useful events when investigating a BSOD.

It may contain:

```text
Bug-check code
Bug-check parameters
Dump-file location
Report ID
```

Example:

```text
The computer has rebooted from a bugcheck.
```

If Event ID 1001 exists at the same time as the reported crash, record its information.

---

## Event ID 41 - Kernel-Power

Event ID 41 means Windows detected that the previous session did not shut down correctly.

It does **not** automatically mean there is a power problem.

Possible causes include:

```text
BSOD
System freeze
Power loss
Forced shutdown
Battery/power problem
Hardware failure
```

Think of Event ID 41 as:

```text
Windows knows something went wrong
but does not necessarily know why.
```

---

## Event ID 6008 - Unexpected Shutdown

Event ID 6008 confirms that Windows detected an unexpected shutdown.

Like Event ID 41, it confirms the event but does not identify the root cause.

---

# 5. Retrieve Crash Events with PowerShell

Check for recent BugCheck events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Microsoft-Windows-WER-SystemErrorReporting'
    Id           = 1001
    StartTime    = (Get-Date).AddDays(-30)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, Message
```

Check unexpected restart events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Id        = 41, 6008
    StartTime = (Get-Date).AddDays(-30)
} -ErrorAction SilentlyContinue |
    Sort-Object TimeCreated -Descending |
    Select-Object TimeCreated, Id, ProviderName, Message
```

Compare the timestamps with the user's reported crash.

---

# 6. Locate the Memory Dump

Windows may create a memory dump when it crashes.

Check:

```text
C:\Windows\Minidump\
```

and:

```text
C:\Windows\MEMORY.DMP
```

Using PowerShell:

```powershell
Get-ChildItem `
    'C:\Windows\Minidump',
    'C:\Windows\MEMORY.DMP' `
    -ErrorAction SilentlyContinue |
    Sort-Object LastWriteTime -Descending |
    Select-Object FullName, Length, LastWriteTime
```

You may find something like:

```text
C:\Windows\Minidump\120326-10484-01.dmp
```

Check whether:

```text
Dump timestamp ≈ BSOD timestamp
```

If they match, you have the dump associated with the crash.

> Preserve relevant dump files before running cleanup utilities or reimaging the computer.

---

# 7. Understand the Dump Files

## Minidump

Usually found in:

```text
C:\Windows\Minidump\
```

Contains smaller amounts of crash information and is commonly useful for initial BSOD investigation.

## MEMORY.DMP

Usually found at:

```text
C:\Windows\MEMORY.DMP
```

This may contain significantly more information about the state of Windows during the crash.

---

# 8. Analyze the Dump with WinDbg

For deeper troubleshooting, open the dump using Microsoft's WinDbg debugger.

Open:

```text
WinDbg
```

Then:

```text
File
→ Open dump file
```

Select the `.dmp` file.

After the dump loads, run:

```text
!analyze -v
```

This performs verbose crash analysis.

---

# 9. Review the Important WinDbg Fields

Look for:

```text
BUGCHECK_CODE
MODULE_NAME
IMAGE_NAME
PROCESS_NAME
FAILURE_BUCKET_ID
STACK_TEXT
```

Example:

```text
BUGCHECK_CODE: d1

MODULE_NAME: exampledriver

IMAGE_NAME: exampledriver.sys

PROCESS_NAME: System
```

This gives you a **lead**, not necessarily proof.

If a driver appears in the crash dump, don't immediately conclude:

```text
That driver caused the BSOD.
```

Instead:

```text
Driver appears in dump
        ↓
Check driver version
        ↓
Check recent driver changes
        ↓
Analyze other dumps
        ↓
Look for repeated pattern
```

---

# 10. Compare Multiple Crashes

If several dump files exist, compare them.

Example:

```text
Crash #1
Stop Code: DRIVER_IRQL_NOT_LESS_OR_EQUAL
Driver: exampledriver.sys

Crash #2
Stop Code: DRIVER_IRQL_NOT_LESS_OR_EQUAL
Driver: exampledriver.sys

Crash #3
Stop Code: DRIVER_IRQL_NOT_LESS_OR_EQUAL
Driver: exampledriver.sys
```

Three crashes pointing toward the same driver provide much stronger evidence than one crash.

However:

```text
Crash #1 → different driver
Crash #2 → different driver
Crash #3 → MEMORY_MANAGEMENT
Crash #4 → PAGE_FAULT
```

may indicate a broader issue such as:

```text
RAM
Storage
Firmware
Motherboard
Memory corruption
```

---

# 11. Common Stop Codes

## DRIVER_IRQL_NOT_LESS_OR_EQUAL

Investigate:

```text
Device drivers
Recently updated drivers
Network drivers
Graphics drivers
Storage drivers
```

Look at:

```text
MODULE_NAME
IMAGE_NAME
```

in WinDbg.

---

## MEMORY_MANAGEMENT

Investigate:

```text
RAM
Memory corruption
Drivers
Storage/page-file problems
```

Memory testing becomes particularly important.

---

## PAGE_FAULT_IN_NONPAGED_AREA

Possible areas include:

```text
RAM
Drivers
Storage
Security software
Windows corruption
```

---

## SYSTEM_SERVICE_EXCEPTION

Investigate:

```text
Drivers
Windows components
Graphics drivers
Memory corruption
```

---

## CRITICAL_PROCESS_DIED

Investigate:

```text
Windows system files
Storage
Drivers
Windows updates
```

---

## DPC_WATCHDOG_VIOLATION

Investigate:

```text
Storage drivers
SSD/NVMe firmware
Storage controller drivers
Device drivers
```

---

## VIDEO_TDR_FAILURE

Investigate:

```text
Graphics driver
GPU
Dock
External monitors
Firmware
Thermal problems
```

---

## WHEA_UNCORRECTABLE_ERROR

Pay particular attention to hardware.

Investigate:

```text
CPU
RAM
Motherboard
Storage
Power
Firmware
Temperature
```

---

# 12. Check Recent Driver Changes

Open Device Manager:

```text
devmgmt.msc
```

Look for:

```text
Warning symbols
Recently updated drivers
Unknown devices
Display adapters
Network adapters
Storage controllers
USB controllers
Docking components
```

You can also list drivers using PowerShell:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
    Where-Object DriverDate |
    Sort-Object DriverDate -Descending |
    Select-Object -First 25 `
        DeviceName,
        DriverProviderName,
        DriverVersion,
        DriverDate
```

If the BSOD started immediately after a driver update:

```text
Record current driver
        ↓
Check approved manufacturer driver
        ↓
Update / reinstall / roll back
        ↓
Restart
        ↓
Retest
```

Avoid third-party driver-updater programs.

---

# 13. Check Windows Updates

Open:

```text
Settings
→ Windows Update
→ Update history
```

Look for updates installed shortly before the BSODs began.

PowerShell:

```powershell
Get-HotFix |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 15 `
        HotFixID,
        Description,
        InstalledOn
```

Do not uninstall an update merely because it is recent.

First determine whether the timing and crash evidence support that theory.

Refer to:

```text
windows/windows-updates.md
```

for update-specific troubleshooting.

---

# 14. Check BIOS and Firmware

Run:

```powershell
Get-CimInstance Win32_BIOS |
    Select-Object Manufacturer, SMBIOSBIOSVersion, ReleaseDate
```

Firmware can affect:

```text
Memory stability
CPU behavior
Power management
Storage
Graphics
Docking
USB-C / Thunderbolt
Sleep and resume
```

Compare the installed firmware with the approved firmware for the computer model.

Do not update BIOS blindly just because a BSOD occurred.

---

# 15. Test the Memory

Run:

```text
mdsched.exe
```

Select:

```text
Restart now and check for problems
```

The computer will restart and run Windows Memory Diagnostic.

After Windows starts, check:

```text
Event Viewer
→ Windows Logs
→ System
```

You can also retrieve results with PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Microsoft-Windows-MemoryDiagnostics-Results'
} -ErrorAction SilentlyContinue |
    Select-Object -First 5 `
        TimeCreated,
        Id,
        Message
```

If memory errors are detected:

```text
Memory diagnostic failed
        ↓
Document result
        ↓
Run manufacturer hardware diagnostics
        ↓
Escalate for hardware repair
```

Do not keep trying software fixes if the RAM has already failed diagnostics.

---

# 16. Check Storage

Run:

```powershell
Get-PhysicalDisk |
    Select-Object `
        FriendlyName,
        MediaType,
        HealthStatus,
        OperationalStatus,
        Size
```

Check recent storage-related events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    StartTime = (Get-Date).AddDays(-14)
} -ErrorAction SilentlyContinue |
    Where-Object {
        $_.ProviderName -in @(
            'disk',
            'Ntfs',
            'stornvme',
            'storahci',
            'volmgr'
        )
    } |
    Select-Object -First 30 `
        TimeCreated,
        Id,
        ProviderName,
        LevelDisplayName,
        Message
```

Look for:

```text
Disk errors
I/O errors
NVMe errors
Controller timeouts
File-system corruption
Dump creation failures
```

If drive failure is suspected, protect important user data and escalate.

---

# 17. Check Windows System Files

If Windows corruption is suspected, run these commands from an elevated terminal.

First:

```powershell
DISM.exe /Online /Cleanup-Image /ScanHealth
```

If corruption is identified:

```powershell
DISM.exe /Online /Cleanup-Image /RestoreHealth
```

Then:

```powershell
sfc /scannow
```

Restart and retest.

Do not automatically run DISM and SFC for every BSOD.

Follow the evidence.

For example:

```text
Driver consistently identified
        ↓
Investigate driver

RAM test fails
        ↓
Investigate hardware

Disk errors present
        ↓
Investigate storage

Windows corruption detected
        ↓
DISM / SFC
```

---

# 18. Check for Overheating

Ask whether:

- The laptop became unusually hot.
- Fans were running loudly.
- The crash happened during heavy usage.
- The crash occurred while docked.
- Ventilation was blocked.

Inspect:

```text
Vents
Fans
Dock
Power adapter
Physical condition
```

If overheating is suspected, avoid repeatedly stress-testing the computer.

Run the manufacturer-approved hardware diagnostics.

---

# 19. Disconnect External Hardware

If appropriate, disconnect unnecessary peripherals:

```text
Dock
External monitors
USB devices
Webcam
USB storage
Audio devices
Adapters
```

Then retest.

For example:

```text
BSOD only while docked
        ↓
Test without dock
        ↓
Computer stable
        ↓
Investigate:

Dock firmware
USB-C/Thunderbolt driver
Graphics driver
Dock power adapter
```

This can help isolate the crash to a peripheral or its driver.

---

# 20. Run Manufacturer Hardware Diagnostics

For a Dell, HP, Lenovo, or other business computer, run the manufacturer's approved hardware diagnostics.

Test:

```text
Memory
SSD/NVMe
CPU
System board
Battery
Cooling fan
Graphics
Power adapter
```

Record:

```text
Diagnostic:
Test:
Result:
Error code:
Validation code:
```

The exact diagnostic error code is important.

Example:

```text
Memory test: FAILED

Error code:
[exact vendor code]
```

is much more useful for escalation than:

```text
Hardware test failed.
```

---

# 21. Build a Root-Cause Theory

Combine the evidence before making a major change.

### Example: Driver problem

```text
3 BSODs occurred

Same stop code:
DRIVER_IRQL_NOT_LESS_OR_EQUAL

Same driver appears in each dump

BSODs began after driver update

RAM diagnostic passed

Storage diagnostic passed
```

Likely direction:

```text
Driver
```

---

### Example: Memory problem

```text
Multiple BSODs

Different stop codes

Different drivers appear in dumps

MEMORY_MANAGEMENT occurs

Windows Memory Diagnostic detects errors
```

Likely direction:

```text
RAM / hardware
```

This is much stronger troubleshooting than simply reacting to each individual error.

---

# 22. Apply the Appropriate Fix

Depending on your findings:

### Driver

```text
Update driver
Reinstall driver
Roll back recent driver
Update related firmware
```

### Windows corruption

```text
DISM
SFC
```

### RAM failure

```text
Escalate for hardware repair/replacement
```

### Storage failure

```text
Protect user data
Run manufacturer diagnostics
Replace failing drive
```

### Firmware

```text
Install manufacturer-approved firmware
```

### Dock/peripheral

```text
Update firmware/driver
Test known-good hardware
Replace faulty device
```

Apply **one evidence-based change at a time** whenever possible.

---

# 23. Verify the Fix

After remediation:

1. Restart the computer.
2. Recreate the user's normal workload.
3. Recreate the activity associated with the crash when safe.
4. Monitor the system.
5. Check Event Viewer.
6. Check Reliability Monitor.
7. Check for new dump files.
8. Confirm with the user.

Check for new dumps:

```powershell
Get-ChildItem 'C:\Windows\Minidump' `
    -ErrorAction SilentlyContinue |
    Sort-Object LastWriteTime -Descending |
    Select-Object FullName, LastWriteTime
```

Check for new BugCheck events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Microsoft-Windows-WER-SystemErrorReporting'
    Id           = 1001
    StartTime    = (Get-Date).AddDays(-1)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Message
```

A single successful restart does not prove a recurring BSOD has been resolved.

---

# Escalation Criteria

Escalate when:

- The same BSOD continues after driver remediation.
- WinDbg analysis requires deeper debugging.
- Memory diagnostics detect errors.
- Storage diagnostics detect errors.
- WHEA hardware errors are present.
- Manufacturer diagnostics return an error code.
- BIOS or firmware cannot be safely updated.
- Different BSOD stop codes repeatedly occur.
- CPU, RAM, motherboard, GPU, or storage failure is suspected.
- Reimaging may be required.
- Hardware replacement is required.

Preserve:

```text
Memory dumps
Stop codes
Event logs
WinDbg findings
Hardware diagnostic codes
Driver versions
BIOS version
```

before reimaging or replacing the computer.

---

# Ticket Documentation Template

```text
Issue:
User reported a Windows blue-screen crash.

Crash information:
Date:
Time:
Stop code:
Displayed driver/file:
User activity during crash:

System information:
Computer:
Manufacturer/model:
Windows version:
Windows build:
BIOS version:

Event Viewer:
Event ID 1001:
Bug-check code:
Event ID 41:
Event ID 6008:

Dump information:
Dump file:
Dump timestamp:

WinDbg findings:
BUGCHECK_CODE:
MODULE_NAME:
IMAGE_NAME:
PROCESS_NAME:
FAILURE_BUCKET_ID:

Diagnostics:

Memory:
[Result]

Storage:
[Result]

Hardware diagnostics:
[Result]

Recent changes:
[Driver / Windows Update / application / firmware]

Root cause:
[Confirmed cause or current evidence-based theory]

Resolution:
[Action performed]

Verification:
System tested for [duration] using [workload].
No additional BSODs occurred.
No new BugCheck events or dump files were generated.
User confirmed normal operation.

Escalation:
[Include stop code, dump file, diagnostic codes, and findings.]
```

---

# Quick Troubleshooting Checklist

- [ ] Recorded crash date and time
- [ ] Recorded stop code
- [ ] Recorded what the user was doing
- [ ] Checked Reliability Monitor
- [ ] Checked Event ID 1001
- [ ] Checked Event IDs 41 and 6008
- [ ] Located the memory dump
- [ ] Matched dump timestamp to crash
- [ ] Analyzed dump with WinDbg when appropriate
- [ ] Ran `!analyze -v`
- [ ] Recorded `BUGCHECK_CODE`
- [ ] Recorded `MODULE_NAME`
- [ ] Recorded `IMAGE_NAME`
- [ ] Compared multiple dumps when available
- [ ] Checked recent driver changes
- [ ] Checked Windows Update history
- [ ] Checked BIOS/firmware
- [ ] Tested RAM when appropriate
- [ ] Checked storage
- [ ] Checked for Windows corruption when appropriate
- [ ] Considered overheating
- [ ] Tested without peripherals when appropriate
- [ ] Ran manufacturer hardware diagnostics
- [ ] Built an evidence-based root-cause theory
- [ ] Applied a targeted fix
- [ ] Retested the original workload
- [ ] Checked for new BugCheck events
- [ ] Checked for new dump files
- [ ] Documented findings
