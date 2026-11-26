# LEGO Star Wars II - The Original Trilogy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BL7E-r0-74b44acfe3b55d4f.html)** · **[Save Format Map](LEGO-Star-Wars-II-The-Original-Trilogy-Save-map)**

- **Full Release Title:** LEGO Star Wars II - The Original Trilogy (USA)
- **Game Code / Family:** `BL7E` / `BL7`
- **Release Key:** `BL7E-r0-74b44acfe3b55d4f`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BL7E-r0-74b44acfe3b55d4f-boot.png) ![Loaded](screenshots/BL7E-r0-74b44acfe3b55d4f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[LEGO Star Wars II - The Original Trilogy Save Map](LEGO-Star-Wars-II-The-Original-Trilogy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lego-star-wars-ii-the-original-trilogy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `591` · RLE (`0x30`): `178` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,554,406 B (2.44 MiB) (15.23%) | 3,227 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 266,103 B (259.9 KiB) (1.59%) | 1 |
| **Unknown** | 13,956,707 B (13.31 MiB) (83.19%) | 3,077 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,305 |
| **Coverage %** | **16.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,477 / 6,305 (55.15%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (302 · 2,401,140 B (2.29 MiB)) · `gfx.gba-palette` (2,795 · 121,600 B (118.8 KiB)) · `compress.bios-huffman` (1 · 24,540 B (24.0 KiB)) · `compress.bios-rle` (31 · 3,553 B (3.5 KiB)) · `compress.bios-lz77` (97 · 3,381 B (3.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00CCC028` | 299,176 B (292.2 KiB) | `7.922` bits/B | 0 |
| `0x00A5DA94` | 267,060 B (260.8 KiB) | `7.861` bits/B | 0 |
| `0x00D1DA04` | 260,108 B (254.0 KiB) | `7.930` bits/B | 0 |
| `0x00D70608` | 254,988 B (249.0 KiB) | `7.936` bits/B | 0 |
| `0x00B85680` | 224,360 B (219.1 KiB) | `7.932` bits/B | 0 |

- **Download Asset Map:** [`BL7E-r0-74b44acfe3b55d4f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BL7E-r0-74b44acfe3b55d4f.asset-map.json.gz) (357,576 B (349.2 KiB))

```sh
gzip -dk BL7E-r0-74b44acfe3b55d4f.asset-map.json.gz && gbakit map verify rom.gba BL7E-r0-74b44acfe3b55d4f.asset-map.json
gbakit assets export rom.gba --asset-map BL7E-r0-74b44acfe3b55d4f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`250` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `2` `≥200`) · `22` relative `u32` TOCs · `138` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0de9a4`, `0x0f1ae6`, `0x0f1b92`, `0x128812`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
