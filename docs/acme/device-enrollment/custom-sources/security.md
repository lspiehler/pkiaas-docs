---
title: Custom Source Security and Connections
description: How PKIaaS.io connects to your MDM's API, how it keeps the credentials, and how to give it as little access as possible.
---
A custom source decides which devices get certificates from your CA, and PKIaaS.io holds a login to your API for it. This page describes how to limit that login and how PKIaaS.io connects.

## Give it a login that can only read
Create a login for PKIaaS.io alone, with permission to read devices and nothing else. When the API has only one powerful key, put a web server in front of it that lets only the device request through. [NanoCMD](nanocmd.md#1-publish-only-the-lookup) has an example.

## How credentials are kept
* **Storage** - Credentials are stored encrypted and never shown again, not even to you. The mapping only has their names.
* **Changes** - When you change the login, the request or the CA root, PKIaaS.io asks for all credentials again. Nobody can point a source at another address and have your stored credentials sent there.
* **Logs** - Credentials, tokens and the UDID are never logged. The CA's log has the serial number and the reason a device was refused.

## Change the credentials
Put the new credential in a file and update the source.
```
pkiaas acme inventory source update "<name>" --credential-file key=api-key.txt
```
In PKIaaS.io, open the source and click **Custom settings**. Enter the new credential and click **Save**.

## What PKIaaS.io can connect to
* **HTTPS only** - The URL needs `https://`, a host name and a valid certificate. Any port can be used.
* **Public address** - Every address of the host name must be public, and one of them must be IPv4. PKIaaS.io doesn't call private addresses.
* **A private CA** - If the certificate comes from your own CA, add its self-signed root certificate, not an intermediate one, with `--ca-root <file>`, or under **CA root** in PKIaaS.io. It is then the only root trusted for the host of the device request. A login on another host needs a certificate from a public CA.
* **Redirects** - A `GET` can be redirected on the same host. A `POST` can't be redirected.

## Firewall
PKIaaS.io calls custom sources from `172.170.249.58`, so you can limit your API to that address. Always keep a login on the API as well. Every PKIaaS.io customer's requests come from this address, so the address alone doesn't prove that a request is yours.

When your web server gets its own certificate, as Caddy does, don't close its ports to other addresses. The certificate authority has to reach it too, and without a new certificate every device is refused later. Refuse other addresses in the web server instead. This is the sample API's Caddy configuration with that limit.
```
inventory.example.com {
	@other not remote_ip 172.170.249.58
	respond @other 403
	reverse_proxy 127.0.0.1:18200
}
```

## Time
The login and the device request have 10 seconds together. All sources of a policy have 30 seconds for one device.

## What your API learns
Your API gets the serial number of every genuine device that tries the policy, including devices it doesn't know, and the UDID if the mapping uses it. Each device request has an `X-Request-Id` header that is also in PKIaaS.io's logs, so you can match the two without logging serial numbers.
