# Privacy Policy for JS8 Digital Suite

**Effective Date:** December 10, 2026  
**Developer:** Chris Olson (AC9KH)  
**Homepage:** [JS8 Digital Suite](https://chris-ac9kh.github.io/JS8DigitalSuite)

## Overview

JS8 Digital Suite is an amateur radio utility for macOS. Your privacy is important, and this app is designed to operate completely under your local control without collecting, tracking, or transmitting personal data to the developer.

## Data Collection and Tracking

JS8 Digital Suite **does not collect, store, transmit, or share** any personal information, analytics, crash telemetry, GPS location tracking data, or usage metrics with the developer.

## Local Storage on Your Mac

All station configuration settings, message logs, and stored inbox messages—including your amateur radio callsign, Maidenhead grid square, TCI server IP address and port, audio offset preferences, custom auto-reply messages, and optional third-party callbook credentials—are stored strictly locally on your Mac using Apple's standard `UserDefaults` and local SQLite databases inside the app's sandboxed container.

When you choose to export or import a message backup (`.sqlite3` or `.db3`), file access is performed solely on the specific files you select through the standard macOS Open/Save dialogs.

## Microphone and Audio Access

When local audio mode is enabled, JS8 Digital Suite requests access to your Mac's microphone or selected audio input device (`CoreAudio` / `AVAudioEngine`) solely to process live audio signals in real time for decoding and encoding JS8 digital mode transmissions. Audio is processed exclusively in memory on your Mac and is never recorded, saved to disk, or uploaded to external servers.

## Network and Third-Party Callbook Services

JS8 Digital Suite does not include advertising networks, analytics SDKs, or developer-operated cloud servers. Outgoing network connections are initiated only for the following user-configured amateur radio functions:

* **TCI Network Control:** Connects directly to the user-configured TCI (Transceiver Control Interface) server IP address and port over localhost or your local network (LAN) to exchange radio frequency, waterfall spectrum, and digital audio data.
* **Optional Callsign Lookups (QRZ & HamQTH):** If you optionally enter your own QRZ.com or HamQTH.com account credentials in Settings and initiate a callsign lookup, the app authenticates directly with `https://qrz.com` or `hamqth.com` over HTTPS to retrieve publicly available amateur radio callbook information (operator name, QTH, and grid square). Your credentials are stored locally on your Mac and are sent only to the respective callbook provider when performing a lookup.
* **Apple Geocoding & Maps (`CLGeocoder` / `MapKit`):** When calculating distance or displaying a station's approximate QTH on the map preview without a Maidenhead grid square, the city/state/country text from the callbook lookup is resolved using Apple's built-in geocoding service (`CLGeocoder`), subject to [Apple's Privacy Policy](https://apple.com). Your Mac's live GPS/CoreLocation position is never accessed or transmitted.
* **Local UDP Logging Broadcast (Port 2237):** When enabled in Settings, JS8 Digital Suite broadcasts standard WSJT-X UDP status and QSO packets over `127.0.0.1` (localhost) on port `2237` so local amateur radio logging software on your Mac (such as RUMlogNG) can receive active callsigns and QSO logs.
* **NTP Time Synchronization:** When automatic time sync is enabled, the app queries standard public Network Time Protocol (NTP) servers solely to measure clock offset for accurate JS8 frame timing.

## Changes to This Policy

If future updates to JS8 Digital Suite change how data is handled, this Privacy Policy will be updated accordingly.

## Contact

If you have any questions about this Privacy Policy, you can contact the developer at:  
[https://github.com/Chris-AC9KH/JS8DigitalSuite/issues](https://github.com/Chris-AC9KH/JS8DigitalSuite/issues)
