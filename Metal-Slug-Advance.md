# Metal Slug Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSME-r0-32e9771d05e6b88a.html)**

- **Full Release Title:** Metal Slug Advance (USA)
- **Game Code / Family:** `BSME` / `BSM`
- **Release Key:** `BSME-r0-32e9771d05e6b88a`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BSME-r0-32e9771d05e6b88a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x083d0f28)
- **Button Sequence:** `A, A, RIGHT, LEFT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000232` · **ROM Table Address:** `0x083d0f28`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BSME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BSME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BSME_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,744,868 B (7.39 MiB) (92.33%) | 265 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 643,740 B (628.7 KiB) (7.67%) | 216 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 481 |
| **Coverage %** | **92.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 282 / 481 (58.63%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,717,804 B (7.36 MiB)) · `gfx.gba-palette` (262 · 25,664 B (25.1 KiB)) · `audio.m4a-song-table` (1 · 1,208 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00031924` | 123,612 B (120.7 KiB) | `6.323` bits/B | 0 |
| `0x00013930` | 77,888 B (76.1 KiB) | `6.399` bits/B | 0 |
| `0x0004FC20` | 67,384 B (65.8 KiB) | `6.394` bits/B | 0 |
| `0x00026990` | 44,916 B (43.9 KiB) | `6.505` bits/B | 0 |
| `0x000618A4` | 40,692 B (39.7 KiB) | `6.526` bits/B | 1 |

- **Download Asset Map:** [`BSME-r0-32e9771d05e6b88a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSME-r0-32e9771d05e6b88a.asset-map.json.gz) (31,787 B (31.0 KiB))

```sh
gzip -dk BSME-r0-32e9771d05e6b88a.asset-map.json.gz && gbakit map verify rom.gba BSME-r0-32e9771d05e6b88a.asset-map.json
gbakit assets export rom.gba --asset-map BSME-r0-32e9771d05e6b88a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`34` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `11` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `80` ROM pointer tables (`≥32` entries, `14` `≥200`) · `30` relative `u32` TOCs · `352` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d957a`, `0x16ae32`, `0x1982f6`, `0x19a126`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
