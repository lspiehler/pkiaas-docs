---
title: Device Certificate Names
description: How PKIaaS.io makes the subject and subject alternative names of a device enrollment certificate from the device's inventory record.
---
A device enrollment certificate gets its names from the device's inventory record, never from the device's request. The policy's device enrollment says which names a certificate gets. Each name is text with record fields in braces, for example `{deviceName}` or `urn:entra:device:{entraDeviceId}`. The subject the MDM profile asks for is ignored.

## Record fields
* **{serial}** - The serial number that Apple attested.
* **{deviceName}** - The device's name. For an allowlist it is the note of the serial number.
* **{mdmDeviceId}** - The device's ID in the MDM.
* **{entraDeviceId}** - The device ID of the device in Microsoft Entra ID.
* **{userPrincipalName}** - The UPN of the device's user.
* **{userEmail}** - The email address of the device's user.
* **{userName}** - The full name of the device's user.
* **{userAccount}** - The login name of the device's user in Jamf Pro or a custom source.

## Fields each source fills
| Field | Intune | Jamf Pro | Allowlist |
| --- | --- | --- | --- |
| serial | Yes | Yes | Yes |
| deviceName | Yes | Yes | Yes, when the serial number has a note |
| mdmDeviceId | Yes | Yes | No |
| entraDeviceId | Yes | No | No |
| userPrincipalName | Yes | No | No |
| userEmail | Yes | Yes | No |
| userName | Yes | Yes | No |
| userAccount | No | Yes | No |

A custom source fills the fields that its [mapping](custom-sources/mapping.md#fields) has. The serial number is always one of them.

A required name that uses a field one of the policy's sources can't fill is refused when you save. Mark the name optional if devices from that source should get a certificate without it. A device whose record is missing a field that a required name needs is refused when it asks, and the CA's log names the field.

## Subject and alternative names
* **Subject** - Any of commonName, emailAddress, serialNumber, UID, title, organizationalUnitName, organizationName, localityName, stateOrProvinceName and countryName. The template can't set an attribute that the names also set.
* **Subject alternative names** - Email, UPN, URI and DNS names, up to 5 of each.

Each value can be up to 200 characters before its fields are filled in. A field's value inside a URI is percent-encoded.

## Rules for device names
The device's user can rename their device, so `{deviceName}` can't be used in a UPN, an email name, or the subject's emailAddress or UID. Those names say who the certificate is for, so use `{userPrincipalName}` or `{userEmail}` there. `{deviceName}` can be used in the common name, in DNS names and in other subject attributes.

In a DNS name, a field's value becomes one DNS label. It is made lowercase, every character other than a letter or digit becomes `-`, repeated dashes are joined, dashes at either end are removed and it is cut to 63 characters. For example "John's iPhone" becomes `john-s-iphone`. A value with nothing left counts as an empty field. Every iPhone starts with the name "iPhone", so use `{deviceName}-{serial}` for DNS names that have to be unique.

## Serial number in certificates
**Add the device's serial number to certificates** adds the serial number as a permanent identifier name (RFC 4043). It is off unless you turn it on. On a CA whose key is in an [IoT-HSM](../../iot-hsm/overview.md), it needs iot-hsm 1.2.2 or later. Older agents refuse to sign it, and the CA's log says to update the agent.
