---
title: "Kerberos Proxy: How Kerberos Logins Work"
description: How a client's Kerberos login reaches the proxy, what DNS and SPNs it needs, and how to find out why a login fails.
---
Domain computers and users log in to the proxy with Kerberos. This page explains how that works, so you can choose the proxy's name and account and find out why a login fails. Back to [Active Directory](active-directory.md).

## How a login works
1. The client looks up the name in its CEP or CES URL in DNS, for example `enroll.corp.example` in `https://enroll.corp.example/policies/<policy>/cep`.
2. It asks a domain controller for a Kerberos ticket for `HTTP/enroll.corp.example`. The domain controller finds the account that holds that SPN and encrypts the ticket with that account's key.
3. The client connects to the proxy over HTTPS and sends the ticket. The ticket is bound to the proxy's HTTPS certificate, so it only works on that connection.
4. The proxy reads the ticket with the key of the account the service runs as. It can only read tickets for that account.

So the name clients use, the account that holds `HTTP/<name>` and the account the service runs as must match.

## The name
* **An A record** - The name needs a DNS A record that points at the proxy server, or at the load balancer when several proxies share it.
* **No CNAME** - When the name is a CNAME, Windows follows it and asks for a ticket for the name it points to. The login then fails with event 201 "…the login failed: AcceptSecurityContext: The token supplied to the function is invalid." Replace the CNAME with an A record.
* **No IP address** - A client that connects by IP address can't ask for a ticket, so Windows logs in with NTLM, which the proxy refuses with event 201.

## The account
* **One proxy server** - Use Local System. It runs as the server's computer account, which holds `HOST/` for the server's own names, and that covers `HTTP/`. For another name, add its `HTTP/` SPNs to the computer account, as [Active Directory](active-directory.md#another-name-for-one-server) shows.
* **Several proxy servers under one name** - Use one gMSA. An SPN can belong to only one account, and a load balancer can send a client to any of the servers, so every server must read the same tickets. The gMSA is the account they share.

A gMSA must also be allowed to read the HTTPS certificate's private key, including the key of each new certificate that isn't a Windows renewal. See [Renewing with a gMSA](https-certificate.md#renewing-with-a-gmsa).

## Find why a login fails
Start with the proxy's event 201, which says why it refused a login. When the proxy logs nothing, the client's ticket was for another account, or the client never reached the proxy.

To see which ticket a computer asked for, run this on the client in an elevated PowerShell. It deletes the computer's tickets, makes it enroll again and lists its new tickets.

```powershell
klist -li 0x3e7 purge
certutil -pulse
klist -li 0x3e7
```

For a user, run `klist purge`, enroll again as that user and run `klist`. The list should include `HTTP/<the name in the URL>`. Then `setspn -Q HTTP/<that name>` shows which account holds it.

| What you see | Why | What to do |
|---|---|---|
| Event 201 "…logged in with NTLM…" | The client used an IP address, or no account holds `HTTP/<name>` | Use the DNS name in the URL, and add the SPN to the service's account |
| Event 201 "…The token supplied to the function is invalid", and `klist` shows a ticket for another name than the URL's | The name is a CNAME | Replace the CNAME with an A record |
| Event 201 "…the login's channel binding is missing or doesn't match this connection's certificate" | Something between the client and the proxy ends TLS, such as a load balancer or a firewall that inspects TLS | Pass TLS through to the proxy unchanged (TCP mode) |
| Event 201 "…is not a user or computer of this proxy's forest…" | The client is in another forest, or is a local account | One proxy serves one forest. Install a proxy in the client's forest |
| Nothing in the proxy's log, and the client shows `WS_E_ENDPOINT_ACCESS_DENIED 0x803d0005` | Another account holds `HTTP/<name>`, so the proxy can't read the ticket | Remove the SPN from that account with `setspn -D` and add it to the service's account with `setspn -S`. Then run `klist purge` on the client |
| Event 212, or event 300, saying the service's account may not read a certificate's key, with a gMSA | The gMSA can't read the new certificate's key | See [Renewing with a gMSA](https-certificate.md#renewing-with-a-gmsa) |

A client keeps its tickets for up to 10 hours, so after you change an SPN or a DNS record, purge its tickets with `klist purge` before you test again.
