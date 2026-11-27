# Aura Browser — Official Android Releases

Official signed Android APK releases for **Aura Browser** (Chromium `158.0.8127.42`, Android 10–16+ phones and tablets).

- **Website & Download Portal:** [edubolthey.github.io/Aura-Browser](https://edubolthey.github.io/Aura-Browser/)
- **Privacy Policy:** [edubolthey.github.io/Aura-Browser/privacy.html](https://edubolthey.github.io/Aura-Browser/privacy.html)
- **Built-in Filter List:** [Aura-Privacy-Filter-List-Android.txt](https://edubolthey.github.io/Aura-Browser/filters/Aura-Privacy-Filter-List-Android.txt)

## Download Matrix (v2.0.0)

| Package | Architecture | Engine | Direct Download | Size | SHA-256 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **ARM64** *(Xiaomi Pad 6 / Modern 64-bit)* | `arm64-v8a` | `158.0.8127.42` | [AuraBrowser-arm64-v2.0.0.apk](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.0/AuraBrowser-arm64-v2.0.0.apk) | `299.56 MB` | `24bf120e1e9b1ffc1bd40df2fbb1fdf56065ee5aadbce1df88c147161146ff35` |
| **Universal** *(All Phones & Tablets)* | `arm64-v8a` + `armeabi-v7a` | `158.0.8127.42` | [AuraBrowser-Universal-v2.0.0.apk](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.0/AuraBrowser-Universal-v2.0.0.apk) | `408.82 MB` | `bb054a57fc0fe024e9b8aa13c819a64b7c816abfff4458e6af01a7078e9f050e` |
| **ARM32** *(32-bit Android 10+ Devices)* | `armeabi-v7a` | `158.0.8127.42` | [AuraBrowser-arm-v2.0.0.apk](https://github.com/EduBolthey/Aura-Browser-Releases/releases/download/v2.0.0/AuraBrowser-arm-v2.0.0.apk) | `201.89 MB` | `4aac6ea779c8afa063ac59d04d6b483406aafc41f8c14b8c5e6a27108825efc9` |

## Install & Upgrade Notes

- **Locked Release Signing Key (`102c3c98ded0701420be09803a77a06c233f8141178aeb35adbcc398618f2e6e`)**: Every official v2.0.0+ release uses one permanent release key, so all future updates install smoothly in place.
- **Upgrading from an older test/CI build**: If Android says `App not installed as package conflicts with an existing package`, uninstall your old test copy once (on Xiaomi HyperOS/MIUI, also remove any Dual Apps / Second Space copy) before installing v2.0.0.
- **System Requirements**: Android 10+ (API 29–36). Choose **ARM64** for modern 64-bit devices (including Xiaomi Pad 6), or **Universal** if unsure of your device ABI.

## Highlights in v2.0.0

- **Chromium `158.0.8127.42`**: Modern web compatibility and Chrome Web Store / `.crx` desktop extension support with bundled uBlock Origin.
- **Tablet & Xiaomi Pad 6 Stability**: `android:largeHeap="true"`, 16KB ZIP page alignment, `ToolbarTablet` guards, and Vulkan → GLES3 → GLES2 fallback.
- **Aura Link Shield (`classes3.dex`)**: Native Android Share (`Aura Clean & Open`) & Text Selection (`Aura Lookup & Clean`) handler that strips 40+ tracking parameters and unwraps redirects offline on-device.

## Licensing & Attributions

Distributed under the BSD 3-Clause License — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
