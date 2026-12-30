---
title: Smart Card Logon to Active Directory with a YubiKey
description: Set up smart card logon with PKIaaS.io certificates, from the trust in Active Directory and the domain controller certificate to the user's smart card or YubiKey.
---
With smart card logon, users sign in to Windows with a smart card or YubiKey and its PIN instead of a password. PKIaaS.io can issue all the certificates for it, so you don't need Active Directory Certificate Services (AD CS). Back to [TPM, Smart Card and YubiKey Certificates](../tpm-and-smart-cards.md).

## What you need
* A [Kerberos enrollment proxy](../kerberos-enrollment-proxy.md) in the domain. The certificates get their names from Active Directory, which works only through the proxy.
* An enterprise admin for step 1.
* Users with a user principal name (UPN) in Active Directory. `Get-ADUser <user>` shows it.
* Domain controllers and computers that can reach the CA's OCSP and CRL addresses, because they check whether certificates are revoked.

## 1. Trust the CA in Active Directory
Active Directory must trust the CA twice, once as a root and once for logons. This is done once per forest. Export the CA's certificate where you use the CLI.

```
pkiaas ca export --ca "Example CA" --format der --out root.cer
```

Copy the file to a computer in the domain and publish it there as an enterprise admin.

```
certutil -dspublish -f root.cer RootCA
certutil -dspublish -f root.cer NTAuthCA
```

`NTAuthCA` must get the certificate of the CA that issues the user certificates. Then run `gpupdate /force` on the domain controllers and the computers.

**Note:** From now on, a certificate from this CA can sign in to your domain as the account it names, even as a domain admin. Make sure that nobody you don't trust with that can get a certificate with a name of their choice from this CA. That includes Windows templates with **Supply in the request**, public certificate requests, SCEP, and certificates requested on the website or with the CLI. The dangerous certificates are those with **Client Authentication**, **Smart Card Logon**, PKINIT Client Authentication or Any Purpose, and those without an extended key usage. The safest choice is a CA that you use only for this domain.

## 2. Give the domain controllers a certificate
A domain controller needs its own certificate before it accepts smart cards.

### The certificate template
Navigate to **Certificate Templates -> Manage Templates**, and create a template or edit one. Set these fields on the **Key Usage** tab.

* **Key Usage** - Check **Digital Signature** and **Key Encipherment**.
* **Extended Key Usage** - Check **Client Authentication**, **Server Authentication** and **Smart Card Logon**.
* **Custom EKU OIDs** - Enter `1.3.6.1.5.2.3.5`, which is KDC Authentication.

### Its Windows settings
Navigate to **Windows (CEP/CES) -> Templates**, add Windows settings to the template and set these fields. The file for a computer certificate in [With the command line](../windows-template-settings.md#with-the-command-line) is a good start.

| Tab | Field | Value |
| --- | --- | --- |
| General | **For** | Computers |
| Request Handling | **Allow autoenrollment** | Checked |
| Cryptography | **Algorithm name** and **Minimum key size** | RSA, 2048 |
| Cryptography | **Providers** | Only **Microsoft Software Key Storage Provider** |
| Subject Name | **Build from this Active Directory information** | **DNS name** checked under the alternate subject name |

Click "Save". The **Security** tab appears after the first save.

### Enroll the domain controllers
1. On the template's **Security** tab, allow **Enroll** and **Autoenroll** for the **Domain Controllers** group.
2. Add the template to an enrollment policy that allows Kerberos logins. If your domain controllers already use a policy, add it to that one, because the commands for the next step set only one policy per computer.
3. Give the domain controllers the policy's Kerberos address and turn on autoenrollment. See [Group Policy and Autoenrollment](../kerberos-proxy/group-policy.md#2-give-domain-members-the-address), and use a Group Policy object that applies to the domain controllers.
4. On each domain controller, run these commands in PowerShell as administrator.

    ```powershell
    gpupdate /target:computer /force
    certutil -pulse
    ```

5. Enrollment takes up to a minute. Run this command until it lists the new certificate.

    ```powershell
    Get-ChildItem Cert:\LocalMachine\My | Where-Object { $_.EnhancedKeyUsageList.ObjectId -contains '1.3.6.1.5.2.3.5' }
    ```

6. Run `Restart-Service kdc` so that the domain controller uses the certificate at once.

These steps were tested on a domain controller that had no other certificate for this. If yours already has one from AD CS, it may keep using that one. This works too, as long as your computers trust its issuer.

A domain controller without a usable certificate logs event 19 or 29 from Kerberos-Key-Distribution-Center in its **System** log.

## 3. Set up the user template
Use a separate certificate template for the users. On its **Key Usage** tab, check **Digital Signature** and **Key Encipherment**, and under **Extended Key Usage** check **Client Authentication** and **Smart Card Logon**.

Then set up its Windows settings as in [Smart Card and YubiKey Certificates](smart-cards.md#2-set-up-the-template), including the steps under [On a domain](smart-cards.md#on-a-domain). On the **Subject Name** tab, set these fields so that the domain controller can find the user's account.

* **Build from this Active Directory information** - Choose it.
* **DNS name** - Uncheck it. Users don't have one and enrollment fails with it.
* **User principal name (UPN)** - Check it.
* **Add the security identifier (SID) extension for strong mapping** - Check it.

Click "Save" when you are done.

## 4. Prepare the computers
Install the [card's driver](smart-cards.md#1-install-the-cards-driver) on every computer where users sign in with the card. The **Smart Card** service must be running.

To make sure that a revoked card can't sign in, also turn on **Always wait for the network at computer startup and logon**. See [Block a Revoked Smart Card](revoke-smart-card-logon.md).

## 5. Sign in
1. The user signs in with the password once, clicks the **Certificate Enrollment** notification and enters the PIN. See [What the user sees](smart-cards.md#what-the-user-sees).
2. The user signs out.
3. On the sign-in screen, the user clicks **Sign-in options**, chooses the smart card icon and enters the PIN.

After that, the sign-in screen asks for the PIN right away. Sign-in keeps working after the certificate is renewed, with the same key or a new one.

## 6. Check
To see smart card logons on a domain controller, turn on their audit events in PowerShell as administrator.

```powershell
auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4768 } -MaxEvents 20 | Format-List TimeCreated, Message
```

Event 4768 with result code `0x0` and pre-authentication type 16 is a successful smart card logon. It shows the issuer and serial number of the user's certificate.

These steps were tested with a root CA that issues the certificates itself. An intermediate CA wasn't tested.
