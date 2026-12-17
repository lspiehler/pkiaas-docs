---
title: Edit Certificate Authorities
description: Edit a PKIaaS.io certificate authority to customize its certificate practice statement, its certificate policies, and the key type, size, and hash used for service certificates.
---
To edit a certificate authority, log in to PKIaaS.io and navigate to **Certificate Authorities -> Manage CAs** in the navigation pane on the left of the page. Click on a CA and select "Edit CA" from the menu. The CPS (certificate practice statement), the CA's certificate policies and the service certificate settings can be customized here. The service certificate settings manage the key type, key size and hash algorithm used when creating certificates for services like timestamping and OCSP.

## Certificate Policies
The **Certificate Policies** tab lists the CA's certificate policies. Certificates issued using templates that include the CA's certificate policies get these first, followed by the template's own policies. See [Edit Templates](../certificate-templates/edit.md#certificate-policies). If the CA has no policies, certificates only get the policies of their template. The CA's service certificates, like the timestamping certificate, also get the CA's policies. The OCSP certificate does not.

Policies are added the same way as on a template's **Certificate Policies** tab. Each policy has a policy identifier (an OID, for example 2.5.29.32.0), CPS addresses and user notices. New policies start with **Link to the CA's CPS page** checked, which links to the page written on the **CPS** tab. Click **Add CPS address** to add other http or https URLs. Click **Add user notice** to add a message of up to 200 characters. Notices are encoded as UTF-8 unless **Encode as VisibleString (ASCII only)** is selected, and a notice reference can optionally be added.

The CA can have up to 16 policies, and each policy can have up to 4 CPS addresses and 4 user notices. A policy can't be listed by the CA and also by a template that includes the CA's policies. The save is refused if the extension would be larger than 4,096 bytes (4 KiB), either with the CA's policies alone or combined with the policies of a template that includes them. PKIaaS.io also signs test certificates with the policies when the CA is saved. If the test certificates can't be signed or don't contain the policies exactly as configured, the save is refused.
