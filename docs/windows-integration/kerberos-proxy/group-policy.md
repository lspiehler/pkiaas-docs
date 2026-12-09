---
title: "Kerberos Proxy: Group Policy and Autoenrollment"
description: Trust the CA across the domain, give domain members the proxy's Kerberos CEP URL, and turn on autoenrollment.
---
Domain members log in at the proxy with their computer or user account, so they need no certificate or password first: Group Policy gives them the address and turns on autoenrollment, and Windows enrolls and renews on its own. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## 1. Trust the CA
Export the CA's certificate (for an issuing CA, its root too: `pkiaas ca export --chain`):

```
pkiaas ca export --ca "Example CA" --format der --out root.cer
```

Publish it to Active Directory as an enterprise admin, so every domain member trusts it:

```powershell
certutil -dspublish -f root.cer RootCA
```

Or add it in a Group Policy object under **Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies › Trusted Root Certification Authorities**. Only for certificates used to log in to Active Directory (smart card or certificate logon), also `certutil -dspublish -f root.cer NTAuthCA`; enrollment through the proxy doesn't need it. Both are lasting changes to the forest. `-dspublish … RootCA` also adds the certificate to the **AIA** container: to take it away later, delete the CA's entry from both, as an enterprise admin:

```powershell
$pks = 'CN=Public Key Services,CN=Services,' + (Get-ADRootDSE).configurationNamingContext
foreach ($c in 'Certification Authorities', 'AIA') { ([ADSI]"LDAP://CN=<CA name>,CN=$c,$pks").DeleteTree() }
```

Check, on a domain member after its first autoenrollment (step 3 below; Windows fetches the certificates from AD then, not at `gpupdate`): `certutil -enterprise -verifystore Root <the CA's serial or name>`.

## 2. Give domain members the address
The Kerberos CEP URL is `https://<proxy name>/policies/<policy ID>/cep`. `pkiaas windows policy show <policy>` lists it, as does the policy's **Connection** tab on PKIaaS.io.

In a Group Policy object that applies to the computers: linked to their OU. Computers in the default **Computers** container can't be reached that way (it takes no link): link the GPO to the domain, and narrow it to those computers, and for user certificates their users, with security filtering, as a domain admin (a group, or one account with `-TargetType Computer -TargetName '<NAME>$'` or `-TargetType User -TargetName '<user>'`):

```powershell
New-GPLink -Name '<GPO>' -Target (Get-ADDomain).DistinguishedName
Set-GPPermission -Name '<GPO>' -TargetName '<group>' -TargetType Group -PermissionLevel GpoApply
Set-GPPermission -Name '<GPO>' -TargetName 'Authenticated Users' -TargetType Group -PermissionLevel GpoRead -Replace
```

Then: **Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies › Certificate Services Client - Certificate Enrollment Policy**. Set **Configuration Model** to **Enabled**, click **Add…**, enter the Kerberos CEP URL, choose **Windows integrated** as the Authentication type, click **Validate Server**, check **Priority**, enter `1` and click **Add**. With several addresses ([High availability](high-availability.md)), add each: priority 1, 2, …. Keep **Active Directory Enrollment Policy** as the default if it is listed. For user certificates, do the same under **User Configuration**.

Then **Certificate Services Client - Auto-Enrollment**: **Configuration Model** = **Enabled**, with **Renew expired certificates…** and **Update certificates that use certificate templates** checked.

Or with PowerShell as a domain admin, for computers (`<GPO>` is the Group Policy object's name; the policy's **Connection** tab fills these in):

```powershell
$key = 'HKLM\Software\Policies\Microsoft\Cryptography\PolicyServers\PKIaaS'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName URL -Type String -Value '<Kerberos CEP URL>'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName PolicyID -Type String -Value '{<policy GUID, upper case>}'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName FriendlyName -Type String -Value '<friendly name>'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName Flags -Type DWord -Value 16
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName AuthFlags -Type DWord -Value 2
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName Cost -Type DWord -Value 1
Set-GPRegistryValue -Name '<GPO>' -Key 'HKLM\Software\Policies\Microsoft\Cryptography\AutoEnrollment' -ValueName AEPolicy -Type DWord -Value 7
```

For user certificates, the same values under the user's keys (**User Configuration**):

```powershell
$key = 'HKCU\Software\Policies\Microsoft\Cryptography\PolicyServers\PKIaaS'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName URL -Type String -Value '<Kerberos CEP URL>'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName PolicyID -Type String -Value '{<policy GUID, upper case>}'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName FriendlyName -Type String -Value '<friendly name>'
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName Flags -Type DWord -Value 16
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName AuthFlags -Type DWord -Value 2
Set-GPRegistryValue -Name '<GPO>' -Key $key -ValueName Cost -Type DWord -Value 1
Set-GPRegistryValue -Name '<GPO>' -Key 'HKCU\Software\Policies\Microsoft\Cryptography\AutoEnrollment' -ValueName AEPolicy -Type DWord -Value 7
```

`pkiaas windows policy show <policy> --json` gives the GUID (`guid`, lower case without braces: Windows wants it upper case in braces) and the friendly name (`friendlyName`).

## 3. Check
On a domain member:

```powershell
gpupdate /target:computer /force
Get-CertificateEnrollmentPolicyServer -Scope All -context Machine    # lists the Kerberos CEP URL
certutil -pulse                                                      # autoenrollment now
Get-ChildItem Cert:\LocalMachine\My | Where-Object Issuer -like '*Example CA*'
```

For a user certificate, as that user, signed in on a domain member (Windows also enrolls users when they sign in):

```powershell
gpupdate /target:user /force
certutil -user -pulse
Get-ChildItem Cert:\CurrentUser\My | Where-Object Issuer -like '*Example CA*'
```

Then `pkiaas windows issuance list --proxy "Head office"` lists the certificates (`--json` adds each account's SID). A template is offered only to callers its **Security** permissions allow (`pkiaas windows template permission list <template>`); group changes apply once the computer has a new Kerberos ticket (after a restart, or `klist purge -li 0x3e7`).

## If clients log in with NTLM
The proxy takes only Kerberos. Its event 201 "the client logged in with NTLM" means the client reached it by an IP address or a name without an SPN, or Windows didn't treat the name as an intranet site: use the proxy's DNS name, check its SPN ([Active Directory](active-directory.md)), and add `https://<proxy name>` to the Local Intranet zone, for example with **Computer Configuration › Policies › Administrative Templates › Windows Components › Internet Explorer › Internet Control Panel › Security Page › Site to Zone Assignment List** (value `1`).
