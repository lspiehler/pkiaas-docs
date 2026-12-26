---
title: Custom Inventory Sources
description: Let PKIaaS.io look iPhones and iPads up in any MDM with a web API, or in an API of your own, before it issues a device enrollment certificate.
---
A custom inventory source lets [device enrollment](../device-enrollment.md) use an MDM that PKIaaS.io has no built-in source for, or a device list of your own. PKIaaS.io calls that API itself, so there is no service to install. You write a mapping, which is a small JSON document that says how to log in, which request finds a device, and where the answer has the device's values.

Use the built-in sources for Intune and Jamf Pro, and an [allowlist](inventory-sources.md#allowlist) for a small list that rarely changes.

## What you need
* An API that finds one device by its serial number or its UDID with a single request and answers in JSON.
* An `https://` address for that API that PKIaaS.io can reach from the internet. See [Security and connections](custom-sources/security.md).
* A login for the API that can only read devices.
* The serial number of a device that the API knows, and one that it doesn't know.
* The pkiaas command line logged in, if you use it. The inventory commands aren't listed in `pkiaas help` yet, but `pkiaas help acme inventory` describes them. See [Command line](../../cli/overview.md).

An MDM that needs several requests to find a device doesn't fit a mapping. Put a small [API of your own](custom-sources/own-api.md) in front of it.

## 1. Write the mapping
Start from an example. Save it to a file and replace the host name and the names of the values with those of your API.

* **[NanoCMD](custom-sources/nanocmd.md)** - The inventory of NanoMDM with NanoCMD, where devices are looked up by UDID.
* **[Intune through Microsoft Graph](custom-sources/intune.md)** - An OAuth login with an app registration of your own.
* **[Your own API](custom-sources/own-api.md)** - A sample API with its mapping, to run as it is or to change.
* **[Other MDMs](custom-sources/other-mdms.md)** - Mosyle, Kandji, SimpleMDM, Workspace ONE, Meraki and Fleet.

A mapping logs in to the API in one of four ways. In the **Form** view they are the choices of **Login type**, and in the mapping they are the `type` of `login`.

* **API key** - PKIaaS.io sends a key or token in a header of each request. The type is `api-key`.
* **User name and password** - PKIaaS.io sends them with HTTP Basic authentication. The type is `basic`.
* **OAuth client credentials** - PKIaaS.io gets a token with a client ID and secret, and sends the token with each request. The type is `oauth`.
* **Login request** - PKIaaS.io gets a token from the API's own login and sends it with each request. The type is `login-request`.

Every part of a mapping is described in [Mapping reference](custom-sources/mapping.md).

## 2. Test it
A test looks one device up and saves nothing. It shows the API's answer, what the mapping made of it and which rule decided. Put each credential in a file or an environment variable, never in the command. This example has an API key in the file `api-key.txt`.
```
pkiaas acme inventory source test --file mapping.json --credential-file key=api-key.txt --serial <serial>
```
In PKIaaS.io, navigate to **ACME -> Device Inventory** and click **Add**. Choose **Custom** as the **Type**, click **JSON** and paste the mapping. Enter the credentials, then enter a serial number under **Test** and click **Test**.

If the mapping uses `{udid}`, add `--udid <UDID>` to the command, or enter the UDID next to the serial number.

Test three devices before you use the source.

* **A managed device** - The result should be found, with the right values.
* **A serial number the API doesn't know** - The result should be not found. If it is no answer because of HTTP 404, set `notFoundStatus` in the mapping.
* **A device that shouldn't get a certificate** - The result should be found, but not accepted. Use for example a device that your MDM doesn't manage any more.

When a test gives something else, see [Test results](custom-sources/test-results.md).

## 3. Add the source
```
pkiaas acme inventory source create --name "<name>" --type custom --file mapping.json --credential-file key=api-key.txt
```
In PKIaaS.io, enter a **Name** in the same form and click **Add**. The credentials are stored encrypted and never shown again.

To check, run `pkiaas acme inventory source ping "<name>" --serial <serial>`, with `--udid <UDID>` if the mapping uses it. The result should be found.

## 4. Use it in a policy
Add the source to an ACME policy as described in [Turn on device enrollment](turn-on.md). With the command line, name it in the settings file and leave the filter out, because a custom source has no filter. This example names the certificate after the serial number, which every source has.
```
{
  "sources": [
    {"source": "<name>"}
  ],
  "names": {
    "subject": {"commonName": {"value": "{serial}"}}
  },
  "serialSan": false
}
```
The conditions in the mapping decide which devices are accepted, and they apply to every policy that uses the source.

## 5. Send the profile
A device gets its certificate through a profile that your MDM sends. For Intune and Jamf Pro, see [MDM profiles](mdm-profiles.md). For another MDM, export the Intune profile.
```
pkiaas acme device-enrollment export --policy "<policy>" --mdm intune --out device.mobileconfig
```
The profile has `{{serialnumber}}` where the device's serial number goes. If your MDM can fill in the serial number, replace it with the variable of your MDM. Otherwise make a profile for each device.
```
sed 's/{{serialnumber}}/<serial>/g' device.mobileconfig > <serial>.mobileconfig
```
A profile for each device was tested with NanoMDM. Variables of other MDMs weren't tested.

To check, see [Check the first device](../device-enrollment.md#5-check-the-first-device).
