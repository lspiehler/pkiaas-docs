---
title: Add the Policy on Windows
description: Trust your PKIaaS.io CA on a Windows client and add the PKIaaS.io certificate enrollment policy, with the Certificates snap-in or PowerShell, for users or computers.
---
Before adding the policy to Windows, set up an enrollment policy with at least one template and a credential. See [Set Up an Enrollment Policy](set-up-enrollment-policy.md) if this step hasn't been completed yet.

Commands on this page use these placeholders:

* `<CEP_URL>` - the policy's CEP address, from its **Connection** tab, such as `https://cep.pkiaas.io/policies/<policy ID>/password` for username and password logins.
* `<TEMPLATE>` - the template's **Windows name**, from **Windows (CEP/CES) -> Templates**.

## 1. Trust the CA
Windows enrolls only for a CA it trusts. Log in to PKIaaS.io and navigate to **Certificate Authorities -> Manage CAs**, click the CA and select **Get CA Certificate(s)**, and download the certificate. Then, in a command prompt running as administrator, add it to the computer's Trusted Root Certification Authorities:

```
certutil -addstore Root <ca.crt>
```

Adding it to the computer's store makes it trusted for users of the computer too.

## 2. Add the enrollment policy
Windows keeps enrollment policies separately for the computer (machine certificates) and for each user (user certificates). Add the policy in the context of the certificates you want.

### With PowerShell
For machine certificates, in PowerShell running as administrator:

```powershell
Add-CertificateEnrollmentPolicyServer -Url <CEP_URL> -context Machine -Credential (Get-Credential) -AutoEnrollmentEnabled
```

For user certificates, as the user (no administrator rights needed):

```powershell
Add-CertificateEnrollmentPolicyServer -Url <CEP_URL> -context User -Credential (Get-Credential) -AutoEnrollmentEnabled
```

Enter the credential's username and password when asked. A wrong password shows `WS_E_ENDPOINT_ACCESS_DENIED 0x803d0005`.

To check that it was added:

```powershell
Get-CertificateEnrollmentPolicyServer -Scope All -context Machine
Get-CertificateEnrollmentPolicyServer -Scope All -context User
```

**Note:** Windows doesn't keep this username and password for autoenrollment, so a policy added this way is for certificates you request by hand. For computers and users that should renew on their own, add the policy's client certificate address as well: see [Autoenrollment and Renewal](autoenrollment-and-renewal.md).

### With the Certificates snap-in
1. Run `certlm.msc` (machine certificates) or `certmgr.msc` (user certificates). Right-click **Personal** and select **All Tasks -> Advanced Operations -> Manage Enrollment Policies...**.

    ![Manage enrollment Policies](../images/manage-enrollment-policies.png)

2. Click **Add** and enter the CEP address. Select **Username/password** as the authentication type and click **Validate Server**. Enter the credential's username and password when asked. Click **Add** to save the enrollment policy server.

    ![Add Enrollment Policy Server](../images/add-enrollment-policy-server.png)

    The client certificate address doesn't go here: Windows allows only one address per policy this way. Add it in Local Security Policy or Group Policy instead (see [Autoenrollment and Renewal](autoenrollment-and-renewal.md#2-add-the-client-certificate-address)).

### Domain-joined computers
Computers in a domain can get the policy from Group Policy. In a Group Policy object, under **Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies**, open **Certificate Services Client - Certificate Enrollment Policy**, set **Configuration Model** to **Enabled** and add the CEP addresses. Each computer still gets its first certificate by hand: see [Autoenrollment and Renewal](autoenrollment-and-renewal.md#domain-joined-computers).

## Remove the policy
```powershell
Remove-CertificateEnrollmentPolicyServer -Url <CEP_URL> -context Machine
```

Use `-context User` for a user's policy.

Next, see [Request Certificates](request-certificates.md).
