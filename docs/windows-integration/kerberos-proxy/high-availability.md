---
title: "Kerberos Proxy: High Availability"
description: Run several Kerberos enrollment proxies behind a load balancer, or as several policy servers, so one proxy down doesn't stop enrollment.
---
One proxy is enough to start. For more, there are two ways, which can be combined. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## A load balancer in front of several proxies (recommended)
Every proxy answers at one name, behind a load balancer that checks each proxy's health.

* **One name**: install every proxy with the same `PROXYNAME`, such as `enroll.corp.example`, pointing in DNS at the load balancer. PKIaaS.io lists one Kerberos CEP URL for them, with every proxy under it.
* **One gMSA** for all of them, allowed on every proxy server (`PrincipalsAllowedToRetrieveManagedPassword`), with the `HTTP/` SPNs of the shared name ([Active Directory](active-directory.md)). Each server makes its own key (`key create --account` the gMSA) and gets its own token: each is its own proxy on PKIaaS.io.
* **A certificate for the shared name** on every proxy server, its key readable by the gMSA ([HTTPS certificate](https-certificate.md)).
* **TCP passthrough** (layer 4): the load balancer must not end TLS, because Kerberos is bound to the proxy's own TLS channel. Issuances then show the load balancer's address as the client's.
* **Health check**: HTTPS `GET /health` on each proxy, expecting `200`. A proxy answers `200` while PKIaaS.io takes its polls and has it enabled, and `503` when it is disabled or deleted on PKIaaS.io, its key is retired, or PKIaaS.io can't be reached. With HAProxy:

```
backend enroll
    mode tcp
    option httpchk
    http-check send meth GET uri /health
    server proxy01 10.0.0.11:443 check check-ssl verify none
    server proxy02 10.0.0.12:443 check check-ssl verify none
```

Other load balancers work the same way: an HTTPS monitor on `/health` that expects `200`.

**Change or upgrade proxies one at a time.** A proxy that starts answers `503` until its first poll is taken, usually within a minute and sometimes a few, so restarting all of them at once leaves the load balancer none for that time. Disabling a proxy on PKIaaS.io (`pkiaas windows proxy update <proxy> --enabled off`) takes it out of the load balancer within seconds (its event 209); enabling it brings it back (event 108).

## Several policy servers
Each proxy keeps its own name, and Group Policy lists each Kerberos CEP URL as a policy server with its own priority (1, 2, …; see [Group Policy](group-policy.md)). Each policy answer lists every enabled proxy of the CA, so a client whose proxy doesn't answer goes on to the next one. Windows keeps the list from its cached policy, for up to the policy's refresh time (8 hours by default): a proxy enabled again reaches clients only at their next refresh.

## Check
* `pkiaas windows policy show <policy>`: with a load balancer, one Kerberos CEP URL with every proxy under it.
* `pkiaas windows proxy list`: every proxy enabled, last seen within a minute.
* Stop one proxy's service: enrollment (`certutil -pulse` on a client) still works, through another one.
