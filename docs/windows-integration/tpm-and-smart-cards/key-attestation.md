---
title: Key Attestation for TPM Keys
description: Learn how to use TPM key attestation on PKIaaS.io to verify that the private keys of Windows certificates were created in a TPM.
---
PKIaaS.io supports TPM key attestation for certificates issued to Windows computers. A template can tell Windows to create the private key in the TPM, but on its own that doesn't prove where the key was created. With key attestation, the TPM proves that it created the key and that the key cannot leave it. PKIaaS.io checks this proof before it issues a certificate and again at every renewal.

## Prerequisites
* A template configured for [TPM Keys](tpm.md). Make sure computers can enroll with it before you enable key attestation.
* Computers with a TPM 2.0. Run `Get-Tpm` in PowerShell as an administrator to make sure `TpmReady` is `True`.

## 1. Choose the Trusted Hardware
Most TPMs contain a certificate from their manufacturer, and the CA must trust that manufacturer. To view or change the list, log in to PKIaaS.io, select the CA in the top bar, and navigate to **Windows (CEP/CES) -> Trusted Hardware**.

PKIaaS.io trusts AMD, Atmel, Infineon, Intel, NationZ, Nuvoton, Qualcomm, and STMicroelectronics by default. To stop trusting a manufacturer, uncheck it and click "Save".

### Virtual TPMs
The certificate in a virtual TPM doesn't come from a TPM manufacturer. Some virtualization hosts issue one themselves. To trust these virtual TPMs, click "Add" under **Your Root Certificates** and add the root certificate of the host. A virtual TPM without a certificate cannot prove its keys.

To find out who issued the certificate in a computer's TPM, run this command in PowerShell as an administrator.

```powershell
Get-TpmEndorsementKeyInfo | ForEach-Object { $_.ManufacturerCertificates; $_.AdditionalCertificates } | Format-List Subject, Issuer, NotAfter
```

### Command Line
You can also manage the trusted hardware with the [PKIaaS.io CLI](../../cli/overview.md). These example commands show the list, stop trusting two manufacturers, and add a root certificate for virtual TPMs.

```
pkiaas windows trusted-hardware show
pkiaas windows trusted-hardware update --distrust NationZ,Atmel
pkiaas windows trusted-hardware update --add-root vtpm-root.pem --root-name "Lab virtual TPMs"
```

## 2. Enable Key Attestation in the Template
To enable key attestation, navigate to **Windows (CEP/CES) -> Templates**, click on the template, and select the **Cryptography** tab. Choose one of these options from the **Key attestation** dropdown.

| Key attestation | Computer that proves its key | Computer that can't prove its key |
| --- | --- | --- |
| **None** (default) | Gets a certificate without being asked for proof | Gets a certificate |
| **Required, if client is capable** | Gets a certificate marked as proven | Gets a certificate marked as not proven |
| **Required** | Gets a certificate marked as proven | Doesn't get a certificate |

Start with **Required, if client is capable** to find out which computers can prove their keys. Change to **Required** once all of them can. Both options refuse a false proof.

Both options also need the following settings. The last column is the field in the file for `pkiaas windows template update`.

| Tab | Field | Value | In the file |
| --- | --- | --- | --- |
| General | **Compatibility** | Windows Server 2012 / 2012 R2 | `template.schemaVersion` is `4` |
| Request Handling | **Allow private key to be exported** | Unchecked | `key.exportable` is `false` |
| Request Handling | **Renew with the same key** | Unchecked | `key.reuseKeyOnRenewal` is `false` |
| Cryptography | **Algorithm name** | RSA | `key.algorithm` is `RSA` |
| Cryptography | **Providers** for **Required** | **Microsoft Platform Crypto Provider** only | `key.providers` is `["Microsoft Platform Crypto Provider"]` |
| Cryptography | **Providers** for **Required, if client is capable** | **Microsoft Platform Crypto Provider** first and **Microsoft Software Key Storage Provider** second | `key.providers` is `["Microsoft Platform Crypto Provider", "Microsoft Software Key Storage Provider"]` |
| Cryptography | **Key attestation** | One of the two options | `key.attestation` is `required` or `ifCapable` |

Computers without a TPM use the second provider. Without it, they cannot create a key at all.

Click "Save" to apply the changes.

## 3. View the Results
The computers need no extra configuration, because Windows sends the proof on its own. Enroll a computer, then navigate to **Windows (CEP/CES) -> Issuances**. The **Key proof** column shows one of these values. Click the date in the **Requested** column to open the details of a certificate.

* **Proven** - The TPM created the key. The details show which manufacturer or root certificate vouched for the TPM.
* **Not proven** - The computer got its certificate without proof. Hover over the value or open the details to see the reason.
* **Not requested** - The template didn't ask for proof.

The `pkiaas windows issuance list` command shows the same information.

## Show the Proof in the Certificate
Other systems cannot see the **Issuances** page. To let them see in the certificate that its key was proven, check **Include an issuance policy in certificates whose key is proven** on the **Cryptography** tab. PKIaaS.io then adds Microsoft's certificate policy `1.3.6.1.4.1.311.21.31` to certificates with a proven key. Windows shows it as "Endorsement Key Certificate Verified".

**Note:** Do not add this policy to the certificate policies of the template or the CA, because certificates without a proven key would then contain it too. With **Required, if client is capable**, PKIaaS.io does not offer such a template to Windows.

## Renewal
Windows creates a new key for each renewal. If the TPM created the key, Windows proves it automatically.

A certificate with a proven key can only be renewed with another proven key. If the computer can no longer prove its key, for example because you stopped trusting the manufacturer, PKIaaS.io refuses the renewal. The existing certificate stays valid until it expires. With **Required, if client is capable**, the computer can still request a new certificate, which is then marked as not proven.

## Troubleshooting
When PKIaaS.io refuses a request because of key attestation, Windows shows the error `0x8009481a` with the message "The request does not support private key attestation as defined in the certificate template." To find the reason, select the CA in the top bar and navigate to **Logs**.

| Message in the log | Solution |
| --- | --- |
| `no trusted maker vouches for its TPM` | Make sure the manufacturer of the TPM is checked on the **Trusted Hardware** page. For a virtual TPM, add the root certificate of the host. |
| `the request has none` | The TPM didn't create the key. Check the providers in the template, and make sure `Get-Tpm` shows `TpmReady` as `True`. |
| `its TPM sent no certificate from its maker` | This TPM has no certificate and cannot prove its keys. Use **Required, if client is capable** to give this computer a certificate. |
| `the TPM's certificate, or its maker's, is outside its validity` | The certificate of the TPM or its manufacturer has expired or is not valid yet. Use **Required, if client is capable** to give this computer a certificate. |
| `its TPM made a key that can be broken (ROCA, CVE-2017-15361)` | Update the firmware of the TPM, then clear the TPM. |

**Note:** Clearing a TPM deletes all of its keys, including those of BitLocker and Windows Hello. Be sure to have the BitLocker recovery key before you clear it.

If a computer without a TPM uses a template set to **Required**, Windows shows the error `0x80092004`. No request reaches PKIaaS.io, so the log shows nothing.

## Limitations
* Key attestation supports RSA keys only. A TPM can create ECDSA keys, but PKIaaS.io cannot verify them.
* Key attestation does not support smart cards and YubiKeys.
* If a request was already waiting for approval when you selected **Required**, it can still be approved without proof.

## Compatibility
Key attestation has been validated on Windows 11 and Windows Server 2025, with an Infineon TPM and with virtual TPM 2.0. It works for computers outside of a domain and for domain computers that use the [Kerberos enrollment proxy](../kerberos-enrollment-proxy.md).
