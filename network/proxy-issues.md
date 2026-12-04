# 🛡️ Proxy Troubleshooting

## Overview

Use this runbook when web traffic or an application fails because of incorrect or unavailable proxy configuration.

Common symptoms include:

- Browsers cannot access websites
- Some applications have internet while others do not
- Proxy authentication prompts repeatedly appear
- Internal sites work while external sites fail
- HTTPS connections fail
- Internet works on another network but not corporate network
- WinHTTP applications fail while browser access works

The objective is to distinguish:

```text
Internet connectivity
DNS
User proxy
WinHTTP proxy
PAC configuration
Authentication
Security filtering
Application-specific behavior
```

---

# 1. Confirm the Scope

Ask:

- Which application fails?
- Do browsers work?
- Does PowerShell/network testing work?
- Are internal websites affected?
- Are external websites affected?
- Does the issue occur on VPN?
- Are other users affected?

Record the exact error.

---

# 2. Confirm Basic Network Connectivity

Before investigating the proxy:

```powershell
ipconfig /all
```

Test:

```text
Default gateway
```

Then:

```powershell
Resolve-DnsName microsoft.com
```

If basic network or DNS connectivity fails, troubleshoot that first.

---

# 3. Check WinHTTP Proxy

Run:

```powershell
netsh winhttp show proxy
```

Possible output:

```text
Direct access (no proxy server)
```

or a configured proxy.

Record the existing configuration before changing anything.

---

# 4. Check Windows Proxy Settings

Open:

```text
Settings
→ Network & internet
→ Proxy
```

Review:

```text
Automatically detect settings
Use setup script
Use a proxy server
```

Corporate environments may use:

```text
PAC file
Automatic configuration
Managed proxy
Security service
```

Do not disable a managed proxy merely to make internet access work.

---

# 5. Check Browser vs Application

Compare:

```text
Browser access
```

against:

```powershell
Test-NetConnection microsoft.com -Port 443
```

Example:

```text
Port 443 works
Browser fails
```

Investigate:

```text
Browser
Proxy
PAC
Authentication
Web filtering
```

---

# 6. Check DNS

Resolve the proxy hostname when one is configured:

```powershell
Resolve-DnsName proxy.contoso.com
```

If the proxy itself cannot be resolved, the browser may be unable to send traffic through it.

Follow:

```text
networking/dns-issues.md
```

when appropriate.

---

# 7. Test Proxy Reachability

If the proxy uses a known hostname and port:

```powershell
Test-NetConnection proxy.contoso.com -Port <port>
```

Example:

```powershell
Test-NetConnection proxy.contoso.com -Port 8080
```

Use the organization's actual configuration.

If the proxy is unreachable:

```text
Client configuration
Routing
VPN
Firewall
Proxy service
```

become investigation areas.

---

# 8. Check PAC Configuration

A PAC file is:

```text
Proxy Auto-Configuration
```

It can determine whether traffic should:

```text
Use proxy
Bypass proxy
Use different proxy
Connect directly
```

Record the configured setup-script address from Windows Proxy settings.

Do not publish internal PAC URLs in a public GitHub repository.

If the PAC file cannot be retrieved or contains an incorrect rule, multiple websites may fail selectively.

---

# 9. Check VPN Behavior

Compare:

```text
VPN disconnected
```

and:

```text
VPN connected
```

A corporate VPN may change:

```text
Routes
DNS
Proxy accessibility
Web filtering path
```

If the proxy is only reachable through VPN, failure without VPN may be expected.

---

# 10. Check Authentication

Some proxy environments require user or device authentication.

Possible symptoms:

```text
Repeated credential prompt
HTTP 407 Proxy Authentication Required
Access denied page
Browser works after sign-in but application fails
```

Do not store credentials in scripts or plain-text configuration.

Investigate:

```text
User authentication
Device authentication
Kerberos/NTLM
Certificate
Security policy
```

according to organizational design.

---

# 11. Check WinHTTP vs User Proxy

An important distinction:

```text
Browser/user proxy configuration
```

and:

```text
WinHTTP proxy configuration
```

are not always identical.

This can explain:

```text
Browser works
Windows/service/application fails
```

Check:

```powershell
netsh winhttp show proxy
```

alongside Windows **Proxy** settings.

Do not force them to match unless the organization's configuration requires it.

---

# 12. Check Security Filtering

Web traffic may pass through:

```text
Microsoft Defender security controls
Zscaler
Netskope
Palo Alto
Cisco security products
Other secure web gateways
```

Do not disable corporate security software.

If filtering is suspected, record:

```text
Website:
Time:
Error:
Category/block page:
User:
Device:
```

then escalate through the approved security/network process.

---

# 13. Avoid Random Proxy Resets

Commands that change proxy configuration can disrupt managed environments.

Before changing anything, capture:

```powershell
netsh winhttp show proxy
```

and the Windows user proxy configuration.

Do not blindly run proxy-reset commands on corporate workstations.

The current proxy may be intentionally required.

---

# 14. Determine Root Cause

Example:

```text
Internet connection:
Working

DNS:
Working

HTTPS port:
Reachable

Browser:
Fails

Configured proxy:
proxy.contoso.com:8080

Proxy port:
Unreachable
```

Likely direction:

```text
Proxy service / routing / VPN / infrastructure
```

Another example:

```text
Browser works
Service fails

User proxy:
Correct

WinHTTP:
Incorrect stale proxy
```

Likely direction:

```text
WinHTTP-specific configuration
```

---

# 15. Verify

After remediation:

1. Confirm network access.
2. Confirm DNS.
3. Confirm proxy resolves.
4. Confirm proxy port is reachable.
5. Test browser.
6. Test affected application.
7. Test internal and external resources.
8. Test VPN state when relevant.

---

# Escalation Criteria

Escalate when:

- Multiple users cannot reach the proxy
- PAC file is unavailable
- Proxy rule requires modification
- Secure web gateway blocks legitimate traffic
- Authentication repeatedly fails
- Managed proxy policy is incorrect
- VPN routing to proxy fails
- Proxy infrastructure is unavailable

Include:

```text
Computer:
User:
Application:
Website/service:
Proxy configuration:
PAC configured:
Proxy reachability:
DNS result:
VPN state:
Exact error:
Time:
Other users affected:
```

---

# Quick Checklist

- [ ] Confirmed affected applications
- [ ] Verified base connectivity
- [ ] Verified DNS
- [ ] Checked WinHTTP proxy
- [ ] Checked Windows proxy settings
- [ ] Compared browser vs application
- [ ] Resolved proxy hostname
- [ ] Tested proxy port
- [ ] Checked PAC configuration
- [ ] Compared VPN states
- [ ] Checked authentication symptoms
- [ ] Distinguished user proxy from WinHTTP
- [ ] Considered security filtering
- [ ] Avoided disabling corporate security controls
- [ ] Avoided random proxy resets
- [ ] Verified original workflow
