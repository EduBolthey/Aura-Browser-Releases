<p align="center">
  <img src="https://edubolthey.github.io/Aura-Browser/aura_logo.svg" alt="Aura Browser" width="140" height="140"/>
</p>

<h1 align="center">Aura Browser</h1>

<p align="center">
  <strong>Modern, privacy-hardened Chromium 158 browser built exclusively for Android phones and tablets (including Xiaomi Pad 6 &amp; foldables), with Desktop Chrome Extensions and built-in Aura Link Shield.</strong>
</p>

<p align="center">
  <a href="https://edubolthey.github.io/Aura-Browser/"><img src="https://img.shields.io/badge/Website-Live_Download_Portal-0f766e?style=for-the-badge" alt="Website"/></a>
  <a href="https://github.com/EduBolthey/Aura-Browser-Releases/releases/tag/v2.0.1"><img src="https://img.shields.io/badge/Release-v2.0.1-22c55e?style=for-the-badge&logo=android&logoColor=white" alt="Latest Release"/></a>
  <img src="https://img.shields.io/badge/Chromium-158.0.8127.42-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chromium 158"/>
  <img src="https://img.shields.io/badge/Platform-Android_10%E2%80%9316%2B-111318?style=for-the-badge&logo=android&logoColor=white" alt="Android 10-16+"/>
  <img src="https://img.shields.io/badge/License-BSD%203--Clause-f59e0b?style=for-the-badge" alt="License"/>
</p>

---

<div align="center">

### Direct Android Download Portal (v2.0.1 · Fix Commit `b5a0fbc4`)

Visit the live download portal at **[edubolthey.github.io/Aura-Browser](https://edubolthey.github.io/Aura-Browser/)** or download directly from the public releases repository:

[![Direct Download Universal APK](https://img.shields.io/badge/DIRECT_DOWNLOAD-UNIVERSAL_APK_(PHONES_%26_TABLETS)-0f766e?style=for-the-badge&logo=android&logoColor=white&labelColor=111318)](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.1/AuraBrowser-Universal-v2.0.1.apk)
&nbsp;
[![Direct Download ARM64 APK](https://img.shields.io/badge/DIRECT_DOWNLOAD-ARM64_(XIAOMI_PAD_6_%2F_64--BIT)-1d4ed8?style=for-the-badge&logo=android&logoColor=white&labelColor=111318)](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.1/AuraBrowser-arm64-v2.0.1.apk)

<p>
  <sub>All Android editions run <strong>Chromium 158.0.8127.42</strong> (Android 10–16+, API 29–36, 16KB page aligned) with one locked release key (<code>102c3c98…</code>) so updates install smoothly in place over v2.0.0. If upgrading from an older test/CI build signed with a different key, uninstall that old copy once before installing v2.0.1.</sub>
</p>

</div>

---

## Key Capabilities & Fixes in v2.0.1 (Commit `b5a0fbc4`)

1. **Xiaomi Pad 6 & Tablet 161% Zoom + Width Fix (`b5a0fbc4`)**: Disabled Chromium 158's implicit `AndroidDesktopZoomScaling` (`1.20x` / `1.09x`) in both `libchrome.so` and Java so tabs stay accurately at `100%`, prevented the tablet `>=6.5 GB` heuristic from auto-forcing Desktop Site width (with one-time upgrade cleanup), and added inline **`Save all`** / **`Save`** global zoom default controls inside the Page Zoom slider, omnibox popup, and main menu so custom zoom levels (like `90%`) apply across all sites in one tap.
2. **Modern Chromium 158 Engine (`158.0.8127.42`)**: Upgraded off legacy Chromium 132/137 across **Universal**, **ARM64**, and **ARM32** Android packages so modern sites and extension APIs stop flagging Aura as outdated.
3. **Xiaomi Pad 6 & Tablet Stability**: Enabled `android:largeHeap="true"`, 16KB memory page alignment (`zipalign -P 16`), `ToolbarTablet` / `LocationBarTablet` guards, and Vulkan → GLES3 → GLES2 fallback to stop 2–3 minute tablet crashes.
4. **Built-In `Aura Link Shield` (`classes3.dex`)**: Native Android Share (`ACTION_SEND`) & Text Selection (`PROCESS_TEXT`) sheet plus Launcher Shortcut (**Aura Link Shield**) with live cleaning, one-tap **Copy / Share / Open Clean**, and domain-aware tracker stripping across 40+ parameters (`utm_*`, `fbclid`, `gclid`, `si`, `igsh`, X `s`/`t`, etc.) offline on-device.
5. **Offline-Ready Start Hub (`docs/start.html`)**: Dedicated command search (`!ddg`, `!brave`, `!gh`, `!w`, `!cws`), editable local Speed Dial with JSON export, live browser diagnostics, and Service Worker caching (`docs/sw.js`).
6. **Architecture-Matched DEX & Clean Authorities**: Separate 64-bit (`arm64`) and 32-bit (`arm`) Chromium DEX builds (`Loc2` snapshot index & `LibraryLoader` checks) and clean `com.aurabrowser.android` content provider authorities across `AndroidManifest.xml`, `resources.arsc`, `.pak` packs, smali code, and `libchrome.so`.

---

## Android Download Matrix

| Package | Architecture | Engine | Direct Download | Size | SHA-256 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Universal** *(All Phones & Tablets)* | `arm64-v8a` + `armeabi-v7a` | `158.0.8127.42` | [AuraBrowser-Universal-v2.0.1.apk](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.1/AuraBrowser-Universal-v2.0.1.apk) | `408.82 MB` | `5fd177318e015997228df20324261b9c8628ac6def95409f2461fd016e58faf3` |
| **ARM64** *(Xiaomi Pad 6 / Modern 64-bit)* | `arm64-v8a` | `158.0.8127.42` | [AuraBrowser-arm64-v2.0.1.apk](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.1/AuraBrowser-arm64-v2.0.1.apk) | `299.57 MB` | `6dee44a935a965c4ea67039244493802806eb2b986b490718d045155a68fd90a` |
| **ARM32** *(32-bit Android 10+ Devices)* | `armeabi-v7a` | `158.0.8127.42` | [AuraBrowser-arm-v2.0.1.apk](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.1/AuraBrowser-arm-v2.0.1.apk) | `201.89 MB` | `7a2a034868159b2a1dee567552216f8f26efb458131169f9fa4154115e2685c7` |

---

## Automated Packaging & Verification

```bash
# Package, patch, inject classes3.dex (Aura Link Shield), 16KB-align, and sign all 3 Android APKs
python build_aura_universal.py --clean-dex-cache --no-deploy

# Run deep static audit (zipalign -P 16, apksigner v3, manifest/ARSC/PAK/libchrome leak checks)
python tools/verify_build.py

# Upload signed APKs to public releases repo (EduBolthey/Aura-Browser-Releases)
python tools/upload_releases.py
```

See [LICENSE](https://github.com/EduBolthey/Aura-Browser-Releases/blob/main/LICENSE) (BSD 3-Clause), [NOTICE](https://github.com/EduBolthey/Aura-Browser-Releases/blob/main/NOTICE) (upstream open-source credits), and [filters/Aura-Filter.txt](https://edubolthey.github.io/Aura-Browser/filters/Aura-Privacy-Filter-List-Android.txt).
