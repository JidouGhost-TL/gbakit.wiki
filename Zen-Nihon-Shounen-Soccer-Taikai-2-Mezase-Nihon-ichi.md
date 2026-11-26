# Zen-Nihon Shounen Soccer Taikai 2 - Mezase Nihon-ichi!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2ZJ-r0-852cf4b7c03c4590.html)**

- **Full Release Title:** Zen-Nihon Shounen Soccer Taikai 2 - Mezase Nihon-ichi! (Japan)
- **Game Code / Family:** `A2ZJ` / `A2Z`
- **Release Key:** `A2ZJ-r0-852cf4b7c03c4590`
- **Engine / SDK Community:** `comm-059`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A2ZJ-r0-852cf4b7c03c4590-boot.png) ![Live VRAM Tiles](screenshots/A2ZJ-r0-852cf4b7c03c4590-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080815d8)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030008FB` · **ROM Table Address:** `0x080815d8`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A2ZJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A2ZJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A2ZJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`
- **Live mGBA VRAM/PRAM Probe (600f):** `1000` non-zero tiles · `20` active palettes · VRAM ROM matches: `66/89` · PRAM ROM matches: `0/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 146,192 B (142.8 KiB) (1.74%) | 769 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,331,144 B (1.27 MiB) (15.87%) | 1 |
| **Unknown** | 6,911,272 B (6.59 MiB) (82.39%) | 736 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,506 |
| **Coverage %** | **17.61%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 804 / 1,506 (53.39%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (767 · 145,024 B (141.6 KiB)) · `audio.m4a-song-table` (1 · 976 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0026004C` | 532,348 B (519.9 KiB) | `2.591` bits/B | 0 |
| `0x00550020` | 466,784 B (455.8 KiB) | `1.485` bits/B | 0 |
| `0x00464618` | 451,808 B (441.2 KiB) | `0.780` bits/B | 0 |
| `0x002158B8` | 305,012 B (297.9 KiB) | `2.520` bits/B | 1 |
| `0x006410D0` | 195,716 B (191.1 KiB) | `6.596` bits/B | 0 |

- **Download Asset Map:** [`A2ZJ-r0-852cf4b7c03c4590.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2ZJ-r0-852cf4b7c03c4590.asset-map.json.gz) (95,031 B (92.8 KiB))

```sh
gzip -dk A2ZJ-r0-852cf4b7c03c4590.asset-map.json.gz && gbakit map verify rom.gba A2ZJ-r0-852cf4b7c03c4590.asset-map.json
gbakit assets export rom.gba --asset-map A2ZJ-r0-852cf4b7c03c4590.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`14` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `107` ROM pointer tables (`≥32` entries, `7` `≥200`) · `14` relative `u32` TOCs · `338` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0033c4`, `0x003444`, `0x003470` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0037e4`, `0x1b68fc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x158802`, `0x60a812`, `0x661680`, `0x66779a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
