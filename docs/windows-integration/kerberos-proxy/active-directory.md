---
title: "Kerberos Proxy: Active Directory Prerequisites"
description: The proxy's DNS name, its service account (Local System or a gMSA) and the HTTP SPNs clients need for Kerberos.
---
Clients ask Kerberos for a ticket to `HTTP/<the proxy's DNS name>`. Only the account that owns that SPN can read the ticket, so the proxy's name and its service account go together. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## Choose the name and the account
| Clients reach the proxy at | Service account | SPNs |
|---|---|---|
| The server's own DNS name, such as `proxy01.corp.example` | **Local System** (the default) | None: the computer account has `HOST/`, which covers `HTTP/` |
| A name of its own, such as `enroll.corp.example` | A **gMSA** | `HTTP/enroll.corp.example` and `HTTP/enroll` on the gMSA |
| One name for several proxies ([High availability](high-availability.md)) | One **gMSA** shared by every proxy | As above, plus each server allowed to use the gMSA |

The name needs a DNS A record (or CNAME) that clients resolve to the proxy server or the load balancer. Clients must use the name: by IP address, Windows falls back to NTLM, which the proxy refuses.

**Only the service's account may hold the name's `HTTP/` SPN.** If another account has `HTTP/<name>` (an old service, an earlier gMSA), clients get tickets for that account, and every login fails with access denied (0x803d0005). Check before you choose:

```powershell
setspn -Q HTTP/proxy01.corp.example
setspn -Q HTTP/proxy01
```

"No such SPN found" is right for Local System. If an account is listed, either run the service as that account (if it is a gMSA the proxy server may use), or remove the SPN from it (`setspn -D HTTP/proxy01.corp.example <account>`).

## Make a gMSA
In PowerShell as a domain admin. The KDS root key is needed once per forest; check first, as adding one is a lasting change to the forest:

```powershell
Get-KdsRootKey     # nothing listed: add one, then wait about 10 hours until every domain controller has it
Add-KdsRootKey -EffectiveImmediately
```

Then the account, the servers that may use it, and its SPNs (`CORP` is your domain's NetBIOS name, `PROXY01` the proxy server's computer name):

```powershell
New-ADServiceAccount -Name wepgmsa -DNSHostName enroll.corp.example -PrincipalsAllowedToRetrieveManagedPassword 'PROXY01$'
setspn -S HTTP/enroll.corp.example 'CORP\wepgmsa$'
setspn -S HTTP/enroll 'CORP\wepgmsa$'
```

`setspn -S` refuses an SPN another account has already: remove it there first (`setspn -D`), or Kerberos can't tell which account the ticket is for. To add a server later: `Set-ADServiceAccount wepgmsa -PrincipalsAllowedToRetrieveManagedPassword 'PROXY01$','PROXY02$'` (the whole list).

On the proxy server, as administrator (a new member of the list may need a restart, or `klist purge -li 0x3e7`, before its ticket shows the change):

```powershell
Install-WindowsFeature RSAT-AD-PowerShell
Install-ADServiceAccount wepgmsa
```

## Check
```powershell
Test-ADServiceAccount wepgmsa      # True, on the proxy server
setspn -L 'CORP\wepgmsa$'          # lists HTTP/enroll.corp.example and HTTP/enroll
Resolve-DnsName enroll.corp.example
```

The installer makes the service log on as the account the proxy's key was made for (`key create --account 'CORP\wepgmsa$'`, see [Install the proxy](install.md)). Next: [HTTPS certificate](https-certificate.md).
