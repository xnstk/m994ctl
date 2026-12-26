**English** | [Русский](README.ru.md)

# Redragon M994 3-Mode Configurator for Linux (m994ctl + m994gui)

Native Rust configurator (GUI + CLI) for the Redragon M994 (PixArt PAW3395) mouse on Linux via hidraw.

## Supported Devices
- 2.4G Dongle: 25a7:fa7c
- USB Wired: 25a7:fa7b

## Installation
- **Arch Linux:** Download `m994ctl-0.1.1-1-x86_64.pkg.tar.zst` from Releases and run `sudo pacman -U m994ctl-*.pkg.tar.zst`
- **Any Linux (Ubuntu/Debian/Fedora/SteamOS):** Download `m994ctl-linux-x86_64.tar.gz` from Releases, extract and run `sudo ./install.sh`
- **Build:** `cargo build --release --locked`

## License
MIT License (c) 2026 xnstk
