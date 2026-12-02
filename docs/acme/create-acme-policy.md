---
title: Create an ACME Policy
description: Create an ACME policy on PKIaaS.io to bind ACME requests to a certificate template, and pre-approve domains to skip HTTP and DNS challenges.
---
An ACME policy associates ACME certificate requests with a specified certificate template and allows a comma-separated list of "pre-approved domains" to be supplied. Pre-approved domains will be automatically authorized and will not be required to do any ACME HTTP or DNS challenges. Wildcard domains are supported to pre-approve an entire root domain and all subdomains.

To create an ACME policy, log in to PKIaaS.io and navigate to **ACME -> Policies**. Click "Create", enter a unique name for the new ACME policy, select which template should be used when signing certificates requested using this policy, optionally enter any pre-approved domains, choose the authorization reuse (below), and click "Create Policy."

## Authorization Reuse
When an ACME account proves it controls a domain with an HTTP or DNS challenge, that proof is reused for a while: the same account's next orders under the same policy get that domain without another challenge. Renewals and reissues then go through without touching DNS or the web server again. The **Authorization Reuse** setting chooses how long:

- **Server default (7 days):** the setting for a new policy.
- **Custom:** a number of hours, up to 2400 (100 days). **0** turns reuse off for the policy, so every order proves every domain again.

Reuse applies only to the account that proved the domain, under the policy it proved it under; another account, even under the same policy, needs its own challenge. A wildcard (`*.example.com`) and the plain name (`example.com`) are proven separately.

Changing the setting applies at once. A shorter time, or 0, stops reuse of proofs older than that for the next order. A longer time applies to proofs made after the change. When you edit a policy, **In effect now** shows the time its orders use, for example "7 days (server default)".

Pre-approved domains are different: they never need a challenge, whichever of the policy's accounts orders them. See [When a Domain Needs a Challenge](overview.md#when-a-domain-needs-a-challenge).

You can also create and manage ACME policies with the `pkiaas` command-line tool: see [ACME Policies in the CLI](../cli/acme-policies.md).

Next, see [Generate EAB Credentials](generate-eab-credentials.md).