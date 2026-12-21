# Changelog

## [0.3.0] — 2026-12-21

First release of the standalone **RP2040-CRSF-Companion** repository.

### Added
- Standalone repository extracted from `companion-web/` in
  [RP2040-CRSF-Gamepad-RS](https://github.com/SSpicha/RP2040-CRSF-Gamepad-RS)
  (git history preserved).
- GitHub Pages hosting at <https://sspicha.github.io/RP2040-CRSF-Companion/>,
  demo mode via `?demo=1`.
- Release workflow publishing the single-file `companion-app.html` and
  `SHA256SUMS.txt` for tags `v*`.
- MIT license, third-party notices, README with compatibility matrix and
  social preview.

### Changed
- Works as the shared Web Serial companion for both firmwares:
  - **C++ upstream** `RP2040-CRSF-to-USB-Gamepad` protocol `1.0` (bulk
    `app set map` requires v4.2.0+; fork-only settings are hidden, legacy
    `set smoothing` / `set cutoff` commands are used);
  - **Rust fork** `RP2040-CRSF-Gamepad-RS` protocol `0.2.0-fork` with the full
    feature set (failsafe/hold, button hysteresis, expo profiles, `app save`,
    factory reset).
- Updated subtitle, page metadata and the upstream mapping hint text for
  v4.2.0+ firmware compatibility.

### Included from 0.2.x (previous `companion-web/` in the Rust fork)
- Telemetry cards (24 upstream fields + fork extras), sparkline history,
  live gamepad preview (Mode 2 / Mode 1), Gamepad API HID test, channel bars.
- Mapping editor with calibration wizard, AETR/TAER presets, JSON map
  import/export, per-axis calibration and invert, 16 buttons with thresholds.
- Protocol `0.2.0-fork` detection, demo mode (`?demo=1`), keep-alive and
  stale-connection handling, 23 Node tests, single-file Vite build.
