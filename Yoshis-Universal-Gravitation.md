# Yoshi's Universal Gravitation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/KYGP-r0-036017d870770c16.html)**

- **Full Release Title:** Yoshi's Universal Gravitation (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `KYGP` / `KYG`
- **Release Key:** `KYGP-r0-036017d870770c16`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/KYGP-r0-036017d870770c16-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `KYGE` (`KYGE-r0-0a65d4c44c4cb803`, header family `KYG`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 81,752 B (79.8 KiB) (0.97%) | 1,174 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,809,384 B (1.73 MiB) (21.57%) | 1 |
| **Unknown** | 6,497,472 B (6.20 MiB) (77.46%) | 1,021 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,196 |
| **Coverage %** | **22.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,333 / 2,196 (60.70%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,172 · 78,784 B (76.9 KiB)) · `audio.m4a-song-table` (1 · 2,776 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00540F4C` | 419,552 B (409.7 KiB) | `6.714` bits/B | 0 |
| `0x002B89A0` | 363,804 B (355.3 KiB) | `7.616` bits/B | 0 |
| `0x004C1A60` | 351,232 B (343.0 KiB) | `6.691` bits/B | 0 |
| `0x00078270` | 306,752 B (299.6 KiB) | `7.039` bits/B | 0 |
| `0x0034E4D0` | 162,404 B (158.6 KiB) | `6.750` bits/B | 0 |

- **Download Asset Map:** [`KYGE-r0-0a65d4c44c4cb803.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/KYGE-r0-0a65d4c44c4cb803.asset-map.json.gz) (142,360 B (139.0 KiB))

```sh
gzip -dk KYGE-r0-0a65d4c44c4cb803.asset-map.json.gz && gbakit map verify rom.gba KYGE-r0-0a65d4c44c4cb803.asset-map.json
gbakit assets export rom.gba --asset-map KYGE-r0-0a65d4c44c4cb803.asset-map.json -o out/
```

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
