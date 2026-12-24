---
title: "Kerberos Proxy: Install with a Script"
description: Download the proxy, make its key, create it on PKIaaS.io with a one-time token, and install it silently.
---
This page installs the proxy with a script, in four steps. Download the program and its installer, make the proxy's signing key on the proxy server, create the proxy on PKIaaS.io with a registration token for that key, and run the installer with the token. To install by hand instead, see [Install with the installer's pages](installer-pages.md). Back to [Kerberos Enrollment Proxy](../kerberos-enrollment-proxy.md).

Do [Active Directory](active-directory.md) and [HTTPS certificate](https-certificate.md) first. The installer doesn't check the certificate, and without one the proxy installs but clients can't connect.

## Download
The proxy comes as a program, `windows-enrollment-proxy-<version>-x64.exe`, and its installer, `windows-enrollment-proxy-<version>-x64.msi`. The script below downloads both and checks them, so you only need this section to get them by hand.

Open [SHA256SUMS](https://pkiaas.io/cli/windows-enrollment-proxy/SHA256SUMS). It lists only the current version, with one line for each of the two files. Each line has the file's SHA-256 and its name, and the version is the number in the name, for example `0.3.1` in `windows-enrollment-proxy-0.3.1-x64.msi`. Download each file from `https://pkiaas.io/cli/windows-enrollment-proxy/<version>/<file name>`. PKIaaS.io offers only the current version, so an older address stops working when a new version comes out. Then check that `Get-FileHash <file>` gives the same SHA-256 as its line in SHA256SUMS. `pkiaas windows installer show` prints the same addresses and sums, and a PowerShell line that downloads and checks them.

## The script
Run it in an elevated PowerShell on the proxy server, with the pkiaas command line installed and logged in there. Set the values at the top first. For Local System, set `$Account = 'SYSTEM'`. Adding `--keystore tpm` to `key create` keeps the key in the server's TPM.

```powershell
$ErrorActionPreference = 'Stop'

$Server    = 'https://pkiaas.io'        # PKIaaS.io, or your own PKIaaS server
$Name      = 'Head office'              # what the proxy is called on PKIaaS.io
$Ca        = 'Example CA'               # the CA whose Windows enrollment policies take its Kerberos logins
$ProxyName = 'enroll.corp.example'      # the DNS name clients reach the proxy at
$Account   = 'CORP\wepgmsa$'            # the service's account, a gMSA or SYSTEM

# the administrator's own temporary folder, where no one else can write
$work = Join-Path $env:TEMP 'pkiaas-proxy'
New-Item -ItemType Directory -Force -Path $work | Out-Null
Set-Location $work

# 1. the program and its MSI, each checked against the SHA-256 the server lists
$ProgressPreference = 'SilentlyContinue'
$ErrorActionPreference = 'Stop'    # a failed step ends the script with its own error
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
$base = "$Server/cli/windows-enrollment-proxy"
$sums = (Invoke-WebRequest -UseBasicParsing "$base/SHA256SUMS").Content -split "`n" | Where-Object { $_ -match '^[0-9a-f]{64}  windows-enrollment-proxy-' }
function Get-Checked([string]$Suffix) {
    $hash, $file = ($sums | Where-Object { $_.EndsWith($Suffix) } | Select-Object -First 1) -split '  '
    $version = $file -replace '^windows-enrollment-proxy-(.+)-x64\..+$', '$1'
    Invoke-WebRequest -UseBasicParsing "$base/$version/$file" -OutFile $file
    if ((Get-FileHash -Algorithm SHA256 $file).Hash -ne $hash) { Remove-Item $file; throw "$file doesn't match its SHA-256" }
    Join-Path $work $file
}
$exe = Get-Checked '-x64.exe'
$msi = Get-Checked '-x64.msi'

# 2. this server's signing key for the service's account, a machine key that can't be exported
$key = & $exe key create --account $Account --json | ConvertFrom-Json
if ($LASTEXITCODE) { throw 'key create failed' }

# 3. the proxy on PKIaaS.io, and its one-time registration token (60 minutes) in a file only you can read
$token = Join-Path $work 'proxy.token'
pkiaas windows proxy create --name $Name --thumbprint $key.thumbprint --ca $Ca --out $token --server $Server
if ($LASTEXITCODE) { throw 'pkiaas windows proxy create failed' }

# 4. install, which registers with the token, sets the service's account, opens the port and starts the service
$log = Join-Path $work 'install.log'
$p = Start-Process msiexec.exe -Wait -PassThru -ArgumentList @('/i', "`"$msi`"", '/qn', '/norestart', '/l*v', "`"$log`"",
    "TOKENFILE=`"$token`"", "SERVER=$Server", "PROXYNAME=$ProxyName")
Remove-Item $token
if ($p.ExitCode -ne 0) { throw "The installer failed ($($p.ExitCode)): see $log and the Application event log (source windows-enrollment-proxy)" }
& 'C:\Program Files\PKIaaS\windows-enrollment-proxy\windows-enrollment-proxy.exe' registration show

Set-Location $env:TEMP
Remove-Item -Recurse -Force $work
```

`pkiaas windows installer show` also prints the download addresses and SHA-256 sums, and PowerShell lines for step 1 alone.

## When pkiaas runs on another computer
The token is the only thing that moves between the two computers. It is a secret, valid for 60 minutes, that registers only the key with that thumbprint, and only once.

1. On the proxy server, run steps 1 and 2 of the script elevated. `key create` prints the key's thumbprint.
2. Where pkiaas runs, run `pkiaas windows proxy create --name "Head office" --thumbprint <THUMBPRINT> --ca "Example CA" --out proxy.token`.
3. Copy `proxy.token` to the proxy server over a channel only you can read, give `TOKENFILE` its full path, and run step 4. The installer doesn't delete the file, so delete it afterwards.

If the token is lost or expired, make a new one with `pkiaas windows proxy update <proxy> --new-secret --thumbprint <THUMBPRINT> --out proxy.token`.

## Change the service's account
The proxy's key is made for one account with `key create --account`, and the service runs as that account. On a server that already has a key, `key create` shows that key and ignores `--account`. To move the service to another account, for example from Local System to a gMSA:

1. Uninstall with `msiexec /x <msi> /qn` in an elevated PowerShell. This deletes the key and disables the proxy on PKIaaS.io, but the proxy itself stays there.
2. Run `windows-enrollment-proxy.exe key create --account 'CORP\wepgmsa$'` elevated. It makes a new key and prints its thumbprint.
3. Run `pkiaas windows proxy update <proxy> --new-secret --thumbprint <THUMBPRINT> --out proxy.token`.
4. Install again with that `TOKENFILE` (step 4 of the script). Registering enables the proxy again.

The new account needs Read on the HTTPS certificate's key ([HTTPS certificate](https-certificate.md)).

## Installer properties
Set them with `msiexec /i <msi> /qn NAME=value …` in an elevated PowerShell. An upgrade or a second run keeps the values it isn't given, and `default` puts one back to its default. Each run restarts the service.

| Property | Default | Meaning |
|---|---|---|
| `TOKENFILE` | | Full path of the registration token file. Needed for a new silent install, and for a change of `PROXYNAME` or `PORT` |
| `SERVER` | `https://pkiaas.io` | The PKIaaS server |
| `PROXYNAME` | the server's DNS name | The name clients reach the proxy at |
| `PORT` | `443` | Its HTTPS port |
| `CERTNAME` / `CERTTHUMBPRINT` | `PROXYNAME` | Which certificate to serve ([HTTPS certificate](https-certificate.md)) |
| `DIRECTORYSEARCH` | `on` | Lets PKIaaS.io search your Active Directory through the proxy, for the Security tab's search and `pkiaas windows directory list` |
| `CONFIGUREFIREWALL` | `on` | Adds the Windows Firewall rule "PKIaaS Windows enrollment proxy (HTTPS)" for `PORT`. With `off` the firewall is left to you, for example rules set by Group Policy, and a rule an earlier install added is removed |
| `WEBPROXY` | | A web proxy for the outgoing connection to PKIaaS.io, such as `http://proxy.corp.example:8080`. Set it if the server goes out through one, because the installer and the service don't use the server's Windows proxy settings or `HTTPS_PROXY` |

## Check
```powershell
& 'C:\Program Files\PKIaaS\windows-enrollment-proxy\windows-enrollment-proxy.exe' registration show   # Proxy: <ID> (registered …), Last poll: <time>, accepted
Get-Service windows-enrollment-proxy                         # Running
Invoke-WebRequest -UseBasicParsing https://enroll.corp.example/health    # 200 on the proxy server once its first poll is taken, usually within a minute and up to a few after a restart
```
```
pkiaas windows proxy show "Head office"     # Enabled on, Last seen within a minute, its TLS certificate
```

The Application event log (source `windows-enrollment-proxy`) has event 106, which says it was installed and names the service's account, and event 100, which says it started. A failed install writes event 308 with the reason. See [Troubleshooting](troubleshooting.md). Next, [allow Kerberos logins](../kerberos-enrollment-proxy.md#4-allow-kerberos-logins).
