---
title: Custom Source Mapping Reference
description: Every part of a custom inventory source's mapping, with its placeholders, paths, conditions and limits.
---
A mapping is a JSON object that tells PKIaaS.io how to ask an API about one device. It never holds a credential, only its name, so you can share a mapping or keep it in version control. This one is for an API that takes a key in a header.
```
{
  "login": {
    "type": "api-key",
    "header": "X-Api-Key"
  },
  "request": {
    "method": "GET",
    "url": "https://inventory.example.com/devices/{serial}"
  },
  "fields": {
    "serial": "serial",
    "deviceName": "name",
    "mdmDeviceId": "id",
    "userEmail": "user.email",
    "userName": "user.name"
  },
  "managed": [
    {
      "field": "managed",
      "in": [true]
    }
  ],
  "notFoundStatus": 404
}
```

## login
`login` says how PKIaaS.io logs in. Its `type` is one of four. In PKIaaS.io, `basic` is called **User name and password**.

| Type | What PKIaaS.io does | Settings | Credentials |
| --- | --- | --- | --- |
| `api-key` | Sends a key in a header | `header`, and `prefix` for a word before the key such as `Bearer` | `key` |
| `basic` | Sends a user name and password with HTTP Basic authentication | None | `username`, `password` |
| `oauth` | Gets a token with OAuth client credentials | `tokenUrl` and `credentialsIn` (`header` or `body`), with an optional `scope` and `audience` | `clientId`, `clientSecret` |
| `login-request` | Gets a token from the API's own login | `request`, `token`, `lastsMinutes`, `header` and an optional `prefix` | The ones you name |

An API that takes its key as the user name with an empty password uses `basic`. Add `--no-password` to the command, or check **No password** in PKIaaS.io.

For a `login-request`, the `request` is a `POST` with a `url`, optional `headers`, and a body as `json` or as `form` fields. Write `{secret.<name>}` where a credential goes, with a name of up to 32 letters, digits, dashes and underscores. `token` says where the answer has the token, either `{"path": "access_token"}` in the JSON or `{"header": "Authorization"}` for a header. `lastsMinutes` is how long the token can be used, from 1 to 10080. `header` and `prefix` say how the token is sent with the device request. [Mosyle](other-mdms.md#mosyle) has a complete example.

## request
`request` is the one request that finds a device. It has a `method` of `GET` or `POST`, a `url`, up to 10 extra `headers` and, for a `POST`, a `json` body.

Two placeholders stand for the device, and the request must use at least one of them.

* **{serial}** - The serial number that Apple attested.
* **{udid}** - The device's UDID. A device whose attestation has no UDID is refused.

`{secret.<name>}` puts a credential in the request when the login has no place for it. Placeholders work in the path and the query of the URL, in header values and in the text values of the body. They don't work in the host name. PKIaaS.io encodes each value for its place. Write a space in a URL as `%20`. PKIaaS.io sets the login's header and headers such as `Host` and `Content-Length` itself, so the mapping can't have them.

## device
`device` is the path to the device in the answer, or to a list of devices. Leave it out when the whole answer is the device or the list. One name in it can be `{serial}` or `{udid}`, for an answer that lists devices by that value.

## Paths
A path is names joined by dots, for example `user.email`. Items of a list are counted from 0, so `emails.0` is the first one. Write a dot inside a name as `\.`, which is `\\.` in JSON.

## fields
`fields` says where a device has each value. The paths start at the device, not at the whole answer. `serial` is required. The others are `deviceName`, `mdmDeviceId`, `entraDeviceId`, `userPrincipalName`, `userEmail`, `userName` and `userAccount`. [Certificate names](../certificate-names.md) can only use the fields that the mapping has. A value that is empty or longer than 200 characters counts as missing.

## managed
`managed` is a list of 1 to 5 conditions, and a device must meet all of them. This is what keeps out devices that left your MDM, so choose a value that changes when a device is removed. A condition that is always true lets every device in the API get a certificate.

* **A value** - `{"field": "status", "in": ["enrolled", "active"]}` accepts the values in the list. `true` and `"true"` are different values, so write the value the way the API's answer has it.
* **A recent date** - `{"field": "last_seen", "withinDays": 7}` accepts a date in the last 7 days. The number can be from 1 to 90. The date is ISO 8601, such as `2026-12-24T15:47:59Z`, or Unix time in seconds or milliseconds. A date without a time, or one more than a day in the future, isn't accepted.

To accept only compliant devices, add the compliance value of your MDM as a condition. A device without the value is refused.

## notFoundStatus
The HTTP status that the API answers for a device it doesn't know, usually `404`. It can be any status from 400 to 499 except 401, 403 and 429. Leave it out when the API answers `200` with an empty list. Without it, PKIaaS.io treats `404` as an error, because a wrong URL gives the same status.

## latestBy
The path of a date that picks the newest record when the API has several for one device, for example the last sync. The newest record decides, even when an older one meets the conditions. Records that meet the conditions but name different users are refused as a conflict. Leave `latestBy` out when the API has one record for each device.

## Limits
A mapping can be up to 32 KiB and use up to 10 credentials of up to 4096 characters each. An answer can be up to 512 KiB, and only its first page is read. PKIaaS.io compares the serial number exactly, so a search that also returns other devices is fine as long as the right device is on that page.
