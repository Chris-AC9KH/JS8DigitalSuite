# TCIBridge User Guide

**TCIBridge** exposes a Hamlib-supported transceiver and USB audio interface as a **Transceiver Control Interface (TCI 2.1)** server on your local network. Clients such as **JS8Call-Mobile** (iPadOS), **JS8 Digital Suite** (Mac), **WSJT-x**, **RUMlogNG** or **JTDX** can control frequency, mode and PTT while streaming RX/TX audio over the network without serial cables or virtual audio routing on the client device.

## Features

- **Rig-Agnostic CAT & PTT via Hamlib (`rigctld`)**: Supports hundreds of transceivers over USB serial, CI-V, or network CAT.
- **Low-CPU RX/TX Audio Streaming**: Uses native **CoreAudio HAL** on macOS and **ALSA** (`arecord`/`aplay`) on Linux.
- **TCI 2.1 Protocol Server**: Supports TCI 1.8–2.1 clients with `float32` and `int16` PCM audio (`8`–`48` kHz), per-client audio streams, isolated TX ownership, and automatic USB audio recovery after sleep or power cycles.
- **Built-In Web Configuration UI (`http://localhost:58080`)**: Mobile-friendly interface for selecting your transceiver model, serial port, baud rate, PTT mode, and audio device.
- **Zero-Config Bonjour / mDNS Auto-Discovery**: Automatically advertises `_tci._tcp` on your local network via `dns-sd` (macOS) or `avahi-publish-service` (Linux).

## Installation

Prebuilt releases for macOS (Apple Silicon) and Debian-based `arm64` Raspberry Pi systems are available in **Releases** linked from the JS8 Digital Suite or JS8Call-Mobile user guides.

### macOS (Apple Silicon, macOS 13.0 Ventura or newer)

1. Download the prebuilt `TCIBridge.app` or `.dmg` release.
2. Open `TCIBridge.app` like any other Mac application. No external dependencies are required.

### Linux / Raspberry Pi (`arm64` Debian / Raspberry Pi OS)

1. Install the prebuilt `.deb` package, which automatically installs runtime dependencies (`libhamlib-utils`, `alsa-utils`, `avahi-utils`) and sets up a background `systemd` service:

   ```bash
   sudo apt install ./tcibridge_*_arm64.deb
   ```

2. Add your user to the `dialout` and `audio` groups if needed for serial and audio device access:

   ```bash
   sudo usermod -aG dialout,audio \$USER
   ```

3. Check or follow the background service at any time:

   ```bash
   sudo systemctl status tcibridge
   journalctl -u tcibridge -f
   ```

## Rig & Audio Setup

1. Connect your transceiver's CAT interface and USB audio interface to the computer running TCIBridge.
2. Open `http://localhost:58080` in a browser, or tap **Configure Bridge Rig & Audio** in **JS8 Digital Suite** or **JS8Call-Mobile**.
3. Select your **transceiver model**, **serial port**, **baud rate**, **PTT mode**, and **audio device**.

### Network-Connected Radios

Hamlib (`rigctld`) carries CAT control only (frequency, mode, and PTT) and does not carry audio. For network-connected radios such as an Icom IC-7300Mk2, IC-705, or IC-7610 over LAN, or a FlexRadio:

1. Route the radio's audio through a local virtual audio device—**BlackHole** on macOS, a **PulseAudio/PipeWire** virtual sink on Linux, or **SmartSDR DAX** audio devices.
2. Select that virtual audio device in the Web Configuration UI.

## Client Compatibility & Protocol Scope

| Client | Support Status |
| --- | --- |
| **JS8Call-Mobile & JS8 Digital Suite** | Full CAT, RX audio, and TX audio support, including simultaneous multi-client monitoring. |
| **WSJT-x** | Connects, tracks CAT frequency/mode, and decodes RX audio; upstream WSJT-x's built-in TCI 1.4 client has known TX buffer bugs that prevent TCI TX until fixed upstream. |

- **Supported TCI 2.1 Commands**: Core digital-mode control (`VFO`, `MODULATION`, `TRX`, `TUNE`, `DRIVE`, `SPLIT_ENABLE`, `DDS`, `IF`) and bidirectional PCM audio (`RX_AUDIO_STREAM`, `TX_AUDIO_STREAM`, `TX_CHRONO`) in `float32` and `int16` formats.
- **Not Included**: Expert Electronics SDR-specific hardware features (IQ wideband spectrum streams, CW macro keyers, DSP noise reduction/notch filters) and `int24` / `int32` audio formats.

## Files & Logs

- **Web Setup UI**: `http://localhost:58080`
- **Configuration File**:
  - **macOS**: `~/Library/Application Support/TCIBridge/config.json`
  - **Linux**: `~/.config/TCIBridge/config.json`
- **Logs**:
  - **macOS (`.app` bundle)**: `~/Library/Logs/TCIBridge/tci-bridge.log`
  - **Linux (`systemd`)**: `journalctl -u tcibridge` (or `stderr` when run directly)

Return to [JS8 Digital Suite User Guide](index.html)

## License

Copyright © 2026 Chris Olson. Licensed under the **BSD 3-Clause License**.

Prebuilt macOS `.app` / `.dmg` releases bundle unmodified binaries from **Hamlib** (`GPLv2` / `LGPLv2.1`), **libusb** (`LGPLv2.1`), and **libltdl** (`LGPLv2+`). See [`THIRD-PARTY-LICENSES.txt`](THIRD-PARTY-LICENSES.txt) for license details and corresponding source code links.
