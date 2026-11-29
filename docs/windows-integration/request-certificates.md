---
title: Request Certificates
description: Request certificates on a Windows client from PKIaaS.io with the Certificates snap-in or PowerShell, using a template offered by a Windows enrollment policy.
---
Before requesting certificates, the enrollment policy must be added to the Windows client. See [Add the Policy on Windows](add-enrollment-policy.md) if this step hasn't been completed yet.

Windows is offered the templates of the policy that are for the context it enrolls in (computer templates for machine certificates, user templates for user certificates) and that the credential it logged in with may request.

## With PowerShell
For a machine certificate, in PowerShell running as administrator:

```powershell
Get-Certificate -Template <TEMPLATE> -Url <CEP_URL> -Credential (Get-Credential) -SubjectName "CN=<name>" -DnsName <dns name> -CertStoreLocation Cert:\LocalMachine\My
```

For a user certificate, as the user:

```powershell
Get-Certificate -Template <TEMPLATE> -Url <CEP_URL> -Credential (Get-Credential) -SubjectName "CN=<name>" -CertStoreLocation Cert:\CurrentUser\My
```

`<TEMPLATE>` is the template's **Windows name**. The result shows `Status: Issued` and the certificate is in the store. If the request waits for approval, approve it in **X509 Certificates -> Pending Requests**.

## With the Certificates snap-in
1. Run `certlm.msc` (machine certificates) or `certmgr.msc` (user certificates). Right-click **Personal** and select **All Tasks -> Request New Certificate...**.

    ![Request New Certificate](../images/request-new-certificate.png)

2. Click **Next**, and select the enrollment policy that was added. Enter the credential's username and password if asked.

    ![Enrollment Policies](../images/enrollment-policies.png)

3. The templates offered to you are listed. Select the template you want and click **Next**. If a template isn't listed, check that the policy offers it, that it is **Compatible**, that it is for the right context (**Computers** or **Users**), and that the credential may request it.

    ![Templates](../images/ces-enabled-templates.png)

    **Note:** Windows keeps the policy for the policy's **Refresh interval**, 8 hours by default, so a template added or changed recently may not show yet. To see changes at once, delete the cached policy (see [Troubleshooting](troubleshooting.md#policy-cache)) or remove and add the policy again.

4. If the template takes names from the request, click the link "More information is required to enroll for this certificate. Click here to configure settings." and enter the subject and alternative names, then click **OK**.

    ![Certificate Properties Dialog](../images/certificate-properties-dialog.png)

5. Click **Enroll**. The certificate is issued and added to the **Personal** store.

    ![Certificate Enrollment](../images/certificate-enrollment.png)

Next, see [Autoenrollment and Renewal](autoenrollment-and-renewal.md).
