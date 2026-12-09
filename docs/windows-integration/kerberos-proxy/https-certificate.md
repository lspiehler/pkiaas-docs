---
title: "Kerberos Proxy: HTTPS Certificate"
description: The proxy's HTTPS certificate, where it goes, and how to let a gMSA read its key.
---
Clients connect to the proxy over HTTPS. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## What it needs
* In the proxy server's **Local Computer › Personal** store (`Cert:\LocalMachine\My`), with its private key.
* The **Server Authentication** EKU, and the proxy's DNS name in its subject alternative names (for several proxies under one name, that shared name).
* An RSA or ECDSA key in a CNG key storage provider (such as the Microsoft Software Key Storage Provider). A key in a legacy CryptoAPI provider (CSP) can't be used: request the certificate with a template whose cryptography provider category is Key Storage Provider.
* An issuer your domain's clients trust. A certificate from a CA in your domain, or from a PKIaaS.io CA the domain trusts, both work.

The proxy serves, among the certificates whose subject alternative names include `CERTNAME` (by default its `PROXYNAME`), the one valid now with the latest start date; `CERTTHUMBPRINT` pins one certificate instead. A certificate passed over is named in the Event Log with the reason (its name, its EKU, its key type, or a key it can't use). Event 104 names the certificate it serves; at 30 days before its expiry it writes event 200, and the proxy's **TLS** status on PKIaaS.io turns to expiring.

## Let the service read the key
Local System can read every machine key. A gMSA needs **Read** on the certificate's private key. With the certificate manager: `certlm.msc` › **Personal › Certificates**, right-click the certificate › **All Tasks › Manage Private Keys…**, add `CORP\wepgmsa$` (Object Types: **Service Accounts**) and allow **Read**.

Or in PowerShell as administrator (`$thumbprint` is the certificate's thumbprint):

```powershell
$cert = Get-Item "Cert:\LocalMachine\My\$thumbprint"
$key = [System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPrivateKey($cert)
if (-not $key) { $key = [System.Security.Cryptography.X509Certificates.ECDsaCertificateExtensions]::GetECDsaPrivateKey($cert) }
$name = $key.Key.UniqueName
$file = Get-ChildItem "$env:ProgramData\Microsoft\Crypto\Keys\$name", "$env:ProgramData\Microsoft\Crypto\RSA\MachineKeys\$name" -ErrorAction SilentlyContinue | Select-Object -First 1
icacls $file.FullName /grant 'CORP\wepgmsa$:R'
```

## Check
```powershell
Get-ChildItem Cert:\LocalMachine\My -SSLServerAuthentication -DnsName enroll.corp.example
icacls $file.FullName      # lists CORP\wepgmsa$:(R)
```

If the service can't read the key, the proxy writes event 300 ("…it has no private key on this server, or the service's account may not read it…") and clients can't connect. Next: [Install the proxy](install.md).
