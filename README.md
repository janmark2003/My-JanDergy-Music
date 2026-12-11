# My JanDergy Music

A standalone, **100% offline** Android local audio player built with real-time digital signal processing (DSP), studio room effects, and a clean Dark+ interface.

> **Official Binary Releases Only** — This repository distributes official signed Android `.apk` releases for My JanDergy Music. Source code is not hosted here.

---

## Key Features

- **8D Spatial Radar** — Real-time binaural 8D audio positioning with **Auto Orbit**, interactive **Touch Pad**, and live **Phone Gyro** head-tracking.
- **Vibe & Studio FX** — One-tap room DSP and tone modes: **Slowed + Reverb**, **Outside Club**, **Lo-Fi Vinyl**, **Nightcore**, and **Concert Hall**.
- **Vocal Engine** — Real-time **Karaoke / Instrumental** vocal reduction (with bass preserved) and **Vocal Focus** modes.
- **5-Band EQ & Bass Boost** — Hardware 5-band equalizer with presets plus dedicated sub-bass boost and spatialization sliders.
- **Beat-Reactive Album Art & Haptics** — Live sub-bass beat analysis pulsing the album artwork with optional **Haptic Sub-Bass ("Feel the Beat")**.
- **Vinyl Tape-Stop Effects** — Turntable brake spin-down on pause and spin-up on play.
- **Per-Song A-B Loop Memory** — Set precise A–B loop regions remembered automatically per track.
- **Built-in Tag Editor** — Edit track title, artist, album, genre, and custom cover artwork directly on your device.
- **Playback Speed & Pitch Control** — Fine speed adjustment (`0.50x`–`2.00x`) with Clean Time-Stretch or Tape Pitch mode, plus a gentle fade-out Sleep Timer and media notification controls (Shuffle & Favorite).

---

## Privacy First

- **100% Offline** — No internet permission required; all playback, DSP effects, search, playlists, and tag edits run locally on your device.
- **No Ads, No Accounts, No Trackers** — Zero telemetry, zero analytics SDKs, and zero third-party ad networks.

---

## Download & Verification

1. Open the **[Releases](https://github.com/janmark2003/My-JanDergy-Music/releases)** tab and download the latest official `MyJanDergyMusic-v*.apk` asset (requires Android 7.0 / API 24 or higher).
2. **Verify before installing** — To protect yourself from tampered or imitated apps, always verify that the downloaded APK's **SHA-256 checksum** matches the official hash published below and in the Release notes.

### Official Release Checksums

| Version | File | SHA-256 Checksum |
| :--- | :--- | :--- |
| **v1.0.0** | `MyJanDergyMusic-v1.0.0.apk` | `f0f1c7f59c48b093fa9d2d5d96e23a014f04d036394325cd8ddc425820ae1d7c` |

- **Package ID**: `com.jandergy.myjandergymusic.release`
- **Signing Certificate SHA-256**: `f210aefd4d3f1a30758074a098c48a8a99f9c1296020ba2dd02f02adf889e20e`

#### How to verify SHA-256

- **Windows (PowerShell)**:
  ```powershell
  Get-FileHash -Algorithm SHA256 .\MyJanDergyMusic-v1.0.0.apk
  ```
- **macOS / Linux / Termux**:
  ```bash
  sha256sum MyJanDergyMusic-v1.0.0.apk
  ```
