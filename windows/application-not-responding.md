# 🧊 Application Not Responding Troubleshooting

## Overview

Use this runbook when a Windows application freezes, stops responding, crashes, or must repeatedly be force-closed.

The objective is to determine whether the problem is caused by:

- A temporary application hang
- High CPU or memory usage
- An application-specific problem
- Corrupted application files
- Add-ins or extensions
- User-profile data
- Network dependencies
- Permissions
- Windows system problems
- An outdated or incompatible application
- A driver or hardware problem

> **Troubleshooting principle:** Determine whether the problem affects one application, one user, or the entire computer before making changes.

---

# 1. Confirm the Problem

Ask the user:

- Which application is affected?
- What were you doing when it stopped responding?
- Does the application eventually recover?
- Does it crash completely?
- Does Windows display **Not Responding**?
- Does this happen every time or intermittently?
- Does it happen with a specific file or action?
- When did the problem begin?
- Was the application recently updated?
- Are other applications affected?
- Are other users experiencing the same issue?
- Does restarting Windows temporarily resolve it?

Record:

```text
Application:
Version:
Issue started:
Frequency:
Specific action causing issue:
Specific file involved:
Other applications affected:
Other users affected:
Recent changes:
```

---

# 2. Determine the Scope

This is one of the most important steps.

## Only one application is affected

Example:

```text
Outlook freezes
Edge works
Teams works
File Explorer works
```

Focus primarily on:

- The application
- Add-ins
- Application configuration
- Application files
- Network dependencies
- User-specific application data

---

## Multiple applications are affected

Example:

```text
Outlook freezes
Teams freezes
Edge freezes
File Explorer is slow
```

The problem may be broader.

Check:

- CPU
- Memory
- Disk
- Windows
- Drivers
- Hardware

Refer to:

```text
windows/slow-computer.md
```

---

## Only one user is affected

If another Windows account works normally on the same computer, investigate:

- User profile
- Application configuration
- Cached data
- Add-ins
- User permissions

---

## Multiple users are affected

If the problem follows the computer rather than the user, investigate:

- Application installation
- Windows
- Drivers
- Device configuration
- Hardware

---

# 3. Give the Application Time to Recover

An application marked **Not Responding** is not necessarily permanently frozen.

Windows displays this state when the application is not processing window messages quickly enough.

Possible reasons include:

- Processing a large file
- Waiting for network storage
- Loading a large mailbox
- Performing a database operation
- Waiting on another process
- High CPU usage
- Heavy disk activity

Wait briefly before force-closing an application performing legitimate work.

Force-closing an application may cause unsaved data to be lost.

---

# 4. Check Task Manager

Open:

```text
Ctrl + Shift + Esc
```

Go to:

```text
Processes
```

Locate the affected application.

Review:

```text
CPU
Memory
Disk
Network
Status
```

Look for:

- Not Responding status
- Sustained high CPU
- Excessive memory usage
- Heavy disk activity
- Multiple unexpected instances
- Little or no resource activity while completely frozen

Record what the process was doing before terminating it.

---

# 5. Identify the Process

Use PowerShell:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 15 `
        Name,
        Id,
        CPU,
        @{Name='Memory_MB';Expression={
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

For a specific process:

```powershell
Get-Process -Name "processname"
```

Example:

```powershell
Get-Process -Name outlook
```

Useful information includes:

```text
Process name:
Process ID:
CPU time:
Memory usage:
Start time:
```

To retrieve more detail:

```powershell
Get-Process -Name "processname" |
    Select-Object `
        Name,
        Id,
        CPU,
        StartTime,
        Responding,
        @{
            Name='Memory_MB'
            Expression={[math]::Round($_.WorkingSet64 / 1MB, 2)}
        }
```

The `Responding` property can help determine whether Windows considers a graphical application's interface responsive.

---

# 6. End the Application When Necessary

If the application does not recover and the user understands that unsaved work may be lost:

```text
Task Manager
→ Processes
→ Application
→ End task
```

PowerShell can also terminate a process:

```powershell
Stop-Process -Name "processname"
```

For a completely unresponsive process:

```powershell
Stop-Process -Name "processname" -Force
```

Use `-Force` only when normal termination does not work.

Do not terminate:

- Unknown Windows processes
- Security software
- Endpoint-management agents
- System services

without understanding their purpose.

---

# 7. Restart the Application

After terminating the application:

1. Wait several seconds.
2. Reopen it.
3. Repeat the action that caused the freeze.
4. Determine whether the problem returns.

If the application works normally after reopening, continue monitoring.

If the problem consistently returns, continue troubleshooting.

---

# 8. Restart Windows

If the problem persists, restart Windows.

Check current uptime:

```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

Restarting can clear:

- Hung processes
- Locked application files
- Temporary memory conditions
- Stuck services
- Pending Windows operations

After restarting:

1. Open the affected application.
2. Reproduce the original activity.
3. Determine whether the freeze returns.

Do not consider a recurring problem permanently solved simply because restarting temporarily fixes it.

---

# 9. Check Resource Usage

If the application freezes when the computer is under heavy load, check system resources.

## CPU

```powershell
Get-Counter '\Processor(_Total)\% Processor Time' `
    -SampleInterval 2 `
    -MaxSamples 5
```

## Memory

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object `
        @{Name='TotalRAM_GB';Expression={
            [math]::Round($_.TotalVisibleMemorySize / 1MB, 2)
        }},
        @{Name='FreeRAM_GB';Expression={
            [math]::Round($_.FreePhysicalMemory / 1MB, 2)
        }}
```

## Disk

Open:

```text
Task Manager → Performance → Disk
```

If the computer is experiencing general resource pressure, follow:

```text
windows/slow-computer.md
windows/high-memory.md
windows/disk-space.md
```

---

# 10. Test Another File

If the application freezes when opening a particular file, test another known-good file.

Example:

```text
Excel freezes opening Budget.xlsx
        ↓
Open another spreadsheet
        ↓
Works normally?
```

If yes:

```text
Application may be working correctly
        ↓
Investigate the specific file
```

Possible causes include:

- File corruption
- Very large file size
- Broken links
- Complex formulas
- Embedded objects
- Unsupported formatting
- A file stored on an unavailable network location

Do not reinstall the entire application before determining whether the issue follows one file.

---

# 11. Test Local vs Network Files

If the affected file is stored on:

```text
Network share
SharePoint
OneDrive
Mapped drive
VPN resource
```

copy an appropriate test file locally and open it.

Example:

```text
Network file freezes
        ↓
Local copy works normally
        ↓
Investigate network/storage access
```

Test connectivity when necessary:

```powershell
Test-NetConnection servername
```

For SMB:

```powershell
Test-NetConnection servername -Port 445
```

If the application works locally but freezes on network resources, the application itself may not be the root cause.

---

# 12. Check Reliability Monitor

Open:

```text
perfmon /rel
```

Look for:

```text
Application failures
Application hangs
Windows failures
Recent software installations
Recent updates
```

Select the failure:

```text
View technical details
```

Record:

```text
Application name:
Application version:
Faulting module:
Exception code:
Failure time:
```

Reliability Monitor is especially useful for establishing whether the same application repeatedly fails.

---

# 13. Check Event Viewer

Open:

```text
eventvwr.msc
```

Navigate to:

```text
Windows Logs
→ Application
```

Look for events at the time of the freeze or crash.

Common events worth investigating include:

```text
Event ID 1000 - Application Error
Event ID 1001 - Windows Error Reporting
Event ID 1002 - Application Hang
```

These event IDs are useful starting points but should always be correlated with:

- Application name
- Timestamp
- Faulting module
- Error message

---

# 14. Retrieve Application Events with PowerShell

Run:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Application'
    Id        = 1000
