# Speaking Clock & Time Announcer

**Version:** `v1.2.1` | **Last Modified:** `10/12/2026`

A compact, single-screen, offline-capable HTML5 web application that announces **only the current time of day** at user-selected intervals. Built specifically for Android browsers (Brave / Chromium) and Home Screen standalone installation with zero external CDN dependencies.

## Features

* **Single-Screen Compact Alarm UI:** Responsive Flexbox and `minmax(0, 1fr)` CSS Grid layout fits comfortably across modern tall phones (Samsung Galaxy S25 `360px` / zoomed `320px` viewports), split-screen/landscape modes, and tablets without overlapping controls.

* **Built-In `?` Help & Limitations Guide:** Tap the circular `?` button in the top-right header at any time for a quick overview of how to use the app, audio tips, and Android browser limitations.

* **Smart Repeat Intervals (`5m`, `10m`, `15m`, `Xm`):** Quick-select presets plus a remembered 4th custom slot (`Xm`, defaulting to `30m`, range `1`–`720` min) with an inline `−` / `+` adjuster and a **Clock-Aligned | Relative** timing toggle.

* **Flexible Auto-Stop (`Off` | `Duration` | `At Time`):**

  * **Duration:** Stop automatically after `30m`, `1h`, `2h`, or a remembered custom duration (`45m` default, `5`–`1440` min).

  * **At Time:** Stop at a specific wall-clock time (automatically rolling over to tomorrow if the chosen time has passed).

* **Auto-Dim OLED Mode (On by Default):** Automatically enters a pure `#000000` low-glare nightstand screen when started, complete with subtle every-minute pixel shifting and dedicated `Exit Dim` / `Stop Announcer` controls.

* **Full `localStorage` Persistence:** Remembers interval presets, custom `Xm` values, Auto-Stop mode/durations, 12h/24h format, quick toggles, voice, and speech rate across browser restarts.

* **Bluetooth Pre-Speech Chime & Screen Wake Lock:** Gentle 120ms Web Audio chime wakes wireless earbuds 450ms before speech so words aren't clipped, while the Screen Wake Lock API keeps Android awake over `https://` or `localhost`.

## Android & Brave Setup (HTTPS + Home Screen)

1. Host `index.html` on GitHub Pages (`https://...`) so Android grants **Screen Wake Lock** permission.

2. Open the URL in **Brave on Android**, tap **Test Voice** to confirm your phone's **Media volume**, and tap **Brave menu (⋮) → Add to Home screen**.

3. Keep the app visible on-screen (or in **Auto-Dim OLED Mode**) while running so Android does not suspend web timers.

## Running Offline

The app uses your device's built-in offline Web Speech engine and has zero external CDN dependencies. To load the webpage itself without an internet connection:

1. **GitHub Pages + Service Worker (Recommended):** Add a minimal `sw.js` file next to `index.html` in your repository. `index.html` automatically registers `./sw.js` over `https://` so Brave caches the app for offline use via your Home Screen shortcut (as long as you don't clear browser site data).

2. **Localhost on Android:** Serve `index.html` from a local HTTP server app (e.g., Termux `python -m http.server`) and open `http://localhost:<port>`. Both **Screen Wake Lock** and offline loading work normally on `localhost`.

3. **Opening `file://` directly (Limited):** Opening a downloaded `index.html` directly from Android's file manager works offline for basic speech, but Brave will block **Screen Wake Lock** because `file://` is not a secure context.

## Known Limitations

* **Keep Screen On & Foregrounded:** Android throttles background tabs and stops Web Speech when the screen is locked or you switch apps. Leave the app open in OLED Dim Mode while active.

* **Media Volume Stream:** Announcements play through Android's **Media volume**, not Alarm volume.

## Changelog

### `v1.2.1` (10/12/2026)

* Fixed top header overlap on Samsung Galaxy S25 and narrow/zoomed Android viewports (`320px`–`375px`) by moving the `34x34` `?` Help button into a wrap-safe right action group alongside the `Standby` / `Awake` status pill.

* Added responsive `@media (max-width: 375px)` and `@media (max-height: 660px)` breakpoints, four-sided `env(safe-area-inset-*)` padding, and `minmax(0, 1fr)` grid tracks to prevent horizontal overflow or vertical clipping across portrait, landscape, and split-screen aspect ratios.

### `v1.2.0` (10/12/2026)

* Added a circular `?` **Help & Limitations** button in the header opening a detailed bottom-sheet guide.

* Added silent `./sw.js` Service Worker registration and embedded a static data-URI Web App Manifest for offline Home Screen PWA support.

* Added live date display under the clock, an explicit **Clock-Aligned | Relative** segmented toggle, a **24-Hour Time** quick toggle, and expanded custom interval range (`1`–`720` min).

### `v1.1.0` (08/12/2026)

* Redesigned into a compact single-screen layout with zero external CDN dependencies for full offline Home Screen support.

* Enabled **Auto-Dim on Start** by default with dedicated `Exit Dim` and `Stop Announcer` actions.

* Added remembered dynamic `Xm` custom interval button (`5m`, `10m`, `15m`, `Xm`) and **Auto-Stop Duration** presets (`30m`, `1h`, `2h`, custom) alongside `At Time` and `Off`.

* Added complete `localStorage` persistence and inline PWA manifest attachment.

### `v1.0.0` (07/12/2026)

* Initial release with Web Speech time announcements, Screen Wake Lock, Bluetooth pre-chime, and OLED Dim Mode.