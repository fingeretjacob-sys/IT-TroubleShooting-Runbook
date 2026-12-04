# 👤 Windows User Profile Troubleshooting

## Overview

Use this runbook when a Windows issue appears to affect one user's Windows profile rather than the entire computer.

Common symptoms include:

- User signs in with a temporary profile
- Desktop or settings appear missing
- User-specific applications fail
- Start menu or taskbar behaves incorrectly
- User settings repeatedly reset
- Sign-in takes unusually long
- OneDrive or other profile-based applications malfunction
- Windows works normally for another user
- Files under the user's profile cannot be accessed
- Applications work for other users but fail for one user

The objective is to determine whether the problem is caused by:

- Windows user profile corruption
- Temporary-profile loading
- Profile disk-space problems
- Permissions
- Corrupted user-specific application data
- Authentication
- OneDrive/profile-folder redirection
- Registry profile configuration
- A broader Windows problem

> **Troubleshooting principle:** Before rebuilding a profile, prove that the issue follows the user profile and not the entire computer.

---

# 1. Confirm the Problem

Ask the user:

- What happens after signing in?
- Is the desktop different than normal?
- Are files or shortcuts missing?
- Are Windows settings missing or reset?
- Does Windows report that a temporary profile was loaded?
- Are only certain applications affected?
- When did the issue begin?
- Did Windows recently update?
- Was the computer recently reimaged?
- Does restarting change anything?
- Does the issue happen every sign-in?
- Can another user sign in normally?

Record:

```text
User:
Computer:
Issue:
Issue started:
Temporary profile message:
Missing files:
Affected applications:
Recent Windows update:
Recent software change:
```

---

# 2. Determine Whether the Issue Is User-Specific

This is the most important isolation test.

When authorized, test another Windows account on the same computer.

```text
Original user
     ↓
Problem occurs
     ↓
Different user
     ↓
Works normally
```

This strongly suggests:

```text
User profile
User configuration
AppData
User-specific permissions
User-specific application settings
```

Compare that with:

```text
Original user → Problem

Different user → Same problem
```

This suggests a broader issue involving:

```text
Windows
Application installation
Driver
Hardware
Machine configuration
```

Do not rebuild the user's profile if every user experiences the same problem.

---

# 3. Restart Windows

Perform a normal restart:

```text
Start
→ Power
→ Restart
```

Do not immediately rebuild the profile.

A restart can resolve:

- Incomplete sign-in
- Locked profile files
- Temporary application conditions
- Pending Windows operations
- Services involved in profile loading

After restart, sign in again and test.

If the issue returns consistently, continue troubleshooting.

---

# 4. Confirm the Loaded User Profile

Open PowerShell as the affected user:

```powershell
$env:USERNAME
```

Then:

```powershell
$env:USERPROFILE
```

Expected example:

```text
C:\Users\jsmith
```

You can also run:

```powershell
whoami
```

and:

```powershell
whoami /user
```

The second command provides the user's security identifier:

```text
SID
```

Record:

```text
Username:
User profile path:
SID:
```

The SID is important when investigating how Windows maps the account to its profile.

---

# 5. Inspect User Profiles

Run:

```powershell
Get-CimInstance Win32_UserProfile |
    Select-Object `
        LocalPath,
        SID,
        Loaded,
        Special,
        LastUseTime
```

Example:

```text
LocalPath           Loaded
---------           ------
C:\Users\jsmith     True
C:\Users\admin      False
```

Look for:

- Duplicate profiles
- Unexpected profile folders
- Old profiles
- Temporary profiles
- Profile paths that do not correspond with the account

Do not delete profiles yet.

---

# 6. Check for a Temporary Profile

A user signed into a temporary profile may notice:

```text
Desktop looks new
Files appear missing
Settings are reset
Application configuration is missing
Changes disappear after sign-out
```

The profile path may also appear unexpected.

For example:

```text
C:\Users\TEMP
```

or another temporary path.

If Windows has loaded a temporary profile:

```text
STOP
```

Do not tell the user their files were deleted.

Their original profile may still exist under:

```text
C:\Users\<original-profile>
```

---

# 7. Check Whether the Original Profile Still Exists

Inspect:

```text
C:\Users
```

PowerShell:

```powershell
Get-ChildItem 'C:\Users' -Directory |
    Select-Object Name, FullName, LastWriteTime
```

Look for:

```text
Original username
Username.domain
Username.000
TEMP
Duplicate profile folders
```

Example:

```text
C:\Users\jsmith
C:\Users\jsmith.000
```

This can indicate Windows created another profile path instead of loading the original profile.

Do not delete either folder until the profile mapping has been investigated.

---

# 8. Protect the User's Data

Before making major profile changes, identify important data.

Common locations include:

```text
Desktop
Documents
Downloads
Pictures
Videos
Favorites
OneDrive
```

Example:

```text
C:\Users\<username>\Desktop
C:\Users\<username>\Documents
C:\Users\<username>\Downloads
```

Also consider application-specific data that may be stored under:

```text
AppData\Roaming
AppData\Local
```

Do not blindly copy the entire `AppData` folder into a new profile.

Doing so can reintroduce the configuration or corruption that caused the original problem.

---

# 9. Check OneDrive

Before assuming files are locally stored, determine whether the user uses OneDrive.

Look for:

```text
C:\Users\<username>\OneDrive*
```

Files may be:

```text
Local
Cloud-only
Synced
Redirected through Known Folder Backup
```

If Desktop, Documents, or Pictures are protected by OneDrive, the user's data may already exist in the cloud.

Do not manually move or delete synchronized folders without understanding the OneDrive configuration.

A profile rebuild can affect:

```text
OneDrive sign-in
Folder synchronization
Known Folder Backup
Local cache
```

---

# 10. Check Available Disk Space

Profile problems may occur if the system drive is extremely low on space.

Run:

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object `
        DriveLetter,
        @{Name='FreeGB';Expression={
            :Round($_.SizeRemaining / 1GB, 2)
        }},
        @{Name='FreePercent';Expression={
            :Round(($_.SizeRemaining / $_.Size) * 100, 1)
        }}
```

Low disk space can interfere with:

```text
Profile loading
Temporary files
Application configuration
Updates
OneDrive synchronization
```

If the system is low on storage, follow:

```text
windows/disk-space.md
```

---

# 11. Check Profile Size

A very large profile can cause:

```text
Long sign-ins
Long sign-outs
Synchronization delays
Backup problems
Profile migration delays
```

You can inspect the user's main folders individually.

For example:

```powershell
Get-ChildItem $env:USERPROFILE -Directory |
    Select-Object Name, FullName
```

Common areas to investigate:

```text
Downloads
Desktop
Documents
AppData
OneDrive
```

Do not assume a large profile is corrupted.

Profile size and profile corruption are different problems.

---

# 12. Check Permissions

Verify that the user has appropriate access to their profile directory.

Example:

```powershell
Get-Acl $env:USERPROFILE |
    Format-List
```

You can inspect a particular folder:

```powershell
Get-Acl "$env:USERPROFILE\Documents" |
    Format-List
```

Look for unexpected:

```text
Access denied errors
Missing user permissions
Inheritance problems
Ownership changes
```

Do not reset permissions across the entire user profile without understanding the existing ACL configuration.

Corporate management and application folders can have intentional permissions.

---

# 13. Check Event Viewer

Open:

```text
eventvwr.msc
```

Profile-specific troubleshooting should include:

```text
Applications and Services Logs
→ Microsoft
→ Windows
→ User Profile Service
→ Operational
```

Also review:

```text
Windows Logs
→ Application
```

Look around the user's sign-in time.

Record:

```text
Timestamp:
Event ID:
Provider:
Message:
```

Focus on events that correspond with the failed profile load or sign-in.

---

# 14. Check User Profile Service Events with PowerShell

When the User Profile Service operational log is available:

```powershell
Get-WinEvent `
    -LogName 'Microsoft-Windows-User Profile Service/Operational' `
    -ErrorAction SilentlyContinue |
    Sort-Object TimeCreated -Descending |
    Select-Object -First 30 `
        TimeCreated,
        Id,
        LevelDisplayName,
        Message
```

Review entries near the affected sign-in.

Look for references to:

```text
Profile path
User SID
Profile loading
Registry
File access
Temporary profile
```

Do not treat every historical profile event as relevant.

Match the timestamp to the user's problem.

---

# 15. Check the Profile Registry Mapping

Windows maintains profile mappings under:

```text
HKEY_LOCAL_MACHINE
\SOFTWARE
\Microsoft
\Windows NT
\CurrentVersion
\ProfileList
```

PowerShell:

```powershell
Get-ChildItem `
    'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList' |
    ForEach-Object {
        $profile = Get-ItemProperty $_.PSPath

        [PSCustomObject]@{
            SID              = $_.PSChildName
            ProfileImagePath = $profile.ProfileImagePath
        }
    }
```

Compare:

```text
User SID
        ↓
ProfileList SID
        ↓
ProfileImagePath
```

You want the SID for the user to map to the expected profile folder.

Example:

```text
S-1-5-21-...
        ↓
C:\Users\jsmith
```

---

# 16. Check for Duplicate or .bak Profile Entries

During some profile failures, troubleshooting may reveal unusual ProfileList entries such as:

```text
S-1-5-21-...
```

and:

```text
S-1-5-21-....bak
```

Do **not** immediately:

```text
Delete registry keys
Rename SIDs
Delete .bak entries
```

Treat registry modification as an advanced remediation step.

Before modifying ProfileList:

1. Confirm the user's SID.
2. Confirm the correct profile path.
3. Back up user data.
4. Export the affected registry key when appropriate.
5. Follow an approved procedure.
6. Document the original values.

Incorrect ProfileList changes can prevent Windows from loading the profile.

---

# 17. Check User-Specific Application Data

If only one application is affected for the user, the entire Windows profile may not need rebuilding.

Applications commonly store configuration under:

```text
%APPDATA%
%LOCALAPPDATA%
```

Example:

```text
C:\Users\<username>\AppData\Roaming
C:\Users\<username>\AppData\Local
```

Possible causes include:

```text
Corrupted cache
Corrupted configuration
Broken add-in
Application database
Authentication tokens
```

Follow:

```text
windows/application-not-responding.md
```

when the issue is isolated to one application.

Do not rebuild an entire Windows profile to fix one bad application cache unless necessary.

---

# 18. Test with a New Windows Profile

When appropriate and authorized, create or use another test profile.

Then test the original problem.

Example:

```text
Original profile
      ↓
Start menu fails

Test profile
      ↓
Start menu works
```

This strongly supports a user-profile-specific problem.

Another example:

```text
Original profile → Application fails
Test profile     → Application fails
```

This points away from profile corruption.

Investigate:

```text
Application
Windows
Drivers
Machine configuration
```

instead.

---

# 19. Decide Whether a Profile Rebuild Is Necessary

A profile rebuild should generally be considered after:

```text
Issue confirmed to one user
        ↓
Windows works for another user
        ↓
Application-specific fixes ruled out
        ↓
Disk space checked
        ↓
Profile events reviewed
        ↓
User data protected
        ↓
Profile corruption strongly suspected
```

Do not rebuild a profile simply because:

```text
Windows is acting weird.
```

A profile rebuild is disruptive and should have supporting evidence.

---

# 20. Prepare for Profile Rebuild

Before rebuilding:

Record:

```text
Username:
User SID:
Old profile path:
OneDrive status:
Important local files:
Required applications:
Mapped resources:
Application configuration:
```

Verify important user data.

Common folders include:

```text
Desktop
Documents
Downloads
Pictures
Favorites
```

Also identify data that may exist only under:

```text
AppData
```

for applications that require it.

Do not assume everything is synchronized.

---

# 21. Sign the User Out

The affected profile should not be actively loaded while performing profile replacement.

Confirm profile state using:

```powershell
Get-CimInstance Win32_UserProfile |
    Select-Object LocalPath, SID, Loaded
```

Example:

```text
LocalPath          Loaded
---------          ------
C:\Users\jsmith    False
```

Do not manipulate an actively loaded profile unless the documented procedure specifically requires it.

---

# 22. Preserve the Old Profile

Instead of immediately deleting the existing profile folder, preserve it when appropriate.

Example concept:

```text
C:\Users\jsmith
```

becomes:

```text
C:\Users\jsmith.old
```

This should only be done as part of an approved profile rebuild procedure and after confirming the profile is not loaded.

Preserving the original profile temporarily provides a source for recovering user data.

---

# 23. Create a Fresh Profile

After the corrupted profile mapping has been properly removed using the organization's approved procedure, have the user sign in again.

Windows should create a new profile.

Example:

```text
User signs in
      ↓
Windows creates new profile
      ↓
Desktop loads
      ↓
Test original issue
```

Before migrating significant amounts of data, test the original problem.

If the problem still occurs immediately in the new profile, the original profile may not have been the root cause.

---

# 24. Restore User Data Carefully

Restore appropriate user data such as:

```text
Documents
Desktop
Pictures
Favorites
Required downloads
```

When OneDrive is used, allow synchronization to restore cloud-backed data where appropriate.

Avoid copying the entire old profile over the new one.

Especially avoid blindly restoring:

```text
NTUSER.DAT
Entire AppData tree
Registry profile files
Unknown cache databases
```

Doing so may recreate the original problem.

---

# 25. Reconfigure Applications

After a new profile is created, some applications may require:

```text
Sign-in
OneDrive synchronization
Outlook configuration
Browser configuration
VPN configuration
Application preferences
Mapped resources
Printers
```

Use organizational deployment and configuration tools when available.

Do not manually reproduce settings that are automatically managed by:

```text
Group Policy
Intune
Entra ID
Application policy
```

Allow managed configuration to apply first.

---

# 26. Verify OneDrive Synchronization

For users relying on OneDrive:

1. Confirm OneDrive starts.
2. Confirm the expected organizational account is signed in.
3. Confirm required folders appear.
4. Confirm synchronization begins.
5. Check for synchronization errors.
6. Confirm important files are accessible.

Do not delete the old profile until important user data has been verified.

---

# 27. Verify the New Profile

Test:

```text
Sign in
Sign out
Restart
Sign in again
```

Then confirm:

- Desktop loads correctly.
- Start menu works.
- Taskbar works.
- User settings persist.
- Required applications start.
- Documents are available.
- OneDrive synchronizes.
- Network resources are accessible.
- Printers are available when required.

A profile that works once but fails after the next sign-in is not resolved.

---

# 28. Determine the Root Cause

Good ticket documentation should distinguish between:

```text
Profile confirmed corrupted
```

and:

```text
New profile resolved the issue, but exact corruption source was not identified.
```

Example:

```text
Root cause:
Issue was isolated to the user's Windows profile. The same applications
and Windows functions operated normally under a separate profile.
Recreating the user's profile resolved the issue.
```

That is better than:

```text
User profile was definitely corrupted.
```

when the exact corruption was never demonstrated.

---

# 29. Do Not Delete the Old Profile Immediately

Keep the old profile temporarily according to organizational policy until:

```text
User data verified
OneDrive verified
Documents verified
Application data verified
New profile stable
```

Then remove it according to the approved process.

Old profiles contain user data and should be handled according to organizational security and retention requirements.

---

# Escalation Criteria

Escalate when:

- Multiple users cannot load profiles.
- Temporary profiles repeatedly return.
- User Profile Service produces recurring errors.
- The profile cannot be removed or recreated.
- File permissions appear severely damaged.
- User data cannot be accessed.
- OneDrive synchronization or Known Folder Backup prevents safe migration.
- Group Policy appears to be causing the issue.
- Profile behavior suggests a domain/Entra authentication problem.
- Windows itself is corrupted.
- User data must be recovered from damaged storage.
- Local profile rebuild does not resolve the issue.

Include:

```text
Username
SID
Profile path
Temporary profile path
Relevant Event IDs
ProfileList findings
Disk space
OneDrive status
Test-user result
Troubleshooting performed
```

---

# Ticket Documentation Template

```text
Issue:
User reported [profile/sign-in/desktop/settings/application] issue.

User:
Computer:

Profile information:
Username:
SID:
Profile path:
Temporary profile:
OneDrive configured:

Scope testing:
Original user:
Test user:
Machine-wide issue:

Initial findings:
Disk space:
Profile loaded:
Duplicate profile:
Relevant Event IDs:
ProfileList findings:

Data preservation:
Desktop:
Documents:
Downloads:
OneDrive:
Application data:

Troubleshooting performed:
-
-
-

Root cause:
[Confirmed cause or evidence-based conclusion.]

Resolution:
[Profile repair / application repair / profile rebuild / other action.]

Verification:
User successfully signed in multiple times.
Desktop and settings loaded correctly.
Required applications functioned normally.
Required files were accessible.
OneDrive synchronization was verified where applicable.

Escalation:
[If applicable.]
```

---

# Quick Troubleshooting Checklist

- [ ] Confirmed exact user symptoms
- [ ] Restarted Windows
- [ ] Tested another user when appropriate
- [ ] Determined whether issue is user-specific
- [ ] Recorded username
- [ ] Recorded profile path
- [ ] Recorded user SID
- [ ] Checked loaded profiles
- [ ] Checked for temporary profile
- [ ] Checked for duplicate profile folders
- [ ] Protected user data
- [ ] Checked OneDrive
- [ ] Checked available disk space
- [ ] Checked profile permissions
- [ ] Reviewed User Profile Service events
- [ ] Checked ProfileList mapping when appropriate
- [ ] Investigated `.bak` entries carefully when applicable
- [ ] Ruled out application-specific issue
- [ ] Tested a fresh profile when appropriate
- [ ] Confirmed profile rebuild was justified
- [ ] Preserved old profile during migration
- [ ] Restored user files selectively
- [ ] Reconfigured required applications
- [ ] Verified OneDrive synchronization
- [ ] Tested multiple sign-ins/restarts
- [ ] Confirmed user settings persist
- [ ] Removed old profile only after data verification
- [ ] Documented root cause or evidence-based conclusion
