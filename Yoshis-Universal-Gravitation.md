# Yoshi's Universal Gravitation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/KYGP-r0-036017d870770c16.html)**

- **Full Release Title:** Yoshi's Universal Gravitation (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `KYGP` / `KYG`
- **Release Key:** `KYGP-r0-036017d870770c16`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/KYGP-r0-036017d870770c16-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `2` `≥200`) · `7` relative `u32` TOCs · `84` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 🎯 Tilt / Gyro Sensor
- **Tilt Accelerometer:** `rohm_bu3668k_accelerometer` (`0x0E008000 (write 0x55 sample start)`, `0x0E008100 (write 0xAA sample start)`, `0x0E008200 (read X low)`, `0x0E008300 (read X high / ready flag)`, `0x0E008400 (read Y low)`, `0x0E008500 (read Y high)`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2cb3a4`, `0x30a0e4`, `0x33340e`, `0x33ce90`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
