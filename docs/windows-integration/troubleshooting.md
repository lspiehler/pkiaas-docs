---
title: Troubleshooting
description: "Find out why a Windows client can't enroll or renew a PKIaaS.io certificate: error codes, the CA log, the enrollment debug log and the policy cache."
---
## Start with the CA log
Most refusals are explained in the CA's log, even when Windows shows only a generic error. Log in to PKIaaS.io, choose the CA in the top bar and open **Logs**. Lines from Windows enrollment name the policy, the credential and the template, never a username or password. For example:

* `wrong password for credential "<name>"` - the username is known but the password is wrong.
* `no credential of the policy has the username` - the username doesn't belong to any of the policy's credentials.
* `credential "<name>" is disabled` or `credential "<name>" has expired` - turn it on, or change its **Expires**, on the policy's **Credentials** tab.
* `too many failed logins from this IP address` or `for this username` - logins are refused for a while after repeated failures; the line says for how long.
* `template <name> doesn't allow key-based renewal` - expected when the template doesn't allow key-based renewal: Windows then renews with a client certificate login (see [Autoenrollment and Renewal](autoenrollment-and-renewal.md#how-renewal-works)).
* `logged in; sent the policy with N templates` - a successful login; N is how many templates the client was offered.
* `GetPolicies with a client certificate … logged in` - a login with a certificate, through the client certificate address.
* `certificate … enters its renewal period on <date>` - a renewal tried before the template's **Renewal period**; Windows tries again later.
* `CES V2 key-based renewal: issued certificate …, renewing certificate …` or `CES V2 certificate login renewal: issued certificate …, renewing certificate …` - a successful renewal.

The **Windows (CEP/CES) -> Issuances** page lists the certificates Windows clients received, with the policy, credential, template and login method of each.

## Error codes
| Error | Meaning |
| --- | --- |
| `WS_E_ENDPOINT_ACCESS_DENIED 0x803d0005` | A wrong username or password, or a refused key-based renewal. Read the CA log for which. |
| `CERT_E_WRONG_USAGE 0x800b0110` | A key-based renewal the template doesn't allow, or one made before the certificate's renewal period. |
| `WS_E_ENDPOINT_UNREACHABLE 0x803d0010`, WinHttp 12029 | The address can't be reached: check the address, DNS, firewalls and proxies. For client certificate logins, port 4433 must be reachable. |
| `NTE_SILENT_CONTEXT 0x80090022` | Autoenrollment can't log in to a username and password address: Windows keeps no password for it. Add the policy's client certificate address (see [Autoenrollment and Renewal](autoenrollment-and-renewal.md)). With a smart card, Windows can't ask for the PIN. See [TPM, Smart Card and YubiKey Certificates](tpm-and-smart-cards.md). |
| `0x8009481a` | The template requires key attestation, and the computer was not able to prove that its key was created in a TPM. The reason can be found in the CA log. See [Key Attestation](tpm-and-smart-cards/key-attestation.md#troubleshooting) for more information. |
| `ERROR_NO_SUCH_DOMAIN 0x8007054b` | Normal on a computer that isn't joined to a domain, and harmless. |

## Renewals stop
1. **The addresses**: as administrator, `Get-CertificateEnrollmentPolicyServer -Scope All -context Machine` (or, as the user, `-context User`) must list the client certificate address with `AuthType` `Certificate`. With only the username and password address, autoenrollment can't renew (`NTE_SILENT_CONTEXT`).
2. **Autoenrollment is on**: `Get-CertificateAutoEnrollmentPolicy -Scope Applied -context Machine` says `Enabled`.
3. **The certificate is still valid**: an expired certificate can't log in for its renewal. Request a new one by hand (see [Autoenrollment and Renewal](autoenrollment-and-renewal.md#1-get-the-first-certificate)).
4. **The policy allows it**: **Client certificate** logins on the policy's **General** tab (and **Key-based renewal** if the template allows it), and port 4433 reachable from the client.
5. **What Windows did**: run `certutil -pulse` (as the user, `certutil -user -pulse`) and read the **Application** event log. Events 64 and 65 say the policy was loaded and which certificate logged in, 20 that a certificate was renewed; 67, 68 and 15 say loading the policy failed, with the reason. Events 82, 80, 76 and 13 mean the enrollment server refused the request: the CA log says why. With `NTE_SILENT_CONTEXT` in them, nothing reached the server. Windows logs only failures unless this value is set, as administrator:

    ```powershell
    if (-not (Test-Path HKLM:\SOFTWARE\Microsoft\Cryptography\AutoEnrollment)) { New-Item HKLM:\SOFTWARE\Microsoft\Cryptography\AutoEnrollment | Out-Null }
    Set-ItemProperty HKLM:\SOFTWARE\Microsoft\Cryptography\AutoEnrollment -Name AEEventLogLevel -Value 0 -Type DWord
    ```

6. **The CA log**, for what PKIaaS.io answered (see [Start with the CA log](troubleshooting.md#start-with-the-ca-log)).

## Enrollment debug log
To see what Windows enrollment does, turn on its debug log as administrator:

```
certutil -setreg -f Enroll\Debug 0xffffffe3
```

Machine and SYSTEM enrollment write to `%windir%\CertEnroll.log`, user enrollment to `%USERPROFILE%\CertEnroll.log`. Turn it off again with:

```
certutil -delreg Enroll\Debug
```

## Policy cache
Windows keeps the policy for the policy's **Refresh interval**, so templates or credentials changed in PKIaaS.io may not show on a client until then. To fetch the policy again at once, delete the cached copy:

```
certutil -policyserver <CEP_URL> -policycache delete
```

Add `-user` for a user's policy (`certutil -user -policyserver <CEP_URL> -policycache delete`).

## A template isn't offered
* The policy must offer the template, and the template must be **Compatible** on the policy's **Templates** tab; the tab lists the problems of an incompatible one with how to fix them.
* The template must be for the context you enroll in: **Computers** for machine certificates, **Users** for user certificates.
* The credential must be allowed the template: **All the policy offers**, or the template checked under **Only these:**.
* The policy must be **Enabled**.
