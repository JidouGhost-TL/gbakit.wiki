# Activision Anthology

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAVE-r0-3848b99ff114cde1.html)** · **[Save Format Map](Activision-Anthology-Save-map)**

- **Full Release Title:** Activision Anthology (USA)
- **Game Code / Family:** `BAVE` / `BAV`
- **Release Key:** `BAVE-r0-3848b99ff114cde1`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BAVE-r0-3848b99ff114cde1-boot.png) ![Loaded](screenshots/BAVE-r0-3848b99ff114cde1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Activision Anthology Save Map](Activision-Anthology-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/activision-anthology/activision-anthology.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/activision-anthology/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `363` · RLE (`0x30`): `0` · Compressed Pointer Tables: `46` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,659,349 B (4.44 MiB) (55.54%) | 689 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 371,012 B (362.3 KiB) (4.42%) | 1 |
| **Unknown** | 3,358,247 B (3.20 MiB) (40.03%) | 620 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,310 |
| **Coverage %** | **59.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 674 / 1,310 (51.45%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (365 · 3,653,284 B (3.48 MiB)) · `audio.engine-sw-sample` (51 · 907,453 B (886.2 KiB)) · `gfx.gba-palette` (271 · 97,472 B (95.2 KiB)) · `rom.multiboot` (1 · 948 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00685BDC` | 1,178,336 B (1.12 MiB) | `5.179` bits/B | 1 |
| `0x00123D40` | 214,248 B (209.2 KiB) | `7.175` bits/B | 0 |
| `0x002639FE` | 67,686 B (66.1 KiB) | `6.322` bits/B | 0 |
| `0x000EBE20` | 63,396 B (61.9 KiB) | `5.780` bits/B | 0 |
| `0x001A55D8` | 54,352 B (53.1 KiB) | `7.195` bits/B | 0 |

- **Download Asset Map:** [`BAVE-r0-3848b99ff114cde1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BAVE-r0-3848b99ff114cde1.asset-map.json.gz) (72,607 B (70.9 KiB))

```sh
gzip -dk BAVE-r0-3848b99ff114cde1.asset-map.json.gz && gbakit map verify rom.gba BAVE-r0-3848b99ff114cde1.asset-map.json
gbakit assets export rom.gba --asset-map BAVE-r0-3848b99ff114cde1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,747` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `2` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `70` ROM pointer tables (`≥32` entries, `6` `≥200`) · `68` relative `u32` TOCs · `113` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x008e5c`, `0x016f24`, `0x016fa4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x017020`, `0x017084`, `0x0170f4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11115a`, `0x12179e`, `0x16bcb4`, `0x16bfd2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
