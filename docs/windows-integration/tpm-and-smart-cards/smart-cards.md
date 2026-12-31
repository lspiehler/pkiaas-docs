---
title: Smart Card and YubiKey Certificates on Windows
description: Put Windows user certificates from PKIaaS.io on a smart card or YubiKey, on a domain or outside one, and renew them with the PIN.
---
With a smart card or a YubiKey, the private key of a user's certificate is made on the card and never leaves it. The user enters the card's PIN to enroll, to renew and to use the certificate. Back to [TPM, Smart Card and YubiKey Certificates](../tpm-and-smart-cards.md).

To sign in to Windows with the card, start with [Smart Card Logon](smart-card-logon.md). Its starter template fills in the settings on this page for you.

## 1. Install the card's driver
Install the card vendor's driver on every computer where the card is used. For a YubiKey, that is the [YubiKey Smart Card Minidriver](https://www.yubico.com/support/download/smart-card-drivers-tools/). Without it, Windows shows the YubiKey only as "Identity Device (NIST SP 800-73 [PIV])".

Before you give the card to a user, change its default PIN. For a YubiKey, use YubiKey Manager or run `ykman piv access change-pin`.

If you want to unblock a YubiKey after too many wrong PINs, also set your own PUK before its first use on Windows, with `ykman piv access change-puk`. The driver blocks a PUK that still has the default value. A YubiKey with a blocked PIN and PUK must be reset, which deletes its certificates and keys. See [Setting PIN Unblock Code](https://docs.yubico.com/software/yubikey/tools/minidriver/md_set_pin_unblock.html) from Yubico.

## 2. Set up the template
Log in to PKIaaS.io, choose the CA in the top bar and navigate to **Windows (CEP/CES) -> Templates**. Open the template, or click "Add" to give one Windows settings. If you made the template from the **Smart Card Logon** starter, these fields and those under [On a domain](#on-a-domain) are already filled in. Otherwise set them yourself. The last column is the field in the file for `pkiaas windows template update`, which is described in [With the command line](../windows-template-settings.md#with-the-command-line).

| Tab | Field | Value | In the file |
| --- | --- | --- | --- |
| General | **For** | Users | `template.subjectType` is `user` |
| General | **Compatibility** | Windows Server 2008 or later | `template.schemaVersion` is `3` or `4` |
| Request Handling | **Allow private key to be exported** | Unchecked | `key.exportable` is `false` |
| Cryptography | **Provider category** | Key Storage Provider | `key.providerCategory` is `ksp` |
| Cryptography | **Algorithm name** | RSA | `key.algorithm` is `RSA` |
| Cryptography | **Minimum key size** | 2048 | `key.size` is `2048` |
| Cryptography | **Providers** | **Requests must use one of the following providers**, with only **Microsoft Smart Card Key Storage Provider** checked | `key.providers` is `["Microsoft Smart Card Key Storage Provider"]` |

Click "Save", and add the template to your enrollment policy on the policy's **Templates** tab. Then continue with the steps for your computers.

## On a domain
With the [Kerberos enrollment proxy](../kerberos-enrollment-proxy.md), Windows tells the user when a certificate is needed or due.

### Set it up
1. On the **Request Handling** tab of the template's Windows settings, check these three fields.
    * **Allow autoenrollment** - Windows enrolls and renews without a request by hand. In the file, `enrollment.autoenroll` is `true`.
    * **Prompt the user during enrollment** - Windows can't ask for the PIN without it, so enrollment and renewal fail and the user sees nothing. In the file, `enrollment.userInteraction` is `true`.
    * **Renew with the same key** - Every new key takes another slot on the YubiKey, and the old keys stay on it. The same key keeps the card from filling up. In the file, `key.reuseKeyOnRenewal` is `true`.
2. On the **Subject Name** tab, choose **Build from this Active Directory information** and the names you want in the certificate. Make sure **DNS name** is unchecked, because users don't have one and enrollment fails with it. In the file, `subject.altNames.dns` is `false`. Then click "Save".
3. On the **Security** tab, allow **Enroll** and **Autoenroll** for the group of users who have a card.
4. Give the users the policy's Kerberos address and turn on autoenrollment under **User Configuration**. See [Group Policy and Autoenrollment](../kerberos-proxy/group-policy.md#2-give-domain-members-the-address).

### What the user sees
Windows checks at sign-in and then every 8 hours. When a certificate is needed or due, a notification appears about 30 seconds later.

![The Certificate Enrollment notification](../../images/win-card-notification.png)

1. Click the notification. The **Certificate Enrollment** window opens.
2. Click **Next**. The template is listed with "Enrollment required" or "Renewal required".
3. Click **Enroll** and enter the PIN once.
4. Click **Finish**.

The notification is easy to miss. It stays for about 7 seconds and isn't kept in the notification center, and it comes back at the next check. Windows doesn't show it while **Do not disturb** is on. Tell your users what it looks like. To show it again at once, run `certutil -user -pulse` as the user.

**Note:** Get the first certificate this way too, and not with `Get-Certificate`. Windows doesn't renew a card certificate that was requested with `Get-Certificate`. It enrolls a second one next to it.

## Outside a domain
Windows can't renew a smart card certificate on its own here, because it needs the PIN to log in to PKIaaS.io. The user requests the certificate and renews it by hand.

Commands on this page use the same placeholders as [Autoenrollment and Renewal](../autoenrollment-and-renewal.md#two-addresses-one-policy).

### Set it up
1. In the template's Windows settings, choose **Supply in the request** on the **Subject Name** tab. A template that builds its names from Active Directory isn't offered outside a domain, so use a separate template if you have both kinds of users.
2. Check **Valid existing certificate** and **Allow key based renewal** on the **Issuance Requirements** tab. This needs **Compatibility** set to Windows Server 2012 / 2012 R2 on the **General** tab. Then click "Save".
3. On the policy's **General** tab, allow **Username and password**, **Client certificate** and **Key-based renewal** logins. The computer must reach port 4433 to renew.
4. [Trust the CA](../add-enrollment-policy.md#1-trust-the-ca) on the computer.

**Note:** Don't use a CA for this that Active Directory trusts for [Smart Card Logon](smart-card-logon.md#1-trust-the-ca-in-active-directory). With this template the names come from the request, so someone could ask for a certificate in the name of a domain user. Use a separate CA.

### Get the first certificate
Insert the card. As the user, in the user's own session, run this command and enter the PIN when Windows asks for it.

```powershell
Get-Certificate -Template <TEMPLATE> -Url <PASSWORD_CEP_URL> -Credential (Get-Credential) -SubjectName "CN=<name>" -CertStoreLocation Cert:\CurrentUser\My
```

### Renew by hand
Insert the card. As the user, run this command with the thumbprint of the certificate on the card.

```
certreq -user -enroll -policyserver <CERTIFICATE_CEP_URL> -cert <thumbprint> renew
```

1. Choose the certificate on the card and click **Next**.
2. Enter the PIN.
3. Click **Enroll**, then **Finish**.

A renewal with a new key takes another slot on the YubiKey, and the old key stays on it.

If the template doesn't allow key-based renewal, Windows first shows an error with `0x800b0110`. Click **Continue** and choose the certificate again, and the renewal goes on. The same error appears when the certificate isn't in its **Renewal period** yet. The CA's log then says when the period starts.

Remind your users before their certificates expire, because Windows doesn't tell them that the renewal failed. An expired certificate can't be renewed. Request a new one as in [Get the first certificate](smart-cards.md#get-the-first-certificate).

## Check that the key is on the card
As the user, run this command with the card inserted. Windows may ask for the PIN.

```
certutil -user -store My <thumbprint>
```

The output should show `Provider = Microsoft Smart Card Key Storage Provider`.

## If nothing happens
* **No notification on a domain** - Look in the **Application** event log. Event 38 says that user interaction is required, which is normal and means that the notification follows. Events 76, 82 and 13 with `NTE_SILENT_CONTEXT 0x80090022` mean that **Prompt the user during enrollment** is off. Nothing reaches PKIaaS.io then, so the CA's log doesn't show it.
* **No automatic renewal outside a domain** - This is how Windows works. Events 67, 68 and 15 with `NTE_SILENT_CONTEXT 0x80090022` say that Windows couldn't ask for the PIN. Renew by hand.

Windows logs most of these events only after you raise its log level. Run this command as the user, because the log level for computers doesn't apply to users.

```
reg add HKCU\Software\Microsoft\Cryptography\AutoEnrollment /v AEEventLogLevel /t REG_DWORD /d 0 /f
```
