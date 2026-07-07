# xGlow — Test Builds (APK)

Android test builds of the **xGlow** BLE LED controller app, for firmware integration testing.

> This repo contains APK releases only. No source code.

## Download

Grab the latest APK from the [**Releases**](../../releases/latest) page.

## Install

1. Download the `.apk` to your Android phone (Android 8.0 / API 26 or newer).
2. If prompted, allow **Install from unknown sources** for your browser/file manager.
3. Open the APK to install.

## Testing with the hub

- The app scans for BLE devices advertising the name prefix **`xGlow-`** (fallback filter: service UUID `0000FFE0-0000-1000-8000-00805F9B34FB`).
- On first scan, grant **Bluetooth** and **Location** permissions when prompted — scanning silently finds nothing without them.
- Connection flow: scan (10 s) → tap device → app enables notifications on FFE2 → app sends Request State (`0x06`) → hub should reply with one 9-byte state frame per active zone.
- Command / response framing follows protocol spec **v1.0 + Addendum v1.1** (8-byte commands `0xAA ...`, 9-byte state `0xBB ...`, 4-byte error `0xEE ...`).

## Reporting issues

Open an issue here with:

- App version (from the release tag) and Android version
- What you did, what you expected, what happened
- If BLE-related: hex dump of frames sent/received, if available

## Feedback / contact

Luis Montes — luis.montesgz96@gmail.com
