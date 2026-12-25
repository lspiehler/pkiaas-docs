---
title: Use Intune Through Your Own App Registration
description: Look devices up in Microsoft Intune with an Entra app registration of your own, through Microsoft Graph and a custom inventory source.
---
The built-in [Intune source](../inventory-sources.md#microsoft-intune) is simpler and has no secret to renew, so use it unless you must use an app registration of your own. This page is also a model for other APIs with an OAuth login.

**How it was tested** - With a real Intune tenant and an iPhone. The mapping gave the same values as the built-in Intune source. No device was enrolled through it.

## 1. Register the app
The last step needs a Global Administrator or Privileged Role Administrator of your tenant.

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), navigate to **Entra ID -> App registrations** and click **New registration**.
2. Enter a name, choose **Single tenant only** and click **Register**. Copy the **Application (client) ID** and the **Directory (tenant) ID** from the **Overview** page.
3. Navigate to **Certificates & secrets -> Client secrets** and click **New client secret**. Copy its **Value**, which is shown only once. Note when it expires, because devices are refused after that until you give the source a new one.
4. Navigate to **API permissions** and click **Add a permission**. Choose **Microsoft Graph**, then **Application permissions**, and add **DeviceManagementManagedDevices.Read.All**.
5. Click **Grant admin consent** and confirm.

## 2. Add it to PKIaaS.io
Save this mapping as `intune.json` and replace the zeros in `tokenUrl` with your tenant ID.
```
{
  "login": {
    "type": "oauth",
    "tokenUrl": "https://login.microsoftonline.com/00000000-0000-0000-0000-000000000000/oauth2/v2.0/token",
    "scope": "https://graph.microsoft.com/.default",
    "credentialsIn": "body"
  },
  "request": {
    "method": "GET",
    "url": "https://graph.microsoft.com/v1.0/deviceManagement/managedDevices?$filter=serialNumber%20eq%20'{serial}'&$select=id,serialNumber,deviceName,azureADDeviceId,userPrincipalName,emailAddress,userDisplayName,managementState,complianceState,lastSyncDateTime"
  },
  "device": "value",
  "fields": {
    "serial": "serialNumber",
    "deviceName": "deviceName",
    "mdmDeviceId": "id",
    "entraDeviceId": "azureADDeviceId",
    "userPrincipalName": "userPrincipalName",
    "userEmail": "emailAddress",
    "userName": "userDisplayName"
  },
  "managed": [
    {
      "field": "managementState",
      "in": ["managed"]
    },
    {
      "field": "complianceState",
      "in": ["compliant"]
    },
    {
      "field": "lastSyncDateTime",
      "withinDays": 30
    }
  ],
  "latestBy": "lastSyncDateTime"
}
```
Put the client ID in the file `client-id.txt` and the secret in `client-secret.txt`. Then test the mapping with a managed device and add the source.
```
pkiaas acme inventory source test --file intune.json --credential-file clientId=client-id.txt --credential-file clientSecret=client-secret.txt --serial <serial>
pkiaas acme inventory source create --name "Intune through Graph" --type custom --file intune.json --credential-file clientId=client-id.txt --credential-file clientSecret=client-secret.txt
```

If the result says that `login.microsoftonline.com` refused the login, look at the HTTP status. With 401, check the client secret. With 400, check the tenant ID in `tokenUrl` first, then the client ID.

## The mapping line by line
* **login** - PKIaaS.io gets a token from your tenant with the client ID and secret, and sends it with the device request. The scope asks for the permissions you granted to the app.
* **request** - `$filter` asks for the device with this serial number, and `$select` names the values the mapping uses. `%20` is a space.
* **device** - Microsoft Graph puts the list of devices in `value`.
* **fields** - The names on the right are those of Microsoft Graph. A device that isn't registered in Entra ID has an `azureADDeviceId` of only zeros, so don't use `{entraDeviceId}` in certificate names unless all your devices are registered.
* **managed** - The device must be managed, compliant and synced in the last 30 days. Remove the condition on `complianceState` to accept devices that aren't compliant.
* **latestBy** - Intune can keep old records of a device. The one that synced last decides. If two records meet the conditions and name different users, the device is refused until you delete the old record in Intune.
