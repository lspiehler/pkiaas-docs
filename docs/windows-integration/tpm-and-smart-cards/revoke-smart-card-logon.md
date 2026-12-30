---
title: Block a Revoked Smart Card from Signing In
description: Why a revoked smart card or YubiKey can still sign in to Windows for a while, and how to clear the domain controllers' cache and require the network at sign-in.
---
When a smart card or YubiKey is lost, revoke its certificate. The card may still sign in for some time after that, because domain controllers and computers remember earlier answers. This page shows how to stop it. Back to [Smart Card Logon](smart-card-logon.md).

## Before you need it
Turn on this setting in a Group Policy object that applies to the computers.

**Computer Configuration -> Policies -> Administrative Templates -> System -> Logon -> Always wait for the network at computer startup and logon**

Without it, Windows signs the user in with the logon it remembers and asks the domain controller afterwards. A user with a revoked card then still reaches the desktop, but gets no Kerberos tickets for the network.

## When a card is lost
1. If nobody may sign in with the account, disable it in Active Directory.
2. Revoke the certificate. See [Revoke Certificates](../../certificate-management/revoke-certificates.md), or run `pkiaas cert revoke <serial> --reason keyCompromise`.
3. On **every** domain controller, delete the remembered revocation answers in PowerShell as administrator. A restart isn't needed. Windows keeps these answers separately for each account and the domain controller uses those of the SYSTEM account, so this runs the commands as SYSTEM in a scheduled task.

    ```powershell
    $clear = 'certutil -urlcache ocsp delete & certutil -urlcache crl delete & certutil -setreg chain\ChainCacheResyncFiletime @now'
    $action = New-ScheduledTaskAction -Execute cmd.exe -Argument "/c $clear"
    Register-ScheduledTask -TaskName ClearRevocationCache -User SYSTEM -Action $action
    Start-ScheduledTask -TaskName ClearRevocationCache
    ```

    After a few seconds, check that it worked and remove the task. `LastTaskResult` should be `0`.

    ```powershell
    Get-ScheduledTaskInfo -TaskName ClearRevocationCache
    Unregister-ScheduledTask -TaskName ClearRevocationCache -Confirm:$false
    ```

4. Try to sign in with the card, if you still have it. The sign-in screen should refuse it.

    ![The sign-in screen refuses a revoked smart card](../../images/win-card-revoked.png)

## Why a revoked card still works
| What happens | Why | What to do |
| --- | --- | --- |
| The card signs in as before | The domain controller remembers that the certificate was good. OCSP answers from PKIaaS.io are valid for 7 days and CRLs for 30 days, and it can use them until then. | Delete the remembered answers on every domain controller |
| The user reaches the desktop but not the network | The domain controller refuses the card, but the computer used the logon it remembers. | Turn on **Always wait for the network at computer startup and logon** |
| The user signs in on a computer that is offline | The computer can't ask a domain controller. | Get the computer back, or connect it to the network |

## Check what the domain controller did
* **Security log** - Event 4768 with result code `0x3E` means that the domain controller refused the certificate. The event is logged only after you turn it on as in [Check](smart-card-logon.md#6-check).
* **System log** - Event 21 from Kerberos-Key-Distribution-Center says "The certificate is revoked."

How long a domain controller really keeps an answer wasn't tested, so delete the answers instead of waiting. The Group Policy setting was tested through the registry value it writes. Disabling the account and signing in offline weren't tested with PKIaaS.io certificates either. Both are standard Windows behavior.
