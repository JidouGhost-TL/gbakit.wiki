# Breath of Fire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABFE-r0-3289aec193497c86.html)** · **[Save Format Map](Breath-of-Fire-Save-map)**

- **Full Release Title:** Breath of Fire (USA)
- **Game Code / Family:** `ABFE` / `ABF`
- **Release Key:** `ABFE-r0-3289aec193497c86`
- **Engine / SDK Community:** `comm-067`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ABFE-r0-3289aec193497c86-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Bonus Sound Test & Music Player Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, SELECT, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000100`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and bonus sound test unlocked in VRAM & RAM

```sh
gbakit cheat verify ABFE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ABFE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ABFE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Breath of Fire Save Map](Breath-of-Fire-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/breath-of-fire/breath-of-fire.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/breath-of-fire/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 69,320 B (67.7 KiB) (1.65%) | 902 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 947,296 B (925.1 KiB) (22.59%) | 1 |
| **Unknown** | 3,177,688 B (3.03 MiB) (75.76%) | 869 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,772 |
| **Coverage %** | **24.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 952 / 1,772 (53.72%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (900 · 65,760 B (64.2 KiB)) · `audio.m4a-song-table` (1 · 3,368 B (3.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0000F110` | 307,760 B (300.5 KiB) | `6.334` bits/B | 0 |
| `0x001B3A68` | 179,688 B (175.5 KiB) | `5.371` bits/B | 0 |
| `0x001F4CBC` | 168,204 B (164.3 KiB) | `5.649` bits/B | 0 |
| `0x000BC580` | 146,164 B (142.7 KiB) | `7.414` bits/B | 8 |
| `0x0015329C` | 109,940 B (107.4 KiB) | `6.458` bits/B | 0 |

- **Download Asset Map:** [`ABFE-r0-3289aec193497c86.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ABFE-r0-3289aec193497c86.asset-map.json.gz) (111,182 B (108.6 KiB))

```sh
gzip -dk ABFE-r0-3289aec193497c86.asset-map.json.gz && gbakit map verify rom.gba ABFE-r0-3289aec193497c86.asset-map.json
gbakit assets export rom.gba --asset-map ABFE-r0-3289aec193497c86.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 1-byte charmap (base 'A' = 0x48) (`43` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `2` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `64` ROM pointer tables (`≥32` entries, `14` `≥200`) · `0` relative `u32` TOCs · `185` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09b980`, `0x09dcac`, `0x09df24` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09df1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
