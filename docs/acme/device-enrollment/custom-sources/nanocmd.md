---
title: Use NanoCMD as an Inventory Source
description: Let PKIaaS.io look iPhones and iPads up in the inventory of NanoMDM with NanoCMD before it issues their certificates.
---
NanoMDM has no device lookup of its own, but NanoCMD keeps an inventory of each device's answers and can be asked about one device by its UDID.

**How it was tested** - With an iPad enrolled in NanoMDM, from the lookup to the installed certificate.

## 1. Publish only the lookup
NanoCMD has a single API key that can also send commands to your devices, so don't give that key to PKIaaS.io. Put a web server in front of NanoCMD that lets only the lookup through and has a password of its own. This is a complete configuration for [Caddy](https://caddyserver.com) 2.8 or later, for a NanoCMD on port 9003 of the same computer. Use a host name that nothing else uses. On the host name of NanoMDM, the last line would stop your devices from checking in.
```
mdm.example.com {
	@lookup {
		method GET
		path /inventory
		expression {query}.matches("^id=[A-Za-z0-9-]+$")
	}
	handle @lookup {
		basic_auth {
			pkiaas {$PKIAAS_PASSWORD_HASH}
		}
		reverse_proxy 127.0.0.1:9003 {
			header_up Authorization "Basic {$NANOCMD_LOGIN}"
		}
	}
	respond 404
}
```
Set two environment variables for Caddy.

* **PKIAAS_PASSWORD_HASH** - The output of `caddy hash-password` for a new random password. You give the password itself to PKIaaS.io. The hash has `$` signs, so put it in single quotes in a shell, and write each `$` as `$$` in a Docker Compose file.
* **NANOCMD_LOGIN** - The output of `printf '%s' 'nanocmd:<API key>' | openssl base64 -A`.

If a tunnel or another proxy on the same computer handles https, replace the first line with `http://:8080 {`, add the line `bind 127.0.0.1` below it, and send the tunnel to that port. Caddy then only accepts requests from the same computer. The URL in the mapping is the public address of the tunnel.

NanoCMD's documentation has the lookup at `/v1/inventory`, but versions 0.7.0 and 0.7.1 answer at `/inventory`. Use the path that yours answers, here and in the mapping.

## 2. Keep the inventory fresh
NanoCMD never removes a device from its inventory, not even when the device leaves NanoMDM. The mapping therefore accepts only devices that answered in the last 7 days. Start NanoCMD's inventory workflow for each device once a day, for example from a scheduled job. Without that, a device is refused when it asks for a certificate more than 7 days after its last answer.
```
curl -u "nanocmd:$NANOCMD_API_KEY" -X POST "http://127.0.0.1:9003/v1/workflow/io.micromdm.wf.inventory.v1/start?id=<UDID>"
```
A locked device doesn't answer completely, so its date only changes once it is unlocked. Until then, starting the workflow again gives HTTP 500 with `workflow already started`. That is expected, and NanoCMD gives up on an unanswered run after 3 days.

NanoMDM and NanoCMD can't list your devices, so keep a list of the UDIDs for the job and add each new device to it.

To also run it when a device enrolls, subscribe the workflow to the enrollment event.
```
curl -u "nanocmd:$NANOCMD_API_KEY" -X PUT -H "Content-Type: application/json" -d '{"event":"Enrollment","workflow":"io.micromdm.wf.inventory.v1"}' http://127.0.0.1:9003/v1/event/inventory-on-enroll
```

## 3. Add it to PKIaaS.io
Save this mapping as `nanocmd.json` and replace `mdm.example.com` with your host name.
```
{
  "login": {
    "type": "basic"
  },
  "request": {
    "method": "GET",
    "url": "https://mdm.example.com/inventory?id={udid}"
  },
  "device": "{udid}",
  "fields": {
    "serial": "serial_number",
    "deviceName": "device_name"
  },
  "managed": [
    {
      "field": "modified",
      "withinDays": 7
    }
  ]
}
```
Put the user name `pkiaas` in the file `username.txt` and its password in `password.txt`. Then test the mapping with a device's serial number and UDID, and add the source.
```
pkiaas acme inventory source test --file nanocmd.json --credential-file username=username.txt --credential-file password=password.txt --serial <serial> --udid <UDID>
pkiaas acme inventory source create --name "NanoCMD" --type custom --file nanocmd.json --credential-file username=username.txt --credential-file password=password.txt
```

## 4. Send the profile
First use the source in an ACME policy, as described in [Use it in a policy](../custom-sources.md#4-use-it-in-a-policy).

NanoMDM doesn't fill in the serial number the way Intune does, so each device needs its own profile. Export the profile, then replace `{{serialnumber}}` with the device's serial number before you send it.
```
pkiaas acme device-enrollment export --policy "<policy>" --mdm intune --out device.mobileconfig
sed 's/{{serialnumber}}/<serial>/g' device.mobileconfig > <serial>.mobileconfig
```
The device must be unlocked to install the profile.

## The mapping line by line
* **login** - PKIaaS.io sends the user name and password of the web server with HTTP Basic.
* **request** - NanoCMD looks devices up by UDID, so the URL has `{udid}`. PKIaaS.io takes the UDID from Apple's attestation.
* **device** - NanoCMD's answer lists the device under its UDID.
* **fields** - The serial number in the inventory must be the one that Apple attested.
* **managed** - `modified` is when the device last answered. NanoCMD has no value that says a device is managed, so a recent date takes its place.
