---
title: Inventory Adapter Security and Connections
description: How PKIaaS.io connects to an inventory adapter and proves who it is, its timeouts and limits, and what the adapter learns about devices.
---
PKIaaS.io calls your adapter over HTTPS from the internet, with a token that only PKIaaS.io and the adapter know. This page covers what the adapter must check, how PKIaaS.io connects, how long it waits, and what the adapter learns about your devices.

## Token
Every call from PKIaaS.io has the header `Authorization: Bearer <token>`. You make the token in the adapter and give it to PKIaaS.io when you add the source. Your MDM never sees it.

* **Strength** - The token must be at least 32 characters. Use a random one, for example the output of `openssl rand -base64 32`.
* **Checking it** - The adapter must answer `401` to every call with a missing or wrong token, before it asks your MDM. PKIaaS.io sends a wrong token on purpose when you check the source with a serial number, and expects `401`.
* **Storage** - PKIaaS.io stores the token encrypted and never shows it again. When you change the source's URL, PKIaaS.io asks for the token again, so the token only goes to a URL you gave it for.
* **Rotation** - Let the adapter accept two tokens at once. Add the new token to the adapter, update the source in PKIaaS.io, then remove the old token from the adapter.
* **The adapter's own access** - The adapter holds your MDM's credentials, so give it read-only access to the MDM and never log the token.

## HTTPS and addresses
* **HTTPS only** - PKIaaS.io calls only `https://` URLs and checks the adapter's certificate. A certificate from a public CA works as it is.
* **Your own CA** - If the adapter's certificate comes from a private CA, give the source that CA's root certificate. PKIaaS.io trusts it for that source's calls only, and checks it when you save the source.
* **Public address** - The URL needs a host name, not an IP address, and every address the name resolves to must be public. PKIaaS.io refuses private, loopback, link-local and other reserved addresses, and says only that it won't call the host. Any port can be used. Your MDM can stay on your own network. Only the adapter, or a reverse proxy in front of the adapter, needs a public address.
* **No redirects** - PKIaaS.io follows no redirects, so answer each endpoint at its own URL, without a redirect to HTTPS or to a trailing slash.
* **Firewall** - PKIaaS.io calls adapters from `172.170.249.58`. You can limit the adapter's port to that address. Keep checking the token as well, because the firewall rule is an extra and not a replacement. PKIaaS.io announces any change to this address ahead of time.

## Timeouts and load
* **10 second timeout** - PKIaaS.io waits 10 seconds for an answer from either endpoint, then treats the adapter as unavailable. The timeout is the same for every customer and can't be changed.
* **2 second budget** - Answer a lookup within 2 seconds. A device waits for its whole request, not only the lookup, and in our tests the device gave up after about a minute. When you check the source with a serial number, PKIaaS.io warns above 2 seconds and doesn't fail.
* **30 seconds per device** - All of a policy's sources together have 30 seconds to answer for one device. A slow adapter leaves less time for the sources after it.
* **4 calls at a time** - PKIaaS.io makes at most 4 calls at a time to one adapter host, and at most 16 adapter calls at a time for all customers in each server process. Other calls wait for a free place.
* **Large rollouts** - When hundreds of devices ask at once, their lookups wait their turn and some pass the 10 second timeout. Those devices aren't refused at first, because PKIaaS.io asks again every 30 seconds for about 10 minutes. If a device gives up before an answer comes, it may need a sync in your MDM. Keep lookups fast, and spread a large rollout over time.

## What the adapter learns
The adapter is asked about every genuine device that tries the policy, including devices that aren't in your inventory. Each lookup tells it four things.

* **Serial number** - The adapter gets the serial number that Apple attested.
* **UDID** - The adapter gets the device's UDID only if its capabilities ask for it.
* **Filter** - The adapter gets the policy's filter for this adapter.
* **Request ID** - The adapter gets an ID that the CA's log also shows.

Apart from that filter, it learns nothing about your CA, your ACME policies, your PKIaaS.io account or its users. The adapter may answer with every record field, user fields included, and the policy chooses which of them go into certificates.

PKIaaS.io keeps the adapter's URL, its capabilities, the encrypted token and any CA root. Answers are used once, and only the names for the certificate are kept with the order. An answer's `state` or `detail`, and the records and users of a conflict, also go into the CA's log. The UDID is never stored or logged. See [Privacy](../privacy.md).
