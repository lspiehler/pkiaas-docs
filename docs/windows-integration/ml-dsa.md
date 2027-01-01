---
title: ML-DSA Certificates on Windows
description: Learn how to issue and automatically renew post-quantum ML-DSA certificates on Windows 11 and Windows Server 2025 with PKIaaS.io.
---
PKIaaS.io supports ML-DSA certificates on Windows. ML-DSA is a signature algorithm designed to withstand attacks from quantum computers. Windows creates the key, then requests and renews the certificate through the same enrollment policies as RSA and ECDSA certificates. See [ML-DSA](../post-quantum-cryptography/ml-dsa.md) for more information about the algorithm and its security levels.

## Prerequisites
* Computers with Windows 11 or Windows Server 2025 and the latest updates.
* An [enrollment policy](set-up-enrollment-policy.md). The CA itself does not need an ML-DSA key.
* Applications that support ML-DSA certificates.

## Certificates for Logging In
Windows cannot log in to an enrollment policy with an ML-DSA certificate. This matters for computers outside of a domain, because they log in with a certificate to renew. These computers need two certificates, each from its own template.

| Certificate | Purpose | **Client Authentication** in the template |
| --- | --- | --- |
| RSA or ECDSA | Logs in to the enrollment policy and renews both certificates | Checked |
| ML-DSA | Your own purpose, such as code signing | Unchecked |

If a computer had an ML-DSA certificate for client authentication, it could no longer renew any of its certificates from that CA. PKIaaS.io prevents this. It does not allow such a template in an enrollment policy with **Client certificate** logins. The same applies to templates with the **Any Purpose** extended key usage or with no extended key usage.

Domain computers that use the [Kerberos enrollment proxy](kerberos-enrollment-proxy.md) log in with their Active Directory account, so they only need the ML-DSA certificate. To use ML-DSA with **Client Authentication** on these computers, choose an enrollment policy without **Client certificate** logins.

## 1. Configure the Key Usage
ML-DSA keys can sign but cannot encrypt, so the key usage of the template must match.

1. Navigate to **Certificate Templates -> Manage Templates**, click on the template, and select "Edit Template".
2. On the **Key Usage** tab, uncheck **Key Encipherment** and make sure **Digital Signature** is checked.
3. Under **Extended Key Usage**, check what the certificate is for, such as **Code Signing**.
4. Save the template.

## 2. Configure the Windows Settings
Navigate to **Windows (CEP/CES) -> Templates** and click on the template. If it is not in the list, click "Add" to give it Windows settings. Configure these settings and click "Save". The last column is the field in the file for `pkiaas windows template update`.

| Tab | Field | Value | In the file |
| --- | --- | --- | --- |
| General | **Compatibility** | Windows Server 2008 or later | `template.schemaVersion` is `3` or `4` |
| Request Handling | **Purpose** | Signature | `key.purpose` is `signature` |
| Cryptography | **Provider category** | Key Storage Provider | `key.providerCategory` is `ksp` |
| Cryptography | **Algorithm name** | **ML-DSA:44**, **ML-DSA:65**, or **ML-DSA:87** | `key.algorithm` is `ML-DSA-44`, `ML-DSA-65`, or `ML-DSA-87` |
| Cryptography | **Providers** | **Microsoft Software Key Storage Provider** | `key.providers` is `["Microsoft Software Key Storage Provider"]` |

The algorithm sets the **Minimum key size** and the **Request hash**, so you cannot change them. In the file, set `key.size` and `key.hash` to `null`.

Finally, add the template to the enrollment policy on the policy's **Templates** tab. For computers outside of a domain, add the template of the RSA or ECDSA certificate to the same policy.

## 3. Enroll and Renew
* **Domain computers** - With the [Kerberos enrollment proxy](kerberos-enrollment-proxy.md), Windows requests and renews the certificate automatically.
* **Computers outside of a domain** - Follow [Autoenrollment and Renewal](autoenrollment-and-renewal.md#computers) with the RSA or ECDSA template first. Then request the ML-DSA certificate manually once. Windows renews both certificates automatically.

To make sure a certificate has an ML-DSA key, run this command in PowerShell.

```powershell
Get-ChildItem Cert:\LocalMachine\My | Format-Table Subject, NotAfter, @{n='Key';e={$_.PublicKey.Oid.Value}}
```

Windows shows the algorithm as one of these OIDs.

| Algorithm | OID |
| --- | --- |
| ML-DSA-44 | `2.16.840.1.101.3.4.3.17` |
| ML-DSA-65 | `2.16.840.1.101.3.4.3.18` |
| ML-DSA-87 | `2.16.840.1.101.3.4.3.19` |

## Templates in Active Directory Certificate Services
When you select ML-DSA in the template console of Active Directory Certificate Services (AD CS), the console sets the minimum key size to 1048576. Windows cannot create a request with this value and shows the error `0x80070057`. Templates on PKIaaS.io do not have this problem, because PKIaaS.io sends the correct size.

To correct a template in AD CS, set its `msPKI-Minimal-Key-Size` attribute to the key size in this table.

| Algorithm | Key size |
| --- | --- |
| ML-DSA-44 | 10496 |
| ML-DSA-65 | 15616 |
| ML-DSA-87 | 20736 |

## Limitations
* Windows cannot create ML-DSA keys in a TPM. The **Microsoft Platform Crypto Provider** and [key attestation](tpm-and-smart-cards/key-attestation.md) do not work with ML-DSA.
* ML-DSA keys cannot be used for encryption.

## Compatibility
Enrollment and renewal have been validated on Windows 11 25H2 and 26H2, and on Windows Server 2025 with the Kerberos enrollment proxy. Code signing with an ML-DSA certificate has been validated on Windows 11.
