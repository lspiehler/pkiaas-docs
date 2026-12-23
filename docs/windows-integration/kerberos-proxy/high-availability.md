---
title: "Kerberos Proxy: High Availability"
description: Run several Kerberos enrollment proxies behind a load balancer, or as several policy servers, so one proxy down doesn't stop enrollment.
---
One proxy is enough to start. For more, there are two ways, and they can be combined. Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

## A load balancer in front of several proxies (recommended)
Every proxy answers at one name, behind a load balancer that checks each proxy's health.

* **One name** - Install every proxy with the same `PROXYNAME`, such as `enroll.corp.example`, pointing in DNS at the load balancer. PKIaaS.io lists one Kerberos CEP URL for them, with every proxy under it.
* **One gMSA** - Use one gMSA for all of them, allowed on every proxy server with `PrincipalsAllowedToRetrieveManagedPassword`, with the `HTTP/` SPNs of the shared name ([Active Directory](active-directory.md)). Each server makes its own key with `key create --account` and the gMSA, and gets its own token, so each one is its own proxy on PKIaaS.io.
* **A certificate for the shared name** - Every proxy server needs one, with its key readable by the gMSA ([HTTPS certificate](https-certificate.md)).
* **TCP passthrough** - The load balancer must pass TCP through (layer 4) and not end TLS, because Kerberos is bound to the proxy's own TLS channel. Issuances then show the load balancer's address as the client's.
* **Health check** - Check each proxy with HTTPS `GET /health`, expecting `200`. A proxy answers `200` while PKIaaS.io takes its polls and has it enabled. It answers `503` when it is disabled or deleted on PKIaaS.io, when its key is retired, or when PKIaaS.io can't be reached. With HAProxy it looks like this:

```
backend enroll
    mode tcp
    timeout connect 2s
    retries 3
    option redispatch 1
    option httpchk
    http-check send meth GET uri /health
    server proxy01 10.0.0.11:443 check inter 2s check-ssl verify none
    server proxy02 10.0.0.12:443 check inter 2s check-ssl verify none
```

The short connect timeout and `option redispatch 1` send a request to another proxy when one has just stopped, before the health check notices. In a test, a request right after a stop took 3 to 5 seconds. With a 5 second connect timeout and no redispatch it failed after 20 seconds.

Other load balancers work the same way, with an HTTPS monitor on `/health` that expects `200`.

**Change or upgrade proxies one at a time.** A proxy that starts answers `503` until its first poll is taken, which is usually within a minute and sometimes a few. Restarting all of them at once leaves the load balancer with none for that time. Disabling a proxy on PKIaaS.io with `pkiaas windows proxy update <proxy> --enabled off` takes it out of the load balancer within seconds (its event 209), and enabling it brings it back (event 108).

## Several policy servers
Each proxy keeps its own name, and Group Policy lists each Kerberos CEP URL as a policy server with its own priority 1, 2 and so on (see [Group Policy](group-policy.md)). Each policy answer lists every enabled proxy of the CA, so a client whose proxy doesn't answer goes on to the next one. Windows keeps the list from its cached policy for up to the policy's refresh time, which is 8 hours by default. A proxy that is enabled again reaches clients only at their next refresh.

## Check
* `pkiaas windows policy show <policy>` should list one Kerberos CEP URL with every proxy under it when you use a load balancer.
* `pkiaas windows proxy list` should show every proxy enabled and last seen within a minute.
* Stop one proxy's service. Enrollment with `certutil -pulse` on a client should still work through another one.
