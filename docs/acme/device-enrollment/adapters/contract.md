---
title: Inventory Adapter Contract
description: The two HTTPS endpoints an inventory adapter serves to PKIaaS.io, with complete request and answer examples.
---
An adapter serves two endpoints under one base URL. PKIaaS.io reads `GET /capabilities` to learn what the adapter can do, and calls `POST /lookup` each time a device asks for a certificate. This page is version 1 of the contract.

## Base URL
The base URL is an `https://` origin with an optional path prefix, for example `https://adapter.example.com` or `https://mdm.example.com:8443/pkiaas`. It can't have a query, a fragment or a user name and password. Any port can be used. The host must be a name with public addresses. See [Security and connections](security.md#https-and-addresses). PKIaaS.io adds `/capabilities` and `/lookup` to the base URL, so the second example is called at `https://mdm.example.com:8443/pkiaas/capabilities` and `https://mdm.example.com:8443/pkiaas/lookup`.

Every call has the header `Authorization: Bearer <token>`. The adapter must answer `401` to a missing or wrong token. PKIaaS.io sends a wrong token on purpose when you check the source with a serial number, and expects `401`. See [Security and connections](security.md).

## GET /capabilities
The adapter says which contract versions it speaks, what it looks devices up by, which record fields it can fill, and which filters a policy can set. This example is an adapter at `https://mdm.example.com:8443/pkiaas`.
```
GET /pkiaas/capabilities HTTP/1.1
Host: mdm.example.com:8443
Authorization: Bearer <token>
```
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "contracts": [1],
  "name": "Example MDM adapter",
  "lookupKeys": ["serial", "udid"],
  "fields": ["serial", "deviceName", "mdmDeviceId", "userEmail"],
  "filter": [
    {
      "key": "supervisedOnly",
      "type": "boolean",
      "title": "Only supervised devices",
      "default": true
    },
    {
      "key": "osVersion",
      "type": "enum",
      "title": "Minimum iOS version",
      "values": ["17", "18", "26"],
      "default": "18"
    }
  ]
}
```

* **contracts** - The contract versions the adapter speaks, as whole numbers from 1. PKIaaS.io uses the highest version that both sides speak, sends it in every lookup, and ignores versions it doesn't know.
* **name** - A name for the adapter, up to 64 characters. It is shown on the source in PKIaaS.io.
* **lookupKeys** - A list with `serial`, `udid` or both. Every lookup has the serial number, so naming `udid` is what changes the call. The UDID is then sent in every lookup, and a device whose attestation has none is refused. `["udid"]` and `["serial", "udid"]` are treated the same.
* **fields** - The record fields the adapter can fill. They are the fields listed in [Certificate names](../certificate-names.md#record-fields), `serial`, `deviceName`, `mdmDeviceId`, `entraDeviceId`, `userPrincipalName`, `userEmail`, `userName` and `userAccount`. `serial` is always part of a record, even when it isn't listed. A policy can only make certificate names from fields the adapter lists.
* **filter** - The filters a policy can set for the adapter. Leave it out or send an empty list for none. PKIaaS.io draws the policy's filter form from it and checks a policy's filter against it when the policy is saved.

The adapter answers `200` with `Content-Type: application/json`, and the whole answer can be up to 16 KiB. Capabilities with a field name outside the list above, or with no contract version that PKIaaS.io speaks, are refused, so the source can't be added or refreshed until the adapter is fixed.

### Filter entries
The filter list is a small fixed format, not JSON Schema. It holds up to 10 entries. Members not listed here are ignored. Capabilities with an entry that breaks these rules are refused when the source is added or refreshed.

* **key** - Required. The filter's name, 1 to 32 characters from A to Z, a to z and 0 to 9. Case matters, and each key is used once.
* **type** - Required. One of `boolean`, `integer`, `string` or `enum`. An `integer` value is a whole JSON number, a `string` value is up to 200 characters, and an `enum` value is one of the entry's `values`.
* **title** - Required. The label shown in the policy's form, up to 80 characters.
* **values** - Required for an `enum` and ignored for the other types. A list of 1 to 20 strings of up to 80 characters each, with no repeats.
* **min** and **max** - Optional, for an `integer` only. The lowest and highest values allowed, and `min` can't be above `max`.
* **default** - Optional. A value that follows the entry's own rules. When a policy is saved without a filter for the adapter, it gets the defaults of the entries that have one. A policy can also choose no filter at all.

### When PKIaaS.io reads it
PKIaaS.io reads the capabilities when the source is added, when its URL, token or CA root changes, and when you click **Refresh** on the source. Lookups and policy saves use the copy PKIaaS.io stored then, so change your adapter's capabilities and then refresh the source. A refresh is refused when the new capabilities no longer allow what one of your policies uses, for example a field in its certificate names or a filter value it saved. Change the policy first, then refresh.

## POST /lookup
PKIaaS.io sends the serial number that Apple attested, the device's UDID if the adapter asks for it, and the policy's filter. This example is a lookup for an adapter that asks for the UDID.
```
POST /pkiaas/lookup HTTP/1.1
Host: mdm.example.com:8443
Authorization: Bearer <token>
Content-Type: application/json
X-Request-Id: 8f14e45f-ceea-467a-9575-3f0a6e2b4c1d

{
  "contract": 1,
  "serial": "F4H6KQHH39",
  "udid": "00008030-001A2B3C4D5E6F70",
  "filter": {
    "supervisedOnly": true,
    "osVersion": "18"
  }
}
```

* **contract** - The contract version of this call.
* **serial** - The serial number Apple attested. It is 1 to 64 letters, digits, dots, dashes or underscores, and case matters.
* **udid** - The device's UDID. It is only sent to an adapter whose `lookupKeys` names `udid`. A device whose attestation has no UDID is refused without calling such an adapter, and the CA's log says why.
* **filter** - The policy's filter for this adapter, as an object of keys from the adapter's filter list and JSON values of each entry's type, for example `true`, `18` or `"18"`. It is left out when the policy sets no filter, and an empty object means the same.

The `X-Request-Id` header is an opaque value of up to 64 letters, digits and dashes, so don't rely on its format. It is also shown on the CA log line for the lookup, so you can match a call in the adapter's log with the line in PKIaaS.io without logging serial numbers.

The adapter answers with HTTP `200` and one of five outcomes. See [Answers](answers.md).

## Limits
* **Time** - PKIaaS.io waits 10 seconds for an answer from either endpoint. Answer a lookup within 2 seconds. See [Security and connections](security.md#timeouts-and-load).
* **Size** - A lookup answer can be up to 64 KiB, and the capabilities answer up to 16 KiB.
* **Encoding** - Answers must be plain JSON, without compression.
* **Redirects** - PKIaaS.io follows no redirects, so answer at the URL itself.

## Versions
The `contracts` list and the `contract` number in each lookup are the only place a version appears. Paths have no version. New optional fields can be added to version 1, so an adapter must ignore fields it doesn't know in a request, and PKIaaS.io ignores fields it doesn't know in an answer. A change that would break adapters becomes version 2, and adapters that speak only version 1 keep working.
