---
title: TPM, Smart Card and YubiKey Certificates on Windows
description: Keep the keys of PKIaaS.io certificates in a computer's TPM or on a smart card or YubiKey, renew them, and use them for smart card logon to Active Directory.
---
Windows can make the key of a PKIaaS.io certificate in the computer's TPM or on a smart card such as a YubiKey. The key can't be copied from there. A certificate with a TPM key works only on that computer, and a certificate on a smart card works only for someone who has the card and its PIN. A smart card can also sign users in to Active Directory with a PIN instead of a password, which Windows calls smart card logon.

You choose where the key is made in the template's Windows settings. Everything else works as for other Windows certificates, so set up an [enrollment policy](set-up-enrollment-policy.md) first.

## Choose a guide
* **[TPM Keys](tpm-and-smart-cards/tpm.md)** - Keep computer certificates in the TPM, with RSA or ECDSA keys.
* **[Key Attestation](tpm-and-smart-cards/key-attestation.md)** - Verify that the private key of a certificate was created in the TPM before the certificate is issued.
* **[Smart Card and YubiKey Certificates](tpm-and-smart-cards/smart-cards.md)** - Put user certificates on a smart card or YubiKey and renew them, on a domain and outside one.
* **[Smart Card Logon](tpm-and-smart-cards/smart-card-logon.md)** - Sign in to Active Directory with a smart card or YubiKey, including the certificate your domain controllers need.
* **[Block a Revoked Smart Card](tpm-and-smart-cards/revoke-smart-card-logon.md)** - Make sure a revoked smart card can't sign in any more.

## What works where
| | On a domain, with the [Kerberos enrollment proxy](kerberos-enrollment-proxy.md) | Outside a domain |
| --- | --- | --- |
| TPM, first certificate | Automatic | By hand, once |
| TPM, renewal | Automatic | Automatic |
| Smart card, first certificate | The user clicks a notification and enters the PIN | By hand, with the PIN |
| Smart card, renewal | The user clicks a notification and enters the PIN | By hand, with the PIN |
| Smart card logon | Yes | No |

Domain computers that don't use the proxy get their certificates like computers outside a domain.

## Several certificates from one CA
A computer or user can have several certificates from the same CA, for example one in the TPM and one in software. With the Kerberos enrollment proxy each of them renews when it is due, because Windows logs in with the Active Directory account.

Outside a domain, Windows logs in with the oldest valid certificate it has from the CA and tries no other. That login renews every certificate of the policy that is due. Keep these points in mind.

* **Use one template per certificate** - Windows keeps one certificate per template. When two certificates come from the same template, renewing one of them removes both old ones, and the name of the other one is lost.
* **Use one policy per computer** - When the oldest certificate came from another policy of the same CA, Windows usually can't log in with it, and then nothing from that CA renews through this policy.
* **Delete revoked certificates** - When the oldest certificate is revoked, Windows can't log in and nothing from that CA renews on the computer. The CA's log names the certificate. Delete it from the **Personal** store and the next check renews the others.
* **Renew smart cards by hand** - A certificate on a smart card isn't renewed when another certificate logs in.

## Limits
* **Key attestation is only supported for TPMs** - PKIaaS.io can verify that a key was created in a TPM by using [key attestation](tpm-and-smart-cards/key-attestation.md). It is not able to verify that a key was created on a smart card.
* **Windows decides when to renew** - Windows starts near the end of a certificate's life, even when the template's **Renewal period** is longer. See [How renewal works](autoenrollment-and-renewal.md#how-renewal-works).
* **Many TPMs stop at RSA 2048** - Windows doesn't report an error when a template asks for more. See [Key size](tpm-and-smart-cards/tpm.md#key-size).
* **Windows can't ask for a PIN in the background** - A smart card certificate never renews without the user.

## Compatibility
These guides are validated with the following versions.

* **Computers** - Windows 11
* **Domain controllers** - Windows Server 2025
* **TPM** - Virtual TPM 2.0 with RSA 2048, and ECDSA outside a domain
* **Smart cards** - YubiKey 5 with YubiKey Smart Card Minidriver 5.0.4 and RSA 2048

Other smart cards, intermediate CAs, Remote Desktop and Microsoft Entra ID sign-in haven't been validated. Try them with a few users first.
