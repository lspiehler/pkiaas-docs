---
title: Kerberos Enrollment Proxy
description: Let domain computers and users get PKIaaS.io certificates with their Active Directory login, as with AD CS, through a Kerberos enrollment proxy installed in your domain.
---
With a Kerberos enrollment proxy, domain computers and users get certificates with their Active Directory login, the way they do from Active Directory Certificate Services (AD CS): no passwords to hand out, and autoenrollment works from the first certificate. Who may enroll for each template is set by AD user, group or computer, as on an AD CS template's **Security** tab.

The proxy is a Windows service on a member server of your domain. Domain members send their certificate requests to it; it logs them in with Kerberos, reads their names from Active Directory and relays each request to PKIaaS.io, signed with its own key. The CA's key never leaves PKIaaS.io, and PKIaaS.io never connects into your network: the proxy keeps one outgoing HTTPS connection open to it.

Each step below is one or two commands, then a check that proves it worked. The linked pages have the detail. Every step can be done with the [pkiaas command line](../cli/overview.md) and PowerShell, so an AI agent can follow it too.

## What you need
* A member server running **Windows Server 2025** or later, with outgoing HTTPS (port 443) to PKIaaS.io.
* A domain admin for step 1, and the pkiaas command line logged in as someone who may change the CA.
* A Windows enrollment policy on the CA ([Set Up an Enrollment Policy](set-up-enrollment-policy.md), or `pkiaas windows policy create --name <policy> --templates <template>,...`) and templates with Windows settings ([Windows Template Settings](windows-template-settings.md); with the command line, start from its [example files](windows-template-settings.md#with-the-command-line)). In these steps, **policy** means that Windows enrollment policy: `pkiaas windows policy list` lists them.

## 1. Prepare Active Directory
Pick the DNS name clients will reach the proxy at, and the account the service runs as: Local System for the server's own name, or a group managed service account (gMSA) for a name of its own or several proxies under one name. A gMSA needs `HTTP/` SPNs for that name.

Check: `setspn -Q HTTP/<name>` finds no account (right for Local System) or only the service's own, and for a gMSA `Test-ADServiceAccount <gMSA>` says `True` on the proxy server and `setspn -L <gMSA>$` lists `HTTP/<name>`. [Active Directory prerequisites](kerberos-proxy/active-directory.md)

## 2. Give the proxy an HTTPS certificate
A certificate for the proxy's name in the server's **Local Computer › Personal** store, from an issuer your clients trust, with the service's account allowed to read its key.

Check: `Get-ChildItem Cert:\LocalMachine\My -SSLServerAuthentication -DnsName <name>` shows it. [HTTPS certificate](kerberos-proxy/https-certificate.md)

## 3. Install the proxy
`pkiaas windows installer show` gives the download addresses. On the proxy server, `windows-enrollment-proxy.exe key create` makes the proxy's key, `pkiaas windows proxy create` makes the proxy and a one-time token for that key, and the MSI installs silently with that token. [Install the proxy](kerberos-proxy/install.md) has it as one script.

Check: `pkiaas windows proxy show <proxy>` shows it enabled and **last seen** within a minute, and `https://<name>/health` answers `200` on the proxy server.

## 4. Allow Kerberos logins
```
pkiaas windows policy update <policy> --allow-kerberos on
pkiaas windows directory list --search "Domain Computers" --type group
pkiaas windows template permission update <template> --sid <SID> --type group --name "Domain Computers" --enroll allow --autoenroll allow
```
The directory search runs in your Active Directory through the proxy and gives the SID (Kerberos is switched on with `policy update`; `policy create` has no flag for it). Do the permission step for every template the policy offers, with the group of its accounts: **Domain Computers** for computer certificates, **Domain Users** or a smaller group for user certificates.

Check: `pkiaas windows policy show <policy>` lists a Kerberos CEP URL for the proxy, and `pkiaas windows template permission list <template>` lists the group.

## 5. Point domain members at the proxy
Trust the CA across the domain, then a Group Policy object gives domain members the Kerberos CEP URL (authentication **Windows integrated**) and turns on autoenrollment.

Check: on a domain member, `certutil -pulse`, then `pkiaas windows issuance list --proxy <proxy>` lists its certificate. [Group Policy and autoenrollment](kerberos-proxy/group-policy.md)

## More
* [High availability](kerberos-proxy/high-availability.md): several proxies behind a load balancer, or several policy servers.
* [Troubleshooting](kerberos-proxy/troubleshooting.md): the proxy's events and what clients show.
* **Update and uninstall**: `windows-enrollment-proxy.exe update` (elevated) installs the newest version PKIaaS.io offers after checking its SHA-256; `update --check` only reports. Uninstalling it (**Settings › Apps**, or `msiexec /x`) unregisters it, deletes its keys, settings and firewall rule, and disables it on PKIaaS.io.
