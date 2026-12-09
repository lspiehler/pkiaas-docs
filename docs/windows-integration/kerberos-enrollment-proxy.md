---
title: Kerberos Enrollment Proxy
description: Let domain computers and users get PKIaaS.io certificates with their Active Directory login, as with AD CS, through a Kerberos enrollment proxy installed in your domain.
---
With a Kerberos enrollment proxy, domain computers and users get certificates with their Active Directory login, the way they do from Active Directory Certificate Services (AD CS): no passwords to hand out, and autoenrollment works from the first certificate. Who may enroll for each template is set by AD user, group or computer, as on an AD CS template's **Security** tab.

The proxy is a Windows service on a member server of your domain. Domain members send their certificate requests to it, it logs them in with Kerberos, reads their names from Active Directory, and relays each request to PKIaaS.io, signed with its own key. The CA's key never leaves PKIaaS.io, and PKIaaS.io never connects into your network: the proxy keeps one outgoing HTTPS connection open to it.

## What you need
* A member server running **Windows Server 2025** or later for the proxy, with outgoing HTTPS (port 443) to PKIaaS.io.
* A DNS name clients reach the proxy at, such as `enroll.corp.example`, and an HTTPS certificate for it in the server's **Local Computer › Personal** store: the Server Authentication EKU, the name in its subject alternative names, and a key the service may read. Your domain's clients must trust its issuer.
* The [pkiaas command line](../cli/overview.md), logged in as someone who may change the CA.
* A Windows enrollment policy on the CA (see [Set Up an Enrollment Policy](set-up-enrollment-policy.md)), and templates with Windows settings (see [Windows Template Settings](windows-template-settings.md)).

## 1. Choose the service's account
The service runs as **Local System**, or as a **group managed service account** (gMSA). Clients ask Kerberos for a ticket to `HTTP/<the proxy's DNS name>`, and only the account that owns that name can read it:

* **Local System** - when clients use the server's own DNS name (such as `proxy01.corp.example`), nothing more is needed.
* **A gMSA** - for a name of its own (such as `enroll.corp.example`), and for running several proxies under one name.

To set up a gMSA, in PowerShell as a domain admin (the first command once per forest; the key is usable after about 10 hours, when every domain controller has it):

```powershell
Add-KdsRootKey -EffectiveImmediately
New-ADServiceAccount -Name wepgmsa -DNSHostName enroll.corp.example -PrincipalsAllowedToRetrieveManagedPassword 'PROXY01$'
setspn -S HTTP/enroll.corp.example 'CORP\wepgmsa$'
setspn -S HTTP/enroll 'CORP\wepgmsa$'
```

Then on the proxy server, as administrator:

```powershell
Install-WindowsFeature RSAT-AD-PowerShell
Install-ADServiceAccount wepgmsa
Test-ADServiceAccount wepgmsa   # True
```

The gMSA needs **Read** on the HTTPS certificate's private key: in `certlm.msc`, right-click the certificate › **All Tasks › Manage Private Keys…**, add `CORP\wepgmsa$` (Object Types: Service Accounts) and allow **Read**.

## 2. Install the proxy
Run this script in an elevated PowerShell on the proxy server. Set the four values at the top first; add `--account 'CORP\wepgmsa$'` to `key create` for a gMSA (the installer makes the service log on as the account the key was made for), and `--keystore tpm` to keep the key in the server's TPM. It downloads the proxy and its installer from PKIaaS.io and checks them against the SHA-256 PKIaaS.io lists, makes the proxy's signing key, creates the proxy on PKIaaS.io with a registration token for that key, and installs it silently.

```powershell
# Sets up the PKIaaS Windows enrollment proxy on this server, silently. Run it in an elevated PowerShell on the proxy
# server, a domain member running Windows Server 2025 or later, once the proxy's HTTPS certificate (an RSA or ECDSA
# key, the serverAuth EKU, a SAN with $ProxyName) is in LocalMachine\My, and with the pkiaas CLI installed and logged
# in (pkiaas login) as someone who may modify the CA.
$ErrorActionPreference = 'Stop'

$Server    = 'https://pkiaas.io'        # the platform
$Name      = 'Head office'              # the proxy's name on the platform
$Ca        = 'Example CA'               # the CA whose Windows enrollment policies take its Kerberos logins
$ProxyName = 'enroll.corp.example'      # the DNS name clients reach the proxy at

# the administrator's own temporary folder: no one else can write there
$work = Join-Path $env:TEMP 'pkiaas-proxy'
New-Item -ItemType Directory -Force -Path $work | Out-Null

# the program and its MSI, each checked against the SHA-256 the platform lists
$base = "$Server/cli/windows-enrollment-proxy"
$sums = (Invoke-WebRequest -UseBasicParsing "$base/SHA256SUMS").Content -split "`n" | Where-Object { $_ -match '^[0-9a-f]{64}  windows-enrollment-proxy-' }
function Get-Checked([string]$Suffix) {
    $line = $sums | Where-Object { $_.EndsWith($Suffix) } | Select-Object -First 1
    $hash, $file = $line -split '  '
    $version = $file -replace '^windows-enrollment-proxy-(.+)-x64\..+$', '$1'
    $path = Join-Path $work $file
    Invoke-WebRequest -UseBasicParsing "$base/$version/$file" -OutFile $path
    if ((Get-FileHash -Algorithm SHA256 $path).Hash -ne $hash.ToUpper()) { Remove-Item $path; throw "$file doesn't match its SHA-256" }
    $path
}
$exe = Get-Checked '-x64.exe'
$msi = Get-Checked '-x64.msi'

# 1. this server's signing key (non-exportable, a machine key); the token is made for its thumbprint
$key = & $exe key create --json | ConvertFrom-Json
if ($LASTEXITCODE) { throw 'key create failed' }

# 2. the proxy on the platform, and its one-time registration token (60 minutes) in a file only we can read
$token = Join-Path $work 'proxy.token'
pkiaas windows proxy create --name $Name --thumbprint $key.thumbprint --serves $Ca --ca $Ca --out $token
if ($LASTEXITCODE) { throw 'pkiaas windows proxy create failed' }

# 3. install: registers with the token, then starts the service
$log = Join-Path $work 'install.log'
$p = Start-Process msiexec.exe -Wait -PassThru -ArgumentList @('/i', "`"$msi`"", '/qn', '/norestart', '/l*v', "`"$log`"",
    "TOKENFILE=`"$token`"", "SERVER=$Server", "PROXYNAME=$ProxyName")
Remove-Item $token
if ($p.ExitCode -ne 0) { throw "The installer failed ($($p.ExitCode)): see $log and the Application event log (source windows-enrollment-proxy)" }
& 'C:\Program Files\PKIaaS\windows-enrollment-proxy\windows-enrollment-proxy.exe' registration show

# the downloads, the install log and the lock file key create left beside the program
Remove-Item -Recurse -Force $work
```

The installer registers the proxy with the token, sets the service's account, opens the port in Windows Firewall for the proxy's program (rule "PKIaaS Windows enrollment proxy (HTTPS)"; `CONFIGUREFIREWALL=off` leaves Windows Firewall to you, for example when it is managed by Group Policy) and starts the service. The proxy appears on **Windows (CEP/CES) › Proxies** in PKIaaS.io with its address, when it was last seen and its certificate's expiry.

Installer properties (`msiexec /i … /qn NAME=value`): `TOKENFILE` (full path), `SERVER`, `PROXYNAME`, `PORT` (443), `CERTNAME` or `CERTTHUMBPRINT` (which certificate to serve), `DIRECTORYSEARCH` (on or off), `CONFIGUREFIREWALL` (on or off) and `WEBPROXY`. An upgrade keeps the values it isn't given; `default` puts one back to its default. A change of `PROXYNAME` or `PORT` needs a new token (`pkiaas windows proxy update <ID> --new-secret --thumbprint <THUMBPRINT> --out <FILE>`), since PKIaaS.io must learn the new address.

## 3. Allow Kerberos logins
1. Open the policy in **Windows (CEP/CES) › Policies**, check **Kerberos** on the **General** tab and save.
2. On each template's **Security** tab, add who may **Enroll** and **Autoenroll**: users, groups or computers, searched in your Active Directory through the proxy. Group membership comes from the caller's Kerberos ticket, so a change applies once the computer or user gets a new ticket (after a restart or sign-in, or `klist purge`).
3. The policy's **Connection** tab now lists a **Kerberos address** for each proxy: `https://<the proxy's DNS name>/policies/<policy ID>/cep`.

## 4. Trust and Group Policy
1. **Trust the CA** across the domain: publish its root certificate to Active Directory as an enterprise admin, `certutil -dspublish -f root.cer RootCA`, or add it in a Group Policy object under **Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies › Trusted Root Certification Authorities**. For certificates used to log in to Active Directory (smart card or certificate logon), also `certutil -dspublish -f root.cer NTAuthCA` (and the issuing CA's certificate, if it isn't the root). Computers and domain controllers pick these up at their next Group Policy refresh; `certutil -pulse` does it at once.
2. **Point domain members at the proxy** in a Group Policy object linked to their OU: **Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies › Certificate Services Client - Certificate Enrollment Policy**. Set **Configuration Model** to **Enabled**, click **Add…**, enter the Kerberos address, choose **Windows integrated** as the Authentication type, click **Validate Server**, then **Add**. Check **Default** and click OK. Do the same under **User Configuration** for user certificates.
3. **Turn on autoenrollment**: **Certificate Services Client - Auto-Enrollment**, **Configuration Model** = **Enabled**, with **Renew expired certificates…** and **Update certificates that use certificate templates** checked.
4. **If clients log in with NTLM** (the proxy's event 201 says "the client logged in with NTLM"), they reached it by an IP address or a name without an SPN, or Windows didn't treat the name as an intranet site: use the proxy's DNS name, check its SPN (step 1), and add `https://<the proxy's DNS name>` to the Local Intranet zone, for example with **Computer Configuration › Policies › Administrative Templates › Windows Components › Internet Explorer › Internet Control Panel › Security Page › Site to Zone Assignment List** (value `1`). The proxy takes only Kerberos.

Computers enroll at their next Group Policy refresh (`gpupdate /force`, then `certutil -pulse`). Certificates issued through the proxy are listed in **Windows (CEP/CES) › Issuance**, which you can filter by SID and by proxy.

## Update and uninstall
`windows-enrollment-proxy.exe update` (elevated, in the proxy's folder) installs the newest version PKIaaS.io offers, after checking its SHA-256; `update --check` only reports. Uninstalling the proxy in **Settings › Apps** (or `msiexec /x`) unregisters it, deletes its keys, settings and firewall rule, and disables it on PKIaaS.io.

## Troubleshooting
The proxy writes to the **Application** event log under the source `windows-enrollment-proxy`: 1xx information, 2xx warnings, 3xx errors, each saying what to do. A refused login (event 201) or a request PKIaaS.io refused (event 202) names the client's address and a request ID; the CA's log on PKIaaS.io says more.

What clients show (`Get-Certificate`, `certreq`, and the **CertificateServicesClient-CertEnroll** events 13 and 82 in their Application log):

| Client error | Meaning |
|---|---|
| `WS_E_ENDPOINT_NOT_FOUND 0x803d000d` | The policy is disabled, deleted, or the address is wrong. |
| `WS_E_ENDPOINT_TOO_BUSY 0x803d0012` | PKIaaS.io didn't take the proxy's request: the proxy is disabled or doesn't serve the CA, or PKIaaS.io is unreachable. The proxy's event 202 says which. |
| `WS_E_ENDPOINT_ACCESS_DENIED 0x803d0005` | The login was refused: for a gMSA, the `HTTP/` SPNs are missing (step 1). |
| `0x803d0006` or `12029`, after a wait | The client can't reach the proxy's port: check Windows Firewall on the proxy server. |
| `CERT_E_WRONG_USAGE 0x800b0110` on a renewal | The certificate isn't in its renewal period yet (the template's **Renewal period**). |
| `CRYPT_E_NOT_FOUND` | No template the caller may enroll for: check the template's **Security** tab. A group change applies once the caller has a new Kerberos ticket. |
