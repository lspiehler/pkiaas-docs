---
title: Renew a CA Used with Intune
description: Renew a PKIaaS.io CA that issues certificates to Windows devices through Microsoft Intune, and give Intune the new root certificate so that enrollment and renewal keep working.
---
This page is for Windows devices that get their certificates through the [Intune integration](../../scep/intune-integration.md).

A SCEP certificate profile in Intune names one root certificate. Windows compares it with the root certificate that PKIaaS.io sends. If they are not the same, Windows stops before it requests a certificate, and devices can't enroll or renew. Certificates they already have keep working until they expire.

## What needs a change in Intune
* **A root CA starts using its new certificate** - The SCEP profile must name the new root certificate.
* **The chain of an intermediate CA is updated to a new root certificate** - The SCEP profile must name the new root certificate. It keeps working with the earlier one until the chain is updated, even if the root CA already uses its new certificate.
* **An intermediate CA is renewed and the root certificate stays the same** - Nothing has to be changed.

## Steps for a new root certificate
1. Create the new root certificate for later, as described in [Renew a Root CA](root-ca.md#1-create-the-new-certificate). Intune needs it as a `.cer` file in DER format:

    ```sh
    pkiaas ca certificate export <SERIAL> --ca "Example Root CA" --format der --out new-root.cer
    ```

2. In Intune, create another **Trusted certificate** profile with this file. Assign it to the same groups as the current one and keep the current one.
3. Wait until the devices have the new root certificate.
4. Click **Start using it** in PKIaaS.io. If an intermediate CA issues the certificates, also save its current chain and then [update it](intermediate-ca.md#update-the-chain).
5. Right after that, create a SCEP certificate profile that has the new trusted certificate profile selected as its **Root Certificate**. Use the same settings and groups as in the current SCEP profile.
6. Check that every device has a certificate from the new SCEP profile. If Wi-Fi, VPN or other profiles in Intune use the earlier SCEP profile, change them to the new one. Then remove the earlier SCEP profile. Intune removes the certificates of a profile from the devices when the profile is deleted.

Devices can't enroll or renew between steps 4 and 5, so do them shortly after each other. Create a new SCEP profile instead of changing the existing one. [According to Microsoft](https://learn.microsoft.com/en-us/intune/intune-service/protect/remove-certificates){:target="_blank"}, SCEP certificates are revoked when an administrator changes their profile.

## If devices can't enroll
Open the Event Viewer on the device and navigate to **Applications and Services Logs -> Microsoft -> Windows -> DeviceManagement-Enterprise-Diagnostics-Provider -> Admin**. If the SCEP profile names a different root certificate than the one PKIaaS.io sends, the log contains the error `0x80091007` and the message `The hash value is not correct`.

Create a SCEP profile with the right root certificate as described above, or [go back to the earlier certificate](root-ca.md#go-back-to-the-earlier-certificate). If an intermediate CA issues the certificates, put its earlier chain back as described in [Update the chain](intermediate-ca.md#update-the-chain). Going back needs no change in Intune. Devices try again at their next sync.
