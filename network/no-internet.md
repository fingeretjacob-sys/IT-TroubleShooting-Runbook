# 🌍 No Internet Connectivity Troubleshooting

## Overview

Use this runbook when a Windows computer cannot access the internet.

The objective is to identify where connectivity stops:

```text
Computer
   ↓
Network adapter
   ↓
IP configuration
   ↓
Default gateway
   ↓
External network
   ↓
DNS
   ↓
Application/service
```

---

# 1. Determine the Scope

Ask:

- Wi-Fi or Ethernet?
- One computer or multiple?
- One website or everything?
- Does Windows show connected?
- Does VPN affect it?
- When did it begin?

If multiple users suddenly lose internet access, investigate infrastructure before rebuilding individual workstations.

---

# 2. Check Adapter

```powershell
Get-NetAdapter |
    Select-Object Name, Status, LinkSpeed
```

Confirm the intended adapter is:

```text
Up
```

---

# 3. Check IP Configuration

```powershell
ipconfig /all
```

Record:

```text
IPv4:
Subnet:
Gateway:
DHCP:
DNS:
```

If:

```text
169.254.x.x
```

follow:

```text
networking/dhcp-ip-address.md
```

---

# 4. Test Loopback

```text
ping 127.0.0.1
```

This checks the local TCP/IP stack.

---

# 5. Test the Gateway

```text
ping <default-gateway>
```

If the gateway fails, investigate:

```text
Wi-Fi
Ethernet
DHCP
Cable
Dock
VLAN
Local LAN
```

---

# 6. Test Beyond the Gateway

Test a known reachable external IP or organizational test endpoint.

If:

```text
Gateway works
External IP fails
```

investigate:

```text
Routing
Firewall
Internet connection
Upstream network
```

---

# 7. Test DNS

```powershell
Resolve-DnsName microsoft.com
```

If:

```text
External IP works
Hostname fails
```

follow:

```text
networking/dns-issues.md
```

---

# 8. Test HTTPS

```powershell
Test-NetConnection microsoft.com -Port 443
```

If DNS resolves but HTTPS fails, investigate:

```text
Firewall
Proxy
Web filtering
Routing
Destination
```

---

# 9. Check Wi-Fi vs Ethernet

Test another connection where possible.

```text
Wi-Fi fails
Ethernet works
```

Focus on wireless.

```text
Wi-Fi works
Ethernet fails
```

Focus on Ethernet/dock/cable.

---

# 10. Check VPN

Test:

```text
VPN disconnected
```

when organizational policy permits.

If internet fails only while connected to VPN, follow:

```text
networking/vpn-issues.md
```

---

# 11. Check Proxy

Run:

```powershell
netsh winhttp show proxy
```

Also review:

```text
Settings
→ Network & internet
→ Proxy
```

If only browser/web access fails while other services work, investigate proxy configuration.

---

# 12. Restart the Adapter When Appropriate

Example:

```powershell
Disable-NetAdapter -Name 'Wi-Fi' -Confirm:$false
Enable-NetAdapter -Name 'Wi-Fi'
```

> Do not disable the adapter carrying an active remote-support session.

---

# 13. Reset Network Stack as a Later Step

If evidence identifies a Windows networking problem:

```powershell
netsh winsock reset
netsh int ip reset
```

Restart afterward.

Do not use this as the first fix.

---

# 14. Verify

Confirm:

```text
Valid IP
Gateway reachable
DNS resolves
HTTPS works
User application works
```

Then confirm with the user.

---

# Quick Checklist

- [ ] Established issue scope
- [ ] Checked adapter
- [ ] Checked IP
- [ ] Checked for APIPA
- [ ] Tested gateway
- [ ] Tested external connectivity
- [ ] Tested DNS
- [ ] Tested HTTPS
- [ ] Compared Wi-Fi/Ethernet
- [ ] Checked VPN
- [ ] Checked proxy
- [ ] Reset network only when justified
- [ ] Tested user's original workflow
