---
title: Renew a CA Used for Windows Enrollment
description: Renew a PKIaaS.io CA that Windows computers enroll with over CEP and CES, and install the new root certificate first so that enrollment and renewal keep working.
---
This page is for computers that request or renew certificates with a [Windows enrollment policy](../../windows-integration/overview.md) (CEP/CES).

The enrollment policy that Windows downloads contains the CA certificate in use. Windows only enrolls if it trusts exactly that certificate. The earlier root certificate is not enough, even though the name and the key are the same.

## Renew a root CA
1. Create the new certificate for later, as described in [Renew a Root CA](root-ca.md#1-create-the-new-certificate). Computers can still enroll and renew.
2. Download the new certificate and install it on every computer in the Trusted Root Certification Authorities. Keep the current one installed. In a command prompt running as administrator, using the name of the downloaded file:

    ```
    certutil -addstore Root new-root.crt
    ```

3. Click **Start using it** in PKIaaS.io, or run `pkiaas ca certificate use <SERIAL> --ca "Example Root CA"`.

Computers that have both root certificates can enroll and renew before the change, after it, and also if you go back to the earlier certificate.

## Renew an intermediate CA
Nothing has to be installed on the computers when an intermediate CA is renewed and the root CA above it stays the same.

## If the new root certificate is missing
Requesting or renewing a certificate fails with `0x800b0109 (CERT_E_UNTRUSTEDROOT)`. When a new certificate is requested, the message also says that a valid certification authority configured to issue certificates based on the template cannot be located. Windows stops before it sends the request, so the CA's log doesn't show the error.

Windows keeps a copy of the enrollment policy for some hours, so the error may only appear later. Install the new root certificate on the computer, or [go back to the earlier certificate](root-ca.md#go-back-to-the-earlier-certificate).
