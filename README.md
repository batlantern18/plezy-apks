# Plezy APK Releases

[![Extract Plezy APKs](https://github.com/batlantern18/plezy-apks/actions/workflows/extract.yaml/badge.svg)](https://github.com/batlantern18/plezy-apks/actions/workflows/extract.yaml)

Standalone `.apk` files automatically extracted from both stable and beta releases of [edde746/plezy](https://github.com/edde746/plezy) — ready to install or use with [Obtainium](https://github.com/ImranR98/Obtainium).

## Install via Obtainium

1. Open Obtainium
2. Tap **Add App**
3. Paste this URL:
   ```
   https://github.com/batlantern18/plezy-apks
   ```
4. Set **APK filter regex** to match your device:
   - `arm64-v8a` — most modern phones *(recommended)*
   - `armeabi-v7a` — older 32-bit devices
   - `x86_64` — emulators / ChromeOS
5. Done — Obtainium will auto-update Plezy for you

Beta builds are published too, but they are marked as pre-releases. Enable pre-releases for this app in Obtainium if you want to follow the beta channel; otherwise you stay on the latest stable version.

## Direct Download

Head to the [Releases](https://github.com/batlantern18/plezy-apks/releases/latest) page and grab the APK for your architecture.

| File | Architecture | Devices |
|------|-------------|---------|
| `plezy-android-arm64-v8a.apk` | ARM 64-bit | Most modern phones & tablets |
| `plezy-android-armeabi-v7a.apk` | ARM 32-bit | Older Android devices |
| `plezy-android-x86_64.apk` | x86_64 | Emulators, ChromeOS |

> **Not sure which one?** Almost all modern Android phones use `arm64-v8a`.

Beta versions appear on the [Releases](https://github.com/batlantern18/plezy-apks/releases) page as pre-releases, with the same three APK files per version.

## Why?

Since Plezy v1.13.0, Android builds are packaged as `.tar.gz` archives. This breaks Obtainium auto-updates and makes manual installation inconvenient. This repo automatically extracts the APKs daily and publishes them as proper GitHub releases.

## How it works

A GitHub Action runs daily and on-demand:
1. Finds the latest stable release and the latest beta (pre-release) from [Plezy releases](https://github.com/edde746/plezy/releases)
2. Skips either one if that version is already published here
3. Downloads the Android `.tar.gz` archives for each remaining version
4. Extracts the `.apk` files
5. Creates a release per version with standalone APKs + upstream changelog, marking beta releases as pre-releases

---

### Self-hosting

Want to run this yourself? Fork this repo or copy `.github/workflows/extract.yaml` into a new repo. No configuration needed — it works out of the box with the default `GITHUB_TOKEN`.