---
title: Renew Certificate Authorities
description: Renew a PKIaaS.io certificate authority before its certificate expires, and see how the expiration warnings look, what stays the same and which CAs can't be renewed.
---
Renewing a certificate authority (CA) gives it a new certificate that expires later. The CA keeps its name and private key. Certificates it already issued keep working, and its addresses, templates and enrollment setups don't change.

## When to renew
Clients may reject every certificate a CA issued once the CA's own certificate has expired. PKIaaS.io warns you 90 days before that. If a CA certificate is valid for less than 270 days, the warning starts in the last third of that time. Every page shows the warning while the CA is selected at the top.

![Warning that the certificate of Example Root CA expires](../images/ca-renew-banner.png)

The list under **Certificate Authorities -> Manage CAs** shows **Expires soon** or **Expired** next to the expiration date. An intermediate CA can also show **Chain expires soon** or **Chain expired**, which means that a certificate above it needs attention. `pkiaas ca list` shows the same warnings in the CLI. PKIaaS.io does not send these warnings by email.

Renew a root CA early. The new certificate has to be installed on every device that trusts the CA before the current one expires.

## How to renew
* [Renew a Root CA](renew/root-ca.md) - Create the new certificate, install it on your devices and then start using it.
* [Renew an Intermediate CA](renew/intermediate-ca.md) - Have the CA that issued it sign a new certificate. This page also explains how to update the chain after the root CA was renewed.

Read these pages first if devices get certificates from the CA in one of these ways.

* [Intune](renew/intune.md) - The SCEP profile in Intune must name the new root certificate.
* [Windows Enrollment](renew/windows-enrollment.md) - Windows computers need the new root certificate before the CA starts using it.

## CAs that can't be renewed
* **CAs with a key on an IoT HSM** - These CAs can't be renewed yet. Create a new CA if you need one for longer. The chain of an intermediate CA on an IoT HSM can still be updated. Do this in time, because such a CA can't issue certificates once a certificate in its chain has expired.
* **CAs with a CRYSTALS-Dilithium key** - This key type is no longer supported. Create a new CA with an [ML-DSA](../post-quantum-cryptography/ml-dsa.md) key to replace it.
