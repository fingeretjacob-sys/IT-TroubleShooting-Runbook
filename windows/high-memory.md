# 🧠 High Memory Usage Troubleshooting

## Overview

Use this runbook when a Windows computer is experiencing consistently high memory usage, low available RAM, freezing, application crashes, or performance degradation caused by memory pressure.

The objective is to determine whether high memory usage is caused by:

- Normal workload
- A memory-intensive application
- Too many applications running simultaneously
- A memory leak
- Excessive paging
- Startup applications
- A Windows service or background process
- Insufficient physical RAM

> **Important:** High memory usage alone does not mean there is a problem. Focus on whether memory pressure is causing noticeable performance issues.

---

# 1. Confirm the Symptoms

Ask the user:

- When did the slowdown begin?
- Does the computer become slower throughout the day?
- Which applications are normally open?
- Does restarting temporarily fix the problem?
- Does a specific application become slow or unresponsive?
- Did the issue begin after installing or updating software?
- Are applications crashing with memory-related errors?

A system that performs normally after restarting but gradually becomes slower may indicate a process consuming progressively more memory.

---

# 2. Check Overall Memory Usage

Open:

```text
Task Manager → Performance → Memory
```

Record:

```text
Installed RAM:
Memory in use:
Available memory:
Committed memory:
Cached memory:
Memory percentage:
```

As a practical troubleshooting guideline:

| Memory Usage | Interpretation |
|---|---|
| Below 70% | Usually normal |
| 70–85% | Monitor workload |
| 85–90% | Investigate |
| 90–100% sustained | Significant memory pressure likely |

These are diagnostic guidelines, not strict failure thresholds.

A computer using 80% of its RAM while performing normally may not have a problem.

---

# 3. Check Available Memory with PowerShell

Run:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object `
        @{Name='TotalRAM_GB';Expression={[math]::Round($_.TotalVisibleMemorySize / 1MB, 2)}},
        @{Name='FreeRAM_GB';Expression={[math]::Round($_.FreePhysicalMemory / 1MB, 2)}}
```

Example:

```text
TotalRAM_GB FreeRAM_GB
----------- ----------
16.00       1.24
```

If very little physical memory remains available while the system is slow, continue investigating which processes are consuming it.

---

# 4. Identify High-Memory Processes

In Task Manager:

```text
Task Manager → Processes → Memory
```

Sort the **Memory** column from highest to lowest.

You can also use PowerShell:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 15 `
        Name,
        Id,
        @{Name='Memory_MB';Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}}
```

This shows the processes currently holding the largest working sets.

Look for:

- One application consuming several gigabytes of RAM
- Multiple instances of the same application
- Applications the user is no longer using
- Processes whose memory usage continues increasing
- Unknown processes consuming large amounts of memory

Do not terminate an unfamiliar Windows or corporate process without identifying it first.

---

# 5. Understand Working Set vs Committed Memory

Task Manager and PowerShell can display different types of memory usage.

### Working Set

The working set is memory currently held in physical RAM by the process.

PowerShell:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name,
        @{Name='WorkingSet_MB';Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}}
```

### Private Memory

Private memory belongs specifically to that process and cannot be shared with another process.

```powershell
Get-Process |
    Sort-Object PrivateMemorySize64 -Descending |
    Select-Object -First 10 Name,
        @{Name='PrivateMemory_MB';Expression={[math]::Round($_.PrivateMemorySize64 / 1MB, 2)}}
```

When investigating a suspected memory leak, watching **private memory over time** can be particularly useful.

---

# 6. Check for a Possible Memory Leak

A memory leak occurs when an application continues allocating memory without properly releasing memory it no longer needs.

Common pattern:

```text
Application starts
      ↓
Memory: 500 MB
      ↓
Memory: 1 GB
      ↓
Memory: 2 GB
      ↓
Memory: 4 GB
      ↓
System becomes slow
      ↓
Application restarted
      ↓
Memory returns to normal
```

To monitor a suspected process:

```powershell
Get-Process -Name "processname" |
    Select-Object Name,
        Id,
        @{Name='Memory_MB';Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}},
        @{Name='PrivateMemory_MB';Expression={[math]::Round($_.PrivateMemorySize64 / 1MB, 2)}}
```

Replace:

```text
processname
```

with the actual process name.

Examples might include:

```powershell
Get-Process -Name msedge
```

or:

```powershell
Get-Process -Name outlook
```

Record memory usage at different times.

If the application's memory consistently increases without dropping during normal use, investigate the application further.

---

# 7. Check Memory Counters

Use Windows Performance Counters:

```powershell
Get-Counter '\Memory\Available MBytes'
```

You can collect multiple samples:

```powershell
Get-Counter '\Memory\Available MBytes' `
    -SampleInterval 5 `
    -MaxSamples 12
```

This monitors available memory for approximately one minute.

Another useful counter is:

```powershell
Get-Counter '\Memory\Pages/sec' `
    -SampleInterval 5 `
    -MaxSamples 12
```

`Pages/sec` shows paging activity between memory and storage.

High paging activity combined with:

- Very low available RAM
- Slow application switching
- Heavy disk activity
- System freezing

can indicate significant memory pressure.

Do not interpret a single spike in `Pages/sec` as a problem. Look for sustained behavior that correlates with the user's symptoms.

---

# 8. Check Virtual Memory

Open:

```text
System Properties
→ Advanced
→ Performance Settings
→ Advanced
→ Virtual memory
```

Windows normally manages the paging file automatically.

In most environments, leave:

```text
Automatically manage paging file size for all drives
```

enabled unless there is a documented reason to configure it manually.

Do not disable the Windows paging file as a general performance fix.

The paging file allows Windows to move less-active memory pages from physical RAM to storage when necessary.

---

# 9. Review Startup Applications

Open:

```text
Task Manager → Startup apps
```

Look for unnecessary applications automatically starting with Windows.

Examples might include:

- Unused communication applications
- Vendor utilities
- Game launchers
- Optional cloud-sync applications
- Application update agents

Before disabling anything, determine whether it is required by the organization.

Do not disable:

- Security software
- Endpoint management software
- Required VPN clients
- Device encryption components
- Corporate monitoring agents
- Required business applications

After disabling unnecessary startup applications, restart and compare memory usage.

---

# 10. Check Browser Memory Usage

Modern browsers can consume significant RAM because:

- Each tab may run separate processes.
- Browser extensions consume memory.
- Web applications can be memory intensive.
- Background tabs may continue running scripts.

In Task Manager you may see many processes such as:

```text
msedge.exe
chrome.exe
```

Multiple browser processes are normal.

If browser memory usage appears excessive:

1. Close unused tabs.
2. Restart the browser.
3. Review unnecessary extensions.
4. Update the browser.
5. Test using a new browser session.
6. Monitor whether memory usage grows again.

Do not assume the browser has a memory leak simply because multiple processes are present.

---

# 11. Check Windows Updates

Verify that Windows is current:

```text
Settings → Windows Update
```

Look for:

- Pending updates
- Failed updates
- Pending restart
- Recently installed updates
- Driver updates

You can view recently installed updates with:

```powershell
Get-HotFix |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 10 HotFixID, Description, InstalledOn
```

If the memory problem began immediately after an update, document the update and investigate before removing anything.

Refer to:

```text
windows/windows-updates.md
```

for detailed update troubleshooting.

---

# 12. Check Event Viewer

Open:

```text
eventvwr.msc
```

Review:

```text
Windows Logs → System
Windows Logs → Application
```

Look around the time the system experienced memory problems.

Search for:

- Resource exhaustion
- Application crashes
- Application hangs
- Service failures
- Repeated errors from the suspected application

A particularly useful Windows event for memory investigations is:

```text
Event ID 2004
Resource-Exhaustion-Detector
```

When present, investigate which processes were consuming memory when Windows detected resource exhaustion.

Do not assume every warning or error in Event Viewer caused the issue. Correlate timestamps with the user's symptoms.

---

# 13. Check Reliability Monitor

Open:

```text
perfmon /rel
```

Look for:

- Application failures
- Application hangs
- Windows failures
- Software installations
- Driver installations
- Windows updates

Pay particular attention to failures that started around the same time as the memory problem.

---

# 14. Determine Whether the Device Has Enough RAM

Sometimes nothing is malfunctioning.

The user's workload may simply exceed the amount of physical RAM installed.

For example:

```text
Installed RAM:     8 GB

Normal workload:
Microsoft Teams
Outlook
Edge with 15 tabs
Excel
OneDrive
Security software
Corporate management agents
```

The applications may all be behaving correctly while collectively creating memory pressure.

Before recommending additional RAM, establish that:

1. Memory usage is consistently high.
2. The user's workload is legitimate.
3. No individual process is malfunctioning.
4. Startup applications have been reviewed.
5. Paging is contributing to poor performance.
6. The computer supports a memory upgrade.

On devices with soldered memory, RAM may not be upgradeable.

---

# 15. Apply the Appropriate Fix

Depending on the root cause:

### Application consuming excessive memory

- Restart the application.
- Update it.
- Disable unnecessary add-ins.
- Repair or reinstall it if appropriate.
- Escalate repeatable memory-leak behavior.

### Too many applications running

Close unnecessary applications and review startup programs.

### Browser consuming excessive memory

Reduce unnecessary tabs and extensions and restart the browser.

### Insufficient RAM

Consider a memory upgrade or device replacement according to organizational hardware standards.

### Resource exhaustion caused by an unknown process

Identify the executable and publisher before taking action.

### Security concern

Run approved endpoint-security scans and follow the organization's security incident procedure.

---

# 16. Verify the Resolution

After making a change:

1. Restart the computer if necessary.
2. Reopen the user's normal applications.
3. Reproduce the original workload.
4. Check memory utilization.
5. Check available memory.
6. Monitor the suspected process.
7. Confirm that performance remains stable.

Useful verification commands:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object `
        @{Name='FreeRAM_GB';Expression={[math]::Round($_.FreePhysicalMemory / 1MB, 2)}}
```

and:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name,
        @{Name='Memory_MB';Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}}
```

Compare the results with the initial measurements.

---

# Escalation Criteria

Escalate when:

- Memory usage returns to 90–100% shortly after restarting.
- A business application appears to have a repeatable memory leak.
- Resource exhaustion events repeatedly occur.
- Windows crashes or restarts unexpectedly.
- Hardware problems are suspected.
- The device does not have sufficient RAM for its required workload.
- Malware or unauthorized software is suspected.
- Administrator or vendor involvement is required.

Include your collected evidence when escalating.

---

# Ticket Documentation Template

```text
Issue:
User reported slow performance/high memory usage.

Installed RAM:
[Amount]

Memory usage during issue:
[Percentage]

Available memory:
[Amount]

Highest memory-consuming processes:
1.
2.
3.

Relevant Event IDs:
[Events]

Troubleshooting performed:
-
-
-

Root cause:
[Confirmed cause or still under investigation]

Resolution:
[Action taken]

Verification:
Recreated the user's normal workload and monitored memory usage.
Memory remained at approximately [X]% and system performance was normal.

Escalation details:
[If applicable]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed user symptoms
- [ ] Checked installed RAM
- [ ] Checked memory utilization
- [ ] Checked available memory
- [ ] Identified top memory-consuming processes
- [ ] Checked for increasing process memory
- [ ] Checked paging activity when appropriate
- [ ] Reviewed startup applications
- [ ] Reviewed browser usage
- [ ] Checked Windows Update
- [ ] Checked Event Viewer
- [ ] Checked Reliability Monitor
- [ ] Determined whether workload exceeds available RAM
- [ ] Applied one evidence-based change
- [ ] Recreated the user's normal workload
- [ ] Verified memory usage after troubleshooting
- [ ] Documented findings
