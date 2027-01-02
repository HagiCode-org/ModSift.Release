# ModSift.Release

[简体中文](./README_cn.md)

Public download mirror for ModSift releases. ModSift is a desktop tool that shows what code a PC game mod contains before you enable it. It reports factual rule matches (the API called and where it is called). A rule match does not mean that a mod is malicious. It reads Steam Workshop mods of Escape from Duckov and Probably Stolen (深空当铺).

**[Releases](https://github.com/HagiCode-org/ModSift.Release/releases)** · **[Documentation](https://github.com/HagiCode-org/ModSift.Docs)**

## Download

Get the newest build from the [Releases](https://github.com/HagiCode-org/ModSift.Release/releases) page. Each release carries:

- `ModSift-linux-x64-<version>.zip` and `ModSift-<version>-linux-x64.tar.gz`, plus an `.AppImage`: Linux x64
- `ModSift-win32-x64-<version>.zip`, a `Setup` installer `.exe`, and a portable `.exe`: Windows x64
- `ModSift-<version>-arm64.dmg` (Apple silicon) and `ModSift-<version>-x64.dmg` (Intel): macOS
- `ModSift-win-x64-<version>-unsigned.msix`: the unsigned Microsoft Store package (the Store signs it)

Unzip a zip archive and run the app, or run the installer or the portable `.exe`. ModSift reads Steam Workshop content on your own machine and scans it offline.

The macOS build is not signed or notarized, so macOS blocks it the first time. Open "System Settings → Privacy & Security" and click "Open Anyway", or run `xattr -dr com.apple.quarantine /Applications/ModSift.app`.

## About this repository

- This repository holds downloads only. The application code is developed elsewhere and is not published here.
- Release assets are copied here from the build of the same version tag, so the version on this page matches the build.
- ModSift is proprietary software, all rights reserved. You may download and run the published builds; see [LICENSE](./LICENSE).

## Links

- Documentation: <https://github.com/HagiCode-org/ModSift.Docs>
- Hagicode: <https://hagicode.com>
