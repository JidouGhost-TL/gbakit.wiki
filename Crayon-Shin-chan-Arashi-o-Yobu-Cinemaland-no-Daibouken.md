# Crayon Shin-chan - Arashi o Yobu Cinemaland no Daibouken!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKCJ-r0-68398055267634e5.html)**

- **Full Release Title:** Crayon Shin-chan - Arashi o Yobu Cinemaland no Daibouken! (Japan)
- **Game Code / Family:** `BKCJ` / `BKC`
- **Release Key:** `BKCJ-r0-68398055267634e5`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BKCJ-r0-68398055267634e5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x084a4eb4)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, B, A, R, L, UP, DOWN, LEFT, RIGHT, B, A, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030029BA` · **ROM Table Address:** `0x084a4eb4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BKCJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BKCJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BKCJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `142` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 208,101 B (203.2 KiB) (1.24%) | 1,569 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 221,920 B (216.7 KiB) (1.32%) | 1 |
| **Unknown** | 16,347,195 B (15.59 MiB) (97.44%) | 1,502 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,072 |
| **Coverage %** | **2.56%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,605 / 3,072 (52.25%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,564 · 123,968 B (121.1 KiB)) · `compress.bios-rle` (2 · 80,899 B (79.0 KiB)) · `audio.m4a-song-table` (1 · 2,488 B (2.4 KiB)) · `compress.bios-huffman` (1 · 554 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002818A8` | 1,728,088 B (1.65 MiB) | `6.681` bits/B | 0 |
| `0x00730CD8` | 753,744 B (736.1 KiB) | `3.775` bits/B | 0 |
| `0x00AA0620` | 697,344 B (681.0 KiB) | `3.202` bits/B | 0 |
| `0x00610464` | 559,260 B (546.2 KiB) | `3.435` bits/B | 0 |
| `0x001C3F5C` | 520,664 B (508.5 KiB) | `6.781` bits/B | 0 |

- **Download Asset Map:** [`BKCJ-r0-68398055267634e5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKCJ-r0-68398055267634e5.asset-map.json.gz) (173,357 B (169.3 KiB))

```sh
gzip -dk BKCJ-r0-68398055267634e5.asset-map.json.gz && gbakit map verify rom.gba BKCJ-r0-68398055267634e5.asset-map.json
gbakit assets export rom.gba --asset-map BKCJ-r0-68398055267634e5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`41` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `3` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `86` ROM pointer tables (`≥32` entries, `4` `≥200`) · `40` relative `u32` TOCs · `305` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001750`, `0x00185c`, `0x001920` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001374`, `0x001c9c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x165c62`, `0x2ab330`, `0x310a06`, `0x372d1a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
