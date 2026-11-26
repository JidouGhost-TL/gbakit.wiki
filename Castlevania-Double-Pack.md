# Castlevania Double Pack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BXKE-r0-0471c34b0e30321e.html)** · **[Save Format Map](Castlevania-Double-Pack-Save-map)**

- **Full Release Title:** Castlevania Double Pack (USA)
- **Game Code / Family:** `BXKE` / `BXK`
- **Release Key:** `BXKE-r0-0471c34b0e30321e`
- **Engine / SDK Community:** `comm-048`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BXKE-r0-0471c34b0e30321e-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Castlevania Sound Mode & Extra Game Mode Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000040`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and Castlevania sound mode / extra mode unlocked in RAM & VRAM

```sh
gbakit cheat verify BXKE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BXKE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BXKE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania Double Pack Save Map](Castlevania-Double-Pack-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-double-pack/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1170` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `SRAM_F_V102`, `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,952,419 B (1.86 MiB) (11.64%) | 2,094 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 14,824,541 B (14.14 MiB) (88.36%) | 1,884 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,979 |
| **Coverage %** | **11.64%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,239 / 3,979 (56.27%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (564 · 1,708,764 B (1.63 MiB)) · `gfx.gba-palette` (1,526 · 209,632 B (204.7 KiB)) · `compress.bios-rle` (1 · 16,503 B (16.1 KiB)) · `compress.bios-huffman` (1 · 13,368 B (13.1 KiB)) · `audio.m4a-song-table` (1 · 3,960 B (3.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00A7DBB0` | 5,776,208 B (5.51 MiB) | `6.112` bits/B | 8 |
| `0x006D16E4` | 3,847,508 B (3.67 MiB) | `4.989` bits/B | 1 |
| `0x0000CE88` | 461,680 B (450.9 KiB) | `0.003` bits/B | 0 |
| `0x00363640` | 322,044 B (314.5 KiB) | `7.614` bits/B | 0 |
| `0x003B7F20` | 232,004 B (226.6 KiB) | `7.608` bits/B | 0 |

- **Download Asset Map:** [`BXKE-r0-0471c34b0e30321e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BXKE-r0-0471c34b0e30321e.asset-map.json.gz) (217,712 B (212.6 KiB))

```sh
gzip -dk BXKE-r0-0471c34b0e30321e.asset-map.json.gz && gbakit map verify rom.gba BXKE-r0-0471c34b0e30321e.asset-map.json
gbakit assets export rom.gba --asset-map BXKE-r0-0471c34b0e30321e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,610` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `60` ROM pointer tables (`≥32` entries, `6` `≥200`) · `8` relative `u32` TOCs · `178` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x8d7970`, `0x8d799c`, `0x8d7bfc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x8d7d10`, `0xdeebd8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x23d394`, `0x2764f2`, `0x2a303e`, `0x41f73a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
