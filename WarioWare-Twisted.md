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

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 197,482 B (192.9 KiB) (1.18%) | 1,672 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,491,860 B (1.42 MiB) (8.89%) | 1 |
| **Unknown** | 15,087,874 B (14.39 MiB) (89.93%) | 1,536 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,209 |
| **Coverage %** | **10.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,802 / 3,209 (56.15%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,669 · 148,448 B (145.0 KiB)) · `audio.m4a-song-table` (1 · 25,072 B (24.5 KiB)) · `compress.bios-huffman` (1 · 23,770 B (23.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x008C6D4C` | 6,082,336 B (5.80 MiB) | `6.718` bits/B | 0 |
| `0x006F1374` | 764,576 B (746.7 KiB) | `7.380` bits/B | 0 |
| `0x00634D7C` | 514,916 B (502.8 KiB) | `7.202` bits/B | 0 |
| `0x002C3C90` | 410,728 B (401.1 KiB) | `7.465` bits/B | 0 |
| `0x005C7F70` | 271,032 B (264.7 KiB) | `7.494` bits/B | 0 |

- **Download Asset Map:** [`RZWE-r0-ee1f05e0dde1ca1c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/RZWE-r0-ee1f05e0dde1ca1c.asset-map.json.gz) (188,815 B (184.4 KiB))

```sh
gzip -dk RZWE-r0-ee1f05e0dde1ca1c.asset-map.json.gz && gbakit map verify rom.gba RZWE-r0-ee1f05e0dde1ca1c.asset-map.json
gbakit assets export rom.gba --asset-map RZWE-r0-ee1f05e0dde1ca1c.asset-map.json -o out/
```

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
