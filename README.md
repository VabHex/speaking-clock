# Speaking Clock & Time Announcer

**Version:** `v1.0.0`

A modern, mobile-first, single-file HTML5 web applet that speaks the current time of day at user-selected intervals. Designed for Android browsers (including Brave and Chromium-based browsers) with a clean dark-mode alarm clock aesthetic.

---

## Features

- **Crisp Spoken Time Only:** Announces only the current time of day (e.g., `8:30 PM` or `20:30`) using the device's built-in Web Speech API (`window.speechSynthesis`)—works offline with no external APIs.
- **Flexible Repeat Intervals:** Quick-select presets (`1m`, `5m`, `10m`, `15m`, `30m`, `60m`) plus a custom interval option (`1`–`720` minutes).
- **Clock-Aligned or Relative Timing:**
  - **Clock-Aligned (Default):** Announces on clean wall-clock marks (such as `:00`, `:15`, `:30`, `:45`).
  - **From Start Tap:** Repeats strictly every *N* minutes from when you tap **Start**.
- **Auto-Stop At Time:** Automatically stops announcements (and releases the screen wake lock) at a chosen time of day, with automatic next-day wrap-around.
- **Screen Wake Lock & OLED Nightstand Dim Mode:** Uses the Screen Wake Lock API over HTTPS to keep Android from suspending speech timers, paired with a pure `#000000` OLED Dim Mode (with subtle pixel shifting) to save battery and minimize light.
- **Bluetooth Wake Pre-Chime:** Optional soft Web Audio tone `0.45s` before speaking so wireless earbuds/speakers wake from idle without clipping the beginning of the announcement.
- **Zero Dependencies / Privacy-First:** Runs entirely locally in the browser with settings saved in `localStorage`. No tracking, analytics, or external audio files.

---

## Usage Tips for Android & Brave

1. **Host over HTTPS (such as GitHub Pages):** The browser's **Screen Wake Lock API** requires a secure `https://` connection. Opening a raw local `.html` file from file storage disables Wake Lock.
2. **Keep Brave On-Screen (or use Dim Mode):** Android suspends background browser tabs when the phone screen is locked. Keep Brave visible on-screen with **Keep Screen Awake** enabled, and tap **Dim Mode** for a dark nightstand screen.
3. **Check Media Volume:** Web speech uses Android's **Media volume** channel rather than Alarm volume.
4. **Install as Home Screen App (Optional):** Open the hosted URL in Brave, tap the **Brave menu (⋮)** → **Add to Home screen** to launch it like a standalone full-screen app.
5. **Experimental Background Play (Optional):** If you briefly switch apps, enabling Brave's *Settings → Media → Background play* alongside the applet's **Background Audio Keep-Alive** toggle helps keep timers active during short switches.

---

## Changelog

### `v1.0.0`
- Initial release with Web Speech time-of-day announcements, drift-free wall-clock scheduling, Auto-Stop timer, Screen Wake Lock integration, Bluetooth pre-chime, and OLED Dim Mode.