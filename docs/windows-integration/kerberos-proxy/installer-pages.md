---
title: "Kerberos Proxy: Install with the Installer's Pages"
description: Create the proxy on PKIaaS.io, open its installer on the proxy server and paste the registration token.
---
The easiest way to install one proxy by hand is to open its installer on the proxy server and paste a token from PKIaaS.io. The installer makes the proxy's signing key for you. To use a script instead, see [Install with a script](install.md). Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

Do [Active Directory](active-directory.md) and [HTTPS certificate](https-certificate.md) first, because the token works for only 15 minutes.

## 1. Create the proxy on PKIaaS.io
1. Log in to PKIaaS.io, choose the CA in the top bar and navigate to **Windows (CEP/CES) -> Proxies**.
2. Click "Create" and enter a name for the proxy, for example its site.
3. Leave **Signing key thumbprint** empty. It is only for scripted installs.
4. Under **Serves**, check any other CAs the proxy should relay for.
5. Click "Create". The registration token is shown once, so keep the window open until you have pasted it.
6. Click "Download the installer" and copy the file to the proxy server. [Download](install.md#download) shows how to check its SHA-256.

The window shows when the token stops working. If you open PKIaaS.io in a browser on the proxy server, you can download the installer and paste the token there.

The token is a secret. Until it is used or expires, anyone who has it can register their own proxy server in place of yours.

## 2. Run the installer
Open the installer on the proxy server, signed in as an administrator of the server, and click "Next" on the first page. Each page checks what you enter when you click "Next", and says what to fix if something is wrong.

### Register this proxy
Paste the token into **Registration token**. Change **PKIaaS server** only if you run your own PKIaaS server. If the proxy server reaches the internet through a web proxy, enter its address in **Web proxy**, for example `http://proxy.corp.example:8080`.

![Register this proxy](../../images/win-proxy-installer-register.png)

### Proxy address
The page names the proxy and the CA the token is for, and when the token expires. Enter the DNS name clients will reach the proxy at, which must be a name on its HTTPS certificate, and its HTTPS port. The server's own name and port 443 are filled in.

![Proxy address](../../images/win-proxy-installer-address.png)

### Service account
Choose **Local System** for one proxy server. For several proxy servers behind one name, choose **Group managed service account** and enter the gMSA with its domain, for example `CORP\wepgmsa$`. If the server already has a signing key, the page shows the account the key was made for and the service runs as that account.

![Service account](../../images/win-proxy-installer-account.png)

### Install
Click "Install" and allow the installer to make changes when Windows asks. The last page shows the address clients reach the proxy at.

![Completed](../../images/win-proxy-installer-completed.png)

## Check
The installer doesn't check the HTTPS certificate, so check that the proxy found it. Run this in PowerShell on the proxy server, with the DNS name you entered on the **Proxy address** page. It should show status code 200 once PKIaaS.io has taken the proxy's first poll, usually within a minute.

```powershell
Invoke-WebRequest -UseBasicParsing https://enroll.corp.example/health
```

Error 503 means the first poll hasn't been taken yet. A connection error usually means the proxy has no HTTPS certificate it can use, and event 300 says why.

On PKIaaS.io, the **Proxies** page should show the proxy as **Enabled**, with its HTTPS certificate and when it was last seen.

Next, [allow Kerberos logins](../kerberos-enrollment-proxy.md#4-allow-kerberos-logins).

## If something goes wrong
* **The token expired or was used** - On the **Proxies** page, click the proxy's name and then "New registration token". Leave the thumbprint empty, click "Make token" and paste the new token.
* **The installer ended prematurely** - What it had installed was undone. The **Application** event log, source `windows-enrollment-proxy`, says why. Fix it and run the installer again. If the installer says the token was used already, make a new one.
* **Clients can't connect** - Look for event 300, which says why the proxy has no HTTPS certificate it can use. See [HTTPS certificate](https-certificate.md) and [Troubleshooting](troubleshooting.md).

## Change settings and upgrade
The other [installer properties](install.md#installer-properties), such as `DIRECTORYSEARCH`, aren't on the pages. Set them after the install with `msiexec` in an administrator window. Opening a newer installer upgrades the proxy and keeps its settings and registration, so it needs no token. To upgrade version 0.4.0 to 0.5.2, start the installer from an administrator window with `msiexec /i <msi>`, or run `windows-enrollment-proxy.exe update` there.
