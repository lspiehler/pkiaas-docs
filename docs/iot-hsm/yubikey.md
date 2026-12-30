---
title: Provision a YubiKey
description: Use a YubiKey 5 as a hardware security module with IoT-HSM so your PKIaaS.io certificate authority signs with a key that never leaves the device.
---
### Insert the YubiKey into the IoT-HSM Appliance
All that is required to use a YubiKey as an HSM with IoT-HSM is to plug it into the appliance. Next, log in to the IoT-HSM. If you don't see the YubiKey listed on the main IoT-HSM page like the image below, use the reload button in the top navigation bar to refresh the list of HSMs.

**Note:** Multiple YubiKeys can be used on the same IoT-HSM appliance.

![YubiKey on IoT-HSM home page](../images/yubikey.png)

Next, see the [configuration documentation](configuration.md) to continue configuring the YubiKey with IoT-HSM.

This page is about the key of a certificate authority. For user certificates on a YubiKey and smart card logon to Windows, see [TPM, Smart Card and YubiKey Certificates](../windows-integration/tpm-and-smart-cards.md).
