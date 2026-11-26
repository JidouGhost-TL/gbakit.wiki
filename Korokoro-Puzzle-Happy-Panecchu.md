# Korokoro Puzzle - Happy Panecchu!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/KHPJ-r0-ddc4bc2724cffb03.html)**

- **Full Release Title:** Korokoro Puzzle - Happy Panecchu! (Japan)
- **Game Code / Family:** `KHPJ` / `KHP`
- **Release Key:** `KHPJ-r0-ddc4bc2724cffb03`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/KHPJ-r0-ddc4bc2724cffb03-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 125,085 B (122.2 KiB) (2.98%) | 406 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 196,752 B (192.1 KiB) (4.69%) | 1 |
| **Unknown** | 3,872,467 B (3.69 MiB) (92.33%) | 385 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 792 |
| **Coverage %** | **7.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 435 / 792 (54.92%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (403 · 122,816 B (119.9 KiB)) · `audio.m4a-song-table` (1 · 1,600 B (1.6 KiB)) · `compress.bios-lz77` (1 · 477 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00335488` | 536,868 B (524.3 KiB) | `7.176` bits/B | 0 |
| `0x002930BC` | 458,608 B (447.9 KiB) | `6.100` bits/B | 1 |
| `0x0020BE90` | 408,580 B (399.0 KiB) | `6.533` bits/B | 0 |
| `0x00103230` | 383,576 B (374.6 KiB) | `6.501` bits/B | 0 |
| `0x001C37AC` | 274,784 B (268.3 KiB) | `6.968` bits/B | 0 |

- **Download Asset Map:** [`KHPJ-r0-ddc4bc2724cffb03.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/KHPJ-r0-ddc4bc2724cffb03.asset-map.json.gz) (51,486 B (50.3 KiB))

```sh
gzip -dk KHPJ-r0-ddc4bc2724cffb03.asset-map.json.gz && gbakit map verify rom.gba KHPJ-r0-ddc4bc2724cffb03.asset-map.json
gbakit assets export rom.gba --asset-map KHPJ-r0-ddc4bc2724cffb03.asset-map.json -o out/
```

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
