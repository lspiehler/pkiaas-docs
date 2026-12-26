---
title: ACME Overview
description: Automate certificate issuance and renewal with the PKIaaS.io ACME service, which supports ACME v2, HTTP-01 and DNS-01 challenges, and EAB.
---
The ACME (Automatic Certificate Management Environment) protocol is a standard for automating the process of obtaining, renewing, and managing SSL/TLS certificates. It was developed by the Internet Security Research Group (ISRG), the organization behind Let's Encrypt, and is specified in [RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555). PKIaaS.io supports version 2 of the ACME protocol with HTTP-01 and DNS-01 challenges.

**Note:** PKIaaS.io requires use of an EAB (External Account Binding) to register an ACME account. Because of this requirement, only ACME clients that support EAB will work with the PKIaaS.io ACME service.

iPhones and iPads managed by an MDM such as Intune or Jamf Pro don't need an EAB. They get certificates through [Device Enrollment](device-enrollment.md) instead.

A few steps must be completed before requesting a certificate with an ACME client:

1. [Create an ACME Policy](create-acme-policy.md)
2. [Generate EAB Credentials](generate-eab-credentials.md)
3. [Register an ACME Account](register-acme-account.md)

## When a Domain Needs a Challenge
An ACME client proves it controls each domain in an order with an HTTP-01 or DNS-01 challenge, unless one of these applies, checked in this order:

1. **Pre-approved:** the domain matches one of the policy's [pre-approved domains](create-acme-policy.md). It never needs a challenge.
2. **Proven recently:** the same ACME account proved the domain under the same policy within the policy's [authorization reuse](create-acme-policy.md#authorization-reuse) time (7 days unless the policy sets another). The order reuses that proof, so the client sees the domain as already valid.

Every other domain needs a challenge. This is why a client such as certbot can renew without asking for a DNS record or web server file again.

**The ACME directory URL for all PKIaaS.io ACME requests is [https://acme-v02-api.pkiaas.io/directory](https://acme-v02-api.pkiaas.io/directory)**

Device enrollment uses its own directory URL for each policy, shown when you turn it on.