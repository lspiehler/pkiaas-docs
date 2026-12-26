---
title: Inventory Sources
description: Add the Intune tenant, Jamf Pro server, allowlist or custom source that PKIaaS.io looks devices up in before it issues a device enrollment certificate.
---
An inventory source is where PKIaaS.io looks up a device's serial number before it issues a certificate. A device is only issued a certificate when a source knows it, and the certificate's names come from the record the source holds. Sources belong to your account, not to a CA, so one source can serve the policies of every CA you own. An account can have up to 50 sources.

To add a source, log in to PKIaaS.io and navigate to **ACME -> Device Inventory**, then click **Add**. Choose a **Name** and a **Type**. With the command line, use `pkiaas acme inventory source create`. A source that a policy uses can't be deleted until the policy stops using it.

## How sources are asked
A policy asks its sources in the order you give them on its **Device enrollment** tab.

* **Not found** - The next source is asked. A device that no source knows is refused.
* **Found** - The device gets its certificate, with names from this source's record.
* **Found but filtered** - The source knows the device but refuses it. For example, Intune doesn't mark it compliant, the MDM doesn't manage it any more, or it doesn't meet the conditions in a custom source's mapping. The device is refused and later sources aren't asked.
* **Conflict** - The source has several records for the serial number that name different users, so it can't say whose device it is. A custom source also refuses records that differ in another field, unless its mapping has `latestBy`. The device is refused until the stale records are removed in the MDM.
* **No UDID** - A custom source that looks devices up by UDID can't ask about a device whose attestation has none. The device is refused and later sources aren't asked.
* **Can't be reached** - The source didn't answer, or refused the credentials. Later sources aren't asked. PKIaaS.io asks again every 30 seconds for about 10 minutes, then refuses the device.

## Microsoft Intune
An Intune source reads your tenant's managed devices with the **PKIaaS.io Device Inventory** app. The app has one permission, DeviceManagementManagedDevices.Read.All, which only reads managed devices, and it logs in with a certificate, so there is no secret to store.

Connecting the source needs a Global Administrator or Privileged Role Administrator of the tenant, in a browser logged in to PKIaaS.io as the source's owner. In PKIaaS.io, choose **Microsoft Intune** as the **Type** and click **Add**. You go straight to Microsoft's consent page, and after the admin accepts, back to the source's page. With the command line, run
```
pkiaas acme inventory source create --name "Intune" --type intune
```
It prints a link to open within 15 minutes. If the link expires, `pkiaas acme inventory source update "<source>" --intune-connect` makes a new one.

To check, `pkiaas acme inventory source show "<source>"` should show the tenant, and **Check a Serial Number** should find a managed device. When Intune has several records for a serial number, the newest synced one is used.

## Jamf Pro
A Jamf Pro source reads the mobile devices and computers of a Jamf Pro cloud server, version 11 or later. Servers on your own network can't be used yet.

In Jamf Pro, navigate to **Settings -> System -> API roles and clients**. Create an API role with the privileges **Read Mobile Devices** and **Read Computers**, and an API client with that role. Both privileges are needed, because PKIaaS.io looks the serial number up in both lists. Then add the source in PKIaaS.io with the **Jamf Pro URL**, for example `https://example.jamfcloud.com`, the **API client ID** and the **API client secret**. The secret is stored encrypted and never shown again. With the command line, put the secret in an environment variable and run
```
pkiaas acme inventory source create --name "Jamf Pro" --type jamf --jamf-url https://example.jamfcloud.com --jamf-client-id <client ID> --jamf-client-secret-env JAMF_SECRET
```

To check, `pkiaas acme inventory source ping "<source>" --serial <serial>` should find a device that Jamf Pro manages.

Disabling the API client in Jamf Pro deletes its secret. If you enable it again, click **Generate client secret** and update the source with the new secret, or every lookup is refused.

## Allowlist
An allowlist is a list of serial numbers kept in PKIaaS.io. Use it for devices in an MDM that has no web API, for a small pilot, or for tests. A serial number is 1 to 64 letters, digits, dots, dashes or underscores, and it is matched exactly, so case matters. An allowlist holds up to 10,000 serial numbers.

Open the allowlist on the **Device Inventory** page to add serial numbers one at a time, each with an optional note. The note is offered to certificate names as the device name. A serial number without a note has no device name, so give each one a note when the policy names certificates after the device, as it does unless you change it. With the command line, run
```
pkiaas acme inventory serial create <serial> --source "<source>" --note "<note>"
```
`pkiaas acme inventory serial list --source "<source>"` lists them and `pkiaas acme inventory serial delete <serial> --source "<source>" --yes` removes one.

An allowlist can also keep a waiting list of devices that asked but that no source knew. See [Waiting list](waiting-list.md).

## Custom
A custom source asks another MDM that has a web API, or an API of your own. You write a mapping that says how to log in, which request finds a device and where the answer has the device's values. The API has to find one device with a single request and answer in JSON.

See [Custom inventory sources](custom-sources.md) for the steps, the ways to log in and example mappings.
