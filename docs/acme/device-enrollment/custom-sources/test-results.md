---
title: Custom Source Test Results
description: What each result of a custom inventory source test means, which rule decided, and how to fix the mapping, the credentials or the API.
---
A test shows the outcome, the rule that decided, the HTTP status and the API's JSON answer with your secrets replaced by `[secret]`. An answer longer than 64 KiB is cut. It can hold personal data about the device's user. Tests and checks of a serial number on custom sources are limited to 30 an hour together. With `--json`, each result has the `outcome` given below.

## Found
The outcome is `found`. The API knows the device and it meets every condition. Compare the values shown with the device in your MDM.

## Not found
The outcome is `not-found`.

* **The answer has the not-found status** - The API doesn't know the serial number. Check its case, because it must match exactly.
* **The answer has nothing at the device path** - This is right for an unknown device. If the answer shows the device, correct `device` in the mapping.
* **No record has exactly this serial number** - The answer has devices, but none with this serial number at `fields.serial`. If the answer shows it under another name, correct that path.
* **No inventory has such a serial number** - The serial number has a character other than letters, digits, dots, dashes and underscores, so the API wasn't asked.

## Found, but not accepted
The outcome is `filtered`. The API knows the device, but it doesn't meet the conditions in the mapping. The result names the value and what the mapping accepts, for example `managed is false, and the mapping accepts only true`. If the device should be accepted, compare the value with the condition. `true` in the answer doesn't match `"true"` in the mapping.

A result about `latestBy` means that several records have the same newest date, or that none has a date PKIaaS.io can read.

## Found in several records
The outcome is `conflict`. When the records name different users, remove the stale records in your MDM. When they differ in another field, remove the stale records or set `latestBy` so that the newest record decides.

## Not asked
The outcome is `no-udid`. The mapping uses `{udid}` and the test had none. Add `--udid <UDID>` to the command, or enter it next to the serial number.

## No answer
The outcome is `unavailable`. PKIaaS.io couldn't get an answer it can use. The result says what failed and how to fix it.

* **The server refused the credentials (HTTP 401 or 403)** - The credential is wrong, expired or may not read devices. Give the source the right one as described in [Change the credentials](security.md#change-the-credentials).
* **The server refused the login** - The login of an `oauth` or `login-request` mapping failed. Check the client ID and secret, or the credentials you named. With HTTP 400, check the login's URL too. For Microsoft, it contains your tenant ID.
* **HTTP 404** - The URL is wrong, or the API answers an unknown device with 404. In that case set `notFoundStatus` to `404`.
* **No verified answer** - The host name is wrong, the server can't be reached from the internet, or its certificate isn't trusted. See [Security and connections](security.md).
* **The answer isn't valid JSON** - The URL often leads to a web page instead of the API. Check the path.
* **The answer is compressed** - Turn compression off for this API on your web server.

When a device asks for a certificate and its source gives no answer, PKIaaS.io asks again every 30 seconds for about 10 minutes, then refuses the device. The CA's log says why. See [Troubleshooting](../troubleshooting.md).
