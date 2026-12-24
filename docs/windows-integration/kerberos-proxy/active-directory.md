---
title: "Kerberos Proxy: Active Directory Prerequisites"
description: The proxy's DNS name, its service account (Local System or a gMSA) and the HTTP SPNs clients need for Kerberos.
---
Clients ask Kerberos for a ticket to `HTTP/<the proxy's DNS name>`. Only the account that owns that SPN can read the ticket, so the proxy's name and its service account go together. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## Choose the name and the account
| Clients reach the proxy at | Service account | SPNs |
|---|---|---|
| The server's own DNS name, such as `proxy01.corp.example` | **Local System** (the default) | None. The computer account has `HOST/`, which covers `HTTP/` |
| Another name for one server, such as `enroll.corp.example` | **Local System** | `HTTP/enroll.corp.example` and `HTTP/enroll` on the server's computer account |
| One name for several proxies ([High availability](high-availability.md)) | One **gMSA** shared by every proxy | `HTTP/<name>` and `HTTP/<short name>` on the gMSA, and each server allowed to use it |

The name needs a DNS A record that points at the proxy server, or at the load balancer. A CNAME doesn't work, because Windows then asks for a ticket for the name the CNAME points to. Clients must use the name. When they connect by IP address, the HTTPS certificate doesn't match and the connection fails with `0x80072f06` before any login. [How Kerberos logins work](kerberos-logins.md) explains the name and the account, and how to find out why a login fails.

**Only the service's account may hold the name's `HTTP/` SPN.** If another account has `HTTP/<name>`, for example an old service or an earlier gMSA, clients get tickets for that account and every login fails with access denied (0x803d0005). The proxy's event 201 then names the ticket's SPN and the command that moves it to the service's account. Check before you choose:

```powershell
setspn -Q HTTP/proxy01.corp.example
setspn -Q HTTP/proxy01
```

"No such SPN found" is right for the server's own name. For another name, the only account listed should be the one the service runs as, which is the server's computer account for Local System, or the gMSA. If another account is listed, remove the SPN from it with `setspn -D HTTP/<name> <account>`.

## Another name for one server
In this example `CORP` is your domain's NetBIOS name, `PROXY01` is the proxy server's computer name and `192.0.2.10` is its IP address. Add the A record in **DNS Manager**, or run this on a DNS server:

```powershell
Add-DnsServerResourceRecordA -ZoneName corp.example -Name enroll -IPv4Address 192.0.2.10
```

Then run these as a domain admin to give the server's computer account the name's SPNs:

```powershell
setspn -S HTTP/enroll.corp.example 'CORP\PROXY01$'
setspn -S HTTP/enroll 'CORP\PROXY01$'
```

To check, `setspn -L 'CORP\PROXY01$'` should list both, and `Resolve-DnsName enroll.corp.example` should show an A record with the server's address.

## Make a gMSA
Only several proxies under one name need a gMSA. Run these in PowerShell as a domain admin. The KDS root key is needed once per forest. Adding one is a lasting change to the forest, so check first:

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

On the proxy server, run these in an elevated PowerShell, signed in with a domain account that is an administrator of the server. A local account fails with "Unable to contact the server", because the commands look up the gMSA in Active Directory. A server that was just added to the list may need a restart, or `klist purge -li 0x3e7`, before its ticket shows the change.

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

The installer makes the service log on as the account the proxy's key was made for with `key create --account 'CORP\wepgmsa$'`, or the account you choose on the installer's pages. See [Install with the installer's pages](installer-pages.md) and [Install with a script](install.md). Next is the [HTTPS certificate](https-certificate.md).
