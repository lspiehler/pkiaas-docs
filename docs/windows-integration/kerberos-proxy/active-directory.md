---
title: "Kerberos Proxy: Active Directory Prerequisites"
description: The proxy's DNS name, its service account (Local System or a gMSA) and the HTTP SPNs clients need for Kerberos.
---
Clients ask Kerberos for a ticket to `HTTP/<the proxy's DNS name>`. Only the account that owns that SPN can read the ticket, so the proxy's name and its service account go together. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## Choose the name and the account
| Clients reach the proxy at | Service account | SPNs |
|---|---|---|
| The server's own DNS name, such as `proxy01.corp.example` | **Local System** (the default) | None. The computer account has `HOST/`, which covers `HTTP/` |
| A name of its own, such as `enroll.corp.example` | A **gMSA** | `HTTP/enroll.corp.example` and `HTTP/enroll` on the gMSA |
| One name for several proxies ([High availability](high-availability.md)) | One **gMSA** shared by every proxy | As above, plus each server allowed to use the gMSA |

The name needs a DNS A record or CNAME that clients resolve to the proxy server or the load balancer. Clients must use the name. When they connect by IP address, Windows falls back to NTLM, which the proxy refuses.

**Only the service's account may hold the name's `HTTP/` SPN.** If another account has `HTTP/<name>`, for example an old service or an earlier gMSA, clients get tickets for that account and every login fails with access denied (0x803d0005). Check before you choose:

```powershell
setspn -Q HTTP/proxy01.corp.example
setspn -Q HTTP/proxy01
```

"No such SPN found" is right for Local System. If an account is listed, either run the service as that account if it is a gMSA the proxy server may use, or remove the SPN from it with `setspn -D HTTP/proxy01.corp.example <account>`.

## Make a gMSA
Run these in PowerShell as a domain admin. The KDS root key is needed once per forest. Adding one is a lasting change to the forest, so check first:

```powershell
Get-KdsRootKey     # if nothing is listed, add one and wait about 10 hours until every domain controller has it
Add-KdsRootKey -EffectiveImmediately
```

Then make the account, name the servers that may use it, and add its SPNs. In this example `CORP` is your domain's NetBIOS name and `PROXY01` is the proxy server's computer name.

```powershell
New-ADServiceAccount -Name wepgmsa -DNSHostName enroll.corp.example -PrincipalsAllowedToRetrieveManagedPassword 'PROXY01$'
setspn -S HTTP/enroll.corp.example 'CORP\wepgmsa$'
setspn -S HTTP/enroll 'CORP\wepgmsa$'
```

`setspn -S` refuses an SPN that another account already has. Remove it there first with `setspn -D`, or Kerberos can't tell which account the ticket is for. To add a server later, give the whole list again with `Set-ADServiceAccount wepgmsa -PrincipalsAllowedToRetrieveManagedPassword 'PROXY01$','PROXY02$'`.

On the proxy server, run these as administrator. A server that was just added to the list may need a restart, or `klist purge -li 0x3e7`, before its ticket shows the change.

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

The installer makes the service log on as the account the proxy's key was made for with `key create --account 'CORP\wepgmsa$'`. See [Install the proxy](install.md). Next is the [HTTPS certificate](https-certificate.md).
