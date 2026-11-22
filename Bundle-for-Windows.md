# Bundle for Windows

This guide shows how to package a YARD application for Windows with `cargo xtask bundle windows`. You get an installer made by Inno Setup and a portable zip. The installer installs for the current user, adds a Start-menu shortcut, registers the app's URL scheme, and uninstalls cleanly.

`cargo xtask` is in `dev/`: it runs from the repository with the default `dev` feature.

## Prerequisites

- Windows, with the tools in [[Prerequisites]]. On any other system the command refuses at once.
- Inno Setup 6.3 or later. `ISCC.exe` is found on `PATH`, or in `%ProgramFiles(x86)%\Inno Setup 6`. Without it the command refuses before building. GitHub's `windows-latest` runner has it.
- A valid `product.toml` with a square PNG `icon` ([[Product Config|Product-Config]]).

## Steps

1. Build the installer and the zip from a config:

   ```powershell
   cargo xtask bundle windows --config app/yard/product.toml --out dist
   ```

   It runs the stages check, builds the release binary, makes the icon, writes the Inno Setup script and compiles it, then makes the zip. For each output it prints `sha256 <hex>` and then the path.

2. What comes out, with `<Name>` the product name as written, spaces kept:

   ```text
   dist\<Name>-<version>-<arch>-setup.exe        the installer
   dist\<Name>-<version>-windows-<arch>.zip      <Name>\<Name>.exe, to run without installing
   ```

   The installer and the `.exe` carry the product name, version and icon. They are not signed yet.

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

## Review bundles

`--dev` builds a review bundle with a product other than production (its own name, identifier and scheme). Its shortcut and URL command run `"<Name>.exe" dev`. `--env` is refused on Windows, because a shortcut and a URL command cannot set environment values.

## Limits

- The app takes the URL scheme named in its config. If another app had registered the same scheme, it is replaced.
- Some names are refused before building, because Windows or Inno Setup cannot take them:
  - a name or version with `{` or `}`;
  - a name starting with `@` or `-`;
  - a reserved device name such as `CON`, `NUL` or `COM1`, with or without an extension;
  - a file name over 255 characters.
- `[release.windows.signing]` is not used yet. The command warns "not signed: Windows signing comes with part 5e" and makes an unsigned installer, which SmartScreen may warn about.
