# 2 Games in 1 - Sonic Pinball Party + Columns Crown

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BW8P-r0-8a934c3a58f9483f.html)**

- **Full Release Title:** 2 Games in 1 - Sonic Pinball Party + Columns Crown (Europe) (En,Ja,Fr,De,Es,It+En)
- **Game Code / Family:** `BW8P` / `BW8`
- **Release Key:** `BW8P-r0-8a934c3a58f9483f`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BW8P-r0-8a934c3a58f9483f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080c6ddc)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000212` · **ROM Table Address:** `0x080c6ddc`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BW8P
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BW8P_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BW8P_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `303` · RLE (`0x30`): `2` · Compressed Pointer Tables: `6` · SDK Save Tags: `FLASH512_V133`, `FLASH512_V133`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,723,400 B (1.64 MiB) (10.27%) | 1,491 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,145 B (4.0 KiB) (0.02%) | 1 |
| **Unknown** | 15,049,671 B (14.35 MiB) (89.70%) | 1,299 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,791 |
| **Coverage %** | **10.30%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,571 / 2,791 (56.29%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (270 · 1,148,664 B (1.10 MiB)) · `rom.multiboot` (3 · 358,352 B (350.0 KiB)) · `gfx.gba-palette` (1,216 · 214,592 B (209.6 KiB)) · `audio.m4a-song-table` (1 · 1,600 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00A61214` | 1,798,396 B (1.72 MiB) | `2.693` bits/B | 0 |
| `0x00DF77A8` | 872,284 B (851.8 KiB) | `6.487` bits/B | 0 |
| `0x00ECEE30` | 718,508 B (701.7 KiB) | `6.550` bits/B | 0 |
| `0x00C18330` | 654,532 B (639.2 KiB) | `2.990` bits/B | 0 |
| `0x00D62344` | 611,396 B (597.1 KiB) | `6.264` bits/B | 0 |

- **Download Asset Map:** [`BW8P-r0-8a934c3a58f9483f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BW8P-r0-8a934c3a58f9483f.asset-map.json.gz) (170,949 B (166.9 KiB))

```sh
gzip -dk BW8P-r0-8a934c3a58f9483f.asset-map.json.gz && gbakit map verify rom.gba BW8P-r0-8a934c3a58f9483f.asset-map.json
gbakit assets export rom.gba --asset-map BW8P-r0-8a934c3a58f9483f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`151` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `10` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `7` `≥200`) · `18` relative `u32` TOCs · `251` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bc7f8`, `0x0bc87c`, `0x0bc950` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bcbf8`, `0x0bcddc`, `0x0bce40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bffca`, `0x144000`, `0x175984`, `0x1a45ce` · ARM SWI 0x25 (`0xEF000025`): `0xa46204`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
