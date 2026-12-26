---
title: Device Enrollment for iPhones and iPads
description: Let iPhones and iPads managed by Microsoft Intune, Jamf Pro or another MDM get PKIaaS.io certificates over ACME, with a hardware-bound key and Apple's attestation of the device.
---
With device enrollment, iPhones and iPads managed by Microsoft Intune, Jamf Pro or another MDM get certificates from PKIaaS.io over ACME. The key is made in the device's Secure Enclave and never leaves it, and Apple attests the device's serial number. PKIaaS.io issues a certificate only when one of your inventory sources knows that serial number, and it takes the certificate's names from the device's inventory record, not from the device's request. There is no EAB and no secret to hand out.

Each step below has the page in PKIaaS.io, the command that does the same, and a check that proves it worked. The linked pages have the detail. Every step in PKIaaS.io except connecting Intune can be done with the [pkiaas command line](../cli/overview.md), so an AI agent can follow it too. Steps in your MDM are done in its own console.

## What you need
* iPhones or iPads with an A11 chip or later, enrolled in your MDM with Automated Device Enrollment or device enrollment. User Enrollment doesn't work, because Apple leaves the serial number out of the attestation there. Mac computers aren't supported yet.
* A CA and a certificate template for the devices. For Wi-Fi or VPN, create one from the **OpenVPN Client** starter template, because its certificates are for client authentication. The template can't send certificates to CT logs, because device certificates carry user names.
* The CA's owner for steps 1 and 3, because device enrollment uses the owner's inventory sources.
* The pkiaas command line logged in, if you use it. Its commands work on your active CA, and `--ca "<CA>"` picks another one. The device enrollment commands aren't listed in `pkiaas help` yet, but `pkiaas help acme device-enrollment` and `pkiaas help acme inventory` describe them. A server without device enrollment answers them with `feature_unavailable`.

## 1. Add an inventory source
An inventory source is where PKIaaS.io looks a device up. It can be your Intune tenant, your Jamf Pro server, an allowlist of serial numbers kept in PKIaaS.io, or a custom source, which asks another MDM or an API of your own. Log in to PKIaaS.io and navigate to **ACME -> Device Inventory**, then click **Add**. With the command line, run `pkiaas acme inventory source create --name "<name>" --type allowlist`, with `--type intune`, `--type jamf` or `--type custom` and its settings for the others. Connecting Intune needs an admin of your tenant in a browser, so it can't be done by the command line alone.

To check, open the source and use **Check a Serial Number** with the serial number of one of your devices, or run `pkiaas acme inventory source ping "<source>" --serial <serial>`. Its outcome should be found. See [Inventory sources](device-enrollment/inventory-sources.md) and [Custom inventory sources](device-enrollment/custom-sources.md).

## 2. Create an ACME policy
If you don't have a template for the devices yet, create it first, for example with `pkiaas template create --name "<template>" --starter "OpenVPN Client"`. Create an ACME policy with the template for the devices, as described in [Create an ACME Policy](create-acme-policy.md), or run `pkiaas acme policy create --name "<policy>" --template "<template>"`. Leave out pre-approved domains, because a policy with device enrollment can't have any.

To check, `pkiaas acme policy show "<policy>"` should show the template and no pre-approved domains.

## 3. Turn on device enrollment
Navigate to **ACME -> Policies**, edit the policy and open its **Device enrollment** tab. Choose the inventory sources to ask in order, and how certificate names are made from the device's record, then save. With the command line, write the settings to a file and run `pkiaas acme device-enrollment update --policy "<policy>" --file <file>`.

To check, `pkiaas acme device-enrollment update --policy "<policy>" --file <file> --dry-run` shows what would change before you save, and `pkiaas acme device-enrollment show --policy "<policy>"` shows the device directory URL after. See [Turn on device enrollment](device-enrollment/turn-on.md) and [Certificate names](device-enrollment/certificate-names.md).

## 4. Send the MDM profile
On the **Device enrollment** tab, click **Download Intune profile** or **Show Jamf Pro values**. With the command line, run `pkiaas acme device-enrollment export --policy "<policy>" --mdm intune --out <file>.mobileconfig` for Intune, or `pkiaas acme device-enrollment export --policy "<policy>" --mdm jamf` to show the values for a Jamf Pro profile. For another MDM, start from the Intune profile. Assign the profile to the devices in your MDM.

To check, the profile should show as installed on a test device in your MDM. See [MDM profiles](device-enrollment/mdm-profiles.md).

## 5. Check the first device
A device asks for its certificate within seconds of installing the profile. Each request and its result is written to the CA's log.

To check, run `pkiaas log list --ca "<CA>" --since 1h`. A line with the device's serial number says it is in one of your sources, and a later line says its order was finalized with a certificate. If the device was refused, the line with its serial number says why. See [Troubleshooting](device-enrollment/troubleshooting.md).

## More
* **Waiting list** - An allowlist can list the devices that passed attestation but that no source knows, so you can approve them. See [Waiting list](device-enrollment/waiting-list.md).
* **Privacy** - What PKIaaS.io keeps about devices and what it doesn't. See [Privacy](device-enrollment/privacy.md).
* **Turning it off** - Any user of the CA can turn device enrollment off on the **Device enrollment** tab, or with `pkiaas acme device-enrollment delete --policy "<policy>" --yes`. Devices can't get new certificates then, and turning it on again gives a new device directory URL, so the profile has to be sent again.
