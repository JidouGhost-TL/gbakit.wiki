# Bratz

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2RE-r0-fb4811eac43aa876.html)** · **[Save Format Map](Bratz-Save-map)**

- **Full Release Title:** Bratz (USA) (En,Fr,Es)
- **Game Code / Family:** `A2RE` / `A2R`
- **Release Key:** `A2RE-r0-fb4811eac43aa876`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2RE-r0-fb4811eac43aa876-boot.png) ![Live VRAM Tiles](screenshots/A2RE-r0-fb4811eac43aa876-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bratz Save Map](Bratz-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bratz/bratz.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bratz/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `381` · RLE (`0x30`): `661` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `2048` non-zero tiles · `1` active palettes · VRAM ROM matches: `0/255` · PRAM ROM matches: `0/0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 38,535 B (37.6 KiB) (0.92%) | 258 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 6,244 B (6.1 KiB) (0.15%) | 1 |
| **Unknown** | 4,149,525 B (3.96 MiB) (98.93%) | 248 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 507 |
| **Coverage %** | **1.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 257 / 507 (50.69%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (241 · 20,672 B (20.2 KiB)) · `compress.bios-lz77` (12 · 8,940 B (8.7 KiB)) · `compress.bios-huffman` (2 · 7,362 B (7.2 KiB)) · `compress.bios-rle` (2 · 1,369 B (1.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0008366A` | 1,230,778 B (1.17 MiB) | `7.994` bits/B | 0 |
| `0x00250B60` | 923,856 B (902.2 KiB) | `7.177` bits/B | 0 |
| `0x001B0DC7` | 654,713 B (639.4 KiB) | `7.141` bits/B | 0 |
| `0x00348C50` | 574,432 B (561.0 KiB) | `6.642` bits/B | 0 |
| `0x00060CD4` | 131,380 B (128.3 KiB) | `6.643` bits/B | 0 |

- **Download Asset Map:** [`A2RE-r0-fb4811eac43aa876.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2RE-r0-fb4811eac43aa876.asset-map.json.gz) (32,333 B (31.6 KiB))

```sh
gzip -dk A2RE-r0-fb4811eac43aa876.asset-map.json.gz && gbakit map verify rom.gba A2RE-r0-fb4811eac43aa876.asset-map.json
gbakit assets export rom.gba --asset-map A2RE-r0-fb4811eac43aa876.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`449` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `63` · Huffman `0x13`: `16` · RLE `0x14/15`: `35`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `0` `≥200`) · `69` relative `u32` TOCs · `115` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3f9860`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3f98ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0966f6`, `0x0cc9e0`, `0x0f84fe`, `0x0fc6c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
