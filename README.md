# Patched Zed for Windows

**[⬇ Download the latest release](https://github.com/lucabertani/zed-for-windows/releases/latest)**: extract the whole ZIP to a folder and run `zed.exe`.

Unofficial Windows x64 build of the latest [Zed](https://github.com/zed-industries/zed) stable, with two patches:

- **Long lines:** with `"soft_wrap": "none"`, upstream still wraps at 512 columns. This build raises the limit to 100,000.
- **No auto-updates:** updates are disabled in the source code, so Zed can't replace this build with the official one.

## Usage

1. Download `zed-<version>-windows-x64.zip` from [Releases](https://github.com/lucabertani/zed-for-windows/releases/latest).
2. Extract the **whole** ZIP (keep the DLLs and subfolders next to `zed.exe`).
3. Run `zed.exe`. There's no installer; `bin/zed.exe` is the optional CLI.
4. In the settings, set `"soft_wrap": "none"`.

To update, download the new ZIP and extract it to a new folder. The build is unsigned, so Windows SmartScreen may show a warning.

## How it works

The [workflow](.github/workflows/windows-standalone.yml) runs every day (and manually, with an optional `force` flag):

1. finds the latest Zed stable release and skips the build if it's already published;
2. applies the patches with [`Patch-Zed.ps1`](Patch-Zed.ps1), which fails if the upstream code has changed;
3. compiles with the official Windows release settings ([`Build-Zed.ps1`](Build-Zed.ps1));
4. packages the ZIP ([`Package-Zed.ps1`](Package-Zed.ps1)) and publishes it as the `<version>-patched` release.

Tests (no compilation):

```powershell
pwsh -NoProfile -File ./tests/Test-Patch-Zed.ps1
pwsh -NoProfile -File ./tests/Test-Package-Zed.ps1
```

The old installer-based workflow is archived in [`archive/windows-installer/`](archive/windows-installer/README.md).
