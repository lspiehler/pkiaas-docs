---
title: TPM Keys for Windows Certificates
description: Make the keys of Windows computer certificates in the TPM with the Microsoft Platform Crypto Provider, with RSA or ECDSA, and renew them automatically.
---
With a TPM key, the private key of a computer's certificate is made in the TPM and can't be exported. Enrollment and renewal need nobody at the computer. Back to [TPM, Smart Card and YubiKey Certificates](../tpm-and-smart-cards.md).

To see whether a computer has a TPM that is ready, run `Get-Tpm` in PowerShell running as administrator. `TpmPresent` and `TpmReady` should both be `True`.

## 1. Set up the template
Log in to PKIaaS.io, choose the CA in the top bar and navigate to **Windows (CEP/CES) -> Templates**. Open the template, or click "Add" to give one Windows settings, and set these fields. The last column is the field in the file for `pkiaas windows template update`, which is described in [With the command line](../windows-template-settings.md#with-the-command-line).

| Tab | Field | Value | In the file |
| --- | --- | --- | --- |
| General | **For** | Computers | `template.subjectType` is `computer` |
| General | **Compatibility** | Windows Server 2008 or later | `template.schemaVersion` is `3` or `4` |
| Request Handling | **Allow private key to be exported** | Unchecked | `key.exportable` is `false` |
| Request Handling | **Allow autoenrollment** | Checked | `enrollment.autoenroll` is `true` |
| Cryptography | **Provider category** | Key Storage Provider | `key.providerCategory` is `ksp` |
| Cryptography | **Algorithm name** | RSA | `key.algorithm` is `RSA` |
| Cryptography | **Minimum key size** | 2048 | `key.size` is `2048` |
| Cryptography | **Providers** | **Requests must use one of the following providers**, with only **Microsoft Platform Crypto Provider** checked | `key.providers` is `["Microsoft Platform Crypto Provider"]` |

Click "Save", and add the template to your enrollment policy on the policy's **Templates** tab.

When the key is allowed to be exported, enrollment fails on the computer with `NTE_NOT_SUPPORTED 0x80090029` and no request reaches PKIaaS.io.

## 2. Enroll
* **On a domain** - Use the [Kerberos enrollment proxy](../kerberos-enrollment-proxy.md). In the template's Windows settings, choose **Build from this Active Directory information** on the **Subject Name** tab and check **DNS name** under the alternate subject name. Click "Save". On the **Security** tab, allow **Enroll** and **Autoenroll** for the group of computers, such as **Domain Computers**. Windows then gets the first certificate and every renewal on its own.
* **Outside a domain** - Choose **Supply in the request** on the **Subject Name** tab, click "Save" and follow [Autoenrollment and Renewal](../autoenrollment-and-renewal.md#computers). You request the first certificate by hand, and Windows renews it on its own. The names come from the request here, so don't use a CA that Active Directory trusts for [Smart Card Logon](smart-card-logon.md#1-trust-the-ca-in-active-directory).

With RSA keys, renewal works with a new key and with **Renew with the same key** checked. Outside a domain it also works with and without **Allow key based renewal**. A new key is made in the TPM too.

## 3. Check that the key is in the TPM
In a command prompt running as administrator, use the certificate's thumbprint.

```
certutil -store My <thumbprint>
```

The output should show `Provider = Microsoft Platform Crypto Provider` and `Private key is NOT exportable`. To list all keys in the TPM, run this command.

```
certutil -csp "Microsoft Platform Crypto Provider" -key
```

PKIaaS.io can also verify this automatically before a certificate is issued. See [Key Attestation](key-attestation.md) for more information.

## Key size
Many TPMs make RSA keys of at most 2048 bits. When the template asks for 3072, Windows makes a 2048-bit key without an error and PKIaaS.io issues the certificate. Adding **Microsoft Software Key Storage Provider** below the TPM doesn't help, because Windows still uses the TPM with 2048 bits. For a stronger key in the TPM, use ECDSA.

## ECDSA keys
An ECDSA key can sign but can't encrypt. Two settings on two different pages must match that, and PKIaaS.io refuses to save the Windows settings until both do.

1. Navigate to **Certificate Templates -> Manage Templates**, click the template and select "Edit Template". On the **Key Usage** tab, uncheck **Key Encipherment**, leave **Digital Signature** checked and save.
2. Navigate to **Windows (CEP/CES) -> Templates** and open the same template. On the **Request Handling** tab, set **Purpose** to **Signature**. On the **Cryptography** tab, set **Algorithm name** to **ECDSA_P256** or **ECDSA_P384**, and save.

In the file for `pkiaas windows template update`, `key.purpose` is `signature`, `key.algorithm` is `ECDSA_P256` or `ECDSA_P384`, and `key.size` is `null`.

Before you choose ECDSA, check that the programs that use the certificate accept it. [Key attestation](key-attestation.md) is not supported for ECDSA keys.
