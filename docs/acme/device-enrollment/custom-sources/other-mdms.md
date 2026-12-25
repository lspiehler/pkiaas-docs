---
title: Mappings for Other MDMs
description: Example custom source mappings for Mosyle, Kandji, SimpleMDM, Workspace ONE, Meraki Systems Manager and Fleet, written from the vendors' documentation.
---
**These mappings aren't tested with a real account.** They are written from each vendor's API documentation. Test yours with a managed device, an unknown serial number and a device that was removed, as described in [Custom inventory sources](../custom-sources.md#2-test-it), and correct it from the answer that the test shows.

Save the mapping as `mapping.json`. The commands to test and add it are in [Custom inventory sources](../custom-sources.md). Give each credential listed below with its own `--credential-file <name>=<file>`.

## Mosyle
Credentials are `accessToken`, `email` and `password`. Create an administrator for PKIaaS.io alone, with as few permissions as Mosyle allows, and never use a person's own account.
```
{
  "login": {
    "type": "login-request",
    "request": {
      "method": "POST",
      "url": "https://businessapi.mosyle.com/v1/login",
      "headers": {
        "accessToken": "{secret.accessToken}"
      },
      "json": {
        "email": "{secret.email}",
        "password": "{secret.password}"
      }
    },
    "token": {
      "header": "Authorization"
    },
    "lastsMinutes": 1380,
    "header": "Authorization",
    "prefix": "Bearer"
  },
  "request": {
    "method": "POST",
    "url": "https://businessapi.mosyle.com/v1/devices",
    "headers": {
      "accessToken": "{secret.accessToken}"
    },
    "json": {
      "operation": "list",
      "options": {
        "os": "ios",
        "serial_numbers": ["{serial}"]
      }
    }
  },
  "device": "response.0.devices",
  "fields": {
    "serial": "serial_number",
    "deviceName": "device_name",
    "mdmDeviceId": "deviceudid",
    "userEmail": "useremail",
    "userName": "username",
    "userAccount": "userid"
  },
  "managed": [
    {
      "field": "is_deleted",
      "in": ["0"]
    },
    {
      "field": "date_last_beat",
      "withinDays": 14
    }
  ]
}
```
* **login** - Mosyle's API needs an access token and also the email address and password of an administrator. The token comes back in the `Authorization` header and is used for 23 hours.
* **request** - The body asks for iOS devices with this serial number.
* **device** - The devices are in the first item of `response`.
* **managed** - The device must not be deleted and must have been in contact in the last 14 days.

Mosyle answers a refused request in the same way as an unknown device, so a problem with the credentials can look like not found.

## Kandji
The credential is `key`, an API token that may only read devices. Replace `example` in the host name with your own.
```
{
  "login": {
    "type": "api-key",
    "header": "Authorization",
    "prefix": "Bearer"
  },
  "request": {
    "method": "GET",
    "url": "https://example.api.kandji.io/api/v1/devices?serial_number={serial}"
  },
  "fields": {
    "serial": "serial_number",
    "deviceName": "device_name",
    "mdmDeviceId": "device_id",
    "userEmail": "user.email",
    "userName": "user.name"
  },
  "managed": [
    {
      "field": "mdm_enabled",
      "in": [true]
    },
    {
      "field": "is_removed",
      "in": [false]
    }
  ]
}
```
* **request** - Kandji also finds serial numbers that contain the one you ask for. PKIaaS.io keeps only the exact match.
* **fields** - A device without a user has no `user.email`, so make names that use it optional.
* **managed** - The device must have MDM turned on and must not be removed.

## SimpleMDM
The credential is `username`, which is the API key. SimpleMDM takes no password, so add `--no-password` to the command.
```
{
  "login": {
    "type": "basic"
  },
  "request": {
    "method": "GET",
    "url": "https://a.simplemdm.com/api/v1/devices?search={serial}&limit=100"
  },
  "device": "data",
  "fields": {
    "serial": "attributes.serial_number",
    "deviceName": "attributes.device_name",
    "mdmDeviceId": "id"
  },
  "managed": [
    {
      "field": "attributes.status",
      "in": ["enrolled"]
    }
  ]
}
```
* **request** - The search also looks in other values, such as the device's name. PKIaaS.io keeps only the device with the exact serial number.
* **fields** - The values are inside `attributes`. SimpleMDM has no user for a device.
* **managed** - The status must be `enrolled`.

## Workspace ONE
Credentials are `clientId` and `clientSecret`. Replace `na` in the token URL with your region and `as123.awmdm.com` with your API server.
```
{
  "login": {
    "type": "oauth",
    "tokenUrl": "https://na.uemauth.workspaceone.com/connect/token",
    "credentialsIn": "body"
  },
  "request": {
    "method": "GET",
    "url": "https://as123.awmdm.com/api/mdm/devices?searchby=Serialnumber&id={serial}"
  },
  "fields": {
    "serial": "SerialNumber",
    "deviceName": "DeviceFriendlyName",
    "mdmDeviceId": "Uuid",
    "userEmail": "UserEmailAddress",
    "userAccount": "UserName"
  },
  "managed": [
    {
      "field": "EnrollmentStatus",
      "in": ["Enrolled"]
    },
    {
      "field": "ComplianceStatus",
      "in": ["Compliant"]
    }
  ],
  "notFoundStatus": 404
}
```
* **login** - The token comes from a server for your region, which isn't the API server.
* **managed** - The device must be enrolled and compliant. Remove the condition on `ComplianceStatus` to accept devices that aren't compliant.
* **notFoundStatus** - Workspace ONE answers 404 for a device it doesn't know.

## Meraki
The credential is `key`, an API key. Replace `N_1234567890` with the ID of your Systems Manager network.
```
{
  "login": {
    "type": "api-key",
    "header": "Authorization",
    "prefix": "Bearer"
  },
  "request": {
    "method": "GET",
    "url": "https://api.meraki.com/api/v1/networks/N_1234567890/sm/devices?serials[]={serial}&fields[]=isManaged&fields[]=ownerEmail&fields[]=ownerUsername"
  },
  "fields": {
    "serial": "serialNumber",
    "deviceName": "name",
    "mdmDeviceId": "id",
    "userEmail": "ownerEmail",
    "userAccount": "ownerUsername"
  },
  "managed": [
    {
      "field": "isManaged",
      "in": [true]
    }
  ]
}
```
* **request** - Meraki sends some values only when the request names them in `fields[]`. `isManaged` is one of them, so don't remove it.
* **managed** - `isManaged` must be `true`.

## Fleet
The credential is `key`, the token of an API-only user. Replace `fleet.example.com` with your server.
```
{
  "login": {
    "type": "api-key",
    "header": "Authorization",
    "prefix": "Bearer"
  },
  "request": {
    "method": "GET",
    "url": "https://fleet.example.com/api/v1/fleet/hosts/{serial}?exclude_software=true"
  },
  "device": "host",
  "fields": {
    "serial": "hardware_serial",
    "deviceName": "display_name",
    "mdmDeviceId": "id",
    "userEmail": "end_users.0.idp_username",
    "userName": "end_users.0.idp_full_name"
  },
  "managed": [
    {
      "field": "mdm.enrollment_status",
      "in": ["On (automatic)", "On (manual)"]
    }
  ],
  "notFoundStatus": 404
}
```
* **request** - `exclude_software=true` keeps the answer small.
* **device** - The device is inside `host`.
* **fields** - The user is the first one in `end_users`.
* **managed** - These two statuses are for company-owned devices. Fleet also has `On (manual - personal)` for a personal device with a manual profile, which you can add to the list. A device with `On (personal)` can't be found, because Fleet doesn't get its real serial number.
* **notFoundStatus** - PKIaaS.io expects 404 for an unknown device.
