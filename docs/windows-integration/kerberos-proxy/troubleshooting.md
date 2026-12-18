---
title: "Kerberos Proxy: Troubleshooting"
description: The Kerberos enrollment proxy's Event Log entries and what Windows clients show when enrollment through it fails.
---
Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## Where to look
* **The proxy**: the **Application** event log, source `windows-enrollment-proxy` (`Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='windows-enrollment-proxy'} -MaxEvents 20`). Each entry says what to do.
* **PKIaaS.io**: the CA's log, and `pkiaas windows proxy show <proxy>` (enabled, last seen, its certificate). A refused request's event names a request ID that the CA's log has.
* **Clients**: `Get-Certificate` and `certreq` errors, and the **CertificateServicesClient-CertEnroll** events (13, 82 and others) in their Application log.

## The proxy's events
1xx are information, 2xx warnings, 3xx errors.

| Event | Meaning |
|---|---|
| 100, 101 | Started, stopped |
| 102 | Registered with PKIaaS.io |
| 103 | Key rotated |
| 104 | The HTTPS certificate it serves |
| 105 | PKIaaS.io takes its polls again |
| 106 | Installed, naming the service's account |
| 107 | Updated to a new version |
| 108 | Enabled again on PKIaaS.io: it relays, and `/health` answers 200 |
| 200 | Its HTTPS certificate expires within 30 days |
| 201 | A client was refused: it logged in with NTLM, it isn't in the proxy's forest, or its login failed |
| 202 | PKIaaS.io refused a relayed request; the CA's log says why |
| 203 | PKIaaS.io refused or limited its poll: its key was retired, the proxy is too old, or another server uses its key |
| 204 | More requests at once than it takes: add a proxy behind the same name if it repeats |
| 205 | A directory search failed |
| 206 | The uninstall couldn't finish a step |
| 207 | The service couldn't be restarted after a change |
| 208 | The Windows Firewall port couldn't be opened: open it yourself |
| 209 | Disabled on PKIaaS.io: it relays nothing, and `/health` answers 503 |
| 300 | No HTTPS certificate it can serve; names each certificate passed over and why |
| 301 | PKIaaS.io can't be reached |
| 302 | Active Directory can't be reached |
| 303 | Its signing key can't be used |
| 304 | A key rotation failed |
| 305 | Its settings are wrong, or it can't listen on its port |
| 306 | Not registered, deleted on PKIaaS.io, or `SERVER` changed: register again with a new token, or uninstall it |
| 307 | Windows older than Windows Server 2025 |
| 308 | The install failed, with the reason |

## What clients show
| Client error | Meaning |
|---|---|
| `WS_E_ENDPOINT_NOT_FOUND 0x803d000d` | The policy is disabled, deleted, or the address is wrong. |
| `WS_E_ENDPOINT_TOO_BUSY 0x803d0012` | PKIaaS.io didn't take the proxy's request: the proxy is disabled or doesn't serve the CA, or PKIaaS.io is unreachable. The proxy's event 202 or 209 says which. Event 82 "failed in authentication to all urls" means every proxy the client knows failed. |
| `WS_E_ENDPOINT_ACCESS_DENIED 0x803d0005` | The client's Kerberos ticket is for another account than the service's: for a gMSA, its `HTTP/` SPNs are missing; for Local System or a gMSA, another account holds `HTTP/<name>` (`setspn -Q HTTP/<name>` lists who does). The proxy may log nothing, as it can't read such a ticket. See [Active Directory](active-directory.md). |
| `WS_E_OPERATION_TIMED_OUT 0x803d0006` or `12029`, after a wait | The client can't reach the proxy's port: Windows Firewall on the proxy server, or the proxy is stopped. |
| `CERT_E_WRONG_USAGE 0x800b0110` on a renewal | The certificate isn't in its renewal period yet (the template's **Renewal period**). |
| `CRYPT_E_NOT_FOUND` | No template the caller may enroll for: check `pkiaas windows template permission list <template>`. A group change applies once the caller has a new Kerberos ticket. |
