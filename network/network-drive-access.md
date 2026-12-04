# 📁 Network Drive Access Troubleshooting

## Overview

Use this runbook when a user cannot access a mapped network drive, UNC path, or SMB file share.

Common symptoms include:

- Mapped drive shows disconnected
- Access denied
- Network path not found
- Drive repeatedly disconnects
- Server can be pinged but share does not open
- Share works by IP but not hostname
- User can reach server but not one specific folder

The objective is to separate:

```text
Network connectivity
DNS
SMB
Authentication
Share permissions
NTFS permissions
Drive mapping
Server availability
```

---

# 1. Record the Resource

Record the exact path.

Example:

```text
\\fileserver01\Finance
```

Record:

```text
Server:
Share:
Mapped letter:
Error:
User:
VPN:
```

Do not document passwords.

---

# 2. Test DNS

Run:

```powershell
Resolve-DnsName fileserver01
```

If the hostname fails but IP access works, follow:

```text
networking/dns-issues.md
```

---

# 3. Test Server Connectivity

Run:

```powershell
Test-NetConnection fileserver01
```

Then test SMB:

```powershell
Test-NetConnection fileserver01 -Port 445
```

The key result is:

```text
TcpTestSucceeded
```

If TCP 445 cannot be reached, investigate:

- VPN
- Firewall
- Routing
- File server
- Network ACL
- SMB service

---

# 4. Test the UNC Path

In File Explorer:

```text
\\fileserver01\Finance
```

or PowerShell:

```powershell
Test-Path '\\fileserver01\Finance'
```

If:

```text
Server reachable
Port 445 reachable
Share path fails
```

investigate the share itself or permissions.

---

# 5. Check Existing Mappings

Run:

```powershell
Get-SmbMapping
```

or:

```text
net use
```

Record:

```text
Drive letter:
Remote path:
Status:
```

---

# 6. Test Without the Drive Letter

If:

```text
F:
```

fails, test:

```text
\\fileserver01\Finance
```

If UNC works but the mapped drive does not, investigate the mapping rather than network connectivity.

---

# 7. Check Authentication

Run:

```powershell
whoami
```

Confirm the expected Windows account is being used.

Do not ask the user to provide their password.

If necessary, inspect:

```text
Control Panel
→ Credential Manager
→ Windows Credentials
```

Look for outdated credentials associated with the affected server.

Remove stored credentials only when you understand the effect.

---

# 8. Distinguish Connectivity from Permissions

These are different:

```text
The network path was not found
```

versus:

```text
Access is denied
```

If the user reaches the server/share but sees:

```text
Access denied
```

the network may be functioning normally.

Investigate:

```text
Share permissions
NTFS permissions
Group membership
Authentication
```

Do not reset TCP/IP because of a permissions error.

---

# 9. Check VPN

If the share is internal:

```text
VPN disconnected
      ↓
Share unavailable
```

may be expected.

Connect to the approved VPN and retest:

```powershell
Test-NetConnection fileserver01 -Port 445
```

If VPN connects but the share remains unavailable, follow:

```text
networking/vpn-issues.md
```

---

# 10. Recreate the Mapping When Justified

If the UNC path works and only the mapping is damaged:

```text
net use
```

Remove the broken mapping:

```powershell
net use F: /delete
```

Recreate:

```powershell
net use F: \\fileserver01\Finance
```

Replace the drive letter/path with the approved configuration.

Do not manually recreate mappings that Group Policy or another management tool is supposed to deploy until you understand the policy.

---

# 11. Verify

Test:

```text
Open drive
Open file
Save approved test file
Close
Reopen
```

Confirm the user can perform the required operation, not merely see the folder.

---

# Quick Checklist

- [ ] Recorded UNC path
- [ ] Tested DNS
- [ ] Tested server connectivity
- [ ] Tested TCP 445
- [ ] Tested UNC path
- [ ] Checked mapped-drive status
- [ ] Tested without drive letter
- [ ] Checked user identity
- [ ] Distinguished permissions from connectivity
- [ ] Checked VPN
- [ ] Recreated mapping only when justified
- [ ] Verified file access
