---
title: Edit Certificate Authorities
description: Edit a PKIaaS.io certificate authority to customize its certificate practice statement, its certificate policies, and the key type, size, and hash used for service certificates.
---
To edit a certificate authority, log in to PKIaaS.io and navigate to **Certificate Authorities -> Manage CAs** in the navigation pane on the left of the page. Click on a CA and select "Edit CA" from the menu. The CPS (certificate practice statement), the CA's certificate policies and the service certificate settings can be customized here. The service certificate settings manage the key type, key size and hash algorithm used when creating certificates for services like timestamping and OCSP.

## Certificate Policies
The **Certificate Policies** tab lists the CA's certificate policies. Certificates from templates that include the CA's certificate policies get them, in this order, followed by the template's own (see [Edit Templates](../certificate-templates/edit.md#certificate-policies)). With no policies, certificates get only their templates' own. The CA's service certificates other than its OCSP certificate also carry the CA's policies.

Each policy has a policy identifier (an OID, e.g. 2.5.29.32.0), CPS pointers and user notices, added as on a template's **Certificate Policies** tab. A new policy starts with **Link to the CA's CPS page** checked, which points to the page the **CPS** tab writes; **Add CPS address** adds other http or https addresses. **Add user notice** adds a text of up to 200 characters, encoded as UTF-8 or, with **Encode as VisibleString (ASCII only)**, as VisibleString, with an optional notice reference.

A list takes up to 16 policies, each with up to 4 CPS addresses and 4 user notices. A policy can't be one of the CA's and also the own policy of a template that includes the CA's. A save is refused if the list alone, or with the policies of a template that includes it, would make a certificate policies extension larger than 4,096 bytes (4 KiB), or if test certificates signed with the list fail or don't carry it exactly.