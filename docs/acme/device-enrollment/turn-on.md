---
title: Turn On Device Enrollment
description: Turn on device enrollment for an ACME policy, choose the inventory sources it asks and their filters, and check the settings with a dry run.
---
Device enrollment is turned on for one ACME policy at a time. Only the CA's owner can turn it on or change it, because it uses the owner's inventory sources. The CA's other users can see it, export the MDM profile and turn it off.

A policy with device enrollment only issues certificates to devices, and it can't have pre-approved domains. Use a separate policy for your servers.

## In PKIaaS.io
Log in to PKIaaS.io and navigate to **ACME -> Policies**. Edit the policy and open its **Device enrollment** tab, then click **Turn on**.

* **Inventory sources** - Click **Add source** to add each source the policy asks, up to 10. Use the arrows to put them in the order they should be asked. See [How sources are asked](inventory-sources.md#how-sources-are-asked).
* **Compliant devices only** - For an Intune source, only devices that Intune marks compliant get a certificate. It is checked when you add an Intune source.
* **Smart group ID** - For a Jamf Pro source, only devices in this smart group get a certificate. Leave it empty for any device.
* **No filter** - Allowlists and custom sources show this, because they have no filter here. The conditions in a custom source's mapping decide which devices it accepts.
* **Certificate names** - How the subject and subject alternative names are made from the device's record. It starts with the device name as the common name. See [Certificate names](certificate-names.md).
* **Add the device's serial number to certificates** - Add the serial number as a permanent identifier. It is off unless you check it.

Click **Turn on**. The tab then shows the **Device directory URL** that the MDM profile points devices at. Every save is kept as a revision of the policy on its **History** tab. Restoring an older revision restores the policy's other settings and leaves device enrollment as it is.

## With the command line
`pkiaas acme device-enrollment update` takes all of the settings in one JSON file. This example asks an Intune source for compliant devices, then an allowlist, and names the certificate after the device and its user.
```
{
  "sources": [
    {"source": "Intune", "filter": {"compliantOnly": true}},
    {"source": "Lab iPhones"}
  ],
  "names": {
    "subject": {"commonName": {"value": "{deviceName}"}},
    "sans": {"upn": [{"value": "{userPrincipalName}", "optional": true}]}
  },
  "serialSan": false
}
```
A source is named by its name or its ID from `pkiaas acme inventory source list`. Its filter is `{"compliantOnly": true}` for an Intune source, `{"smartGroupId": 12}` for a Jamf Pro source, or `null` for every device the source accepts. Allowlists and custom sources only take `null`. The smart group ID is the number at the end of the group's address in Jamf Pro. When the filter is left out, an Intune source gets compliant devices only and other sources get every device they accept.

The UPN name in this example is optional, because an allowlist can't fill it. Without `"optional": true` the save is refused. See [Fields each source fills](certificate-names.md#fields-each-source-fills).

Preview the change, then save it and show the result.
```
pkiaas acme device-enrollment update --policy "<policy>" --file enrollment.json --dry-run
pkiaas acme device-enrollment update --policy "<policy>" --file enrollment.json
pkiaas acme device-enrollment show --policy "<policy>"
```
The dry run sends nothing and only shows each setting that would change. The settings are checked when you save. When they are wrong, nothing is saved and the error names each field that needs fixing, for example `sources[0].filter`. To change the settings later, run `pkiaas acme device-enrollment show --policy "<policy>" --json`, edit that output and send it back with `--file`. If someone changed the settings in between, the save fails with `acme_changed`, so show them again and redo the edit.

## What is checked when you save
PKIaaS.io refuses the whole save when any of these is true.

* A source isn't one of the CA owner's sources, or has a filter its type doesn't have.
* A required name uses a field that one of the sources can't fill.
* A name puts `{deviceName}` in a UPN, an email name, the subject's emailAddress or UID.
* The template sends certificates to CT logs, or sets a subject attribute that the names also set.
* The policy has pre-approved domains.
* A throwaway certificate can't be signed with the names.

## Turning it off
Click **Turn off** on the **Device enrollment** tab, or run `pkiaas acme device-enrollment delete --policy "<policy>" --yes`. Devices can't get new certificates through the policy then, and their certificates already issued stay valid. Turning it on again gives a new device directory URL, so the MDM profile has to be exported and sent again.

Deleting the policy deletes its device accounts too. Certificates already issued stay valid.
