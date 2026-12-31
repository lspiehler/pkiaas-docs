---
title: "Kerberos Proxy: Group Policy and Autoenrollment"
description: Trust the CA across the domain, give domain members the proxy's Kerberos CEP URL, and turn on autoenrollment.
---
Domain members log in at the proxy with their computer or user account, so they need no certificate or password first. Group Policy gives them the address and turns on autoenrollment, and Windows enrolls and renews on its own. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## 1. Trust the CA
Export the CA's certificate. For an issuing CA, export its root too with `pkiaas ca export --chain`.

```
pkiaas ca export --ca "Example CA" --format der --out root.cer
```

Publish it to Active Directory as an enterprise admin, so every domain member trusts it:

```powershell
certutil -dspublish -f root.cer RootCA
```

You can also add it in a Group Policy object under **Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Public Key Policies -> Trusted Root Certification Authorities**. Only certificates used to log in to Active Directory, such as smart card or certificate logon, also need `certutil -dspublish -f root.cer NTAuthCA`. See [Smart Card Logon](../tpm-and-smart-cards/smart-card-logon.md). Enrollment through the proxy doesn't need it. These are lasting changes to the forest. `-dspublish … RootCA` also adds the certificate to the **AIA** container. To take it away later, delete the CA's entry from both containers as an enterprise admin. `<CA name>` is the name in the CA's certificate.

```powershell
$pks = 'CN=Public Key Services,CN=Services,' + (Get-ADRootDSE).configurationNamingContext
foreach ($c in 'Certification Authorities', 'AIA') { ([ADSI]"LDAP://CN=<CA name>,CN=$c,$pks").DeleteTree() }
```

If you also published it to `NTAuthCA`, remove it there too. Otherwise certificates from the CA can still log in. `-store` lists the CAs, and `-delstore` removes the one with this thumbprint. The other CAs stay.

```powershell
$pks = 'CN=Public Key Services,CN=Services,' + (Get-ADRootDSE).configurationNamingContext
$nt = "ldap:///CN=NTAuthCertificates,${pks}?cACertificate?base?objectClass=certificationAuthority"
certutil -store $nt
certutil -delstore $nt '<thumbprint of the CA>'
```

Then run `gpupdate /force` on the domain controllers.

To check that a domain member trusts the CA, run `certutil -enterprise -verifystore Root <the CA's serial or name>` on a domain member after its first autoenrollment in step 3 below. Windows fetches the certificates from AD at that point, not at `gpupdate`.

## 2. Give domain members the address
The Kerberos CEP URL is `https://<proxy name>/policies/<policy ID>/cep`. `pkiaas windows policy show <policy>` lists it, and so does the policy's **Connection** tab on PKIaaS.io.

Put it in a Group Policy object that applies to the computers, linked to their OU. Computers in the default **Computers** container can't be reached that way because it takes no link. In that case link the GPO to the domain, and narrow it with security filtering to those computers, and for user certificates to their users. Run these as a domain admin. To filter on one account instead of a group, use `-TargetType Computer -TargetName '<NAME>$'` or `-TargetType User -TargetName '<user>'`.

```powershell
New-GPLink -Name '<GPO>' -Target (Get-ADDomain).DistinguishedName
Set-GPPermission -Name '<GPO>' -TargetName '<group>' -TargetType Group -PermissionLevel GpoApply
Set-GPPermission -Name '<GPO>' -TargetName 'Authenticated Users' -TargetType Group -PermissionLevel GpoRead -Replace
```

In the Group Policy object, navigate to **Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Public Key Policies -> Certificate Services Client - Certificate Enrollment Policy**. Set **Configuration Model** to **Enabled** and click **Add…**. Enter the Kerberos CEP URL, choose **Windows integrated** as the Authentication type and click **Validate Server**. Check **Priority**, enter `1` and click **Add**. With several addresses ([High availability](high-availability.md)), add each one with priority 1, 2 and so on. Keep **Active Directory Enrollment Policy** as the default if it is listed. For user certificates, do the same under **User Configuration**.

Then open **Certificate Services Client - Auto-Enrollment**, set **Configuration Model** to **Enabled**, and check **Renew expired certificates…** and **Update certificates that use certificate templates**.

You can do the same with PowerShell as a domain admin. For computers, run the lines below, where `<GPO>` is the Group Policy object's name. The policy's **Connection** tab fills these in for you.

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

For user certificates, set the same values under the user's keys (**User Configuration**):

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

`pkiaas windows policy show <policy> --json` gives the GUID as `guid` and the friendly name as `friendlyName`. The GUID comes in lower case without braces, and Windows wants it in upper case inside braces.

## 3. Check
On a domain member:

```powershell
gpupdate /target:computer /force
Get-CertificateEnrollmentPolicyServer -Scope All -context Machine    # lists the Kerberos CEP URL
certutil -pulse                                                      # autoenrollment now
Get-ChildItem Cert:\LocalMachine\My | Where-Object Issuer -like '*Example CA*'
```

For a user certificate, run these as that user, signed in on a domain member. Windows also enrolls users when they sign in.

```powershell
gpupdate /target:user /force
certutil -user -pulse
Get-ChildItem Cert:\CurrentUser\My | Where-Object Issuer -like '*Example CA*'
```

Then `pkiaas windows issuance list --proxy "Head office"` lists the certificates, and `--json` adds each account's SID. A template is offered only to callers its **Security** permissions allow, which `pkiaas windows template permission list <template>` shows. Group changes apply once the computer has a new Kerberos ticket, after a restart or `klist purge -li 0x3e7`.

## Clients behind a web proxy
Domain members must reach the proxy server directly, not through a web proxy. If they use one, add `*.<your AD domain>` or the proxy's name to their proxy bypass list. `<local>` doesn't cover it, and an IP address range such as `10.*` doesn't either, because clients use the name.

The place matters. On a computer with machine-wide proxy settings (`ProxySettingsPerUser` is `0`), enrollment used the bypass list in `DefaultConnectionSettings` under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\Connections`. A bypass in that value was enough on its own, and a bypass only in `netsh winhttp` or `ProxyOverride` wasn't used. Other proxy setups weren't tested. A Group Policy Preferences registry item can deliver the value, copied from a computer where enrollment already bypasses the web proxy. It replaces the whole value, proxy address included, so use it only for computers with the same proxy settings.

To deliver it, copy the value as text on such a computer:

```powershell
[Convert]::ToBase64String((Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\Connections').DefaultConnectionSettings)
```

Then put it in the Group Policy object as a domain admin, on a computer with the Group Policy Management tools, after `$text = '<that text>'`:

```powershell
Set-GPPrefRegistryValue -Name '<GPO>' -Context Computer -Action Update -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\Connections' -ValueName DefaultConnectionSettings -Type Binary -Value ([Convert]::FromBase64String($text))
```

To check, run `certutil -pulse` on a domain member that has no certificate from the CA yet. It gets one when the bypass works. When it doesn't, the client's Application log shows `0x80072efe`. For a quick look, the line below prints the address you gave it when the bypass works, and the web proxy's address when it doesn't. It reads the settings of the account that runs it, and computer certificates are enrolled by Local System.

```powershell
[Net.WebRequest]::GetSystemWebProxy().GetProxy('https://enroll.corp.example')
```

## If clients log in with NTLM
The proxy takes only Kerberos. Its event 201 "the client logged in with NTLM" means the client reached it by an IP address that its certificate covers, or by a name without an SPN, or Windows didn't treat the name as an intranet site. Use the proxy's DNS name, check its SPN ([Active Directory](active-directory.md)), and add `https://<proxy name>` to the Local Intranet zone. One way is **Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Internet Explorer -> Internet Control Panel -> Security Page -> Site to Zone Assignment List** with the value `1`.
