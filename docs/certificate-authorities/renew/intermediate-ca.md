---
title: Renew an Intermediate CA
description: Renew a PKIaaS.io intermediate CA by having its CSR signed again, and update the stored chain of an intermediate CA after the root CA above it was renewed.
---
An intermediate CA can't sign its own certificate. The CA that issued it has to sign a new one. Devices trust the root CA above it, so most of them don't need a new certificate when only the intermediate CA is renewed. Devices that use SCEP and check the fingerprint of the CA certificate may need the new one. If the CA has templates with SCEP enabled, they are named before you confirm the renewal.

If the root CA above it was renewed and the intermediate CA itself doesn't expire soon, [update the chain](intermediate-ca.md#update-the-chain) instead.

![The CA certificate of an intermediate CA](../../images/ca-renew-intermediate.png)

## Renew the CA
### 1. Get the CSR
Log in to PKIaaS.io and navigate to **Certificate Authorities -> Manage CAs**. Click on the CA and select "Edit CA" from the menu. Click **Renew** under **CA certificate**. A page with the certificate signing request (CSR) opens, where it can be copied or downloaded.

With the CLI:

```sh
pkiaas ca export --csr --ca "Example Issuing CA" --out ca.csr
```

### 2. Have the CSR signed
The CSR must be signed by the CA that issued the current certificate. The new certificate must expire later than the current one. If the signing CA is on PKIaaS.io, follow [Sign the CSR with a Root CA on PKIaaS.io](../create.md#sign-the-csr-with-a-root-ca-on-pkiaasio) up to the point where the issued certificate is copied.

With the CLI, this signs the CSR using a template named "Intermediate CA" on the root CA:

```sh
pkiaas request create --ca "Example Root CA" --template "Intermediate CA" --csr ca.csr --approve --out signed.pem
```

### 3. Import the new certificate
1. Click **Import the new certificate** on the page with the CSR.
2. Paste the signed certificate and click **Import Certificate**. If PKIaaS.io can't download the certificates above it, a dialog asks for them.
3. Read the effects and click **I have read and understand these effects**. Type the name of the CA and click **Renew**.

With the CLI:

```sh
pkiaas ca import --ca "Example Issuing CA" --cert signed.pem
```

The CA uses the new certificate at once. Servers that send the certificate of the intermediate CA together with their own need the new one before the earlier one expires. The new file can be exported with `pkiaas ca export --chain --ca "Example Issuing CA" --out chain.pem`.

To undo the renewal, click **Use this one again** next to the earlier certificate. See [Renew a Root CA](root-ca.md#go-back-to-the-earlier-certificate).

## Update the chain
Every intermediate CA has its own copy of the certificates above it. Renewing a root CA doesn't change these copies, so update them on each intermediate CA after the root CA has started using its new certificate. The certificate of the intermediate CA stays the same.

1. Click **Update chain** under **CA certificate** on the "Edit CA" page of the intermediate CA. PKIaaS.io downloads the certificates from the addresses in the certificates they issued.
2. Click **Update chain** to confirm. If devices get the chain over SCEP, you have to confirm this and type the name of the CA first.

If a certificate can't be downloaded, paste the new chain into the same dialog and click **Check this chain**. Include every certificate from the CA that issued this one up to the root.

With the CLI:

```sh
pkiaas ca chain update --ca "Example Issuing CA"
```

Add `--chain-file new-root.pem` to use a file instead of downloading the certificates. To be able to go back, save the current chain first with `pkiaas ca export --chain --ca "Example Issuing CA" --out old-chain.pem` and give that file to `--chain-file` later.

If the intermediate CA is used with Intune, read [Intune](intune.md) before you update its chain.
