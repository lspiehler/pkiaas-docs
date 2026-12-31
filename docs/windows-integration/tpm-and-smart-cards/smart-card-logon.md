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
1. Navigate to **Certificate Templates -> Create Template** and enter a name.
2. Choose **Domain Controller** as the "Starter Template" and click "Create Template".
3. Navigate to **Windows (CEP/CES) -> Templates**, click "Add", choose the new template and click "Continue".
4. The Windows settings are already filled in for domain controllers. Click "Save".

The **Security** tab appears after the first save.

If you use your own template instead, check **Digital Signature** and **Key Encipherment** on its **Key Usage** tab. Under **Extended Key Usage**, check **Client Authentication**, **Server Authentication** and **Smart Card Logon**, and enter `1.3.6.1.5.2.3.5`, which is KDC Authentication, under **Custom EKU OIDs**. Remove all attributes from its **Subject** tab, because they can't be combined with names from Active Directory. The Windows settings are then filled in the same way. If the template already has Windows settings, make sure that **For** is Computers, **Allow autoenrollment** is checked, the only provider is **Microsoft Software Key Storage Provider**, and **Build from this Active Directory information** is chosen with **DNS name** checked.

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

If a domain controller already has a certificate for this from AD CS, it may keep using that one. This works too, as long as your computers trust its issuer.

A domain controller without a usable certificate logs event 19 or 29 from Kerberos-Key-Distribution-Center in its **System** log.

## 3. Set up the user template
Use a separate certificate template for the users.

1. Navigate to **Certificate Templates -> Create Template** and enter a name.
2. Choose **Smart Card Logon** as the "Starter Template" and click "Create Template".
3. Navigate to **Windows (CEP/CES) -> Templates**, click "Add", choose the new template and click "Continue".
4. The Windows settings are already filled in for users with a smart card or YubiKey. The certificate gets the user's UPN and security identifier (SID) from Active Directory, so that the domain controller can find the account. Click "Save".
5. On the **Security** tab, allow **Enroll** and **Autoenroll** for the group of users who have a card.
6. Add the template to an enrollment policy that allows Kerberos logins.
7. Give the users the policy's Kerberos address and turn on autoenrollment under **User Configuration**. See [Group Policy and Autoenrollment](../kerberos-proxy/group-policy.md#2-give-domain-members-the-address).

If you use your own template instead, check **Digital Signature** and **Key Encipherment** on its **Key Usage** tab, and **Client Authentication** and **Smart Card Logon** under **Extended Key Usage**. Remove all attributes from its **Subject** tab, because they can't be combined with names from Active Directory. The Windows settings are then filled in the same way.

If the template already has Windows settings, compare them with [Smart Card and YubiKey Certificates](smart-cards.md#2-set-up-the-template), including the steps under [On a domain](smart-cards.md#on-a-domain). On the **Subject Name** tab, choose **Build from this Active Directory information**, check **User principal name (UPN)** and **Add the security identifier (SID) extension for strong mapping**, and uncheck **DNS name**. Never choose **Supply in the request** here, because users could then ask for a certificate in someone else's name.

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
