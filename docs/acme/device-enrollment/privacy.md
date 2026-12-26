---
title: Device Enrollment Privacy
description: What PKIaaS.io keeps about devices during ACME device enrollment, and what it doesn't.
---
PKIaaS.io keeps as little about devices as it can.

* **Attestation** - Apple's attestation includes the device's serial number and hardware ID. PKIaaS.io checks it and then discards it. Only the serial number, a hash of the device's key and the names for its certificate are kept with the order.
* **Inventory lookups** - Intune, Jamf Pro and custom sources are asked each time a device asks for a certificate. PKIaaS.io keeps no copy of their inventories. For custom sources, see [What your API learns](custom-sources/security.md#what-your-api-learns).
* **Waiting list** - Only allowlists with the waiting list on store devices they don't know, with their serial number, model, CA, ACME policy and when they asked, for up to 30 days. See [Waiting list](waiting-list.md).
* **CA log** - The CA's log records each device request with the device's serial number. When an MDM holds conflicting records for a device, the log line names those records and their users.
* **Certificates** - Certificates carry the names you choose, which can include the user's name, UPN or email address. This is why templates that send certificates to CT logs can't be used for device enrollment.
* **Credentials** - Jamf Pro client secrets and the credentials of custom sources are stored encrypted and never shown again. The Intune connection uses the read-only PKIaaS.io Device Inventory app and stores no secret.
