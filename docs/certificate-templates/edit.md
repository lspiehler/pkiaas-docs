---
title: Edit Templates
description: Edit a PKIaaS.io certificate template to control key usage, validity, subject attributes, basic constraints, CRL and OCSP extensions, certificate policies, and SCEP.
---
To edit the settings for a certificate template, log in to PKIaaS.io and navigate to **Certificate Templates -> Manage Templates** in the navigation pane on the left of the page. Click on a template and select "Edit Template".

## Options

### General
* **Enabled** - enables/disables the template
* **Allow unsolicited certificate web requests** - enables/disables the "Public Certificate Request" URL for the template
* **Allow the use of a valid certificate to authorize an automatic renewal request** - enables/disables certificate renewal authorization using a previously issued certificate using the renewal options found on the CA's CPS page
    * **Automatically revoke old certificate** - revoke the old certificate used to authorize renewal
    * **Require certificate to be within** - don't allow renewal using a certificate to authorize renewal unless it is within the specified number of days of expiration
    * **Copy subject and SANs from original certificate during renewal** - use the same subject and subject alternative names from the old certificate used to authorize renewal
* **Signing Algorithm** - customize the hash algorithm used to sign certificates
* **Validity Period (Days)** - specify the default length of time the issued certificate will be valid—for manually issued certificates. This option can be overridden at the time of signing when the request is in **X509 Certificates -> Pending Requests**
* **Description** - provide a description for the template

### Subject
To honor the subject attributes requested within the CSR, use the **Supplied by the CSR** option. Otherwise, the subject attributes in the CSR will be overridden by the defaults defined here.

### Key Usage
Select the key usages and extended key usages to be enabled for certificates issued using this template. Custom comma-separated extended key usage OIDs can be entered into the **Custom EKU OIDs** field.

### Basic Constraints
The Basic Constraints extension in an X509 certificate defines whether the certificate is a Certificate Authority (CA) or an end-entity (non-CA) certificate. Set the **Certificate Authority** option to yes if the template will be used to sign subordinate (intermediate) certificate authorities. Path length defines the maximum number of subordinate CAs that can exist below this certificate in the certificate hierarchy.

### CRL / OCSP / AIA
* **Include AIA Extension in Certificate** - The Authority Information Access (AIA) attribute is an optional but commonly included extension in an X.509 certificate. It provides information about how to access important resources or services related to the certificate issuer. Use this option to enable or disable the AIA attribute in certificates issued using this template.
    * **Custom URL** - Allows customization of the URL where the issuing CA’s certificate (or chain) can be downloaded.
* **Include OCSP Extension in Certificate** - Enable or disable the OCSP Responder attribute within the AIA extension in certificates issued using this template.
* **Include CRL Extension in Certificate** - Enable or disable the CRL Distribution Point (CDP) attribute in certificates issued using this template.

### Certificate Policies
The certificate policies extension tells relying parties which policies a certificate was issued under. Certificates from the template get, in this order:

1. **The CA's certificate policies**, when **Include the CA's certificate policies** is checked. They are set on the CA's **Certificate Policies** tab (see [Edit Certificate Authorities](../certificate-authorities/edit.md#certificate-policies)).
2. **The template's own policies**, listed under the box. Certificates get them whether or not the CA's are included.
3. **The policies the template adds**: the issuance policies of its Windows settings (see [Windows Template Settings](../windows-integration/windows-template-settings.md#extensions)), also whether or not the CA's are included.

A certificate names each policy once. A template with no policy at all, its own or the CA's, issues certificates without the extension. Under the list, **Certificates get** shows the policies certificates would get, with where each comes from, and follows your changes as you edit.

Click **Add policy** to add one of the template's own policies:

* **Policy** - DV, OV, IV or EV for the CA/Browser Forum's policy identifiers, or **Custom...** to enter your own.
* **Policy identifier** - the policy's OID, e.g. 2.23.140.1.2.1.
* **Link to the CA's CPS page** - points to the CA's certification practice statement (CPS) page. **Add CPS address** adds another http or https address, such as a CPS document of your own.
* **Add user notice** - a text of up to 200 characters that relying parties may show. It is encoded as UTF-8; **Encode as VisibleString (ASCII only)** is for software that needs that. **Add a notice reference** adds an organization and notice numbers, which most software ignores and RFC 5280 advises against.

The arrows change the order, which certificates keep. A list takes up to 16 policies, each with up to 4 CPS addresses and 4 user notices. A policy that is one of the CA's certificate policies can't also be the template's own while the template includes the CA's.

The whole extension, the CA's policies, the template's and those it adds together, may be at most 4,096 bytes (4 KiB). A save that makes it larger is refused with its size: remove policies, or shorten their user notices or CPS addresses.

**IoT HSM:** IoT HSM agents can't sign two certificate policies that both have user notices yet: a CA whose key is on an IoT HSM refuses to issue such a certificate. Put the user notices on one policy.

### SCEP
Simple Certificate Enrollment Protocol is a protocol designed to simplify the process of managing and issuing digital certificates in a scalable and automated manner. It is commonly used in environments where devices like routers, printers, and mobile devices need to enroll for certificates to enable secure communications. The SCEP URL for the template can be found by navigating to **Certificate Templates -> Manage Templates**, next click on a template, and choose the **Show Template Service URLs** option. A modal will appear revealing the template service URLs including the SCEP URL.

* **Enable SCEP protocol** - Enable or disable SCEP for the template.
* **Enable SCEP Static Passphrase** - Enable or disable a static passphrase for SCEP services on the template. This may be required for SCEP processes that require the same passphrase to be used for multiple SCEP clients.
* **Enable Microsoft Intune/Endpoint Manager Integration** - Enable or disable Microsoft Intune SCEP integration for the template, either connected automatically or with your own app registration. See [Microsoft Intune Integration](../scep/intune-integration.md).
* **Strip Root from GetCACert Requests** - Exclude the root CA from responses to SCEP GetCACert requests, returning only the issuing CA and any intermediates.
* **Enable Microsoft SCEP compatibility** - Enable or disable the Microsoft SCEP (NDES) compatibility. This option enables PKIaaS.io to mimic the /CertSrv/mscep_admin/ URL on Microsoft NDES servers to generate "enrollment challenge passwords" for processes and workflows designed to work with this Microsoft NDES functionality. The URL for this page can be found by navigating to **Certificate Templates -> Manage Templates**, next click on a template, and choose the **SCEP Admin (Microsoft compatibility)** option to navigate to the URL in a new tab.
    * **Enable Microsoft SCEP basic auth** - Enable or disable basic HTTP authentication for the Microsoft SCEP compatibility page. A username and password must be provided if this option is selected.
* **Enable IP ACL** - Enable or disable the IP-based access control list (firewall functionality) for access to SCEP requests, the Microsoft compatibility page (if enabled), or both. Enter a list of IPs allowed to access the resources.

### CT Logs
For templates associated with root CAs or intermediate CAs that chain up to root CAs that require issued certificates to be submitted to certificate transparency logs, enter a comma-separated list of URLs where these certificates should be submitted here. The CT log must support logging for the CA associated with the template. This is something that must be coordinated with the owner of the CT log.