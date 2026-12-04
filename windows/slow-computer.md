# 🐢 Slow Computer Troubleshooting

## Overview

Use this runbook when a Windows computer is generally slow, takes a long time to start, freezes during normal use, or responds slowly when opening applications.

The objective is to identify the actual performance bottleneck before applying changes.

> **Troubleshooting principle:** Measure first, change one thing at a time, and verify the result.

---

## Common Symptoms

- Windows takes a long time to start.
- Applications open slowly.
- The system freezes or stops responding.
- File Explorer responds slowly.
- Typing or mouse movement is delayed.
- Applications frequently display **Not Responding**.
- Performance becomes worse after the computer has been running for a while.
- Performance is slow only when using a specific application.
- Performance is slow only when accessing websites or network resources.

---

## Possible Causes

- High CPU usage
- High memory usage
- Low available disk space
- High disk utilization
- Too many startup applications
- A malfunctioning application or background process
- Pending Windows updates
- Corrupted Windows system files
- Driver or hardware problems
- Malware or unwanted software
- Power plan or thermal throttling
- Network latency being mistaken for computer slowness

---

# 1. Confirm the Problem

Before making changes, clarify exactly what the user means by “slow.”

Ask the following questions:

- When did the issue begin?
- Is the computer always slow or only at certain times?
- Is the entire computer affected or only one application?
- Does the issue occur immediately after startup?
- Does performance become worse throughout the day?
- Were any applications, drivers, or Windows updates installed recently?
- Does the issue occur when connected to the office network, VPN, or Wi-Fi?
- Are other users experiencing the same issue?
- Has the computer recently frozen, crashed, or restarted unexpectedly?

Document the original symptom so it can be tested again after troubleshooting.

---

# 2. Perform an Initial Restart

Check how long Windows has been running:

```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

If the computer has not been restarted recently, perform a normal restart.

A restart can:

- End stuck processes
- Release memory
- Complete pending updates
- Restart Windows services
- Clear temporary system conditions

Do not consider the issue resolved only because the restart temporarily improves performance. Continue monitoring if the problem frequently returns.

---

# 3. Record System Information

Open PowerShell and run:

```powershell
Get-ComputerInfo | Select-Object `
    CsName,
    WindowsProductName,
    WindowsVersion,
    OsBuildNumber,
    CsTotalPhysicalMemory
```

Record:

```text
Computer name:
Windows version:
Windows build:
Installed memory:
System uptime:
Issue start time:
Affected applications:
```

This creates a baseline and helps determine whether the device has sufficient resources for its normal workload.

---

# 4. Check Task Manager

Open Task Manager:

```text
Ctrl + Shift + Esc
```

Select **More details** if Task Manager opens in the simplified view.

Under **Processes**, review the following columns:

- CPU
- Memory
- Disk
- Network
- Power usage

Sort each column from highest to lowest.

Look for:

- CPU usage remaining near 80–100%
- Memory usage remaining above approximately 85–90%
- Disk usage remaining at 100%
- One process using significantly more resources than expected
- Applications marked **Not Responding**
- A process that repeatedly returns after being closed

A short resource spike is not necessarily a problem. Focus on usage that remains high while the user experiences the slowdown.

Do not end an unfamiliar Windows process without first identifying its purpose.

---

# 5. Check CPU Usage

Collect five CPU samples at two-second intervals:

```powershell
Get-Counter '\Processor(_Total)\% Processor Time' `
    -SampleInterval 2 `
    -MaxSamples 5
```

Identify processes that have accumulated the most processor time:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

> The `CPU` value returned by `Get-Process` is cumulative processor time since the process started. It is not the process's current CPU percentage.

## CPU Findings

| Finding | Next action |
|---|---|
| One application is consuming CPU | Update, restart, repair, or reinstall the application |
| Windows Update is active | Allow the update process to finish and restart if required |
| Antivirus scanning is active | Confirm whether a scheduled or active scan is running |
| CPU is high only briefly | Continue monitoring before making changes |
| CPU remains high with no obvious process | Check services, Event Viewer, drivers, and malware protection |
| CPU is normal | Continue to memory, disk, and application checks |

---

# 6. Check Memory Usage

Display total and available physical memory:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object `
        @{Name='TotalRAM_GB';Expression={[math]::Round($_.TotalVisibleMemorySize / 1MB, 2)}},
        @{Name='FreeRAM_ression={:Round($_.FreePhysicalMemory / 1MB, 2)}}
```

Display the largest memory-consuming processes:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 `
        Name,
        Id,
        @{Name='Memory_MB';Expression={:Round($_.WorkingSet64 / 1MB, 2)}}
```

Investigate further when:

- Memory usage remains above approximately 85–90%.
- Available memory is consistently very low.
- One application's memory usage continues increasing.
- The system becomes slower after several hours of use.
- Windows is heavily paging to disk.

For detailed memory diagnostics and remediation, follow:

```text
windows/high-memory.md
```

---

# 7. Check Disk Space

Display local disk capacity and available space:

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object `
        DeviceID,
        @{Name='SizeGB';Expression={:Round($_.Size / 1GB, 2)}},
        @{Name='FreeGB';Expression={:Round($_.FreeSpace / 1GB, 2)}},
        @{Name='FreePercent';Expression={:Round(($_.FreeSpace / $_.Size) * 100, 1)}}
```

Investigate when the Windows system drive has:

- Less than approximately 15% free space
- Only a few gigabytes of free space
- Rapidly decreasing available space
- Unusually large temporary, profile, or log files

For detailed disk-space investigation and cleanup, follow:

```text
windows/disk-space.md
```

---

# 8. Check Disk Utilization and Storage Health

A drive can have sufficient free space and still cause poor performance.

Open:

```text
Task Manager → Performance → Disk
```

Look for:

- Active time remaining near 100%
- High response times
- Heavy usage when no expected task is running
- Performance that becomes worse when opening files or applications

Check the storage device's reported health:

```powershell
Get-PhysicalDisk |
    Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus, Size
```

Check for storage-related Windows events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'disk'
    StartTime    = (Get-Date).AddDays(-7)
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, LevelDisplayName, Message
```

Possible storage warning signs include:

- Disk errors in Event Viewer
- Repeated I/O errors
- Unusually high response times
- Clicking or abnormal mechanical sounds from a hard disk
- File corruption
- Windows freezing during file operations

Back up important data and escalate suspected hardware failure rather than repeatedly running repair commands.

---

# 9. Review Startup Applications

Open:

```text
Task Manager → Startup apps
```

Review applications with **High impact** or **Medium impact**.

Disable only unnecessary third-party applications from automatic startup.

Common candidates may include:

- Vendor update utilities
- Game launchers
- Unused communication applications
- Unnecessary cloud-sync clients
- Optional application helpers

Do not disable:

- Security software
- Endpoint management tools
- Required VPN software
- Device encryption components
- Required business applications
- Unknown corporate agents

After making a change, restart the computer and verify whether startup performance improves.

---

# 10. Identify Application-Specific Slowness

If only one application is slow:

1. Restart the application.
2. Check whether the application is updated.
3. Test the application with unnecessary add-ins disabled.
4. Check whether the application is accessing a network resource.
5. Test with another user profile when appropriate.
6. Repair or reinstall the application if organizational policy permits.
7. Review application-specific logs and Windows events.

Do not treat an application problem as a full Windows performance problem unless the rest of the system is also affected.

---

# 11. Check Windows Updates

Open:

```text
Settings → Windows Update
```

Check for:

- Pending updates
- Failed updates
- A required restart
- An update currently downloading or installing
- Performance issues that began immediately after an update

You can also view recent installed updates with PowerShell:

```powershell
Get-HotFix |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 10 HotFixID, Description, InstalledOn
```

For detailed Windows Update troubleshooting, follow:

```text
windows/windows-updates.md
```

---

# 12. Review Reliability Monitor

Open Reliability Monitor:

```text
perfmon /rel
```

Review the timeline around the date the slowdown began.

Look for:

- Application failures
- Windows failures
- Hardware errors
- Failed updates
- Driver installations
- Software installations
- Repeated failures involving the same application

Reliability Monitor is useful for connecting the beginning of a performance issue with a recent system change.

---

# 13. Review Event Viewer

Open Event Viewer:

```text
eventvwr.msc
```

Review:

```text
Windows Logs → System
Windows Logs → Application
```

Focus on events recorded near the time the slowdown occurred.

Look for recurring:

- Errors
- Critical events
- Application crashes
- Disk or storage errors
- Driver failures
- Service failures
- Resource exhaustion warnings

Use PowerShell to display recent system warnings and errors:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Level     = 2, 3
    StartTime = (Get-Date).AddDays(-3)
} -ErrorAction SilentlyContinue |
    Select-Object -First 30 TimeCreated, Id, ProviderName, LevelDisplayName, Message
```

An Event Viewer error is evidence to investigate, but its presence does not automatically prove that it caused the performance issue.

---

# 14. Check Windows System Files

Run these commands from PowerShell or Command Prompt as an administrator.

First, check the Windows component store:

```powershell
DISM.exe /Online /Cleanup-Image /ScanHealth
```

If corruption is detected, repair it:

```powershell
DISM.exe /Online /Cleanup-Image /RestoreHealth
```

Then check protected Windows system files:

```powershell
sfc /scannow
```

Restart the computer after repairs and test the original symptom again.

These commands should not be the first troubleshooting step. Run them when symptoms or collected evidence suggest Windows component or system-file corruption.

---

# 15. Run a Microsoft Defender Scan

Check Microsoft Defender status:

```powershell
Get-MpComputerStatus |
    Select-Object `
        AntivirusEnabled,
        RealTimeProtectionEnabled,
        AntivirusSignatureLastUpdated,
        QuickScanAge,
        FullScanAge
```

Run a quick scan when malware or unwanted software is suspected:

```powershell
Start-MpScan -ScanType QuickScan
```

Follow organizational security procedures if:

- Malware is detected.
- Microsoft Defender is disabled unexpectedly.
- Security definitions are outdated.
- An unknown process repeatedly consumes system resources.
- Browser redirects, pop-ups, or unauthorized applications are present.

---

# 16. Check the Power Plan

Display the active power plan:

```powershell
powercfg /getactivescheme
```

On laptops, test performance while connected to AC power.

Check:

```text
Settings → System → Power & battery
```

A battery-saving power mode can reduce performance. However, a device that becomes unusually slow or hot may also be experiencing thermal throttling or a hardware problem.

Do not change organization-managed power settings without authorization.

---

# 17. Separate Computer Slowness from Network Slowness

If Windows and local applications respond normally but websites, cloud services, VPN resources, or shared drives are slow, test the network separately.

Run:

```powershell
Test-NetConnection microsoft.com -Port 443
```

Test DNS resolution:

```powershell
Resolve-DnsName microsoft.com
```

Test the default gateway after identifying its address with `ipconfig`:

```powershell
ipconfig /all
```

```powershell
ping <default-gateway-address>
```

If the issue is network-related, follow the appropriate runbook under:

```text
networking/
```

---

# 18. Apply the Appropriate Fix

Apply the smallest change that addresses the evidence collected.

Possible resolutions include:

- Restarting or updating a malfunctioning application
- Disabling an unnecessary startup application
- Completing pending Windows updates
- Freeing disk space
- Repairing Windows system files
- Updating an approved driver
- Removing unauthorized or unwanted software
- Repairing or reinstalling an affected application
- Replacing failing storage or other hardware
- Escalating a security-related issue

Avoid making several changes at the same time. If multiple changes are made together, it may be impossible to identify the actual resolution.

---

# 19. Verify the Resolution

After applying the fix:

1. Restart the computer if required.
2. Repeat the scenario that originally caused the slowdown.
3. Confirm that CPU, memory, and disk usage have returned to expected levels.
4. Open the affected applications.
5. Check that Windows starts normally.
6. Review Event Viewer or Reliability Monitor for recurring failures.
7. Confirm satisfactory performance with the user.

Do not close the issue until the original symptom has been tested.

---

# 20. Escalation Criteria

Escalate the issue when:

- Storage or hardware failure is suspected.
- The computer repeatedly freezes or crashes.
- Performance remains poor after software troubleshooting.
- The system produces recurring disk, controller, or hardware errors.
- Malware or a security incident is suspected.
- Administrator access or another support team's involvement is required.
- The issue affects multiple users or systems.
- Reimaging or hardware replacement may be required.

Include all collected evidence in the escalation.

---

# Ticket Documentation Template

```text
Issue:
User reported that the computer was slow when [describe activity].

Scope:
The issue affected [entire computer/specific application/network resource].

Initial findings:
- System uptime:
- CPU usage:
- Memory usage:
- Disk usage:
- Available disk space:
- Top resource-consuming process:
- Relevant errors or events:

Troubleshooting performed:
- 
- 
- 

Root cause:
[Document the confirmed cause, or state that the cause remains under investigation.]

Resolution:
[Document the change that resolved the issue.]

Verification:
Repeated the original scenario and confirmed that [result]. User confirmed normal performance.

Escalation details, if applicable:
[Include event IDs, error messages, diagnostic results, and actions already completed.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed the exact symptom
- [ ] Determined whether one application or the entire system is affected
- [ ] Checked system uptime
- [ ] Restarted the computer when appropriate
- [ ] Recorded Windows and hardware information
- [ ] Checked CPU usage
- [ ] Checked memory usage
- [ ] Checked free disk space
- [ ] Checked disk utilization
- [ ] Reviewed startup applications
- [ ] Checked Windows Update
- [ ] Reviewed Reliability Monitor
- [ ] Reviewed relevant Event Viewer logs
- [ ] Checked Microsoft Defender status
- [ ] Tested system files when appropriate
- [ ] Separated local performance from network performance
- [ ] Applied one evidence-based fix
- [ ] Reproduced the original scenario
- [ ] Confirmed the resolution with the user
- [ ] Documented the root cause and resolution
