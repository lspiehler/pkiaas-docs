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
The Certificate Policies extension tells applications which policies a certificate was issued under. Certificates issued using this template get these policies in the following order.

1. **The CA's certificate policies** - included when **Include the CA's certificate policies** is checked. These are configured on the **Certificate Policies** tab of the CA. See [Edit Certificate Authorities](../certificate-authorities/edit.md#certificate-policies).
2. **The template's own policies** - the policies listed under the checkbox. Certificates always get these, even when the CA's policies aren't included.
3. **Windows issuance policies** - the issuance policies chosen in the template's Windows settings. Certificates always get these too. See [Windows Template Settings](../windows-integration/windows-template-settings.md#extensions).

Each policy only appears in a certificate once. If the template has no policies of its own and doesn't include the CA's, certificates are issued without the extension. The **Certificates get** list below the policies shows what a certificate would contain and where each policy comes from. It updates as you make changes.

Click **Add policy** to add a policy to the template.

* **Policy** - Select DV, OV, IV or EV to use a CA/Browser Forum policy identifier, or select **Custom...** to enter your own.
* **Policy identifier** - The OID of the policy, for example 2.23.140.1.2.1.
* **Link to the CA's CPS page** - Adds the URL of the CA's Certificate Practice Statement (CPS) page to the policy. Click **Add CPS address** to add another http or https URL, such as a CPS document hosted somewhere else.
* **Add user notice** - Adds a message of up to 200 characters that applications may display to users. The text is encoded as UTF-8. Click **Encode as VisibleString (ASCII only)** if the software reading the certificate requires VisibleString. Click **Add a notice reference** to add an organization and notice numbers. Most software ignores notice references and RFC 5280 recommends against using them.

Use the arrows to change the order of the policies. Certificates list them in the same order. A template can have up to 16 policies, and each policy can have up to 4 CPS addresses and 4 user notices. If the template includes the CA's policies, it can't also list one of those policies as its own.

The entire extension can't be larger than 4,096 bytes (4 KiB). This includes the CA's policies, the template's policies and the Windows issuance policies. If a change makes it larger, the save is refused and the size is shown. Remove policies or shorten the user notices or CPS addresses to fix it. PKIaaS.io also signs test certificates with the policies when the template is saved. If the test certificates can't be signed or don't contain the policies exactly as configured, the save is refused.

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