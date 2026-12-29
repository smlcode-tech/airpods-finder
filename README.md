# Bleep: Find Your Headphones by Sound

## 1. Introduction

### 1.1 Purpose

This document describes the Bleep software project. It states what Bleep does, its limits, how to install and use it, and how it is built. It follows the structure for software documentation in IEEE Std 1063.

### 1.2 Scope

Bleep is an installable web application (PWA, a web app that can be added to the home screen). It helps a user find headphones that are connected to a phone or computer by Bluetooth. When the user starts Bleep, it sends a loud, continuous beep to the selected headphones. The user walks toward the sound and finds the headphones.

The project also contains an earlier desktop script, `airpods_ring.py`. The script plays a beeping signal on connected AirPods on macOS or Linux.

### 1.3 Intended Audience

This document is for:
- Users who want to find lost headphones.
- Developers who want to read, change, or test the code.
- Reviewers who want to check that the software meets its claims.

### 1.4 Definitions

| Term | Meaning |
| --- | --- |
| PWA | Progressive Web App. A website that can be installed like an app. |
| BLE | Bluetooth Low Energy. A Bluetooth data link. It cannot send audio. |
| Web Audio API | A browser feature that generates sound. |
| Service worker | A script in the browser that stores app files for offline use. |
| Sink | An audio output device, for example headphones. |
| Boost | A Bleep mode above 100% volume. It clips the signal to make the sound sharper. |

---

## 2. Overall Description

### 2.1 Product Perspective

Bleep is a single web page with no server and no database. It sends sound to the audio output that the user selects. Bleep does not replace Apple's Find My, and it cannot find headphones in a case, out of battery, or out of range.

### 2.2 Functions

Bleep provides these functions:

1. **Output selection.** The user selects the headphones as the audio output of the device.
2. **Beep.** Bleep plays a continuous sine tone on the selected output until it is stopped.
3. **Tone control.** The user sets the tone from 500 Hz to 4000 Hz, in steps of 50 Hz. The default is 1000 Hz.
4. **Volume control.** The user sets the volume from 0% to 200%. The default is 200%.
5. **Boost.** Above 100%, Bleep clips the signal so it sounds sharper. The peak level does not go above 1.0.
6. **Live control.** Volume and tone changes apply at once while the beep plays.
7. **Last seen location.** When headphones connect, Bleep saves the device location for that headphone. A map and a short history show it.
8. **Install and offline use.** The user can install Bleep on the home screen. Bleep opens without an internet connection.
9. **Themes.** Bleep has a dark theme and a light theme. The system setting selects the theme.

### 2.3 Limits and Known Limits

Bleep states these limits in the code and in the user interface:

| Limit | Cause |
| --- | --- |
| Bleep does not connect to headphones by Bluetooth. | Web Bluetooth cannot send audio, and iOS does not support it. The user connects the headphones in the system settings. Bleep only selects them as the output. |
| Bleep does not change the system volume. | A web page cannot change the system volume. The user must raise it with the physical buttons. |
| Some headphones do not play when they are not in the ears. | The system does not send sound to headphones with ear detection, for example AirPods. The user must turn off ear detection. |
| A headphone in its case, with no battery, or out of range does not beep. | The headphone has no active connection. |
| Bleep does not track location in the background. | A web page cannot detect a connection when it is closed or in the background. Bleep saves the location only when the page is open and the user connects a device. |
| Location stays on one device. | Bleep has no server. It stores the history in `localStorage`. No other device can see it. |
| Location needs permission. | The browser asks for permission on the first connect. If the user denies it, the save stops and the sound function still works. |

### 2.4 User Interface

Bleep has one screen, designed for a phone first:

- **Top bar:** the app icon, the name "Bleep", an install button ("Yükle"), and a device indicator.
- **Center:** a large round button with three states:
  - Not connected: gray, with the message "Önce bağlan".
  - Ready: yellow, with the message "Çal".
  - Playing: orange, with the message "Durdur" and three rings around it.
- **Controls:** a volume slider and a tone slider.
- **Last seen card:** a device selector, a map, a time and accuracy line, a link to open the map, and a time list.
- **Warning note:** tells the user to turn off ear detection and not to play the beep with the headphones in the ears.

On a screen 820 px wide or wider, the button is on the left and the controls are on the right.

### 2.5 Operating Environment

| Item | Requirement |
| --- | --- |
| Runtime | A modern browser: Chrome, Edge, Firefox, or Safari on iPhone |
| Transport | HTTPS or localhost. Geolocation and the service worker need a secure context. |
| Build tools | None for the web app. The files in `web/` are served as they are. |
| Tests | Node.js 22 and Playwright 1.63.0 |
| Desktop script | Python 3, and macOS (`SwitchAudioSource`, `afplay`) or Linux (`pactl`, `paplay`) |

---

## 3. Installation

### 3.1 Web App

1. Serve the `web/` folder with any static web server, or open the deployed site.
2. On a phone, press the install button ("Yükle") or use "Add to Home Screen" in the browser menu.
3. Open Bleep from the home screen.

### 3.2 Desktop Script

```sh
# macOS
brew install switchaudio-osx

# Linux: install PulseAudio or PipeWire (pactl and paplay)

python3 airpods_ring.py --name "AirPods" --seconds 30
```

Use `--yes` to skip the 5-second countdown. The script saves the old output device and volume, and it restores them when it stops.

> **Warning:** Do not run the script with the AirPods in your ears. The tone is high and loud, and it can cause hearing damage.

---

## 4. Usage

1. Connect the headphones in the Bluetooth settings of the device.
2. Press the device indicator ("Cihaz seç") or the large button.
3. Select the headphones from the list. The browser shows the list in one of three ways:
   - Firefox: the built-in output picker.
   - Chrome and Edge: a list of output devices. Bleep moves headphones to the top and marks them with 🎧.
   - iOS Safari: a short guide with steps. The user types a name for the headphones.
4. When Bleep accepts the device, the large button turns yellow and shows "Çal".
5. Set the volume and tone as needed.
6. Press "Çal" to start the beep. Press "Durdur" to stop it.

When the headphones connect, Bleep asks the browser for the device location. If the user grants permission, Bleep adds a record to the history of that headphone. The map shows the records, and the list shows their times.

---

## 5. Architecture and Files

```
airpods_ring.py            Desktop script for macOS and Linux
package.json               Test dependency and scripts
playwright.config.js       Playwright settings
tests/bleep.spec.js        End-to-end browser tests
.github/workflows/ci.yml   CI workflow
web/
  index.html               The whole app: markup, styles, and script
  manifest.webmanifest     Install data: name, colors, icons
  sw.js                    Service worker: network first, then cache
  map/style.json           Map style with color tokens
  vendor/maplibre/         MapLibre GL JS 6.16.0, stored locally
  icons and favicons
```

### 5.1 Sound Chain

Bleep builds this chain with the Web Audio API:

```
OscillatorNode (sine) -> GainNode (drive) -> WaveShaperNode -> GainNode (out) -> output
```

- At 100% volume or less, Bleep uses a clean sine wave. The output gain is `(v / 100)^2 * 0.98`.
- Above 100%, Bleep sets `drive` up to 8 and clips the signal to `[-1, 1]`. The peak level stays the same and the energy goes up by about 2.5 dB.
- Bleep changes a slider value with `setTargetAtTime(value, now, 0.02)` to prevent clicks.
- Bleep routes the output with `AudioContext.setSinkId` or `HTMLMediaElement.setSinkId` when the browser supports it. Other browsers use the default output.

### 5.2 Map and Location Data

- Bleep loads MapLibre GL JS only when it has a record to show. The library is about 1.6 MB.
- The map uses free sources with no API key: OpenFreeMap vector tiles and AWS Terrain Tiles.
- Bleep stores history in `localStorage` under the key `bleep.history`. The limit is 50 records for each headphone.
- Bleep keys the history by the lowercase name of the headphone.
- If MapLibre or WebGL is not available, Bleep shows the coordinates as text.

### 5.3 Service Worker

The service worker (`web/sw.js`) uses a versioned cache named `bleep-v10`. It tries the network first. If the network fails, it uses the cache. A new version deletes the old cache.

---

## 6. Verification

The repository has an end-to-end test suite. The tests run in Chromium and cover the connect flow and the location history.

```sh
npm ci
npx playwright install chromium
npm test
```

The CI workflow runs these checks on each push to `main` and on each pull request:

1. Python syntax check of `airpods_ring.py`.
2. Syntax check of `web/sw.js`.
3. JSON check of `web/manifest.webmanifest`.
4. The Playwright tests.

The tests block the external map servers, so they do not depend on the internet. Each test checks that the page shows no JavaScript errors.

---

## 7. Constraints on the User Interface Text

The user interface text must not claim that Bleep:
- connects to the headphones by Bluetooth,
- changes the system volume, or
- finds headphones that are in the case.

The user interface text must not claim that Bleep tracks location in the background or sends location to a server.

---

## 8. References

- IEEE Std 1063-2001, *IEEE Standard for Software User Documentation*.
- Web Audio API, W3C.
- MapLibre GL JS 6.16.0, BSD-3-Clause license.
- OpenFreeMap and OpenStreetMap contributors, ODbL license. The map shows the text "© OpenStreetMap contributors" at all times.
