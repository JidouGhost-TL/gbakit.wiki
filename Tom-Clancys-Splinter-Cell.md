# Tom Clancy's Splinter Cell

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AO4E-r0-86f373f3790d116f.html)** · **[Save Format Map](Tom-Clancys-Splinter-Cell-Save-map)**

- **Full Release Title:** Tom Clancy's Splinter Cell (USA) (En,Fr,Es)
- **Game Code / Family:** `AO4E` / `AO4`
- **Release Key:** `AO4E-r0-86f373f3790d116f`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AO4E-r0-86f373f3790d116f-boot.png) ![Loaded](screenshots/AO4E-r0-86f373f3790d116f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tom Clancy's Splinter Cell Save Map](Tom-Clancys-Splinter-Cell-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tom-clancys-splinter-cell/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `707` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 711,743 B (695.1 KiB) (8.48%) | 1,477 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 11,472 B (11.2 KiB) (0.14%) | 1 |
| **Unknown** | 7,665,393 B (7.31 MiB) (91.38%) | 1,316 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,794 |
| **Coverage %** | **8.62%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,559 / 2,794 (55.80%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (83 · 554,879 B (541.9 KiB)) · `gfx.gba-palette` (1,392 · 154,944 B (151.3 KiB)) · `audio.m4a-song-table` (1 · 1,728 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00700820` | 260,932 B (254.8 KiB) | `6.922` bits/B | 0 |
| `0x00690888` | 259,968 B (253.9 KiB) | `6.262` bits/B | 0 |
| `0x00654924` | 243,420 B (237.7 KiB) | `6.847` bits/B | 0 |
| `0x004C106C` | 217,828 B (212.7 KiB) | `5.826` bits/B | 0 |
| `0x00784028` | 212,704 B (207.7 KiB) | `6.548` bits/B | 0 |

- **Download Asset Map:** [`AO4E-r0-86f373f3790d116f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AO4E-r0-86f373f3790d116f.asset-map.json.gz) (172,353 B (168.3 KiB))

```sh
gzip -dk AO4E-r0-86f373f3790d116f.asset-map.json.gz && gbakit map verify rom.gba AO4E-r0-86f373f3790d116f.asset-map.json
gbakit assets export rom.gba --asset-map AO4E-r0-86f373f3790d116f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `413` · Huffman `0x13`: `12` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `34` relative `u32` TOCs · `276` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `pass code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x07a1c4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x07a248`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x07a240`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x07a29c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x07a1c0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x07a244`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x07a1bc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x07a24c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17fbf4`, `0x1c0bba`, `0x2622a6`, `0x2622c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
