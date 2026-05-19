[![Archimedes Trust Report — VERIFIED 92/100](https://img.shields.io/badge/Archimedes_Trust-VERIFIED_92%2F100-10B981?style=flat-square)](https://archimedes.market/assets/aaaa27e8-9d37-4e85-abb9-2492c8b8dee7)

> Verified asset on [**Archimedes Market**](https://archimedes.market). View the full 4-dimension Trust Report (security · quality · license · complexity) and the curated catalog on the [asset page](https://archimedes.market/assets/aaaa27e8-9d37-4e85-abb9-2492c8b8dee7).

---

# KiCad ESP32 Symbol + Footprint Library

KiCad 8.x library covering 5 production-grade ESP32 modules with schematic symbols, PCB footprints, and a worked breakout-board example. Built against Espressif's official footprint specs and verified against the public reference designs.

## Modules covered

| Symbol | Module | Notes |
|--------|--------|-------|
| `ESP32-WROOM-32E` | ESP32-WROOM-32E | Dual-core, classic Wi-Fi/BT, on-module antenna |
| `ESP32-WROOM-32UE` | ESP32-WROOM-32UE | Same as 32E but IPEX/UFL connector for external antenna |
| `ESP32-S3-WROOM-1` | ESP32-S3-WROOM-1 | USB-OTG, vector AI accelerator, 8MB PSRAM variant |
| `ESP32-C3-MINI-1` | ESP32-C3-MINI-1 | Single-core RISC-V, low-cost BLE+Wi-Fi |
| `ESP32-C6-MINI-1` | ESP32-C6-MINI-1 | Wi-Fi 6, BLE 5.3, Thread/Matter-ready |

## Installation

1. In KiCad → `Preferences` → `Manage Symbol Libraries` → `Add` → select `archimedes_esp32.kicad_sym`.
2. `Preferences` → `Manage Footprint Libraries` → `Add` → select `archimedes_esp32.pretty/`.
3. (Optional) `Preferences` → `Manage 3D Models` → add the `3d-models/` directory.

## Footprint design notes

- All footprints follow Espressif's recommended land patterns from the latest datasheet revisions (2025-Q1).
- Castellated edge pads are designed to IPC-7351B "Most" density (1.0× nominal). Tighten to "Least" if board space is critical.
- Antenna keepouts are drawn on `F.CrtYd` and `Eco1.User`. Do **not** route copper underneath the antenna patch.
- USB pads for S3/C3 follow USB-IF spacing — differential pair on layer 1 only, no via stitching within the connector body.

## Worked example

`examples/wroom32_breakout.kicad_sch` is a full breakout board: USB-C → CP2102N USB-UART → ESP32-WROOM-32E with boot button, EN reset, 5V→3.3V LDO, status LED. It compiles cleanly against this library — open the project to confirm before relying on the library for your own design.

## Verification

Every footprint was verified against the official Espressif datasheet land pattern table and re-checked in KiCad's `Tools → Calculator → Track Width / Crosstalk` for the digital signaling pins. The 40MHz crystal load capacitor values in the example match Espressif's reference (10pF for the bundled 40MHz, NDK NX2016SA).

## License

MIT. Re-distribute the library files in derivative designs without attribution; if you redistribute the *library* itself, please keep the LICENSE in place.
