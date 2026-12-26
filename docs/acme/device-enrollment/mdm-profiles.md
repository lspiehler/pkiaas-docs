---
title: Device Enrollment MDM Profiles
description: Send the ACME profile that points iPhones and iPads at a policy's device enrollment, with Microsoft Intune, Jamf Pro or another MDM.
---
The MDM profile tells a device where to get its certificate. It holds Apple's ACME certificate payload with the policy's device directory URL, the device's serial number as its client identifier, a P-384 key made in the Secure Enclave (a P-256 key works too), and Apple's attestation turned on. It holds no secret.

## Using the certificate
The profile gets the device its certificate but doesn't use it for anything. To use the certificate for Wi-Fi or VPN, put the Wi-Fi or VPN settings in the same profile as the certificate and choose the certificate in them. With Intune, add them to the .mobileconfig before you upload it. With Jamf Pro, add the Wi-Fi or VPN payload to the same configuration profile. With another MDM, add them to the .mobileconfig before you send it.

## Device directory URL
The profile stays the same while device enrollment is on. Turning device enrollment off and on again gives a new device directory URL, and the profile has to be exported and sent again.

## Microsoft Intune
Export the profile from the policy's **Device enrollment** tab with **Download Intune profile**, or run
```
pkiaas acme device-enrollment export --policy "<policy>" --mdm intune --out iphones.mobileconfig
```
Then upload it to Intune.

1. In the Intune admin center, navigate to **Devices -> iOS/iPadOS -> Configuration** and click **Create -> New policy**.
2. Choose **Templates -> Custom** and click **Create**.
3. Set **Deployment channel** to **Device channel** and upload the .mobileconfig file.
4. Assign the profile to a group with the devices, and save.

Intune fills in each device's serial number for `{{serialnumber}}` in the profile. To get a test device going, open it in Intune and click **Sync**, then on the device open **Company Portal -> Devices** and tap **Check Status**. The first delivery can take a few minutes. Once the profile is installed, the device has its certificate within a few seconds.

To remove the profile, delete it in Intune and sync the devices.

## Jamf Pro
Click **Show Jamf Pro values** on the policy's **Device enrollment** tab, or run
```
pkiaas acme device-enrollment export --policy "<policy>" --mdm jamf
```
PKIaaS.io calls the first two **Directory URL** and **Client Identifier**. Then create the profile in Jamf Pro.

1. Navigate to **Devices -> Configuration profiles** and click **New**. Give the profile a name.
2. Add the **ACME Certificate** payload and fill it in with these values.
    * **ACME directory URL** - The device directory URL of the policy.
    * **Client identifier** - `$SERIALNUMBER`. Jamf Pro fills in each device's serial number.
    * **Key Size** - `384`, or `256`.
    * **Key Type** - `ECSECPrimeRandom`. Jamf Pro also offers RSA, but an RSA key can't be hardware bound or attested, so PKIaaS.io refuses the device.
    * **Hardware Bound** - True.
    * **Subject** - `/CN=$SERIALNUMBER`. Jamf Pro needs a subject, but PKIaaS.io ignores it and makes the names from the device's record.
    * **Attest** - Turn on **Include** and choose True.
3. Leave the subject alternative names, **Key Usage** and **Extended Key Usage** off. The policy and its template decide them.
4. On the **Scope** tab, add the devices or groups that should get the certificate, then click **Save**.

The device asks for its certificate within a minute or so. Jamf Pro sends the profile again when you edit and save it, and each time the device gets a new certificate. Certificates it got before stay valid.

## Other MDMs
Export the Intune profile and replace `{{serialnumber}}` in it with your MDM's own variable for the serial number, or make a profile for each device. See [Send the profile](custom-sources.md#5-send-the-profile).
