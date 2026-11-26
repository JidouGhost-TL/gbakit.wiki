# SSX Tricky

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXYE-r0-21465c75f93d5c92.html)** · **[Save Format Map](SSX-Tricky-Save-map)**

- **Full Release Title:** SSX Tricky (USA, Europe) (En,Fr,De)
- **Game Code / Family:** `AXYE` / `AXY`
- **Release Key:** `AXYE-r0-21465c75f93d5c92`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AXYE-r0-21465c75f93d5c92-boot.png) ![Loaded](screenshots/AXYE-r0-21465c75f93d5c92-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[SSX Tricky Save Map](SSX-Tricky-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ssx-tricky/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 610,432 B (596.1 KiB) (7.28%) | 272 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,716 B (3.6 KiB) (0.04%) | 1 |
| **Unknown** | 7,774,460 B (7.41 MiB) (92.68%) | 266 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 539 |
| **Coverage %** | **7.32%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 276 / 539 (51.21%) | — |

- **Top Identified Formats:** `video.mobiclip-v1` (1 · 544,960 B (532.2 KiB)) · `gfx.gba-palette` (270 · 65,280 B (63.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00651A48` | 1,212,252 B (1.16 MiB) | `7.151` bits/B | 0 |
| `0x002EA400` | 746,068 B (728.6 KiB) | `6.786` bits/B | 0 |
| `0x001F0E20` | 651,736 B (636.5 KiB) | `6.771` bits/B | 0 |
| `0x003A0674` | 428,236 B (418.2 KiB) | `7.091` bits/B | 0 |
| `0x00290018` | 369,128 B (360.5 KiB) | `6.722` bits/B | 0 |

- **Download Asset Map:** [`AXYE-r0-21465c75f93d5c92.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AXYE-r0-21465c75f93d5c92.asset-map.json.gz) (33,526 B (32.7 KiB))

```sh
gzip -dk AXYE-r0-21465c75f93d5c92.asset-map.json.gz && gbakit map verify rom.gba AXYE-r0-21465c75f93d5c92.asset-map.json
gbakit assets export rom.gba --asset-map AXYE-r0-21465c75f93d5c92.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `70` · LZ77 `0x11/12`: `104` · Huffman `0x13`: `8` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `1` `≥200`) · `8` relative `u32` TOCs · `266` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x064b5c`, `0x06baa8`, `0x0873b0`, `0x0bc6d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
