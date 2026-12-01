---
title: Status and Ping
description: Read the IoT-HSM page's status icons, ping an appliance, and know what to do when an appliance needs attention.
---
The **IoT-HSM** page, under **Certificate Authorities** in the navigation pane, shows the IoT-HSM appliances that hold your CA keys and what PKIaaS.io last heard from each. It appears when you can see at least one CA with an HSM key.

PKIaaS.io hears from an appliance only when it asks it something (a signature, a CRL or a ping) and when its agent starts. There is no live status, so an idle appliance and one that is switched off look the same until it is pinged or asked to sign.

## Appliances

Each card is one appliance, with the CAs whose keys it holds. The card is titled with the appliance's name, followed by its ID in small print. An appliance without a name is titled **IoT-HSM appliance** and its ID, with a **Name this appliance** link that explains how to name it. Names need IoT-HSM 1.2.0 or later; [Installation](installation.md) shows how to set one. The card also shows the appliance's IoT-HSM version and when it last answered.

* **Update available** means a newer IoT-HSM release exists. The version next to it links to the release notes. Update the appliance; if it runs as a container, update its image.
* **Older agent** means the appliance runs a version from before IoT-HSM 1.0.0. It signs, but doesn't describe itself, so its version, token and PIN state aren't shown. The card links to the latest release: update it to see them.

The table on each card lists the CAs with their token (and its PIN state when that needs attention), when the appliance last answered and signed, or since when the CA is dormant, and a **Ping** button.

CAs that no appliance has answered for yet, or whose appliances were forgotten, are listed together on the last card, **Appliance not known yet**. Ping one of them to find out which appliance holds its key.

When an appliance needs attention, a banner at the top of the page names it, for example "1 of 3 appliances needs attention". Click the appliance's name in the banner to go to its card.

### More than one appliance

A CA whose key is on more than one appliance, for example two appliances for high availability, is listed on each one's card. An appliance that has been silent for 7 days while another one answered for the CA is no longer shown for that CA (a CA's only appliance is always shown): the CA's details mark it **Hidden**, and it is removed once it has been silent for 90 days. A standby appliance that is never chosen to sign is heard from only when you ping the CA, so ping before you decide an appliance has been replaced.

### Forget an appliance

**Forget appliance** on an appliance's card removes a replaced appliance from your CAs at once, instead of waiting for it to be hidden. Click it, then **Forget** to confirm. Nothing is sent to the appliance, and it comes back if it answers for a CA again. Only the CAs you may modify stop showing it; the message says how many still do. An older agent's card has no **Forget appliance**: PKIaaS.io keeps no appliance record for it.

## Status icons

Each CA has a status icon before its name: on the IoT-HSM page, in **Manage CAs**, and on the **Edit CA** page beside the **Certificate Authority Name** label. In **Manage CAs** and on **Edit CA**, click the icon to open the CA's details on the IoT-HSM page. A card's icon shows the worst status of its CAs on that appliance.

| Icon | Status | Meaning | What to do |
| --- | --- | --- | --- |
| Red ✕ | Dormant | Nothing heard for over 7 days, and a request then went unanswered. Requests for the CA fail at once, except one every 10 minutes that tests the appliance again. | Check that the appliance is on and online, that its agent is running and that the token is in it. Restart the agent, then ping again. An agent restart, or a ping it answers, ends dormant at once. |
| Red ✕ | PIN rejected | The token refused the PIN the appliance has, so it signs nothing for the token's CAs. | In the IoT-HSM web interface, choose **HSM Options**, then **Set PINs**, and enter the right PIN; saving reloads the slots. Don't retry the wrong PIN: a YubiKey locks after 3 wrong PINs. |
| Red ✕ | PIN locked | The token is locked after too many wrong PINs. | Unblock the PIN with the token's PUK, then set it in the IoT-HSM web interface (**HSM Options**, **Set PINs**). |
| Amber ▲ | Busy | Its last answer said it was too busy to sign in time. | Usually passes on its own. If it keeps happening, check the appliance's load, or spread the CAs over more appliances. |
| Amber ▲ | PIN: one try left | Wrong PINs were tried on the token; one more locks it. | Correct the PIN in the IoT-HSM web interface (**HSM Options**, **Set PINs**) before anything signs with it again. |
| Amber ▲ | PIN: tries running low | Wrong PINs were tried on the token. | Correct the PIN in the IoT-HSM web interface (**HSM Options**, **Set PINs**) before it locks. |
| Amber ▲ | No answer to the last ping | The ping reached the appliance's channel and nothing answered in 10 seconds. | Check that the appliance is on and online, that its agent is running and that the token is in it. Restart the agent, then ping again. |
| Green ● | Heard from in the last 7 days | The appliance answered a request or a ping, or started, in the last 7 days. It's not a live status. | Nothing. Ping it to check now. |
| Grey ? | Not heard from in over 7 days | Nothing for over 7 days. Not a fault in itself: a CA nobody uses has nothing to answer. | Ping it to check now. If the CA's next request goes unanswered, the CA becomes dormant: see Dormant. |
| Grey ? | Nothing heard from it yet | No appliance has answered for the CA since the platform began keeping this. | Ping it. If there's no answer, see No answer to the last ping. |

The **Help** button on the IoT-HSM page shows the same list, with **Update available** and **Older agent**.

## Ping

**Ping** asks the CA's appliances to answer without signing anything. After the first answer it listens 2 seconds more, so it hears every appliance that has the CA key; a ping takes up to 12 seconds. The result shows under the button, for example "Answered in 0.4 s" or "No answer in 10 s". The answers update the CA's status and details, and end a dormant state.

A CA can be pinged once a minute: a second ping within the minute shows the first one's result and when it was sent. Each CA can be pinged up to 60 times a day, and not again while a ping of it is still running. Pinging needs the sign privilege in the CA.

If the appliance's channel certificate has expired, the appliance renews it with the CA key before it answers, which is one signature on the HSM.

## Details

Click a CA's name to open its **IoT-HSM Details**:

* its status and what to do about it
* when the appliance last answered, signed, offered to sign and started, since when the CA is dormant, and the result of the last ping
* the agent: its name, ID, version (with a link when an update is available), commit, the versions of its software, its clock offset and when its channel certificate expires
* the appliances with the key, with the version of each and when it last answered and signed
* the token and its PIN state, and the key: its type and size, the certificate hash, what it signs, and whether it supports native signing and subjects with `/`, `+` or `\`

The details also have a **Ping** button.

## Command line

The same information is available from the command line: `pkiaas hsm list` lists your CAs on IoT-HSM appliances, `pkiaas hsm show` shows a CA's details, `pkiaas hsm ping` pings a CA, and `pkiaas hsm forget` forgets an appliance. See the [CLI reference](../cli/reference.md#pkiaas-hsm).
