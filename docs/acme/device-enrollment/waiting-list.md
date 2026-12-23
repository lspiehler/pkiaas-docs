---
title: Device Enrollment Waiting List
description: List the devices that passed Apple's attestation but that no inventory source knows, and approve them into an allowlist.
---
An allowlist can keep a waiting list of devices that passed Apple's attestation but that none of their policy's sources knows. Their requests are still refused, but you can see them and approve them with one click instead of typing serial numbers.

## Turn it on
Log in to PKIaaS.io and navigate to **ACME -> Device Inventory**, open the allowlist and check **Waiting list** in its settings. With the command line, run
```
pkiaas acme inventory source update "<source>" --waiting-list on
```
The allowlist has to be one of the policy's sources. When a policy has several allowlists with the waiting list on, the first one in the policy's order lists the device.

A device is only listed when every source said it doesn't know the device. A device refused because a filter refused it, because a source couldn't be reached, or because its records conflict is never listed.

## Approve or dismiss
Devices waiting show under **Waiting for Approval** on the allowlist's page, with their **Serial Number**, **Model**, **CA**, **Via** (the ACME policy they asked through) and when they were first and last seen. Click a serial number, then click **Approve** to add it to the allowlist with an optional note, or **Dismiss** to remove it from the list. With the command line, run
```
pkiaas acme inventory waiting list --source "<source>"
pkiaas acme inventory waiting approve <serial> --source "<source>" --note "<note>"
pkiaas acme inventory waiting delete <serial> --source "<source>" --yes
```
An approved device enrolls the next time it asks. iPhones and iPads don't ask again by themselves after a refusal, so sync the device in your MDM. See [Troubleshooting](troubleshooting.md#a-refused-device-doesnt-ask-again).

A dismissed device is listed again if it asks again.

## Limits
* An entry is removed 30 days after the device last asked.
* An allowlist lists up to 1,000 devices. When the list is full, the entry that asked longest ago is replaced.
* Turning the waiting list off deletes every device waiting in it. PKIaaS.io warns you first, both in PKIaaS.io and in the command line, where `--yes` answers the question in a script.
