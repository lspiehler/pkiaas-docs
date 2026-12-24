---
title: Inventory Adapter Answers
description: The five outcomes an inventory adapter answers a lookup with, the limits on their values, and what PKIaaS.io does with an answer it can't use.
---
An adapter answers every lookup that has the right token with HTTP `200`, `Content-Type: application/json` and a JSON body that has one of five outcomes. PKIaaS.io handles an adapter's answer exactly like an answer from Intune, Jamf Pro or an allowlist, so the policy's source order, the [waiting list](../waiting-list.md), certificate names and the CA's log work the same way. See [How sources are asked](../inventory-sources.md#how-sources-are-asked).

## Found
The adapter knows the device and PKIaaS.io may issue its certificate.
```
{
  "outcome": "found",
  "record": {
    "serial": "F4H6KQHH39",
    "deviceName": "Lab iPad 4",
    "mdmDeviceId": "00008030-001A2B3C4D5E6F70",
    "userEmail": "jane@example.com"
  }
}
```
The record has the serial number that was asked, matched exactly, and any of the fields the adapter listed in its capabilities. The device gets its certificate with names made from the record, and later sources aren't asked. A record for another serial number is the adapter's fault. The device is treated as if the adapter were unavailable, and the CA's log says what was wrong.

## Not found
The adapter doesn't know the device.
```
{
  "outcome": "not-found"
}
```
PKIaaS.io asks the policy's next source. A device that no source knows is refused, and it can be listed on an allowlist's waiting list.

## Filtered
The adapter knows the device but refuses it, because the policy's filter refuses it or because your MDM doesn't manage it any more.
```
{
  "outcome": "filtered",
  "state": "not supervised"
}
```
The device is refused and later sources aren't asked. `state` says why, in up to 200 characters. It is shown only in the CA's log and when you check the source with a serial number. The device itself is told only that the device inventory refused it. A filtered device is never listed on the waiting list.

## Conflict
The adapter has several records for the serial number that name different users, so it can't say whose device it is.
```
{
  "outcome": "conflict",
  "records": [
    { "id": "41", "user": "a@example.com" },
    { "id": "57", "user": "b@example.com" }
  ]
}
```
The device is refused and later sources aren't asked. The CA's log names the records and their users, so remove the stale ones in your MDM. Send up to 10 records, each with an `id` of up to 64 characters and a `user` of up to 200 characters. The device is never listed on the waiting list.

## Unavailable
The adapter can't answer because your MDM is down or refused the adapter's own login.
```
{
  "outcome": "unavailable",
  "failure": "mdm-unavailable",
  "detail": "NanoCMD answered 503"
}
```
* **failure** - `mdm-unavailable` when your MDM can't be reached or fails, or `mdm-credentials` when it refused the adapter's login.
* **detail** - What failed, in up to 200 characters, for the CA's log. Never put a secret in it.

The device isn't issued a certificate and isn't refused yet, and later sources aren't asked. It is never listed on the waiting list. PKIaaS.io asks again every 30 seconds for about 10 minutes, then refuses the device. The same lookup can come many times, so answering it must change nothing in your MDM.

## Values
* **Required members** - `found` needs `record` with `serial`, `filtered` needs `state`, `conflict` needs `records`, and `unavailable` needs `failure`. An answer without them, or with a member of the wrong type, is one PKIaaS.io can't use. `detail` is optional.
* **Record fields** - Each field is a string of 1 to 200 characters. An empty string, `null`, a value that isn't a string or a value over 200 characters counts as a field the record doesn't have. Fields the adapter didn't list in its capabilities are ignored.
* **Unknown members** - Members PKIaaS.io doesn't know are ignored, in the answer and in the record.
* **Text** - `state` and `detail` are cut to 200 characters, and only the first 10 conflict records are kept. Control, line separator, bidi and zero-width characters are removed from all of the adapter's text before it reaches a log.

## Answers PKIaaS.io can't use
PKIaaS.io treats each of these as if the adapter were unavailable. It asks again every 30 seconds for about 10 minutes like any unavailable source, and the CA's log says what was wrong and how to fix it.

* **401 or 403** - The adapter refused PKIaaS.io's token. Check that the source has the token the adapter expects.
* **404** - The URL is wrong. Check the source's base URL and the adapter's paths.
* **429 or 5xx** - The adapter is overloaded or failing. Check the adapter's own log.
* **Any other status** - PKIaaS.io takes only `200` as an answer.
* **A body PKIaaS.io can't read** - The body is invalid JSON, has an unknown outcome, lacks a required member, has a record for another serial number, is over 64 KiB or is compressed.
* **A redirect** - PKIaaS.io follows no redirects.
* **No answer in 10 seconds** - The call times out. See [Security and connections](security.md#timeouts-and-load).

The CA's log never shows the body of an answer it couldn't use.
