# Aurono Start: release artifacts
This repository hosts release artifacts for [Aurono Start](https://auronolabs.com): built tarballs and checksums, published with each beta release. There is no source code here.

> **Aurono Start is in public beta.** Anyone can install it. The [getting started guide](https://support.auronolabs.com) walks you through installation and your first strategy.

## What's in a release
Each release page attaches one bundle per platform, each with its checksum:

| File | Purpose |
|---|---|
| `aurono-start-X.Y.Z-linux-aarch64.tar.gz` | The release bundle for a device running 64-bit ARM Linux (pre-built frontend, Python source, bundled Python runtime, install script). |
| `aurono-start-X.Y.Z-darwin-arm64.tar.gz` | The same bundle for a Mac with Apple silicon. |
| `aurono-start-X.Y.Z-<platform>.tar.gz.sha256` | SHA-256 checksum of the bundle. Verify before installing with `sha256sum -c` (Linux) or `shasum -a 256 -c` (macOS). |

> **About the "Source code" assets.**
Every GitHub release auto-generates "Source code (zip)" and "Source code (tar.gz)" download buttons. On this repository they only contain this README: they're a GitHub UI artifact, not the actual download. Use `aurono-start-*.tar.gz` for installs.

## Where the source code lives
The trust layer of Aurono Start (strategy evaluation, decisions, ledger, events: the components that decide and execute trades) is open source under AGPL-3.0 at [Aurono-Labs/aurono-start-core](https://github.com/Aurono-Labs/aurono-start-core). The rest of the product, including the interface and the exchange connections, is proprietary.

## Updating an existing install
Aurono Start checks for new releases automatically and shows a banner with a copy-paste install command when one is available. Aurono itself never downloads or runs the installer: you stay in control.
