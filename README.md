# 〰️ SiglentRemote

> **Remote control and monitoring for Siglent digital oscilloscopes — from your iPhone, iPad or Mac.**

[![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20iPadOS%20%7C%20macOS-blue?style=flat-square&logo=apple)](https://github.com/mk4001/SiglentRemote)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE.txt)
[![TCP](https://img.shields.io/badge/protocol-SCPI%20over%20TCP%2FIP-informational?style=flat-square)]()

---

## Overview

**SiglentRemote** is a native app that gives you remote control of your Siglent SDS-series oscilloscope over your local network — no proprietary software, no cloud, no account. Just your instrument, your network, and your device.

It connects over TCP/IP on port 5025 (the LXI/SCPI standard) and gives you the instrument's screen, its acquisition and channel controls, live measurements and raw waveform data in a clean SwiftUI interface that adapts to iPhone, iPad and Mac.

No oscilloscope at hand? Tap **Try Demo** on the empty screen to explore the whole app with simulated data.

---

## Features

### 🖥️ Scope screen
- The instrument's own display, captured as a BMP in one tap (**Capture**)
- **Live View** — continuous refresh with a frame-rate counter
- **Share / Save / Copy** the screenshot, full-screen viewer with pinch-to-zoom
- Frequency and trigger status always visible on top of the screen

### 🎛️ Acquisition and controls
- **Run / Stop / Single** — the active trigger mode is highlighted, read back from the instrument
- **Normal trigger**, **Auto Setup**, and **Restore Defaults** (always asks for confirmation)
- **Timebase** from 1 ns/div to 50 s/div with − / + steps, and **Center** to bring the trigger point back to the middle
- **CH1 / CH2**: on/off, V/div from 500 µV to 10 V with − / + steps, vertical offset
- Settings are read from the instrument on connection, so the app always starts in sync with it

### 📊 Measurements
- Per-channel readout: **Frequency, Vpp, RMS, Period, Mean, Min, Max**
- Values refresh automatically every 2 seconds

### 〰️ Waveform acquisition
- Raw waveform data from **CH1 or CH2**, plotted with SwiftUI Charts
- Smart downsampling that keeps the peaks, so long records stay fluid
- **Export to CSV** (time in seconds, voltage in volts)
- The trigger mode you had before the acquisition is restored afterwards

### 🧰 Console
- Send any **SCPI command** manually, with quick buttons for the common queries
- Timestamped log of everything sent (`>>`) and received (`<<`)

### 💻 On the Mac
- A single window: the scope screen in the center, instrument controls on the right, measurements below, collapsible console
- Live View runs inside the main window
- **⇧⌘L** opens the full response log, **⌘?** opens the built-in help

---

## Compatible Instruments

| Instrument | Status |
|---|---|
| Siglent SDS1202X-E | ✅ Tested |
| Siglent SDS1104X-E | ⚠️ Should work (same SCPI dialect) |
| Siglent SDS2000X-E series | ⚠️ Should work (same SCPI dialect) |
| Any SCPI oscilloscope on port 5025 | 🔄 Untested |

> The app targets the SDS1202X-E SCPI dialect. Other instruments of the SDS-X-E family share the same command set and should be compatible.

---

## Requirements

| | Minimum |
|---|---|
| iPhone / iPad | iOS 17.6 |
| Mac | macOS 14.6 |
| Network | LAN / Wi-Fi on the same subnet as the oscilloscope |

---

## Quick Start

1. **On the oscilloscope:** `Utility → I/O → LAN`. Make sure LAN is enabled and note the IP address (a static address is recommended).
2. **In the app:** enter that IP address — in **Settings** on iPhone/iPad, in the field at the top of the window on Mac. The port (5025) is fixed.
3. Tap **Connect**. The indicator turns green (**Online**), the model is read from the instrument and its screen appears.

The last address you used is remembered.

---

## Troubleshooting

**The scope accepts only one connection at a time.** If the app shows an orange *"The instrument is not responding. Another app or device may already be connected to it."* banner, or values stay at `--`, close the other app, the web interface or the other device that is connected to the oscilloscope, then reconnect. If it still doesn't answer, power-cycle the instrument.

**It never connects.** Check that the oscilloscope and your device are on the same network. Guest Wi-Fi networks and VLANs that isolate devices will reach the router but never the instrument. Also make sure no firewall blocks TCP port 5025.

**Channel 2 shows `OFF`.** The channel is switched off on the instrument; turn it on from the CH2 card.

**Waveform acquisition stops the oscilloscope for a moment.** The instrument has to be stopped to read a consistent record; the previous trigger mode is restored when the download ends.

---

## Free trial and Pro

SiglentRemote includes a **7-day free trial** with every feature unlocked. After the trial, a **one-time purchase** unlocks the app for good — no subscription, no recurring charges.

---

## SCPI Command Reference

Commands used by the app (Siglent dialect):

| Command | Description |
|---|---|
| `*IDN?` | Instrument identity (model and firmware shown in the app) |
| `SCDP` | Screen capture (returns a BMP, 768 066 bytes on the SDS1202X-E) |
| `TRig_MoDe AUTO\|STOP\|NORM\|SINGLE` / `TRMD?` | Set / read the trigger mode |
| `ASET` | Auto Setup |
| `*RST` | Factory reset |
| `Time_DIV <value>` / `TDIV?` | Set / read the timebase (e.g. `1MS`, `500US`) |
| `HPOS <value>ns` | Horizontal position |
| `C1:TRA ON\|OFF` / `C1:TRA?` | Channel on/off |
| `C1:VDIV <value>` / `C1:VDIV?` | Vertical scale |
| `C1:OFST <value>` / `C1:OFST?` | Vertical offset |
| `CYMT?` | Frequency counter |
| `SAST?` | Trigger status |
| `SARA?` | Sample rate |
| `C1:PAVA? FREQ\|PKPK\|RMS\|PER\|MEAN\|MIN\|MAX` | Channel measurements |
| `C1:WF? DAT2` | Raw waveform data |

The same commands work for `C2`. Waveform samples are signed 8-bit values (two's complement, 25 levels per division): `voltage = code × (V/div ÷ 25) − offset`.

---

## Privacy

SiglentRemote communicates **only** with the oscilloscope on your local network.

- ❌ No data sent to external servers
- ❌ No analytics or telemetry
- ❌ No account or registration required
- ✅ All settings stored locally on the device

Full policy: <https://www.mf-lab.com/SiglentRemote_Privacy-Policy.html> · Support: <https://www.mf-lab.com/support/>

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE.txt) for details.

---

## Disclaimer

> SiglentRemote is an independent third-party application and is **not affiliated with, endorsed by, or supported by Siglent Technologies Co., Ltd.**
> Siglent™ is a registered trademark of Siglent Technologies Co., Ltd.
