---
title: Kerberos Enrollment Proxy
description: Let domain computers and users get PKIaaS.io certificates with their Active Directory login, as with AD CS, through a Kerberos enrollment proxy installed in your domain.
---
With a Kerberos enrollment proxy, domain computers and users get certificates with their Active Directory login, the way they do from Active Directory Certificate Services (AD CS). There are no passwords to hand out, and autoenrollment works from the first certificate. Who may enroll for each template is set by AD user, group or computer, as on the **Security** tab of an AD CS template.

The proxy is a Windows service on a member server of your domain. Domain members send their certificate requests to it. It logs them in with Kerberos, reads their names from Active Directory and relays each request to PKIaaS.io, signed with its own key. The CA's key never leaves PKIaaS.io, and PKIaaS.io never connects into your network. The proxy keeps one outgoing HTTPS connection open to it instead.

Each step below is one or two commands, then a check that proves it worked. The linked pages have the detail. Every step can be done with the [pkiaas command line](../cli/overview.md) and PowerShell, so an AI agent can follow it too.

## What you need
* A member server running **Windows Server 2025** or later, with outgoing HTTPS (port 443) to PKIaaS.io. If it goes out through a web proxy, give the installer that proxy as `WEBPROXY`, because the proxy doesn't use the server's Windows proxy settings.
* A domain admin for step 1, and the pkiaas command line logged in as someone who may change the CA.
* A Windows enrollment policy on the CA and templates with Windows settings. See [Set Up an Enrollment Policy](set-up-enrollment-policy.md), or run `pkiaas windows policy create --name <policy> --templates <template>,...`. For the templates, see [Windows Template Settings](windows-template-settings.md). With the command line, start from its [example files](windows-template-settings.md#with-the-command-line). In these steps, **policy** means that Windows enrollment policy, and `pkiaas windows policy list` lists them.
* Domain members that use a web proxy must reach the proxy server directly. See [Clients behind a web proxy](kerberos-proxy/group-policy.md#clients-behind-a-web-proxy).

## 1. Prepare Active Directory
Pick the DNS name clients will reach the proxy at, and the account the service runs as. Use Local System for one proxy server, and a group managed service account (gMSA) for several proxies under one name. A name other than the server's own needs a DNS A record and its `HTTP/` SPNs on the service's account.

To check, `setspn -Q HTTP/<name>` should find no account for the server's own name, or only the account the service runs as, which for Local System is the server's computer account. For a gMSA, `Test-ADServiceAccount <gMSA>` should say `True` on the proxy server and `setspn -L <gMSA>$` should list `HTTP/<name>`. See [Active Directory prerequisites](kerberos-proxy/active-directory.md).

## 2. Give the proxy an HTTPS certificate
The proxy needs a certificate for its name in the server's **Local Computer -> Personal** store, from an issuer your clients trust, and the service's account must be allowed to read its key. For a certificate from a PKIaaS.io CA, [trust the CA](kerberos-proxy/group-policy.md#1-trust-the-ca) in the domain first.

To check, `Get-ChildItem Cert:\LocalMachine\My -SSLServerAuthentication -DnsName <name>` should show it. See [HTTPS certificate](kerberos-proxy/https-certificate.md).

## 3. Install the proxy
To install by hand, create the proxy on PKIaaS.io, open the installer on the proxy server and paste the token it asks for. See [Install with the installer's pages](kerberos-proxy/installer-pages.md).

To install with a script, `pkiaas windows installer show` gives the download addresses, and [Download](kerberos-proxy/install.md#download) shows how to get the files by hand. On the proxy server, `windows-enrollment-proxy.exe key create` makes the proxy's key, `pkiaas windows proxy create` makes the proxy and a one-time token for that key, and the MSI installs silently with that token. [Install with a script](kerberos-proxy/install.md) has it all as one script.

To check, `pkiaas windows proxy show <proxy>` should show it enabled and **last seen** within a minute, and `https://<name>/health` should answer `200` on the proxy server.

## 4. Allow Kerberos logins
```
pkiaas windows policy update <policy> --allow-kerberos on
pkiaas windows directory list --search "Domain Computers" --type group
pkiaas windows template permission update <template> --sid <SID> --type group --name "Domain Computers" --enroll allow --autoenroll allow
```
Kerberos is switched on with `policy update`, because `policy create` has no flag for it. The directory search runs in your Active Directory through the proxy and gives the SID. Do the permission step for every template the policy offers, with the group of its accounts. Use **Domain Computers** for computer certificates, and **Domain Users** or a smaller group for user certificates.

To check, `pkiaas windows policy show <policy>` should list a Kerberos CEP URL for the proxy, and `pkiaas windows template permission list <template>` should list the group.

## 5. Point domain members at the proxy
Trust the CA across the domain. Then a Group Policy object gives domain members the Kerberos CEP URL with the authentication type **Windows integrated** and turns on autoenrollment.

To check, run `certutil -pulse` on a domain member, and `pkiaas windows issuance list --proxy <proxy>` should list its certificate. See [Group Policy and autoenrollment](kerberos-proxy/group-policy.md).

## More
* **High availability** - Run several proxies behind a load balancer, or several policy servers. See [High availability](kerberos-proxy/high-availability.md).
* **TPM and smart cards** - Keep keys in a TPM or on a smart card, and sign in to Windows with the card. See [TPM, Smart Card and YubiKey Certificates](tpm-and-smart-cards.md).
* **Troubleshooting** - The proxy's events and what clients show are in [Troubleshooting](kerberos-proxy/troubleshooting.md).
* **Update** - Open PowerShell with **Run as administrator** and run `windows-enrollment-proxy.exe update`. It installs the newest version PKIaaS.io offers after checking its SHA-256. `update --check` only reports.
* **Uninstall** - Uninstall the proxy in **Settings -> Apps**. This unregisters it, deletes its keys, settings and firewall rule, and disables it on PKIaaS.io. Versions 0.4.0 to 0.5.2 can't be uninstalled there and say that only an administrator can remove the proxy, even if you are one. To uninstall one of those, open PowerShell with **Run as administrator** and run:

    ```powershell
    $proxy = Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\* | Where-Object DisplayName -eq 'PKIaaS Windows enrollment proxy'
    msiexec /x $proxy.PSChildName
    ```
