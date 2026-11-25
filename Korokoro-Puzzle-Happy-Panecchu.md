# Korokoro Puzzle - Happy Panecchu!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/KHPJ-r0-ddc4bc2724cffb03.html)**

- **Full Release Title:** Korokoro Puzzle - Happy Panecchu! (Japan)
- **Game Code / Family:** `KHPJ` / `KHP`
- **Release Key:** `KHPJ-r0-ddc4bc2724cffb03`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/KHPJ-r0-ddc4bc2724cffb03-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`1` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `8` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `152` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 🎯 Tilt / Gyro Sensor
- **Tilt Accelerometer:** `rohm_bu3668k_accelerometer` (`0x0E008000 (write 0x55 sample start)`, `0x0E008100 (write 0xAA sample start)`, `0x0E008200 (read X low)`, `0x0E008300 (read X high / ready flag)`, `0x0E008400 (read Y low)`, `0x0E008500 (read Y high)`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05529c`, `0x05589c`, `0x055b98` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x055830`, `0x319f08`, `0x319f60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0fde80`, `0x11018c`, `0x112660`, `0x12c436`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
