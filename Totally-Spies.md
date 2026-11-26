# Totally Spies!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTUE-r0-86e3b9d899afad71.html)** · **[Save Format Map](Totally-Spies-Save-map)**

- **Full Release Title:** Totally Spies! (USA)
- **Game Code / Family:** `BTUE` / `BTU`
- **Release Key:** `BTUE-r0-86e3b9d899afad71`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTUE-r0-86e3b9d899afad71-boot.png) ![Loaded](screenshots/BTUE-r0-86e3b9d899afad71-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Totally Spies! Save Map](Totally-Spies-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/totally-spies/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 28,405 B (27.7 KiB) (0.34%) | 214 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 75,792 B (74.0 KiB) (0.90%) | 1 |
| **Unknown** | 8,284,411 B (7.90 MiB) (98.76%) | 213 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 428 |
| **Coverage %** | **1.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 221 / 428 (51.64%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (208 · 24,896 B (24.3 KiB)) · `compress.bios-huffman` (1 · 2,350 B (2.3 KiB)) · `compress.bios-lz77` (1 · 679 B) · `audio.krawall-sample` (3 · 288 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00685340` | 1,456,524 B (1.39 MiB) | `7.823` bits/B | 0 |
| `0x002E5E20` | 895,620 B (874.6 KiB) | `7.891` bits/B | 0 |
| `0x000D1234` | 352,832 B (344.6 KiB) | `6.458` bits/B | 0 |
| `0x0029343C` | 338,372 B (330.4 KiB) | `7.807` bits/B | 0 |
| `0x00030AE0` | 326,980 B (319.3 KiB) | `6.141` bits/B | 0 |

- **Download Asset Map:** [`BTUE-r0-86e3b9d899afad71.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTUE-r0-86e3b9d899afad71.asset-map.json.gz) (28,161 B (27.5 KiB))

```sh
gzip -dk BTUE-r0-86e3b9d899afad71.asset-map.json.gz && gbakit map verify rom.gba BTUE-r0-86e3b9d899afad71.asset-map.json
gbakit assets export rom.gba --asset-map BTUE-r0-86e3b9d899afad71.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,640` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `0` `≥200`) · `82` relative `u32` TOCs · `115` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `wrong password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x261c14`, `0x261d50`, `0x262110` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x2623bc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2694a8`, `0x2694ea`, `0x2695e2`, `0x26a5e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
