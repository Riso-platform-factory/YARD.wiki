# Bundle for Windows

This guide shows how to package a YARD application for Windows with `cargo xtask bundle windows`. You get an installer made by Inno Setup and a portable zip. The installer installs for the current user, adds a Start-menu shortcut, registers the app's URL scheme, and uninstalls cleanly.

`cargo xtask` is in `dev/`: it runs from the repository with the default `dev` feature.

## Prerequisites

- Windows, with the tools in [[Prerequisites]]. On any other system the command refuses at once.
- Inno Setup 6.3 or later. `ISCC.exe` is found on `PATH`, or in `%ProgramFiles(x86)%\Inno Setup 6`. Without it the command refuses before building. GitHub's `windows-latest` runner has it.
- A valid `product.toml` with a square PNG `icon` ([[Product Config|Product-Config]]).

## Steps

1. Build the installer and the zip of the workspace's default member (your application after `cargo xtask new-app`):

   ```powershell
   cargo xtask bundle windows --out dist
   ```

   Pass `--package <name>` to choose another application (`--package yard` for the sample), and `--config <file>` to use another `product.toml`.

   It runs the stages check, builds the release binary, makes the icon, writes the Inno Setup script and compiles it, then makes the zip. For each output it prints `sha256 <hex>` and then the path.

2. What comes out, with `<Name>` the product name as written, spaces kept:

   ```text
   dist\<Name>-<version>-<arch>-setup.exe        the installer
   dist\<Name>-<version>-windows-<arch>.zip      <Name>\<Name>.exe, to run without installing
   ```

   The installer and the `.exe` carry the product name, version and icon. With signing configured, they are signed too ([Signing](#signing)).

3. Install it. Double-click the installer, or install silently:

   ```powershell
   & "dist\<Name>-<version>-x86_64-setup.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
   ```

   No administrator rights are needed. It installs:

   | What | Where |
   |---|---|
   | The app | `%LOCALAPPDATA%\Programs\<Name>\<Name>.exe` |
   | The shortcut | Start menu, `<Name>`. Its AppUserModelID is the identifier, so the taskbar groups the app's windows under it |
   | The URL scheme | `HKCU\Software\Classes\<url_scheme>`: `URL:<Name>`, `URL Protocol`, `DefaultIcon`, and `shell\open\command` = `"<path>\<Name>.exe" "%1"` |
   | The uninstall entry | `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\<identifier>_is1`, shown in **Settings › Apps** |

   If the app is running, the installer stops and asks you to close it. A silent install exits with code 1 instead.

4. Check that a URL reaches the app. Turn on its trace first, with the product's variable (`Lab Notes Pro` → `LAB_NOTES_PRO_LIFECYCLE`):

   ```powershell
   $env:<NAME>_LIFECYCLE = 'info,yard_shell=debug'
   Start-Process '<url_scheme>://<extension>/path'
   Get-Content "$env:LOCALAPPDATA\<Name>\logs\lifecycle.jsonl" | Select-String 'url-open|instance-request'
   ```

   When no instance runs, the URL starts the app, and `url-open{scheme=<url_scheme>}` appears once the extensions are loaded. When it already runs, the new start hands the URL to it and exits; the running instance logs `instance-request`, then `url-open`. Either way one copy of the app runs. See [[Deep links|Deep-Links]].

5. Uninstall from **Settings › Apps**, or silently:

   ```powershell
   $u = Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\<identifier>_is1'
   & $u.UninstallString.Trim('"') /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
   ```

   It removes the app's folder, the shortcut, the uninstall entry, and the values it wrote under the scheme key. Other programs' values under that key stay. Your settings and data in `%APPDATA%\<Name>` and `%LOCALAPPDATA%\<Name>` stay too.

## Signing

With `[release.windows.signing]` in the config (`timestamp_url`, default `http://timestamp.digicert.com`), the app's `.exe`, the installer and the uninstaller are signed with Authenticode, with a timestamp.

Set two variables, both required and not empty:

- `WINDOWS_CERTIFICATE`: the code-signing certificate's `.pfx`, base64. It must hold exactly one certificate with a private key and the code-signing usage.
- `WINDOWS_CERTIFICATE_PASSWORD`: its password.

It also needs `signtool.exe` from the Windows SDK, on `PATH` or in `%ProgramFiles(x86)%\Windows Kits\10\bin\<version>\x64`, and a `TEMP` folder on NTFS. No certificate store is used: during the run the `.pfx` sits in a private `%TEMP%\xtask-signing-*` folder, removed before the outputs are published.

The password is passed on signtool's command line, and in the environment of the PowerShell that reads the `.pfx` and of Inno Setup's compiler; xtask never writes it to a log or an error. Other processes of the same account can read it there, and so can Windows' process-creation auditing, when it records command lines. Sign on a machine or CI runner you control.

Every signature must be `Valid`. A self-signed certificate is valid only on a machine that trusts it, so to try signing with a test certificate, trust it before bundling and remove it afterwards (PowerShell as administrator):

```powershell
$c = New-SelfSignedCertificate -Type CodeSigningCert -Subject 'CN=Test Signing' -CertStoreLocation Cert:\CurrentUser\My
Export-PfxCertificate -Cert $c -FilePath test.pfx -Password (Read-Host -AsSecureString 'pfx password')
Export-Certificate -Cert $c -FilePath test.cer
Remove-Item "Cert:\CurrentUser\My\$($c.Thumbprint)" -DeleteKey
Import-Certificate -FilePath test.cer -CertStoreLocation Cert:\LocalMachine\Root
Import-Certificate -FilePath test.cer -CertStoreLocation Cert:\LocalMachine\TrustedPublisher
$env:WINDOWS_CERTIFICATE = [Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\test.pfx"))
$env:WINDOWS_CERTIFICATE_PASSWORD = '<the password>'
# afterwards
Remove-Item "Cert:\LocalMachine\Root\$($c.Thumbprint)", "Cert:\LocalMachine\TrustedPublisher\$($c.Thumbprint)"
```

Check a signature:

```powershell
Get-AuthenticodeSignature '<file>' | Format-List Status, SignatureType, SignerCertificate, TimeStamperCertificate
```

You should see `Status` `Valid`, `SignatureType` `Authenticode`, your certificate as signer, and a timestamper. A file changed after signing shows `HashMismatch`.

## MSIX

For the Microsoft Store or sideloading, add the package identity to `product.toml` ([[Product Config|Product-Config]]) and build an MSIX on Windows with the Windows SDK installed:

```powershell
cargo xtask bundle windows --format msix --msix-profile store --arch x64      # unsigned, for Partner Center
cargo xtask bundle windows --format msix --msix-profile sideload --arch x64   # signed with WINDOWS_CERTIFICATE
```

You get `dist\<Name>-<version>-x64.msix` and its `sha256`. For `sideload`, the certificate's subject must equal `publisher`. `--manifest-only` writes only `AppxManifest.xml` and the logos, on any system, so you can check them without building.

Installed from the package, the app runs without YARD's updater: the Store or your organisation updates it. It takes its AppUserModelID from the package, and launch at login reports not supported. Its settings and data go where Windows redirects packaged apps. `Remove-AppxPackage` removes it with its URL scheme and file types.

Not covered: Store submission, production certificates, enterprise provisioning, `.appinstaller` files, and ARM64. `examples/windows_msix_fixture/` in the repository walks through install and removal.

## Review bundles

`--dev` builds a review bundle with a product other than production (its own name, identifier and scheme). Its shortcut and URL command run `"<Name>.exe" dev`. `--env` is refused on Windows, because a shortcut and a URL command cannot set environment values.

## Limits

- The app takes the URL scheme named in its config. If another app had registered the same scheme, it is replaced.
- Some names are refused before building, because Windows or Inno Setup cannot take them:
  - a name or version with `{` or `}`;
  - a name starting with `@` or `-`;
  - a reserved device name such as `CON`, `NUL` or `COM1`, with or without an extension;
  - a file name over 255 characters.
- Without `[release.windows.signing]`, the installer is not signed, and SmartScreen may warn about it.
