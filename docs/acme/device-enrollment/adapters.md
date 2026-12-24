---
title: Build an Inventory Adapter
description: Connect any MDM or asset list to ACME device enrollment with a small HTTPS service that answers PKIaaS.io's device lookups.
---
An inventory adapter is a small HTTPS service that you run, so that [device enrollment](../device-enrollment.md) can use an MDM that PKIaaS.io can't read by itself. PKIaaS.io asks the adapter whether your MDM knows a device and what its details are, and the adapter reads your MDM in whatever way that MDM needs. An adapter can be built for any MDM that can look a device up, for example NanoMDM with NanoCMD, Kandji, Mosyle or SimpleMDM, and for a home-made asset list.

## When to use one
The built-in sources need no service of your own, so use them when they fit. Intune and Jamf Pro are read directly, and an [allowlist](inventory-sources.md#allowlist) covers a small pilot or a list kept by a script. Build an adapter when your devices are in another MDM and you want what an allowlist can't give. An adapter shows a device's live state, for example that it isn't managed any more. It can also filter devices and fill user fields for [certificate names](certificate-names.md).

An adapter is one more service for you to run and secure, and PKIaaS.io must be able to reach it at a public address.

## How it works
1. An iPhone or iPad asks for a certificate, and Apple attests its serial number.
2. PKIaaS.io calls the adapter with the serial number, and with the device's UDID if the adapter asks for it.
3. The adapter looks the device up in your MDM and answers found, not-found, filtered, conflict or unavailable.
4. PKIaaS.io treats the answer like an answer from any other source. A found device gets its certificate with names from the adapter's record, and a not-found device is looked up in the policy's next source.

PKIaaS.io never talks to your MDM and never holds your MDM's credentials. It holds only the adapter's URL, a token, what the adapter says it can do, and an optional CA root.

## Build it
* **[Contract](adapters/contract.md)** - The adapter serves two endpoints, `GET /capabilities` and `POST /lookup`, and this page has complete examples of both.
* **[Answers](adapters/answers.md)** - This page describes the five outcomes, the limits on values, and what PKIaaS.io does with an answer it can't use.
* **[Security and connections](adapters/security.md)** - This page covers the token, HTTPS, the address PKIaaS.io calls from, timeouts, and what the adapter learns about devices.

## Examples
The [pkiaas-inventory-adapters](https://github.com/lspiehler/pkiaas-inventory-adapters) repository has adapters written in Go that you can run or start from.

* **CSV file** - This adapter answers from a CSV file of devices.
* **NanoCMD** - This adapter answers from the inventory of NanoMDM with NanoCMD, where devices are looked up by UDID.

The repository's Intune and Jamf Pro adapters are test fixtures that PKIaaS.io uses to compare adapters with the built-in sources. They aren't supported products, so use the built-in sources for those MDMs.
