# Zatchbell! - Electric Arena

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4GE-r0-64f09e7100c57340.html)** · **[Save Format Map](Zatchbell-Electric-Arena-Save-map)**

- **Full Release Title:** Zatchbell! - Electric Arena (USA)
- **Game Code / Family:** `A4GE` / `A4G`
- **Release Key:** `A4GE-r0-64f09e7100c57340`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4GE-r0-64f09e7100c57340-boot.png) ![Loaded](screenshots/A4GE-r0-64f09e7100c57340-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0845ae62)
- **Button Sequence:** `UP, L, R, DOWN, L, R, L, LEFT, RIGHT, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0200093C` · **ROM Table Address:** `0x0845ae62`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A4GE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A4GE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A4GE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zatchbell! - Electric Arena Save Map](Zatchbell-Electric-Arena-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zatchbell-electric-arena/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `33` · RLE (`0x30`): `56` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,089,226 B (1.04 MiB) (12.98%) | 1,441 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 14,263 B (13.9 KiB) (0.17%) | 1 |
| **Unknown** | 7,285,119 B (6.95 MiB) (86.85%) | 1,373 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,815 |
| **Coverage %** | **13.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,531 / 2,815 (54.39%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (36 · 517,350 B (505.2 KiB)) · `gfx.gba-palette` (1,347 · 299,904 B (292.9 KiB)) · `compress.bios-rle` (56 · 270,804 B (264.5 KiB)) · `audio.m4a-song-table` (1 · 976 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00216914` | 351,692 B (343.4 KiB) | `6.966` bits/B | 0 |
| `0x007A39B0` | 247,376 B (241.6 KiB) | `0.027` bits/B | 8 |
| `0x00539404` | 215,108 B (210.1 KiB) | `4.361` bits/B | 0 |
| `0x006786B4` | 213,516 B (208.5 KiB) | `4.129` bits/B | 0 |
| `0x00289F28` | 195,432 B (190.9 KiB) | `6.829` bits/B | 0 |

- **Download Asset Map:** [`A4GE-r0-64f09e7100c57340.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4GE-r0-64f09e7100c57340.asset-map.json.gz) (163,684 B (159.8 KiB))

```sh
gzip -dk A4GE-r0-64f09e7100c57340.asset-map.json.gz && gbakit map verify rom.gba A4GE-r0-64f09e7100c57340.asset-map.json
gbakit assets export rom.gba --asset-map A4GE-r0-64f09e7100c57340.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`615` ASCII strings · `22` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `4` `≥200`) · `69` relative `u32` TOCs · `365` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0006f4`, `0x00073c`, `0x000990` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ab0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18158c`, `0x1817d0`, `0x1f8a94`, `0x208ede`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
