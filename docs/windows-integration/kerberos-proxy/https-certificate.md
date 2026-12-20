---
title: "Kerberos Proxy: HTTPS Certificate"
description: The proxy's HTTPS certificate, where it goes, and how to let a gMSA read its key.
---
Clients connect to the proxy over HTTPS. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## What it needs
* **Store** - The certificate goes in the proxy server's **Local Computer -> Personal** store (`Cert:\LocalMachine\My`), with its private key.
* **Names** - It needs the **Server Authentication** EKU, and the proxy's DNS name in its subject alternative names. For several proxies under one name, use that shared name.
* **Key** - Use an RSA or ECDSA key in a CNG key storage provider, such as the Microsoft Software Key Storage Provider. A key in a legacy CryptoAPI provider (CSP) can't be used, so request the certificate with a template whose cryptography provider category is Key Storage Provider.
* **Issuer** - Your domain's clients must trust the issuer. A certificate from a CA in your domain works, and so does one from a PKIaaS.io CA the domain trusts.

Among the certificates whose subject alternative names include `CERTNAME` (by default its `PROXYNAME`), the proxy serves the one that is valid now with the latest start date. `CERTTHUMBPRINT` pins one certificate instead. The Event Log names each certificate that was passed over and why, for example its name, its EKU, its key type, or a key it can't use. Event 104 names the certificate it serves. At 30 days before that certificate expires, the proxy writes event 200, and its **TLS** status on PKIaaS.io turns to expiring.

## Request one from AD CS
With a template whose cryptography provider category is **Key Storage Provider**, the certificate snap-in's **Request New Certificate** gives a usable key. An older template, such as the built-in **Machine** or **Web Server** (schema version 1), makes a legacy CSP key unless the request asks for a KSP. To do that, run this in an elevated PowerShell on the proxy server with your names:

```powershell
@"
[NewRequest]
Subject = "CN=enroll.corp.example"
KeyAlgorithm = RSA
KeyLength = 2048
ProviderName = "Microsoft Software Key Storage Provider"
MachineKeySet = TRUE
KeyUsage = 0xa0
[EnhancedKeyUsageExtension]
OID = 1.3.6.1.5.5.7.3.1
[Extensions]
2.5.29.17 = "{text}"
_continue_ = "dns=enroll.corp.example"
"@ | Set-Content proxy-https.inf
certreq -new -q proxy-https.inf proxy-https.req
certreq -submit -q -attrib "CertificateTemplate:Machine" -config "<CA server>\<CA name>" proxy-https.req proxy-https.cer
certreq -accept -q proxy-https.cer
```

`certutil -dump` on a domain member lists the CA's `Config` string for `-config`. Use a template the proxy server may enroll for. That is **Machine** for the server's own name, or a template that takes the subject from the request, such as **Web Server**, for another name.

## Let the service read the key
Local System can read every machine key. A gMSA needs **Read** on the certificate's private key. In the certificate manager, open `certlm.msc` and navigate to **Personal -> Certificates**. Right-click the certificate, choose **All Tasks -> Manage Private Keys…**, add `CORP\wepgmsa$` with the object type **Service Accounts** and allow **Read**.

Or run this in PowerShell as administrator, where `$thumbprint` is the certificate's thumbprint:

```powershell
$cert = Get-Item "Cert:\LocalMachine\My\$thumbprint"
$key = [System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPrivateKey($cert)
if (-not $key) { $key = [System.Security.Cryptography.X509Certificates.ECDsaCertificateExtensions]::GetECDsaPrivateKey($cert) }
$name = $key.Key.UniqueName
$file = Get-ChildItem "$env:ProgramData\Microsoft\Crypto\Keys\$name", "$env:ProgramData\Microsoft\Crypto\RSA\MachineKeys\$name" -ErrorAction SilentlyContinue | Select-Object -First 1
icacls $file.FullName /grant 'CORP\wepgmsa$:R'
```

## Renewing with a gMSA
Local System can read every machine key, so a new certificate works with no change. A gMSA can only read the keys it was allowed to read.

* **A Windows renewal keeps the access** - Renewing with `certreq -enroll -machine -q -cert <thumbprint> renew` gives the new key the old key's permissions, with a new key or the same one, so the gMSA can read it.
* **A new certificate needs it again** - A certificate that replaces the old one in another way, for example a new request, a PFX import or a certificate lifecycle tool, has a key the gMSA can't read. Run the steps in [Let the service read the key](#let-the-service-read-the-key) for it.

If the gMSA can't read the new certificate's key, the proxy keeps serving the old one and writes event 212 within an hour, naming the new certificate and how to fix it. Proxy versions before 0.5.0 say nothing until the old certificate expires, when clients can't connect and the proxy writes event 300. To check a new certificate yourself, run `icacls` on its key as in [Check](#check).

## Check
```powershell
Get-ChildItem Cert:\LocalMachine\My -SSLServerAuthentication -DnsName enroll.corp.example
icacls $file.FullName      # lists CORP\wepgmsa$:(R)
```

If the service can't read the key, the proxy writes event 300 ("…it has no private key on this server, or the service's account may not read it…") and clients can't connect. Next is [Install the proxy](install.md).
