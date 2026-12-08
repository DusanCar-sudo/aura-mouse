# Aura Mouse — Handoff

## What it is
Standalone Rust + `eframe`/`egui` desktop utility for wireless mice (e.g. Xiaomi Mi Mouse3C, USB/2.4GHz mice) that lack companion software:
- Live wireless battery percentage (Windows: PnP Bluetooth property `{104EA319-6EE2-4701-BD47-8DDBF425BBE5} 2`; Linux: `bluetoothctl info` + `swaymsg -t get_inputs`).
- Pointer speed (`1–20`), scroll speed, pointer acceleration toggle (flat vs adaptive), left/right button swap, and pointer size/style presets.
- Settings persistence at `~/.aura/aura-mouse.json`.

## Repository layout
- `src/main.rs` — Standalone `AURA-MOUSE` application window.
- `src/mouse.rs` — Cross-platform mouse detection, battery polling, settings apply (Windows `SystemParametersInfo` / Linux `swaymsg`), and UI panel.
- `src/theme.rs` — Aura Circle Studio theme & widgets.
- `assets/mark.png` — Aura mark icon.
- `packaging/installer.nsi` — Windows NSIS installer script.

## Build
- Linux: `cargo build --release` (binary: `target/release/AURA-MOUSE`)
- Windows x64 (cross-compile): `cargo build --release --target x86_64-pc-windows-gnu` (binary: `target/x86_64-pc-windows-gnu/release/AURA-MOUSE.exe`)
