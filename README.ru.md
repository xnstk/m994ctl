[English](README.md) | **Русский**

# Конфигуратор Redragon M994 для Linux (m994ctl + m994gui)

Нативный конфигуратор для мыши Redragon M994 (PixArt PAW3395) под Linux (прямой hidraw без Wine).

## Поддерживаемые устройства
- 2.4G ресивер: 25a7:fa7c
- USB кабель: 25a7:fa7b

## Установка
- **Arch Linux:** Скачайте `m994ctl-0.1.1-1-x86_64.pkg.tar.zst` из Releases и выполните `sudo pacman -U m994ctl-*.pkg.tar.zst`
- **Любой Linux (Ubuntu/Debian/Fedora/SteamOS):** Скачайте `m994ctl-linux-x86_64.tar.gz` из Releases, распакуйте и выполните `sudo ./install.sh`
- **Сборка из исходников:** `cargo build --release --locked`

## Лицензия
MIT License (c) 2026 xnstk
