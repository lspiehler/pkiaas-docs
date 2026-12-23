---
title: "Kerberos Proxy: How Kerberos Logins Work"
description: How a client's Kerberos login reaches the proxy, what DNS and SPNs it needs, and how to find out why a login fails.
---
Domain computers and users log in to the proxy with Kerberos. This page explains how that works, so you can choose the proxy's name and account and find out why a login fails. Back to [Active Directory](active-directory.md).

## How a login works
1. The client looks up the name in its CEP or CES URL in DNS, for example `enroll.corp.example` in `https://enroll.corp.example/policies/<policy>/cep`.
2. It asks a domain controller for a Kerberos ticket for `HTTP/enroll.corp.example`. The domain controller finds the account that holds that SPN and encrypts the ticket with that account's key.
3. The client connects to the proxy over HTTPS and sends the ticket. The login is bound to the proxy's HTTPS certificate, so it only works with a server that shows that certificate.
4. The proxy reads the ticket with the key of the account the service runs as. It can only read tickets for that account.

So the name clients use, the account that holds `HTTP/<name>` and the account the service runs as must match.

## The name
* **An A record** - The name needs a DNS A record that points at the proxy server, or at the load balancer when several proxies share it.
* **No CNAME** - When the name is a CNAME, Windows asks for a ticket for the name the CNAME points to, not the name in the URL, and the login fails with `0x803d0005`. The proxy's event 201 names the ticket's SPN. Replace the CNAME with an A record.
* **No IP address** - A client that connects by IP address fails on the HTTPS certificate's name with `0x80072f06`, before it logs in.

## The account
* **One proxy server** - Use Local System. It runs as the server's computer account, which holds `HOST/` for the server's own names, and that covers `HTTP/`. For another name, add its `HTTP/` SPNs to the computer account, as [Active Directory](active-directory.md#another-name-for-one-server) shows.
* **Several proxy servers under one name** - Use one gMSA. An SPN can belong to only one account, and a load balancer can send a client to any of the servers, so every server must read the same tickets. The gMSA is the account they share.

A gMSA must also be allowed to read the HTTPS certificate's private key, including the key of each new certificate that wasn't renewed with `certreq`. See [Renewing with a gMSA](https-certificate.md#renewing-with-a-gmsa).

## Find why a login fails
Start with the proxy's event 201, which says why it refused a login. The proxy writes event 201 at most once every 10 minutes for the same kind of refusal from the same client address, so after a failed test, wait 10 minutes or test from another client before you read the log again. When the proxy logs nothing, the client most likely never reached it, or it stopped before it sent a ticket. Proxies older than version 0.5.1 also log nothing when the client's ticket is for another account and the client shows `0x803d0005`.

To see which ticket a computer asked for, run this on the client in an elevated PowerShell. It deletes the computer's tickets, makes it enroll again and lists its new tickets.

```powershell
klist -li 0x3e7 purge
certutil -pulse
klist -li 0x3e7
```

For a user, run `klist purge` in a PowerShell that isn't elevated, enroll again as that user and run `klist`.

The list should include `HTTP/<the name in the URL>`. Then `setspn -Q HTTP/<that name>` shows which account holds it.

| What you see | Why | What to do |
|---|---|---|
| Event 201 "…logged in with NTLM…" | The client used an IP address that the certificate covers, the name isn't the server's own and no account holds `HTTP/<name>`, or the name is outside the client's Local Intranet zone | Use the DNS name in the URL, add the SPN to the service's account, and add the name to the Local Intranet zone |
| `0x803d0005` on the client, and event 201 "…which can't decrypt it (KRB_AP_ERR_MODIFIED)…" or "…The token supplied to the function is invalid" | The client's ticket is for another account than the service's. Either the name is a CNAME, and `klist` shows a ticket for another name than the URL's, or another account holds `HTTP/<name>`, and `setspn -Q HTTP/<name>` lists it. The KRB_AP_ERR_MODIFIED event names the ticket's SPN | Replace a CNAME with an A record. Remove the SPN from the other account with `setspn -D` and add it to the service's account with `setspn -S`, as the event shows. Then purge the client's tickets as below |
| Event 201 "…with error 37 (KRB_AP_ERR_SKEW) twice…" | The clocks of the client and the proxy server differ by more than the domain allows, 5 minutes by default | Fix the time sync of both computers, then try again |
| Event 201 "…the login's channel binding is missing or doesn't match this connection's certificate" | Something between the client and the proxy ends TLS, such as a load balancer or a firewall that inspects TLS, or the client doesn't send a channel binding | Pass TLS through to the proxy unchanged (TCP mode) |
| Event 201 "…is not a user or computer of this proxy's forest…" | The client is in another forest, or is a local account | One proxy serves one forest. Install a proxy in the client's forest |
| Event 212, or event 300, saying the service's account may not read a certificate's key, with a gMSA | The gMSA can't read the new certificate's key | See [Renewing with a gMSA](https-certificate.md#renewing-with-a-gmsa) |

A client keeps its tickets for up to 10 hours. After you change an SPN, purge them before you test again, with `klist -li 0x3e7 purge` for the computer and `klist purge` for a user in that user's own session. After you change a DNS record, also run `ipconfig /flushdns` on the client.
