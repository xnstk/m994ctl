**English** | [Русский](README.ru.md)

# Redragon M994 3-Mode Configurator for Linux (`m994ctl` + `m994gui`)

Native Rust configurator (GUI + CLI) for the **Redragon M994 3-Mode Wireless Gaming Mouse (PixArt PAW3395)** over `/dev/hidraw*` — no Wine/Proton needed.

## Supported Devices
- **2.4G Wireless Receiver:** `25a7:fa7c`
- **USB Wired:** `25a7:fa7b`

## Features
- **GUI (`m994gui`)** (`eframe/egui`, Wayland & X11, 5 themes) + **CLI (`m994ctl`)**
- **Sensor:** up to 8 DPI stages (`50-26000`, X/Y), polling `125-1000 Hz`, LOD, Debounce, Motion Sync, Angle Snapping, Ripple Control
- **RGB Wheel:** hardware modes + battery indicator & rainbow software effects
- **Buttons & Macros:** remap 6 buttons, LMB/RMB auto-clicker (~62-63 CPS), EEPROM macros (`0x0300+`)
- **25ms libinput fix:** built-in toggle for `/etc/libinput/local-overrides.quirks`

## Install
- **Arch Linux:** `sudo pacman -U m994ctl-*.pkg.tar.zst` (from Releases)
- **Any Linux:** extract `m994ctl-linux-x86_64.tar.gz` and run `sudo ./install.sh`
- **Build:** `cargo build --release --locked`

> MIT License. Tested on Arch Linux + Hyprland (`25a7:fa7c`).
