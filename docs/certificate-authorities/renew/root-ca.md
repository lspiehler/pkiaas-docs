---
title: Renew a Root CA
description: Create a new certificate for a PKIaaS.io root CA, install it on your devices before the CA uses it, start using it, and go back to the earlier certificate if something doesn't work.
---
A root CA signs its own new certificate. You can create the certificate now and use it later, which gives you time to install it on your devices first. Nothing changes for your devices until you start using it.

If devices enroll through Intune or with the enrollment features built into Windows, read [Intune](intune.md) or [Windows Enrollment](windows-enrollment.md) first.

## 1. Create the new certificate
1. Log in to PKIaaS.io and navigate to **Certificate Authorities -> Manage CAs**. Click on the CA and select "Edit CA" from the menu. The link in the expiration warning opens the same page.
2. Click **Renew** under **CA certificate**.
3. Enter how many days the new certificate should be valid, counted from today. Leave **Create the new certificate now, use it later** selected.

    ![Renew dialog with the new certificate created for later](../../images/ca-renew-dialog.png)

4. Read the effects and click **I have read and understand these effects**. Type the name of the CA and click **Create the new certificate**.

With the CLI:

```sh
pkiaas ca renew --ca "Example Root CA" --days 3650
```

Without `--days`, the new certificate is valid for as long as the current one was. Add `--dry-run` to see the effects without changing anything.

The new certificate is listed under **Other certificates of this CA** and marked **Not in use yet**. A CA can only have one certificate waiting like this. To create a different one, click **Delete** first.

![The new certificate, not in use yet](../../images/ca-renew-waiting.png)

## 2. Install it on your devices
Click **Download** next to the new certificate and install it on every device that trusts the CA, the same way the current certificate was installed. Keep the current certificate installed too, because the CA still uses it.

With the CLI, list the CA's certificates to find the serial number of the new one and export it:

```sh
pkiaas ca certificate list --ca "Example Root CA"
pkiaas ca certificate export <SERIAL> --ca "Example Root CA" --out new-root.pem
```

Add `--format der` if a device needs the certificate as a binary DER file.

## 3. Start using it
Do this before the current certificate expires.

1. Click **Start using it** next to the new certificate.
2. Read the effects. If the CA has templates with SCEP enabled or policies for Windows enrollment, they are named here.
3. Click **I have read and understand these effects**, type the name of the CA and click **Start using it**.

With the CLI:

```sh
pkiaas ca certificate use <SERIAL> --ca "Example Root CA"
```

Devices that only have the earlier certificate keep accepting the CA's certificates until it expires, including certificates issued after the change. Install the new certificate on them before then.

If intermediate CAs were issued by this CA, [update their chains](intermediate-ca.md#update-the-chain) next.

## Go back to the earlier certificate
The earlier certificate is kept, and the CA can use it again until it expires. Click **Use this one again** next to it, or run `pkiaas ca certificate use` with its serial number. You can switch back to the new certificate the same way.

![The CA uses its new certificate and the earlier one is kept](../../images/ca-renew-started.png)

Certificates issued in the meantime keep working. A certificate that expires later than the earlier CA certificate may be rejected once that CA certificate has expired.

## Use the new certificate at once
Select **Use the new certificate now** in the first step, or add `--use now` to `pkiaas ca renew`. The CA then uses the new certificate before any device has it, so only do this when no device has to be prepared. If the CA's certificate has already expired, this is the only choice.
