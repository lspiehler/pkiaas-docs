---
title: Move from the Classic Addresses
description: Move Windows computers and users from a CA's retired classic CEP addresses to its enrollment policy's addresses, without re-enrolling.
---
Before enrollment policies, each CA had one set of Windows addresses, its classic addresses:

| Login | Classic CEP address |
| --- | --- |
| Username and password | `https://cep.pkiaas.io/<CA ID>` |
| Client certificate | `https://<CA ID>.mtls.pkiaas.io:4433/Certificate` |

**The classic addresses no longer work.** Windows clients still set up with them get no policy, so they can't request or renew certificates; certificates they already have stay valid until they expire. Move them to their policy's addresses.

Moving changes only the address. The settings the CA had before enrollment policies are in a policy named **Default**, which keeps the ID Windows knows the old policy by, its templates and its credentials. Certificates already issued renew through the new address, and nothing needs to be enrolled again.

Commands on this page use these placeholders:

* `<CLASSIC_URL>` - the classic address the client uses now.
* `<NEW_URL>` - the Default policy's address for the same login, from step 1.

## 1. Find the new address
Log in to PKIaaS.io, choose the CA in the top bar, navigate to **Windows (CEP/CES) -> Policies** and click the policy named **Default**. Its **Connection** tab shows its addresses:

| Classic address | New address |
| --- | --- |
| `https://cep.pkiaas.io/<CA ID>` | `https://cep.pkiaas.io/policies/<policy ID>/password` |
| `https://<CA ID>.mtls.pkiaas.io:4433/Certificate` | `https://<policy ID>.mtls.pkiaas.io:4433/policies/<policy ID>/cep` |

The username and password stay the same. If nobody has the password any more, create a new credential on the policy's **Credentials** tab (see [Set Up an Enrollment Policy](set-up-enrollment-policy.md#credentials)), or click "New password" on the credential's row. A new password stops the old one at once, on every computer using it.

## 2. Find where the classic address was added
List the enrollment policies of the computer and of the current user:

```powershell
Get-CertificateEnrollmentPolicyServer -Scope All -context Machine
Get-CertificateEnrollmentPolicyServer -Scope All -context User
```

Change the address in the same place it was added. For the computer's policies, the registry tells which place that was:

* Under `HKLM\SOFTWARE\Policies\Microsoft\Cryptography\PolicyServers`: it was added in **Local Security Policy** or **Group Policy**. Follow [A](move-from-classic-addresses.md#a-local-security-policy-or-group-policy).
* Under `HKLM\SOFTWARE\Microsoft\Cryptography\PolicyServers`: it was added with **PowerShell** or the **Certificates snap-in**. Follow [B](move-from-classic-addresses.md#b-powershell-or-the-certificates-snap-in).

### A. Local Security Policy or Group Policy
1. Run `secpol.msc`, or edit the Group Policy object in Group Policy Management, and go to **Security Settings -> Public Key Policies** (in a Group Policy object: **Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies**). Open **Certificate Services Client - Certificate Enrollment Policy**.
2. Click **Add** and enter `<NEW_URL>`. Choose the same authentication type as the classic entry: **Username/password** for the username and password address, **X.509 Certificate** for the client certificate address. Click **Validate Server**, and enter the credential's username and password, or select the certificate, when asked. Give it the same priority and options as the classic entry, and click **Add**.
3. Select the classic entry, click **Remove**, and click **OK**.

Do this for each classic entry: a computer that renews with a client certificate usually has both addresses.

### B. PowerShell or the Certificates snap-in
Added this way, Windows allows only one address per policy, so remove the classic address first. Adding the new one while the classic one is still there fails with `ERROR_BUSY 0x800700aa` ("The requested resource is in use").

Run them as SYSTEM for machine certificates. A username and password address alone can't renew automatically (Windows keeps no password for autoenrollment): computers that renew on their own need the client certificate address (see [Autoenrollment and Renewal](autoenrollment-and-renewal.md)). For a username and password address:

```powershell
Remove-CertificateEnrollmentPolicyServer -Url <CLASSIC_URL> -context Machine -Confirm:$false
Add-CertificateEnrollmentPolicyServer -Url <NEW_URL> -context Machine -Credential (Get-Credential) -AutoEnrollmentEnabled
```

For a client certificate address, log in with the computer's current certificate from this CA:

```powershell
Remove-CertificateEnrollmentPolicyServer -Url <CLASSIC_URL> -context Machine -Confirm:$false
$cert = Get-Item Cert:\LocalMachine\My\<thumbprint>
Add-CertificateEnrollmentPolicyServer -Url <NEW_URL> -context Machine -Credential (New-Object Microsoft.CertificateServices.Commands.PkiCredential($cert)) -AutoEnrollmentEnabled
```

For a user's policy, run the same commands as the user, with `-context User`.

With the Certificates snap-in, open **Manage Enrollment Policies...** (see [Add the Policy on Windows](add-enrollment-policy.md#with-the-certificates-snap-in)), remove the classic address, then add the new one.

## 3. Clear the old policy and check
Windows keeps a copy of each policy. Delete the classic address's copy and enroll now, in a command prompt running as administrator:

```
certutil -policyserver "<CLASSIC_URL>" -policycache delete
certutil -pulse
```

Then, in PKIaaS.io, navigate to **Logs**. Each time a client loads the policy, the log names the policy and the credential or certificate it logged in with.

If something doesn't work, see [Troubleshooting](troubleshooting.md).
