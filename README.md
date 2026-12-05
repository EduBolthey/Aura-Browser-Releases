<p align="center">
  <img src="https://edubolthey.github.io/Kivaro-Browser/kivaro_logo.svg" alt="Kivaro Browser" width="128" height="128"/>
</p>

<h1 align="center">Kivaro Browser Releases</h1>

<p align="center">
  <strong>Desktop-class Chromium 158 browser for Android phones and tablets, separately calibrated by @EduBolthey — featuring full MV2/MV3 Chrome extensions, pre-bundled uBlock Origin, KivaroGuard privacy controls, encrypted offline backups, and native Link Shield.</strong>
</p>

<p align="center">
  <a href="https://edubolthey.github.io/Kivaro-Browser/"><img src="https://img.shields.io/badge/Website-edubolthey.github.io%2FKivaro--Browser-0369a1?style=for-the-badge" alt="Official Website"/></a>
  <a href="https://github.com/EduBolthey/Kivaro-Browser-Releases/releases/tag/v2.0.1"><img src="https://img.shields.io/badge/Release-v2.0.1-059669?style=for-the-badge&logo=android&logoColor=white" alt="Latest Release"/></a>
  <img src="https://img.shields.io/badge/Chromium-158.0.8127.42-1d4ed8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chromium 158"/>
  <img src="https://img.shields.io/badge/Platform-Android_10%E2%80%9316%2B-111318?style=for-the-badge&logo=android&logoColor=white" alt="Android 10-16+"/>
  <img src="https://img.shields.io/badge/License-BSD%203--Clause-d97706?style=for-the-badge" alt="BSD 3-Clause"/>
</p>

---

## Official Website & Companion Hub

- **Website & Release Selector:** [edubolthey.github.io/Kivaro-Browser](https://edubolthey.github.io/Kivaro-Browser/)
- **Offline Start Hub:** [edubolthey.github.io/Kivaro-Browser/start.html](https://edubolthey.github.io/Kivaro-Browser/start.html)
- **Privacy Policy:** [edubolthey.github.io/Kivaro-Browser/privacy.html](https://edubolthey.github.io/Kivaro-Browser/privacy.html)
- **Built-In Filter List:** [Kivaro-Android-Privacy-Filters.txt](https://edubolthey.github.io/Kivaro-Browser/filters/Kivaro-Android-Privacy-Filters.txt)

---

## Verified Capabilities in v2.0.1

- **Desktop Chrome Extensions (`MV2 + MV3`):** Install add-ons from the Chrome Web Store, sideload local `.crx` packages (with optional one-tap quick-CRX install), or load unpacked extensions via `chrome://extensions` Developer Mode. Includes toolbar pinning and **Keep extensions running** background persistence across apps.
- **Pre-Bundled uBlock Origin (`v1.75.0`) & KivaroFilter:** Ships armed out of the box with full `webRequest` blocking, cosmetic filtering, element zapper, optional AdGuard URL Tracking Protection, 5-hour background uBO update checks, and [KivaroFilter](https://edubolthey.github.io/Kivaro-Browser/filters/Kivaro-Android-Privacy-Filters.txt) annoyance/beacon blocking.
- **KivaroGuard Privacy Controls:** Blank-canvas anti-fingerprinting (with per-site allowlist), WebRTC local UDP port restriction, HTTPS-Only mode, third-party cookie control, and an optional V8 hardening toggle.
- **Encrypted Local Backups & P2P Wi-Fi Direct Transfer:** Create passphrase-encrypted `Full` backups (settings, bookmarks, extensions, open tabs, history & sessions) or `Setup` backups stored strictly on-device, or transfer directly between devices over offline Wi-Fi Direct with zero cloud sync.
- **Clear on Exit & Biometric Incognito Lock:** Selectively wipe browsing history, cookies, cache, form data, site settings, or open tabs on exit/leave, lock Incognito tabs with fingerprint or face unlock, and block Incognito screenshots.
- **Ergonomic UI, AMOLED & Fullscreen Video Player:** Long-press the address bar to move it top/bottom, enable single-row minimal mode, pure `#000000` AMOLED dark mode, natural `Flick` scrolling, double-tap ±10s / brightness-volume swipe fullscreen video controls, Picture-in-Picture, and **Background Media Playback**.
- **Separate Tablet Calibration (`@EduBolthey`):** Disables Chromium 158's implicit `AndroidDesktopZoomScaling` (`120%–161%`) in both native and Java layers, prevents `>=6.5 GB` RAM tablets from auto-forcing Desktop Site width, and adds one-tap **`Save all`** / **`Save`** global zoom defaults.
- **Self-Hosted Translate, Custom UA & UnifiedPush:** Optional **LibreTranslate** server support (off by default), custom User-Agent + Client Hints with phone-width fitting, external download manager handoff, and **UnifiedPush**.
- **Native `Kivaro Link Shield` (`classes3.dex`):** Offline Android Share (`ACTION_SEND`), Text Selection (`PROCESS_TEXT`), and Launcher Shortcut sanitizer that unwraps 4-hop redirects / `intent://` links and strips 40+ tracking parameters (`utm_*`, `fbclid`, `gclid`, `si`, `igsh`, X `s`/`t`, etc.).
- **Platform Readiness:** Chromium `158.0.8127.42`, `android:largeHeap="true"`, 16KB memory page alignment (`zipalign -P 16`), Vulkan → GLES3 → GLES2 GPU fallback, and locked `com.kivarobrowser.android` signing (`102c3c98…`).

---

## Android Download Matrix (`v2.0.1`)

All APK builds are 16KB page aligned and signed with Kivaro's locked v1/v2/v3 release key (`102c3c98…`) so updates upgrade smoothly in place over prior key-matched releases. If upgrading from an older build signed with a different key or package ID, export a local backup and uninstall the older copy once before installing `v2.0.1`.

| Package | Architecture | Engine | Download | Size | SHA-256 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **ARM64** *(Tablets & Modern 64-bit Phones)* | `arm64-v8a` | `158.0.8127.42` | [KivaroBrowser-arm64-v2.0.1.apk](https://github.com/EduBolthey/Kivaro-Browser-Releases/releases/download/v2.0.1/KivaroBrowser-arm64-v2.0.1.apk) | `299.61 MB` | `143a5a01e60dc92d633e531f706da72ed130babdf343dc0bcad3f9d31db3ae04` |
| **Universal** *(All 32/64-bit Devices)* | `arm64-v8a` + `armeabi-v7a` | `158.0.8127.42` | [KivaroBrowser-Universal-v2.0.1.apk](https://github.com/EduBolthey/Kivaro-Browser-Releases/releases/download/v2.0.1/KivaroBrowser-Universal-v2.0.1.apk) | `408.87 MB` | `1fd2b28b4661b1fb2d7325e8a0de6a318c1c731f36b0ad6c878a58a605503ed7` |
| **ARM32** *(32-bit Android 10+ Devices)* | `armeabi-v7a` | `158.0.8127.42` | [KivaroBrowser-arm-v2.0.1.apk](https://github.com/EduBolthey/Kivaro-Browser-Releases/releases/download/v2.0.1/KivaroBrowser-arm-v2.0.1.apk) | `201.91 MB` | `780026268538012229dc6084c326cd30bb47f33ced42fae59f3de63685e29408` |

---

See [LICENSE](LICENSE) (BSD 3-Clause), [NOTICE](NOTICE) (upstream open-source credits), and [Privacy Policy](https://edubolthey.github.io/Kivaro-Browser/privacy.html).
