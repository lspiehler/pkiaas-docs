---
title: "Kerberos Proxy: HTTPS Certificate"
description: The proxy's HTTPS certificate, where it goes, and how to let a gMSA read its key.
---
Clients connect to the proxy over HTTPS. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## What it needs
* **Store** - The certificate goes in the proxy server's **Local Computer -> Personal** store (`Cert:\LocalMachine\My`), with its private key.
* **Names** - It needs the **Server Authentication** EKU, and the proxy's DNS name in its subject alternative names. For several proxies under one name, use that shared name.
* **Key** - Use an RSA or ECDSA key. Keys from Windows' own software providers work, both the Microsoft Software Key Storage Provider and the older CryptoAPI providers (CSP) that templates such as **Machine** and **Web Server** use. If the proxy can't open a key, the Event Log says why.
* **Issuer** - Your domain's clients must trust the issuer. A certificate from a CA in your domain works, and so does one from a PKIaaS.io CA the domain trusts. The issuer needs an RSA or ECDSA key too. Windows clients refuse a certificate from an ML-DSA CA, even when the certificate's own key is RSA or ECDSA.

Among the certificates whose subject alternative names include `CERTNAME` (by default its `PROXYNAME`), the proxy serves the one it can use that is valid now with the latest start date. `CERTTHUMBPRINT` pins one certificate instead. The Event Log names each certificate that was passed over and why, for example its name, its EKU, its key type, or a key it can't use. Event 104 names the certificate it serves. At 30 days before that certificate expires, the proxy writes event 200, and its **TLS** status on PKIaaS.io turns to expiring.

## Request one from AD CS
The certificate snap-in's **Request New Certificate** gives a usable key with a template that has the Server Authentication EKU and puts the proxy's name in the certificate, such as the built-in **Machine** template for the server's own name. To request one from a script instead, run this in an elevated PowerShell on the proxy server with your names. It uses the built-in **Web Server** template, which takes the name from the request and which domain admins may enroll for:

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
certreq -submit -q -attrib "CertificateTemplate:WebServer" -config "<CA server>\<CA name>" proxy-https.req proxy-https.cer
certreq -accept -q proxy-https.cer
```

`certutil -dump` on a domain member lists the CA's `Config` string for `-config`. The **Machine** template doesn't work here, because the CA then looks for the name in the account that submits the request, which is your user account.

## Request one from a PKIaaS.io CA
Trust the CA in your domain first, as in [Trust the CA](group-policy.md#1-trust-the-ca), and run `certutil -pulse` on the proxy server so it gets the CA's certificate. Make the INF file as in [Request one from AD CS](https-certificate.md#request-one-from-ad-cs). PKIaaS.io signs the request with a template that takes its names from the request, such as **Web Server**, which every new CA has. Run the two `certreq` commands on the proxy server. The `pkiaas` command can run on any computer where it is logged in, with `proxy-https.req` copied there and `proxy-https.cer` copied back. Neither file is a secret.

```powershell
certreq -new -q proxy-https.inf proxy-https.req
pkiaas request create --ca "Example CA" --csr proxy-https.req --template "Web Server" --approve --out proxy-https.cer
certreq -accept -q proxy-https.cer
```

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

* **A certreq renewal keeps the access** - Renewing with `certreq -enroll -machine -q -cert <thumbprint> renew` gives the new key the old key's permissions, with a new key or the same one, so the gMSA can read it. After a renewal by autoenrollment or the certificate snap-in, check the new key as in [Check](https-certificate.md#check).
* **A new certificate needs it again** - A certificate that replaces the old one in another way, for example a new request, a PFX import or a certificate lifecycle tool, has a key the gMSA can't read. Run the steps in [Let the service read the key](https-certificate.md#let-the-service-read-the-key) for it.

If the gMSA can't read the new certificate's key, the proxy keeps serving the old one and writes event 212 within an hour, naming the new certificate and how to fix it. With `CERTTHUMBPRINT` set, the proxy looks only at that certificate, so change the setting to the new thumbprint. Proxy versions before 0.5.0 say nothing until the old certificate expires, when clients can't connect and the proxy writes event 300. To check a new certificate yourself, run `icacls` on its key as in [Check](https-certificate.md#check).

## Check
```powershell
Get-ChildItem Cert:\LocalMachine\My -SSLServerAuthentication -DnsName enroll.corp.example
icacls $file.FullName      # lists CORP\wepgmsa$:(R)
```

If the service can't read the key and has no other certificate it can serve, the proxy writes event 300 ("…it has no private key on this server, or the service's account may not read it…") and clients can't connect. Next is [Install the proxy](install.md).
