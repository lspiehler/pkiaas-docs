---
title: Windows Integration Overview
description: Issue and auto-renew certificates on Windows computers and users with the PKIaaS.io hosted CEP and CES services, including off-domain machines.
---
PKIaaS.io hosts the Microsoft Certificate Enrollment Policy Web Service (CEP) and Certificate Enrollment Web Service (CES), so Windows computers and users can request and renew certificates from your PKIaaS.io CA with the enrollment features built into Windows: the Certificates snap-in, `certreq`, PowerShell and autoenrollment. No Active Directory Certificate Services server is needed, and the computers don't have to be joined to a domain. For background on CEP and CES, see the Microsoft documentation:

* [Certificate Enrollment Web Services in Active Directory Certificate Services](https://learn.microsoft.com/en-us/archive/technet-wiki/7734.certificate-enrollment-web-services-in-active-directory-certificate-services)
* [MS-XCEP (CEP) Protocol Documentation](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-xcep)
* [MS-WSTEP (CES) Protocol Documentation](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-wstep)
* [Certificate enrollment certificate key-based renewal](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/certificate-enrollment-certificate-key-based-renewal)

CEP tells Windows which certificate templates it may request and how. CES receives the requests and issues the certificates, both new ones and renewals.

## How it fits together
Everything is set up per CA, in the **Windows (CEP/CES)** section of the navigation pane, for the CA chosen in the top bar:

* **Policies**: an enrollment policy is what Windows is pointed at. It offers some of the CA's templates and says how clients may log in: with a username and password, with a client certificate (to renew it), and with key-based renewal. A CA can have several policies, for example one for servers and one for laptops. See [Set Up an Enrollment Policy](set-up-enrollment-policy.md).
* **Credentials**: the usernames and passwords of a policy. Each credential may request all of the templates the policy offers or only the ones chosen, may be limited to certain names, and may make its requests wait for approval.
* **Templates**: a certificate template is offered to Windows only once it has Windows settings: its Windows name, whether it is for computers or users, its key and provider settings, how the subject is built, and when and how it renews. See [Windows Template Settings](windows-template-settings.md).
* **Issuances**: the certificates Windows clients received through the CA's policies, with the policy, credential, template and login method of each, and the result of key attestation.
* **Proxies**: a [Kerberos Enrollment Proxy](kerberos-enrollment-proxy.md) on one of your Windows servers lets domain computers and users get certificates with their Active Directory login, with no passwords to hand out.
* **Trusted Hardware**: the TPM manufacturers the CA trusts for key attestation. See [Key Attestation](tpm-and-smart-cards/key-attestation.md).

Each template with Windows settings has its own object identifier (OID), shown on the **Templates** page. Windows records it in every certificate it gets, and uses it to find the template again when the certificate is renewed, so a template keeps its OID for good, even if its Windows settings are removed and added again.

## Addresses
Each policy has its own addresses, shown on its **Connection** tab. Windows is given only a CEP address; it finds the CES addresses in the policy.

| Login | CEP address |
| --- | --- |
| Username and password | `https://cep.pkiaas.io/policies/<policy ID>/password` |
| Client certificate | `https://<policy ID>.mtls.pkiaas.io:4433/policies/<policy ID>/cep` |

Client certificate logins and renewals through them use port 4433, so clients must be able to reach it.

### Classic addresses
Computers set up before enrollment policies were introduced used the CA's classic addresses, such as `https://cep.pkiaas.io/<CA ID>`. **The classic addresses no longer work.** The CEP and CES settings, templates and passwords the CA had before are in a policy named "Default"; move clients to its addresses: see [Move from the Classic Addresses](move-from-classic-addresses.md).

## Next steps
1. [Set Up an Enrollment Policy](set-up-enrollment-policy.md)
2. [Windows Template Settings](windows-template-settings.md)
3. [Add the Policy on Windows](add-enrollment-policy.md)
4. [Request Certificates](request-certificates.md)
5. [Autoenrollment and Renewal](autoenrollment-and-renewal.md)
6. [Move from the Classic Addresses](move-from-classic-addresses.md), for computers set up before enrollment policies
7. [Kerberos Enrollment Proxy](kerberos-enrollment-proxy.md), for domain computers and users that log in with Active Directory
8. [TPM, Smart Card and YubiKey Certificates](tpm-and-smart-cards.md), for keys in a TPM or on a smart card, and for smart card logon
9. [ML-DSA Certificates](ml-dsa.md), to issue post-quantum certificates to Windows clients

Before you renew the CA itself, read [Renew a CA Used for Windows Enrollment](../certificate-authorities/renew/windows-enrollment.md).

If something doesn't work, see [Troubleshooting](troubleshooting.md).
