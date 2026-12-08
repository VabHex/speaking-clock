# Speaking Clock & Time Announcer

**Version:** `v1.1.0` | **Last Modified:** `08/12/2026`

A compact, single-screen, offline-capable HTML5 web application that announces the current time of day at user-selected intervals. Built specifically for Android browsers (Brave / Chromium) and Home Screen standalone installation with zero external CDN dependencies.

## Features

* **Single-Screen Compact Alarm UI:** Fits comfortably on standard Android phone screens without scrolling, featuring a crisp tabular-numeral digital clock and modern dark slate styling (`#0b0f19`).
* **Offline & Standalone PWA Ready:** Pure embedded CSS and vanilla JavaScript with an inline SVG icon and dynamically attached Web App Manifest—launches full-screen when added to the Android Home Screen via Brave.
* **Smart Repeat Intervals (`5m`, `10m`, `15m`, `Xm`):** Quick-select presets plus a remembered 4th custom slot (`Xm`, defaulting to `30m`) with an inline `[-]` / `[+]` adjuster and optional **Clock-aligned** timing.
* **Flexible Auto-Stop (`Off` | `Duration` | `At Time`):**
  * **Duration:** Stop automatically after `30m`, `1h`, `2h`, or a remembered custom duration (`45m` default, `5`–`1440` min).
  * **At Time:** Stop at a specific wall-clock time (automatically rolling over to tomorrow if the chosen time has passed).
* **Auto-Dim OLED Mode (On by Default):** Automatically enters a pure `#000000` low-glare nightstand screen when started, complete with subtle every-minute pixel shifting and dedicated `Exit Dim` / `Stop Announcer` controls.
* **Full `localStorage` Persistence:** Remembers interval presets, custom `Xm` values, Auto-Stop mode/durations, 12h/24h format, toggles, voice, and speech rate across browser restarts.
* **Bluetooth Pre-Speech Chime & Screen Wake Lock:** Gentle 120ms Web Audio chime wakes wireless earbuds 450ms before speech so words aren't clipped, while the Screen Wake Lock API keeps Android awake over HTTPS.

## Android & Brave Home Screen Setup

1. Host `index.html` on GitHub Pages (`https://...`) so Android grants **Screen Wake Lock** permission.
2. Open the URL in **Brave on Android**, tap **Test** to confirm your phone's **Media volume**, and tap **Brave menu (⋮) → Add to Home screen**.
3. Keep the app visible on-screen (or in **Auto-Dim OLED Mode**) while running so Android does not suspend web timers.

## Changelog

### `v1.1.0` (08/12/2026)
* Redesigned into a compact single-screen layout with zero external CDN dependencies for full offline Home Screen support.
* Enabled **Auto-Dim on Start** by default with dedicated `Exit Dim` and `Stop Announcer` actions.
* Added remembered dynamic `Xm` custom interval button (`5m`, `10m`, `15m`, `Xm`) and **Auto-Stop Duration** presets (`30m`, `1h`, `2h`, custom) alongside `At Time` and `Off`.
* Added complete `localStorage` persistence and inline PWA manifest attachment.

### `v1.0.0` (07/12/2026)
* Initial release with Web Speech time announcements, Screen Wake Lock, Bluetooth pre-chime, and OLED Dim Mode.