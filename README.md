# 8110 Launcher (`8110-4g-android-launcher`)

A featherweight (~15 KB APK, <10 MB RAM), zero-bloat Android launcher built specifically for **240×320 non-touch D-pad / T9 keypad phones** — created for the **Nokia 8110 4G (`TA-1048`) running LineageOS 13.0 (Android 6.0.1)**.

## Screenshots

| Home Screen | Apps Menu | Launcher Settings |
| :---: | :---: | :---: |
| ![Home Screen](screenshots/home.png) | ![Apps Menu](screenshots/apps.png) | ![Launcher Settings](screenshots/settings.png) |

## Features
- **100% Hardware Keypad & D-Pad Driven:** Zero touchscreen or swipe gestures required.
- **Dynamic Single / Dual SIM Status:** Displays live carrier name, network type (`4G` / `3G` / `2G`), and `VoLTE` status on the home screen — automatically hides empty SIM slots for single-SIM users (or displays `No SIM` when empty).
- **Live Clock, Date & Battery:** Crisp digital clock, date, and live battery percentage + charging indicator.
- **Built-In Customization (`#` key):**
  - **6 Color Themes:** *Banana Yellow*, *Matrix Green*, *Lineage Cyan*, *Coral Red*, *Monochrome*, *Light Mode*
  - **Clock Size:** *Small* / *Medium* / *Large*
  - **Text & Icon Size:** *Compact* / *Normal* / *Large*
  - **Shortcut Hints:** Toggle *On* / *Off* for an ultra-minimal home screen
  - **Custom D-Pad Shortcuts:** Assign **any installed app** to **D-Pad Left / Right / Up / Down**
- **Instant Dialing:** Press **`0–9`** or the **Green Call** key from the Home screen to jump straight into the dialer with your digit typed.
- **Ultra-Lightweight:** ~15 KB compiled APK, zero external dependencies, ideal for 512 MB RAM Android devices (Android 6.0 / API 23+).

## Controls
- **Center (OK):** Open the Apps list (or launch highlighted app)
- **`#` (Pound):** Open **Launcher Settings** (from Home or Apps menu)
- **`0–9` / Green Call:** Jump directly to Dialer
- **D-Pad Left / Right / Up / Down:** Launch your customizable quick shortcuts (defaults: Messaging / Camera / Contacts / Settings)
- **Back:** Return to the Home screen

## Installation
Download `releases/8110-Launcher-v1.2.apk` and install via ADB:
```bash
adb install -r releases/8110-Launcher-v1.2.apk
```
Then press **Home** on your phone and select **8110 Launcher**.

## Building from Source
This repository is compatible with AOSP / LineageOS 13.0 (`Android.mk`) or standalone `aapt` + `javac` + `dx` + `signapk`:
- **In AOSP / LineageOS:** Drop this folder into `device/<vendor>/<codename>/NokiaLauncher` and add `NokiaLauncher` to `PRODUCT_PACKAGES`.

## Credits
Built in collaboration with **Antigravity (Google DeepMind)** as part of the Nokia 8110 4G (`TA-1048`) LineageOS 13.0 bring-up project.

## License
MIT
