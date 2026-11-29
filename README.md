# TraceLock
TraceLock is a smart device to be kept in the forensic evidence box so that it detects tampering, movement, and changes in orientation. An ESP32 sends sensor events over Bluetooth to a dashboard, which verifies the event hash chain, displays live telemetry and location, and records custody handovers. The goal is to help preserve a clear record of an evidence’s condition and custody during transport.


## TraceLock Evidence Dashboard
TraceLock is a browser dashboard for an ESP32-based, tamper-evident forensic evidence box. It receives sensor events over Bluetooth Low Energy (BLE), verifies HMAC-SHA256 signatures and hash-chain links, displays telemetry and browser-assisted location, and records custody handovers in the current browser session.



## Features

- Authority and custody handover views in one dashboard
- BLE connection to the `EVIDENCE-BOX-01` ESP32
- HMAC-SHA256 packet signature verification
- Hash-chain continuity and sequence-number checks
- Live light, acceleration, angle, and heartbeat information
- Tamper and motion event indicators
- Browser-assisted location and an indoor transit simulation
- Local demo handover code and custody timeline entry
- Light and dark themes
- Browser print dialog for saving a report as PDF

## Requirements

- An ESP32 flashed with compatible firmware
- A BLE-capable browser that supports Web Bluetooth
- A secure page context: use `https://` or `http://localhost`
- Bluetooth enabled on the computer
- Optional: browser location permission for geolocation

Browser and operating-system support for Web Bluetooth varies. Chromium-based desktop browsers such as Google Chrome and Microsoft Edge are typical options.

## Run locally

The dashboard is a static page with no build step or package installation.

From the project folder, start a local server:

```powershell
py -m http.server 8000

```powershell
py -m http.server 8000
