# Super Puzzle Fighter II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZ8E-r0-194344d6cc2b03d7.html)** · **[Save Format Map](Super-Puzzle-Fighter-II-Save-map)**

- **Full Release Title:** Super Puzzle Fighter II (USA)
- **Game Code / Family:** `AZ8E` / `AZ8`
- **Release Key:** `AZ8E-r0-194344d6cc2b03d7`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AZ8E-r0-194344d6cc2b03d7-boot.png) ![Loaded](screenshots/AZ8E-r0-194344d6cc2b03d7-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Puzzle Fighter II Save Map](Super-Puzzle-Fighter-II-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-puzzle-fighter-ii/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `156` · RLE (`0x30`): `25` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AZ8E` (`AZ8E-r1-f962afeedbce54a6`, header family `AZ8`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,571,296 B (1.50 MiB) (18.73%) | 1,273 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 89,212 B (87.1 KiB) (1.06%) | 1 |
| **Unknown** | 6,728,100 B (6.42 MiB) (80.21%) | 1,213 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,487 |
| **Coverage %** | **19.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,263 / 2,487 (50.78%) | — |

- **Top Identified Formats:** `audio.logik-sample` (150 · 1,373,870 B (1.31 MiB)) · `gfx.gba-palette` (1,121 · 135,712 B (132.5 KiB)) · `compress.bios-huffman` (1 · 61,522 B (60.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00546708` | 699,392 B (683.0 KiB) | `2.867` bits/B | 0 |
| `0x002DD60C` | 432,564 B (422.4 KiB) | `7.258` bits/B | 0 |
| `0x004B807C` | 365,800 B (357.2 KiB) | `5.372` bits/B | 0 |
| `0x00491928` | 152,792 B (149.2 KiB) | `4.233` bits/B | 0 |
| `0x000E52D0` | 122,840 B (120.0 KiB) | `6.867` bits/B | 0 |

- **Download Asset Map:** [`AZ8E-r1-f962afeedbce54a6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZ8E-r1-f962afeedbce54a6.asset-map.json.gz) (153,587 B (150.0 KiB))

```sh
gzip -dk AZ8E-r1-f962afeedbce54a6.asset-map.json.gz && gbakit map verify rom.gba AZ8E-r1-f962afeedbce54a6.asset-map.json
gbakit assets export rom.gba --asset-map AZ8E-r1-f962afeedbce54a6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `1` `≥200`) · `176` relative `u32` TOCs · `362` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `secret code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11f606`, `0x155864`, `0x17fe54`, `0x2168ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
