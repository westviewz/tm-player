<p align="center">
  <img src="art/player.svg" width="88" alt="TMPlayer logo" />
</p>

<h1 align="center">TMPlayer (Windows & Android)</h1>

<p align="center">
  Stream and watch videos from your own Telegram chats on Windows and Android (phones, tablets, Android TV, Fire TV) while they are still downloading.
</p>

<p align="center">
  <sub>Unofficial Telegram media player based on <a href="https://github.com/dracu-lah/TMPlayer">dracu-lah/TMPlayer</a>, stripped down to Windows and Android targets only.</sub>
</p>

---

## Overview

TMPlayer connects directly to Telegram through TDLib using your own Telegram account. Pick a chat or channel and browse only its playable videos (including `.mkv` and other video files sent as documents), with no text messages, no backend server, and no external proxy.

- **Offset-based streaming & seeking:** Playback begins while the file is still downloading, and seeking re-aims TDLib to the target byte offset instead of waiting for earlier parts of the file.
- **Wide format support:**
  - **Windows (`:desktop`):** Compose Desktop powered by `libmpv` (`mediamp`), supporting MKV, MP4, AVI, TS, embedded/image subtitles (ASS, PGS, VobSub), and software/hardware decoding.
  - **Android & Android TV (`:app`):** Single universal APK for phones and TVs (Android 6.0+), using Media3 ExoPlayer with NextLib FFmpeg audio/video fallback and D-pad remote controls.
- **Local library tools:** Resume positions, Watch later, episode grouping, downloads queue, Google Cast / DLNA casting (phone & desktop), and local cache management.

## Platforms Included

This repository includes only:
- **Windows 10 / 11 (x64)** (`:desktop`, MSI installer & runnable desktop app)
- **Android 6.0+ (phones, Android TV, Fire TV)** (`:app`, universal APK)
- Shared modules `:core` and `:ui`

Removed from upstream: iOS/iPadOS, macOS, Linux, Web app (`webapp/`), website (`site/`), Cloudflare Workers, and AltStore metadata.

## Download & Release

Prebuilt installers and APKs are published on the [GitHub Releases](https://github.com/westviewz/tm-player/releases) page:

- **Windows:** `TMPlayer-<version>-windows-x64.msi`
- **Android / Android TV:** `TMPlayer-<version>-universal.apk`

### Cutting a Release via GitHub Actions

1. In **Settings -> Secrets and variables -> Actions**, set your Telegram API credentials from [my.telegram.org](https://my.telegram.org):
   - `TG_API_ID`
   - `TG_API_HASH`
   - *(Optional for Android signing)* `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` (if omitted, the workflow signs the release APK with a generated release key)
2. Push a version tag (`vX.Y.Z`, for example `v1.29.0`) or run the **Release** workflow manually from the Actions tab.

## Building from Source

### Prerequisites

- **JDK 21**
- **Android SDK** (platform `37` and build-tools `36`, configured via `ANDROID_HOME` or `sdk.dir` in `local.properties`)
- Your own Telegram API credentials from [my.telegram.org](https://my.telegram.org) in `local.properties`:

```properties
sdk.dir=C:\\Users\\<you>\\AppData\\Local\\Android\\Sdk
TG_API_ID=1234567
TG_API_HASH=your_api_hash
```

### Commands (Windows PowerShell)

```powershell
# Run the Windows desktop app
.\gradlew.bat :desktop:run

# Run desktop tests
.\gradlew.bat :desktop:test

# Package Windows MSI installer (requires WiX Toolset on PATH)
.\gradlew.bat :desktop:packageReleaseMsi

# Build Android debug APK
.\gradlew.bat :app:assembleDebug

# Run shared UI tests
.\gradlew.bat :ui:jvmTest
```

## Legal & License

Unofficial client. Not affiliated with, endorsed by, or connected to Telegram FZ-LLC. Uses the official Telegram API via TDLib with your own account.

Licensed under [GNU GPL-3.0-or-later](LICENSE), with an [additional permission for OpenSSL](LICENSE-OPENSSL-EXCEPTION.md). Upstream credits and third-party notices are preserved in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
