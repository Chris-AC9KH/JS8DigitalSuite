# JS8 Digital Suite (v1.2.0)

**User and Quick-Start Guide:**

**JS8 Digital Suite** is a full-featured, native macOS amateur radio weak-signal digital mode client built on the **JS8Core** engine as a modern replacement for desktop JS8Call. It allows licensed amateur radio operators to decode, compose, relay, and store-and-forward JS8 messages over a localhost or local network **TCI (Transceiver Control Interface)** connection or via direct CoreAudio sound interface coupling.

* **Version:** 1.2.0
* **Developer:** Chris Olson (AC9KH)
* **License:** BSD 3-Clause (App) / MIT (JS8Core)
* **Privacy Policy:** [View Privacy Policy](PRIVACY.html)
* **Support & Bug Reports:** [GitHub Issues](https://github.com/Chris-AC9KH/JS8DigitalSuite/issues)

### FAQ: Why does JS8 Digital Suite use TCI instead of direct serial CAT?

**TCI (Transceiver Control Interface)** is the modern network protocol that has replaced legacy USB serial CAT cables and separate sound-card audio routing in amateur radio. Instead of each app managing its own serial port, baud rate, CI-V address, and audio device, TCI combines rig control (frequency, mode, and PTT) and bidirectional PCM audio into a single local wireless connection very similar to FlexRadio's wireless networking protocol. TCI is an open specification developed by Expert Electronics, and is supported by all modern digital mode applications and external logging programs. With TCI JS8 Digital Suite can connect directly with CAT and audio to modern SDR clients like SmartSDR or AetherSDR (FlexRadio) or DL8MRE's SDR clients for Icom, Yaesu, Kenwood, Elecraft and dozens of other modern SDR clients that have TCI built-in. For legacy serial-connected radios there is TCI Bridge developed by Chris AC9KH that allows JS8 Digital Suite to connect to over 240 radios supported by Hamlib (see below). The TCI client built into JS8 Digital Suite is a native client library written in Objective-C and Swift, developed by Chris AC9KH, and is designed to the TCI 2.1 specification. TCI is reliable and fast, and carries full duplex float32 audio with no physical connection from the digital mode software to the rig/TCI server. With TCI and a small Raspberry Pi4b TCI Bridge server on a legacy serial-connected radio, you can operate JS8 on your MacBook or iPad from anywhere, connected wirelessly.

- **Set it up once:** Connect your transceiver once—either natively on TCI-capable SDRs or through **[TCI Bridge](TCI_UserGuide.html)** for hundreds of Hamlib-supported Icom, Yaesu, Kenwood, and other rigs running on a Mac or headless Raspberry Pi.
- **Share one radio across apps:** Legacy serial ports lock your transceiver to one program at a time. Over TCI, JS8 Digital Suite, JS8Call-Mobile on iPadOS, and compatible loggers can connect to the same radio at the same time with isolated TX ownership.
- **No cable clutter or virtual audio plumbing on clients:** Any Mac or iPad on your shack Wi-Fi or LAN can operate the radio without serial drivers or virtual audio cables on the client device. *(Direct CoreAudio sound interface coupling remains available when you only need local audio.)*

---

## Features

* **TCI Network Integration:** Connects directly over localhost or Wi-Fi/LAN to any TCI-compatible SDR server or client—including native TCI platforms (such as **ExpertSDR3**, **Thetis**, **SunSDR**, **AetherSDR**, **Quisk**, **OpenX6X00**, and **TCI Bridge**) as well as Marcus Roskosch's (DL8MRE) **Common-Radio** apps for macOS—providing real-time VFO tuning, band preset switching, audio streaming, and PTT keying across a wide range of transceivers.

### Supported TCI Servers, Clients & Radios

| TCI Server / SDR Client | Platform | Supported Transceivers & Hardware |
| :--- | :--- | :--- |
| **ExpertSDR3 / ExpertSDR2** | macOS, Windows, Linux | Expert Electronics SunSDR2 DX, SunSDR2 PRO, SunSDR2 QRP, MB1, ColibriDDC |
| **Thetis** | Windows | Apache Labs ANAN series (OpenHPSDR protocol radios) and Hermes-Lite 2 |
| **AetherSDR** | macOS, Linux | FlexRadio FLEX-6000 and FLEX-8000 Signature Series |
| **Quisk** *(N2ADR)* | macOS, Windows, Linux | Hermes-Lite 2, HiQSDR, Odyssey, SoftRock, SDR-IQ, Perseus, and SoapySDR hardware |
| **TCI Bridge** *(AC9KH)* | macOS, Linux | Supports over 240 radios and more than 200 overall across hardware transceivers, receivers, SDRs, and virtual rig interfaces |
| **SmartSDR for Mac** *(DL8MRE)* | macOS | FlexRadio FLEX-6000, FLEX-8000, and Aurora Series (local or SmartLink) |
| **SDR-Control** *(DL8MRE)* | macOS | Icom IC-705, IC-7300, IC-7300 MK2, IC-7610, IC-7760, IC-9700, IC-R8600 |
| **FT-Control** *(DL8MRE)* | macOS | Yaesu FTdx101D, FTdx101MP, FTdx10, FT-710 *(via Yaesu SCU-LAN10)* |
| **TS-Control** *(DL8MRE)* | macOS | Kenwood TS-890S *(via built-in LAN)* |
| **K4-Control** *(DL8MRE)* | macOS | Elecraft K4, K4D, K4HD |
| **OpenX6X00** *(RF.Guru)* | Embedded (Xiegu Linux) | Xiegu X6100, X6200 *(via built-in TCI v2.0 server on port 50001)* |

---

* **Local Mac Audio Mode:** Decode and transmit JS8 signals using your Mac's CoreAudio sound devices or any class-compliant USB audio interface.
* **Using Non-TCI Transceivers:** Any radio with analog or built-in USB audio I/O (such as the Xiegu G90, older HF transceivers, or field QRP rigs) can be used with JS8 Digital Suite in **Local Mac Audio Mode**. Simply connect a USB audio interface (such as a Digirig, SignaLink, or transceiver USB codec) to your Mac and enable **VOX** on your transceiver for PTT keying *(note: use Slow, Normal, or Fast modes with VOX, as VOX attack delay can clip leading symbols in JS8-80/JS8-160)*.
* **Three-Pane Operating Layout:** Separates general **Band Activity** cards on the left from dedicated operating panes on the right—a compact **Heard Calls** table on top and conversation-style **Directed Messages** bubbles on the bottom—paired with a wide-band live audio spectrum waterfall.
* **Click-to-Target QSOs & Command Helper:** Click any incoming entry in **Band Activity**, **Heard Calls**, or **Directed Messages** to lock onto that station for a multi-turn QSO, or right-click to open a categorized JS8 command helper menu.
* **Multi-Frame Assembly & All 5 Speed Modes (Slotted + Asynchronous):** Automatically assembles multi-frame JS8 transmissions in place with UTC timestamps, audio offset (`Hz`), signal-to-noise ratio (`SNR`), clock sync offset (`Delta` in milliseconds), callsign, time since heard (`Age`), submode (`S`, `N`, `F`, `80`, `160`), and frame status indicators (`[incomplete]`, `[checksum failed]`). Supports three UTC-slotted modes—**Slow (30s)**, **Normal (15s)**, and **Fast (10s)**—plus two asynchronous, time-agnostic Continuous-Phase 8-FSK modes: **JS8-80** (80 Hz wide, conversational mixed-case QSO mode) and **JS8-160** (160 Hz wide,at ~62–76 WPM primarily designed for transfer of standard ARRL/ICS-213 forms for EMCOMM work) both with dual-code RSID auto-detection and optional **ARQ**.
* **Integrated Callsign Lookup, Apple Maps & Great-Circle Azimuth:** Double-click or right-click any station in your logs (or type a callsign into the **Callsign Lookup** card in the lower-left console) to query **QRZ** with automatic **HamQTH** fallback and in-memory caching. Automatically computes short-path distance (`mi` / `km`) and true-north antenna heading (`Azimuth` and cardinal direction) from your Maidenhead grid square (using QRZ/HamQTH grids, decoded JS8 traffic, or Apple geocoding), complete with an interactive mini-map preview that opens directly in **Apple Maps** when clicked.
* **External Logger Sync via WSJT-X UDP (Port 2237):** Broadcasts live WSJT-X v2 binary UDP status packets to local Mac logging applications (such as **RUMlogNG** and **MacLoggerDX**) so active DX callsigns, grids, and frequencies populate automatically, plus a one-click **Log QSO** button on the Contact Card to write completed contacts straight into your external logbook.
* **Store-and-Forward Inbox & JS8Call Migration:** Full support for storing messages in a local SQLite3 inbox, multi-hop relay routing (`>`), automatic `RETRIEVE MSG` notifications, and JS8 directed command auto-replies. Includes built-in **Backup / Import** tools to import existing message history directly from desktop **JS8Call** (`inbox.db3`, supporting both `inbox_v2` and `inbox_v1` schemas) or export self-contained `.sqlite3` backups for syncing with **JS8Call-Mobile** on iPad.
* **Live Waterfall & Passband Monitor:** Real-time spectrum waterfall (`0–3000 Hz`) with adjustable **Zero** floor, **Range**, **Flatten baseline** toggle, and visual TX audio offset marker.
* **Persistent Per-Band Logs:** Band Activity, Heard Calls, and Directed Messages logs are saved independently for each band across app shutdowns and restarts until cleared using **Clear Band**, **Clear Heard**, or **Clear Directed**. Each pane stores up to 400 records per band, with a numerical counter on the right side of each header.
* **Group Callsigns (`@GROUP`):** Join one or more custom groups (such as `@EMCOMM`, `@ARES`, `@RACES`) to monitor group traffic in **Directed Messages**, store group `MSG` broadcasts in your Inbox, and answer directed group queries.
* **Split Mode:** Software VFO and automated audio offset control (TCI only) that always modulates your audio in the `1500–2000 Hz` "sweet spot" for most SSB transceivers while keeping your actual RF transmit frequency on the band unchanged.
* **Auto Clock-Sync:** Automatically syncs JS8 frame timing using NTP or live band DT tracking even when operating off-grid where internet time servers are unavailable.

---

## Quick Start Guide

### 1. Configure Your Station Identity, Groups & Callbook Logins
1. Click the **Gear icon** (`⚙️`) in the top-right corner of **Controls** to open **Preferences and Settings**.
2. Enter your **Station Callsign** (e.g., `AC9KH`) and **Grid Square** (4 or 6 characters, e.g., `EN45`).
3. *(Optional)* Enter your **QRZ** and/or **HamQTH** username and password to enable callsign lookups, operator QTH resolution, and great-circle azimuth calculations in the Callsign Lookup card.
4. *(Optional)* Enter a comma-separated list of **Group Callsigns** you want to monitor (e.g., `@EMCOMM, @ARES`).
5. *(Optional)* Keep **Broadcast WSJT-X UDP (Port 2237 for RUMlogNG)** enabled if you use an external Mac logging program on localhost port `2237`.
6. Click **Done** to save. Your settings are stored locally on your Mac.


### 2. Choose Your Audio / Radio Connection
JS8 Digital Suite supports two primary operating modes:

* **Option A: TCI Network Connection (recommended)**
  1. Open **Preferences and Settings** and enter your TCI server's **IP Address** (e.g., `127.0.0.1` for an SDR app running on the same Mac, or a LAN IP / `.local` hostname) and **Connection Port** (default **`40001`** for most TCI clients including DL8MRE Common-Radio apps, or `50001` on some ExpertSDR/Thetis/AetherSDR and TCI Bridge setups).
  2. Ensure **Use Mac audio when TCI is disconnected** is turned off. Only enable this when operating via USB or analog audio without TCI.
  3. By default, live TCI receive audio plays through your Mac's default audio output so you can monitor band audio directly. To silence Mac speaker output during quiet monitoring sessions while keeping the TCI connection active, enable **Mute Mac audio when TCI is connected** in **Preferences and Settings**.
  4. On the main **Controls** panel, click **Connect TCI**. The status indicator will turn green (**Connected**) and your active VFO frequency will appear on the green LCD readout at the top.

### Using TCI Bridge (Companion App by Chris AC9KH)
**[TCI Bridge](https://chris-ac9kh.github.io/JS8DigitalSuite/TCI_UserGuide.html)** is a free application developed by Chris AC9KH. It turns a Mac or Linux computer (such as a headless Raspberry Pi 4b/5 in your shack) into a **TCI 2.1** network server for over 240 Hamlib-supported transceivers using standard USB CAT and USB audio interfaces.

1. **Install & Launch TCI Bridge:**
   * **macOS:** Download the prebuilt `.dmg` from [TCI Bridge Releases](https://github.com/Chris-AC9KH/JS8DigitalSuite/releases/tag/v1.2.0) and run it on your Mac.
   * **Linux / Raspberry Pi (`arm64`):** Install the `.deb` package from [TCI Bridge Releases](https://github.com/Chris-AC9KH/JS8DigitalSuite/releases/tag/v1.2.0) (`sudo apt install ./tcibridge_*_arm64.deb`) to run TCI Bridge automatically as a background `systemd` service on a Raspberry Pi 4b or Pi 5 TCI Server in your shack.
2. **Configure Rig & Audio:** Open `http://localhost:58080` if running on your Mac, or `http://<server_IP_address>:58080` if running on a Raspberry Pi TCI server (or click **Configure the Companion TCI Bridge Radio Connection** in JS8 Digital Suite's Preferences). Select your transceiver model, serial port, baud rate, PTT method, and USB audio device, then click **Save & Apply Settings**.
3. **Connect from JS8 Digital Suite:** In **Preferences and Settings**, JS8 Digital Suite automatically discovers running TCI Bridge servers on your network; select your discovered **TCI Bridge** server from the list (or enter `127.0.0.1` / the server IP with port **`50001`** manually), and click **Connect TCI** on the main interface. *(Note: Auto-discovery of TCI servers applies when using TCI Bridge by Chris AC9KH.)*

* **Option B: Local Mac / USB Audio Connection**
  1. Open **Preferences and Settings** and enable **Use Mac audio when TCI is disconnected**.
  2. Grant Microphone permission when prompted by macOS.
  3. Select your transceiver's USB audio codec or external USB sound interface (such as a Digirig or SignaLink) in macOS Sound Settings (or use acoustic coupling near your radio's speaker/mic) and enable **VOX** on your transceiver.

---

## Controls & Operating Guide

* **Frequency Readout & Band Selector:** Displays the active VFO frequency in `kHz` (e.g., `14,078 kHz`) on a high-contrast green-on-black LCD display. Click the frequency readout while connected to TCI to switch directly to standard JS8 dial frequencies across `160m` through `2m`.
* **Inbox (`📥`):** Opens your stored message inbox. A red badge displays the count of unread messages addressed to your callsign. You can compose outbound store-and-forward messages, read received messages, import existing desktop JS8Call `inbox.db3` databases, and export `.sqlite3` backups.
* **Connect TCI / Disconnect:** Opens or closes the network socket to your TCI server. A red **TX** badge appears next to the status indicator whenever the transmitter is keyed.
* **TUNE:** Transmits a continuous carrier tone at your selected **Audio Offset** frequency so you can tune an antenna tuner or verify RF output. Click **TUNING...** again to stop.
* **SEND HEARTBEAT:** Broadcasts an `@HB HEARTBEAT [GRID]` frame on a clear frequency automatically chosen inside the `500–950 Hz` heartbeat sub-band. *(Heartbeat transmissions and automatic HB ACKs are disabled when operating in asynchronous **JS8-80** or **JS8-160** modes.)*
* **TX Mode Speed:** Selects your outbound transmit submode: **Slow (30s)**, **Normal (15s)**, **Fast (10s)**, **JS8-80**, or **JS8-160**.
  * **Slotted Modes (`S`, `N`, `F`):** Monitor the entire `0–3000 Hz` passband simultaneously on UTC clock ticks (`30s`, `15s`, `10s`) for wide-band calling, heartbeats, and network discovery.
  * **Asynchronous Modes (`80`, `160`):** Operate continuously on your selected **Audio Offset** (`±25 Hz` AFC window) with zero UTC clock sync required, full mixed-case ASCII support via lossless JSC compression, and automatic mode detection via 15-symbol RSID. When a station transmits a directed message or ARQ to your callsign in **JS8-80** or **JS8-160**, your receiver decodes it automatically and switches your **TX Mode Speed** to match so replies and ARQ ACKs stay synchronized. These modes are primarily designed for faster QSO (JS8-80) and EMCOMM operators transferring large files like ARRL Radiograms or ICS-213 forms (JS8-160).
* **ARQ (Reliable Transfer):** Available in **JS8-80** (`64`-character blocks) and **JS8-160** (`128`-character blocks). Toggle **ARQ** in the composition bar before sending a directed message (`CALLSIGN TEXT`) to split longer traffic into verified, numbered blocks with automatic acknowledgments and retries for failed blocks.
* **Audio Offset (500–3000 Hz):** Sets your transmit audio tone frequency in 10 Hz steps (and sets the active watch channel when operating in **JS8-80** or **JS8-160**), indicated by the vertical marker on the waterfall. Your offset remains locked where you set it for all directed transmissions and replies; only `@HB` broadcasts and `HEARTBEAT ACK` responses use the `500–950 Hz` heartbeat sub-band. *(When transmitting in **JS8-160**, keep Audio Offset at or below `2500 Hz` so the 160 Hz wide signal fits cleanly inside a standard 3.0 kHz SSB TX filter.)*

* **NTP Time Sync:** JS8 Digital Suite automatically syncs JS8 frame timing with TCI to compensate for network latency or internal clock drift. The adjusted delta time is shown in the header bar alongside your callsign. If the badge turns orange, the delta time is outside `+/- 0.50` seconds and will normally self-correct after a few decodes. Click the delta time badge at any time to immediately force a resync against `https://apple.com` (falling back to your Mac's system clock if offline).
* **Waterfall Controls:**
  * **Zero:** Adjusts the minimum signal floor (`dB`) to remove background noise from the waterfall.
  * **Range:** Adjusts the dynamic contrast range (`dB`) of incoming signals.
  * **Flatten baseline:** Normalizes passband tilt across the receiver filter width.
  * **Abort Transmission:** A TX timer indicator appears on the waterfall showing wait time until TX begins (`WAIT`), and total remaining time to the end of the last frame once TX starts. Click the indicator to abort your transmission.
* **Callsign Lookup Contact Card:** Located at the bottom of the left **Controls** column:
  1. Double-click or right-click (`Fill Lookup for CALLSIGN`) any row in the logs—or type a callsign manually into the **CALLSIGN** field.
  2. Click the **magnifying glass** button (or press **Return**) to look up the station via **QRZ** (with automatic **HamQTH** fallback and session caching).
  3. View the operator's name, QTH, source badge (`QRZ` or `HamQTH`), Maidenhead grid, short-path distance (`mi` / `km`), true-north **Azimuth** heading, and great-circle path on the interactive **Apple Maps** mini-preview (click the map preview to launch the full **Maps** app at that station's coordinates).
  4. Click **Log QSO** to send a completed WSJT-X Type 5 QSO packet (with frequency, mode `JS8`, latest decoded SNR, grid, and operator name) straight to **RUMlogNG** or **MacLoggerDX** on port `2237`.

---

## TX Drive & Audio Gain Calibration

JS8 Digital Suite includes a logarithmic **TX Drive** attenuator (`-45.0 dB` to `0.0 dB`) in **Controls**. Proper TX Drive ensures a clean, narrow FSK/GFSK waveform without digital clipping, ALC overshoot, or passband splatter.

### Why Gain Staging Matters
Digital mode transmissions require a completely linear audio path from your Mac to the transceiver's modulator. If the incoming TCI or USB audio stream exceeds `0 dBFS` or overdrives the radio's audio input, the rig's ALC circuit clamps down on the signal, creating wide harmonic spurs and horizontal flashes across the passband.

### Step-by-Step Calibration (Zero ALC Method)
1. **Select Data Mode:** Set your transceiver to **USB-D** (USB Data) with a **3.0 kHz (WIDE)** TX filter so voice processing, compression, and microphone equalizers are bypassed.
2. **Set a Safe Hardware Power Ceiling:** Set your transceiver's **RF Power** control to your desired maximum operating power (for example, **7%–25%** on a 100W rig for QRP/low-power operation). Avoid leaving RF Power at 100% while throttling audio down to a few watts, as any stray audio transient could momentarily transmit at full power.
3. **Set Radio USB Audio Input:** Set your radio's USB modulation level (such as `USB MOD Level` on Icom transceivers) to a moderate mid-low range, typically **25%–40%**.
4. **Start Low on TX Drive:** In JS8 Digital Suite's Controls, start with the **TX Drive** slider around **-20.0 dB**.
5. **Key a Test Carrier:** Click **TUNE** (preferably into a dummy load or on a clear frequency) while watching your radio's **ALC** and **Po (Power)** meters.
6. **Dial In Output Power:** Slowly raise the **TX Drive** slider until your wattmeter reaches your target output power while the **ALC meter shows zero bars** (or barely flickers at the very bottom edge of the scale).
7. **Stop Tuning:** Click **TUNING...** again to release PTT. Your calibrated **TX Drive** level is saved automatically.

### Reading the RX dB Meter (Noise Floor vs. Peak Signal)
Unlike desktop JS8Call and WSJT-X—which average total energy across the passband so the meter climbs as more stations appear—**JS8 Digital Suite** (and **JS8Call-Mobile**) separates the background noise floor from peak signal strength. On a quiet band with your receiver adjusted properly for digital modes, a reading around **5 dB** is normal baseline noise, not a low receive level; do not adjust it up to `30 dB` or choke back your rig's RF gain to chase a target bar. When one or more signals appear in the passband, the meter locks onto the strongest signal and reports its relative power in `dB` above that floor. Over **TCI**, there is no virtual sound card or macOS audio mixer in the path (`0.0 dB` TX Drive is already unity gain), so if RX or TX levels still need adjustment outside the app, use your TCI host's own TCI audio level settings (such as **Common Radio Interface** settings in SmartSDR for Mac) and slice **AGC-T**.

---

## Reading & Composing Messages

### Three-Pane Operating Workspace
The main log workspace is divided into three purpose-built panes:

* **Left Pane (`Band Activity`):** Displays all decoded incoming traffic on the band as chronological cards showing the sender callsign, UTC timestamp, and message text.
  * **Green-tinted cards** with a `DIRECTED` badge highlight messages addressed directly to your callsign, your joined `@GROUP` callsigns, or relayed through your station.
  * **Orange text** indicates partial (`[incomplete]`) or corrupted (`[checksum failed]`) frames.
* **Top-Right Pane (`Heard Calls`):** Displays a deduplicated, single-line table of each unique station heard on the current band (`Call`, `SNR`, `Delta`, `Age`, `Mode`, `Offset`), updated with their latest report and sorted with the most recently heard station at the bottom.
  * **Delta Column:** Shows the decoded clock sync timing offset in milliseconds (e.g., `+120ms`, `-85ms`), persisted per band across sessions.
  * **Age Column:** Shows elapsed time since the station was last heard (`0m`, `HH:MM`, or `24h+`), refreshed every 60 seconds.
* **Bottom-Right Pane (`Directed Messages`):** Displays QSO-relevant traffic—incoming messages addressed to you, joined `@GROUP` traffic, `@ALLCALL` broadcasts, and your own outgoing transmissions—as conversation bubbles.
  * **Grey bubbles (left-aligned):** Incoming messages showing sender callsign, SNR, and UTC timestamp.
  * **Blue bubbles (right-aligned):** Your own outgoing transmissions (`TX`) with UTC timestamp.
  * **NOTE:** JS8 Digital Suite does not display an EOT or End Of Transmission indicator. Incoming messages appear as greyed-out text followed by three dots `…` until the message is complete, at which time the text switches to normal, indicating EOT.
* **Follow / Clear Controls:**
  * **Follow** keeps all three log panes scrolled to the newest entry (scrolling any pane manually pauses Follow until toggled back on).
  * **Clear Band**, **Clear Heard**, and **Clear Directed** empty each pane independently (clearing **Directed Messages** also clears `AGN?` repeat history).

### Click-to-Target & Command Helper
1. **Lock a Target Station:** Single-click any incoming entry in **Band Activity**, **Heard Calls**, or **Directed Messages** to select that station. A blue `To: CALLSIGN ×` pill appears in the composition bar and stays locked across multi-turn exchanges until you click **`×`**, click the entry again, or select a different station.
2. **Stage Callsign Lookup:** Double-click any incoming entry in the logs to populate the **Callsign Lookup** card in the lower-left console (then click the magnifying glass or press **Return** to query QRZ/HamQTH).
3. **Right-Click Command Helper:** Right-click any incoming entry in **Band Activity**, **Heard Calls**, or **Directed Messages** to stage the callsign in lookup or open a categorized menu of JS8 directed commands (`SNR?`, `GRID?`, `INFO?`, `STATUS?`, `HEARING?`, `AGN?`, `MSG`, `MSG TO:`, `>`, `QUERY CALL`, `QUERY MSGS`, `QUERY MSG`, plus quick `SNR` and `GRID` reports). Selecting a command locks the target callsign and populates the text entry box so you can review or append text before sending. Completed incoming traffic forms in **Directed Messages** also display **Relay Traffic Form…** at the top of this menu. *(Note: automated slotted directed queries are not used in JS8-80/160, but `MSG` and `MSG TO:` store silently into the Message Inbox in both plain and **ARQ** JS8-80/160 transfers.)*
4. **Multi-Line Composition:** Type your message in the bottom bar and click **TX Send** (or press **Return**). The entry box expands vertically up to 5 lines as you type longer messages, and your station callsign prefix (`YOURCALL: `) is prepended automatically.

---

## EMCOMM Traffic Forms (ICS-213 & ARRL Radiogram)

JS8 Digital Suite supports sending, receiving, printing, Preview viewing, and multi-hop relaying of fillable **ICS-213 General Message** and **ARRL Radiogram** PDF forms over **JS8-80** and **JS8-160** (with optional **ARQ** for verified block-by-block delivery).

* **Compose a New Form:** Choose **File → New Traffic Form** from the macOS menu bar and pick **ICS-213 General Message** (`⌘⇧2`) or **ARRL Radiogram** (`⌘⇧R`).
* **Edit & Navigate Fields:** Click any form box to edit it directly inside the sheet, and press **Tab** or **Shift+Tab** to cycle top-to-bottom and left-to-right across editable fields. Edits save automatically to the active form draft across sheet closes until you click **Clear Form**.
* **Send, Print & Preview:** Switch **TX Mode Speed** to **JS8-80** or **JS8-160** (enable **ARQ** if verified delivery is needed), enter the destination callsign or `@GROUP` in **To:**, complete the boxes (leaving **Check** blank on an ARRL Radiogram fills in the word count automatically on send), and click **Send via JS8**. Dedicated **Open in Preview** and **Print** buttons sit in the sheet toolbar for direct macOS Preview export and printing.
* **Incoming Forms in Preview:** Completed incoming `//ICS213:` and `//RGM:` messages open directly in macOS **Preview** using unique temporary filenames so consecutive messages never overwrite an open window. On incoming ARRL Radiograms, the receiving-station fields remain fillable and pre-fill your callsign in **AMATEUR STATION** when blank.
* **Multi-Hop Relay & Persistence:** Right-click any completed incoming form in **Directed Messages** and choose **Relay Traffic Form…**. The form reopens in the sheet with all original fields intact, **To:** cleared for the next hop, and quick access to **Open in Preview** and **Print**. Because raw wire payloads are stored in the per-band SQLite log, received forms remain available to reopen or relay even after quitting and relaunching the app.

---

## Migrating & Backing Up Your Message Inbox

Click the **Inbox (`📥`)** button in the top-right of **Controls**, then open the **Backup / Import** menu in the bottom toolbar:

* **Import from Desktop JS8Call:** Choose **Import from JS8Call / Backup (.sqlite3, .db3)…** and select your existing desktop JS8Call `inbox.db3` file (typically located at `~/Library/Application Support/JS8Call/inbox.db3` on macOS, `%LOCALAPPDATA%\JS8Call\inbox.db3` on Windows, or `~/.local/share/JS8Call/inbox.db3` on Linux). JS8 Digital Suite automatically imports both `inbox_v2` (JS8Call v2.3+/v3.x) and `inbox_v1` (legacy v2.2.x) schemas while preserving original UTC timestamps and skipping duplicate messages.
* **Export to iPad (`JS8Call-Mobile`) or Backup:** Choose **Export Inbox (.sqlite3)…** to save a self-contained `js8_messages.sqlite3` file that can be backed up locally or shared via iCloud Drive / AirDrop to **JS8Call-Mobile** on iPad.

---

## Auto-Reply, Groups, Relays & Store-and-Forward Networking

Open **Preferences and Settings** to configure unattended or semi-automated station responses:

* **Enable Auto-Replies (AUTO):** Only slotted modes - disabled for JS8-80/160 as traditional clients like JS8Call can't decode these modes. When enabled, JS8 Digital Suite automatically responds to directed commands addressed to your callsign—or any joined `@GROUP` callsign—on your configured **Audio Offset**:
  * `[YOURCALL] SNR?` (or `[@GROUP] SNR?`) → Replies with the sender's signal report (`SNR +XX`).
  * `[YOURCALL] GRID?` (or `[@GROUP] GRID?`) → Replies with your configured Maidenhead grid square.
  * `[YOURCALL] INFO?` (or `[@GROUP] INFO?`) → Replies with your custom **INFO? Response Msg**.
  * `[YOURCALL] STATUS?` (or `[@GROUP] STATUS?`) → Replies with your custom **STATUS? Response Msg**.
  * `[YOURCALL] HEARING?` (or `[@GROUP] HEARING?`) → Replies with up to the 4 most recently heard callsigns (`HEARING CALL1 CALL2 CALL3 CALL4`).
  * `[YOURCALL] QUERY CALL [CALL]?` (or `[@GROUP] QUERY CALL [CALL]?`) → Replies with `YES [CALL] [SNR] [AGE]` if heard, or `NO` (for direct personal queries) if not heard.
  * `[YOURCALL] AGN?` → Re-transmits your most recent outgoing message to that station from **Directed Messages**.
  * `[YOURCALL] MSG [TEXT]` / `MSG TO:[CALL] [TEXT]` → Stores the message in your local Message Inbox and replies with `ACK`.
    * **JS8-80 / JS8-160 `MSG` & `MSG TO:` (Silent Inbox Storage):** Incoming `[YOURCALL] MSG [TEXT]` and `[YOURCALL] MSG TO:[CALL] [TEXT]` messages—whether sent as a single burst or via **ARQ**—are stored directly in the local Message Inbox preserving mixed case without transmitting a separate slotted `ACK`. Enable **ARQ** on the sending station whenever guaranteed delivery is needed.
  * `[@GROUP] MSG [TEXT]` → Displays in **Directed Messages** and stores the message in your local Message Inbox (`To: @GROUP`) without transmitting an `ACK` so multiple group members do not collide on air.
  * `[YOURCALL] QUERY MSGS` / `QUERY MSG [ID]` → Advertises (`YES MSG ID #`) and delivers stored messages addressed to the requesting station, marking them read upon `ACK`.
  * `[YOURCALL]>[NEXTHOP] [TEXT]` → Automatically forwards multi-hop relay frames along the specified individual callsign path and routes returning `ACK` confirmations back to the originator.
* **`@ALLCALL` Broadcasts:** Incoming `@ALLCALL` messages are logged in **Directed Messages** for monitoring, but JS8 Digital Suite never transmits an automated reply to an `@ALLCALL` broadcast.
* **Push Retrieve Notices & Alerts:** When **Auto-Replies** is enabled, JS8 Digital Suite periodically notifies recently heard stations (`[CALL] RETRIEVE MSG [ID]`) if you are holding unread mail for them. When another station sends you a `RETRIEVE MSG` notice, an alert banner pops up with the exact `QUERY MSG` command needed to retrieve it. If JS8 Digital Suite has sent a stored message notification to a station and the message is not retrieved, it will re-notify at most once every 8 hours if that station is seen on the band again.
* **Enable Heartbeat ACK:** Automatically responds to incoming `@HB` broadcasts with a signal report (`HEARTBEAT SNR +XX`) on a clear `500–950 Hz` sub-band offset. JS8 Digital Suite will not reply with a HB ACK to the same station more than once every 55 minutes, and Heartbeat ACKs are automatically disabled in **JS8-80** and **JS8-160** modes.
* **Hold PTT between frames of multi-frame messages:** Keeps the transmitter keyed continuously across frame boundaries during multi-frame transmissions instead of unkeying between frames. This only applies to TCI-connected radios with CAT control.

---

## Support and Links

* **User Guide: this document (v1.2.0)**
* **Support:** via the issues list at [JS8 Digital Suite](https://github.com/Chris-AC9KH/JS8DigitalSuite/issues)
* [**Privacy Policy**](PRIVACY.html)

---

## Acknowledgments & Licenses

* **JS8 Digital Suite** is licensed under the **BSD 3-Clause License**. See [`LICENSE`](LICENSE.html) for full details.
* Built using **[JS8Core](https://github.com/JS8Call-improved/JS8Core)**, licensed under the **MIT License** (Copyright © 2025 js8core contributors, © 2018 Jordan Sherer, © 2026 JS8Call Official).
