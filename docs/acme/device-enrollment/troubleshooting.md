---
title: Device Enrollment Troubleshooting
description: Find why an iPhone or iPad didn't get a device enrollment certificate, what the CA log lines mean, and how to make a refused device ask again.
---
Every device request and its result is written to the CA's log. Open **Logs** in PKIaaS.io, or run this command.
```
pkiaas log list --ca "<CA>" --since 1h
```
The lines that decide about a device contain its serial number, so `--search <serial>` finds them. The lines about its order, its certificate and rate limits name the order and account instead.

## A refused device doesn't ask again
An iPhone or iPad that was refused doesn't ask again by itself. In our tests nothing came for almost an hour. After you fix the cause, make the device ask again.

* **Intune** - Open the device and click **Sync**, then on the device open **Company Portal -> Devices** and tap **Check Status**. The device asks again within seconds, without sending the profile again.
* **Jamf Pro** - Edit the profile and save it, so Jamf Pro sends it again. The device asks within a minute or so.
* **Another MDM** - Send the profile to the device again.

Each new try registers a new ACME account, so **ACME -> Accounts** shows one account for each try. Accounts that have no orders left and haven't been used for 90 days are removed.

## A device that isn't compliant yet
When an Intune source has **Compliant devices only**, a device that Intune doesn't mark compliant is refused. This includes a newly enrolled device that Intune is still checking, and a device in a grace period. If the profile reaches a new device before Intune marks it compliant, sync the device again once it is compliant.

## What the log lines mean
Each label below is a shortened part of the log line, without the serial number.

* **Is in none of the policy's sources** - No source knows the serial number. Add it to an allowlist or enroll the device in your MDM. If an allowlist has the waiting list on, the line also says the device is waiting for approval.
* **Knows device, but its filter refuses it** - The source knows the device but it isn't compliant in Intune, isn't in the Jamf Pro smart group, or isn't managed by the MDM any more.
* **Knows device, but refuses it** - A custom source knows the device, but it doesn't meet the conditions in the source's mapping. The line says why, for example which value the record has and what the mapping accepts. Run **Test** on the source to see the API's answer. See [Test results](custom-sources/test-results.md#found-but-not-accepted).
* **Looks devices up by UDID** - The mapping of a custom source uses `{udid}`, but the device's attestation has none. Use `{serial}` in the mapping if the API can find devices by it, or add the device to an allowlist that the policy asks first.
* **Has several records for device** - The source has records for this serial number that name different users. Remove the stale records in the MDM. For a custom source, the line can also name other fields that differ. Remove the stale records, or set `latestBy` in the mapping so that the newest record decides.
* **Couldn't be asked about device** - The source didn't answer or refused PKIaaS.io's credentials. The line says what to fix, for example connecting Intune again. PKIaaS.io keeps trying for about 10 minutes before the device is refused.
* **Its record has no** - The device was found, but its record is missing a field that a required certificate name needs. Fill in the field in the MDM, or mark the name optional.
* **Every name of the policy's mapping is optional** - The record fills none of the certificate's names. Make at least one name required, or fill in the fields.
* **The order names serial, but the attestation proves** - The profile's client identifier isn't the device's serial number. Check the profile's ClientIdentifier.
* **The attestation of device was refused** - The line gives the reason. Common reasons are a device enrolled with User Enrollment, which leaves the serial number out, a device with the wrong time, and a profile that asks for a key other than EC P-256 or P-384.
* **Sent no attestation** - The profile doesn't have **Hardware Bound** and **Attest** turned on, or the device doesn't support attestation. It needs an A11 chip or later.
* **No source that serves this CA** - A source was deleted, or the source's owner is no longer the CA's owner. Set the policy's sources again.
* **Device enrollment is off** - Device enrollment was turned off for the policy. Turn it on again and send the profile with the new device directory URL.
* **Changed since the device was checked** - The policy's sources changed while the device was enrolling. The device has to ask again.
* **Refused a new device account** - Too many devices registered in the last hour. A policy takes 5,000 new device accounts an hour, and 500 from one IP address. Devices behind one address that all ask at once may need a second sync after an hour.

## Certificates of devices that leave
Removing a device from the MDM or from an allowlist doesn't revoke its certificate. Removing the profile removes the certificate from the device. To make sure it can't be used, revoke it in PKIaaS.io.
