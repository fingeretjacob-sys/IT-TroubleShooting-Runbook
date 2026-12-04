# 🔄 Windows Update Troubleshooting

## Overview

Use this runbook when Windows updates fail to download, fail to install, repeatedly request a restart, remain stuck, or display an error code.

The objective is to:

1. Record the update and error code.
2. Confirm the device meets basic update requirements.
3. Identify whether the failure involves one update or the entire Windows Update process.
4. Repair the appropriate Windows component.
5. Verify the update installs successfully.
6. Document or escalate recurring failures.

> **Troubleshooting principle:** Record the update KB number and error code before clearing logs, resetting services, or removing update history.

---

# 1. Confirm the Problem

Ask the user:

- What message or error appears?
- When did the update problem begin?
- Is Windows attempting to install one specific update?
- Does the update fail during download or installation?
- Does the computer repeatedly request a restart?
- Does the update fail at the same percentage each time?
- Was the computer recently reimaged?
- Is the device connected to VPN?
- Is the device connected to AC power?
- Are other computers experiencing the same issue?
- Was a driver, application, or security product recently installed?

Determine which condition applies:

```text
Download failure:
Windows cannot download the update.

Installation failure:
The update downloads but fails during installation.

Restart loop:
Windows repeatedly requests a restart.

Stuck update:
Download or installation remains at one percentage for an extended period.

Rollback:
Windows attempts the update, restarts, and then removes or reverses it.

Missing updates:
Windows reports that no updates are available even though updates are expected.

Managed-device issue:
The device is controlled by Windows Update for Business, WSUS, Intune, or another management platform.
```

---

# 2. Record the Update and Error Code

Open:

```text
Settings
→ Windows Update
→ Update history
```

Record:

```text
Update name:
KB number:
Update type:
Failure date:
Error code:
Failure stage:
Restart required:
```

Example:

```text
Update name:
2026-11 Cumulative Update for Windows 11

KB number:
KB1234567

Error code:
0x80070070

Failure stage:
Installation
```

Do not record an example KB number as an actual finding. Use the exact information displayed on the affected computer.

The KB number identifies the update package. The error code helps identify the failure category.

---

# 3. Record Windows Information

Run:

```powershell
Get-ComputerInfo |
    Select-Object `
        CsName,
        WindowsProductName,
        WindowsVersion,
        OsBuildNumber,
        OsArchitecture
```

Record:

```text
Computer name:
Windows edition:
Windows version:
OS build:
Architecture:
```

You can also run:

```powershell
winver
```

This information is important because update availability and compatibility can depend on the Windows version, edition, architecture, and current build.

---

# 4. Check Whether the Device Is Managed

Before resetting Windows Update, determine whether the device receives updates through organizational management.

Possible management methods include:

- Windows Update for Business
- Microsoft Intune
- Windows Server Update Services
- Group Policy
- Configuration Manager
- Third-party patch management

Generate a Group Policy report:

```powershell
gpresult /h "$env:USERPROFILE\Desktop\gp-report.html"
```

Open the report and review policies related to:

```text
Windows Update
Windows Update for Business
Delivery Optimization
Device management
```

You can also inspect configured Windows Update policy values:

```powershell
Get-ItemProperty `
    'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' `
    -ErrorAction SilentlyContinue
```

On a managed device, an update may be:

- Deferred
- Paused
- Blocked by a safeguard hold
- Assigned through Intune
- Approved through WSUS
- Restricted by policy
- Scheduled for a maintenance window

Do not override organizational update policies without authorization.

---

# 5. Check Date, Time, and Time Zone

Incorrect system time can interfere with secure connections and update services.

Run:

```powershell
Get-Date
```

Check the time zone:

```powershell
Get-TimeZone
```

Check Windows Time service status:

```powershell
Get-Service W32Time
```

Verify that:

- Date is correct.
- Time is correct.
- Time zone is correct.
- The device can synchronize time.
- The Windows Time service is operating according to organizational policy.

Do not manually change time on a domain-managed computer unless required by the approved support procedure.

---

# 6. Check Internet Connectivity

Test name resolution:

```powershell
Resolve-DnsName download.windowsupdate.com
```

Test an HTTPS connection:

```powershell
Test-NetConnection download.windowsupdate.com -Port 443
```

If the device uses VPN, proxy, content filtering, or inspection software, determine whether it can reach the update service.

Check the WinHTTP proxy configuration:

```powershell
netsh winhttp show proxy
```

Possible signs of a connectivity problem include:

- DNS resolution failure
- Port 443 connection failure
- Proxy authentication errors
- VPN-specific failures
- Updates work on one network but not another
- Multiple devices at the same location are affected

If the device has general connectivity problems, follow:

```text
networking/no-internet.md
```

Do not reset network settings solely because an update failed.

---

# 7. Check Disk Space

Windows requires free disk space to:

- Download update packages
- Extract installation files
- Create temporary files
- Maintain rollback data
- Update the Windows component store

Run:

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object `
        DriveLetter,
        FileSystemLabel,
        HealthStatus,
        @{Name='SizeGB';Expression={:Round($_.Size / 1GB, 2)}},
        @{Name='FreeGB';Expression={:Round($_.SizeRemaining / 1GB, 2)}},
        @{Name='FreePercent';Expression={
            :Round(($_.SizeRemaining / $_.Size) * 100, 1)
        }}
```

As a practical support guideline, investigate when the Windows drive has:

- Less than 15% free space
- Only a few gigabytes available
- Insufficient space specifically reported by Windows Update
- Rapidly decreasing free space

Error code `0x80070070` commonly indicates insufficient disk space.

If storage is low, follow:

```text
windows/disk-space.md
```

Confirm that sufficient space remains after cleanup before retrying the update.

---

# 8. Restart the Computer

Check uptime:

```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

A restart may:

- Complete a pending servicing operation
- Release locked update files
- Restart Windows Update services
- Complete an earlier update
- Clear a temporary installation condition

Use:

```text
Start
→ Power
→ Restart
```

Do not use **Shut down** as a substitute when the objective is a complete Windows restart. Features such as Fast Startup can cause shutdown and startup to behave differently from Restart.

After restarting, return to:

```text
Settings → Windows Update
```

Select:

```text
Check for updates
```

---

# 9. Check for a Pending Restart

A device may be waiting for a previous update or installation to finish.

Check Windows Update:

```text
Settings → Windows Update
```

Look for:

- Restart required
- Pending restart
- Install now
- Retry
- Resume updates

The following PowerShell test checks several commonly used restart indicators:

```powershell
$rebootIndicators = [ordered]@{
    ComponentBasedServicing = Test-Path `
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending'

    WindowsUpdate = Test-Path `
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired'

    PendingFileRename = $null -ne (
        Get-ItemProperty `
            'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager' `
            -Name PendingFileRenameOperations `
            -ErrorAction SilentlyContinue
    ).PendingFileRenameOperations
}

[pscustomobject]$rebootIndicators
```

A pending-restart indicator is evidence that Windows or another installer expects a reboot. It does not necessarily reveal which installation created the condition.

---

# 10. Run the Built-In Windows Update Troubleshooter

Open:

```text
Settings
→ System
→ Troubleshoot
→ Other troubleshooters
→ Windows Update
→ Run
```

Record:

```text
Problems detected:
Repairs attempted:
Final result:
```

After the troubleshooter completes:

1. Restart if requested.
2. Return to Windows Update.
3. Check for updates again.
4. Record whether the same error returns.

The troubleshooter may correct common service, registration, and configuration problems, but it does not replace investigation of recurring failures.

---

# 11. Check Windows Update Services

Run:

```powershell
Get-Service `
    wuauserv,
    bits,
    cryptsvc,
    usosvc,
    trustedinstaller `
    -ErrorAction SilentlyContinue |
    Select-Object Name, DisplayName, Status, StartType
```

Relevant services include:

| Service | Purpose |
|---|---|
| `wuauserv` | Windows Update |
| `bits` | Background Intelligent Transfer Service |
| `cryptsvc` | Cryptographic Services |
| `usosvc` | Update Orchestrator Service |
| `trustedinstaller` | Windows Modules Installer |

Do not assume every service must always display `Running`. Some Windows services use manual or trigger-based startup and run only when needed.

Look for:

- A required service that cannot start
- A service that immediately stops with an error
- A service disabled by policy or unsupported modification
- Repeated service failures in Event Viewer

Do not permanently change managed service startup types without authorization.

---

# 12. Check Update History with PowerShell

List installed hotfixes:

```powershell
Get-HotFix |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 20 `
        HotFixID,
        Description,
        InstalledBy,
        InstalledOn
```

This can help establish:

- Which updates installed successfully
- The approximate date of the last successful update
- Whether the reported KB is already present

`Get-HotFix` does not display every type of Windows update. Use it alongside Windows Update history rather than treating it as a complete update inventory.

Check the current Windows build:

```powershell
Get-ComputerInfo |
    Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

---

# 13. Review Reliability Monitor

Open:

```text
perfmon /rel
```

Review the dates when the update failed.

Look for:

- Failed Windows updates
- Windows failures
- Driver installations
- Application failures
- Unexpected shutdowns
- Software installations

Select the event and choose:

```text
View technical details
```

Record the exact error and timestamp.

Reliability Monitor is useful for determining whether the update failure began after another system change.

---

# 14. Review Windows Update Event Logs

Open Event Viewer:

```text
eventvwr.msc
```

Navigate to:

```text
Applications and Services Logs
→ Microsoft
→ Windows
→ WindowsUpdateClient
→ Operational
```

Look for events matching the update failure time.

Record:

```text
Event ID:
Time:
Update or KB number:
Error code:
Message:
```

You can query recent update events with PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-WindowsUpdateClient/Operational'
    StartTime = (Get-Date).AddDays(-14)
} -ErrorAction SilentlyContinue |
    Sort-Object TimeCreated -Descending |
    Select-Object -First 50 `
        TimeCreated,
        Id,
        LevelDisplayName,
        Message
```

Correlate the event time with the failure shown in Windows Update history.

---

# 15. Generate the Windows Update Log

Run:

```powershell
Get-WindowsUpdateLog
```

Windows creates a readable log file, usually on the current user's desktop:

```text
WindowsUpdate.log
```

Search the log for:

- The KB number
- The error code
- `FATAL`
- `FAILED`
- The failure timestamp

Example:

```powershell
Select-String `
    -Path "$env:USERPROFILE\Desktop\WindowsUpdate.log" `
    -Pattern '0x800','FAILED','FATAL'
```

The generated log can be large. Focus on entries near the recorded failure time rather than treating every historical warning as relevant.

---

# 16. Check the Windows Component Store

Analyze the component store:

```powershell
DISM.exe /Online /Cleanup-Image /ScanHealth
```

Possible outcomes include:

```text
No component store corruption detected.
```

```text
The component store is repairable.
```

If corruption is detected, run:

```powershell
DISM.exe /Online /Cleanup-Image /RestoreHealth
```

After DISM finishes, run:

```powershell
sfc /scannow
```

Then restart Windows and retry the update.

Recommended sequence:

```text
DISM /ScanHealth
        ↓
DISM /RestoreHealth if needed
        ↓
SFC /scannow
        ↓
Restart
        ↓
Retry Windows Update
```

Record the final result of each command.

Do not repeatedly run DISM and SFC without reviewing their results.

---

# 17. Reset Windows Update Components

Use this step when:

- Updates repeatedly fail to download.
- The Windows Update cache appears damaged.
- Update services are stuck.
- The same update repeatedly fails after basic troubleshooting.
- DISM and SFC have completed successfully but the update problem remains.

Run PowerShell or Command Prompt as an administrator.

Stop the relevant services:

```powershell
Stop-Service wuauserv -Force
Stop-Service bits -Force
Stop-Service cryptsvc -Force
```

Rename the update cache folders:

```powershell
Rename-Item `
    'C:\Windows\SoftwareDistribution' `
    'SoftwareDistribution.old' `
    -ErrorAction Stop

Rename-Item `
    'C:\Windows\System32\catroot2' `
    'catroot2.old' `
    -ErrorAction Stop
```

Restart the services:

```powershell
Start-Service cryptsvc
Start-Service bits
Start-Service wuauserv
```

Restart the computer:

```powershell
Restart-Computer
```

After restart:

```text
Settings
→ Windows Update
→ Check for updates
```

Windows will recreate the renamed folders.

## Important considerations

Resetting these folders can:

- Remove locally cached update files
- Cause Windows to redownload update packages
- Make the visible update-history interface appear cleared or incomplete
- Take additional time on the next update scan

Installed updates are not uninstalled by renaming these cache folders.

Do not delete the `.old` folders immediately. First verify that Windows Update works and that the new folders were created successfully.

---

# 18. Check Delivery Optimization

Open:

```text
Settings
→ Windows Update
→ Advanced options
→ Delivery Optimization
```

Delivery Optimization helps Windows download update content.

Check its service:

```powershell
Get-Service DoSvc |
    Select-Object Name, DisplayName, Status, StartType
```

On managed devices, Delivery Optimization settings may be controlled through Intune or Group Policy.

Do not bypass managed peer-caching, bandwidth, or content-delivery policy without authorization.

Delivery Optimization is more likely to affect update downloading than failures that occur after the update has already downloaded.

---

# 19. Check for a Specific Update Failure

If only one update fails:

1. Record the KB number.
2. Confirm it applies to the installed Windows version and architecture.
3. Review its failure events.
4. Check whether a prerequisite or servicing-stack update is required.
5. Confirm sufficient disk space.
6. Repair Windows components if indicated.
7. Retry Windows Update.
8. Consider approved manual installation if appropriate.

Do not manually install an update package from an unofficial website.

For an approved manual installation, use the Microsoft Update Catalog and search for the exact KB number.

Verify:

- Windows version
- Windows release
- System architecture
- Product type
- Update classification

Installing a package for the wrong Windows version or architecture will fail or report that it is not applicable.

---

# 20. Check Common Error-Code Categories

The following examples can help classify the failure.

| Error code | Common direction to investigate |
|---|---|
| `0x80070070` | Insufficient disk space |
| `0x80070002` | Missing or damaged update files |
| `0x80070003` | Path or update-file problem |
| `0x80070005` | Access denied or permissions |
| `0x80070422` | Required service disabled or unavailable |
| `0x80070643` | Installation failure, MSI issue, or update-specific problem |
| `0x800F081F` | Required repair source files unavailable |
| `0x800F0831` | Missing package, manifest, or dependency |
| `0x80240034` | Update download or installation failure |

An error code provides a troubleshooting direction, not always the complete root cause.

For example, `0x80070643` can appear with different update types and should be investigated alongside:

- The KB number
- Update history
- Event Viewer
- Installation logs
- The affected product

---

# 21. Check Third-Party Interference

Update failures can sometimes involve:

- Third-party antivirus software
- VPN clients
- Disk-encryption software
- Endpoint security agents
- Network-filtering software
- “PC cleaner” or optimizer utilities
- Driver-management utilities

Do not disable corporate security software without authorization.

If interference is suspected:

1. Record the product and version.
2. Check whether the failure occurs consistently.
3. Review application and system events.
4. Follow the vendor's approved troubleshooting procedure.
5. Escalate to the security or endpoint-management team when necessary.

---

# 22. Check for Update Rollback

A rollback may appear as:

```text
We couldn't complete the updates.
Undoing changes.
Don't turn off your computer.
```

If Windows rolls back an update:

1. Record the exact message.
2. Wait for Windows to finish restoring the previous state.
3. Do not interrupt the rollback.
4. Review Windows Update history.
5. Check Event Viewer.
6. Check free disk space.
7. Check component-store health.
8. Record the KB number and error code.
9. Preserve relevant logs before resetting update components.

Repeatedly forcing the same update without gathering evidence may create additional downtime without revealing the cause.

---

# 23. Check Feature Update Requirements

Feature updates can fail because of:

- Insufficient disk space
- Incompatible drivers
- Incompatible applications
- Firmware requirements
- Security software
- Safeguard holds
- Unsupported hardware
- Damaged Windows components

Before attempting a feature update, confirm:

- The device model supports the target Windows release.
- BIOS and firmware meet organizational standards.
- Required drivers are available.
- Critical business applications are compatible.
- Important user data is synchronized or backed up.
- Device encryption recovery information is available.
- The computer is connected to AC power.

Do not force a feature update around an active safeguard hold without evaluating the compatibility risk.

---

# 24. Apply the Appropriate Resolution

Apply the smallest change supported by the evidence.

Possible resolutions include:

- Restarting the device
- Completing a pending restart
- Freeing disk space
- Correcting connectivity or proxy issues
- Allowing managed policy to refresh
- Running the Windows Update troubleshooter
- Repairing Windows components with DISM and SFC
- Resetting Windows Update cache folders
- Installing a specific approved update manually
- Updating an incompatible approved driver
- Removing or updating incompatible software
- Escalating a management-policy or deployment issue

Avoid applying several unrelated fixes simultaneously. If the update succeeds, you should be able to identify which action resolved the failure.

---

# 25. Verify the Resolution

After applying the fix:

1. Restart Windows if required.
2. Open Windows Update.
3. Select **Check for updates**.
4. Confirm the failed update installs successfully.
5. Restart again if requested.
6. Check update history.
7. Confirm no new update error appears.
8. Verify the current Windows build.
9. Confirm normal operation with the user.

Check the Windows build:

```powershell
Get-ComputerInfo |
    Select-Object `
        WindowsProductName,
        WindowsVersion,
        OsBuildNumber
```

Check the installed update when applicable:

```powershell
Get-HotFix -Id KB1234567 -ErrorAction SilentlyContinue
```

Replace `KB1234567` with the actual KB number.

Remember that not every update appears through `Get-HotFix`. Confirm status in Windows Update history as well.

---

# 26. Clean Up Reset Folders

If Windows Update works after the reset and new folders were successfully created, the renamed cache folders can be removed later with administrative approval:

```text
C:\Windows\SoftwareDistribution.old
C:\Windows\System32\catroot2.old
```

Confirm first that these active folders exist:

```text
C:\Windows\SoftwareDistribution
C:\Windows\System32\catroot2
```

Do not remove the `.old` folders until Windows Update has been tested successfully.

---

# Escalation Criteria

Escalate when:

- Update policy appears to be blocking or deferring the device incorrectly.
- Multiple managed devices fail on the same update.
- Intune, WSUS, Configuration Manager, or Group Policy requires investigation.
- The same KB repeatedly fails after component repair and cache reset.
- DISM cannot repair the Windows image.
- A feature update repeatedly rolls back.
- A safeguard hold or compatibility block is present.
- A business-critical driver or application is incompatible.
- The device cannot maintain sufficient free space.
- Update installation causes repeated crashes or unexpected restarts.
- In-place repair or reimaging may be required.
- Administrator or endpoint-management access is required.

Include the KB number, error code, logs, Windows build, and actions already completed.

---

# Ticket Documentation Template

```text
Issue:
Windows Update failed to [download/install/complete] on the user's device.

Affected update:
Update name:
KB number:
Update type:

Failure details:
Error code:
Failure stage:
Failure time:
Failure percentage, if applicable:

Device information:
Computer name:
Windows edition:
Windows version:
OS build:
Architecture:

Initial checks:
Internet connectivity:
Available disk space:
Pending restart:
Managed update policy:
Relevant service status:

Troubleshooting performed:
-
-
-

DISM result:
[Result]

SFC result:
[Result]

Relevant events:
- Event ID:
- Time:
- Message:

Root cause:
[Confirmed cause or state that the cause remains under investigation.]

Resolution:
[Document the action that resolved the failure.]

Verification:
The update installed successfully, Windows restarted normally, and Windows
Update reported no remaining error. Current OS build: [build].

Escalation details:
[Include KB number, error code, Event Viewer findings, logs, policy details,
and troubleshooting already completed.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed the exact Windows Update symptom
- [ ] Recorded the update name and KB number
- [ ] Recorded the error code
- [ ] Recorded Windows version and build
- [ ] Determined whether the device is managed
- [ ] Checked date, time, and time zone
- [ ] Checked internet and proxy connectivity
- [ ] Checked available disk space
- [ ] Restarted the computer
- [ ] Checked for a pending restart
- [ ] Ran the Windows Update troubleshooter
- [ ] Reviewed relevant Windows Update services
- [ ] Reviewed update history
- [ ] Reviewed Reliability Monitor
- [ ] Reviewed WindowsUpdateClient events
- [ ] Generated WindowsUpdate.log when needed
- [ ] Checked component-store health
- [ ] Ran DISM and SFC when appropriate
- [ ] Reset Windows Update components only when necessary
- [ ] Investigated the specific KB
- [ ] Checked for update rollback
- [ ] Considered policy, driver, and application compatibility
- [ ] Retried the update
- [ ] Verified successful installation
- [ ] Recorded the final Windows build
- [ ] Documented or escalated the result
