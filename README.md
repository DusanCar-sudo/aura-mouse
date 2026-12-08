# Aura Mouse

Lightweight, native Rust (`eframe`/`egui`) utility for wireless mice (Xiaomi Mi Mouse3C, Bluetooth LE, and USB/2.4GHz mice) that lack companion software.

## Features
- **Live Wireless Battery %:** Reads Bluetooth LE battery telemetry on Windows (PnP `{104EA319-6EE2-4701-BD47-8DDBF425BBE5} 2`) and Linux (`bluetoothctl` + `swaymsg`), with an auto-refreshing radial battery gauge.
- **Pointer Speed & Zero-Lag Flat Tracking:** Adjust pointer speed (`1–20`), scroll wheel speed, natural scroll direction, and toggle flat (zero-acceleration) tracking.
- **Button Remapping:** Assign Side Back, Side Forward, Press Scroll Wheel (Middle Click), and Right Button to Copy, Paste, Enter, Browser Back/Forward, Volume Up/Down, App Menu, or Close Tab.
- **Pointer Styles:** Quick cursor size/visibility presets (`24px`, `36px`, `48px`, `64px` / High-Contrast Inverted on Windows).
- **10 Aura Circle Studio Themes:** Built-in dark and light studio themes.

## Build
- **Linux:** `cargo build --release` → `target/release/AURA-MOUSE`
- **Windows x64 (cross-compile):** `cargo build --release --target x86_64-pc-windows-gnu` → `target/x86_64-pc-windows-gnu/release/AURA-MOUSE.exe`

## License
MIT
