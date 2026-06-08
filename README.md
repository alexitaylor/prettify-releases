# Prettify Releases

Official release builds for **[Prettify](https://prettify.app)**, a fast multi-format data viewer and editor for JSON, YAML, CSV, XML, and Mermaid.

This repository hosts only the **downloadable installers and the auto-update manifest** (`latest.json`). The application source lives in a separate private repository. Every build here is produced by CI, code-signed, and (on macOS) notarized by Apple.

## Download

Grab the newest build from the **[Releases](../../releases/latest)** page and pick your platform:

| Platform | File |
|---|---|
| macOS (Apple Silicon, M1-M4) | `Prettify_<version>_aarch64.dmg` |
| macOS (Intel) | `Prettify_<version>_x64.dmg` |
| Windows | `Prettify_<version>_x64_en-US.msi` (or `Prettify_<version>_x64-setup.exe`) |
| Linux | `Prettify_<version>_amd64.AppImage` (also `.deb` / `.rpm`) |

Not sure which Mac you have? Apple menu → About This Mac. An "Apple M" chip is Apple Silicon; otherwise it's Intel.

### macOS
Open the `.dmg` and drag **Prettify** to Applications. The app is Developer ID-signed and notarized, so it launches with no Gatekeeper warning. Mac users can also install via Homebrew (below).

### Windows
Run the `.msi`. Windows builds are currently unsigned, so SmartScreen may show "Windows protected your PC"; click **More info → Run anyway**.

### Linux
`chmod +x Prettify_<version>_amd64.AppImage` and run it, or install the `.deb` / `.rpm` with your package manager.

## Homebrew (macOS)

```sh
brew install --cask alexitaylor/tap/prettify
```

See the [tap repository](https://github.com/alexitaylor/homebrew-tap).

## Auto-updates

The desktop app checks for updates on launch and installs them in place. The `latest.json` in each release is the manifest it reads, so you do not need to re-download manually after the first install.

## Verifying a download

Each release includes `checksums.txt` with SHA-256 hashes:

```sh
shasum -a 256 -c checksums.txt
```

## Links

- Website: https://prettify.app
- Found a bug or have a request? Use the in-app reporter or the website. Please do not file source issues here.

> Releases are published automatically from CI; this repo holds artifacts only.
