---
title: Autoenrollment and Renewal
description: Let Windows computers and users renew PKIaaS.io certificates on their own, with or without a domain, by adding the policy's client certificate address as their preferred policy server.
---
With autoenrollment, Windows renews certificates before they expire, with no one at the computer. The template must have **Allow autoenrollment** checked in its Windows settings (**Request Handling** tab).

## Two addresses, one policy
A policy has two CEP addresses on its **Connection** tab, and Windows uses both, as in Microsoft's [key-based renewal setup](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/certificate-enrollment-certificate-key-based-renewal):

* **Username and password** - for the first certificate, which is requested once by hand.
* **Client certificate** - for renewals: Windows logs in with the certificate it already has, so no password is involved.

**Automatic renewal works only through the client certificate address.** Windows keeps no username and password that autoenrollment can use: with only the username and password address, autoenrollment fails with `NTE_SILENT_CONTEXT 0x80090022` and nothing reaches PKIaaS.io, for computers (on a domain or not) and for users. So:

1. Each computer (or user) gets its first certificate by hand, with the username and password address.
2. The client certificate address is added as the preferred policy server (priority 1).
3. From then on, Windows renews on its own.

Commands on this page use these placeholders:

* `<PASSWORD_CEP_URL>` - the **Username and password** CEP address, such as `https://cep.pkiaas.io/policies/<policy ID>/password`.
* `<CERTIFICATE_CEP_URL>` - the **Client certificate** CEP address, such as `https://<policy ID>.mtls.pkiaas.io:4433/policies/<policy ID>/cep`.
* `<POLICY_GUID>` - the policy's enrollment ID, in braces and upper case, such as `{6712E86E-0AA6-4B22-B5D5-1054C196C9BB}`: the **Enrollment ID** Windows shows when it validates the address, or the `Id` from `Get-CertificateEnrollmentPolicyServer`. (`pkiaas windows policy show` prints the same GUID in lower case without braces.)
* `<TEMPLATE>` - the template's **Windows name**.

The policy must allow **Client certificate** logins (**General** tab), and **Key-based renewal** logins too if the template allows key-based renewal, and clients must be able to reach port 4433. The screenshots on this page come from a test system: its addresses use another domain and port.

## Computers
### 1. Get the first certificate
Trust the CA first (see [Add the Policy on Windows](add-enrollment-policy.md#1-trust-the-ca)). Then, in PowerShell running as administrator, with a credential from the policy's **Credentials** tab:

```powershell
Get-Certificate -Template <TEMPLATE> -Url <PASSWORD_CEP_URL> -Credential (Get-Credential) -SubjectName "CN=<name>" -DnsName <dns name> -CertStoreLocation Cert:\LocalMachine\My
```

`Status` says `Issued`. The certificate snap-in's **Request New Certificate** works too (see [Request Certificates](request-certificates.md)).

### 2. Add the client certificate address
#### With Local Security Policy
1. Run `secpol.msc` as administrator and open **Security Settings › Public Key Policies › Certificate Services Client - Certificate Enrollment Policy**. Set **Configuration Model** to **Enabled**.

    ![Certificate Enrollment Policy set to Enabled](../images/win-gp-enrollment-policy-enabled.png)

2. Click **Add…**. Enter the client certificate CEP address, choose **X.509 Certificate** as the **Authentication type** and click **Validate Server**. Windows shows the computer's certificate from your CA: click **OK** (leave **Remember me** unchecked). Check **Priority**, enter `1` and click **Add**.

    ![Windows offers the computer's certificate](../images/win-gp-validate-certificate.png)

    ![The client certificate address validated, priority 1](../images/win-gp-add-certificate-server.png)

    **Validate Server** needs a certificate from the CA on the computer where you click it, which is why the first certificate comes first.

3. Optional: click **Add…** again for the username and password CEP address, with **Username/password**, **Validate Server** with the credential, and priority `10`. It is used for new certificates you request by hand, not for renewals.

    ![The username and password address validated, priority 10](../images/win-gp-add-password-server.png)

4. Check **Default** next to the policy, and click **OK**. Windows refuses to save without exactly one default ("A default enrollment policy must be specified").

    ![The policy checked as default](../images/win-gp-default-policy.png)

Both addresses share the policy's enrollment ID, so the list shows the policy once. Select it and click **Properties** to see its addresses, their priorities and authentication types:

![The policy's two addresses](../images/win-gp-policy-properties.png)

#### With PowerShell
Run as administrator. It adds the client certificate address where Local Security Policy keeps it:

```powershell
$key = New-Item 'HKLM:\SOFTWARE\Policies\Microsoft\Cryptography\PolicyServers\PKIaaS' -Force
New-ItemProperty $key.PSPath -Name URL -Value '<CERTIFICATE_CEP_URL>' | Out-Null
New-ItemProperty $key.PSPath -Name PolicyID -Value '<POLICY_GUID>' | Out-Null
New-ItemProperty $key.PSPath -Name FriendlyName -Value '<policy name>' | Out-Null
New-ItemProperty $key.PSPath -Name Flags -Value 17 -PropertyType DWord | Out-Null
New-ItemProperty $key.PSPath -Name AuthFlags -Value 8 -PropertyType DWord | Out-Null
New-ItemProperty $key.PSPath -Name Cost -Value 1 -PropertyType DWord | Out-Null
```

`AuthFlags` 8 is certificate authentication, `Cost` is the priority. `Add-CertificateEnrollmentPolicyServer` can't do this: it has no priority, and it refuses a second address for the same policy (`0x800700aa ERROR_BUSY`).

### 3. Turn on autoenrollment
In PowerShell running as administrator:

```powershell
Set-CertificateAutoEnrollmentPolicy -EnableAll -context Machine; gpupdate /target:computer /force
```

Or in Local Security Policy, **Certificate Services Client - Auto-Enrollment**: set **Configuration Model** to **Enabled** and check both boxes.

![Auto-Enrollment enabled](../images/win-gp-autoenrollment.png)

A domain Group Policy setting overrides the local one. To turn it off again: `Set-CertificateAutoEnrollmentPolicy -PolicyState NotConfigured -context Machine`, then `gpupdate /target:computer /force`.

### 4. Check it
```powershell
Get-CertificateEnrollmentPolicyServer -Scope All -context Machine
```

lists the client certificate address with `AuthType` `Certificate` and `Priority` 1 (and the username and password address with priority 10, if added). To have Windows check now instead of at its next regular run, as administrator:

```
certutil -pulse
```

The CA log then shows `CEP V2: GetPolicies with a client certificate for policy <policy ID>: the certificate with serial … logged in; sent the policy`, and, once the certificate is in its renewal period, `CES V2 key-based renewal: issued certificate …, renewing certificate …` (or `CES V2 certificate login renewal: …` when the template doesn't allow key-based renewal).

## Domain-joined computers
Domain computers can get certificates with their Active Directory login through a [Kerberos enrollment proxy](kerberos-enrollment-proxy.md). Without one, domain-joined computers work as above: each one gets its first certificate by hand ([step 1](autoenrollment-and-renewal.md#1-get-the-first-certificate)), and Group Policy hands out the addresses and turns on autoenrollment. A computer without a certificate from the CA gets nothing from these settings.

In a Group Policy object that applies to the computers, under **Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies**:

1. **Certificate Services Client - Certificate Enrollment Policy**: set **Configuration Model** to **Enabled** and add the addresses as in [step 2](autoenrollment-and-renewal.md#with-local-security-policy): the client certificate address with priority 1, and optionally the username and password address with priority 10. Click **Validate Server** on a computer that has a certificate from the CA. Keep **Active Directory Enrollment Policy** as the default if it is listed: PKIaaS.io's policy doesn't need to be the default.

    ![The GPO's enrollment policy list with Active Directory as default](../images/win-gpo-enrollment-policy-domain.png)

2. **Certificate Services Client - Auto-Enrollment**: set **Configuration Model** to **Enabled**, and check both boxes.

The same with PowerShell, as a domain administrator (`<GPO>` is the Group Policy object's name):

```powershell
$key = 'HKLM\Software\Policies\Microsoft\Cryptography\PolicyServers\PKIaaS'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName URL -Type String -Value '<CERTIFICATE_CEP_URL>'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName PolicyID -Type String -Value '<POLICY_GUID>'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName FriendlyName -Type String -Value '<policy name>'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName Flags -Type DWord -Value 16
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName AuthFlags -Type DWord -Value 8
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName Cost -Type DWord -Value 1
Set-GPRegistryValue -Name '<GPO>' -Key 'HKLM\Software\Policies\Microsoft\Cryptography\AutoEnrollment' -ValueName AEPolicy -Type DWord -Value 7
```

The computers pick it up at their next Group Policy refresh (`gpupdate /target:computer /force` applies it at once).

## Users
User certificates work the same way. On a computer that isn't joined to a domain:

1. **The first certificate**, as the user (no administrator rights needed), after the CA is trusted:

    ```powershell
    Get-Certificate -Template <TEMPLATE> -Url <PASSWORD_CEP_URL> -Credential (Get-Credential) -SubjectName "CN=<name>" -CertStoreLocation Cert:\CurrentUser\My
    ```

2. **The client certificate address**, as administrator, while the user is logged on (their settings are loaded only then). Users can't write their own policy settings, so an administrator writes them under the user's SID (`<USER_SID>`, e.g. from `(New-Object Security.Principal.NTAccount('<COMPUTER>\<user>')).Translate([Security.Principal.SecurityIdentifier]).Value`):

    ```powershell
    $key = New-Item 'Registry::HKEY_USERS\<USER_SID>\Software\Policies\Microsoft\Cryptography\PolicyServers\PKIaaS' -Force
    New-ItemProperty $key.PSPath -Name URL -Value '<CERTIFICATE_CEP_URL>' | Out-Null
    New-ItemProperty $key.PSPath -Name PolicyID -Value '<POLICY_GUID>' | Out-Null
    New-ItemProperty $key.PSPath -Name FriendlyName -Value '<policy name>' | Out-Null
    New-ItemProperty $key.PSPath -Name Flags -Value 17 -PropertyType DWord | Out-Null
    New-ItemProperty $key.PSPath -Name AuthFlags -Value 8 -PropertyType DWord | Out-Null
    New-ItemProperty $key.PSPath -Name Cost -Value 1 -PropertyType DWord | Out-Null
    ```

3. **Autoenrollment for users**, as administrator: `Set-CertificateAutoEnrollmentPolicy -EnableAll -context User`. Then, as the user: `gpupdate /target:user /force`.

`Get-CertificateEnrollmentPolicyServer -Scope All -context User`, run as the user, lists the client certificate address. `certutil -user -pulse`, run as the user, renews now when the certificate is due. User autoenrollment runs only while the user is logged on. A certificate on a smart card or YubiKey needs the PIN and doesn't renew this way. See [TPM, Smart Card and YubiKey Certificates](tpm-and-smart-cards.md).

## Change a credential's password
Click **New password** on the policy's **Credentials** tab (or `pkiaas windows credential update <ID> --policy <policy> --new-secret --out <file>`). The old password stops working at once: logins with it are refused with `WS_E_ENDPOINT_ACCESS_DENIED 0x803d0005`, and the CA log says `wrong password for credential "<name>"`.

Renewals through the client certificate address don't use the password, so they keep working, and there is nothing to change on the computers: Windows keeps no copy of the password. Use the new password for the next first certificates.

## Remove an address
* Added with Local Security Policy or a GPO: open **Certificate Enrollment Policy** again, select the policy and click **Properties**, select the address and click **Remove** (or **Remove…** in the list for the whole policy). Deleting its registry keys isn't enough: the next Group Policy refresh puts them back.
* Added with the PowerShell commands above: delete the key, e.g. `Remove-Item 'HKLM:\SOFTWARE\Policies\Microsoft\Cryptography\PolicyServers\PKIaaS' -Recurse`. In a GPO: `Remove-GPRegistryValue -Name '<GPO>' -Key 'HKLM\Software\Policies\Microsoft\Cryptography\PolicyServers\PKIaaS'`.
* Added with `Add-CertificateEnrollmentPolicyServer`: `Remove-CertificateEnrollmentPolicyServer -Url <address> -context Machine -Confirm:$false`.

Then delete the cached policy: `certutil -policyserver <address> -policycache delete`.

## How renewal works
Windows renews a certificate when it enters its **Renewal period**, the number of days before expiry set in the template's Windows settings (**General** tab), but not before most of its validity has passed: a renewal period as long as the validity doesn't make Windows renew at once. PKIaaS.io refuses a renewal before the period starts (CA log: `certificate … enters its renewal period on <date>`). It renews in one of two ways:

* **Key-based renewal** - Windows signs the renewal request with the key of the certificate it renews, with no username or password. It is allowed when the template has **Allow key based renewal** checked (which needs **Valid existing certificate** and Windows Server 2012 compatibility, schema 4) and the policy allows **Key-based renewal** logins.
* **Client certificate login** - when key-based renewal isn't allowed, Windows retries about a second later, logging in with the certificate it renews to the policy's client certificate address, on port 4433. The policy must allow **Client certificate** logins.

Even key-based renewals need the client certificate address: Windows loads the policy through it before it sends the renewal, so keep **Client certificate** logins allowed and port 4433 reachable.

Either way, check **Revoke on renewal** for the template on the policy's **Templates** tab to have the old certificate revoked when the new one is issued.

A certificate that has expired can't log in for its renewal: get a new first certificate by hand, as in [step 1](autoenrollment-and-renewal.md#1-get-the-first-certificate).

### Renew by hand
To renew a machine certificate now, as administrator:

```
certreq -machine -enroll -q -policyserver <CERTIFICATE_CEP_URL> -cert <thumbprint> renew
```

It prints `The requested certificate has been issued.` When the template doesn't allow key-based renewal, certreq also prints `could not be submitted … CERT_E_WRONG_USAGE` for the refused key-based attempt, while the certificate is issued through the client certificate login: check the certificate store or the CA log.
