---
title: "Kerberos Proxy: Troubleshooting"
description: The Kerberos enrollment proxy's Event Log entries and what Windows clients show when enrollment through it fails.
---
Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## Where to look
* **The proxy** - Look in the **Application** event log, source `windows-enrollment-proxy`, with `Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='windows-enrollment-proxy'} -MaxEvents 20`. Each entry says what to do.
* **PKIaaS.io** - Look in the CA's log, and run `pkiaas windows proxy show <proxy>` to see whether it is enabled, when it was last seen and its certificate. The event for a refused request names a request ID that the CA's log has.
* **Kerberos logins** - [How Kerberos logins work](kerberos-logins.md) explains how a login reaches the proxy, with a table of what you see, why and what to do.
* **Clients** - Look at the errors from `Get-Certificate` and `certreq`, and the **CertificateServicesClient-CertEnroll** events (13, 82 and others) in their Application log.

## The proxy's events
Events 1xx are information, 2xx are warnings and 3xx are errors.

| Event | Meaning |
|---|---|
| 100, 101 | Started, stopped |
| 102 | Registered with PKIaaS.io |
| 103 | Key rotated |
| 104 | The HTTPS certificate it serves |
| 105 | PKIaaS.io takes its polls again |
| 106 | Installed, naming the service's account |
| 107 | Updated to a new version |
| 108 | Enabled again on PKIaaS.io. It relays again, and `/health` answers 200 |
| 109 | A failed install was rolled back. It names what was undone |
| 200 | Its HTTPS certificate expires within 30 days |
| 201 | A client was refused because it logged in with NTLM, it isn't in the proxy's forest, or its login failed |
| 202 | PKIaaS.io refused a relayed request, and the CA's log says why |
| 203 | PKIaaS.io refused or limited its poll because its key was retired, the proxy is too old, or another server uses its key |
| 204 | More requests at once than it takes. If it repeats, add a proxy behind the same name |
| 205 | A directory search failed |
| 206 | The uninstall couldn't finish a step |
| 207 | The service couldn't be restarted after a change |
| 208 | The Windows Firewall port couldn't be opened, so open it yourself |
| 209 | Disabled on PKIaaS.io. It relays nothing, and `/health` answers 503 |
| 210 | The install couldn't save the key's account for the installer's pages. Run `windows-enrollment-proxy.exe key create` to save it |
| 211 | A failed install was rolled back, but not all of it. It names each step that failed, for example a proxy PKIaaS.io couldn't be told is gone, so clients are still sent to it. Disable it with `pkiaas windows proxy update <proxy> --enabled off` or delete it with `pkiaas windows proxy delete <proxy> --yes`. To install again instead, give it a new token with `pkiaas windows proxy update <proxy> --new-secret --out <file>` |
| 212 | A newer HTTPS certificate for its name can't be used, for example because the service's account may not read its key. It names the certificate, why and the fix, and says which certificate HTTPS keeps using until it expires. It repeats once a day while it lasts (proxy 0.5.0 or later) |
| 300 | No HTTPS certificate it can serve. Names each certificate passed over and why |
| 301 | PKIaaS.io can't be reached |
| 302 | Active Directory can't be reached |
| 303 | Its signing key can't be used |
| 304 | A key rotation failed |
| 305 | Its settings are wrong, or it can't listen on its port |
| 306 | Not registered, deleted on PKIaaS.io, or `SERVER` changed. Register again with a new token, or uninstall it |
| 307 | Windows older than Windows Server 2025 |
| 308 | The install failed, with the reason |

## What clients show
| Client error | Meaning |
|---|---|
| `WS_E_ENDPOINT_NOT_FOUND 0x803d000d` | The policy is disabled or deleted, or the address is wrong. |
| `WS_E_ENDPOINT_TOO_BUSY 0x803d0012` | PKIaaS.io didn't take the proxy's request. The proxy is disabled or doesn't serve the CA, or PKIaaS.io can't be reached. The proxy's event 202 or 209 says which. Event 82 "failed in authentication to all urls" means every proxy the client knows failed. |
| `WS_E_ENDPOINT_ACCESS_DENIED 0x803d0005` | The client's Kerberos ticket is for another account than the service's. The proxy writes event 201 "…which can't decrypt it (KRB_AP_ERR_MODIFIED)…", which names the ticket's SPN, or "…The token supplied to the function is invalid". Proxies older than version 0.5.1 often log nothing. Another account may hold `HTTP/<name>`, and `setspn -Q HTTP/<name>` lists who does. For a gMSA under the server's own name, the ticket is for the computer account, so add the `HTTP/` SPNs to the gMSA. See [How Kerberos logins work](kerberos-logins.md#find-why-a-login-fails). |
| `WS_E_OPERATION_TIMED_OUT 0x803d0006` or `12029`, after a wait | The client can't reach the proxy's port. Windows Firewall on the proxy server blocks it, or the proxy is stopped. |
| `0x80072efe` or WinHTTP `12030`, and nothing in the proxy's log | The client sent its request to its web proxy, which closed the connection. The client logs CertEnroll events 68, 67 and 15 and AutoEnrollment event 6. Add the proxy's name to the client's bypass list, as in [Clients behind a web proxy](group-policy.md#clients-behind-a-web-proxy). |
| `0x80072f06` or WinHTTP `12038` | The proxy's HTTPS certificate doesn't have the name the client connects to, for example when it connects by IP address. Use the proxy's DNS name, and check the certificate as in [HTTPS certificate](https-certificate.md#check). |
| `0x80072f0d` or WinHTTP `12045` | The client doesn't trust the issuer of the proxy's HTTPS certificate. If its CA was just published in Active Directory, run `certutil -pulse` on the client so it gets the CA's certificate, and try again. |
| `0x80072f7d` or WinHTTP `12157` | The client and the proxy couldn't agree on a secure connection. One cause is an HTTPS certificate from an ML-DSA CA, which proxy versions before 0.5.4 still serve. See [HTTPS certificate](https-certificate.md#what-it-needs). |
| `WS_E_ENDPOINT_UNREACHABLE 0x803d0010` | The load balancer had no proxy to send the request to. Every proxy is disabled, or one just stopped and the load balancer hadn't noticed yet. See [High availability](high-availability.md). |
| `CERTSRV_E_SUBJECT_UPN_REQUIRED 0x8009480d` | The template puts the account's user principal name (UPN) in the certificate, and the account has none. Give the account a UPN in Active Directory, or change the template. |
| `CERT_E_WRONG_USAGE 0x800b0110` on a renewal | The certificate isn't in its renewal period yet, which is the template's **Renewal period**. |
| `CRYPT_E_NOT_FOUND` | There is no template the caller may enroll for. Check `pkiaas windows template permission list <template>`. A group change applies once the caller has a new Kerberos ticket. |
