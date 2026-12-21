<div align="center">

# RP2040 CRSF Companion

**Web Serial configurator for RP2040 CRSF gamepad firmware — upstream C++ and Rust fork.**

[![CI](https://github.com/SSpicha/RP2040-CRSF-Companion/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/SSpicha/RP2040-CRSF-Companion/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/SSpicha/RP2040-CRSF-Companion?label=release)](https://github.com/SSpicha/RP2040-CRSF-Companion/releases/latest)
[![Hosted app](https://img.shields.io/badge/open-hosted%20app-42c983)](https://sspicha.github.io/RP2040-CRSF-Companion/)
[![Demo](https://img.shields.io/badge/demo-%3Fdemo%3D1-ff9f1c)](https://sspicha.github.io/RP2040-CRSF-Companion/?demo=1)
[![License: MIT](https://img.shields.io/badge/license-MIT-42c983.svg)](LICENSE)

[Quick start](#quick-start) · [Features](#features) · [Compatibility](#compatibility) · [Development](#development) · [Changelog](CHANGELOG.md)

</div>

---

![RP2040 CRSF Companion in demo mode](docs/images/companion.png)

*Demo mode (`?demo=1`): simulated telemetry, gamepad preview and channel bars — no hardware required.*

The **RP2040 CRSF Companion** is a static single-page Web Serial app (React + Vite, built into one HTML file) for configuring and monitoring RP2040 CRSF gamepad firmware: telemetry, live gamepad preview, mapping editor, calibration wizard, filters and settings. There is no backend — serial traffic stays between your browser and the board.

It is the shared companion for both firmware projects:

- **C++ upstream** — [RP2040-CRSF-to-USB-Gamepad](https://github.com/SSpicha/RP2040-CRSF-to-USB-Gamepad) (JSON app protocol `1.0`)
- **Rust fork** — [RP2040-CRSF-Gamepad-RS](https://github.com/SSpicha/RP2040-CRSF-Gamepad-RS) (protocol `0.2.0-fork` with extra settings)

## Quick start

1. Open the hosted app: **<https://sspicha.github.io/RP2040-CRSF-Companion/>** (Chrome or Edge for Web Serial).
   - Try it without hardware: **<https://sspicha.github.io/RP2040-CRSF-Companion/?demo=1>** or **Start demo**.
   - Or download `companion-app.html` from [Releases](https://github.com/SSpicha/RP2040-CRSF-Companion/releases/latest) — one self-contained HTML file.
2. Flash one of the firmwares (see its README: `release/firmware.uf2` / `cargo build` + `elf2uf2-rs`).
3. Click **Connect**, select the Pico's CDC port (`115200` baud — the baud rate is ignored by USB CDC) and accept the Web Serial prompt.
4. Configure mapping/calibration, apply it, watch telemetry and verify the HID output in the **Gamepad API** panel.

> [!NOTE]
> Web Serial requires a Chromium-based browser (Chrome, Edge) and a secure context (`https://…`, `http://localhost` or `http://127.0.0.1`). Demo mode works everywhere.

## Features

- **Connect / telemetry** — sends `app get proto`, `app get map` and `app sub telemetry <ms>` (50–1000 ms selectable), then shows live telemetry.
- **Telemetry cards** — all 24 upstream status fields (link quality, RF LQ/RSSI/SNR, packet rate, ages, loop/process metrics, transport counters, free memory) plus fork extras when available (`packets`, `hid_hz`, `hid_jitter_max_us`, `hid_missed_ticks`, `failsafe_ms`, `failsafe_hold`, `button_hysteresis`, `profile`, `profile_ch`, `profile_th`, `profile_active`, `expo0`, `expo1`), with link-quality and RF-stat freshness formulas matching the firmware.
- **Telemetry history** — sparklines for link quality, RF LQ, RSSI and HID jitter (last 90 samples) with current/min/max values.
- **Live preview** — gamepad schematic driven by the mapped channels (left stick = Yaw/Throttle, right stick = Roll/Pitch, AUX1/AUX2 bars) with a **Mode 2 / Mode 1** layout selector, plus 16 channel bars.
- **HID output test (Gamepad API)** — lists controllers visible to `navigator.getGamepads()` (the USB HID gamepad built from the Pico's reports) with live axes, pressed buttons and device name.
- **Filters & device** — on fork firmware: PT1 smoothing (`app set smoothing`, `app set cutoff`, 0.1–1000 Hz), deadband 0–1000, failsafe timeout 100–5000 ms / hold-last-output (`app set failsafe`, `app set failsafe_hold`), button hysteresis 0–500 (`app set hysteresis`), two expo profiles with per-axis expo 0–100% and optional RC-channel switch (`app set expo`, `app set profile`, `app set profile_ch`, `app set profile_th`), `Save to flash` (`app save`), `Factory reset` (`app reset`), `Reboot device` (`reboot`) and `Bootloader (DFU)` (`dfu`). On upstream `1.0` firmware the app uses the legacy `set smoothing on|off` / `set cutoff <hz>` commands instead.
- **Mapping editor** — axes X/Roll, Y/Pitch, Z/Throttle, RX/Yaw, RY/AUX1, RZ/AUX2 (firmware axes 0–5) with channel, calibrated min/max, capture buttons (`M`/`X`) and invert; 16 buttons with channel and threshold. Values are validated client-side with firmware rules (channels 0–15, min/max 0–2047 with min < max, thresholds 900–1900) and applied with one compact `app set map <json>` command. Includes **AETR** / **TAER** axis presets, **calibration wizard**, and **JSON map import/export** (`crsf-gamepad-map.json`, same shape as the `app get map` reply).
- **Logs & console** — timestamped log (replies, acks, device errors, text lines), raw CLI input, clear / autoscroll.

## Compatibility

| Firmware | Protocol | Notes |
| --- | --- | --- |
| [RP2040-CRSF-to-USB-Gamepad](https://github.com/SSpicha/RP2040-CRSF-to-USB-Gamepad) (C++ upstream) | `1.0` | **v4.2.0+** recommended: accepts the compact `app set map` payload (order-independent keys, 1024-byte CLI buffer). Older upstream builds truncate at 256 bytes and reply `bad_map_json` to bulk mapping; fork-only settings are hidden, smoothing/cutoff use the legacy text commands. |
| [RP2040-CRSF-Gamepad-RS](https://github.com/SSpicha/RP2040-CRSF-Gamepad-RS) (Rust fork) | `0.2.0-fork` | Full feature set (failsafe/hold, button hysteresis, expo profiles, `app save`, factory reset). |

The app detects the protocol from `app get proto` and adapts the UI (fork-only controls are hidden/disabled for upstream `1.0`).

## Protocol notes

- Incoming lines are newline-delimited JSON; plain text lines (legacy replies, upstream `# ` prompt) are logged as text. A leading `# ` prompt is stripped before JSON parsing so the app works with upstream firmware, which prints `# ` after every command.
- `app sub telemetry` pushes `status` including the 16 raw `channels`; the UI ignores channel updates from status replies without `channels`.
- `sendAndWait()` waits for the matching reply (`ack`/`ok`/`map`/`proto` or `error`) with a timeout, so failures such as `bad_map_json` are reported instead of failing silently.
- The compact default mapping payload is ~530 bytes. Fork firmware and upstream C++ v4.2.0+ have a 1024-byte CLI line buffer and parse keys in any order; upstream builds before v4.2.0 truncate at 256 bytes and reject the payload.
- A keep-alive `app ping` is sent if no message arrived for 3 s; the service drops the connection after 10 s without any data.
- `?demo=1` (or **Start demo**) starts simulated telemetry with protocol `0.2.0-fork-demo`; all device commands are disabled in demo mode.

## Development

Requirements: Node.js 20.19+ (tested with 24), npm.

```bash
npm ci                 # install dependencies
npm run dev            # dev server on http://127.0.0.1:5173
npm test               # node --test: protocol + serial service tests (23)
npm run build          # tsc + vite build -> dist/index.html (single file)
npm run preview        # serve the production build locally
```

`npm run build` inlines JavaScript and CSS into one self-contained `dist/index.html` (`vite-plugin-singlefile`), ~207 kB (~66 kB gzip). A copy of the latest build is committed at `companion-app.html`; CI verifies `cmp dist/index.html companion-app.html`.

The README screenshot (`docs/images/companion.png`) is a headless Chromium capture of `dist/index.html?demo=1` at 1440 px width.

```
src/
  App.tsx              connection, protocol actions, calibration/history/settings drafts, layout
  serialService.ts     Web Serial line reader, prompt stripping, sendAndWait
  protocol.ts          defaults, validation, presets, calibration math, map file
                       import/export, history + sparkline geometry, demo frame
  MappingEditor.tsx    axes/buttons editor, presets, JSON import/export
  CalibrationWizard.tsx live min/max capture table
  TelemetryPanel.tsx   telemetry metric cards
  TelemetryHistory.tsx sparkline history (LQ, RF LQ, RSSI, HID jitter)
  GamepadTester.tsx    Gamepad API HID output test
  GamepadSvg.tsx       live gamepad preview (Mode 2 / Mode 1 layouts)
  types.ts             status/map/ack/error message types
tests/                 Node tests (protocol.test.ts, serialService.test.ts)
.github/workflows/     ci.yml (tests + build), pages.yml (GitHub Pages), release.yml (tags v*)
docs/images/           screenshot and social preview
```

### Hosting and releases

- **GitHub Pages**: <https://sspicha.github.io/RP2040-CRSF-Companion/> — deployed by `.github/workflows/pages.yml` (`npm ci`, `npm test`, `npm run build`, publish `dist/`) on pushes to `main` touching the app or workflow files.
- **GitHub Releases**: pushing a tag `v*` runs `.github/workflows/release.yml`, which tests, builds, uploads `companion-app.html` and `SHA256SUMS.txt`, and publishes a release.
- **Other hosts**: the app is a single static HTML file with no backend. Upload `dist/index.html` (or the release asset `companion-app.html`) to any HTTPS static host; nothing is sent to the host.

## Hardware & enclosure

The companion configures the RP2040 CRSF gamepad firmware: [C++ upstream](https://github.com/SSpicha/RP2040-CRSF-to-USB-Gamepad) or [Rust fork](https://github.com/SSpicha/RP2040-CRSF-Gamepad-RS). A 3D-printable enclosure for the device (design by Spicha) is available on:

- [Printables — RP2040 CRSF to USB Gamepad](https://www.printables.com/model/1657670-rp2040-crsf-to-usb-gamepad)
- [Thingiverse — RP2040 CRSF to USB Gamepad](https://www.thingiverse.com/thing:7326230)

<img src="docs/images/enclosure-photo.jpg" alt="3D-printed enclosure (shown open) with an RP2040 board and an ELRS receiver" width="720">

*3D-printed case (shown open) with an RP2040 board and an ELRS receiver wired inside.*

## Origin & license

Originally based on the `companion-web` app from
[SSpicha/RP2040-CRSF-to-USB-Gamepad](https://github.com/SSpicha/RP2040-CRSF-to-USB-Gamepad),
then extended in [RP2040-CRSF-Gamepad-RS](https://github.com/SSpicha/RP2040-CRSF-Gamepad-RS)
(fork status fields, smoothing/cutoff/deadband, failsafe, hysteresis, expo
profiles, calibration wizard, presets, JSON map import/export, telemetry
history, Gamepad API test, demo mode, single-file build) and extracted into this
standalone repository in v0.3.0 with its git history preserved.

Licensed under the [MIT License](LICENSE). Third-party dependencies keep their own licenses — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
