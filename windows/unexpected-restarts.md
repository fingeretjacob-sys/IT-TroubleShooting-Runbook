# 🔄 Unexpected Restarts Troubleshooting

## Overview

Use this runbook when a Windows computer restarts, shuts down, freezes, or displays a blue screen unexpectedly.

The objective is to determine whether the interruption was caused by:

- A planned Windows or application restart
- An unexpected loss of power
- A Windows stop error or blue screen
- A driver failure
- Windows Update
- Overheating
- Failing hardware
- An application or service
- A user-initiated shutdown
- A forced shutdown caused by holding the power button

> **Important:** Event ID 41 confirms that Windows did not shut down cleanly. It does not identify the root cause by itself.

---

# 1. Confirm the Symptoms

Ask the user:

- What exactly happened?
- Did the computer restart, shut down, freeze, or display a blue screen?
- Did the screen go black immediately?
- Was a stop code displayed?
- Did the computer restart automatically?
- What applications were open?
- Was the computer connected to power?
- Was the device unusually hot?
- Did the fans become loud?
- Did the issue occur while docking or undocking?
- Did the issue begin after a Windows, driver, firmware, or application update?
- Has it happened more than once?
- What was the approximate date and time?

Determine which description best matches the event:

```text
Planned restart:
Windows displayed a restart message or an application requested it.

Unexpected restart:
The computer restarted without warning.

Unexpected shutdown:
The computer powered off and remained off.

System freeze:
The computer stopped responding and required a forced shutdown.

Blue screen:
Windows displayed a stop code and restarted.

Power interruption:
The computer immediately lost power.
```

The approximate time is especially important because it allows you to correlate the user's report with Windows logs.

---

# 2. Record System Information

Open PowerShell and run:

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
        BiosReleaseDate,
        CsTotalPhysicalMemory
```

Record:

```text
Computer name:
Manufacturer:
Model:
Windows version:
Windows build:
BIOS version:
BIOS date:
Installed RAM:
Reported restart time:
```

Check system uptime:

```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

The last boot time can help confirm when the most recent restart occurred.

---

# 3. Check Reliability Monitor

Open Reliability Monitor:

```text
perfmon /rel
```

Review the date and time when the restart occurred.

Look for:

- Windows failures
- Hardware errors
- Application failures
- Windows stopped working
- Windows was not properly shut down
- Failed Windows updates
- Driver installations
- Application installations

Select an event and review:

```text
View technical details
```

Record:

- Event name
- Failure time
- Application or component
- Error code
- Failure details

Reliability Monitor provides a useful timeline, but Event Viewer usually provides more detailed evidence.

---

# 4. Review the System Event Log

Open Event Viewer:

```text
eventvwr.msc
```

Navigate to:

```text
Windows Logs → System
```

Select:

```text
Filter Current Log
```

Enter these event IDs:

```text
41, 1001, 1074, 6005, 6006, 6008
```

These events help reconstruct what happened before and after the restart.

---

# 5. Understand the Important Event IDs

## Event ID 41: Kernel-Power

```text
Provider: Microsoft-Windows-Kernel-Power
Event ID: 41
```

This event means Windows started and detected that the previous session did not shut down cleanly.

Possible causes include:

- Power loss
- Forced shutdown
- System freeze
- Blue screen followed by a restart
- Battery or power-adapter problem
- Overheating
- Hardware failure

Event ID 41 does not prove that the power supply or battery failed. It only confirms that Windows did not complete a normal shutdown.

---

## Event ID 6008: Unexpected Shutdown

```text
Provider: EventLog
Event ID: 6008
```

This reports that the previous shutdown was unexpected.

It helps confirm when the interruption occurred, but it does not identify the underlying cause.

---

## Event ID 1074: Planned Restart or Shutdown

```text
Provider: User32
Event ID: 1074
```

This event records a restart or shutdown requested by a user, application, service, or Windows process.

It may identify:

- The process that initiated the restart
- The user account involved
- The shutdown type
- The shutdown reason
- A Windows Update restart

If Event ID 1074 appears near the reported time, the restart may have been planned rather than a system crash.

---

## Event ID 1001: BugCheck

```text
Provider: BugCheck
Event ID: 1001
```

This event may appear after Windows experiences a stop error or blue screen.

It can include:

- Bug-check code
- Bug-check parameters
- Dump-file location
- Report ID

A BugCheck event is strong evidence that the restart followed a Windows stop error.

---

## Event ID 6005: Event Log Service Started

```text
Provider: EventLog
Event ID: 6005
```

This usually indicates that the Windows Event Log service started during system startup.

It can help establish when the computer booted.

---

## Event ID 6006: Event Log Service Stopped

```text
Provider: EventLog
Event ID: 6006
```

This normally appears during a clean shutdown.

If Event ID 6006 is missing before Event IDs 41 or 6008, Windows may not have completed a normal shutdown.

---

# 6. Retrieve Restart Events with PowerShell

Run PowerShell as an administrator:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Id        = 41, 1001, 1074, 6005, 6006, 6008
    StartTime = (Get-Date).AddDays(-14)
} -ErrorAction SilentlyContinue |
    Sort-Object TimeCreated -Descending |
    Select-Object `
        TimeCreated,
        Id,
        ProviderName,
        LevelDisplayName,
        Message
```

This displays relevant restart and shutdown events from the previous 14 days.

For a shorter summary:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Id        = 41, 1001, 1074, 6005, 6006, 6008
    StartTime = (Get-Date).AddDays(-14)
} -ErrorAction SilentlyContinue |
    Sort-Object TimeCreated -Descending |
    Select-Object `
        TimeCreated,
        Id,
        ProviderName,
        LevelDisplayName
```

Correlate the timestamps with the time reported by the user.

---

# 7. Reconstruct the Event Timeline

Do not evaluate each event separately. Review the order in which the events occurred.

## Example: Planned Restart

```text
Event ID 1074
An application or Windows requested a restart
        ↓
Event ID 6006
Event Log service stopped cleanly
        ↓
Event ID 6005
Event Log service started during boot
```

This pattern suggests a controlled restart.

## Example: Power Loss or Forced Shutdown

```text
No Event ID 1074
No Event ID 6006
        ↓
Computer suddenly loses power
        ↓
Event ID 41 after the next startup
        ↓
Event ID 6008 reports the previous unexpected shutdown
```

This pattern confirms an unclean shutdown but does not distinguish between power loss, freezing, overheating, or holding the power button.

## Example: Blue Screen

```text
System encounters a stop error
        ↓
Computer restarts
        ↓
Event ID 41
        ↓
Event ID 1001 contains the bug-check code
        ↓
Memory dump may be created
```

This pattern points toward a Windows crash rather than a simple power interruption.

---

# 8. Check for Blue-Screen Evidence

Check for dump files:

```powershell
Get-ChildItem `
    'C:\Windows\Minidump',
    'C:\Windows\MEMORY.DMP' `
    -ErrorAction SilentlyContinue |
    Select-Object FullName, Length, LastWriteTime
```

Common dump locations include:

```text
C:\Windows\Minidump\
C:\Windows\MEMORY.DMP
```

A dump file matching the restart time can provide evidence of:

- A failing driver
- Memory corruption
- A kernel failure
- Storage-related errors
- Hardware instability

Do not attempt to open a dump file in a text editor.

Approved diagnostic tools may include:

- WinDbg
- Microsoft Store version of WinDbg
- Vendor diagnostic utilities

Preserve the dump file before performing cleanup or reimaging.

---

# 9. Check Crash-Dump Configuration

Open:

```text
System Properties
→ Advanced
→ Startup and Recovery
→ Settings
```

Review:

```text
Write debugging information
```

A typical configuration uses:

```text
Automatic memory dump
```

Also confirm the dump path:

```text
%SystemRoot%\MEMORY.DMP
```

If the computer crashes but no dump file is created, investigate:

- Dump configuration
- Available disk space
- Paging-file configuration
- Storage errors
- Cleanup tools removing dumps
- Whether the failure occurred before Windows could create a dump

Do not change organization-managed dump settings without approval.

---

# 10. Check for Automatic Restart

Under:

```text
System Properties
→ Advanced
→ Startup and Recovery
→ Settings
```

Windows may have this option enabled:

```text
Automatically restart
```

When enabled, a blue screen may appear only briefly before the computer restarts.

Temporarily disabling automatic restart can make a stop code easier to capture during repeated troubleshooting, but this should only be done when appropriate and authorized.

The computer will remain on the blue-screen page until manually restarted.

---

# 11. Check Windows Update History

Open:

```text
Settings → Windows Update → Update history
```

Check for:

- Quality updates
- Feature updates
- Driver updates
- Firmware updates
- Failed updates
- Updates installed shortly before the restart problem began

Use PowerShell to list recently installed hotfixes:

```powershell
Get-HotFix |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 15 `
        HotFixID,
        Description,
        InstalledOn
```

Do not remove an update solely because it was installed recently. First establish a reasonable time correlation and check whether the failure repeats.

For detailed update troubleshooting, follow:

```text
windows/windows-updates.md
```

---

# 12. Check Recent Driver Changes

Open Device Manager:

```text
devmgmt.msc
```

Look for:

- Warning symbols
- Disabled devices
- Recently updated drivers
- Display-adapter issues
- Storage-controller issues
- Network-adapter issues
- Docking-station or USB issues

To view signed drivers with PowerShell:

```powershell
Get-CimInstance Win32_PnPSignedDriver |
    Where-Object DriverDate |
    Sort-Object DriverDate -Descending |
    Select-Object -First 20 `
        DeviceName,
        DriverProviderName,
        DriverVersion,
        DriverDate
```

If the problem began after a driver change:

1. Record the current driver version.
2. Check the computer manufacturer's approved driver package.
3. Update, reinstall, or roll back the driver according to organizational procedure.
4. Restart and retest.

Avoid downloading drivers from unofficial driver-download websites.

---

# 13. Check BIOS and Firmware

Record BIOS information:

```powershell
Get-CimInstance Win32_BIOS |
    Select-Object `
        Manufacturer,
        SMBIOSBIOSVersion,
        ReleaseDate,
        SerialNumber
```

Compare the installed version with the version approved for that device model.

BIOS or firmware updates may address:

- Power-management issues
- Thermal behavior
- Docking problems
- Hardware compatibility
- System stability

Before updating firmware:

- Connect the device to AC power.
- Confirm the correct model.
- Use the manufacturer-approved update process.
- Suspend BitLocker protection if required by the approved procedure.
- Do not interrupt the update.

Firmware updates carry more risk than ordinary application updates and should not be used as a blind first step.

---

# 14. Check Power and Battery Conditions

For laptops, determine whether the restart occurs:

- On battery power
- While connected to AC power
- When connecting or disconnecting power
- While using a dock
- At a particular battery percentage
- When the device is moved

Generate a battery report:

```powershell
powercfg /batteryreport /output "$env:USERPROFILE\Desktop\battery-report.html"
```

Open the report from the user's desktop and review:

- Design capacity
- Full-charge capacity
- Recent usage
- Battery-capacity history
- Unexpected changes in battery level

Also inspect:

- Power adapter
- Charging cable
- Docking station
- Power strip
- Wall outlet
- Battery condition

When possible, test with a known-good approved adapter or dock.

Do not use an incompatible power adapter merely because the connector fits.

---

# 15. Check for Overheating

Possible thermal symptoms include:

- The computer becomes unusually hot.
- Fans run loudly before the restart.
- The restart occurs during CPU- or graphics-intensive work.
- The device shuts down without a blue screen.
- Performance decreases before the shutdown.
- The issue occurs when ventilation is blocked.

Check for:

- Blocked vents
- Dust buildup
- Use on a soft surface
- Failed or obstructed cooling fans
- High room temperature
- Heavy sustained workload

Review system events around the failure time for thermal or hardware warnings.

If overheating is suspected:

1. Stop high-load testing.
2. Shut down the system if necessary.
3. Allow the device to cool.
4. Check the vents and fans.
5. Run manufacturer-approved hardware diagnostics.
6. Escalate for hardware service if the condition returns.

Do not repeatedly stress-test a device that may be overheating.

---

# 16. Check Hardware Diagnostics

Run the computer manufacturer's approved diagnostics.

Common vendors provide built-in or downloadable diagnostics for:

- Memory
- Storage
- Processor
- Battery
- System board
- Cooling fan
- Power adapter

Record:

```text
Diagnostic tool:
Test performed:
Result:
Error or validation code:
Date and time:
```

If a diagnostic produces an error code, preserve the exact code for warranty or hardware escalation.

Do not summarize a vendor error as simply “hardware failed.” The precise error code may identify the component and the required replacement.

---

# 17. Test Memory

Run Windows Memory Diagnostic:

```text
mdsched.exe
```

Choose:

```text
Restart now and check for problems
```

The test requires a restart.

After Windows starts again, check Event Viewer:

```text
Applications and Services Logs
→ Microsoft
→ Windows
→ MemoryDiagnostics-Results
→ System
```

You can also query the results with PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Microsoft-Windows-MemoryDiagnostics-Results'
} -ErrorAction SilentlyContinue |
    Select-Object -First 5 `
        TimeCreated,
        Id,
        LevelDisplayName,
        Message
```

Any detected memory error should be treated as a hardware concern and escalated.

A passing result does not completely eliminate the possibility of intermittent memory or motherboard failure.

---

# 18. Check Storage Health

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

Review storage-related system events:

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

Investigate:

- Disk or controller errors
- File-system corruption
- I/O timeouts
- Dump-creation failures
- Storage-health warnings
- Freezing during file operations

Back up important data and escalate if drive failure is suspected.

---

# 19. Check System Files

If evidence suggests Windows corruption, run the following from an elevated terminal.

Check the component store:

```powershell
DISM.exe /Online /Cleanup-Image /ScanHealth
```

Repair the component store if necessary:

```powershell
DISM.exe /Online /Cleanup-Image /RestoreHealth
```

Check protected Windows files:

```powershell
sfc /scannow
```

Record the final result from each command.

These commands are useful when Windows components are damaged, but they do not diagnose power loss, overheating, or failing hardware.

---

# 20. Check Free Disk Space

Low disk space can interfere with:

- Windows updates
- Paging
- Temporary files
- Crash-dump creation
- Application operation

Check storage:

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object `
        DriveLetter,
        @{Name='SizeGB';Expression={:Round($_.Size / 1GB, 2)}},
        @{Name='FreeGB';Expression={:Round($_.SizeRemaining / 1GB, 2)}},
        @{Name='FreePercent';Expression={
            :Round(($_.SizeRemaining / $_.Size) * 100, 1)
        }}
```

If the system drive is low on space, follow:

```text
windows/disk-space.md
```

---

# 21. Check for Application or Service Failures

Review:

```text
Event Viewer
→ Windows Logs
→ Application
```

Look for repeated application crashes or hangs immediately before the restart.

PowerShell query:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Application'
    Level     = 2, 3
    StartTime = (Get-Date).AddDays(-7)
} -ErrorAction SilentlyContinue |
    Select-Object -First 30 `
        TimeCreated,
        Id,
        ProviderName,
        LevelDisplayName,
        Message
```

An ordinary application crash usually should not restart Windows. If an application appears immediately before every system failure, investigate:

- Application drivers
- Kernel-level components
- Security software
- Virtualization software
- Hardware-acceleration features
- Application add-ins

Correlation is evidence, but it is not automatically proof of causation.

---

# 22. Check Microsoft Defender

Check protection status:

```powershell
Get-MpComputerStatus |
    Select-Object `
        AntivirusEnabled,
        RealTimeProtectionEnabled,
        AntivirusSignatureLastUpdated,
        QuickScanAge,
        FullScanAge
```

Run an approved quick scan when malicious or unauthorized activity is suspected:

```powershell
Start-MpScan -ScanType QuickScan
```

Follow the organization's security incident process when:

- Malware is detected.
- Security controls are unexpectedly disabled.
- Unknown software or services are present.
- The restart behavior is accompanied by suspicious activity.

---

# 23. Apply the Appropriate Resolution

Apply the smallest change supported by the evidence.

Possible resolutions include:

- Completing a pending Windows update
- Updating or rolling back an approved driver
- Updating BIOS or firmware
- Reinstalling a malfunctioning driver
- Repairing Windows system files
- Replacing a failing charger, battery, dock, storage device, or memory module
- Repairing an overheating or cooling problem
- Removing unauthorized software
- Repairing or reinstalling an affected application
- Escalating a repeatable bug check for dump analysis

Avoid applying several changes simultaneously. If the restart stops, you need to know which change resolved it.

---

# 24. Verify the Resolution

After applying a fix:

1. Restart the computer normally.
2. Reproduce the original workload when safe.
3. Monitor the computer for recurrence.
4. Review Event Viewer again.
5. Confirm no new Event ID 41, 6008, or 1001 events occurred.
6. Confirm that applications and peripherals function normally.
7. Confirm stability with the user.

For intermittent problems, a single successful startup may not be sufficient verification.

Document the monitoring period. For example:

```text
Device remained stable during a 30-minute test using Teams, Outlook,
Edge, and the affected docking station. No additional unexpected
shutdown or BugCheck events were recorded.
```

---

# Escalation Criteria

Escalate when:

- A memory dump requires advanced analysis.
- The same bug check occurs repeatedly.
- Memory diagnostics report errors.
- Storage diagnostics report errors.
- Overheating or fan failure is suspected.
- The device loses power with a known-good adapter.
- Battery swelling or physical damage is present.
- BIOS or firmware cannot be updated safely.
- The computer continues restarting after software troubleshooting.
- Several computers are experiencing the same issue.
- Malware or a security incident is suspected.
- Warranty service or component replacement is required.

Preserve logs, dump files, diagnostic codes, and the event timeline before reimaging or replacing the device.

---

# Ticket Documentation Template

```text
Issue:
User reported that the computer [restarted/shut down/froze/displayed a
blue screen] unexpectedly.

Reported occurrence:
Date:
Time:
User activity:
Power state:
Docked or undocked:
Stop code, if observed:

System information:
Computer:
Manufacturer and model:
Windows version and build:
BIOS version:
Last boot time:

Relevant events:
- Event ID:
- Provider:
- Time:
- Finding:

Crash evidence:
Bug-check code:
Dump-file location:
Dump-file time:

Diagnostics performed:
- Memory:
- Storage:
- Battery:
- Hardware:
- Windows system files:

Recent changes:
- Windows updates:
- Driver updates:
- Application changes:
- Firmware changes:

Root cause:
[Confirmed cause or state that the cause remains under investigation.]

Resolution:
[Document the change made.]

Verification:
Recreated the original workload and monitored the system for [duration].
No additional unexpected restart events occurred, and the user confirmed
normal operation.

Escalation details:
[Include exact event IDs, bug-check codes, dump locations, diagnostic
codes, and troubleshooting already completed.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed whether the system restarted, shut down, froze, or blue-screened
- [ ] Recorded the approximate date and time
- [ ] Recorded system and BIOS information
- [ ] Checked system uptime
- [ ] Reviewed Reliability Monitor
- [ ] Reviewed Event IDs 41, 1001, 1074, 6005, 6006, and 6008
- [ ] Reconstructed the event timeline
- [ ] Checked for memory dump files
- [ ] Recorded the bug-check code when available
- [ ] Checked crash-dump configuration
- [ ] Reviewed Windows Update history
- [ ] Reviewed recent driver changes
- [ ] Checked BIOS and firmware
- [ ] Checked battery, adapter, dock, and power conditions
- [ ] Checked for overheating
- [ ] Ran approved hardware diagnostics
- [ ] Tested memory when appropriate
- [ ] Checked storage health
- [ ] Checked available disk space
- [ ] Ran DISM and SFC only when supported by the symptoms
- [ ] Checked Microsoft Defender when appropriate
- [ ] Applied one evidence-based resolution
- [ ] Monitored the system for recurrence
- [ ] Documented the root cause or escalation evidence
