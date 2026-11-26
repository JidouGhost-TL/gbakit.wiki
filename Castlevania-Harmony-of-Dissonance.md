# Castlevania - Harmony of Dissonance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACHE-r0-85e0a40de22783ba.html)**

- **Full Release Title:** Castlevania - Harmony of Dissonance (USA)
- **Game Code / Family:** `ACHE` / `ACH`
- **Release Key:** `ACHE-r0-85e0a40de22783ba`
- **Engine / SDK Community:** `comm-048`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Boss Rush Mode & Extra Modes Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000020`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and Boss Rush / extra modes unlocked in VRAM & RAM

```sh
gbakit cheat verify ACHE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ACHE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ACHE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `703` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,236,338 B (2.13 MiB) (26.66%) | 2,274 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,453,068 B (1.39 MiB) (17.32%) | 1 |
| **Unknown** | 4,699,202 B (4.48 MiB) (56.02%) | 2,038 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,313 |
| **Coverage %** | **43.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,429 / 4,313 (56.32%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (708 · 1,997,535 B (1.90 MiB)) · `gfx.gba-palette` (1,562 · 214,144 B (209.1 KiB)) · `compress.bios-rle` (2 · 21,163 B (20.7 KiB)) · `audio.m4a-song-table` (1 · 3,304 B (3.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0025AF50` | 562,924 B (549.7 KiB) | `7.698` bits/B | 0 |
| `0x0022B0A0` | 195,984 B (191.4 KiB) | `7.247` bits/B | 0 |
| `0x001D55FC` | 178,592 B (174.4 KiB) | `7.537` bits/B | 0 |
| `0x001A7844` | 155,240 B (151.6 KiB) | `7.057` bits/B | 8 |
| `0x00300108` | 139,308 B (136.0 KiB) | `7.626` bits/B | 0 |

- **Download Asset Map:** [`ACHE-r0-85e0a40de22783ba.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ACHE-r0-85e0a40de22783ba.asset-map.json.gz) (255,383 B (249.4 KiB))

```sh
gzip -dk ACHE-r0-85e0a40de22783ba.asset-map.json.gz && gbakit map verify rom.gba ACHE-r0-85e0a40de22783ba.asset-map.json
gbakit assets export rom.gba --asset-map ACHE-r0-85e0a40de22783ba.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`6` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `2` `≥200`) · `3` relative `u32` TOCs · `204` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1bd874`, `0x1f69d2`, `0x22351e`, `0x39fc1a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
