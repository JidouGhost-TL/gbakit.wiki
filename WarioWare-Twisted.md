# WarioWare - Twisted!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/RZWE-r0-ee1f05e0dde1ca1c.html)** · **[Save Format Map](WarioWare-Twisted-Save-map)**

- **Full Release Title:** WarioWare - Twisted! (USA, Australia)
- **Game Code / Family:** `RZWE` / `RZW`
- **Release Key:** `RZWE-r0-ee1f05e0dde1ca1c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/RZWE-r0-ee1f05e0dde1ca1c-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[WarioWare - Twisted! Save Map](WarioWare-Twisted-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/warioware-twisted/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`39` ASCII strings · `35` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `2` `≥200`) · `10` relative `u32` TOCs · `294` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor, 🎯 Tilt / Gyro Sensor
- **Cartridge Rumble Motor:** `built_in_vibration_motor` actuated by `bit_3 (0x08 on GPIO_PORT_DATA)`
- **Gyro Sensor:** `piezoelectric_angular_rate_gyro_nec_tokin` via `cartridge_gpio_ad7466`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xd0eb98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x19fc58`, `0x208f3e`, `0x21327c`, `0x2228d6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
